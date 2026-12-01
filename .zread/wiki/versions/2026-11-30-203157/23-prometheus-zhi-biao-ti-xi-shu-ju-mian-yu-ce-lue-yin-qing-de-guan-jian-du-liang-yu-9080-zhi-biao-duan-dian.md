本文系统性地剖析 kube-network-policies 的可观测性骨架：指标如何从代码中的 `prometheus` 客户端注册，经 `:9080` 端点的 `/metrics` HTTP 端点暴露给 Prometheus 抓取，以及数据面（包处理耗时、NFQUEUE 队列状态）与策略引擎（无法解析 IP、判决日志背压）两组共 9 个指标的精确语义、标签维度与插桩位置。理解这套指标是性能调优与故障排查的基础。

## 指标暴露链路：从 cmd.Start 到 :9080/metrics

指标的暴露采用一个极简的集中式设计：四个二进制变体（standard、npa-v1alpha2、npa-v1beta1、iptracker）的 `main` 函数最终都汇入同一个 `pkg/cmd` 包的 `Start` 函数。绑定地址由 `--metrics-bind-address` 命令行参数控制，默认值为 `:9080`，并在各变体的 `main` 中于启动早期用 `net.SplitHostPort` 做格式校验——格式非法时直接退出，而非在运行中途才发现问题。这种"共享入口"模式保证了无论用户运行哪个变体，指标端点的行为完全一致。

Sources: [cmd.go](pkg/cmd/cmd.go#L40-L55), [main.go](cmd/kube-network-policies/standard/main.go#L68-L71)

`Start` 函数中，指标服务器的实现只有两行核心代码：用 `promhttp.Handler()` 注册标准的 `/metrics` 路径，然后在独立 goroutine 中 `ListenAndServe`。它服务的是 Prometheus Go 客户端的**默认注册表**（`prometheus.DefaultRegisterer`），因此任何调用 `prometheus.MustRegister` 的包，其指标都会自动出现在抓取结果中——这正是两个指标包无需感知 HTTP 层的原因。值得注意的是，HTTP 服务失败不会使进程崩溃，仅通过 `utilruntime.HandleError` 上报，数据面控制器仍会继续运行。

Sources: [cmd.go](pkg/cmd/cmd.go#L70-L77)

部署层面无需任何额外配置即可获得指标端点：官方 Helm Chart 的 DaemonSet 模板只传入 `--hostname-override`、`--v`、`--nfqueue-id` 三个参数，未覆盖 `--metrics-bind-address`，因此默认监听 `:9080`；又因为 Pod 使用 `hostNetwork: true` 运行，该端点直接绑定在宿主机网络命名空间上，Prometheus 以 Node 端点方式抓取即可，项目自身的性能测试文档也明确说明"agents 在 9080 端口的 `/metrics` 端点暴露指标"。

Sources: [daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L26-L45), [README.md](docs/testing/README.md#L5-L7)

下图概括了从变体入口到 Prometheus 抓取的完整链路：

```mermaid
flowchart LR
    subgraph variants["四个代理变体 (cmd/...)"]
        M1["standard"]
        M2["npa-v1alpha2"]
        M3["npa-v1beta1"]
        M4["iptracker(代理版)"]
    end
    START["cmd.Start()"] --> HTTP["HTTP Server :9080<br/>/metrics → promhttp.Handler()"]
    M1 --> START
    M2 --> START
    M3 --> START
    M4 --> START
    subgraph metricpkgs["指标定义包"]
        DP["pkg/dataplane<br/>7 个数据面指标"]
        NP["pkg/networkpolicy<br/>2 个引擎指标"]
    end
    REG["prometheus.DefaultRegisterer<br/>(默认注册表)"]
    DP -- "MustRegister (sync.Once)" --> REG
    NP -- "MustRegister (sync.Once)" --> REG
    REG --> HTTP
    HTTP -->|"Prometheus 抓取"| PROM["Prometheus / Grafana"]
```

Sources: [cmd.go](pkg/cmd/cmd.go#L57-L78)

## 数据面指标：包处理性能与 NFQUEUE 队列健康

`pkg/dataplane/metrics.go` 集中定义了 7 个指标，全部以 `kube_network_policies` 为命名空间，可分为两个语义组。第一组是**包处理性能**（3 个）：直方图 `packet_process_time` 按协议与 IP 族两个维度记录单包处理耗时的分布，桶边界从 1 微秒到 100 毫秒非均匀分布——低段密集（1/10/50/200/500/750/1000 微秒）用于刻画正常路径，高段稀疏（2/5/10/100 毫秒）用于捕捉异常长尾；Summary `packet_process_duration_microseconds` 提供不依赖桶近似的 p50/p90/p99 分位数，其允许误差分别收敛到 0.05/0.01/0.001；Counter `packet_count` 则按协议、IP 族与判决结果三维度累计处理的数据包总数。

Sources: [metrics.go](pkg/dataplane/metrics.go#L17-L40)

第二组是 **NFQUEUE 队列健康**（4 个 Gauge），它们是判断"用户态策略评估是否跟得上内核流量"的核心信号：`nfqueue_queue_total` 反映当前积压在队列中等待判决的包数；`nfqueue_queue_dropped` 统计内核因队列已满而强制丢弃的包数；`nfqueue_user_dropped` 统计 netlink 子系统因用户态 socket 缓冲区满而丢弃的包数；`nfqueue_packet_id` 记录最近入队包的单调递增 ID，可作为队列活跃度的低成本探针。四者均以 `queue` 为标签，支持 `--queue-balance` 场景下的多队列监控。

Sources: [metrics.go](pkg/dataplane/metrics.go#L42-L65)

需要特别注意 `packet_count` 的 `verdict` 标签取值：它并非策略引擎的 accept/deny，而是 nfqueue 最终判决的字符串形式，由 `verdictString` 函数将 nfqueue 的整型判决映射为 `accept`、`drop` 或 `unknown`。由于回调函数在包解析失败或控制器不可用时会先应用默认判决（fail-open 模式下为 accept），这些"降级判决"同样会进入计数——这让 `verdict="drop"` 的速率成为策略拒绝率与系统降级状态的联合信号，排查时需结合判决日志区分成因。

Sources: [controller.go](pkg/dataplane/controller.go#L388-L399), [controller.go](pkg/dataplane/controller.go#L254-L268)

| 指标全名 | 类型 | 标签 | 语义要点 |
|---|---|---|---|
| `kube_network_policies_packet_process_time` | Histogram | protocol, family | 单包处理耗时（微秒），11 个桶覆盖 1µs–100ms |
| `kube_network_policies_packet_process_duration_microseconds` | Summary | — | p50/p90/p99 分位数，误差 0.05/0.01/0.001 |
| `kube_network_policies_packet_count` | Counter | protocol, family, verdict | 处理包数，verdict ∈ {accept, drop, unknown} |
| `kube_network_policies_nfqueue_queue_total` | Gauge | queue | 当前排队待处理包数 |
| `kube_network_policies_nfqueue_queue_dropped` | Gauge | queue | 内核因队列满丢弃的包数 |
| `kube_network_policies_nfqueue_user_dropped` | Gauge | queue | netlink 缓冲区满导致的丢包数 |
| `kube_network_policies_nfqueue_packet_id` | Gauge | queue | 最近入队包的 ID（单调递增） |

Sources: [metrics.go](pkg/dataplane/metrics.go#L17-L65)

## 插桩与采集：判决回调计时与 30 秒队列轮询

性能指标的插桩点位于 NFQUEUE 回调函数内部，采用 Go 惯用的 `defer` 模式：进入回调时记录 `startTime`，随后立即注册一个 defer 块，它会在**函数返回时**（即判决已通过 `SetVerdictWithOption` 回注内核之后）执行三项记录——直方图按 `protocol`/`family` 观察、Summary 观察全局分布、Counter 按三维标签递增。这意味着计时覆盖了"解析包 → 策略评估 → 判决回注"的完整用户态开销，而非仅策略引擎部分，是评估端到端拦截成本的真实口径。

Sources: [controller.go](pkg/dataplane/controller.go#L260-L287)

队列状态指标则走完全不同的采集路径：控制器 `Run` 启动后调用 `registerMetrics` 完成一次性注册，随后启动一个每 **30 秒**执行一次的 `wait.UntilWithContext` 循环，读取 `/proc/net/netfilter/nfnetlink_queue` 这个内核 procfs 接口，将每行解析为 9 个字段（队列号、queue_total、queue_dropped、user_dropped、id_sequence 等），再逐队列写入对应 Gauge。这是一个典型的**拉取式内核状态镜像**设计——Gauge 值始终是最近一次轮询的快照，而非实时值；解析失败时记录错误并跳过本轮，不会中断采集循环。

Sources: [controller.go](pkg/dataplane/controller.go#L195-L215), [metrics.go](pkg/dataplane/metrics.go#L83-L100)

一次包处理与指标记录的时序关系如下：

```mermaid
sequenceDiagram
    participant K as 内核 NFQUEUE
    participant C as Controller 回调 (fn)
    participant E as PolicyEngine
    K->>C: 新建连接首包入队（上限 1024）
    C->>C: startTime = time.Now()
    C->>C: ParsePacket / isEstablished / Reply 反转
    C->>E: EvaluatePacket(ctx, packet)
    E-->>C: accept / deny
    C->>K: SetVerdictWithOption + ct label
    Note over C: defer 在回调返回时触发
    C->>C: packet_process_time{protocol,family}.Observe(µs)
    C->>C: packet_process_duration_microseconds.Observe(µs)
    C->>C: packet_count{protocol,family,verdict}.Inc()
```

Sources: [controller.go](pkg/dataplane/controller.go#L243-L305)

## 策略引擎指标：无法解析 IP 与判决日志背压

`pkg/networkpolicy/metrics.go` 定义了两个从不同视角反映"策略输入质量"的指标。第一个是 `unresolved_ip_count`（CounterVec，标签 `endpoint` 取 `source` 或 `destination`）：策略引擎在每次 `EvaluatePacket` 的入口处对各查询一次 Pod 信息提供者，任何一端无法解析为已知 Pod 即递增对应标签的计数。这个指标的价值在于其语义的双重性——集群外流量（ingress 边界流量）天然不可解析，属于预期基线；但如果来自 Pod 网段的流量也持续计数，则暴露了 Pod 信息提供者的盲区（如 Pod 信息尚未同步的竞态窗口），这正是引擎注释中"also hides pods the agent does not know about"所警示的问题。排查该指标时应关联 Pod 信息解析回退链路。

Sources: [metrics.go](pkg/networkpolicy/metrics.go#L20-L28), [engine.go](pkg/networkpolicy/engine.go#L54-L63)

第二个是 `verdict_log_dropped`（无标签 Counter）：判决日志采用**脱离包处理路径的异步设计**，引擎将判决记录投入一个容量为 4096 的缓冲 channel，由独立 goroutine 消费写出；当日志目的地写入速度跟不上判决产生速度、缓冲填满时，新记录被静默丢弃并递增此计数。设计注释中给出了容量依据：内核 NFQUEUE 最多积压 1024 个包，4096 的缓冲可以吸收多轮突发而不丢记录。因此 `verdict_log_dropped > 0` 是"审计完整性受损"的明确信号，而**不是**丢包信号——数据包本身已被正常判决，只是其判决未被记入日志。

Sources: [verdictlog.go](pkg/networkpolicy/verdictlog.go#L89-L99), [verdictlog.go](pkg/networkpolicy/verdictlog.go#L141-L145)

| 指标全名 | 类型 | 标签 | 触发条件 |
|---|---|---|---|
| `kube_network_policies_verdict_log_dropped` | Counter | — | 判决日志缓冲（4096 条）满，记录被丢弃 |
| `kube_network_policies_unresolved_ip_count` | CounterVec | endpoint=source/destination | 源/目的 IP 无法解析为已知 Pod，按外部流量评估 |

Sources: [metrics.go](pkg/networkpolicy/metrics.go#L11-L28)

## 注册模型：两个包、两条 sync.Once 幂等路径

指标注册在架构上刻意分散在两个包中，各自遵循"谁定义谁注册"的所有权原则：`dataplane.registerMetrics(ctx)` 在控制器 `Run` 中调用，注册 7 个数据面指标；`networkpolicy.registerMetrics()` 则有两个调用点——`NewPolicyEngine` 构造函数与 VerdictLogger 的构造函数，因为这两个指标分别由引擎和日志器产生。三条路径全部由包级 `sync.Once` 保护，无论构造顺序与调用次数如何，`prometheus.MustRegister` 对每个收集器只执行一次——这不仅是性能优化，更是正确性要求：`MustRegister` 对重复注册同一收集器会直接 panic，`sync.Once` 是防止多实例构造导致进程崩溃的防御机制。

Sources: [metrics.go](pkg/dataplane/metrics.go#L67-L81), [metrics.go](pkg/networkpolicy/metrics.go#L30-L37), [engine.go](pkg/networkpolicy/engine.go#L35-L41), [verdictlog.go](pkg/networkpolicy/verdictlog.go#L112-L119)

```mermaid
flowchart TD
    subgraph dataplane_pkg["pkg/dataplane"]
        RUN["Controller.Run()"] --> REG1["registerMetrics(ctx)<br/>sync.Once"]
        REG1 --> R1["7 个指标 MustRegister"]
        LOOP["30s 轮询 goroutine"] --> GAUGES["4 个 nfqueue Gauge"]
        CALLBACK["nfqueue 回调 defer"] --> HSC["直方图 + Summary + CounterVec"]
    end
    subgraph networkpolicy_pkg["pkg/networkpolicy"]
        NEWENGINE["NewPolicyEngine()"] --> REG2["registerMetrics()<br/>sync.Once"]
        NEWVL["newVerdictLogger()"] --> REG2
        REG2 --> R2["2 个指标 MustRegister"]
        EVAL["EvaluatePacket"] --> UNRES["unresolved_ip_count"]
        LOGBACK["日志缓冲满"] --> VLD["verdict_log_dropped"]
    end
    R1 & R2 --> DEFREG["prometheus 默认注册表"]
```

Sources: [controller.go](pkg/dataplane/controller.go#L195-L215), [metrics.go](pkg/networkpolicy/metrics.go#L32-L37)

## 运维解读：信号 → 含义 → 动作

将上述指标组合成排查矩阵，是这套体系在运维中的实际价值所在。核心推理链是：数据包拦截依赖用户态及时回注判决，任何"队列积压 → 丢弃"的路径都意味着判决被内核默认行为取代（fail-open 时放行、strict 时丢弃），因此队列指标是**正确性信号**，而耗时指标是**容量信号**，二者需联合解读。

| 观测信号 | 架构含义 | 排查方向 |
|---|---|---|
| `nfqueue_queue_total` 持续偏高 | 用户态评估速度落后于流量到达速率 | 检查节点 CPU 限流，对照 `packet_process_time` 高分位数 |
| `nfqueue_queue_dropped` / `nfqueue_user_dropped` 增长 | 队列（上限 1024）或 netlink 缓冲区已满，包被内核按默认策略处置 | 属于降级状态；确认 fail-open 配置并扩容处理能力 |
| `packet_count{verdict="drop"}` 速率异常 | 策略拒绝流量，或解析失败/fail-open=false 下的降级丢弃 | 结合判决日志区分"策略性 deny"与"系统性丢弃" |
| `unresolved_ip_count` 中 source 突增 | Pod 网段流量无法归属到 Pod | 检查 NRI 是否启用、Pod 信息同步竞态窗口 |
| `verdict_log_dropped` > 0 | 日志后端吞吐不足，审计记录不完整 | 降低 `--log-verdicts` 级别（all→deny→none）或提升日志后端能力 |

Sources: [controller.go](pkg/dataplane/controller.go#L243-L250), [verdictlog.go](pkg/networkpolicy/verdictlog.go#L89-L99)

## 小结与延伸阅读

这套指标体系的设计哲学与项目本体一脉相承：**小而精确**。数据面的 7 个指标直接对应 NFQUEUE 架构的三个关键量——每包处理成本（直方图 + Summary 双口径）、流量规模（Counter 三维度）、队列饱和度（4 个内核状态镜像）；策略引擎的 2 个指标则守护评估输入的完整性与审计输出的完整性。所有指标均在默认注册表上以 `sync.Once` 幂等注册，通过共享的 `cmd.Start` 在 `:9080/metrics` 统一暴露，无需任何部署侧配置。

建议按以下路径深入：

- 理解指标背后的包处理模型：[数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)
- 深挖 `verdict_log_dropped` 背后的异步日志设计：[判决日志：deny/all/none 模式、脱离包处理路径的异步日志与 JSON 结构化输出](24-pan-jue-ri-zhi-deny-all-none-mo-shi-tuo-chi-bao-chu-li-lu-jing-de-yi-bu-ri-zhi-yu-json-jie-gou-hua-shu-chu)
- 实践指标采集与压测方法：[性能微基准方法论：Prometheus 采集、ApacheBench 压测与 conntrack 容量调优](27-xing-neng-wei-ji-zhun-fang-fa-lun-prometheus-cai-ji-apachebench-ya-ce-yu-conntrack-rong-liang-diao-you)
- 排查 `unresolved_ip_count` 的输入链路：[Pod 信息提供者：Informer、本地解析器与多级 IP 解析回退机制](17-pod-xin-xi-ti-gong-zhe-informer-ben-di-jie-xi-qi-yu-duo-ji-ip-jie-xi-hui-tui-ji-zhi)
- 自定义指标绑定地址等运行参数：[命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)