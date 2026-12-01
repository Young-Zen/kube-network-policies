本文深入剖析 kube-network-policies 数据面的规则同步机制：控制器如何把"哪些 IP 受网络策略管理"这一知识从策略引擎传递到内核 nftables 集合中，从而让 NFQUEUE 只捕获真正需要用户态评估的流量。这是理解该项目"性能可扩展"声明（万级 Pod 集群中绝大多数包不经用户态）的核心章节。

## 设计命题：把"是否与策略相关"的判定前置到内核

传统网络策略实现（iptables、nftables 规则展开、eBPF map 编译）的代价是把全部策略语义物化为数据面规则，在大规模集群中这直接转化为规则数量爆炸和更新风暴。本项目采取相反的路径：数据面只保留极简的规则骨架，通过 NFQUEUE 把每个新建连接的第一个包送到用户态判决，其余包由内核 conntrack 状态直接放行。在此之上还有第二层优化——既然用户态策略引擎知道自己"管理哪些 IP"，那么与这些 IP 无关的流量根本不必进入队列，这个过滤由内核完成，成本仅为一次 O(1) 的集合查找（set lookup）。这就是源码注释中所说的"restrict the packets that are sent to userspace to the ones that have network policies only"。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L43)

## 数据契约：ManagedIPs 接口与 divertAll 信号

这一优化的数据供给被抽象为 `PolicyEvaluator` 接口的一个方法。每个评估器实现 `ManagedIPs(ctx)`，返回两个信号：`ips` 是本评估器管理的 Pod IP 集合（数据面据此构建 nftables 集合），`divertAll` 则是逃生舱——当评估器无法用 IP 集合表达其管辖范围时，置为 `true` 通知数据面放弃优化、把所有流量送入队列。接口注释明确写道：数据面用它"build optimized nftables sets"，而 `divertAll = true` 意味着"disabling the IP set optimization"。

Sources: [interfaces.go](pkg/api/interfaces.go#L79-L89)

各评估器的供给策略如下表所示，可以看到**标准 NetworkPolicy 是唯一启用集合优化的评估器**：

| 评估器 | 返回的 IP 集合 | divertAll | 设计理由 |
|---|---|---|---|
| `StandardNetworkPolicy` | 本节点上被任一 NetworkPolicy 选中的 Pod IP | `false` | 标准策略语义完全可由 Pod IP 集合表达 |
| `ClusterNetworkPolicy`（npa-v1beta1，Admin/Baseline 两级） | `nil` | `true` | 基线策略需要对集群内外所有流量兜底评估 |
| `ClusterNetworkPolicy`（npa-v1alpha2） | `nil` | `true` | 同上，保障 BaselineAdminNetworkPolicy 正确生效 |
| `IPTrackerNetworkPolicy`（iptracker 变体） | `nil` | `true` | 跨集群 IP 无法枚举为本地集合 |
| `LoggingPolicy` | `nil` | `false` | 纯日志评估器不管辖任何 IP |

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L139-L160)、[clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L61-L65)、[clusternetworkpolicy.go](plugins/npa-v1alpha2/clusternetworkpolicy.go#L61-L65)、[iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L72-L75)、[logging.go](pkg/networkpolicy/logging.go#L37-L41)

`StandardNetworkPolicy.ManagedIPs` 的实现值得细看：它遍历所有 NetworkPolicy，对每条策略调用 `getLocalPodsForNetworkPolicy` 找出"本节点、非 hostNetwork、被该策略 PodSelector 选中"的 Pod，然后收集其全部 PodIP。hostNetwork Pod 与其他节点的 Pod 被显式排除——前者不由该组件管理，后者的流量不经过本节点的 FORWARD 路径。返回值恒为 `divertAll=false`，注释强调"Standard K8s NetworkPolicy never requires diverting all traffic"。单元测试验证了这一过滤逻辑：三个 Pod 中只有本节点、非 hostNetwork 且被 default-deny 选中的 `192.168.2.22` 进入集合。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L162-L183)、[networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L949-L999)

## 聚合与短路：GetManagedIPs 的归并语义

`PolicyEngine.GetManagedIPs` 是数据面唯一的取数入口。它遍历所有已注册评估器，逐个调用 `ManagedIPs` 并将结果归并去重（借助 `sets.New[netip.Addr]`）。关键在短路逻辑：**任何一个评估器返回 `divert=true`，函数立即返回 `(nil, true)`，不再询问后续评估器**——因为全量分流是集合优化的超集，一旦必须捕获所有流量，再枚举 IP 集合已无意义。注释将其定位为"the single method the dataplane controller will call to get its configuration"，即策略插件与数据面之间唯一的配置协商通道。

Sources: [engine.go](pkg/networkpolicy/engine.go#L161-L184)

## 触发链路：事件驱动与周期性强制的同步时机

集合内容会随集群状态漂移（Pod 创建/删除、策略增删），因此需要持续再同步。`StandardNetworkPolicy` 在构造时为 Pod 与 NetworkPolicy 两类 Informer 注册事件处理器，Add/Update/Delete 三种事件都会先做相关性判断——Pod 事件要求"本节点且被策略选中"，策略事件要求"该策略选中了本节点至少一个 Pod"——通过后才调用 `syncCallback()`。这个过滤使无关事件（如其他节点的 Pod 变化）不会触发任何数据面工作。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L62-L117)

控制器在 `newController` 中创建 `BoundedFrequencyRunner` 包装同步函数：`minInterval` 与 `retryInterval` 均为 1 秒（前者把 Pod 滚动更新引发的密集事件合并为一次运行，后者保证失败重试），`maxInterval` 为 1 小时（即使没有事件也周期性强制对账）。同步回调通过 `policyEngine.SetDataplaneSyncCallbacks` 反向注册给每个评估器，形成"评估器感知到状态变化 → 触发回调 → Runner 合并 → 执行 syncNFTablesRules"的闭环。Runner 的事件合并、退避重试机制在[第 14 页](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing)有专门论述。

Sources: [controller.go](pkg/dataplane/controller.go#L129-L139)、[controller.go](pkg/dataplane/controller.go#L154-L162)、[engine.go](pkg/networkpolicy/engine.go#L143-L149)

整体控制回路与数据回路的关系如下图所示（ prerequisites：NFQUEUE 是 netfilter 把包复制到用户态队列并等待判决的机制，queue 规则是把包送入队列的 nftables 判决语句）：

```mermaid
flowchart TB
    subgraph US[用户态]
        EVT[Informer 事件<br/>Pod / NetworkPolicy 增删改] --> CB[syncCallback]
        CB --> RUN[BoundedFrequencyRunner<br/>事件合并与失败重试]
        RUN --> SYNC["syncNFTablesRules<br/>先调用 GetManagedIPs 聚合"]
        SYNC -->|"单个 netlink 事务提交"| K[(内核 nftables 表<br/>kube-network-policies)]
        NFQ[NFQUEUE 消费回调<br/>解析包头并回填判决] --> ENG[PolicyEngine<br/>评估流水线]
    end
    K -->|"集合命中且 ct state new"| Q((NFQUEUE 队列))
    Q --> NFQ
    ENG -->|"accept 并写 ct label"| K
```

控制器启动流程同样服务于该回路：先等待策略引擎全部评估器 Ready，再启动 Runner 循环，随后立即执行一次 `syncNFTablesRules` 作为初始对账（失败不阻塞启动，交给 Runner 重试）。

Sources: [controller.go](pkg/dataplane/controller.go#L185-L227)

## 双阶段提交：在位更新优先、表重建兜底

`syncNFTablesRules` 采用两阶段策略：第一步调用 `writeNFTablesRules(ctx, allPodIPs, divertAll, false)` 做**在位更新**（in-place）；仅当内核明确拒绝该事务时才退化为**整表重建**（recreate）。这个区别至关重要，源码注释解释了原因：表和基础链的 netfilter 钩子必须保持注册，"Deleting a base chain makes the kernel drop every packet waiting in any nfqueue of the network namespace"——删除基础链会让内核丢弃该网络命名空间中所有 NFQUEUE 里等待判决的包，造成瞬时丢包。

Sources: [controller.go](pkg/dataplane/controller.go#L505-L546)

重建路径的判定依据是 `network.IsNetlinkRejection`：只有当错误是内核针对 netlink 请求返回的 errno（请求被拒绝、**什么都没有应用**）时才允许换一种请求重试；其他错误（系统调用失败、超时）意味着应答没被读到、事务可能已提交，此时只能原样重试。这把"内核拒绝 → 重建安全"与"响应丢失 → 重放原请求"两类情形严格分开。

Sources: [netlink.go](pkg/network/netlink.go#L12-L27)

重建存在的必要性同样在注释中言明：前一个版本遗留的基础链或集合，若定义与当前不一致（如优先级、键类型不同），内核无法在位更新——"recreating the table is the only way out"。而基础链的策略字段是个例外：`chainPolicyAccept` 在每条基础链上都声明，注释指出内核对 chain policy 的更新是原地的（"the kernel updates the policy in place"），因此策略不一致不会触发重建。

```mermaid
flowchart TD
    A[syncNFTablesRules] --> B["GetManagedIPs 聚合<br/>得到 allPodIPs 与 divertAll"]
    B --> C["writeNFTablesRules recreate=false<br/>FlushTable 保链 + replaceSet 换集合"]
    C -->|提交成功| D[完成：钩子全程保持注册]
    C -->|提交失败 err| E{"IsNetlinkRejection?"}
    E -->|否：应答未读，事务可能已生效| F[返回 err<br/>由 Runner 延迟后原样重试]
    E -->|是：内核已拒绝且未应用任何变更| G["writeNFTablesRules recreate=true<br/>DelTable 与 AddTable 同事务"]
    G -->|成功| H["表重建完成<br/>队列中等待的包被丢弃"]
    G -->|失败| F
```

Sources: [controller.go](pkg/dataplane/controller.go#L522-L545)、[controller.go](pkg/dataplane/controller.go#L52-L54)

## 规则集解剖：一次事务中的表、集合与三条基础链

`writeNFTablesRules` 把整个规则集作为**一个 netlink 事务**（`nftables.Conn.Flush()`）提交，这是原子性的来源：要么整套规则同时生效，要么什么都不变。事务的骨架是：`AddTable` 声明 inet 族表 `kube-network-policies`（表名可由 `NFTableName` 配置，便于其他项目嵌入自己的表名），随后视 `recreate` 决定 `DelTable + AddTable` 还是 `FlushTable`——后者清空规则但保留表和基础链。

Sources: [controller.go](pkg/dataplane/controller.go#L562-L584)

IP 集合的替换由 `replaceSet` 完成，其注释点破了一个容易忽视的细节："flushing its table does not touch"（表的 flush 不会清空集合）——所以集合必须显式 `AddSet`（确保存在）、`FlushSet`（清空成员）、`SetAddElements`（写入新成员）。集合按地址族拆为 `podips-v4`（TypeIPAddr）与 `podips-v6`（TypeIP6Addr），成员来自 `GetManagedIPs` 返回的地址切片，用 `ip.Is4()/Is6()` 分流。

Sources: [controller.go](pkg/dataplane/controller.go#L548-L615)

三条基础链的挂载点是经过对 IPVS 与内核 bug 的权衡后选定的：

| 链名 | Hook | 优先级 | 队列条件 | 职责 |
|---|---|---|---|---|
| `postrouting` | POSTROUTING | `srcnat - 5` | `saddr` 或 `daddr` 命中集合 | 主捕获链：覆盖转发路径，放在 SNAT 之前以兼容 IPVS 的特殊转发路径 |
| `input` | INPUT | `srcnat + 1` | `saddr` 命中集合 **且 `ct state new`** | Pod 到节点本机的流量，排在 IPVS LOCAL_IN 钩子之后 |
| `prerouting` | PREROUTING | `dstnat + 5` | `saddr` 或 `daddr` 命中集合 | 仅用于 DNS 竞态修复，且只在 `NetfilterBug1766Fix` 开启时创建 |

Sources: [controller.go](pkg/dataplane/controller.go#L617-L628)、[controller.go](pkg/dataplane/controller.go#L893-L905)、[controller.go](pkg/dataplane/controller.go#L996-L1004)

`divertAll` 模式下还有一处精细处理：集合虽不再被规则引用，但 `FlushTable` 不会删除集合对象，所以代码以 `AddSet + DelSet` 的幂等组合移除它们，且注释强调 flush 必须保持在这一步之前——"the kernel refuses to delete a set that any rule still references"，flush 正是让引用计数归零的操作。

Sources: [controller.go](pkg/dataplane/controller.go#L967-L979)

## 队列规则：集合查找的匹配条件

`postrouting` 链的捕获段由四条规则构成，形如 `ip saddr @podips-v4 queue flags bypass`——表达式序列是"协议族匹配 → 从网络头偏移 12/16 字节加载源/目的 IPv4 地址（IPv6 为偏移 8/24、长 16 字节）→ `expr.Lookup` 在集合中查找 → queue"。四个方向组合（v4/v6 × 源/目的）确保无论 Pod 作为源还是目的地都会命中。`queue` 表达式携带 `QueueID`；FailOpen 模式下附加 `QueueFlagBypass`，队列无消费者时内核直接放行而不是丢弃。

Sources: [controller.go](pkg/dataplane/controller.go#L815-L878)

`divertAll` 模式下这四条规则退化为一条无条件 `queue`（测试中的 `queue to 102`），集合本身从表中消失。对照组：测试 golden 输出清晰展示了两种形态的差异——集合模式下出现 `set podips-v4 { type ipv4_addr; elements = { 10.0.0.1 } }` 与四条 `@podips-v4/@podips-v6` queue 规则；divertAll 模式下整个 `set` 块不存在，仅剩裸 `queue to 102`。

```nft
# 集合优化模式（golden 输出节选）
table inet kube-network-policies {
    set podips-v4 { type ipv4_addr; elements = { 10.0.0.1 } }
    set podips-v6 { type ipv6_addr; elements = { fd00::1 } }
    chain postrouting {
        ...
        ip saddr @podips-v4 queue flags bypass to 102
        ip daddr @podips-v4 queue flags bypass to 102
        ip6 saddr @podips-v6 queue flags bypass to 102
        ip6 daddr @podips-v6 queue flags bypass to 102
    }
    chain input {
        iifname "lo" accept
        ip saddr @podips-v4 ct state new queue flags bypass to 102
        ip6 saddr @podips-v6 ct state new queue flags bypass to 102
    }
}
```

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L280-L327)、[controller_test.go](pkg/dataplane/controller_test.go#L345-L374)

`input` 链的队列规则在集合查找之上额外叠加 `ct state new` 位测试，即只有新连接的首包才进队列（Pod 出向到节点本机的方向只检查源地址，因为发起方必然是 Pod）。源码在此处留有一个诚实的 TODO："investigate why if we process not only new, e2e tests start failing"——这是集合优化在两条链上呈现**不对称过滤条件**的直接原因：`postrouting` 不加 `ct state new`，依赖前置于队列的 established 短路规则放行已判决连接。

Sources: [controller.go](pkg/dataplane/controller.go#L893-L961)

`prerouting` 链只在 `NetfilterBug1766Fix` 启用时创建，先以两条规则把非 UDP 与非 53 端口的流量直接 accept，再对 DNS 查询做集合匹配后入队——这是针对内核 UDP DNS 与 conntrack 竞态 bug 的 workaround，其原理与内核版本兼容性在[第 16 页](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)专述，本文不展开。

Sources: [controller.go](pkg/dataplane/controller.go#L630-L645)、[controller.go](pkg/dataplane/controller.go#L963-L965)、[controller.go](pkg/dataplane/controller.go#L1006-L1027)

## 短路规则编排：让队列规则只命中"新连接"

队列规则之前编排了一组**短路规则**，每条都是为了让某类流量在内核直接放行，其顺序构成一个漏斗（prerequisites：conntrack 是内核连接跟踪子系统，每条连接有 NEW/ESTABLISHED/RELATED 状态和一个 128 位标签空间）：

| 顺序 | 规则（nft 语法） | 放行的流量 | 设计动机 |
|---|---|---|---|
| 1 | `udp dport 53 accept` | DNS 查询 | bug 1766 修复的补充 |
| 2 | `icmpv6 type 133/134/135/136/137 accept` | IPv6 邻居发现五类报文 | ND 失效会导致 IPv6 网络瘫痪，必须先于策略放行 |
| 3 | `meta skuid 0 ct direction original ct label set X accept` 与 `meta skuid 0 accept` | 节点 root 进程（kubelet 探针、系统守护进程）发起的流量 | 避免 kubelet 探测被策略阻断；首条同时给连接打上 accept 标签 |
| 4 | `ct state related ct direction reply accept` | 关联状态的应答方向报文（ICMP 错误、TCP RST） | nfqueue 拒绝入队 unconfirmed conntrack 条目共享的包，不放行会导致客户端盲目重试直至超时 |
| 5 | `ct label X ct state established,related accept` | 已被用户态判决接受的已建立连接 | **核心短路**：保证每条连接只有首包进队列 |
| 6 | 队列规则（集合查找） | 其余命中管理 IP 的包 | 进入用户态评估 |
| 7 | `ct label set X`（无判定条件） | 所有走到链尾的包 | 伪造条目激活 conntrack label 扩展，避免后续写标签失败返回 ENOSPC |

```mermaid
flowchart TD
    P["包抵达 postrouting 链<br/>优先级 srcnat-5"] --> R1{"udp dport 53?<br/>bug 1766 修复开启时"}
    R1 -->|是| OK[accept]
    R1 -->|否| R2{"ICMPv6 ND 类型<br/>133-137?"}
    R2 -->|是| OK
    R2 -->|否| R3{"meta skuid 0<br/>节点 root 流量?"}
    R3 -->|是| OK
    R3 -->|否| R4{"ct state related<br/>且 reply 方向?"}
    R4 -->|是| OK
    R4 -->|否| R5{"ct label 含 accept 位<br/>且 state established,related?"}
    R5 -->|是| OK
    R5 -->|否| R6{"saddr/daddr 命中<br/>@podips-v4/v6 集合?<br/>divertAll 时无条件命中"}
    R6 -->|否| OK2["链尾 policy accept<br/>零用户态开销"]
    R6 -->|是| Q["queue 进 NFQUEUE<br/>由用户态回填判决"]
```

第 5 条短路规则与队列规则的组合是整个设计的性能核心：用户态判决 accept 时会通过 nfqueue 判决选项写入 conntrack 标签（`WithLabel(generateLabelMask(CTLabelAccept))`），此后该连接所有后续包被第 5 条规则在内核直接接受——**用户态只看到每条连接的一个包**。被 `firewallEnforcer` 清除标签的连接会在下一个包上重新入队，这正是严格模式重评估的入口（详见[第 13 页](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)）。

Sources: [controller.go](pkg/dataplane/controller.go#L647-L725)、[controller.go](pkg/dataplane/controller.go#L727-L769)、[controller.go](pkg/dataplane/controller.go#L771-L795)、[controller.go](pkg/dataplane/controller.go#L797-L813)、[controller.go](pkg/dataplane/controller.go#L880-L891)、[controller.go](pkg/dataplane/controller.go#L289-L300)

## divertAll 回退模式与两种模式的性能对比

`divertAll` 时的规则集（测试 golden 输出）与集合模式的差异是全方面的：无集合对象、无集合查找表达式、postrouting 只剩 `queue to 102`。此时链上所有未被短路规则放行的流量都进用户态——包括节点上所有 Pod 与外部之间的全部新连接。这正是 NPA 类评估器声明 `divertAll=true` 的代价：换取"对集群全部流量兜底评估"的语义正确性，放弃集合优化的性能收益。

Sources: [engine.go](pkg/networkpolicy/engine.go#L172-L175)、[controller_test.go](pkg/dataplane/controller_test.go#L345-L374)

| 维度 | 集合优化模式（StandardNetworkPolicy） | divertAll 模式（NPA/iptracker） |
|---|---|---|
| 内核侧过滤成本 | 每包一次集合查找，未命中直接 accept | 每包无条件入队 |
| 用户态负载 | 仅命中集合的新建连接首包 | 所有未被短路规则放行的新建连接首包 |
| 集合成员规模 | 与"被策略选中的本节点 Pod 数"成正比 | 不适用 |
| 语义完备性 | 依赖评估器能枚举管辖 IP | 任何评估器语义都安全 |
| 失效触发 | 任一评估器声明 `divertAll` 即整体降级 | 短路条件不变 |

需要强调的是，即便在 divertAll 模式下，"仅处理新建连接"这第一层设计哲学仍然成立（established + label 短路规则仍在），用户态处理的依然只是每连接首包；集合优化是在此之上叠加的第二层过滤。同时队列本身也做了瘦身：`MaxPacketLen: 128` 意味着只拷贝包头（"only interested in the headers"），GSO 标志避免内核对大包做昂贵的归一化。

Sources: [controller.go](pkg/dataplane/controller.go#L243-L250)、[controller.go](pkg/dataplane/controller.go#L29-L43)

## 工程保障：测试矩阵与生命周期清理

这套同步逻辑的可靠性由四个需要 root/用户命名空间的集成测试背书。`TestNetworkPolicies_SyncRules` 在隔离网络命名空间中实际执行同步，用 `nft list table` 的输出与三组 golden 字符串逐行比对（默认集合模式、divertAll、混合评估器短路降级）。`TestNetworkPolicies_Resync` 则验证在位更新的核心承诺：四种配置变化（不变、新 IP、切到 divertAll、切回）后，表与三条基础链的 handle 必须与同步前完全一致（钩子未重新注册），且最终规则集与"干净表上同步"逐字节等价。

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L244-L418)、[controller_test.go](pkg/dataplane/controller_test.go#L720-L800)

`TestNetworkPolicies_RecreateOnlyWhenRejected` 把遗留表的边界情况参数化为一个 12 行的判定矩阵：基础链的优先级/hook/类型不一致、集合键类型或 flags 不一致、集合被改成 map——这些必须触发重建；而"chain policy 不同"（内核原地更新）、"遗留同名的普通链和集合"（在位同步不动陌生对象）则不触发。`TestNetworkPolicies_RejectedSyncKeepsTable` 是最后的安全网：当另一个进程占用同名表导致内核对在位与重建都返回 EPERM 时，无论重试多少次，既有表的钩子和队列中的包都不受影响。

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L806-L940)、[controller_test.go](pkg/dataplane/controller_test.go#L952-L960)

生命周期层面，`Shutdown` 依据 FailOpen 做出不同抉择：FailOpen 开启时保留规则（队列的 bypass 标志让流量继续通行，升级期间不中断服务）；FailOpen 关闭时必须删除整表（`cleanNFTablesRules` 用幂等的 `DelTable`），否则内核会把包排队到不存在的消费者，形成黑洞。此外 `firewallEnforcer` 也是 `GetManagedIPs` 的消费者——它用同一份 IP 集合过滤 conntrack 表中值得重评估的条目，避免遍历全表做策略计算。

Sources: [controller.go](pkg/dataplane/controller.go#L363-L386)、[controller.go](pkg/dataplane/controller.go#L1092-L1112)、[controller.go](pkg/dataplane/controller.go#L434-L445)

## 小结

ManagedIPs 按需捕获的设计本质是一次**关注点协商**：策略插件通过 `ManagedIPs` 接口向数据面申报自己的管辖范围，数据面将其编译为内核集合查找；无法申报的插件则以 `divertAll` 声明放弃优化换取语义安全，且聚合器用短路语义保证最坏情形优先。规则同步则建立在"单事务原子提交、在位更新优先、重建仅由内核拒绝触发"的纪律之上，使百万级事件流下的每次同步都不会让已注册的 netfilter 钩子失效、不会丢弃队列中等待判决的包。理解这套机制后，建议继续深入：

- 已建立连接如何被严格模式重评估：[conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)
- 同步调度的合并与重试细节：[BoundedFrequencyRunner：事件合并、失败重试与周期性强制的同步模型](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing)
- DNS PREROUTING 链背后的内核 bug：[内核兼容性与陷阱：netfilter bug 1766 与 DNS PREROUTING 钩子修复](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)
- `ManagedIPs` 所在插件契约的完整定义：[PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)