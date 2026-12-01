本页是"深入解析 → 核心架构"部分的起点，给出 kube-network-policies 数据面的全景视图：它如何在内核 nftables 与用户态 Go 进程之间划分职责，为什么选择 NFQUEUE 而非把策略翻译成内核规则，以及"只评估新建连接"这一核心设计如何同时获得正确性与高性能。阅读完本页后，你可以带着整体地图进入[数据包生命周期](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)的逐包细节。

## 设计哲学：把策略判决从内核规则翻译改为用户态裁决

传统的 NetworkPolicy 实现（iptables、nftables、eBPF、OVS）都遵循同一个范式：监听 Kubernetes API，把每条策略**翻译**成数据面规则。当策略数量和集群规模增长时，这套复杂逻辑在内核中的表示会演变为性能与可扩展性瓶颈。本项目刻意反其道而行：利用 netfilter 的 NFQUEUE 机制，把**每条连接的第一个包**送到用户态，由 Go 进程中的策略引擎直接裁决，内核数据面只需要维护极简的规则集。这一设计动机完整记录在 `controller.go` 顶部的架构注释中。

这个范式转换带来两个直接收益。其一是**逻辑收敛**：标签选择器、命名空间隔离、端口/协议匹配这些复杂语义全部只存在于用户态一处，数据面不再需要表达它们；其二是**按需捕获**：规则中叠加了 IP 集合匹配，只有被策略"管辖"的 IP 之间的包才会进入队列，未被任何策略覆盖的流量完全不付出用户态开销——注释中明确指出这"有效地意味着网络策略只在连接被发起时应用"，即内核 conntrack 所理解的 NEW 连接时刻。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L43)

下表概括了两种范式在关键维度上的差异，帮助理解项目选择背后的权衡：

| 维度 | 传统"翻译范式" | 本项目"判决范式" |
|---|---|---|
| 策略表示位置 | 全部编码进内核规则 | 用户态策略引擎内存中 |
| 内核规则复杂度 | 随策略数量线性增长 | 恒定的十余条固定规则 |
| 评估时机 | 每个包命中规则链 | 仅每连接首个包一次 |
| 新增插件/策略语义 | 需扩展规则生成逻辑 | 实现 `Evaluator` 接口即可 |
| 已建立连接的包 | 逐包匹配规则 | conntrack 标签短路直通 |

## 整体架构：内核捕获与用户态判决的分工

理解这张图的前提是知道 netfilter 在内核网络路径上提供带优先级的钩子链，而 NFQUEUE 是其中一种"把包递给用户态进程等待判决"的目标动作。数据面由三个协作组件构成：内核中的 nftables 表负责**选择性地拦截**；运行在每个节点上的 Controller 进程通过 netlink 套接字从队列**取包、解析、评估**；`PolicyEngine` 按注册顺序调用各策略评估器并产出 accept/deny **判决**，连同 conntrack 标签一起回注内核。

```mermaid
flowchart TB
    subgraph kernel["内核空间（每节点）"]
        PKT["数据包流经 netfilter"] --> POST["postrouting 链<br/>优先级 srcnat-5"]
        PKT --> IN["input 链<br/>优先级 srcnat+1"]
        POST --> SHORT["短路规则：ICMPv6 ND / root 流量 /<br/>related 回包 / 带标签的 established 包"]
        IN --> SHORT2["ct state new 过滤"]
        SHORT --> Q{{"NFQUEUE 队列（默认 100）<br/>仅管辖 IP 的新连接包"}}
        SHORT2 --> Q
        SHORT --> FWD["直接放行<br/>(accept)"]
        SHORT2 --> FWD
    end

    subgraph userspace["用户空间（kube-network-policies 进程）"]
        Q -- "netlink: 头部快照 + ct 信息" --> CB["Controller 判决回调<br/>解析包头 / 判定 established /<br/>回包方向还原"]
        CB --> ENG["PolicyEngine"]
        ENG --> EV1["Evaluator 链<br/>(ANP → NetworkPolicy → BANP ...)"]
        EV1 -- "accept" --> SET["SetVerdict + ct label<br/>(接受并打标签)"]
        EV1 -- "deny" --> DROP["SetVerdict Drop"]
        SET -- "判决回注内核" --> PKT
        DROP -- "判决回注内核" --> PKT
    end

    SYNC["策略变更事件"] -- "BoundedFrequencyRunner<br/>1s 合并 / 1h 强制" --> RULES["syncNFTablesRules<br/>原子替换规则与 IP 集合"]
    RULES -.-> POST
    RULES -.-> IN
```

图中有两条运行时路径值得区分：**数据路径**（包经队列进出用户态，毫秒级，每连接一次）和**控制路径**（策略变更触发 nftables 规则与 IP 集合的重新同步）。两条路径通过 `PolicyEngine.SetDataplaneSyncCallbacks` 连接——策略引擎的任何变更都会触发数据面规则的同步回调。

Sources: [controller.go](pkg/dataplane/controller.go#L155-L164) [engine.go](pkg/networkpolicy/engine.go#L143-L149)

## nftables 表与基础链的拓扑

Controller 在一个名为 `kube-network-policies`（可通过 `NFTableName` 配置覆盖，供其他项目嵌入复用）的 **inet 家族**表中创建基础链。inet 家族意味着 IPv4 与 IPv6 由同一张表覆盖，无需双份规则。

| 链名 | 钩子 | 优先级 | 存在原因 |
|---|---|---|---|
| `postrouting` | POSTROUTING | `srcnat - 5`（先于 SNAT） | 覆盖所有转发流量；选在 POSTROUTING 而非 FORWARD 是因为 IPVS 流量走不同的 netfilter 路径（issue #46），且必须在 SNAT 之前看到真实 Pod IP |
| `input` | INPUT | `srcnat + 1`（晚于 IPVS LOCAL_IN 钩子） | 评估 Pod → 宿主机方向的策略（如 kubelet 探测） |
| `prerouting` | PREROUTING | `dstnat + 5`（晚于 DNAT） | 仅在启用 netfilter bug 1766 修复时创建，让 DNS 包在 DNAT 之后、能看到真实目的地时才被处理（issue #12） |

Sources: [controller.go](pkg/dataplane/controller.go#L617-L628) [controller.go](pkg/dataplane/controller.go#L893-L905) [controller.go](pkg/dataplane/controller.go#L996-L1004)

所有基础链的链策略都是 accept，并且同步时采取"**原地替换规则、保留链**"的原子策略。注释解释了原因：删除基础链会导致内核丢掉该网络命名空间中所有 nfqueue 里正在等待判决的包；如果原地更新被内核拒绝（例如遗留了旧版本定义不同的链或集合），才会退化为整表重建——而这一重建同样会把队列中等待的包全部丢弃，属于有意识接受的代价。

Sources: [controller.go](pkg/dataplane/controller.go#L505-L546)

## 内核侧短路规则：只让"该看"的包进入队列

`postrouting` 链中，规则按固定顺序排列，前面每一条 accept 都是**过滤漏斗**，最终目的只有一个：让尽可能少的包真正进入 NFQUEUE。理解这个漏斗是理解"仅处理新建连接"的关键。

| 顺序 | 规则语义 | 目的 |
|---|---|---|
| 1 | `udp dport 53 accept`（可选） | DNS 竞态内核 bug 1766 的规避规则 |
| 2 | ICMPv6 类型 133–137 accept | 保住 IPv6 邻居发现/路由公告等基本协议（issue #191） |
| 3 | `meta skuid 0` + ct 方向 original → 设 ct label 并 accept | root 用户发起的节点本地流量（kubelet 探针、系统守护进程）直接放行，同时打上接受标签（issue #65、#417） |
| 4 | `meta skuid 0` accept | root 服务器的回包放行且**不打标签**——回包存在即证明原方向已被放行；刻意不补标签，避免给刚被严格模式清除标签的连接"洗白" |
| 5 | `ct state related` + 回方向 accept | ICMP 错误、TCP RST 等内核生成的关联包无法打开新连接，且 nfqueue 会静默丢弃未确认 conntrack 条目上共享的包，必须放行（issue #425） |
| 6 | **`ct label 含接受位` + `ct state established,related` accept** | 本架构的核心短路：已被用户态接受过的连接，其后续所有包在内核直接放行，永不入队 |
| 7 | 源/目的 IP 命中 `podips-v4`/`podips-v6` 集合 → queue（或 divertAll 时无条件 queue） | 漏斗终点：只有管辖流量的新连接包进入用户态 |
| 8 | 无条件的 ct label 设置规则 | "假"规则，用于激活内核 conntrack label 扩展分配，否则后续 netlink 设置标签会 ENOSPC 失败 |

Sources: [controller.go](pkg/dataplane/controller.go#L632-L645) [controller.go](pkg/dataplane/controller.go#L647-L725) [controller.go](pkg/dataplane/controller.go#L727-L769) [controller.go](pkg/dataplane/controller.go#L771-L795) [controller.go](pkg/dataplane/controller.go#L797-L813) [controller.go](pkg/dataplane/controller.go#L880-L891)

规则 6 与规则 7 的组合就是"仅处理新建连接"在内核侧的全部实现：第一条新连接的包没有接受标签，一路穿过漏斗落入队列；用户态 accept 的同时给 conntrack 条目打上标签位；此后这条连接的所有包都被规则 6 拦截放行，用户态零参与。`input` 链则更进一步，queue 规则显式叠加了 `ct state new` 匹配。

Sources: [controller.go](pkg/dataplane/controller.go#L893-L961)

值得注意的是规则 7 中 IP 集合的双向匹配——源地址**或**目的地址命中集合即入队，这保证了无论 Pod 作为客户端还是服务端，它参与的每条新连接都会被评估。集合内容由 `PolicyEngine.GetManagedIPs` 聚合所有评估器声明管辖的 IP 得出；若任一评估器要求 `divertAll`，则退化为无条件 queue。这一"按需捕获"优化的完整机制在[nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)中展开。

Sources: [controller.go](pkg/dataplane/controller.go#L584-L615) [engine.go](pkg/networkpolicy/engine.go#L161-L184)

## 用户态判决路径：从队列取包到回注判决

Controller 启动时先等待策略引擎就绪，然后以特定的队列参数打开 NFQUEUE 套接字。这些参数本身就是设计哲学的体现：

| 参数 | 值 | 设计含义 |
|---|---|---|
| `MaxPacketLen` | 128 字节 | 只复制包头——策略评估只需要五元组与 TCP 标志，不需要 payload |
| `MaxQueueLen` | 1024 | 限制内核侧积压 |
| `NfQaCfgFlagGSO` | 始终启用 | 内核不做昂贵的 offload 包归一化，同时规避 SCTP bug（netfilter bugzilla 1742） |
| `NfQaCfgFlagConntrack` | 始终启用 | 让每个排队包附带 conntrack 状态信息（NFQA_CT_INFO），用户态无需猜测连接状态 |
| `NfQaCfgFlagFailOpen` | FailOpen 时启用 | 队列参数层面的 fail-open 保险 |
| queue bypass 标志 | FailOpen 时设置 | 用户态进程消失时内核直接放行而非丢包 |

Sources: [controller.go](pkg/dataplane/controller.go#L186-L194) [controller.go](pkg/dataplane/controller.go#L229-L250) [controller.go](pkg/dataplane/controller.go#L815-L818)

每个到达的包在回调中经历四步：**默认判决初始化**（FailOpen 为真时默认 accept，否则默认 drop，解析失败即按默认判决放行/丢弃）；**解析与状态标注**（`network.ParsePacket` 提取五元组，`isEstablished` 从内核附带的 ct info 判断该包是否属于已建立连接）；**方向还原**（若是回方向包，调用 `packet.Reverse()` 交换源/目的，把"回包"还原成"当初发起连接的那个包"再评估——因为网络策略作用于连接而非单个包）；**评估与回注**（调用 `evaluatePacket` → `PolicyEngine.EvaluatePacket`，accept 时附带 `WithLabel` 把接受位写进 conntrack 标签，deny 则丢弃）。

Sources: [controller.go](pkg/dataplane/controller.go#L254-L305) [packet.go](pkg/network/packet.go#L91-L99) [conntrack.go](pkg/dataplane/conntrack.go#L109-L141)

**FailOpen 的语义在这里形成闭环**：它是失败时的默认倾向。解析出错、评估器返回错误（`evaluatePacket` 中 err 非空时返回 `c.config.FailOpen`）、以及 queue 的 bypass 标志，三者一致地表达"控制器不可用时宁可放行"。关闭进程时的行为同样由它决定：FailOpen 为真则保留 nftables 规则（bypass 保证流量不受影响，新实例会重新同步，升级零中断）；为假则必须删表——否则内核会把包丢进无人消费的队列形成黑洞。

Sources: [controller.go](pkg/dataplane/controller.go#L401-L412) [controller.go](pkg/dataplane/controller.go#L363-L386)

## 连接生命周期：NEW 判决、标签直通与例外路径

把前面的静态规则串成动态时序，可以看清"每连接一次评估"的完整轨迹。前提说明：conntrack 是内核的连接跟踪子系统，它把属于同一连接的包归组，并为每条连接维护状态与可选的 128 位标签区。

```mermaid
sequenceDiagram
    participant K as 内核 nftables/conntrack
    participant U as 用户态 Controller
    participant E as PolicyEngine

    Note over K,E: 阶段一：新连接建立（唯一的用户态评估点）
    K->>K: 第一个包：无 ct label，命中 podips 集合
    K->>U: 入队（附 NFQA_CT_INFO = NEW）
    U->>E: EvaluatePacket（五元组 + Pod 信息）
    E-->>U: accept
    U->>K: verdict=Accept + ct label[accept]=1

    Note over K,E: 阶段二：连接存续（纯内核路径，零用户态开销）
    K->>K: 后续包：label 已设置 + state established<br/>命中短路规则，直接 accept

    Note over K,E: 例外 A：无标签的已建立连接
    K->>U: 下一个包再次入队（可能是回包）
    U->>U: isReply → packet.Reverse() 还原原始方向
    U->>E: 以"连接发起时"的五元组重新评估

    Note over K,E: 例外 B：严格模式（StrictMode）下的存量连接重评估
    U->>K: firewallEnforcer 列出 conntrack 表<br/>对带标签的 established 连接重新评估
    K->>K: 不再放行的连接：清除 label →<br/>下一个包重新入队触发阶段一
```

例外 A 的存在源于一个边界现实：在控制器启动前就存在的连接、或标签被清除的连接，内核会在它们的下一个包（可能是回包）上重新送入队列。由于策略语义作用于连接，用户态用 `Reverse()` 把回包映射回原始方向的五元组再评估，内核中的原始包字节不受影响。

Sources: [controller.go](pkg/dataplane/controller.go#L270-L278) [packet.go](pkg/network/packet.go#L54-L59)

例外 B 是"仅处理新建连接"哲学的**唯一内置妥协**：默认设计意味着策略删除不会波及存量连接——已接受的连接会存活到自然结束。当部署了 AdminNetworkPolicy 等需要即时回收权限的场景时，StrictMode 启动第二个 BoundedFrequencyRunner（`firewall-enforcer`，最小间隔 30 秒、最大间隔 1 小时），周期性遍历 conntrack 表，对仍带接受标签的 TCP/UDP/SCTP 已建立连接用当前策略重评估，对不再放行的连接清除标签——内核会在这些连接的下一个包上重新走队列流程。这一机制的完整细节在[conntrack 集成与严格模式防火墙执行器](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)中展开。

Sources: [controller.go](pkg/dataplane/controller.go#L141-L152) [controller.go](pkg/dataplane/controller.go#L414-L503) [conntrack.go](pkg/dataplane/conntrack.go#L23-L53)

## 控制路径：规则同步的节奏与韧性

nftables 规则的写入不是事件驱动的同步调用，而是经过 `BoundedFrequencyRunner` 的节流封装：最小间隔 1 秒（合并短时间内的多次 Pod/策略变更）、失败重试间隔 1 秒、最大间隔 1 小时（即使没有任何事件也周期性强制重同步，对齐瞬时故障）。策略引擎就绪后 Controller 才启动；`Run` 中还会先执行一次初始同步，失败也不阻塞启动，交给 runner 重试。

Sources: [controller.go](pkg/dataplane/controller.go#L129-L139) [controller.go](pkg/dataplane/controller.go#L217-L227)

打开队列套接字同样内置了韧性：`openQueue` 最多重试 5 次。注释解释了必须重试的原因——库先绑定队列再分步下发队列参数，而 nftables 规则可能已经装好，在 bind 与下一次 ack 之间被内核排队的包会先于 ack 到达，库会报告 netlink 序列不匹配；关闭套接字会解除绑定让包重新旁路，退避后重试即可成功。这些同步机制的通用模型在[BoundedFrequencyRunner](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing)页面单独剖析。

Sources: [controller.go](pkg/dataplane/controller.go#L331-L361)

## 核心配置速查

数据面行为的全部开关集中在 `Config` 结构中，多数对应命令行参数（详见[命令行参数与运行模式](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)）：

| 配置项 | 默认值 | 作用 |
|---|---|---|
| `QueueID` | 100 | NFQUEUE 队列编号，多实例/多项目共存时需错开 |
| `NFTableName` | `kube-network-policies` | nftables 表名，嵌入式集成方可自定义 |
| `FailOpen` | false（默认 fail-closed） | 控制器不可用时放行而非丢弃流量 |
| `StrictMode` | false | 启用 firewall-enforcer 对已建立连接的重评估 |
| `CTLabelAccept` | 100 | 标记"已接受连接"的 conntrack label 位（1–127） |
| `NetfilterBug1766Fix` | false | 启用 DNS PREROUTING 规避规则（内核 bug 1766） |

Sources: [controller.go](pkg/dataplane/controller.go#L61-L97)

## 阅读路线建议

带着本页的架构地图，推荐按以下顺序深入：先看[数据包生命周期](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)，逐一跟踪一个包从拦截到回注的每个环节；再进入[评估流水线与策略层级](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)理解用户态判决的内部排序；然后按兴趣选择数据面细节——[nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)解释集合如何按需生成，[内核兼容性与陷阱](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)解释本页规则表中两条 bug 规避规则背后的内核故事。