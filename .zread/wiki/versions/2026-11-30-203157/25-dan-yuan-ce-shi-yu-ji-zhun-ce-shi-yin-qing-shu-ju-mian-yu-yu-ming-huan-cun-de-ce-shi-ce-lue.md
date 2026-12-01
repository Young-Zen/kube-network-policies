本页剖析 kube-network-policies 的 Go 单元测试与基准测试体系。这个项目对测试有着天然的苛刻要求：它的核心职责是**在内核 netfilter 钩子上做实时判决**，任何阻塞、漏判或规则残留都会直接表现为网络故障。因此其测试策略呈现出鲜明的分层结构——策略引擎等纯逻辑用表驱动 + mock 快速验证；数据面与 DNS 缓存则借助 **Linux 用户命名空间**在单元测试形态下驱动**真实的 nftables、nfqueue 和 TCP 连接**；引擎热路径再以基准测试度量含日志开销的逐包判决成本。理解这套策略，是给本项目贡献新评估器或修改数据面逻辑的前提。

## 测试体系总览：三个抽象层次

仓库的测试可以按"离内核多远"分为三层。第一层是**纯单元测试**，不触碰内核，覆盖策略引擎判决语义、conntrack 位运算、域名缓存 TTL 逻辑、LRU/bbolt 存储等；第二层是**用户命名空间集成测试**，仍以 `go test` 形态运行，但通过 `execInUserns` 重新执行测试二进制，获得创建网络命名空间和 nftables 规则的权限，从而对真实内核对象做断言；第三层是**基准与规模测试**，包括引擎逐包判决基准和 ipcache 的十亿级条目可扩展性测试（后者在 `-short` 模式下跳过）。所有测试由 `make test` 统一入口驱动：`CGO_ENABLED=1 go test -short -v -race -count 1 ./...`——注意 Makefile 顶部导出的是 `CGO_ENABLED=0`，test 目标显式覆盖为 1，因为 `-race` 竞态检测器需要 CGO。

```mermaid
flowchart TB
    subgraph L1["第 1 层：纯单元测试（无特权要求）"]
        direction LR
        A["networkpolicy/engine_test.go<br/>判决语义 · 优先级排序 · 上下文取消"]
        B["dataplane/conntrack_test.go<br/>标签位运算 · 流→包转换"]
        C["dns/domainmap_test.go<br/>TTL · 通配符 · FakeClock"]
        D["ipcache lru/local/bbolt_test.go<br/>存储后端"]
    end
    subgraph L2["第 2 层：userns 集成测试（单元测试形态，需 root 或 userns）"]
        direction LR
        E["dataplane/controller_test.go<br/>真实 nftables + nfqueue + TCP"]
        F["dns/dnsagent_test.go<br/>真实 nft 表 + handle 对比"]
        G["network/netlink_test.go<br/>真实 netlink socket 错误分类"]
    end
    subgraph L3["第 3 层：基准与规模"]
        direction LR
        H["engine_bench_test.go<br/>BenchmarkEvaluatePacket"]
        I["ipcache/integration_test.go<br/>内嵌 etcd · TestScalability<br/>（-short 跳过）"]
    end
    L1 --> L2 --> L3
```

CI 中的执行方式印证了这一分层：GitHub Actions 的 Test 工作流用 `sudo make test` 运行（root 身份让数据面测试直接通过 `os.Getuid() != 0` 的守卫），随后跑 `make lint`，后者通过 Docker 镜像 `golangci/golangci-lint:v2.15.0` 执行静态检查。日常开发中的常用入口如下表：

| 命令 | 作用 | 特权要求 |
| --- | --- | --- |
| `make test` | 全仓库 `-short -race` 单元测试 | 数据面测试需 root 或 userns，否则跳过 |
| `sudo make test` | CI 同款，root 下运行全部单元测试 | root |
| `go test -run TestX ./pkg/...` | 定位单个测试 | 同上 |
| `go test -bench . ./pkg/networkpolicy` | 运行引擎基准 | 无 |
| `hack/lint.sh` | golangci-lint v2.15.0 静态检查 | Docker |

Sources: [Makefile](Makefile#L42-L46), [test.yaml](.github/workflows/test.yaml#L18-L19), [lint.sh](hack/lint.sh#L10), [integration_test.go](pkg/ipcache/integration_test.go#L766-L769), [controller_test.go](pkg/dataplane/controller_test.go#L244-L253)

## 策略引擎的测试策略

### 测试替身：FuncProvider 与 mockPolicyEvaluator

引擎测试的基础设施建立在两个手工测试替身上，均定义在 [engine_test.go](pkg/networkpolicy/engine_test.go#L30-L91) 内。`FuncProvider` 把一个 `func(podIP) (*api.PodInfo, bool)` 包装成 `PodInfoProvider` 接口，让每个用例能用闭包精确描述"哪个 IP 归属哪个 Pod"；`mockPolicyEvaluator` 则实现完整的 `PolicyEvaluator` 接口——包括生产评估器必须实现的 `Ready()`、`SetDataplaneSyncCallback()`、`ManagedIPs()` 等方法——并以函数字段注入 `EvaluateIngress`/`EvaluateEgress` 的判决结果。这种"接口全实现 + 行为可注入"的模式让测试无需 mock 框架即可编排任意流水线形状。辅助构造器 `newMockEvaluator` 生成固定判决的评估器，`newDirectionalMockEvaluator` 生成方向敏感的评估器，分别服务于简单语义用例和入站/出站分流用例。

Sources: [engine_test.go](pkg/networkpolicy/engine_test.go#L30-L91)

### 表驱动验证判决语义、优先级与取消

`TestPolicyEngine_EvaluatePacket` 是引擎契约的核心回归：用例表覆盖**空流水线默认放行**（default allow 语义）、单独 Accept/Deny/Next 的传播、高优先级评估器先决、Next 让位给后续评估器，以及评估器返回错误时引擎的失败语义。紧随其后的 `TestPolicyEngine_EvaluatorSorting` 用闭包记录三个评估器的实际调用顺序，断言引擎按**优先级排序**而非注入顺序执行；`TestPolicyEngine_EvaluatePacket_ContextCancellation` 则用一个阻塞到 `ctx.Done()` 的评估器验证 50ms 超时后引擎以 `context.DeadlineExceeded` 返回——这与 NFQUEUE 回调串行执行的实时性约束直接相关。

| 测试 | 验证目标 | 关键手法 |
| --- | --- | --- |
| `TestPolicyEngine_EvaluatePacket` | accept/deny/next 语义、错误传播 | 表驱动 + 固定判决 mock |
| `TestPolicyEngine_EvaluatorSorting` | 按 priority 排序执行 | 闭包记录调用顺序 |
| `TestPolicyEngine_EvaluatePacket_ContextCancellation` | 慢评估器可被取消 | 阻塞评估器 + WithTimeout |

Sources: [engine_test.go](pkg/networkpolicy/engine_test.go#L94-L258)

### 真实评估器流水线与 Fake Informer

当 mock 验证完引擎本身，`TestSinglePipelineWithRealEvaluators` 转向**混合流水线**：ANP/BANP 两个评估器仍是 mock（用于控制层级判决），但标准 NetworkPolicy 评估器是真的——它由 `k8s.io/client-go/kubernetes/fake` 的 `NewSimpleClientset` 驱动的 informer 供给 Pod、Namespace 与 NetworkPolicy 对象，策略对象直接塞进 informer 的 store。六个用例精确复现 [评估流水线与策略层级](9-ping-gu-liu-shui-xian-yu-ce-lue-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu) 中的语义：ANP Accept 压过 NP Deny、BANP Accept 压不过 NP Deny、全 Next 时默认放行等。值得注意的是测试开头 `logs.GlogSetter("4")` 把日志级别调到 4，与生产中评估器逐方向写 V(4) 跟踪日志的行为保持一致。

另一条深水区测试线是 `TestPolicyEngine_PodIPReuse`：模拟"已结束 Pod 仍占着 IP、新 Pod 尚未被 kubelet 上报"的 IP 复用竞态，用 `fakeNRIResolver` 充当 [NRI 运行时集成](18-nri-yun-xing-shi-ji-cheng-cong-rong-qi-yun-xing-shi-zhi-jie-huo-qu-pod-ip-yi-xiao-chu-jing-tai-tiao-jian) 的本地解析器，断言**有 NRI 时新 Pod 首包即被其 egress 策略拦截、无 NRI 时首包按外部流量放行**。这类测试把竞态窗口固化为可重复断言，是竞态类 bug 的标准处置方式。

Sources: [engine_test.go](pkg/networkpolicy/engine_test.go#L536-L692), [engine_test.go](pkg/networkpolicy/engine_test.go#L694-L811)

### 判决日志的非阻塞语义

判决日志的测试体现了这个项目最独特的实时性要求：NFQUEUE 回调是串行的，日志目的地卡住就意味着整条数据面停摆。`TestPolicyEngine_LogVerdict` 先验证日志记录的是**判决时刻包的快照副本**（注释明确要求"无论调用方之后如何修改包"）；`TestPolicyEngine_EvaluatePacket_DoesNotBlockOnVerdictLog` 则构造 `stuckWriter`——首次 `Write` 永久阻塞、模拟容器 stderr 停止读取的场景——断言首个判决被写入后，后续 `bufferSize + 5` 次评估全部在不等待的情况下完成，恰好 5 条溢出记录被丢弃，且丢弃数通过 `verdictLogDroppedValue` 直接从 Prometheus 注册表中读取 `kube_network_policies_verdict_log_dropped` 指标来核实。[verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L97-L235) 再以更小的单元覆盖 deny/all/none 三种模式的缓冲取舍、缓冲区满时的非阻塞丢弃、`Run` 循环输出的 JSON 字段逐项断言，以及关闭时清空缓冲区。这些行为语义在 [判决日志](24-pan-jue-ri-zhi-deny-all-none-mo-shi-tuo-chi-bao-chu-li-lu-jing-de-yi-bu-ri-zhi-yu-json-jie-gou-hua-shu-chu) 中有完整展开。

Sources: [engine_test.go](pkg/networkpolicy/engine_test.go#L272-L300), [engine_test.go](pkg/networkpolicy/engine_test.go#L420-L510), [verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L159-L171)

## 基准测试：BenchmarkEvaluatePacket

[engine_bench_test.go](pkg/networkpolicy/engine_bench_test.go#L18-L25) 的基准设计哲学是**用生产形态测生产成本**。被测报文 `tcpSYN` 是一段硬编码的 60 字节原始字节——"数据面为每条新建连接排队的那个包"——从 192.168.1.201:46818 到 192.168.1.1:5001 的 TCP SYN，经 `network.ParsePacket` 真实解析而非手工填充结构体。流水线形状则模仿 npa-v1alpha2 二进制：Admin 集群策略、标准 NetworkPolicy、Baseline 集群策略三层，全部通过 `newTracingEvaluator` 模拟生产评估器"每方向写一条 V(4) 日志"的行为，verbosity ≥ 4 时还会前置真正的 `LoggingPolicy`。

基准的用例矩阵刻意隔离了三类成本：判决本身的成本（`v0 + discard`）、**逐包跟踪日志的成本**（`v4`，日志去向分 `io.Discard` 与 `os.Pipe` 两种——pipe 由独立 goroutine 排空，作者注释称其为"最接近容器 stderr"的写系统调用路径），以及**判决日志的成本**（`verdictlog=deny/all` 在 v0 下运行，由 VerdictLogger 异步写 pipe）。除标准的 `b.ReportAllocs` 外，基准还通过 `b.ReportMetric` 上报自定义指标 `dropped/op`——每次迭代平均丢弃的判决日志条数，同样来自 Prometheus 指标的前后差值。运行方式为 `go test -bench BenchmarkEvaluatePacket ./pkg/networkpolicy`，结果解读方法见 [性能微基准方法论](27-xing-neng-wei-ji-zhun-fang-fa-lun-prometheus-cai-ji-apachebench-ya-ce-yu-conntrack-rong-liang-diao-you)。

| 用例 | verbosity | 日志去向 | 隔离的成本 |
| --- | --- | --- | --- |
| `accept/v0`、`deny/v0` | 0 | discard | 纯判决（无日志干扰） |
| `accept/v4/discard` | 4 | io.Discard | V(4) 格式化 + 丢弃写入 |
| `accept/v4/pipe` | 4 | os.Pipe | V(4) + 真实 write 系统调用 |
| `accept/v0/verdictlog=deny/pipe` 等 | 0 | os.Pipe | 异步判决日志队列 |

Sources: [engine_bench_test.go](pkg/networkpolicy/engine_bench_test.go#L18-L25), [engine_bench_test.go](pkg/networkpolicy/engine_bench_test.go#L27-L79), [engine_bench_test.go](pkg/networkpolicy/engine_bench_test.go#L81-L167)

## 数据面测试：在用户命名空间里运行真实内核交互

### execInUserns 重执行模式

数据面测试的核心矛盾是：同步 nftables 规则、创建 nfqueue 都需要特权，但单元测试必须能在开发机上跑。解法是 `execInUserns`：测试函数被拆成两层——薄薄的公开包装 `TestX` 和真正的 `testX`。包装层调用 `unpriviledUserns()`（`sync.Once` 探测能否创建用户命名空间）后，**把当前测试二进制作为子进程重新执行**（`-test.run=TestX$`），子进程带 `CLONE_NEWUSER`（可叠加 `CLONE_NEWNET`）并将当前用户映射为命名空间内的 root，从而无需宿主机 root 即可创建网络命名空间与 nftables 规则。环境变量 `GO_SUBPROCESS_KEY=1` 防止子进程无限递归；若内核不支持 userns 且当前非 root，测试以 `t.Skip` 优雅降级。这是 [内核兼容性与陷阱](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu) 之外该项目最有工程价值的测试技巧，`pkg/network/netlink_test.go` 中复制了同一模式用于 netlink 错误分类测试。

```mermaid
sequenceDiagram
    participant W as TestX（包装层）
    participant P as 探测 unpriviledUserns()
    participant S as 测试二进制子进程
    W->>P: sync.Once 尝试创建 userns
    alt userns 可用
        W->>S: 重执行 os.Args[0] -test.run=TestX$
        Note over S: CLONE_NEWUSER(+NEWNET)<br/>当前用户映射为 ns 内 root
        S->>S: t.Run(subprocess, testX)
        S->>W: CombinedOutput 断言结果
    else 非 root 且无 userns
        W->>W: t.Skip(需要特权)
    else 已是 root
        W->>W: 直接调用 testX(t)
    end
```

Sources: [controller_test.go](pkg/dataplane/controller_test.go#L171-L253), [netlink_test.go](pkg/network/netlink_test.go#L415-L460)

### netns 脚手架与端到端级单元测试

[netns_test.go](pkg/dataplane/netns_test.go#L16-L70) 提供了三个精准的脚手架：`newNetns` 在**一次性线程**（`runtime.LockOSThread` 后故意不解锁，让运行时丢弃该线程）上创建网络命名空间，避免污染测试进程的命名空间；`inNetns` 把闭包放到切入目标命名空间的线程上执行，闭包里创建的 socket 归属于该命名空间；`addVethPair` 用 veth 对把宿主命名空间与新命名空间连通并关闭 IPv6 自动配置以排除 MLD/DAD 噪音。在此之上，`TestController_Run` 展示了这套设施的威力：在独立的 netns 中启动真实 Controller（真实 nftables 规则 + 真实 nfqueue），用一个**被评估器拒绝的探测端口**等待"SYN 开始超时"来确认数据面已激活，然后走一次真实 TCP 回环连接验证消息完整送达。

其余测试同样以"真实内核 + 回归注释"的风格编写：`TestController_ResyncKeepsQueuedPackets` 回归 issue #402（重同步若重建 base chain 会注销 netfilter 钩子，导致 nfqueue 中等待判决的包全部被内核丢弃）；`TestNetworkPolicies_SyncRules` 把 `nft list table` 的输出与期望规则文本做**忽略缩进的多行字符串对比**（`compareMultilineStringsIgnoreIndentation`），并借助 `cmp.Diff` 输出差异；`TestController_ExistingConnections` 覆盖已建立连接经 conntrack 重评估的语义（引用 issue #439）；`TestController_PreExistingNodeConnectionsNotQueued` 与 `TestController_RejectRepliesNotQueued` 分别验证节点存量连接与 REJECT 回包不被 NFQUEUE 捕获。`newTestController` 则绕过生产构造函数，注入 1ms 间隔的 `BoundedFrequencyRunner` 使同步近似即时（该同步模型的机理见 [BoundedFrequencyRunner](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing)）。

Sources: [netns_test.go](pkg/dataplane/netns_test.go#L16-L70), [controller_test.go](pkg/dataplane/controller_test.go#L67-L94), [controller_test.go](pkg/dataplane/controller_test.go#L541-L614), [controller_test.go](pkg/dataplane/controller_test.go#L1088-L1095), [controller_nodetraffic_test.go](pkg/dataplane/controller_nodetraffic_test.go#L36-L43), [controller_reject_test.go](pkg/dataplane/controller_reject_test.go#L35-L42)

### 纯单元部分：conntrack 位运算与 Config 默认值

并非所有数据面测试都需要内核。[conntrack_test.go](pkg/dataplane/conntrack_test.go#L13-L21) 对 `generateLabelMask`、`clearLabelBit`、`hasLabelBit` 的测试是教科书式的表驱动：期望值直接取自 nftables 调试输出的 16 字节大端序列化，用例注释里逐位推演（如"Bit 127 是 MSW 内的 2^63 → 0x80000000…"），`TestPacketFromFlow_Established` 验证 conntrack 流到 Packet 结构的映射（含 `Established` 标记与未知协议/族时的 nil 返回）。`TestConfig_Defaults` 则用 `cmp.Diff` 配合 `cmpopts.EquateComparable` 断言 `Config.Defaults()` 填充 nfqueue-id、表名等缺省值的正确性。这批测试在 `-race` 下与引擎测试一起构成无特权即可运行的主干回归。

Sources: [conntrack_test.go](pkg/dataplane/conntrack_test.go#L13-L21), [conntrack_test.go](pkg/dataplane/conntrack_test.go#L88-L265), [controller_test.go](pkg/dataplane/controller_test.go#L97-L169)

## 域名缓存的测试策略

### nftables 同步规则测试

DNS 域名缓存（[DNS 域名缓存代理](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi) 的数据面挂钩）的测试同样走真实路线。`TestDomainCache_syncRules` 要求 root，先创建网络命名空间隔离现场，再故意预埋一个**旧版遗留表**——其 base chain 优先级不同、无法原地更新——然后断言第一次 `syncRules` 会重建整张表（通过 `tableHandle` 读取内核返回的表 handle，handle 变化即证明重建）、第二次同步既不重建也不重复规则，最终 `nft list table` 的输出与期望文本逐行比对，`cleanRules` 之后断言表已不存在。这个测试同时守护了升级兼容性（旧表清理）与幂等性（重同步稳定）两个生产属性。

Sources: [dnsagent_test.go](pkg/dns/dnsagent_test.go#L29-L126)

### 手工构造 DNS 报文与 FakeClock 下的 TTL 语义

`TestDomainCache_HandleDNSPacket` 不依赖真实 DNS 服务器：测试用 `buildIPv4Header` 与 `buildUDPHeader` 两个辅助函数**手工拼装 IP/UDP 头**（校验和置零并注释说明"栈/nflog 通常忽略"），payload 用 `golang.org/x/net/dns/dnsmessage` 构造真实的 DNS 应答，表驱动覆盖 A 与 AAAA 记录，断言应答中的 IP 按 TTL 进入缓存。时间语义全部由 `k8s.io/utils/clock/testing` 的 **FakeClock** 驱动：`TestIPCache` 验证写入/查询/过期三段式；`TestIPCacheGC` 精确区分 `expireTimeout` 与 `maxTTL` 两个过期阈值的差异；`TestDomainMap_Wildcard` 覆盖 `*.example.com` 通配符的匹配、IP 不匹配、域名不匹配与过期四个象限。

最值得细读的是 `TestDomainMap_EstablishedConnections`——它把 issue #439 的行为契约固化为测试：**过期条目必须立刻阻断新建连接，但已建立连接在其存续期间继续匹配**。测试用 FakeClock 推进时间后分别以 `established=false/true` 查询断言这两种命运，再连续推进 `dataplane.FirewallEnforcerMaxInterval` 并执行三轮 `gc()`，验证 GC 在连接仍引用条目时**保留**而非删除它；`TestDomainMap_RefreshKeepsRetention` 补充验证刷新不破坏保留语义。

Sources: [dnsagent_test.go](pkg/dns/dnsagent_test.go#L129-L200), [domainmap_test.go](pkg/dns/domainmap_test.go#L37-L113), [domainmap_test.go](pkg/dns/domainmap_test.go#L115-L160), [domainmap_test.go](pkg/dns/domainmap_test.go#L161-L255)

## 支撑组件的测试策略

其余包的测试遵循同一套原则，各自的夹具策略汇总如下。`pkg/network` 的包解析测试使用 **pcap 派生的真实报文**：文件头注释说明测试数据由 [pcap2go](https://github.com/uablrek/pcap2go) 从抓包文件生成，原始 pcap 保留在 `test-data/` 目录中，用例覆盖 IPv6 分片（首片/非首片/未分片回复）、完整 TCP 会话握手、过短包的容错与 `Packet.Reverse()`。`pkg/runner` 对 [BoundedFrequencyRunner](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing) 的测试采用**双时钟策略**：主体用 FakeClock 确定性推进 min/retry/max interval，另有四个真实时钟测试（`_RealClock` 后缀）守护假时钟抽象与真实时间的偏差；被测函数包装成阻塞式 channel 上报的 `receiver`，配 `assertCalls`/`assertNoCalls` 两个方向断言（后者以 100ms 无调用证明"没跑"）。`pkg/podinfo` 用 fake clientset + `fakeNRIResolver` 验证 [Pod 信息提供者](17-pod-xin-xi-ti-gong-zhe-informer-ben-di-jie-xi-qi-yu-duo-ji-ip-jie-xi-hui-tui-ji-zhi) 的多级解析回退。

ipcache 的测试最为立体：local/lru/bbolt 存储是纯单元测试（bbolt 用 `t.TempDir()` 落盘）；`integration_test.go` 则启动**内嵌 etcd 服务端**（`go.etcd.io/etcd/server/v3/embed`）+ bbolt 持久化客户端做全链路集成，涵盖 TLS（测试内用 Go 标准库现场生成 CA、服务端与客户端证书）、客户端重连、服务端重启后全量重同步、多客户端压测（`TestStress`）与代理链路；异步同步的断言统一通过 `waitForCondition` 轮询 + 超时失败完成。`TestScalability` 以 1024 QPS 写入一千万条记录并度量传播延迟、内存与磁盘占用，是仓库中唯一响应 `testing.Short()` 的测试——这正是 `make test` 传 `-short` 的原因：常规回归跳过它，专门验证时用 `go test -run TestScalability` 单独触发。

| 包 | 夹具策略 | 特权要求 |
| --- | --- | --- |
| `networkpolicy` | mock 评估器 + fake clientset informer | 无 |
| `network`（packet） | pcap2go 派生的真实报文字节 | 无 |
| `network`（netlink） | 真实 netlink socket + execInUserns | root 或 userns |
| `dataplane` | execInUserns + netns + veth + 真实 nfqueue | root 或 userns |
| `dns` | 手工 IP/UDP/DNS 报文 + FakeClock + 真实 nft | syncRules 需 root |
| `runner` | FakeClock 与 RealClock 双轨 | 无 |
| `podinfo` | fake informer + fakeNRIResolver | 无 |
| `ipcache` | 内嵌 etcd + bbolt 临时目录 + 现场签发 TLS | 无（非 -short） |

Sources: [packet_test.go](pkg/network/packet_test.go#L3-L15), [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L29-L103), [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L317-L390), [podinfo_test.go](pkg/podinfo/podinfo_test.go#L20-L60), [etcd.go](pkg/ipcache/etcd.go#L73-L89), [integration_test.go](pkg/ipcache/integration_test.go#L65-L80), [integration_test.go](pkg/ipcache/integration_test.go#L205-L241), [integration_test.go](pkg/ipcache/integration_test.go#L489-L495), [integration_test.go](pkg/ipcache/integration_test.go#L766-L769)

## 测试模式工具箱

把上述实践收敛成一张可复用的模式表，供你为新的评估器或组件编写测试时对照取用：

| 模式 | 适用场景 | 参考实现 |
| --- | --- | --- |
| 表驱动用例 + `t.Run` 子测试 | 语义矩阵（判决、TTL、选择器匹配） | [engine_test.go](pkg/networkpolicy/engine_test.go#L94-L187)、[helpers_test.go](pkg/networkpolicy/helpers_test.go#L10)、[networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L594) |
| 函数注入式测试替身 | 替换接口依赖（PodInfoProvider、PolicyEvaluator） | [engine_test.go](pkg/networkpolicy/engine_test.go#L30-L91) |
| fake clientset + informer store 直塞对象 | 模拟 apiserver 状态 | [engine_test.go](pkg/networkpolicy/engine_test.go#L637-L660) |
| FakeClock | 一切 TTL/间隔语义的确定性时间 | [domainmap_test.go](pkg/dns/domainmap_test.go#L37-L79)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L90-L103) |
| execInUserns 重执行 | 需要 CAP_NET_ADMIN 的内核交互 | [controller_test.go](pkg/dataplane/controller_test.go#L171-L214) |
| 期望规则文本比对 | nftables 规则形态回归 | [controller_test.go](pkg/dataplane/controller_test.go#L244-L463)、[dnsagent_test.go](pkg/dns/dnsagent_test.go#L29-L113) |
| 表 handle 身份断言 | 验证"重建 vs 原地更新" | [dnsagent_test.go](pkg/dns/dnsagent_test.go#L115-L126) |
| Prometheus 注册表读取 | 断言指标计数（丢弃数等） | [verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L159-L171) |
| 故意阻塞/卡死的协作对象 | 非阻塞语义与超时路径 | [engine_test.go](pkg/networkpolicy/engine_test.go#L420-L441)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L67-L88) |
| `waitForCondition` 轮询 | 异步同步的最终一致性断言 | [integration_test.go](pkg/ipcache/integration_test.go#L65-L76) |
| 回归注释锚定 issue | 竞态/内核行为的可追溯性 | [controller_test.go](pkg/dataplane/controller_test.go#L607-L620)、[domainmap_test.go](pkg/dns/domainmap_test.go#L160-L161) |

贯穿所有层次的共同纪律值得强调：**竞态条件被固化为确定性的测试场景**（IP 复用、判决日志背压、重同步丢包），**内核交互被隔离在可丢弃的命名空间中**（线程不回收、`t.Cleanup` 关闭句柄），**生产形态被原样搬进基准**（真实 SYN 字节、真实日志管道、生产流水线形状）。这一纪律与 CI 中 `-race` 全量运行相结合，使单元层就能拦截绝大多数数据面回归；跨节点行为的最终验证则交给 [BATS 端到端集成测试](26-bats-duan-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao) 的三套 KIND 套件，两者共同构成 [CI 流水线与构建发布](28-ci-liu-shui-xian-yu-gou-jian-fa-bu-github-actions-gong-zuo-liu-makefile-yu-jing-xiang-fa-bu) 中的完整质量门禁。