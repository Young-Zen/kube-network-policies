`pkg/network` 是整个数据面中最小、最底层的包：它不包含任何策略逻辑，只负责两件事——把 nfqueue 从内核送来的原始字节解析成结构化的 `Packet`，以及对 netlink 操作的错误进行语义分类。前者是所有策略评估的判据来源，后者是 nftables 规则同步能否安全重试的判断依据。本文聚焦这两个文件的内部设计、解析算法的边界处理，以及它们被数据面和 DNS 代理消费的方式。

Sources: [packet.go](pkg/network/packet.go#L1-L12), [netlink.go](pkg/network/netlink.go#L1-L28)

## 包定位：数据面的最底层解析单元

从架构上看，`network` 包处于内核拦截与策略评估之间，是一个无状态、零策略依赖的纯工具层。`packet.go` 提供字节到结构的转换，`netlink.go` 只有一个函数 `IsNetlinkRejection`，专门区分"内核拒绝了请求"与"系统调用失败了"这两类本质不同的错误。理解这个包是理解[数据包生命周期](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)中"用户态评估"阶段的前提。

下面的概念图展示了 `Packet` 在数据面中的产生与消费路径：它有两个生产者（nfqueue 回调的 `ParsePacket`、conntrack 巡检的 `PacketFromFlow`）和多个消费者（策略引擎、判决日志、DNS 域名缓存代理）。

```mermaid
flowchart LR
    subgraph Kernel["内核"]
        NFT["nftables NFQUEUE 规则"]
        CT["conntrack 表"]
    end
    NFT -- "payload + PacketID + CtInfo" --> PP["ParsePacket<br/>(packet.go)"]
    PP --> PKT["network.Packet"]
    CT -- "CtInfo 位标志" --> EST["isEstablished / isReply<br/>(conntrack.go)"]
    EST --> PKT
    PKT -- "应答方向归一化" --> REV["Reverse()"]
    REV --> ENG["PolicyEngine.EvaluatePacket"]
    PKT --> ENG
    CT -- "ConntrackTableList 巡检" --> PFF["PacketFromFlow<br/>(conntrack.go)"]
    PFF --> ENG
    ENG --> V["accept / drop + ct 标签回注"]
    PKT --> VL["VerdictLogger（记录 tcpFlags）"]
    PKT --> DNS["DomainCache（DNS 嗅探）"]
    NFT -. "netlink 事务错误" .-> INR["IsNetlinkRejection<br/>(netlink.go)"]
    INR -.-> SYNC["原地更新失败时重建表"]
```

Sources: [controller.go](pkg/dataplane/controller.go#L254-L303), [conntrack.go](pkg/dataplane/conntrack.go#L23-L53), [dnsagent.go](pkg/dns/dnsagent.go#L100-L118)

## Packet 结构：跨内核边界的判据载体

`Packet` 结构的字段设计遵循一个原则：策略评估需要的每个判据都显式命名，而不是埋在原始字节里。值得注意的是最后两个字段的特殊性——`Payload` 受 nfqueue 抓取长度限制（数据面控制器把 `MaxPacketLen` 设为 128，注释明确"只关心头部"），而 `Established` 完全不来自包字节，它由数据面根据该包的 conntrack 信息补填。

| 字段 | 类型 | 来源 | 语义 |
| --- | --- | --- | --- |
| `ID` | `uint32` | nfqueue `PacketID` | 内核队列中的包编号，用于回注判决 |
| `Family` | `v1.IPFamily` | IP 头版本字段 | `IPv4Protocol` / `IPv6Protocol` |
| `SrcIP` / `DstIP` | `net.IP` | IPv4 头偏移 12/16；IPv6 头偏移 8/24 | 连接三元组的地址部分 |
| `Proto` | `v1.Protocol` | IPv4 头偏移 9；IPv6 下一头链 | TCP/UDP/SCTP，未知协议保持零值 |
| `SrcPort` / `DstPort` | `int` | L4 头前 4 字节（大端） | 未知协议保持 0 |
| `TCPFlags` | `TCPFlags` | L4 头偏移 13（仅 TCP） | FIN 到 CWR 共 8 个位标志 |
| `Payload` | `[]byte` | L4 头之后的剩余字节 | 通常因 nfqueue 截取而不完整 |
| `Established` | `bool` | conntrack CtInfo（非包字节） | 内核已将该连接跟踪为 established，本包没有打开它 |

Sources: [packet.go](pkg/network/packet.go#L42-L59), [controller.go](pkg/dataplane/controller.go#L243-L250), [controller.go](pkg/dataplane/controller.go#L269-L270)

结构体还实现了三个方法，分别服务于三个不同的消费场景。`String()` 用 `hex.Dump` 输出完整包内容，用于深度调试日志；`MarshalLog()` 实现 `logr.Marshaler` 接口，为 JSON 结构化日志定制输出——刻意省略了 `TCPFlags` 和 `Payload`，避免把十六进制转储灌进生产日志；`Reverse()` 则服务于方向归一化，下文单独展开。

Sources: [packet.go](pkg/network/packet.go#L64-L89)

## TCPFlags：位标志与可读化输出

`TCPFlags` 是一个 `uint8` 位集合，用 `1 << iota` 依次定义 FIN、SYN、RST、PSH、ACK、URG、ECE、CWR 八个标志，与 TCP 头第 13 字节的位布局一一对应。它的 `String()` 方法把置位的标志名用逗号拼接（如 `FIN,ACK`），无任何置位时返回空串——判决日志正是依赖它把标志以人类可读形式写进记录，而不暴露原始字节。

Sources: [packet.go](pkg/network/packet.go#L14-L40), [verdictlog.go](pkg/networkpolicy/verdictlog.go#L78-L79)

## ParsePacket：一次线性扫描的协议字段提取

`ParsePacket` 是这个包的核心函数：输入 nfqueue 载荷的字节切片，输出 `Packet` 和错误。整个算法是单遍线性扫描，无任何内存分配级别的重排，只在 IPv6 处需要构造新的 `net.IP` 切片。它的决策流程如下：

```mermaid
flowchart TD
    S["输入字节 b"] --> LEN{"len(b) >= 20?"}
    LEN -- "否" --> TOOSHORT["返回 ErrorTooShort"]
    LEN -- "是" --> VER{"version = b[0] >> 4"}
    VER -- "4" --> HLEN{"(b[0]&0x0f)*4 >= 20?"}
    HLEN -- "否" --> CORRUPT["返回 ErrorCorrupted"]
    HLEN -- "是" --> L4["l4offset = 头长<br/>SrcIP/DstIP ← b[12:20]<br/>protocol ← b[9]"]
    VER -- "6" --> V6LEN{"len(b) >= 48?"}
    V6LEN -- "否" --> TOOSHORT
    V6LEN -- "是" --> EXT["SrcIP ← b[8:24], DstIP ← b[24:40]<br/>l4offset = 40<br/>循环跳过 DSTOPTS/HOPOPTS/ROUTING"]
    EXT --> FRAG{"下一头是 FRAGMENT?"}
    FRAG -- "非首片" --> NOPROTO["返回 Proto 未置位的 Packet"]
    FRAG -- "首片" --> L4
    VER -- "其它" --> UNKNOWN["返回 unknown version 错误"]
    L4 --> SW{"protocol"}
    SW -- "TCP" --> TCP["dataOffset = (b[l4offset+12]>>4)*4<br/>TCPFlags ← b[l4offset+13]"]
    SW -- "UDP / SCTP" --> FIX8["定长 8 字节 L4 头"]
    SW -- "其它" --> NOPROTO
    TCP --> BOUND{"payloadOffset ≤ len(b)?"}
    FIX8 --> BOUND
    BOUND -- "否" --> TOOSHORT
    BOUND -- "是" --> OUT["提取大端端口<br/>Payload ← b[payloadOffset:]"]
```

Sources: [packet.go](pkg/network/packet.go#L101-L218)

**IPv4 路径**的解析直接映射 RFC 791 的头部布局：版本与头长复用首字节的两个半字节，源/目的地址位于固定偏移 12–19，协议号在偏移 9。关于 IPv4 分片，代码注释给出了一个关键的运维事实：由于 Kubernetes 中 conntracker 始终开启，内核会对转发报文做重组，分片后的 IPv4 包根本不会出现在 nfqueue 上，因此解析器无需处理 IPv4 分片。

Sources: [packet.go](pkg/network/packet.go#L114-L131)

**IPv6 路径**明显更复杂，因为字段布局是"下一头链表"而非固定结构。解析器从固定 40 字节主头出发，循环跳过目的地选项、逐跳选项、路由三类扩展头（每类长度为 `8 + b[l4offset+1]*8` 字节），并在每一步都校验"剩余至少 8 字节"，防止越界。遇到分片扩展头时做了一个精细的区分：只有首片（分片偏移字段 `& 0xfff8 == 0`）携带 L4 头可以继续解析；非首片则没有任何传输层信息，函数直接返回一个 `Proto` 未置位的包而不报错——测试用例明确验证了这一语义（首片识别为 UDP，非首片协议未知，未分片的应答识别为 UDP）。

Sources: [packet.go](pkg/network/packet.go#L132-L178), [packet_test.go](pkg/network/packet_test.go#L15-L69)

**L4 分发阶段**按协议号走三条路径：TCP 需要二次读取数据偏移字段（`b[l4offset+12]>>4 * 4`，校验不小于 20，否则判定包损坏）并顺带提取标志字节；UDP 和 SCTP 的头部定长 8 字节；其他协议则返回 `Proto` 与端口均为零值的包，让上层策略按"未知协议"处理。端口提取统一使用大端序（网络字节序），最后把 L4 头之后的全部剩余字节挂到 `Payload` 上。

Sources: [packet.go](pkg/network/packet.go#L184-L217)

**错误契约**只有两种哨兵错误加一种格式化错误，边界检查贯穿每个偏移推进点：

| 错误 | 触发条件 |
| --- | --- |
| `ErrorTooShort` | 总长不足 20；IPv4 头长超出包尾；IPv6 不足 48 字节；扩展头跳转后剩余不足 8 字节；L4 头不完整（`payloadOffset > len(b)`） |
| `ErrorCorrupted` | IPv4 头长字段小于 20；TCP dataOffset 小于 20 |
| `unknown version %d` | 首字节高半字节既非 4 也非 6 |

Sources: [packet.go](pkg/network/packet.go#L61-L62), [packet.go](pkg/network/packet.go#L204-L208)

## Reverse()：以原始方向评估应答流量

`Reverse()` 返回一个源/目的 IP 与端口互换的副本，接收者本身不被修改。它存在的理由写在数据面回调的注释里：没有 accept 标签的已建立连接（策略更新后标签被清除的连接）会在下一个包——很可能是应答方向的包——被再次送进队列，而网络策略作用于连接而非单个包，所以评估时必须把应答包"还原"成发起连接时的样子。内核中的包字节不受影响，被反转的只是这份解析副本。

这个设计有两个值得注意的细节。其一，反转是值语义的：`TestPacketReverse` 显式断言了原包字段不被修改，且 `Reverse().Reverse()` 回到原始状态；其二，`Established` 标志与方向无关，反转时自然保留。

Sources: [packet.go](pkg/network/packet.go#L91-L99), [controller.go](pkg/dataplane/controller.go#L271-L278), [packet_test.go](pkg/network/packet_test.go#L342-L372)

方向判定本身不在 `network` 包内，而是数据面从 nfqueue 属性的 `CtInfo` 位标志推导的：`isReply` 镜像了内核 `CTINFO2DIR()` 宏（ctinfo ≥ 3 即应答方向），`isEstablished` 则识别 `IP_CT_ESTABLISHED`（0）与 `IP_CT_ESTABLISHED_REPLY`（3）两个状态。同样基于连接视角，conntrack 巡检路径用 `PacketFromFlow` 把一条已建立的流记录直接转换成标记 `Established: true` 的 `Packet`，与 nfqueue 路径产出同构的判据，策略引擎因此可以不区分来源地评估两者。

Sources: [conntrack.go](pkg/dataplane/conntrack.go#L121-L140), [conntrack.go](pkg/dataplane/conntrack.go#L23-L53), [controller.go](pkg/dataplane/controller.go#L476-L482)

## netlink 辅助工具：IsNetlinkRejection 的两类错误语义

`netlink.go` 全文只有一个函数，但它编码了一条对 netfilter 批量事务至关重要的语义边界。netlink 是请求-应答协议：如果内核在应答中返回错误，说明**请求被拒绝且什么都没有应用**（netfilter 批量事务是原子的）；而如果是发送/接收套接字本身的失败（超时、缓冲区满、句柄关闭），**应答根本没被读到，批量可能已经提交**。mdlayher/netlink 库的约定是：内核返回的错误是裸 `syscall.Errno`，系统调用错误则包在 `*os.SyscallError` 里——`IsNetlinkRejection` 正是利用 `errors.As` 提取 `*netlink.OpError` 后检查内嵌错误是否为裸 errno 来区分两者。

| 维度 | 内核拒绝 | 套接字 / 系统调用失败 |
| --- | --- | --- |
| 错误形态 | `*netlink.OpError` 内嵌裸 `syscall.Errno` | errno 被 `*os.SyscallError` 包装，或根本不是 `OpError` |
| 规则集状态 | 事务原子回滚，规则集保持原样 | 应答未读到，批量可能已提交 |
| 调用方正确动作 | 换一种请求重发（如重建整张表） | 只能稍后重试同一请求 |

Sources: [netlink.go](pkg/network/netlink.go#L12-L27)

这个分类直接驱动了 nftables 规则同步的两级降级策略：数据面控制器与 DNS 代理的 `syncRules` 都先尝试原地替换规则（保留表和基础链，避免删除基础链导致命名空间内所有 nfqueue 中排队的数据包被丢弃）；只有当错误被判定为内核拒绝时，才走"重建整张表"的兜底路径；套接字类错误则直接上抛，交由 [BoundedFrequencyRunner](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing) 稍后重试。这与 [内核兼容性与陷阱](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu) 中讨论的兼容性问题互为表里。

Sources: [controller.go](pkg/dataplane/controller.go#L508-L545), [dnsagent.go](pkg/dns/dnsagent.go#L154-L179)

## 测试策略：真实抓包与真实内核

`packet_test.go` 的测试夹具不是手工构造的，而是由 [pcap2go](https://github.com/uablrek/pcap2go) 从真实抓包文件生成的字节数组，原始 pcap 保留在 `pkg/network/test-data/`（`tcp-ipv4.pcap` 与 `udp.pcap`）。这带来了两组高保真场景：一条完整的 IPv4 TCP 会话（SYN → SYN,ACK → ACK → PSH,ACK → FIN 序列），逐一验证每个包的地址、端口与标志提取；一组 IPv6 UDP 分片流量，验证首片/非首片的区分语义。此外还有两个防御性测试：把首片截短到 0–55 字节逐一喂给 `ParsePacket` 确认每一步都返回错误、56 字节完整长度恰好成功；以及 `TCPFlags.String()` 的格式化矩阵。

Sources: [packet_test.go](pkg/network/packet_test.go#L3-L6), [packet_test.go](pkg/network/packet_test.go#L71-L186), [packet_test.go](pkg/network/packet_test.go#L188-L207), [packet_test.go](pkg/network/packet_test.go#L242-L258)

`netlink_test.go` 的方法更进一步——它用非特权用户命名空间（`CLONE_NEWNET`）启动真实内核环境，向一个预先注入的"偏斜规则集"（skew ruleset，模拟旧版本或其他进程遗留的状态）发送注定失败的事务，覆盖 EEXIST、ENOENT、EBUSY、EINVAL、ERANGE、EPERM 等十余种内核拒绝场景，并断言两点：`IsNetlinkRejection` 返回 true，且事务前后规则集逐字节一致（验证了原子回滚保证）。反向的套接字错误测试则分别用过期读截止时间、1 字节接收缓冲区（触发 ENOBUFS）、已关闭套接字（EBADF）复现"错误已返回但批量已提交"的三种形态。最后一组纯内存的"形态测试"确认：同样的 errno，裸放在 `OpError` 里是拒绝，包在 `os.SyscallError` 里就不是。

Sources: [netlink_test.go](pkg/network/netlink_test.go#L25-L37), [netlink_test.go](pkg/network/netlink_test.go#L41-L224), [netlink_test.go](pkg/network/netlink_test.go#L226-L346)

## 小结与延伸阅读

`pkg/network` 用约 250 行代码固化了数据面的两个底层契约：`Packet` 结构定义了策略评估的输入判据（含 conntrack 补填的 `Established` 与方向归一化的 `Reverse`），`IsNetlinkRejection` 定义了 netlink 错误的重试语义。两者都体现了"把协议边界情况显式化"的设计取向——IPv6 分片、未知协议、内核拒绝与套接字失败都不被吞掉，而是以明确的零值、哨兵错误或分类函数交给上层决策。

若要继续深入，建议按以下路径阅读：

| 主题 | 推荐页面 |
| --- | --- |
| `Packet` 从内核到判决的完整旅程 | [数据包生命周期](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng) |
| `Established` 与 conntrack 巡检如何消费该结构 | [conntrack 集成与严格模式防火墙执行器](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu) |
| `IsNetlinkRejection` 驱动的规则同步降级 | [nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji) |
| `ParsePacket` 的另一个消费方（DNS 嗅探） | [DNS 域名缓存代理](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi) |
| `TCPFlags` 在判决日志中的输出 | [判决日志](24-pan-jue-ri-zhi-deny-all-none-mo-shi-tuo-chi-bao-chu-li-lu-jing-de-yi-bu-ri-zhi-yu-json-jie-gou-hua-shu-chu) |
| 本包测试策略在整体测试体系中的位置 | [单元测试与基准测试](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lue) |
| netlink 兼容性陷阱的全景 | [内核兼容性与陷阱](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu) |