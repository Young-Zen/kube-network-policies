判决日志是 kube-network-policies 可观测性体系的核心机制：它将每个数据包的策略评估结果（accept 或 deny）以结构化日志形式输出，供审计、告警与排障使用。本页剖析该机制的三个支柱——`--log-verdicts` 的三档模式过滤、**脱离包处理路径**的两阶段异步架构，以及基于 klog 的 JSON 结构化输出——并解释其设计取舍：为何判决日志绝不能拖慢判决本身。需要先说明的是，本项目中存在两类逐包日志：**判决条目**（verdict entry，每包一条，异步输出）与**评估轨迹**（evaluation trace，每包多条，同步输出且仅在 `-v=4` 启用），两者职责截然不同，本文将分别剖析。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L95-L104)
Sources: [json-logging.md](docs/json-logging.md#L9-L17)

## 两级日志体系：判决条目与评估轨迹

从第一性原理出发，逐包日志面临一个根本矛盾：日志越详细越有利于排障，但包处理路径是数据面的热路径，任何同步写日志的开销都会直接转化为网络延迟。该项目的解法是将日志拆分为两级，按代价与用途分层：

| 维度 | 判决条目 | 评估轨迹 |
|------|---------------------|--------------------------------|
| 条目数量 | 每包 1 条 | 每包多条（每个方向 + 1 条流水线结果） |
| 输出线程 | 独立写日志 goroutine（异步） | NFQUEUE 回调线程（同步） |
| 生效条件 | 任意 verbosity，由 `--log-verdicts` 控制 | 仅 `-v=4` |
| 主要用途 | 审计、告警、常规排障 | 调试策略评估过程本身 |
| 默认行为 | `deny` 模式默认开启 | 默认关闭（不注入 LoggingPolicy） |

这一分层的判定标准很清晰：判决条目回答"这个包被谁、以什么理由拒绝了"，足以覆盖绝大多数运维场景；评估轨迹回答"策略引擎内部逐步发生了什么"，属于深度调试工具，因此被允许付出同步写日志的代价。官方文档明确建议将 `-v=4` 保留在调试会话中使用。

Sources: [json-logging.md](docs/json-logging.md#L9-L17)
Sources: [json-logging.md](docs/json-logging.md#L79-L92)

## VerdictLogMode：deny / all / none 三种模式

模式系统建立在 `VerdictLogMode` 这一类型之上，它实现了 Go 标准库的 `flag.Value` 接口，因此可以直接挂接为命令行参数 `--log-verdicts`。三个合法值构成一个单调递增的信息量阶梯：`none` 完全关闭，`deny` 仅记录被拒绝的包，`all` 同时记录被接受与被拒绝的包。非法值（包括大小写变体如 `Deny`）会在启动时被 `Set` 方法拒绝并报错，而非静默回退——这类快速失败设计避免了"以为开着审计其实没开"的运维陷阱。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L17-L42)
Sources: [cmd.go](pkg/cmd/cmd.go#L49)

模式到判决的过滤逻辑收敛于 `logs` 方法，其判定矩阵如下（这也是单元测试逐项覆盖的行为契约）：

| 模式 \ 判决 | `VerdictDeny` | `VerdictAccept` |
|-------------|---------------|-----------------|
| `none` | 不记录 | 不记录 |
| `deny`（默认） | 记录 | 不记录 |
| `all` | 记录 | 记录 |

**关键细节**：该过滤发生在 `Log` 方法的最前端、进入缓冲通道之前。这意味着 `none` 模式下被过滤的判决不产生任何内存分配或通道操作，`deny` 模式下海量的 accept 判决也完全零开销——过滤是纯 CPU 的类型比较。默认值 `deny` 在 `NewOptions` 中设定，即开箱即用时系统已经输出被拒绝的包。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L44-L53)
Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L121-L127)
Sources: [cmd.go](pkg/cmd/cmd.go#L32-L37)
Sources: [verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L21-L70)

## 异步架构：脱离包处理路径的两阶段设计

理解该设计的核心问题域：NFQUEUE 回调线程每处理一个包都要产出一次判决，而日志目的地（stdout、容器日志驱动、日志收集器）的速度是不可控的。如果判决线程直接写日志，慢目的地会反压整个数据面——这是不可接受的。`VerdictLogger` 的解法是经典的**生产者-消费者**解耦，配以三个精心设计的安全阀：

```mermaid
flowchart LR
    subgraph S1["包处理路径（NFQUEUE 回调线程）"]
        A["PolicyEngine.EvaluatePacket"] --> B["logVerdict 归因"]
        B --> C["VerdictLogger.Log"]
    end
    C -->|"select/default<br/>永不阻塞投递"| D[("records channel<br/>容量 4096")]
    C -->|"缓冲已满"| E["丢弃并递增<br/>verdict_log_dropped 指标"]
    D --> F["写日志 goroutine<br/>Run(ctx)"]
    F --> G["klog 输出<br/>文本 / JSON"]
```

图中前置概念：生产者是策略引擎所在的数据面线程，消费者是 `cmd.Start` 中以 `go verdictLogger.Run(ctx)` 启动的独立 goroutine，两者仅通过一个带缓冲通道 `records` 通信。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L95-L104)
Sources: [cmd.go](pkg/cmd/cmd.go#L63-L68)

**安全阀一：永不阻塞的生产端。** `Log` 方法向通道投递记录时使用 `select` 配 `default` 分支：通道有空间则入队，已满则直接丢弃并递增 `kube_network_policies_verdict_log_dropped` 计数器。投递路径不含任何阻塞点，因此日志目的地再慢也无法传导到判决线程。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L141-L145)

**安全阀二：以内核背压为参照的缓冲容量。** 缓冲容量 4096 并非任意值——代码注释给出了推导依据：内核 NFQUEUE 最多缓存 1024 个待判决包（对应数据面配置中的 `MaxQueueLen: 1024`），4096 条记录的缓冲意味着即使内核侧连续多轮满载突发，日志缓冲也有数倍吸收空间，之后才进入丢包计数阶段。丢弃被显式计量而非静默发生，运维可通过指标端点监控日志系统健康度。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L89-L93)
Sources: [controller.go](pkg/dataplane/controller.go#L241-L249)
Sources: [metrics.go](pkg/networkpolicy/metrics.go#L11-L18)

**安全阀三：优雅停机排空。** `Run` 方法在 `ctx` 结束后不立即返回，而是进入内层循环将通道中已缓冲的记录全部写出——保证进程退出前最后一个判决也不丢失。这一行为有专门的测试 `TestVerdictLogger_RunWritesBufferedRecordsOnShutdown` 验证：预置 3 条记录后取消上下文，断言 3 条全部落盘。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L154-L172)
Sources: [verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L208-L223)

### verdictRecord：与包内存解耦的快照

两阶段设计隐含一个内存安全问题：包对象归调用方（数据面控制器）所有，判决之后即可复用，而写日志 goroutine 会在稍后才读取记录。因此 `verdictRecord` 在投递时做完整值拷贝——ID、协议族、协议、以 `netip.AddrPort` 值类型表示的源/目的地址端口、TCP 标志位全部脱离原包内存。其中 `addrPort` 辅助函数特别处理了 `net.IP` 别名问题，将其转为不可变值类型。唯一保留的指针是 `srcPod`/`dstPod`（指向 informer 缓存中的 Pod 信息，未知 IP 时为 nil），这是有意为之的轻量归因引用。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L63-L87)
Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L148-L152)

## 引擎归因：evaluator 与 direction 字段的语义

判决日志的审计价值很大程度取决于两个字段：`direction`（产生判决的流水线方向）与 `evaluator`（做出判决的评估器名称）。归因逻辑位于 `PolicyEngine.logVerdict`，其规则来源于评估流水线的结构——引擎先跑 egress 流水线，deny 则提前返回；再跑 ingress 流水线，deny 提前返回；两条流水线都放行则最终 accept：

| 评估结果 | direction 字段 | evaluator 字段 |
|----------|----------------|----------------|
| egress 流水线 deny | `egress` | 拒绝它的评估器名称（如 `StandardNetworkPolicy`） |
| ingress 流水线 deny | `ingress` | 拒绝它的评估器名称 |
| 流水线中某评估器显式 accept | `ingress` | 该评估器名称 |
| 无任何评估器有最终判决（默认放行） | **空字符串** | **空字符串** |

**空字符串即信号**：当包因"没有任何策略适用"而被默认接受时，引擎将两个置为空——读到空的 `direction`/`evaluator` 就意味着这个包根本没有命中任何策略，而非被某条策略显式放行。这一约定在测试中有明确断言（`direction=""`、`evaluator=""`）。另外值得注意的是，引擎在评估入口就将包 ID 注入上下文 logger，因此同属一个包的所有 V(4) 轨迹条目自动携带 `id` 字段，与判决条目形成关联链。

Sources: [engine.go](pkg/networkpolicy/engine.go#L65-L92)
Sources: [engine.go](pkg/networkpolicy/engine.go#L94-L107)
Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L80-L86)
Sources: [verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L157-L206)

## 判决条目与 JSON 结构化输出

控制器通过 Kubernetes `component-base` 日志框架支持 `--logging-format=json` 参数（standard 变体的 main.go 导入了 JSON 注册包），输出机器可读的结构化条目。判决条目的完整字段清单如下：

| 字段 | 含义 | 示例值 |
|------|------|--------|
| `msg` | 恒为 `"Packet verdict"` | `"Packet verdict"` |
| `id` | 包 ID，关联同一包的评估轨迹 | `9` |
| `verdict` | 判决结果 | `"deny"` / `"accept"` |
| `family` / `protocol` | IP 族与传输协议 | `"IPv4"`、`"TCP"` |
| `src` / `dst` | 源/目的 IP:端口（`netip.AddrPort` 渲染，IPv6 亦可用 `split(":")` 取端口） | `"10.0.1.3:40243"` |
| `srcPod` / `dstPod` | Pod 归因，`"namespace/name"`，集群外流量为 `"external"` | `"default/frontend"` |
| `direction` | 判决流水线，默认放行为空 | `"ingress"` |
| `evaluator` | 判决评估器，默认放行为空 | `"StandardNetworkPolicy"` |
| `tcpFlags` | TCP 标志位（逗号分隔），非 TCP 为空 | `"SYN"` |

其中 `tcpFlags` 承载了隐含的连接状态信息：`"SYN"` 表示新建连接的首包，而 `"PSH,ACK"`、`"FIN,ACK"` 之类的值属于已建立连接中被再次评估的包——出现在严格模式撤销已有连接、或包早于代理启动的场景。严格模式重评估时引擎使用的包是从 conntrack 流表合成的（`PacketFromFlow`），其 ID 为 0 且无载荷，对应判决条目中 `id=0`、无 `tcpFlags` 的形态。`"external"` 归因约定由 `podKey` 函数统一实现，LoggingPolicy 与 VerdictLogger 共用同一实现，保证两类日志口径一致。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L174-L197)
Sources: [json-logging.md](docs/json-logging.md#L40-L71)
Sources: [conntrack.go](pkg/dataplane/conntrack.go#L20-L51)
Sources: [engine.go](pkg/engine.go)

### 文本格式与 JSON 格式的渲染差异

同一判决条目在两种格式下的信息等价，但载荷处理不同。JSON 模式下 `Packet` 结构体通过实现 `logr.Marshaler` 接口的 `MarshalLog` 方法序列化——该方法显式省略 `Payload` 字段，只输出五元组与 `Established` 标志，避免原始字节污染 JSON 流；文本格式则通过 `String` 方法渲染为带 hex dump 的多行块。这一对比体现了日志框架的结构化思想：同样的数据结构，机器消费与人类消费各取所需。

| 对比项 | 文本格式（默认） | JSON 格式（`--logging-format=json`） |
|--------|------------------|--------------------------------------|
| 评估轨迹中的包载荷 | 原始 hex dump 多行块 | 省略 Payload，输出结构化五元组对象 |
| 单条日志形态 | `k=v` 键值对单行（判决条目） | 单行 JSON 对象，可直接 `jq` 过滤 |
| 适用场景 | 人工阅读、`kubectl logs` 直接查看 | 告警规则、日志管道、自动化分析 |

Sources: [packet.go](pkg/network/packet.go#L61-L80)
Sources: [json-logging.md](docs/json-logging.md#L135-L155)
Sources: [main.go](cmd/kube-network-policies/standard/main.go#L41)

## LoggingPolicy：`-v=4` 下的评估轨迹

评估轨迹由一个特殊评估器实现：`LoggingPolicy` 是一个"只看不判"的策略——它实现 `PolicyEvaluator` 接口，对每个方向的包输出一条 `Evaluating packet` 条目（含五元组与源/目的 Pod 归因），然后恒返回 `VerdictNext` 将评估权交还给后续评估器。它的装配完全由启动时的 verbosity 决定：main.go 中 `if klog.V(4).Enabled()` 才将其插入评估器序列的首位（"Logging evaluator must go first"），因此低于 `-v=4` 运行时这些条目根本不产生，而不仅仅是被日志级别过滤。

```mermaid
sequenceDiagram
    participant NF as NFQUEUE 回调线程
    participant EN as PolicyEngine
    participant LP as LoggingPolicy（仅 -v=4 注入）
    participant VL as VerdictLogger（异步）
    NF->>EN: EvaluatePacket(packet)
    EN->>LP: EvaluateEgress / EvaluateIngress
    LP-->>NF: 同步输出 "Evaluating packet"（阻塞包路径）
    LP-->>EN: VerdictNext
    EN->>EN: 各策略评估器流水线
    EN->>NF: V(4) 输出流水线结果（同步）
    EN->>VL: Log(record)（永不阻塞）
    VL-->>VL: 独立 goroutine 异步写 "Packet verdict"
    EN-->>NF: 返回最终判决
```

图中前置概念：实线调用均发生在包处理路径上，LoggingPolicy 与引擎的 V(4) 结果条目都是**同步写**——这正是轨迹日志被限制在调试场景的原因；只有最后一行的判决记录投递是异步的。运行时还需注意：V(4) 门控是进程启动时的静态决策，运行中调整 verbosity 不会动态增删 LoggingPolicy。

Sources: [logging.go](pkg/networkpolicy/logging.go#L43-L65)
Sources: [main.go](cmd/kube-network-policies/standard/main.go#L159-L168)
Sources: [json-logging.md](docs/json-logging.md#L94-L133)

## 背压治理与运维要点

判决日志系统的可靠性可通过 `:9080` 指标端点观测，核心指标为 `kube_network_policies_verdict_log_dropped`（因缓冲满而未落盘的判决数）。它的非阻塞丢弃语义有专门测试覆盖：`TestVerdictLogger_LogDoesNotBlock` 在无人消费日志器的情况下连续投递 3 条记录，断言缓冲 2 条、丢弃 1 条且计数器精确递增——这组测试同时锁定了"永不阻塞"与"丢弃必计量"两个行为契约。指标注册采用 `sync.Once` 保证幂等，避免测试与主流程重复注册导致 panic。

Sources: [metrics.go](pkg/networkpolicy/metrics.go#L11-L35)
Sources: [verdictlog_test.go](pkg/networkpolicy/verdictlog_test.go#L131-L163)

运维层面的推荐姿势：生产环境保持默认 `-v=2` 与 `--log-verdicts=deny`，判决条目即可支撑绝大多数审计与告警需求；`--log-verdicts=all` 会记录全部流量，适用于取证与容量分析，但日志量与集群连接数成正比，需评估日志管道吞吐；`-v=4` 评估轨迹仅用于调试会话，用完即关。若 `verdict_log_dropped` 持续增长，说明日志目的地已成瓶颈，应优先扩容日志管道而非加大缓冲——丢包计数正是为此类容量决策提供依据。

Sources: [json-logging.md](docs/json-logging.md#L19-L28)
Sources: [json-logging.md](docs/json-logging.md#L73-L77)

## jq 排障速查

判决条目的 JSON 形态使其成为可编程的审计数据源。以下查询均可在默认 verbosity 下运行（末条除外），假设日志通过 `kubectl logs -n kube-system -l k8s-app=kube-network-policies --follow` 获取：

| 排障目标 | jq 表达式 |
|----------|-----------|
| 所有被拒绝的包 | `select(.verdict == "deny")` |
| 仅 egress 方向的拒绝 | `select(.verdict == "deny" and .direction == "egress")` |
| 某评估器做出的拒绝 | `select(.verdict == "deny" and .evaluator == "ClusterNetworkPolicyAdmin")` |
| 来自特定 Pod 的流量 | `select(.srcPod == "default/frontend")` |
| 面向集群外的流量 | `select(.dstPod == "external")` |
| 目的端口 8080 的判决 | `select(.verdict != null and (.dst \| split(":") \| last) == "8080")` |
| 按目的 Pod 汇总拒绝数 | `select(.verdict == "deny") \| .dstPod` + `sort \| uniq -c` |
| 跟踪单个包的全轨迹（需 `-v=4`） | `select(.id == 42)` |

最后一个查询是两级日志体系协同的典型场景：取判决条目的 `id`，即可串联同一包的评估轨迹与流水线结果条目（`"Packet denied by egress policy"` 等三种消息），实现从"结果"到"过程"的下钻。

Sources: [json-logging.md](docs/json-logging.md#L157-L243)

## 延伸阅读

判决日志是策略引擎产出的最终"审计凭证"，理解它与周边机制的衔接有助于构建完整的排障链路：想了解判决是如何在评估流水线中产生的，请阅读 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)与[评估流水线与策略层级：ANP、标准 NetworkPolicy、BANP 的执行顺序](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)；想了解判决条目中 `tcpFlags` 与 `id=0` 的严格模式来源，请阅读 [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)；想系统了解 `:9080` 端点上的全部指标，请阅读 [Prometheus 指标体系：数据面与策略引擎的关键度量与 :9080 指标端点](23-prometheus-zhi-biao-ti-xi-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian)；若要从零部署并实践本页的 jq 查询，请从[快速开始：使用 KIND 搭建本地集群并部署验证](2-kuai-su-kai-shi-shi-yong-kind-da-jian-ben-di-ji-qun-bing-bu-shu-yan-zheng)入手。