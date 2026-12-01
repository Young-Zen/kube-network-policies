kube-network-policies 最核心的运行时行为，是一个数据包从被内核 netfilter 钩子拦截、经 netlink 送达用户态、被解析归因并交给策略引擎评估、最终以 accept/drop 判决回注内核的完整旅程。本文按时间顺序解剖这条路径上的每一个阶段，聚焦 `pkg/dataplane` 控制器与 `pkg/networkpolicy` 引擎之间的协作。理解这条链路，是理解后续所有数据面优化与插件机制的基础。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L44)

## 全景：一次连接判决的五个阶段

与传统的"把所有策略编译成 iptables/nftables 规则"的实现不同，本项目只处理**每条新建连接的第一个包**：内核负责拦截与放行后续流量，用户态只负责对"开连接"的包做一次判决。控制器源码顶部的注释明确阐述了这一设计哲学——数据面无需在内核中表达复杂策略逻辑，且可通过 IP 集合把送入用户态的包限制在被策略管辖的流量上。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L44)

```mermaid
flowchart TD
    A["数据包穿越内核<br/>postrouting / input 基础链"] --> B{"前置旁路规则命中?<br/>DNS / ICMPv6 / root / related / 已打标签 established"}
    B -- "命中" --> C["内核直接 accept<br/>从不进入用户态"]
    B -- "未命中" --> D{"源或目标 IP<br/>命中 podips 集合?"}
    D -- "否" --> C
    D -- "是" --> E["queue 规则生效<br/>包经 netlink 进入 NFQUEUE"]
    E --> F["回调函数: ParsePacket<br/>解析五元组与协议头"]
    F --> G["读取 CtInfo<br/>判定 established / reply<br/>必要时 Reverse()"]
    G --> H["PolicyEngine.EvaluatePacket<br/>Pod 归因 + egress/ingress 流水线"]
    H --> I{"最终判决"}
    I -- "accept" --> J["SetVerdictWithOption(accept)<br/>并打 conntrack 标签"]
    I -- "deny" --> K["SetVerdictWithOption(drop)"]
    J --> L["该连接后续包被<br/>标签规则在内核直接放行"]
    K --> M["连接被内核丢弃"]
```

| 阶段 | 发生位置 | 关键入口 | 核心动作 |
|---|---|---|---|
| 1. 内核拦截 | nftables 基础链（内核态） | `syncNFTablesRules` | 旁路规则筛选 + queue 规则捕获 |
| 2. 用户态交付 | NFQUEUE → netlink socket | `Controller.Run` | 配置队列参数，注册回调 |
| 3. 解析与归因 | 用户态 | `ParsePacket` + CtInfo | 提取五元组，标记 established/reply |
| 4. 策略评估 | 用户态 | `PolicyEngine.EvaluatePacket` | Pod 归因，egress→ingress 流水线 |
| 5. 判决回注 | netlink → 内核 | `SetVerdictWithOption` | accept 附带 conntrack 标签 |

Sources: [controller.go](pkg/dataplane/controller.go#L505-L546), [controller.go](pkg/dataplane/controller.go#L242-L305), [packet.go](pkg/network/packet.go#L104-L218), [engine.go](pkg/networkpolicy/engine.go#L49-L92)

在控制器 `Run` 启动时，它会先等待策略引擎及其所有评估器就绪（每 500ms 轮询一次 `Ready()`），然后执行一次初始的 nftables 同步，再打开 NFQUEUE 套接字——这个顺序保证了用户态开始收包之前，评估所需的策略状态已经完备。

Sources: [controller.go](pkg/dataplane/controller.go#L185-L227)

## 第一幕：内核拦截——只让"值得审判"的包排队

`syncNFTablesRules` 是内核侧的总开关。它在名为 `kube-network-policies`（可配置）的 inet 族表中维护两条 filter 类型的**基础链**：`postrouting` 链挂在 POSTROUTING 钩子上，优先级取 `NAT_SOURCE - 5`，即在 SNAT 发生之前处理——代码注释解释这是为了同时覆盖 IPVS 的特殊转发路径；`input` 链挂在 INPUT 钩子上，优先级为 `NAT_SOURCE + 1`，排在 IPVS 的 LOCAL_IN 钩子之后，专门评估 Pod 到宿主机方向的流量，且**只拦截 `ct state new` 的包**。

Sources: [controller.go](pkg/dataplane/controller.go#L617-L628), [controller.go](pkg/dataplane/controller.go#L893-L905)

两条链上的规则按固定顺序排列，形成一条"漏斗"：越早命中的旁路规则越能在内核中直接放行包，只有全部漏过的包才会到达 queue 规则。以 postrouting 链为例：

| 顺序 | 语义（等价 nftables 表达式） | 设计意图 |
|---|---|---|
| 1 | `udp dport 53 accept`（启用 NetfilterBug1766Fix 时） | 绕过 DNS，规避内核 UDP DNS 竞态 bug |
| 2–6 | ICMPv6 类型 133–137 `accept` | 保住 IPv6 邻居发现（RS/RA/NS/NA/Redirect），其余 ICMPv6（如 ping6）仍交给策略 |
| 7 | `meta skuid 0 ct direction original ct label set X counter accept` | 节点 root 发起的连接（kubelet 探针等）打上 accept 标签后放行 |
| 8 | `meta skuid 0 counter accept` | root 进程的应答方向包直接放行，**不**打标签（避免给刚被 firewallEnforcer 清除标签的连接重新打标） |
| 9 | `ct state related ct direction reply counter accept` | ICMP 差错、TCP RST 等关联包免检——nfqueue 会拒绝排队未确认 conntrack 项关联的包 |
| 10 | `ct label X ct state established,related accept` | **快速通道**：已被判决放行的连接，后续包在内核直接通过 |
| 11 | `ip saddr/daddr @podips-v4/v6 … queue`（divertAll 时退化为裸 `queue`） | 命中管辖 IP 集合的包进入 NFQUEUE |
| 12 | 兜底 `ct label` 写入规则 | 激活内核 conntrack label 扩展机制（否则设置标签的 netlink 操作会失败） |

Sources: [controller.go](pkg/dataplane/controller.go#L630-L645), [controller.go](pkg/dataplane/controller.go#L647-L725), [controller.go](pkg/dataplane/controller.go#L727-L769), [controller.go](pkg/dataplane/controller.go#L771-L795), [controller.go](pkg/dataplane/controller.go#L797-L813), [controller.go](pkg/dataplane/controller.go#L880-L891)

queue 规则使用的 `podips-v4` / `podips-v6` 集合并非全量 Pod IP，而是策略引擎通过 `GetManagedIPs` 聚合所有评估器上报的管辖 IP 构建的——这是"按需捕获流量"的关键性能设计。若任一评估器上报 `divertAll=true`，系统退化为拦截全部流量的裸 queue 规则，同时删除不再被引用的 IP 集合。

Sources: [controller.go](pkg/dataplane/controller.go#L815-L878), [engine.go](pkg/networkpolicy/engine.go#L161-L184)

规则同步本身也有值得注意的工程细节：`syncNFTablesRules` 优先**原地替换**规则（保留基础链和钩子注册，避免删除基础链导致内核丢弃 nfqueue 中等待的所有包）；仅当内核拒绝事务且错误可识别时，才在同一个事务内删除并重建整张表。

Sources: [controller.go](pkg/dataplane/controller.go#L521-L546)

## 第二幕：进入用户态——队列参数与数据包解析

打开队列前，控制器设置了一组精心调校的 NFQUEUE 参数：`MaxPacketLen: 128`（只复制包头，策略评估不需要 payload）、`MaxQueueLen: 1024`、开启 `NfQaCfgFlagGSO`（避免内核为 GSO 大包做昂贵的规范化，同时修复 SCTP 相关 bug）和 `NfQaCfgFlagConntrack`（让内核附带 conntrack 信息），FailOpen 模式下额外追加 `NfQaCfgFlagFailOpen`。

Sources: [controller.go](pkg/dataplane/controller.go#L229-L250)

队列绑定采用最多 5 次的重试循环：由于 nftables 规则可能已先行安装，内核在 bind 与后续配置确认之间排队的包会导致 netlink 序列号错乱，而关闭套接字会解绑队列让包重新旁路，因此重试前先 `Close()`。

Sources: [controller.go](pkg/dataplane/controller.go#L331-L361)

每个到达的包进入回调函数后，第一步是 `network.ParsePacket` 把原始字节解析为 `Packet` 结构。解析器直接操作包头字节：IPv4 侧读取 IHL 计算传输层偏移，IPv6 侧逐个跳过扩展头（DstOpts/HopOpts/Routing/Fragment）；传输层支持 TCP（含可变数据偏移与标志位）、UDP、SCTP 三种协议。一个重要的边界条件：由于 Kubernetes 必开 conntrack，IPv4 分片总是先被内核重组，永远不会出现在队列中；IPv6 非首片则返回一个协议未设置的包。

Sources: [packet.go](pkg/network/packet.go#L104-L218), [packet.go](pkg/network/packet.go#L42-L59)

解析之后是**连接语义归因**——这一步让"逐包评估"真正变成"逐连接评估"。队列开启 conntrack 标志后，内核通过 `NFQA_CT_INFO` 属性附带包的 conntrack 状态码；`isEstablished` 判定该包是否属于内核已跟踪为 established 的连接，`isReply` 仿照内核 `CTINFO2DIR()` 宏判断包是否处于应答方向。若是应答方向的包，则调用 `Packet.Reverse()` 交换源和目的，**把它当作连接最初发起方向的包来评估**——内核中的包字节不被修改，只修改解析副本。

Sources: [conntrack.go](pkg/dataplane/conntrack.go#L109-L140), [packet.go](pkg/network/packet.go#L91-L99), [controller.go](pkg/dataplane/controller.go#L269-L278)

## 第三幕：策略评估——Pod 归因与双方向流水线

回调把解析好的包交给 `evaluatePacket`，后者只做一层薄封装并注入 FailOpen 语义：策略引擎返回错误时，`FailOpen=true` 放行、`false` 丢弃。

Sources: [controller.go](pkg/dataplane/controller.go#L401-L412)

`PolicyEngine.EvaluatePacket` 的执行分三步。第一步是 **Pod 归因**：对源 IP 和目的 IP 各调用一次 `PodInfoProvider.GetPodInfoByIP`，每个包只查询一次以保证整个流水线看到一致的 Pod 状态，解析失败会递增 `unresolved_ip` 指标（注意 `srcPod`/`dstPod` 允许为 nil，例如来自集群外部的流量）。

Sources: [engine.go](pkg/networkpolicy/engine.go#L54-L63), [interfaces.go](pkg/api/interfaces.go#L65-L77)

第二步按**先 egress 后 ingress** 的顺序执行两条流水线。每条流水线按注册顺序遍历所有 `PolicyEvaluator`，每个评估器返回一个 `Verdict`：

| Verdict | 语义 | 流水线行为 |
|---|---|---|
| `accept` | 该方向放行 | 该方向流水线立即终止 |
| `deny` | 该方向拒绝 | **整个评估立即终止**，不再执行 ingress 流水线，包被判 drop |
| `next` | 本评估器不发表意见 | 传递给流水线中的下一个评估器 |

若流水线走完所有评估器都只得到 `next`，**默认判决为 accept**——这体现了"叠加式"策略模型：未被任何策略管辖的流量不受影响。评估器返回错误则等价于 deny 并上抛错误。

Sources: [engine.go](pkg/networkpolicy/engine.go#L65-L91), [engine.go](pkg/networkpolicy/engine.go#L109-L141), [interfaces.go](pkg/api/interfaces.go#L30-L54)

```mermaid
classDiagram
    class Controller {
        -Config config
        -PolicyEngine policyEngine
        -nfq Nfqueue
        +Run(ctx) error
        -syncNFTablesRules(ctx) error
        -evaluatePacket(ctx, packet) bool
    }
    class Nfqueue {
        +RegisterWithErrorFunc(ctx, fn, errfn)
        +SetVerdictWithOption(id, verdict, options...)
    }
    class PolicyEngine {
        +EvaluatePacket(ctx, packet) bool
        +GetManagedIPs(ctx) ips, divertAll
        +SetDataplaneSyncCallbacks(syncFn)
        +Ready() bool
    }
    class PolicyEvaluator {
        <<interface>>
        +Name() string
        +EvaluateIngress(ctx, p, srcPod, dstPod) Verdict
        +EvaluateEgress(ctx, p, srcPod, dstPod) Verdict
        +ManagedIPs(ctx) ips, divertAll
    }
    class PodInfoProvider {
        <<interface>>
        +GetPodInfoByIP(ip) PodInfo
    }
    Controller --> Nfqueue : netlink 收包与回注判决
    Controller --> PolicyEngine : 评估包 / 获取管辖 IP
    PolicyEngine --> PolicyEvaluator : egress/ingress 流水线
    PolicyEngine --> PodInfoProvider : IP 归因（每包一次）
```

## 第四幕：判决回注——accept 附带"免检通行证"

评估完成后，回调通过 netlink 把判决写回内核：放行调用 `SetVerdictWithOption(id, NfAccept)` 并附带 `WithLabel(generateLabelMask(CTLabelAccept))`，即在连接的 conntrack 条目上置起第 100 位（默认值，可在 1–127 范围配置）标签；拒绝则只发送 `NfDrop`。

Sources: [controller.go](pkg/dataplane/controller.go#L289-L303), [conntrack.go](pkg/dataplane/conntrack.go#L55-L74), [controller.go](pkg/dataplane/controller.go#L79-L84)

这个 conntrack 标签正是整个生命周期设计的点睛之笔——它与第一幕中的第 10 条规则（`ct label X ct state established,related accept`）构成闭环：一旦某条连接被判决放行，它后续的**所有** established 包都会在内核中被这条规则直接放行，再也不进入用户态。用户态评估一次，内核终身免检（直到策略变化或标签被清除）。

Sources: [controller.go](pkg/dataplane/controller.go#L797-L813)

还有一个容易忽略的细节：那些**没有标签的已建立连接**（比如策略更新前就存在、或标签刚被防火墙执行器清除的连接），它们的下一个包（可能是应答方向的包）会被重新送入队列，此时回调依靠第二幕的 `isEstablished`/`Reverse()` 机制按连接的原始方向重新评估——这保证了策略变更能作用于存量连接，而无需内核改写任何包。

Sources: [controller.go](pkg/dataplane/controller.go#L271-L278)

## 默认判决与失败模式：FailOpen 的两种世界观

数据包生命周期中的每个环节都内嵌了失效路径的默认决策，而 FailOpen 开关统一了它们的方向。回调函数开头就把默认判决定下来——`NfDrop` 或 FailOpen 下的 `NfAccept`——解析失败的包直接按这个默认判决回注；策略引擎评估出错时，`evaluatePacket` 同样返回 FailOpen 值。

Sources: [controller.go](pkg/dataplane/controller.go#L254-L268), [controller.go](pkg/dataplane/controller.go#L401-L412)

| 失效场景 | FailOpen=false（严格） | FailOpen=true（宽松） |
|---|---|---|
| 数据包解析失败 | 默认判决 NfDrop | 默认判决 NfAccept |
| 策略引擎评估出错 | 返回 false → drop | 返回 true → accept |
| queue 规则标志 | 无 bypass | `QueueFlagBypass`（无消费者时内核直接放行） |
| 队列套接字标志 | 无 | `NfQaCfgFlagFailOpen`（用户态消亡时内核放行积压包） |
| 控制器关闭时 | 清理 nftables 规则（防止黑洞流量） | 保留规则（利用 bypass 避免升级期间断流） |

Sources: [controller.go](pkg/dataplane/controller.go#L363-L386)

## 闭环：判决不是终点——存量连接的重评估

生命周期并不会在第一次判决后永久定格。控制器以 `BoundedFrequencyRunner` 驱动两个后台循环：`syncRunner` 周期性重同步 nftables 规则（由策略评估器的状态变化回调触发），而启用 StrictMode 时，`connRunner` 周期性运行 `firewallEnforcer`。

Sources: [controller.go](pkg/dataplane/controller.go#L133-L163)

`firewallEnforcer` 列出内核 conntrack 表中的所有条目，只挑选**带 accept 标签**的 TCP/UDP/SCTP established 连接，用 `PacketFromFlow` 把每条流转换为原始方向的"虚拟包"，交给同一个 `PolicyEngine.EvaluatePacket` 重新评估。若新策略不再允许该连接，就清除其标签并更新 conntrack 条目——该连接的下一个包因此不再匹配内核快速通道规则，重新进入队列接受审判。

Sources: [controller.go](pkg/dataplane/controller.go#L414-L503), [conntrack.go](pkg/dataplane/conntrack.go#L23-L53)

```mermaid
flowchart LR
    subgraph 判决后的闭环
    A["accept 判决<br/>+ conntrack 标签"] --> B["内核快速通道<br/>established 包直接放行"]
    B --> C["策略变更触发<br/>firewallEnforcer"]
    C --> D["流转换为虚拟包<br/>重新评估"]
    D -- "不再允许" --> E["清除标签<br/>下一包重回队列"]
    D -- "仍然允许" --> B
    E --> A
    end
```

## 小结与延伸阅读

回顾整条链路：内核 nftables 规则负责**筛选与拦截**（旁路规则 + IP 集合 queue 规则），NFQUEUE 负责**交付**（128 字节包头 + conntrack 元数据），用户态完成**解析归因**（五元组、established/reply 语义）与**策略评估**（Pod 归因 + egress/ingress 双流水线），最终以 **accept + conntrack 标签**或 **drop** 回注内核。conntrack 标签建立的"一次判决、终身免检"快速通道，配合 StrictMode 下的防火墙执行器，在极致性能与策略实时性之间取得了平衡。

Sources: [controller.go](pkg/dataplane/controller.go#L289-L313)

想继续深入这条链路的各个侧面，建议按以下路径阅读：先回看整体设计背景[数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)，然后深入了解评估阶段的插件契约[PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)；若想钻进本流程的特定环节，可分别阅读数据包解析细节[网络包解析与 netlink 辅助工具：Packet 结构与协议字段提取](15-wang-luo-bao-jie-xi-yu-netlink-fu-zhu-gong-ju-packet-jie-gou-yu-xie-yi-zi-duan-ti-qu)、IP 集合的构建逻辑[nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)、StrictMode 重评估机制[conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)，以及前置旁路规则背后的内核陷阱[内核兼容性与陷阱：netfilter bug 1766 与 DNS PREROUTING 钩子修复](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)。