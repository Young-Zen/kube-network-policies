kube-network-policies 的所有二进制变体（standard、npa-v1alpha2、npa-v1beta1、iptracker）共享同一套命令行参数定义，其中 `--fail-open`、`--strict-mode` 与 `--nfqueue-id` 三个选项直接决定数据面的"运行模式"：当控制器不可用时流量是放行还是阻断、策略变更是否回溯已建立连接、以及内核通过哪个 NFQUEUE 队列与用户态通信。本文逐项剖析这些参数的默认值、注入路径与生效机制，帮助你在部署时做出正确取舍。关于参数如何在各类部署形态（原生清单、Helm）中传递，可先参阅 [部署方式详解：原生清单、Helm Chart 与 ClusterNetworkPolicy CRD](3-bu-shu-fang-shi-xiang-jie-yuan-sheng-qing-dan-helm-chart-yu-clusternetworkpolicy-crd)。

## 参数体系总览：从命令行到数据面

参数的单一事实来源是 `pkg/cmd` 包中的 `Options` 结构体，它集中定义了 kubeconfig、fail-open、队列编号、指标端口、节点名覆盖、netfilter 兼容修复、NRI 开关、strict-mode 与判决日志九个公共字段，并由 `AddFlags` 注册到标准 Go flag 集。每个二进制的 `main.go` 先用 `cmd.NewOptions()` 获得默认值，再调用 `AddFlags(flag.CommandLine)` 完成注册，最后将选项拆分为数据面配置 `dataplane.Config` 与判决日志模式分别注入。

```mermaid
flowchart LR
    subgraph CLI["DaemonSet args / 命令行"]
        F1["--fail-open"]
        F2["--nfqueue-id"]
        F3["--strict-mode"]
        F4["--netfilter-bug-1766-fix"]
    end
    F1 --> O["cmd.Options<br/>pkg/cmd/cmd.go"]
    F2 --> O
    F3 --> O
    F4 --> O
    O -->|"dpCfg 组装"| C["dataplane.Config"]
    O -->|"LogVerdicts"| V["VerdictLogger<br/>判决日志"]
    C --> D["writeNFTablesRules<br/>nftables 规则"]
    C --> Q["nfqueue 队列配置"]
    C --> E["firewallEnforcer<br/>(仅 strict-mode)"]
    D --> K[("内核 NFQUEUE")]
    Q --> K
    K --> U["用户态判决回调"]
```

启动时每个二进制还会把全部 flag 的名称与取值以结构化日志打印一遍（`flag.VisitAll`），并校验 `--metrics-bind-address` 的合法性，这为排查"配置是否生效"提供了直接的运行时证据。

Sources: [cmd.go](pkg/cmd/cmd.go#L20-L30), [cmd.go](pkg/cmd/cmd.go#L40-L49), [main.go](cmd/kube-network-policies/standard/main.go#L40-L47), [main.go](cmd/kube-network-policies/standard/main.go#L64-L71)

## 核心参数参考表

下表汇总了所有公共参数的名称、默认值与语义，全部来自 `AddFlags` 的注册代码与 `dataplane.Config` 的默认化逻辑。

| 参数 | 默认值 | 类型 | 语义 |
|---|---|---|---|
| `--fail-open` | `true` | bool | 控制器不可用时不丢包（放行） |
| `--nfqueue-id` | `100` | int | 使用的 nfqueue 队列编号 |
| `--strict-mode` | `true` | bool | 策略变更同样作用于已建立连接 |
| `--netfilter-bug-1766-fix` | `true` | bool | 在 PREROUTING 钩子处理 DNS 包以规避 conntrack 竞态（内核 6.12+ 无需） |
| `--disable-nri` | `false` | bool | 禁用 NRI，仅依赖 apiserver 获取 Pod IP |
| `--log-verdicts` | `deny` | enum | 判决日志模式：`deny` / `all` / `none` |
| `--metrics-bind-address` | `:9080` | string | Prometheus 指标监听地址 |
| `--hostname-override` | 空 | string | 覆盖节点名（否则取主机名） |
| `--kubeconfig` | 空 | string | kubeconfig 绝对路径；为空则使用 in-cluster 配置 |

另有三个 `dataplane.Config` 字段**不通过命令行暴露**、仅供以库形式集成的项目调整：`NFTableName`（默认 `kube-network-policies`）、`CTLabelAccept`（conntrack 接受标签位，默认 100，校验范围 1–127）以及仅测试使用的 `skipSkuidBypass`。`Config.Defaults()` 与 `Config.Validate()` 在创建控制器时统一执行，队列编号为负数会直接导致启动失败。

Sources: [cmd.go](pkg/cmd/cmd.go#L40-L49), [controller.go](pkg/dataplane/controller.go#L61-L69), [controller.go](pkg/dataplane/controller.go#L71-L97), [main.go](cmd/kube-network-policies/standard/main.go#L86-L94)

## fail-open：故障放行还是故障阻断

`--fail-open` 是"可用性优先"与"安全优先"之间的总开关，默认 `true`（放行）。它在代码中作用于**四个不同层面**，理解这些层面才能准确预测一次控制器故障后的流量行为：

| 生效层 | FailOpen=true | FailOpen=false |
|---|---|---|
| 内核队列配置（`NfQaCfgFlagFailOpen`） | 队列未消费时内核放行积压包 | 内核丢弃积压包 |
| nftables queue 规则（`QueueFlagBypass`） | 无进程绑定时包绕过队列 | 规则原样排队，无人接收即丢 |
| 解析/评估出错时的兜底判决 | `NfAccept` | `NfDrop` |
| 优雅关闭时的规则清理 | 保留规则（升级不中断流量） | 删除规则（避免卸载后黑洞） |

第一层与第二层分别位于队列打开逻辑与 nftables 规则写入处：队列标志在 `nfqueue.Config` 组装时附加 `NfQaCfgFlagFailOpen`，而 `expr.Queue` 表达式在 `FailOpen` 时携带 `QueueFlagBypass`，使"内核队列无人监听"场景下的包直接继续转发而非排队等待。第三层的兜底逻辑体现在回调入口——解析失败或策略引擎评估出错时，默认判决变量在 `FailOpen` 时初始化为 `NfAccept`，否则为 `NfDrop`。第四层是 `Shutdown` 的取舍：注释明确指出 `FailOpen=true` 时保留规则可让升级窗口的流量借 bypass 标志继续通过，而 `FailOpen=false` 时若不清理规则，内核会把包排入不存在的队列造成黑洞，因此必须删除规则。

```mermaid
flowchart TD
    A["控制器进程不可用"] --> B{"--fail-open?"}
    B -->|"true（默认）"| C["queue 规则带 bypass 标志<br/>包绕过队列继续转发"]
    B -->|"false"| D["包进入无人监听的队列<br/>内核丢弃 → 故障关闭"]
    C --> E["优雅关闭：保留规则<br/>重启后无缝接管"]
    D --> F["优雅关闭：删除规则<br/>避免卸载后永久黑洞"]
```

因此，若你的场景对策略漏洞零容忍（例如强合规环境），应显式设置 `--fail-open=false` 接受故障期间的业务中断；默认值则面向"绝不因策略引擎自身故障放大故障面"的通用集群。

Sources: [controller.go](pkg/dataplane/controller.go#L229-L267), [controller.go](pkg/dataplane/controller.go#L363-L386), [controller.go](pkg/dataplane/controller.go#L401-L412), [controller.go](pkg/dataplane/controller.go#L815-L818), [controller.go](pkg/dataplane/controller.go#L1029-L1032)

## nfqueue-id：队列编号与多二进制共存

`--nfqueue-id`（默认 `100`）决定内核把待评估数据包送入哪个 NFQUEUE，用户态通过 netlink 绑定同一编号接收。配置值会经过三处加工：`Config.Defaults()` 把 `0` 归一化为 `100`，`Config.Validate()` 拒绝负数，最终以 `uint16` 写入队列配置与三类 nftables 链（postrouting、input、prerouting）的 `queue` 规则。队列打开采用最多 5 次的重试机制，规避规则已安装但 socket 尚未完成绑定时的 netlink 序列错配问题。

| 部署产物 | nfqueue-id | 说明 |
|---|---|---|
| `install.yaml`（standard） | `98` | 默认标准二进制清单 |
| `install-cnp.yaml`（npa 变体） | `89` | 与 standard 共存时错开编号 |
| `install-iptracker.yaml` | `198` | iptracker 变体独立编号 |
| Helm chart 模板 | `98` | 模板固定值 |
| 代码默认值 | `100` | 未传参时生效 |

一个容易忽略的联动：npa-v1alpha2 与 npa-v1beta1 变体会用 `opts.QueueID + 1` 初始化 DNS 域名缓存代理的队列（实现 FQDN 策略所需），即 `--nfqueue-id=89` 时 DNS 嗅探占用的实际是 90 号队列。这意味着在同一节点运行多个变体时，不仅要错开主队列编号，还要保证各自编号 +1 不发生冲突。修改该参数的典型动机正是**多代理共存**——例如让 [可嵌入的库式设计](7-ke-qian-ru-de-ku-shi-she-ji-yu-ren-yi-cni-die-jia-gong-cun-ji-di-san-fang-xiang-mu-ji-cheng-kindnet-duo-ji-qun-ce-lue) 中的第三方集成使用独立队列。

Sources: [controller.go](pkg/dataplane/controller.go#L229-L250), [controller.go](pkg/dataplane/controller.go#L331-L361), [controller.go](pkg/dataplane/controller.go#L815-L818), [main.go](cmd/kube-network-policies/npa-v1beta1/main.go#L184-L194), [dnsagent.go](pkg/dns/dnsagent.go#L83-L83), [install.yaml](install.yaml#L72-L76), [install-cnp.yaml](install-cnp.yaml#L82-L85), [install-iptracker.yaml](install-iptracker.yaml#L159-L163), [daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L41-L45)

## strict-mode：策略变更波及已建立连接

数据面的核心设计哲学是"仅评估每条连接的首包"，已建立连接由 conntrack 标签短路放行。`--strict-mode`（默认 `true`）弥补了这一模型的盲区：策略从"放行"变为"拒绝"后，存量连接不应继续存活。启用时控制器会额外创建一个名为 `firewall-enforcer` 的 `BoundedFrequencyRunner`（最小间隔 30s、失败重试 15s、最大强制间隔 1 小时），并在每次策略同步回调中连带触发。

```mermaid
sequenceDiagram
    participant R as firewallEnforcer Runner
    participant CT as conntrack 表
    participant PE as PolicyEngine
    participant K as 内核 NFQUEUE
    R->>CT: 列出全部 conntrack 条目
    R->>PE: GetManagedIPs（受管 IP 集合）
    loop 每条符合条件的流
        R->>R: 过滤：带 accept 标签 + TCP/UDP/SCTP ESTABLISHED + 涉及受管 IP
        R->>PE: 流转换为包后 EvaluatePacket
        alt 策略已不允许
            R->>CT: 清除 CTLabelAccept 标签位
            K->>K: 该连接下一包因无标签重新入队
            K->>PE: 重新评估，必要时 Drop
        end
    end
```

enforcer 的过滤条件层层收窄：只处理带有接受标签的条目（无标签者本就会在下一包时重新入队）、只处理 TCP/UDP/SCTP 且处于 ESTABLISHED 状态的流、且必须涉及受管 Pod IP（除非策略集覆盖全部流量）。被判拒绝的流并不直接删除，而是清除标签位——这样内核会在该连接的下一个包到达时将其重新送入队列，由完整的评估流水线给出终审。运行间隔 `FirewallEnforcerMaxInterval` 常量（1 小时）同时约束了评估所依赖状态的最长保存时间。

关闭 strict-mode 的代价是：删除策略后存量连接继续通行直到自然结束；保留它的代价则是每次策略变更后额外的 conntrack 全表扫描开销。该机制的完整实现剖析见 [conntrack 集成与严格模式防火墙执行器](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)，调度模型详见 [BoundedFrequencyRunner：事件合并、失败重试与周期性强制的同步模型](14-boundedfrequencyrunner-shi-jian-he-bing-shi-bai-zhong-shi-yu-zhou-qi-xing-qiang-zhi-de-tong-bu-mo-xing)。

Sources: [controller.go](pkg/dataplane/controller.go#L56-L59), [controller.go](pkg/dataplane/controller.go#L141-L161), [controller.go](pkg/dataplane/controller.go#L219-L221), [controller.go](pkg/dataplane/controller.go#L414-L503)

## 配套参数速览

**`--netfilter-bug-1766-fix`（默认 true）**：为规避老内核中 UDP DNS 与 conntrack 的竞态（netfilter bug 1766），启用后会在 postrouting 链首插入 `udp dport 53 accept` 规则，并额外创建 PREROUTING 链在 DNAT 之后处理 DNS 包。参数帮助文本明确说明内核 6.12+ 不再需要。该兼容性陷阱的来龙去脉见 [内核兼容性与陷阱：netfilter bug 1766 与 DNS PREROUTING 钩子修复](16-nei-he-jian-rong-xing-yu-xian-jing-netfilter-bug-1766-yu-dns-prerouting-gou-zi-xiu-fu)。

**`--disable-nri`（默认 false，即启用 NRI）**：NRI 插件在 Pod Sandbox 创建、容器启动前就从容器运行时拿到 Pod IP，消除 apiserver 视图滞后导致的竞态窗口；置 true 后退化为仅依赖 apiserver 信息。详见 [NRI 运行时集成：从容器运行时直接获取 Pod IP 以消除竞态条件](18-nri-yun-xing-shi-ji-cheng-cong-rong-qi-yun-xing-shi-zhi-jie-huo-qu-pod-ip-yi-xiao-chu-jing-tai-tiao-jian)。

**`--log-verdicts`（默认 deny）**：取值 `deny`（只记拒绝）、`all`（连接受也记）、`none`（关闭）。判决记录通过 4096 容量的 channel 交由独立 goroutine 异步写出，缓冲满时丢弃并计入 `kube_network_policies_verdict_log_dropped` 指标，确保日志目的地变慢绝不阻塞判决路径。模式解析由自定义 `flag.Value` 实现，非法取值会在启动时报错。详见 [判决日志：deny/all/none 模式、脱离包处理路径的异步日志与 JSON 结构化输出](24-pan-jue-ri-zhi-deny-all-none-mo-shi-tuo-chi-bao-chu-li-lu-jing-de-yi-bu-ri-zhi-yu-json-jie-gou-hua-shu-chu)。

**`--metrics-bind-address` / `--hostname-override` / `--kubeconfig`**：指标服务器在 `cmd.Start` 中以标准库 HTTP 挂载 promhttp 处理器；地址在 main 中先经 `net.SplitHostPort` 校验，非法值直接退出。节点名默认取主机名、可被 `hostname-override` 覆盖（清单中惯用 `$(MY_NODE_NAME)` 环境变量注入），它决定 standard NetworkPolicy 的 `nodeSelector` 匹配与 NRI 归属。`kubeconfig` 为空时走 in-cluster 配置；两者都会启用 protobuf 编码以优化大规模下的 API 流量。

Sources: [controller.go](pkg/dataplane/controller.go#L632-L645), [controller.go](pkg/dataplane/controller.go#L963-L1004), [main.go](cmd/kube-network-policies/standard/main.go#L136-L143), [verdictlog.go](pkg/networkpolicy/verdictlog.go#L17-L42), [verdictlog.go](pkg/networkpolicy/verdictlog.go#L89-L99), [cmd.go](pkg/cmd/cmd.go#L63-L77), [main.go](cmd/kube-network-policies/standard/main.go#L68-L76)

## 部署清单中的参数实践

容器内进程入口统一为 `/bin/netpol`（构建时各变体二进制被重命名复制为该路径），DaemonSet 通过 `args` 传参。四个官方清单的参数集保持高度一致：`/bin/netpol` + `--hostname-override=$(MY_NODE_NAME)` + `--v=2` + 各自的 `--nfqueue-id`，其中 `--v=2` 是 klog 冗余度参数，由 `logsapi.AddGoFlags` 注册到同一 flag 集合，因此在所有变体上通用。iptracker 变体额外追加了指向 kube-ip-tracker 服务的 `--ip-tracker-address` 及配套证书参数（属于跨集群 IP 同步的专属配置，详见 [kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)）。

| 清单/Chart | nfqueue-id | 特有参数 |
|---|---|---|
| `install.yaml` | 98 | — |
| `install-cnp.yaml` | 89 | — |
| `install-iptracker.yaml` | 198 | `--ip-tracker-address=...` |
| Helm chart `daemonset.yaml` | 98 | — |

值得注意的是 Helm values.yaml 目前**没有**提供 `args` 覆盖入口，参数硬编码在模板中；需要自定义运行模式的用户可选择直接修改模板，或改用原生清单按需增删参数。

Sources: [Dockerfile](Dockerfile#L22-L25), [install.yaml](install.yaml#L72-L76), [install-iptracker.yaml](install-iptracker.yaml#L159-L163), [daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L41-L45), [main.go](cmd/kube-network-policies/iptracker/main.go#L45-L48), [main.go](cmd/kube-network-policies/standard/main.go#L40-L41)

## 运行模式选型速查

| 运营诉求 | 推荐配置 | 行为变化 |
|---|---|---|
| 通用集群，控制器故障不放大故障面 | `--fail-open=true`（默认） | 队列/bypass/兜底判决三层放行 |
| 合规场景，宁断网不漏放 | `--fail-open=false` | 故障期间内核丢包；优雅关闭时清理规则 |
| 策略删除须即时切断存量连接 | `--strict-mode=true`（默认） | conntrack 定期重评估并清除标签 |
| 只信任连接建立时的评估 | `--strict-mode=false` | 不创建 firewall-enforcer，零额外扫描 |
| 节点内核 ≥ 6.12 | `--netfilter-bug-1766-fix=false` | 移除 DNS PREROUTING 补丁链 |
| 排障时观察全部判决 | `--log-verdicts=all` 配合 `--v=4` | 接受与拒绝均异步落日志 |
| 多策略代理同节点共存 | 各变体错开 `--nfqueue-id`（npa 变体还需避开 +1） | 队列编号互不冲突 |

选型时的经验法则：先确认**故障语义**（fail-open）再确认**时序语义**（strict-mode），最后按节点内核版本与共存拓扑微调 nfqueue-id 与兼容修复开关。若需从数据包视角理解这些参数如何影响拦截路径，请继续阅读 [数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)；队列规则与 IP 集合的性能设计则见 [nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)。