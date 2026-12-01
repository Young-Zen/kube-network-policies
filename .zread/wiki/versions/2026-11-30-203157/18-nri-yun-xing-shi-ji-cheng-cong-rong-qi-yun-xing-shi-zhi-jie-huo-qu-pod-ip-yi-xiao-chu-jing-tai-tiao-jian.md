kube-network-policies 的策略评估发生在数据包处理的热路径上——每个新建连接的首包都会经过 NFQUEUE 进入用户态，由 `PolicyEngine` 通过 `GetPodInfoByIP` 将源/目的 IP 归因为具体的 Pod。如果这一归因依赖 apiserver 的视图，就存在一个天然的时间窗口：CNI 已经给 Pod 分配了 IP，但 `pod.status.podIPs` 还没传播到 Informer 缓存，此时到达的包无法归因，策略判断会退化为默认放行。本项目通过 NRI（Node Resource Interface）以运行时插件的身份订阅 sandbox 生命周期事件，在 Pod 网络创建完成的瞬间就掌握 IP 归属，从根本上关闭这个窗口。本文剖析这一集成的架构、事件状态机、双路径 IP 获取、查询链路分工、部署前提与降级语义。

Sources: [cmd.go](pkg/cmd/cmd.go#L47), [engine.go](pkg/networkpolicy/engine.go#L54-L63)

## 竞态条件的根源：apiserver 视图的天然滞后

这条竞态正是上游 issue kubernetes/kubernetes#85966 所描述的经典问题。`--disable-nri` 标志的帮助文本明确写道：NRI 用于"直接从运行时获取 Pod IP 信息，以避免 issues.k8s.io/85966 中解释的竞态"。问题的本质在于两个异步系统的时间差：容器运行时在网络命名空间创建后立即分配 IP 并启动容器，而 kubelet 需要先把 Pod 状态写回 apiserver，apiserver 再通过 watch 推送给 DaemonSet 中的 informer——在这条传播链完成之前，任何到达 NFQUEUE 的包都无法被正确归因。

Sources: [cmd.go](pkg/cmd/cmd.go#L47)

```mermaid
sequenceDiagram
    participant RT as containerd 运行时
    participant CNI as CNI 插件
    participant NRI as NRIResolver（本插件）
    participant Kubelet as kubelet
    participant Inf as Pod Informer 缓存
    participant App as Pod 内应用
    RT->>CNI: 创建 sandbox，分配 IP
    CNI-->>RT: 10.0.0.7
    RT->>NRI: RunPodSandbox 事件（含 IP/netns）
    Note over NRI: 立即登记 IP→Pod 归属
    RT->>Kubelet: 启动容器
    Kubelet->>Inf: 写 status.podIPs → watch 传播（滞后）
    App->>NRI: 首个 SYN 经 NFQUEUE 评估
    Note over NRI: 无论 informer 是否同步，都能命中归属
```

`LocalResolver` 接口的文档注释精确概括了这一所有权判定原则：运行时在创建 sandbox 时分配 IP、在停止时释放，而 apiserver 显示得更晚、保留得更久（Succeeded/Failed 的 Pod 在状态里仍持有已释放的 IP）——因此**本地运行时是 IP 归属的权威裁决者**，apiserver 只提供补充细节。

Sources: [ipresolver.go](pkg/podinfo/ipresolver.go#L18-L28)

## NRI 集成架构：以 index 10 注册的运行时插件

NRI 是 containerd 提供的节点级扩展机制：运行时通过 ttrpc 在 `/var/run/nri` 下的套接字上与插件通信，在 sandbox 与容器的关键生命周期节点回调插件。本项目并非独立的 NRI 插件二进制，而是把 NRI stub 内嵌进 kube-network-policies 进程——`NRIResolver` 同时满足三个接口契约：`podinfo.IPResolver`（IP→UID 查询）、`api.PodInfoProvider`（IP→完整 PodInfo 查询）和 `stub.StopPodInterface`。插件以名称 `kube-network-policies-podip-resolver`、索引 `10` 注册，索引决定多个 NRI 插件间的调用顺序。

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L23-L45), [interfaces.go](pkg/api/interfaces.go#L11-L14)

```mermaid
flowchart LR
    subgraph Node["Kubernetes 节点"]
        CD["containerd（启用 NRI）"]
        subgraph KNP["kube-network-policies Pod"]
            ST["NRI stub<br/>plugin=kube-network-policies-podip-resolver<br/>idx=10"]
            NR["NRIResolver<br/>podInfoByIP + sandboxes 双 map"]
            IP["InformerProvider"]
            IR["InformerResolver<br/>（其他节点的 Pod）"]
            PE["PolicyEngine"]
            INF["Pod Informer 缓存"]
        end
    end
    CD -- "ttrpc: RunPodSandbox /<br/>StopPodSandbox / RemovePodSandbox /<br/>Synchronize" --> ST
    ST --> NR
    NR -- "LocalResolver（本地归属裁决）" --> IP
    IR --> IP
    INF --> IR
    IP --> PE
```

依赖层面，集成建立在 `github.com/containerd/nri v0.12.5` 之上。构建侧采用构建标签隔离：Linux 实现位于 `resolver.go`（`//go:build linux`），非 Linux 平台由 `resolver_stub.go` 提供同名类型的存根，其 `NewNRIResolver` 直接返回错误"NRI resolver is only supported on Linux"——这保证了交叉编译的可移植性，同时让主流程可以统一处理"创建失败即降级"。

Sources: [go.mod](go.mod#L7), [resolver.go](pkg/podinfo/nri/resolver.go#L1-L21), [resolver_stub.go](pkg/podinfo/nri/resolver_stub.go#L14-L33)

## 事件驱动的 IP 归属状态机

`NRIResolver` 维护两个互斥锁保护的核心数据结构：`podInfoByIP`（IP→PodInfo 的查询索引）和 `sandboxes`（sandbox ID→PodInfo 的所有权账本）。这个双 map 设计承载了一条核心不变量：**`podInfoByIP` 中的每个条目必须归属于某个 sandbox**，否则该 IP 永远无法被释放。测试中的 `checkInvariant` 辅助函数专门校验这一点。

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L27-L38), [resolver_test.go](pkg/podinfo/nri/resolver_test.go#L179-L196)

```mermaid
stateDiagram-v2
    [*] --> Owned: RunPodSandbox（网络已就绪）
    Owned --> Released: StopPodSandbox（运行时拆除网络）
    Owned --> Released: RemovePodSandbox（漏掉 Stop 时兜底）
    Owned --> Owned: 同 ID 再次 RunPodSandbox<br/>（先 release 旧记录防泄漏）
    Released --> [*]
    note right of Owned
        podInfoByIP[ip] 命中 → 可归因
    end note
    note right of Released
        release 仅删除仍归属该
        sandbox 的 IP，不碰新主人
    end note
```

**RunPodSandbox** 是归属的起点，它在运行时完成 sandbox 网络配置之后被调用——此刻 sandbox "拥有"它的 IP。实现上先对同一 sandbox ID 执行一次 `release`：虽然今天的运行时不会重复上报同一 sandbox，但这个防御性设计保证若真的发生，第一次上报的 IP 不会泄漏（`TestNRIResolver_RunTwice` 专门固化此行为）。

**StopPodSandbox** 在运行时拆除 sandbox 网络时触发，IP 由此释放、可以被分配给其他 sandbox。**RemovePodSandbox** 则是兜底：某些版本的事件不携带 IP（代码注释引用 containerd/containerd#11331），但 sandbox ID 足以通过账本完成释放。

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L171-L210)

IP 复用场景是状态机最精妙的部分。旧 sandbox 的 Stop 事件可能迟到甚至永不到达，而新 sandbox 已经拿到了相同的 IP。`release` 函数的守卫条件 `if p.podInfoByIP[ip] == podInfo` 确保释放操作只删除**仍然归属旧 sandbox 的 IP 记录**——如果该 IP 已被新 sandbox 接管，旧的迟到事件不会误伤新主人的归属。`TestNRIResolver_IPReuse` 完整验证了"新 sandbox 接管 → 迟到的 Stop/Remove 无害 → 新主人正常释放"的完整序列。

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L212-L225), [resolver_test.go](pkg/podinfo/nri/resolver_test.go#L110-L149)

## Synchronize 快照重建与断连恢复

NRI 的同步语义由运行时保证：**插件执行 Synchronize 期间，运行时不会下发任何 sandbox 事件**，因此插件可以安全地整体重建状态而非增量合并。实现遍历运行时快照中的全部 sandbox，并施加三重过滤：

| 过滤条件 | 判定方式 | 理由 |
|---------|---------|------|
| 无 IP | `len(ips) == 0` | 无法建立归属 |
| 已停止的 sandbox | netns 路径为空 | containerd 2.1+ 对已停止 sandbox 仍会报告其历史 IP，但它已无网络命名空间、不拥有任何 IP |
| 运行时报告的 netns 不可见 | `os.Stat(nsPath)` 失败 | 宿主机 `/var/run/netns` 未挂载进本容器，属于部署配置错误，日志会给出明确告警 |

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L122-L165)

连接中断的处理策略是"宁可弃用，不可陈旧"：`onClose` 回调直接清空两张 map——失去事件流的本地状态必然陈旧，而陈旧的 IP 归属比没有归属更危险（可能导致对错误 Pod 的策略判决）。在重连成功、Synchronize 重建状态之前，查询会落空并自然回落到 apiserver 信息。`TestNRIResolver_OnClose` 验证了"断连清空 → Synchronize 重建"的恢复闭环。

运行时连接的生命周期由一个带稳定性感知的重试循环守护：初始最多重试 10 次、每次间隔 5 秒；关键在于**稳定性阈值**——如果插件连续稳定运行超过 5 分钟，重试计数器会被重置回初始值。这避免了长期稳定运行后偶发一次断连就耗尽重试预算的问题，使插件在运行时频繁重启的节点上也能长期自愈。

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L227-L236), [resolver.go](pkg/podinfo/nri/resolver.go#L66-L96), [resolver_test.go](pkg/podinfo/nri/resolver_test.go#L228-L249)

## Pod IP 的双路径获取

从 `PodSandbox` 事件中提取 IP 有两条路径，`getPodIPs` 优先走 NRI API，失败时降级到网络命名空间探测：

| 维度 | 路径一：NRI API | 路径二：netns 探测 |
|------|----------------|-------------------|
| 触发条件 | `pod.GetIps()` 非空 | NRI API 无 IP 且存在 network 命名空间路径 |
| 运行时要求 | containerd 2.1+（PR containerd#10921 引入） | 无版本要求 |
| 实现方式 | 直接读取事件负载 | `netns.GetFromPath` 进入命名空间，`netlink.NewHandleAt` 获取句柄，读取 `eth0` 接口地址 |
| IP 过滤 | 运行时上报原值 | 仅保留 `IsGlobalUnicast` 的地址（排除链路本地与回环，它们不是 CNI 添加的） |
| 硬编码约定 | — | `eth0`（代码注释指出这是 containerd CRI 的 `defaultIfName` 约定） |

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L275-L324)

netns 路径需要进入 Pod 的网络命名空间执行 netlink 调用，因此要求宿主机的 `/var/run/netns` 以 `HostToContainer` 传播方式挂载进 DaemonSet 容器——这也是部署清单中该挂载存在的直接原因。`getNetworkNamespace` 辅助函数从事件的 `Linux.Namespaces` 中提取 `type == "network"` 的路径。

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L265-L273), [install.yaml](install.yaml#L80-L82)

## 查询链路：LocalResolver 与 Informer 的分工

NRI 解析器在装配时被注入 `InformerProvider` 的 `localResolver` 槽位，与负责其他节点 Pod 的 `InformerResolver` 分工明确。`main.go` 的注释给出了这个安排的理由："它裁决哪个本地 Pod 拥有某个 IP，而 apiserver 的 IP 视图是滞后的且比 Pod 本身存活更久，所以它被单独传递，与其他解析器区分"。完整查询顺序如下：

```mermaid
flowchart TD
    A["GetPodInfoByIP(podIP)"] --> B{"local（NRI）能查到 UID?"}
    B -- "否" --> D{"遍历其他 resolvers<br/>（InformerResolver，其他节点的 Pod）"}
    D -- "命中且 informer 有 Pod" --> E["返回 informer 的 PodInfo"]
    D -- "未命中" --> F["返回 not found<br/>（包按外部流量处理）"]
    B -- "命中" --> C{"informer 中该 UID 的 Pod<br/>存在且 PodOwnsIPs?"}
    C -- "存在" --> E2["返回 informer 的 PodInfo<br/>（含 container ports、node labels 等完整细节）"]
    C -- "不存在（informer 落后）" --> E3["返回 NRI 本地构建的 PodInfo"]
```

Sources: [podinfo.go](pkg/podinfo/podinfo.go#L64-L98)

这个设计的关键权衡是：**归属由 NRI 裁决，细节优先取自 informer**。informer 中的 Pod 对象包含容器端口、节点标签等 NRI 事件里没有的字段，所以一旦 informer 追上进度就切换到它的数据；只有在 informer 尚未收到该 Pod 时（即竞态窗口内），才使用 `getPodInfo` 从运行时数据直接构建的 PodInfo——其注释直言这"解决了等待 kubelet 将本地信息传播到 apiserver、再由 agent 接收所造成的竞态问题"。该本地 PodInfo 包含名称、标签（来自 sandbox 事件本身）、命名空间标签（通过 `nsLister` 补充）、节点名与本节点 UID。

Sources: [podinfo.go](pkg/podinfo/podinfo.go#L71-L80), [resolver.go](pkg/podinfo/nri/resolver.go#L238-L263)

两个跨系统一致性细节值得注意。其一，**UID 对齐**：informer 侧的 `PodUIDIndex` 索引使用 `api.PodUID()` 计算键值，它会特殊处理静态 Pod——kubelet 为静态 Pod 创建的 mirror Pod 携带 `kubernetes.io/config.mirror` 注解，其值正是 kubelet 传给运行时的 UID，也就是 NRI 上报的 UID。没有这个对齐，静态 Pod 在 informer 中将永远查不到。其二，**所有权校验**：`getPod` 在返回 informer Pod 前检查 `api.PodOwnsIPs`，排除 host-network Pod（报告的是节点 IP）和 Succeeded/Failed 的 Pod（sandbox 已拆除但状态里仍残留 IP），防止 informer 的陈旧视图覆盖 NRI 的准确裁决。

Sources: [helper.go](pkg/api/helper.go#L9-L32), [podinfo.go](pkg/podinfo/podinfo.go#L100-L118), [podinfo.go](pkg/podinfo/podinfo.go#L36-L44)

## 两种二进制变体中的装配差异

NRI 解析器被组装进两个入口二进制，但组合方式不同，反映了两者的 Pod 信息来源差异：

| 维度 | standard 变体 | iptracker 变体 |
|------|--------------|---------------|
| 本地 Pod 信息源 | Pod Informer（本集群 apiserver） | ipcache 客户端（kube-ip-tracker 远端缓存） |
| NRI 的角色 | 作为 `localResolver` 传入 `NewInformerProvider`，裁决本地 IP 归属 | 作为本地 provider 与 ipcache 组合成 `FallbackPodInfoProvider` |
| NRI 不可用时的降级 | 仅用 apiserver 信息 | 仅用 ipcache 信息 |
| 命名空间 informer | 用于 informer provider 与 NRI 的 nsLister | 仅传给 NRI 解析器 |

Sources: [main.go](cmd/kube-network-policies/standard/main.go#L123-L157), [main.go](cmd/kube-network-policies/iptracker/main.go#L182-L193)

iptracker 变体的 `FallbackPodInfoProvider` 揭示了 NRI 在多集群场景下的价值：跨集群场景中 ipcache 条目本身也有传播延迟，且可能残留上一个持有相同 IP 的 Pod 的记录。组合规则是：本地 NRI provider 先裁决归属；若 ipcache 中的条目 UID 与本地一致（同一 Pod），则采用 ipcache 的数据（它包含容器端口等更多细节）；否则使用 NRI 本地缓存；只有其他节点的 Pod 才直接查 ipcache。

Sources: [fallback_provider.go](pkg/podinfo/fallback_provider.go#L10-L48)

## 部署前提与运行环境

NRI 集成对部署环境有三项硬性要求，全部体现在原生清单中：

| 要求 | 清单配置 | 目的 |
|------|---------|------|
| NRI 套接字访问 | hostPath 挂载 `/var/run/nri` | 与 containerd 建立 ttrpc 连接（`stub.New` 阶段需要） |
| 网络命名空间可见性 | hostPath 挂载 `/var/run/netns`，`mountPropagation: HostToContainer` | netns 降级路径的 `GetFromPath` 与 Synchronize 的 `os.Stat` 校验 |
| 特权与网络管理能力 | `privileged: true` + `NET_ADMIN` | 进入 Pod netns 执行 netlink 调用 |

Sources: [install.yaml](install.yaml#L77-L102), [install-iptracker.yaml](install-iptracker.yaml#L164-L189)

值得注意的一个事实差异：原生清单（`install.yaml` 与 `install-iptracker.yaml`）都配置了上述挂载，但 Helm Chart 的 `daemonset.yaml` 模板当前只挂载了 `/lib/modules`，`values.yaml` 中也没有 NRI 相关的字段。若通过 Chart 部署，NRI stub 将因容器内不存在 `/var/run/nri` 而连接失败，进程会记录 "failed to create NRI plugin" 并降级；若补上 `/var/run/netns` 而缺套接字挂载，Synchronize 则会对每个 Pod 打出 "network namespace not found, is /var/run/netns mounted?" 的告警并跳过——两条日志路径都在代码中明确预留。关于清单与 Chart 的整体差异可进一步阅读[部署方式详解：原生清单、Helm Chart 与 ClusterNetworkPolicy CRD](3-bu-shu-fang-shi-xiang-jie-yuan-sheng-qing-dan-helm-chart-yu-clusternetworkpolicy-crd)。

Sources: [daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L62-L70), [values.yaml](charts/kube-network-policies/values.yaml#L1-L30), [resolver.go](pkg/podinfo/nri/resolver.go#L145-L152)

## 降级语义与运行时参数

NRI 的设计遵循"尽力增强、绝不阻塞"的原则，失败路径处处有出口。`--disable-nri` 标志（默认 `false`，即默认启用）允许显式关闭集成；`NewNRIResolver` 创建失败时主流程仅记录一条 Info 日志并继续，standard 变体回落到"仅 apiserver 信息"，iptracker 变体回落到"仅 ipcache 信息"。与之相关地，当 NRI 被禁用或创建失败导致没有任何解析器时，`InformerProvider` 会退化为对 informer 的线性 IP 搜索（`searchPodByIP`）——这是旧版行为的兜底。

Sources: [cmd.go](pkg/cmd/cmd.go#L47), [main.go](cmd/kube-network-policies/standard/main.go#L136-L143), [podinfo.go](pkg/podinfo/podinfo.go#L92-L97)

查询成功后的信息如何被消费：`PolicyEngine.EvaluatePacket` 对每个包只调用两次 `GetPodInfoByIP`（源与目的各一次）以保证整个流水线判定的一致性，随后将 `*PodInfo` 传给各评估器。除 NFQUEUE 首包路径外，严格模式的 conntrack 防火墙执行器在重评估已建立连接时也复用同一条链路。这些消费方的详细机制分别在[数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)与[conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)中展开。

Sources: [engine.go](pkg/networkpolicy/engine.go#L54-L63), [controller.go](pkg/dataplane/controller.go#L401-L412), [controller.go](pkg/dataplane/controller.go#L476-L495)

## 测试保障的核心不变量

`resolver_test.go` 以表驱动与场景驱动结合的方式固化了集成行为的全部关键语义，可归纳为五组不变量：

| 测试场景 | 固化的不变量 |
|---------|-------------|
| `TestNRIResolver_PodLifecycle` | Run 注册归属、Stop/Remove 释放、Remove 无 IP 事件也能凭 sandbox ID 释放 |
| `TestNRIResolver_IPReuse` | IP 被新 sandbox 接管后，旧 sandbox 迟到的 Stop/Remove 不得触碰新归属 |
| `TestNRIResolver_RunTwice` | 同 sandbox 重复 Run 不泄漏首次的 IP；`checkInvariant` 校验每个 IP 条目都有账本归属 |
| `TestNRIResolver_Synchronize` / `_OnClose` | 停止 sandbox（无 netns）、不可见 netns、无 IP 三类条目被过滤；断连清空后可由快照重建 |
| `TestNRIResolver_Concurrent` | 20 组并发 Run/Stop/Remove/Synchronize/Lookup 后不变量依然成立 |

Sources: [resolver_test.go](pkg/podinfo/nri/resolver_test.go#L69-L279), [resolver_test.go](pkg/podinfo/nri/resolver_test.go#L297-L327)

## 总结与延伸阅读

NRI 集成的设计可以浓缩为一句话：**把"IP 归属"这一事实的权威来源从控制面（apiserver）移到数据发生的现场（容器运行时）**，informer 则继续扮演"细节补全者"的角色。它的可靠性建立在三个工程决策上：双 map 加所有权账本的数据结构使 IP 复用与迟到事件天然安全；Synchronize 期间运行时暂停事件投递的语义使状态重建无需增量合并的复杂性；带稳定性重置的自愈重试循环使插件能在运行时反复重启的环境中长期存活。而它的失败模式同样克制——任何一环失效都平滑降级回 apiserver 视图，代价只是重新暴露那个原本要消除的竞态窗口，而不是拒绝服务。

若要继续深入这一主题，建议按以下路径阅读：理解 NRI 所处的整体回退体系请看[Pod 信息提供者：Informer、本地解析器与多级 IP 解析回退机制](17-pod-xin-xi-ti-gong-zhe-informer-ben-di-jie-xi-qi-yu-duo-ji-ip-jie-xi-hui-tui-ji-zhi)；ipcache 与 kube-ip-tracker 的跨集群存储后端见[kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)；命令行参数的全貌见[命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)。