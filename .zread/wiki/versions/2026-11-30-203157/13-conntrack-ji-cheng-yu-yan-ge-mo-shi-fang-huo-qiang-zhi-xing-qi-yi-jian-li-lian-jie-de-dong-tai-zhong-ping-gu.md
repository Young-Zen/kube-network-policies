本文剖析 kube-network-policies 数据面中最精妙的一层设计：**conntrack（连接跟踪）集成**如何让 NFQUEUE 架构从"只看新建连接的首包"扩展为"能在策略变化后重新审判存量连接"。前一章（nftables 规则同步）解决了"哪些流量需要被捕获"的问题；本章解决的是更深层的正确性问题——当 NetworkPolicy 在连接建立之后发生变化时，那条已经绕过用户态评估的连接如何被重新约束。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L43)

## 设计缺口：仅评估新建连接留下的时间窗

NFQUEUE 架构的核心哲学是把网络策略的复杂逻辑从数据面规则中剥离，只在**连接发起时刻**评估一次首包。源码顶部的架构注释直言不讳："network policies are applied ONLY at the time the connection is initiated by whatever the conntrack kernel understand by NEW connection"。这意味着一旦连接被判定放行，其后续所有数据包都由内核 conntrack 的 established 状态直接放行，用户态不再参与——这是性能的来源，也是策略时效性的隐患。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L43)

设想一条长连接（如 API Server 的 watch 流、数据库连接池）：若管理员随后收紧了策略，这条连接在默认语义下将永久豁免于新策略。`Config.StrictMode` 字段的注释给出了本项目对此的回答——"enforce network policies also on established connections"，而 `--strict-mode` 命令行旗标的描述更直白："If set, changes to network policies also affect established connections"。注意该旗标**默认为 true**，即动态重评估是出厂即开启的行为。

Sources: [controller.go](pkg/dataplane/controller.go#L61-L69)、[cmd.go](pkg/cmd/cmd.go#L40-L49)、[main.go](cmd/kube-network-policies/standard/main.go#L78-L83)

严格模式的实现不依赖内核对既有连接的批量重放，而是构建了一个精巧的**标签-重捕-重判**循环：用户态判决时在 conntrack 条目上写入一个"已批准"标签位，内核据此放行 established 流量；策略变化时由一个独立的防火墙执行器（firewall enforcer）扫描 conntrack 表，摘除不再合法连接的标签位，使其下一个数据包重新落入队列接受审判。整个循环涉及三个 conntrack 基元，下面逐一拆解。

## conntrack 集成的三个基元

### 基元一：CtInfo——内核连接状态随包下发

nfqueue 队列在创建时以 `NfQaCfgFlagConntrack` 旗标配置（与 `NfQaCfgFlagGSO` 一并设置），这让内核在每个被队列的包上附带 `NFQA_CT_INFO` 属性，其值正是内核 `ip_conntrack_info` 枚举。`conntrack.go` 中以常量形式固化了这一契约，并注明出处为内核头文件 `nf_conntrack_common.h`。

Sources: [controller.go](pkg/dataplane/controller.go#L229-L250)、[conntrack.go](pkg/dataplane/conntrack.go#L109-L125)

两个布尔判定函数 `isReply` 与 `isEstablished` 精确镜像了内核宏的语义：`isReply` 复刻 `CTINFO2DIR()`（ctinfo ≥ IP_CT_IS_REPLY 即为应答方向），`isEstablished` 则识别 `IP_CT_ESTABLISHED`（0）与 `IP_CT_ESTABLISHED_REPLY`（3）两个值——即"该包不是打开这条连接的那个包"。下表汇总了代码实际消费的状态值：

| ctinfo 值 | 内核常量 | 语义 | 数据面的消费方式 |
|---|---|---|---|
| 0 | `IP_CT_ESTABLISHED` | 已建立连接的原始方向包 | `Established=true`，按当前包方向评估 |
| 2 | `IP_CT_NEW` | 新建连接首包 | `Established=false`，常规评估 |
| 3 | `IP_CT_ESTABLISHED_REPLY` | 已建立连接的应答方向包 | `Established=true` 且需方向归一化 |
| ≥3（其余） | 含 `IP_CT_RELATED_REPLY` 等 | 应答/相关方向 | `isReply()` 返回 true，触发 Reverse |

Sources: [conntrack.go](pkg/dataplane/conntrack.go#L127-L140)

### 基元二：conntrack label——128 位位图上的"已批准"位

conntrack 条目携带一个 16 字节（128 位）的标签位图，本项目将其中一位用作"该连接已被策略放行"的持久标记。三个位操作辅助函数构成这一基元：`generateLabelMask` 生成单比特置位的掩码，`hasLabelBit` 检测标签位，`clearLabelBit` 摘除标签位并返回新副本（不修改原切片）。位布局采用 **Big Endian 128-bit** 约定——最高有效字节位于切片索引 0，这与 nftables 调试输出中的序列化格式一致，并有专门的表驱动测试逐一验证（位 10、位 63/64 边界、位 127、越界值等八个用例）。

Sources: [conntrack.go](pkg/dataplane/conntrack.go#L55-L107)、[conntrack_test.go](pkg/dataplane/conntrack_test.go#L13-L85)

标签位的编号由 `Config.CTLabelAccept` 配置，默认值 100，且被 `Validate()` 约束在 1–127 区间——这与内核 conntrack 标签扩展的 128 位容量直接对应。选位自由还有现实意义：注释中留有 TODO，承认内核对"设置 label 是否会清除既有全部标签"的行为尚不完全明确，因此选一个冷僻位可降低与系统中其他 conntrack 标签使用者的冲突面。

Sources: [controller.go](pkg/dataplane/controller.go#L67)、[controller.go](pkg/dataplane/controller.go#L79-L97)、[controller.go](pkg/dataplane/controller.go#L289-L296)

### 基元三：PacketFromFlow——把流表项适配为策略引擎的输入

策略引擎的评估契约以 `network.Packet` 为输入，而防火墙执行器面对的是 `netlink.ConntrackFlow` 流表项。`PacketFromFlow` 完成这一转换：以 Forward 元组构造源地址/端口，以 Reverse 元组构造目的地址/端口，并强制标注 `Established: true`。由于 flow 是双向记录，转换出的包天然处于连接的**原始发起方向**，无需再做方向归一。未知协议族或传输协议（如 ICMP）会以日志告警并返回 nil，由调用方跳过。

Sources: [conntrack.go](pkg/dataplane/conntrack.go#L23-L53)

## 内核侧：由 ct label 与 ct state 构成的快速通道

postrouting 基础链中，规则顺序本身就是设计：在到达 queue 规则**之前**，先由若干条白名单规则消化掉不应进入用户态的流量。与 conntrack 集成直接相关的有四组，其协作关系如下表：

| 规则（nftables 语义） | 位置 | 作用 |
|---|---|---|
| `meta skuid 0 ct direction original ct label set X accept` | postrouting | 节点 root 进程发起的连接直接放行并写入 accept 标签，使套接字消亡后的 TIME_WAIT/孤儿 FIN 包（无属主 uid）可被 established 规则放行 |
| `meta skuid 0 accept` | postrouting | root 属主服务器的应答包放行，**刻意不写标签**——避免把执行器刚摘除标签的连接重新标记 |
| `ct state related ct direction reply accept` | postrouting | ICMP 错误与 reject 的 TCP RST 无套接字且与未确认的 conntrack 条目共享，nfqueue 会拒绝入队（`nf_ct_drop_unconfirmed`），故免评估放行 |
| `ct label X state established,related accept` | postrouting | **核心快速通道**：带 accept 标签的已建立连接流量在内核直接放行，不再进队列 |

Sources: [controller.go](pkg/dataplane/controller.go#L727-L795)、[controller.go](pkg/dataplane/controller.go#L797-L813)

这套规则序列揭示了一个关键的机制不对称：postrouting 链的 queue 规则**没有** `ct state new` 限制（只按 podips 集合匹配），因此任何不带标签的包——无论新建还是"标签刚被摘除的存量连接"——都会落入队列。而 input 链则显式限定 `ct state new` 才入队。这一差异正是严格模式循环得以闭合的通道：标签摘除后，连接的下一个包（哪怕是应答方向的包）也能在 postrouting 被重新捕获。input 链源码注释坦诚了这一限制的来历："TODO: investigate why if we process not only new, e2e tests start failing"。

Sources: [controller.go](pkg/dataplane/controller.go#L815-L878)、[controller.go](pkg/dataplane/controller.go#L893-L961)

还有一个容易被忽略的规则：事务末尾那条"假条目"规则无条件向 conntrack 写入标签掩码。注释解释其存在理由——内核只在存在 `ct label` 规则时才为条目分配标签扩展存储，若缺少这条规则，netlink 设置标签的操作会以 `ENOSPC` 失败。这条规则只在队列被 bypass 时命中（如 fail-open 场景），正常路径上快速通道规则先行放行。

Sources: [controller.go](pkg/dataplane/controller.go#L880-L891)

整个"快速通道 vs 重捕重判"的分岔可用下图概括（前置知识：queue 规则将命中包送入 NFQUEUE 用户态队列等待判决）：

```mermaid
flowchart TD
    PKT[数据包到达 postrouting 链] --> Q1{带 accept 标签且<br/>ct state established/related?}
    Q1 -->|是| FAST[内核直接 accept<br/>不经用户态]
    Q1 -->|否| NFQ((NFQUEUE))
    NFQ --> CB[用户态回调<br/>读取 NFQA_CT_INFO]
    CB -->|应答方向| REV["Reverse() 换向<br/>按原始发起方向评估"]
    CB -->|原始方向| EVAL[PolicyEngine 评估流水线]
    REV --> EVAL
    EVAL -->|accept| LAB["判决回注 + WithLabel<br/>写入 CTLabelAccept 位"]
    EVAL -->|deny| DROP[丢弃]
    LAB -.->|后续包命中快速通道| FAST
```

## 用户态：判决回调中的方向归一与标签写入

数据包回调函数是 conntrack 信息的第一消费者，处理逻辑分三步。第一步回填状态：`packet.Established = isEstablished(a.CtInfo)`——`Packet` 结构体的文档特意说明，该标志不携带于包字节本身，完全由数据面从 conntrack 信息注入。第二步方向归一：若 `isReply` 为真，调用 `packet.Reverse()` 交换源目地址与端口。回调处的注释阐明了动机：不带标签的存量连接会在下一个包（可能是应答包）被送入队列，而**网络策略作用于连接而非单个包**，因此必须按连接当初发起的方向评估——内核中的原始包不被修改，仅修改解析出的副本。

Sources: [controller.go](pkg/dataplane/controller.go#L252-L287)、[packet.go](pkg/network/packet.go#L53-L59)、[packet.go](pkg/network/packet.go#L91-L99)

第三步是判决与标签写入：评估放行时，通过 `SetVerdictWithOption` 回注判决并附加 `nfqueue.WithLabel(generateLabelMask(CTLabelAccept))`，让内核在该连接的 conntrack 条目上置位；拒绝则回注 drop。自此连接进入快速通道，直到防火墙执行器再次摘除标签。

Sources: [controller.go](pkg/dataplane/controller.go#L289-L305)

## 严格模式防火墙执行器：firewallEnforcer 的算法解剖

执行器以独立的 `BoundedFrequencyRunner`（名为 `kube-network-policies-firewall-enforcer`）驱动，仅当 `StrictMode` 开启时创建并启动循环。其节流参数与规则同步 Runner 形成了刻意的对比，下表并列呈现：

| Runner | minInterval | retryInterval | maxInterval | 职责 |
|---|---|---|---|---|
| `syncRunner`（规则同步） | 1s | 1s | 1h | 合并 Pod/策略变更事件，提交 nftables 事务 |
| `connRunner`（防火墙执行器） | 30s | 15s | `FirewallEnforcerMaxInterval`（1h） | 列举 conntrack 表并重评估存量连接 |

Sources: [controller.go](pkg/dataplane/controller.go#L129-L164)、[controller.go](pkg/dataplane/controller.go#L56-L59)、[controller.go](pkg/dataplane/controller.go#L217-L221)

执行器的触发时机有两条：策略引擎状态变化触发的 `syncCallback` 会同时 `Run()` 两个 Runner（这是"策略变化后动态重评估"的主入口）；以及 `maxInterval` 保证的无事件周期性兜底。30 秒的 minInterval 注释明言是为了"避免列举 conntrack 条目造成过载"——全表列举是本环节最昂贵的操作。

Sources: [controller.go](pkg/dataplane/controller.go#L155-L161)

`firewallEnforcer` 的实现是一条四级过滤管线。它首先以 `FAMILY_ALL` 列举整个 conntrack 表，然后逐条流应用过滤：**第一级**跳过没有 accept 标签位的流——注释点明理由，这类连接的下一个包本来就会被送入队列，无需处理；**第二级**只保留 TCP/UDP/SCTP 三种协议，且 TCP 流必须处于内核 conntrack 的 `TCP_CONNTRACK_ESTABLISHED` 状态；**第三级**是受管 IP 判定——`divertAll` 模式下全量评估，否则要求 Forward 流的源 IP 或 Reverse 流的源 IP 命中受管 IP 集合，注释特别指出选这两个位置是因为在 Service DNAT 场景下它们才是 Pod 侧的地址。

Sources: [controller.go](pkg/dataplane/controller.go#L414-L474)

通过过滤的流经 `PacketFromFlow` 转换为原始方向的 Packet，交给与在线数据包完全相同的 `PolicyEngine.EvaluatePacket` 评估——这保证了存量连接与新连接遵循**同一条策略语义**。评估仍被允许的连接原样保留；不再被允许的连接则执行循环的关键一步：`clearLabelBit` 摘除标签位，再以 `netlink.ConntrackUpdate` 将修改写回内核条目。函数文档字符串将其意图表述为"让不再被允许的连接重新进入队列处理"，实现上采用的是更新条目清位而非删除条目。标签位消失后，快速通道规则不再命中，该连接的下一个数据包（任一方向）在 postrouting 落入队列，被重新判决：仍允许则重获标签，已被禁止则被丢弃——动态重评估由此闭合。

Sources: [controller.go](pkg/dataplane/controller.go#L476-L503)

```mermaid
flowchart TD
    TRG["策略变更 syncCallback<br/>或周期性兜底"] --> LIST["netlink.ConntrackTableList<br/>FAMILY_ALL 全量列举"]
    LIST --> F1{accept 标签位已置位?}
    F1 -->|否| SKIP[跳过：下一个包本就会进队列]
    F1 -->|是| F2{TCP/UDP/SCTP<br/>且 TCP 处于 ESTABLISHED?}
    F2 -->|否| SKIP
    F2 -->|是| F3{涉及受管 IP?<br/>divertAll 或集合命中}
    F3 -->|否| SKIP
    F3 -->|是| CV["PacketFromFlow<br/>Established=true，原始方向"]
    CV --> EV[PolicyEngine.EvaluatePacket]
    EV -->|仍被允许| KEEP[保留：快速通道继续生效]
    EV -->|不再被允许| CLR["clearLabelBit<br/>+ netlink.ConntrackUpdate"]
    CLR --> REENQ[下一个包落入队列<br/>按原始方向重新判决]
```

## 预存在连接：无标签连接的天然处理路径

严格模式之外还有一个必答题：控制器启动**之前**就已存在的连接怎么办？它们从未经过队列，自然也没有标签。答案藏在前述机制的组合里：无标签 established 连接的下一个包会直接落入 postrouting 队列，回调识别出 `Established=true`（必要时 `isReply` 换向），按原始方向完成首次评估后补写标签。skuid 规则的注释从另一角度佐证了这一路径的必然性——代理启动前建立的连接不可能有标签，因为"内核只在 ct label 规则加载期间才分配标签扩展"，若无后续放行路径，这些连接的每个包都会被永久排队。

Sources: [controller.go](pkg/dataplane/controller.go#L737-L743)

集成测试对这一场景做了显式压验证：测试在控制器启动前先用独立 nftables 表激活 conntrack（模拟 kube-proxy/CNI 已占用的真实节点环境，且不使用标签扩展），再建立四条 TCP 连接，随后才启动控制器。测试特别断言了 `firewallEnforcer` 在面对这些预存在连接时"must not fail with ENOSPC"——这正是"假条目"规则防御的故障模式在现实中的显影。

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L1088-L1121)、[controller_test.go](pkg/dataplane/controller_test.go#L1250-L1261)

## 与 DNS FQDN 策略的协同：Established 标志的下游消费

`Established` 标志不止服务于数据面自身，它还沿策略引擎一路传递到 DNS 域名缓存，构成严格模式的第二个正确性支柱。`DomainResolver` 接口契约明文记载了语义："A new connection matches while the TTL of the answer has not expired. An established connection also matches an expired answer"——即 DNS 记录过期只阻断**新**连接，存量连接凭 `Established=true` 继续匹配，这正是 NPEP-133 对 FQDN 策略的要求。

Sources: [interfaces.go](pkg/api/interfaces.go#L16-L24)

这一契约在域名缓存中的落地依赖双向协作。`containsIP(domain, ip, established)` 对 established 连接豁免过期检查，且每次匹配都会刷新 `retainUntil`；`ipEntry` 的文档说明了闭环的最后一环——"an entry stays as long as the firewall enforcer finds connections that depend on it"。换言之，垃圾回收的留存窗口与防火墙执行器的扫描形成共生：只要执行器还能在 conntrack 表中找到依赖该 DNS 条目的连接，条目就不会被清除，重评估时这条连接仍能匹配到它的域名来源。

Sources: [domainmap.go](pkg/dns/domainmap.go#L79-L100)、[domainmap.go](pkg/dns/domainmap.go#L15-L25)、[dnsagent.go](pkg/dns/dnsagent.go#L259-L262)

若缺少这一协同，严格模式反而会制造新的正确性问题：防火墙执行器把存量连接按当前策略重判时，FQDN 规则若已因 TTL 过期而失配，连接会被误杀。集成测试专门验证了这一点——所有预存在连接的每个被评估包都断言 `Established=true`，其注释直接引用了该问题的修复动机。

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L1335-L1349)

## 测试如何验证动态重评估

两组在非特权用户命名空间中运行的集成测试（需要 `CLONE_NEWNET` 隔离）端到端地验证了本章的全部机制。`TestController_ExistingConnections` 覆盖存量连接场景：先于控制器建立的四条连接，在 Pod 被隔离并执行 `firewallEnforcer` 后，允许的连接继续双向通行（含服务端先发数据的 watch 场景），被拒的连接在**原始与应答两个方向**都超时——证明标签摘除后无方向豁免。第二阶段进一步验证标签重写循环：对已打标签的连接切换为 deny-all 并运行执行器摘标签，再恢复放行，断言下一个应答包确实被重新送入队列、按原始方向（`Established=true`）评估并重新放行。

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L1088-L1093)、[controller_test.go](pkg/dataplane/controller_test.go#L1153-L1161)、[controller_test.go](pkg/dataplane/controller_test.go#L1263-L1307)、[controller_test.go](pkg/dataplane/controller_test.go#L1309-L1333)、[controller_test.go](pkg/dataplane/controller_test.go#L1351-L1397)

`TestController_NodeInitiatedConnectionClose` 则守护快速通道的**负向边界**：在默认启用 skuid 旁路的配置下，节点 root 进程发起的连接被直接放行并打标，客户端主动关闭后，断言 TIME_WAIT 阶段的尾随 ACK 在 50 毫秒观察窗内**零入队**——证明标签机制确实让内核态消化了连接残骸，而不是把它们倾泻给用户态。

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L1399-L1437)、[controller_test.go](pkg/dataplane/controller_test.go#L1499-L1507)

## 配置、边界与运维要点

严格模式的配置入口极少：`--strict-mode`（默认 true）经各二进制变体的 main 函数装配进 `dataplane.Config.StrictMode`；`CTLabelAccept` 仅暴露为代码级配置（默认 100，校验 1–127），命令行不直接开放。对运维者而言，理解其**最终一致性语义**至关重要：从策略变更到执行器实际扫描存量连接，存在最长约 30 秒的 minInterval 合并窗口，加上全表列举的耗时，期间存量连接仍按旧策略通行——这是为避免 conntrack 列举过载而做出的显式权衡，而非缺陷。

Sources: [cmd.go](pkg/cmd/cmd.go#L48)、[main.go](cmd/kube-network-policies/standard/main.go#L78-L83)、[controller.go](pkg/dataplane/controller.go#L141-L152)

评估范围同样存在明确边界：执行器只处理 TCP/UDP/SCTP 且 TCP 必须处于 ESTABLISHED 状态的连接，ICMP 等协议由 related 状态的内核白名单规则兜底；非 TCP 协议（如 UDP）没有连接状态机判定，凡带标签即参与重评估。若需观测执行器的运行足迹，可关注其独立日志名 `firewall-enforcer` 输出的开始/完成日志（含 `nflows` 与耗时），指标体系本身则集中于队列健康度。

Sources: [controller.go](pkg/dataplane/controller.go#L454-L464)、[controller.go](pkg/dataplane/controller.go#L419-L432)、[metrics.go](pkg/dataplane/metrics.go#L42-L64)

## 小结与延伸阅读

conntrack 集成把"连接"而非"包"提升为策略执行的基本单位：CtInfo 提供方向与状态语义，128 位标签位图提供跨内核/用户态的批准状态持久化，防火墙执行器在策略变化时驱动"摘标签→重入队→重判决"的动态重评估循环。它与规则同步机制互为表里——若想理解标签快速通道规则与 queue 规则如何在同一事务中共存，请阅读 [nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)；执行器所依赖的节流模型在 [BoundedFrequencyRunner：事件合并、失败重试与周期性强制的同步模型](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing) 中展开；Established 标志与 DNS 缓存的完整协作链路详见 [DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi)。作为背景衔接，建议先回顾 [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue) 与 [命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)，后续的测试方法论则见 [单元测试与基准测试：引擎、数据面与域名缓存的测试策略](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lue)。