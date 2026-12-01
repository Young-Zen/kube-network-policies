当策略以**域名**而不是 IP 表达时，策略引擎面临一个根本矛盾：包过滤工作在 IP 层，而 DNS 解析发生在策略评估之外。`kube-network-policies` 的解法不是做一个 DNS 代理或递归解析器，而是一个**旁路嗅探器**：用独立的 nftables 表把途经节点的 DNS 应答（UDP 源端口 53）送入专用 nfqueue，解析出"域名 → IP"映射后存入内存 radix 树，供 ClusterNetworkPolicy 的 `domainNames` 匹配项在评估出向流量时反查。本页解析该组件的捕获链路、缓存数据结构、以及围绕 NPEP-133 定义的 TTL 过期语义——过期记录**只拦截新连接，不断开既有连接**——直至缓存条目在 gc 中的保留与回收策略。组件本身位于 `pkg/dns`，仅随 ClusterNetworkPolicy 变体（npa-v1alpha2、npa-v1beta1）启动。

Sources: [clusternetworkpolicy.md](site/content/docs/concepts/clusternetworkpolicy.md#L66-L91), [dnsagent.go](pkg/dns/dnsagent.go#L29-L49)

## 设计动因：为什么策略引擎需要"看见"DNS

NPEP-133（FQDN Egress Selector）允许 ClusterNetworkPolicy 的 egress peer 写 `domainNames: ["blog.kubernetes.io", "*.k8s.io"]`，但内核 nftables 只能对 IP/CIDR 匹配——域名与 IP 之间没有任何协议层绑定。若策略引擎自己发起 DNS 查询（主动解析），会引入查询时序、缓存一致性等新问题，且无法覆盖 Pod 实际使用的解析路径（search domain、每次查询可能得到不同答案）。因此本仓库选择**被动学习**：Pod 的 DNS 查询照常发出，agent 在应答包回程路径上镜像一份并解析，把答案交给缓存；策略评估时用 `ContainsIP(domain, ip)` 反查"这个 IP 是否是这条域名最近解析出来的"。这是一种经验性的、以观测代替解析的设计，代价是 agent 只认识"本节点曾经看到过应答"的域名。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L200-L204), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L235-L236)

值得注意的是，这一能力与标准 Kubernetes NetworkPolicy 无关——标准 API 没有 `domainNames` 字段，DNS 缓存只服务于 ClusterNetworkPolicy 的 Admin/Baseline 两级评估器，因此两个 npa 变体的 `main` 在构建评估器流水线之前就启动了 `DomainCache`，并把同一个实例同时注入 Admin 与 Baseline 两级 CNP 评估器（共享一份缓存）。CNP 变体启用时数据面本就以 `divertAll = true` 将全部流量送入用户态，这也保证了带 `domainNames` 的策略能对每个出向包执行域名反查。

Sources: [npa-v1beta1/main.go](cmd/kube-network-policies/npa-v1beta1/main.go#L184-L216), [npa-v1alpha2/main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L184-L201), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L61-L65)

## 组件总览与数据流

整个 FQDN 子系统由四个协作单元组成：内核中的专用 nftables 表与 nfqueue 完成捕获；`DomainCache.Run` 驱动队列回调做 DNS 解析；`domainMap`（radix 树）承担存储与 TTL/gc；`api.DomainResolver` 接口把缓存接入策略评估路径。下图是模块间的完整数据流：

```mermaid
flowchart LR
    subgraph Kernel["内核 (nftables)"]
        NF["postrouting 基链<br/>表: kube-network-policies-dnscache<br/>匹配 UDP 源端口 53"]
        Q["nfqueue 队列 QueueID+1"]
    end
    subgraph PkgDNS["pkg/dns"]
        DC["DomainCache.Run<br/>(nfqueue 回调 + 30s ticker)"]
        HP["handleDNSPacket<br/>(dnsmessage 解析, 取最小 TTL)"]
        DM["domainMap<br/>(反向域名 radix 树 + gc)"]
    end
    subgraph Policy["策略评估路径"]
        DR["api.DomainResolver<br/>ContainsIP(domain, ip, established)"]
        CNP["CNP 评估器<br/>domainNames peer 匹配"]
        FE["严格模式 firewallEnforcer<br/>(conntrack 重评估)"]
    end
    NF --> Q --> DC --> HP --> DM
    CNP -->|"查询"| DR -->|"读 + 刷新 retainUntil"| DM
    FE -->|"Packet.Established=true"| CNP
```

| 组件 | 位置 | 职责 |
|---|---|---|
| `DomainCache` | `pkg/dns/dnsagent.go` | 管理 nftables 表、打开 nfqueue、解析 DNS 应答、周期 gc |
| `domainMap` | `pkg/dns/domainmap.go` | 反向域名 radix 树，每条 IP 记录带 `expires`/`retainUntil` |
| nftables 表 `kube-network-policies-dnscache` | 内核（inet family） | postrouting 钩子捕获 UDP 源端口 53 的应答包 |
| 专用 nfqueue（`QueueID + 1`） | 内核/用户态 | 与主策略队列隔离，DNS 包处理失败不影响策略路径 |
| `api.DomainResolver` | `pkg/api/interfaces.go` | 评估器消费缓存的唯一契约 |
| CNP 评估器 `domainResolver` 字段 | `plugins/npa-v1beta1`、`npa-v1alpha2` | 在 `evaluateClusterEgress` 中对 `DomainNames` peer 反查 |

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L55-L69), [domainmap.go](pkg/dns/domainmap.go#L29-L33), [interfaces.go](pkg/api/interfaces.go#L16-L24), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L31-L46)

应答包的完整旅程是：Pod 向 CoreDNS 发起 A/AAAA 查询 → 应答离开节点时命中 postrouting 规则被复制进队列 QueueID+1 → `DomainCache` 的队列回调解析 DNS 载荷并写入缓存 → `SetVerdict(accept)` 将原包原样放行（DNS 流量本身永不被该组件改变命运）。

```mermaid
sequenceDiagram
    participant Pod as Pod (dev ns)
    participant DNS as CoreDNS
    participant Kernel as nftables postrouting
    participant Agent as DomainCache (QueueID+1)
    participant Cache as domainMap (radix 树)
    participant CNP as CNP 评估器

    Pod->>DNS: DNS 查询 (A / AAAA)
    DNS->>Kernel: DNS 应答 (UDP src 53, 含 TTL)
    Kernel->>Agent: 复制进 nfqueue QueueID+1
    Agent->>Agent: dnsmessage 解析问题与应答记录
    Agent->>Cache: add(域名, IPs, minTTL)
    Agent->>Kernel: SetVerdict(accept) 放行原包
    Note over Kernel: 应答继续返回 Pod
    Pod->>Pod: 发起 TCP 连接 (目的 IP)
    Pod->>CNP: 出向包进入策略流水线
    CNP->>Cache: ContainsIP("server.prod...", dstIP, established)
    Cache-->>CNP: true → Accept / false → 继续后续规则
```

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L100-L121), [dnsagent.go](pkg/dns/dnsagent.go#L264-L355)

## 数据面捕获：独立的 nftables 表与专用 nfqueue

`DomainCache` 在独立的表 `kube-network-policies-dnscache`（inet family）里建一条 postrouting 基链（`ChainPriorityLast`，链策略 accept），规则依次匹配 L4 协议为 UDP、传输层头前两字节等于 53，然后打计数器并把包送入 `expr.Queue{Num: nfQueueID, Flag: QueueFlagBypass}`。**没有监听者时 Bypass 让内核直接放行**——即 DNS 缓存崩溃不会吞掉集群的 DNS；队列本身还启用了 `NfQaCfgFlagGSO + NfQaCfgFlagFailOpen` 标志、最大包长 1232 字节（EDNS 常用安全值）、队列深 1024、写超时 100ms，进一步保证 DNS 路径的可用性。选择 postrouting 而非 prerouting 意味着捕获的是**经过 DNAT 后的应答**，与主数据面处理 DNS 的 PREROUTING 竞态修复（见 [内核兼容性与陷阱](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)）互不干扰。

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L30-L53), [dnsagent.go](pkg/dns/dnsagent.go#L202-L231), [dnsagent.go](pkg/dns/dnsagent.go#L82-L89)

规则同步采用"原地更新优先、重建兜底"的策略：`syncRules` 先 `FlushTable` 保留基链（钩子注册不中断），只有当内核因旧版本残留的链定义不同而拒绝事务（netlink rejection）时，才在同一事务内 `DelTable + AddTable` 重建。这个顺序经过精心设计——`Run` 在**打开队列之前**先同步规则，因为重建基链会让内核丢弃该 netns 中所有 nfqueue 里等待的包，先同步可以保证丢掉的绝不会是自己的队列中的包。`Run` 的主循环每 30 秒（`expireTimeout`）做一次规则重同步与 `cache.gc()`，形成捕获、回收一体化的周期。

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L71-L152), [dnsagent.go](pkg/dns/dnsagent.go#L154-L179)

## DNS 应答解析：宽松接收、严格筛选

`handleDNSPacket` 对入队包做双重防线：先做与现实约束一致的健全性检查（必须是 UDP 且源端口 53，载荷不超过 1232 字节），再用 `golang.org/x/net/dns/dnsmessage` 的流式 Parser 解析。解析阶段遵循"只关心 A/AAAA、只支持单问题"的原则：问题数大于 1（规范允许但极少实现）直接放弃；问题类型非 A/AAAA（如 TXT、SRV）静默返回；应答区遍历中，A 记录取 `r.A[:]`、AAAA 记录取 `r.AAAA[:]`，其他类型 `SkipAnswer` 跳过。域名从 Question 的 `q.Name.String()` 获得，去除尾点后连同 IP 列表与 TTL 交给缓存，且**只有解析出至少一个 IP 才写入**（空答案，例如 NXDOMAIN 附带记录，不产生条目）。

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L264-L310), [dnsagent.go](pkg/dns/dnsagent.go#L310-L355)

TTL 的取法是应答区所有 A/AAAA 记录的**最小值**——保守策略，只要有一条记录即将过期，整组映射就按最短寿命处理；TTL 为 0 的记录交给 `add` 的默认逻辑回退到 30 秒。单元测试通过 `dnsmessage.Builder` 构造含 IP/UDP/DNS 三层头部的原始报文验证这一路径，覆盖 IPv4 与 IPv6 两种答案。

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L342-L354), [dnsagent_test.go](pkg/dns/dnsagent_test.go#L158-L190)

## 缓存数据结构：反向域名的 radix 树

缓存的存储选型由查询模式决定：策略里写的是完整域名或 `*.example.com` 通配符，查询要问的是"这个 IP 是否由这条域名解析而来"。为了支持通配符，`domainMap` 把域名**反转**后（`www.example.com` → `com.example.www`）存入 `go-radix` 基数树，于是前缀树天然匹配域名后缀——策略里的通配符 `*.example.com` 反转成 `com.example.*`，查询时剥掉尾部 `*` 对树做 `WalkPrefix`，即可在 O(前缀长度) 内遍历所有被观测过的子域名。树中每个键挂一个 `ipEntries`（IP 字符串 → `ipEntry`），`ipEntry` 是理解 TTL 语义的核心：

| 字段 | 含义 | 谁在写 |
|---|---|---|
| `expires` | DNS 应答 TTL 的到期时刻，**新连接**的匹配窗口 | `add()` 在收到新应答时刷新 |
| `retainUntil` | 过期后条目的保留截止时刻，服务于**既有连接** | `containsIP()` 每次命中刷新为 `now + staleRetention` |

Sources: [domainmap.go](pkg/dns/domainmap.go#L15-L33), [domainmap.go](pkg/dns/domainmap.go#L35-L42), [domainmap.go](pkg/dns/domainmap.go#L102-L119)

```mermaid
stateDiagram-v2
    [*] --> Active: add(域名, IPs, TTL)<br/>expires = now + clamp(TTL)
    Active --> Active: 新查询刷新 expires<br/>retainUntil 保持不变
    Active --> Expired: now > expires
    Expired --> Expired: 既有连接命中<br/>retainUntil = now + staleRetention(2h)
    Expired --> [*]: 最后一次命中后 staleRetention 到期<br/>gc 重建树时删除
    note right of Expired: 新连接在 Expired 状态<br/>不再匹配 (expires 已过)
```

写入路径 `add` 对 TTL 做两级钳制：TTL 为 0 回退到 `expireTimeout`（30 秒，与 node-local DNS 缓存的 Corefile 取值一致），上限 `maxTTL` 300 秒——即使权威服务器返回 86400 秒的记录，策略语义上最多信任 5 分钟。刷新已有条目时只更新 `expires`，**刻意不动 `retainUntil`**：保留窗口的起点必须锚定在"最后一次被连接使用"，而不是"最后一次被查询"，否则一次无人使用的重新解析就能让该 IP 在策略里多活两小时。

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L32-L35), [domainmap.go](pkg/dns/domainmap.go#L44-L77), [domainmap_test.go](pkg/dns/domainmap_test.go#L227-L254)

## NPEP-133 过期语义：过期只拦新连接，不断既有连接

`api.DomainResolver` 接口的文档就是这个语义的规范文本：**新连接在 TTL 未过期时匹配；既有连接即使答案已过期也匹配——DNS 记录的过期只阻止新连接到该 IP，并保住已建立的连接**。这不是一个"锦上添花"的宽容策略，而是严格模式下的必需品：严格模式的防火墙执行器（firewall enforcer）会在每次数据面同步后重新评估 conntrack 中的已接受连接，如果域名缓存按朴素逻辑"TTL 过了就查不到"，enforcer 会因 `domainNames` peer 匹配失败而清除 accept 标签、掐断连接——尽管策略本身没有任何变化（对应 issue #439）。因此包 evaluation 路径引入了 `established` 参数：数据面从 conntrack 的 CtInfo 判定包属于已建立连接后，缓存允许其匹配已过期的条目。

Sources: [interfaces.go](pkg/api/interfaces.go#L16-L24), [domainmap.go](pkg/dns/domainmap.go#L79-L100), [commit 524e381](https://github.com/kubernetes-sigs/kube-network-policies/commit/524e381)

`containsIP` 的实现把这个语义编码成四行核心逻辑：条目不存在 → 不匹配；非既有连接且 `expires` 已过 → 不匹配（**新连接被过期记录拦截**）；否则匹配成功，并刷新 `retainUntil = now + staleRetention`。`staleRetention` 取 `2 × FirewallEnforcerMaxInterval`（即 2 小时）：enforcer 两次运行之间的最长间隔是 1 小时，保留窗口取其两倍，保证只要还有连接在依赖这条记录，每次 enforcer 运行都会命中并续期，记录就活着；一旦最后的连接关闭，2 小时后 gc 必然回收。保留窗口的下限设计同样重要——单位测试验证了"过期后从未被任何连接使用过的条目"在过期时立即消失，不会因保留机制而滞留。

Sources: [domainmap.go](pkg/dns/domainmap.go#L84-L100), [dnsagent.go](pkg/dns/dnsagent.go#L36-L44), [controller.go](pkg/dataplane/controller.go#L56-L59), [domainmap_test.go](pkg/dns/domainmap_test.go#L194-L218)

gc 在互斥锁内重建整棵树：遍历所有条目，仅保留 `expires` 或 `retainUntil` 尚在未来的 IP 记录，空域名节点整枝删除。选"重建"而非"逐个删除"是 radix 树场景下的常见取舍——遍历频率只有每 30 秒一次，重建换来无碎片、无悬挂空节点的简单不变量。

Sources: [domainmap.go](pkg/dns/domainmap.go#L132-L158)

## 与策略引擎的集成：DomainResolver 契约与 CNP 评估器

评估器从不接触 `domainMap` 内部，只依赖 `api.DomainResolver` 接口的单一方法 `ContainsIP(domain string, ip net.IP, established bool) bool`——这是典型的**接口隔离**：`pkg/networkpolicy` 与 `pkg/api` 不 import `pkg/dns`，依赖箭头从插件指向接口，测试中用 `FuncDomainResolver` 闭包替代真实缓存（例如模拟"答案已过期但仅既有连接可匹配"的 resolver）。`DomainCache` 通过实现该方法满足接口，接口文档注释与 NPEP-133 的过期语义逐字对应，使契约不依赖阅读实现即可理解。

Sources: [interfaces.go](pkg/api/interfaces.go#L16-L24), [dnsagent.go](pkg/dns/dnsagent.go#L259-L262), [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L39-L46)

消费点在 CNP 评估器的 `evaluateClusterEgress`：遍历规则的 `to` peers，`Namespaces`/`Pods`/`Nodes`/`Networks` 各自按标签、节点地址、CIDR 匹配，最后对 `DomainNames` 逐个调用 `domainResolver.ContainsIP(string(domain), dstIP, established)`，命中即返回该规则的 Action（Accept/Deny/Pass 映射为 `VerdictAccept/VerdictDeny/VerdictNext`）。域名匹配是按**规则列表顺序**短路返回的——这意味着一个策略里"先 allow 域名、后 deny 0.0.0.0/0"的排序有真实语义，e2e 测试正是利用这一点构造"仅域名可达"的隔离环境。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L142-L210), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L307-L320), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L116-L170)

`established` 标志从内核到缓存的传递链路值得单独拆解：主数据面在 nfqueue 回调里用 `isEstablished(a.CtInfo)` 判定包的 conntrack 方向状态并写入 `Packet.Established`；严格模式的 enforcer 用 `PacketFromFlow` 把 conntrack flow 还原为评估用包时无条件标记 `Established: true`；`Packet.Reverse()`（用于应答方向按原始方向重评）不触碰该标志。三个入口殊途同归，最终都汇入 `EvaluateEgress → evaluateClusterEgress → ContainsIP` 的第三参数。

```mermaid
flowchart TD
    CT["conntrack CtInfo<br/>(IP_CT_ESTABLISHED / REPLY)"] -->|"isEstablished()"| P1["nfqueue 包<br/>Packet.Established"]
    FLOW["conntrack flow 条目"] -->|"PacketFromFlow()<br/>无条件 true"| P2["enforcer 评估包<br/>Established=true"]
    P1 --> ENG["PolicyEngine.EvaluatePacket"]
    P2 --> ENG
    ENG -->|"Reverse() 保持标志"| CNP["CNP evaluateClusterEgress"]
    CNP -->|"ContainsIP(domain, ip, established)"| DM["domainMap:<br/>新连接 → 校验 expires<br/>既有连接 → 匹配过期条目 + 续期 retainUntil"]
```

Sources: [conntrack.go](pkg/dataplane/conntrack.go#L26-L53), [conntrack.go](pkg/dataplane/conntrack.go#L136-L140), [packet.go](pkg/network/packet.go#L42-L59), [controller.go](pkg/dataplane/controller.go#L270-L271)

严格模式闭环的最后一环是 enforcer 本身：它枚举 conntrack 中带 accept 标签的已建立连接，重放进 `policyEngine.EvaluatePacket`，不再允许的连接被清除标签、下一个包重新进队列。对于 `domainNames` 允许的连接，这次重放会走到 `ContainsIP(..., established=true)`——哪怕 TTL 早已过期，匹配成功使连接获准保留，同时缓存条目的 `retainUntil` 被续期，形成"连接活着 → 条目被保留 → 条目可用 → 连接获准"的自洽循环。

Sources: [controller.go](pkg/dataplane/controller.go#L414-L500), [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L638-L710)

## 验证矩阵：单元、插件、数据面与端到端测试

TTL 语义的测试分层构造，每层只验证自己能控制的边界：

| 层级 | 测试 | 验证内容 |
|---|---|---|
| 缓存单元 | `TestIPCache` / `TestIPCacheGC` | 基本增查、TTL 过期后新连接不可见、gc 按域名清理 |
| 缓存单元 | `TestDomainMap_Wildcard` | 反转树前缀遍历的通配符匹配与过期 |
| 缓存单元 | `TestDomainMap_EstablishedConnections` | 过期后新连接拒绝/既有连接放行；enforcer 三次 1 小时间隔运行期间条目持续存活；最后使用 + 2h 后回收；未使用条目过期即回收；其他 IP 永不匹配 |
| 缓存单元 | `TestDomainMap_RefreshKeepsRetention` | 重新解析刷新 `expires` 但不延长 `retainUntil` |
| 插件单元 | `Test_ClusterNetworkPolicy_DomainNamesEstablished` | 借助过期 resolver 验证评估器正确传递 `established`，新连接 deny、既有连接 accept |
| 数据面 | `TestController_*`（strict mode） | 既有连接的每个被评估包都携带 `Established=true` |
| e2e | "established connections to a domain survive..." | headless Service TTL 30s，32 秒无新查询后触发 enforcer 重评估，长连接存活，而新连接直连 IP 被拒 |
| e2e | "Maintaining an allowlist of domains" | `blog.kubernetes.io` 与 `*.k8s.io` 通配符放行、其他域名（go.dev）被 deny |

Sources: [domainmap_test.go](pkg/dns/domainmap_test.go#L37-L113), [domainmap_test.go](pkg/dns/domainmap_test.go#L115-L225), [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L638-L710), [controller_test.go](pkg/dataplane/controller_test.go#L1335-L1349)

e2e 测试对语义的验证尤其完整：它先建立一条仅靠 `domainNames` 放行的长连接，等待 32 秒（kubeadm 集群记录 TTL 为 30 秒）让答案自然过期且无新查询，再通过 apply 一条无关 NetworkPolicy 触发数据面同步——从而触发 enforcer 对既有连接的重评估——最后双向读写确认连接未被掐断；随后用一个新 Pod 直接连接服务器 IP（绕过 DNS），验证过期记录确实不再放行新连接。两个测试都在文件头引用了 issue #439 与 NPEP-133 规范链接，形成规范 → 语义 → 测试的可追溯链。

Sources: [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L100-L233), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L235-L313)

## 边界与设计约束

这个组件是刻意的"最小可用嗅探器"，其边界是理解生产适用性的前提：

| 约束 | 现状 | 后果 |
|---|---|---|
| 仅 UDP DNS | TCP DNS 有显式 TODO 注释 | over-TCP 解析（大响应截断重试、DoT）不被学习 |
| 单 Question | 多问题消息整体放弃 | 与 golang 标准库解析器行为对齐，日常流量不受影响 |
| 仅 A/AAAA | 其他记录类型跳过 | SRV/TXT 类服务发现不产生策略条目 |
| ≤1232 字节 | 超限直接丢弃 | 极端大响应（大量 A 记录）可能漏采 |
| 每节点可见性 | 只缓存本节点看到过应答的域名 | 应答未经过本节点的"冷" IP 无法被域名匹配（跨节点 Pod 的历史连接依赖既有连接语义兜底） |
| 无负缓存 | NXDOMAIN 不写条目 | 解析失败不产生拒绝证据，交给策略其余部分 |
| TTL 钳制 [30s, 300s] | 默认 30s / 上限 300s | 长 TTL 记录最多信任 5 分钟，短 TTL 被抬到 30 秒 |

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L211-L213), [dnsagent.go](pkg/dns/dnsagent.go#L293-L309), [dnsagent.go](pkg/dns/dnsagent.go#L45-L48), [dnsagent.go](pkg/dns/dnsagent.go#L32-L35)

与 `Networks`（CIDR）、`Pods`（标签选择器）等 peer 类型相比，`domainNames` 是唯一**有状态、有时效**的匹配方式：CIDR 匹配是纯函数，域名匹配依赖 agent 的观测历史与 TTL 时钟。这个本质差异决定了它天然适合"目标通过 DNS 寻址的外部服务"场景，而不适合作为内部 Pod 间通信的主要手段（内部场景标签选择器更精确）。选型对比：

| 匹配维度 | Networks (CIDR) | Pods/Namespaces (标签) | DomainNames（本组件） |
|---|---|---|---|
| 匹配依据 | 目的 IP ∈ 网段 | 对端元数据标签 | 域名解析历史的 IP 归属 |
| 时效性 | 无 | 随 API 对象同步 | 受 TTL 与 gc 时钟支配 |
| 对 agent 的依赖 | 无 | Informer 缓存 | 必须看到 DNS 应答 |
| 严格模式下的既有连接 | 恒定匹配 | 恒定匹配 | 依赖 `retainUntil` 保留机制 |

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L158-L204)

## 延伸阅读

理解本组件后，建议按以下路径深化：`DomainResolver` 契约在插件体系中的位置参见 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue) 与 [ClusterNetworkPolicy 评估器：Admin/Baseline 两级集群策略与 Tier 语义](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)；`Established` 标志的数据面源头与严格模式 enforcer 详见 [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)；主数据面对 DNS 包的 PREROUTING 竞态处理（与本组件共享队列递增编号的约定）参见 [内核兼容性与陷阱：netfilter bug 1766 与 DNS PREROUTING 钩子修复](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)；本文涉及的测试策略汇总于 [单元测试与基准测试：引擎、数据面与域名缓存的测试策略](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lue)，端到端运行方法见 [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao)。