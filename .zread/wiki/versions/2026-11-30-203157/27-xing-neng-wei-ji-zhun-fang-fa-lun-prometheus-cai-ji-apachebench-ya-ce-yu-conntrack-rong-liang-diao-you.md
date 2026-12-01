本文档系统阐述 kube-network-policies 的集群级性能微基准方法论。该体系由四个环节构成：配置 Prometheus 抓取代理在 `:9080` 暴露的指标、部署受策略管控的 HTTP 后端、以 ApacheBench Job 生成海量新建连接、最后在 Grafana 中关联观测延迟与丢包并调优 conntrack 容量。它与进程内的 Go 基准测试（参见[单元测试与基准测试](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lue)）互补：Go 基准度量单次策略评估的微观开销，而本文方法论度量系统在真实内核路径下的端到端吞吐与饱和行为。

Sources: [README.md](docs/testing/README.md#L1-L7)

## 方法论全景：为什么必须生成"新建连接"

理解这套压测设计的前提，是数据面的核心设计哲学：kube-network-policies 只在**连接建立的首包**上执行用户态策略评估，已建立连接的后续包由内核 conntrack 快速路径放行，完全不进入 NFQUEUE。这意味着如果压测工具使用 HTTP keepalive 或 HTTP/2 多路复用，单个 TCP 连接承载成千上万个请求，只有第一个请求会触发策略评估，其余全部绕过数据面，压测结果将失去意义。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L43)

因此 `docs/testing/README.md` 明确规定了两条负载生成约束：其一，禁用 keepalive、HTTP/2 及一切在相同连接上多路复用请求的协议，迫使每个请求都产生一条新连接；其二，当目标 IP 和端口固定时（ClusterIP Service 场景），一对端点之间的并发连接数受源端临时端口数量硬性限制——默认范围 `32768 60999` 意味着单个客户端 Pod 到单个 Service 的连接上限约为 28,000 条。

Sources: [README.md](docs/testing/README.md#L9-L18)

整个方法论的工作流如下，每一步的产物都是下一步的输入：

```mermaid
flowchart TD
    A["① 配置 Prometheus 抓取<br/>目标: 节点IP:9080/metrics"] --> B["② 部署 HTTP 后端<br/>10 副本 agnhost + ClusterIP Service"]
    B --> C["③ 运行 ApacheBench Job<br/>50 个 Pod × ab -n 10000 -c 1000"]
    C --> D{"观测指标与内核日志"}
    D -- "nf_conntrack: table full" --> E["调优 nf_conntrack_max<br/>重跑压测"]
    E --> C
    D -- "指标平稳、无丢包" --> F["采集延迟/吞吐基线<br/>对比不同策略规模"]
```

## 第一步：Prometheus 指标采集

代理的指标端点由 `--metrics-bind-address` 参数控制，默认值 `:9080`，程序启动时通过标准库 HTTP 服务器在 `/metrics` 路径挂载 `promhttp.Handler()`。由于安装清单（原生 YAML 与 Helm Chart 均如此）将 Pod 配置为 `hostNetwork: true`，指标服务器直接绑定在**节点网络命名空间**上——Prometheus 抓取目标应当配置为节点 IP 加 9080 端口，无需 Service 中转。

Sources: [cmd.go](pkg/cmd/cmd.go#L44) [cmd.go](pkg/cmd/cmd.go#L70-L77) [install.yaml](install.yaml#L58) [daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L18)

基准测试需要重点关注的指标分为两组。第一组是**逐包指标**，在每次包处理的 defer 路径中同步记录：`packet_process_time` 直方图（按 protocol/family 标签划分，桶从 1μs 到 100000μs）、`packet_process_duration_microseconds` 摘要（内置 p50/p90/p99 分位数）以及 `packet_count` 计数器（按 protocol/family/verdict 三维划分）。

Sources: [metrics.go](pkg/dataplane/metrics.go#L18-L40) [controller.go](pkg/dataplane/controller.go#L281-L286)

第二组是 **NFQUEUE 队列饱和度指标**，由一个每 30 秒运行一次的后台采集器从 `/proc/net/netfilter/nfnetlink_queue` 读取并更新：`nfqueue_queue_total`（当前排队等待用户态判决的包数）、`nfqueue_queue_dropped`（内核因队列满而丢弃的包数）、`nfqueue_user_dropped`（netlink socket 缓冲区满导致的丢弃数）和 `nfqueue_packet_id`（最近入队包的 ID，可用于推算处理速率）。

Sources: [controller.go](pkg/dataplane/controller.go#L199-L215) [metrics.go](pkg/dataplane/metrics.go#L42-L64) [metrics.go](pkg/dataplane/metrics.go#L98-L153)

| 指标名 | 类型 | 标签 | 基准测试中的意义 |
|---|---|---|---|
| `kube_network_policies_packet_process_time` | Histogram | protocol, family | 单包用户态处理耗时的分布，核心延迟指标 |
| `kube_network_policies_packet_process_duration_microseconds` | Summary | — | p50/p90/p99 处理延迟，无需手动聚合 |
| `kube_network_policies_packet_count` | Counter | protocol, family, verdict | 吞吐基线；verdict 维度区分 accept/drop |
| `kube_network_policies_nfqueue_queue_total` | Gauge | queue | 排队深度持续增长 = 用户态处理成为瓶颈 |
| `kube_network_policies_nfqueue_queue_dropped` | Gauge | queue | 内核侧丢包，直接对应业务失败 |
| `kube_network_policies_nfqueue_user_dropped` | Gauge | queue | netlink 缓冲区溢出，用户态读取跟不上 |

最小可用的 Prometheus 抓取配置示例如下（hostNetwork 模式下以节点为抓取目标）：

```yaml
scrape_configs:
  - job_name: kube-network-policies
    static_configs:
      - targets: ['<节点IP>:9080']
```

## 第二步：构造面向新建连接的压测目标

`docs/testing/backend.yaml` 定义了压测靶标：一个 10 副本的 Deployment，运行 `agnhost:2.39` 镜像的 `netexec` 子命令（监听 80 端口的通用 HTTP 测试服务器），外加一个 ClusterIP 类型的 Service `test-service` 将流量负载均衡到这些副本。

Sources: [backend.yaml](docs/testing/backend.yaml#L1-L36)

这里有一个容易被忽略的架构细节：**必须经由 ClusterIP Service 访问而不是直连 Pod IP**。Service 的 DNAT 意味着每条新连接都会在 conntrack 表中占据条目（原始五元组与转换后五元组各占一条记录视角），这正是后续 conntrack 容量问题被放大的机制基础。同时 10 个副本分散了 Service 后端的接受能力，使压测瓶颈更可能出现在数据面与内核而非单一 HTTP 进程。

| 靶标参数 | 值 | 设计意图 |
|---|---|---|
| 副本数 | 10 | 分散后端接受队列，避免单进程饱和 |
| 镜像 | `agnhost:2.39` (`netexec`) | Kubernetes e2e 标准测试服务器，行为可复现 |
| Service 类型 | ClusterIP | 引入 DNAT，确保 conntrack 条目被创建 |
| 端口 | 80 → 80 | 固定目的端口，触发临时端口上限约束 |

## 第三步：ApacheBench 压测 Job 与结果解读

负载生成器是一个 Kubernetes Job（`job_poller.yaml`），使用 `httpd:2` 镜像自带的 `ab`（ApacheBench）执行压测。参数配置为 `ab -n 10000 -c 1000 -v 1 http://test-service:80/`，配合 `completions: 50` 与 `parallelism: 10`——即同时运行 10 个压测 Pod，每个 Pod 发起 10000 个请求、并发度 1000，总计 50 万个独立请求。每个压测 Pod 都以全新进程运行且不启用 keepalive，保证每秒生成数千条新建连接穿过 NFQUEUE。

Sources: [job_poller.yaml](docs/testing/job_poller.yaml#L1-L15) [README.md](docs/testing/README.md#L20-L23)

| 参数 | 值 | 语义 |
|---|---|---|
| `-n 10000` | 每 Pod 总请求数 | 短时间内集中产生 10⁴ 条新连接 |
| `-c 1000` | 并发连接数 | 接近 ab 单进程的实际上限，制造连接风暴 |
| `-v 1` | 输出详细度 | 打印统计摘要 |
| `completions: 50` | Job 总完成数 | 总计 5×10⁵ 个请求样本 |
| `parallelism: 10` | 同时运行的 Pod 数 | 从 10 个独立源 IP 同时冲击，绕开单源端口上限 |

README 中保留了一次真实运行的 ab 输出样本，其中值得解读的关键读数如下：

Sources: [README.md](docs/testing/README.md#L24-L80)

| ab 输出项 | 样本值 | 解读 |
|---|---|---|
| `Requests per second` | 2316.61 | 单 Pod 的新建连接吞吐基线 |
| `Failed requests (Length: 1274)` | 1274 | 响应未按预期长度完整接收，连接被中途截断的信号 |
| `Connect: mean 188ms / max 4121ms` | 高方差 | SYN 在队列中长时间积压，是饱和的首要征兆 |
| `50% 5ms` vs `99% 3080ms` | 双峰分布 | 一半请求近乎即时完成，尾部请求深度排队 |

双峰延迟分布是这套方法论最关键的观察能力训练点：中位数 5ms 说明数据面常规路径很快，而 99 分位的 3 秒级尾部说明在连接风暴下排队延迟剧烈抬升。此时应当回到 Prometheus 交叉验证 `nfqueue_queue_total` 是否在压测窗口内攀升、`nfqueue_queue_dropped` 是否出现非零增量——ab 的结果只给出"现象"，指标才能给出"归因"。

## 第四步：在 Prometheus/Grafana 中观测延迟与丢包

方法论的闭环在观测层完成。仓库随附了两张 Grafana 截图（`docs/testing/network_policies_latency.png` 与 `docs/testing/network_policies_packet_rate.png`），分别展示包处理延迟与包速率随时间的变化曲线，作为基准报告的期望形态参照。典型的分析查询直接作用于前述指标：`histogram_quantile(0.99, rate(kube_network_policies_packet_process_time_bucket[1m]))` 获取 p99 处理延迟，`rate(kube_network_policies_packet_count{verdict="accept"}[1m])` 获取放行包速率，`nfqueue_queue_dropped` 的增量曲线则是判断数据面过载的一票否决信号。

Sources: [README.md](docs/testing/README.md#L106-L110)

## conntrack 容量调优：从 table full 到 nf_conntrack_max

这套压测最可能首先击穿的资源不是 CPU 也不是 NFQUEUE，而是内核 conntrack 表。原因在于负载特性：每个 HTTP 请求都是一条新连接，每条连接都在 conntrack 表中创建条目，且连接关闭后条目仍按 TIME_WAIT 等超时状态滞留一段时间。当条目数达到 `nf_conntrack_max` 上限时，内核直接丢弃新包，`dmesg` 中出现标志性的刷屏日志：

```
nf_conntrack: nf_conntrack: table full, dropping packet
```

Sources: [README.md](docs/testing/README.md#L82-L96)

README 给出的诊断与调优流程是：先检查当前上限 `cat /proc/sys/net/netfilter/nf_conntrack_max`（默认常见值为 262144），再根据集群规模与压测目标相应调大。调优本质上是一组 sysctl 参数的协同配置：

Sources: [README.md](docs/testing/README.md#L98-L103)

| sysctl 参数 | 默认/示例值 | 调优方向 |
|---|---|---|
| `net.netfilter.nf_conntrack_max` | 262144 | 按“每节点预期并发连接 × 安全系数”调大 |
| `net.netfilter.nf_conntrack_buckets` | max/4 | 哈希桶数，通常随 max 等比例调整（需模块参数） |
| `net.netfilter.nf_conntrack_tcp_timeout_time_wait` | 120s | 压测场景可下调，加速条目回收 |
| `net.ipv4.ip_local_port_range` | 32768–60999 | 扩大源端口空间，抬高单端点连接上限 |

conntrack 容量对 kube-network-policies 还有第二层影响，这也是本仓库实现的独到之处：在 strict mode 下，一个独立的 **firewall enforcer** 会周期性遍历**整张 conntrack 表**，对带有 accept 标签的 TCP/UDP/SCTP ESTABLISHED 条目重新执行策略评估，不再放行的连接被清除标签（`ConntrackUpdate`），使其下一个包重新进入 NFQUEUE 队列接受判决。该执行器的最小运行间隔被刻意设为 30 秒——代码注释直言这是为了"避免遍历 conntrack 表造成过载"。换言之，conntrack 表越大，strict mode 的周期性重评估成本越高；容量调优时必须在"表够用"与"遍历开销可控"之间取得平衡。

Sources: [controller.go](pkg/dataplane/controller.go#L145-L150) [controller.go](pkg/dataplane/controller.go#L417-L424) [controller.go](pkg/dataplane/controller.go#L490-L500)

```mermaid
flowchart TD
    A["firewall enforcer 触发<br/>min 30s / max 1h"] --> B["netlink.ConntrackTableList<br/>列出全部 conntrack 条目"]
    B --> C{"带 accept 标签?<br/>ESTABLISHED?"}
    C -- "否" --> D["跳过"]
    C -- "是" --> E["PacketFromFlow<br/>转换为原始方向的包"]
    E --> F["policyEngine.EvaluatePacket<br/>用当前策略重评估"]
    F -- "仍放行" --> G["不动"]
    F -- "不再放行" --> H["清除标签位<br/>ConntrackUpdate 写回"]
    H --> I["该连接下一包<br/>重新进 NFQUEUE 判决"]
```

accept 标签本身由数据面在接受新建连接时写入：`evaluatePacket` 返回放行后，判决消息附带 `generateLabelMask(CTLabelAccept)` 生成的 128 位掩码作为 conntrack 标签选项，将 `CTLabelAccept`（默认 100）对应的比特位置 1。这一"已放行"标记使内核后续包无需再入队，也是 firewall enforcer 区分"已评估连接"与"待评估连接"的依据。

Sources: [controller.go](pkg/dataplane/controller.go#L290-L297) [conntrack.go](pkg/dataplane/conntrack.go#L68-L90)

## 方法论边界与未来工作

这套微基准当前回答的问题是"在给定新建连接压力下，数据面的处理延迟与吞吐如何"，README 的 Future work 一节明确列出了尚未覆盖的度量维度：内存与 CPU 消耗、包处理延迟（此处指进程内视角的进一步细分）、以及**策略从创建到生效的传播延迟**。作者建议的扩展路径是使用 KWOK 在单个节点或 KIND 集群上模拟大量假节点与假 Pod，从而在单机环境跑出规模变量。

Sources: [README.md](docs/testing/README.md#L113-L123)

方法论将三个自变量作为压测矩阵的输入维度：每秒新建连接数、集群中 Pod 的数量（无论是否被策略选中）、以及作用于目标连接的 NetworkPolicy 数量。这构成了一张清晰的实验设计表——任何性能回归排查都应先固定其中两个维度再扰动第三个：

Sources: [README.md](docs/testing/README.md#L125-L129)

| 实验输入 | 扰动方式 | 对应观测指标 |
|---|---|---|
| 新建连接速率 | 调整 ab 并发度/Pod 数 | packet_count 速率、queue_total |
| 集群 Pod 规模 | KWOK 模拟假 Pod | 包处理延迟分位数 |
| 策略数量 | 递增 NetworkPolicy 数量 | 包处理延迟、CPU 消耗 |

需要说明层次边界：本文方法论度量的是**集群级端到端行为**，而策略引擎本身的微观开销（例如带追踪日志的评估器单次评估耗时）由 `pkg/networkpolicy/engine_bench_test.go` 中的 Go 原生基准测试覆盖，二者不可互相替代——前者暴露内核集成与资源饱和问题，后者定位用户态代码热点。

Sources: [engine_bench_test.go](pkg/networkpolicy/engine_bench_test.go#L18-L44)

## 延伸阅读

理解本文方法论需要的数据面背景与相邻主题，建议按以下顺序深入：

- [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue) —— 本文压测设计所依赖的"仅首包评估"原理的完整阐述
- [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu) —— firewall enforcer 与 conntrack 标签机制的深度解析
- [Prometheus 指标体系：数据面与策略引擎的关键度量与 :9080 指标端点](23-prometheus-zhi-biao-ti-xi-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian) —— 本文所用全部指标的完整清单
- [BoundedFrequencyRunner：事件合并、失败重试与周期性强制的同步模型](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing) —— 指标采集与 firewall enforcer 调度模型
- [单元测试与基准测试：引擎、数据面与域名缓存的测试策略](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lue) —— 进程内 Go 基准测试，与本文集群级方法论互补
- [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao) —— 搭建可复用 KIND 压测环境的入口