网络策略评估的本质是一个**归因问题**：数据面从 NFQUEUE 拦截到一个数据包时，只有源 IP 和目的 IP，而策略引擎需要知道这两个 IP 分别属于哪个 Pod、携带哪些标签，才能匹配 `podSelector`、`namespaceSelector` 等选择器。本页深入解析 `pkg/podinfo` 包如何解决这一归因问题——它组合了 Kubernetes informer 索引、容器运行时的本地视图（NRI）以及面向多集群场景的多级回退提供者，并阐明每条解析路径的优先级语义与竞态规避设计。

Sources: [podinfo.go](pkg/podinfo/podinfo.go#L64-L98), [engine.go](pkg/networkpolicy/engine.go#L49-L63)

## 问题域：为什么 IP → Pod 归因天然不可靠

如果只依赖 apiserver 的 `status.podIPs` 字段做归因，会同时遭遇两个时间偏差。其一是**上报滞后**：kubelet 将 Pod IP 传播到 apiserver 再由 informer 同步回代理存在延迟，新 Pod 的沙箱已经开始收发包，但 informer 里还查不到它。其二是**释放滞后**：Pod 结束（`Succeeded`/`Failed`）或被删除后，运行时早已释放 IP 并可能把它分配给新沙箱，但 apiserver 的 status 中旧 Pod 仍长期持有这个 IP。仓库源码注释将此竞态明确指向 kubernetes#85966，并提供了 `--disable-nri` 开关让用户在运行时不支持 NRI 时退回纯 apiserver 视图。

`PodOwnsIPs` 辅助函数封装了"谁真正拥有 status 中 IP"的判定规则：host-network Pod 报告的是节点 IP，不应参与索引；处于 `Succeeded` 或 `Failed` 阶段的 Pod 虽然保留了 IP，但运行时已将其释放。该函数被 IP 索引构建、UID 查询校验和线性兜底搜索三处共同引用，是整个归因体系的一致性基石。

| 条件 | `PodOwnsIPs` 结果 | 原因 |
|---|---|---|
| `Spec.HostNetwork = true` | false | status 中的 IP 实际是节点 IP |
| `Status.Phase == Succeeded` | false | 运行时已释放 IP，status 仍保留 |
| `Status.Phase == Failed` | false | 同上，IP 可能已被新 Pod 复用 |
| 其余阶段 | true | 沙箱存续，IP 归属有效 |

Sources: [ipresolver.go](pkg/podinfo/ipresolver.go#L19-L28), [helper.go](pkg/api/helper.go#L23-L32), [cmd.go](pkg/cmd/cmd.go#L47), [main.go](cmd/kube-network-policies/standard/main.go#L130-L134)

## 接口契约：PodInfoProvider、IPResolver 与 LocalResolver

归因体系建立在三个递进的接口之上。最外层是 `api.PodInfoProvider`，它只有一个方法 `GetPodInfoByIP(podIP) (*PodInfo, bool)`，是策略引擎消费的统一入口。内层是 `podinfo.IPResolver`，只回答"这个 IP 归哪个 Pod"——返回 Pod UID 而非完整对象，这是一个刻意的解耦：**解析归属**（轻量、可有多来源）与**补全详情**（需要标签、端口等，集中在 informer）被拆成两个阶段。

`LocalResolver` 则是 `IPResolver` 与 `api.PodInfoProvider` 的组合接口，语义上代表"对本节点 IP 归属拥有权威判断能力的本地来源"。它的特殊性来自运行时视角：沙箱创建时 IP 即被分配、沙箱停止时即被回收，因此它是唯一能在 apiserver 之前作出归属判断、也能在 apiserver 滞留期间纠正归属判断的层级。接口注释明确指出：本地解析器决定本节点 IP 的归属，其他解析器只回答它不知道的 IP（即其他节点的 Pod）。

```mermaid
graph LR
    subgraph 接口层次
        A["api.PodInfoProvider<br/>GetPodInfoByIP"]
        B["podinfo.IPResolver<br/>LookupPod → UID"]
        C["podinfo.LocalResolver<br/>IPResolver + PodInfoProvider"]
    end
    B -.组合.-> C
    C -.是一种.-> A
```

Sources: [interfaces.go](pkg/api/interfaces.go#L11-L14), [ipresolver.go](pkg/podinfo/ipresolver.go#L12-L28)

解析成功后返回的 `*api.PodInfo` 是一个 protobuf 定义的结构，字段来源决定了策略匹配能力：标签和命名空间标签支撑选择器匹配，容器端口支撑命名端口规则，UID 支撑身份去歧义。下表总结了每个字段的语义与典型来源。

| PodInfo 字段 | 典型来源 | 策略用途 |
|---|---|---|
| `name` / `labels` | informer Pod 或本地解析器沙箱数据 | `podSelector` 匹配、日志 |
| `container_ports` | 仅 informer（`Spec.Containers`） | 命名端口规则 |
| `namespace.name/labels` | informer NamespaceLister | `namespaceSelector` |
| `node.name/labels` | informer NodeLister（可选） | 节点维度选择器 |
| `IPs` | `status.podIPs` 或运行时 | 归因本身 |
| `UID` | Pod UID（镜像 Pod 取静态 UID） | 区分同名重建的 Pod |
| `cluster_id` | 组装时注入 | 多集群场景 |

Sources: [kubenetworkpolicies.proto](pkg/api/kubenetworkpolicies.proto#L42-L58), [helper.go](pkg/api/helper.go#L34-L75)

## InformerProvider：以 UID 索引为核心的组合器

`InformerProvider` 是标准二进制使用的默认实现，它持有一个按 **Pod UID 建立的自定义索引**（`PodUIDIndex`）、Namespace 与 Node 的 lister、一个可选的本地解析器，以及一个 `IPResolver` 列表。UID 索引的选择并非偶然：常量定义处的注释直白地写道"Pod 名字会被复用，UID 不会"——同名重建的 StatefulSet Pod 在 apiserver 中可能是两条记录，只有 UID 能把运行时的沙箱与 informer 中正确的对象对齐。

构造函数 `NewInformerProvider` 有两个值得注意的容错设计：nodeInformer 是可选的（仅 AdminNetworkPolicy 需要 Node 标签），本地解析器也可以为 nil（运行时不提供 NRI 时）。索引函数对非 Pod 对象静默返回空数组而非报错，保证了 informer 事件流中偶发的 `DeletedFinalStateUnknown` 等墓碑对象不会中断索引构建。

```go
err := podInformer.Informer().AddIndexers(cache.Indexers{
    PodUIDIndex: func(obj interface{}) ([]string, error) {
        pod, ok := obj.(*v1.Pod)
        if !ok {
            return []string{}, nil
        }
        return []string{api.PodUID(pod)}, nil
    },
})
```

Sources: [podinfo.go](pkg/podinfo/podinfo.go#L12-L62)

## GetPodInfoByIP 的多级解析算法

`GetPodInfoByIP` 是理解整个包的钥匙，其决策路径形成一条严格有序的回退链。第一步查询本地解析器：命中 UID 后先尝试从 informer 取详情——informer 提供的容器端口、Node 标签是最完整的，因此即便本地解析器知道归属，只要 informer 已有该 Pod，就**优先使用 informer 详情**；若 informer 尚未同步到（或该 Pod 已不持有 IP），则直接使用本地解析器缓存的 PodInfo，这是消除新建 Pod 竞态的关键一步。

第二步遍历 `resolvers` 列表（standard 变体中就是 `InformerResolver`）：任一解析器返回 UID 且 informer 中能找到归属校验通过的 Pod，即返回其详情。注意这里存在一个与本地路径的**不对称设计**：非本地解析器只贡献 UID，若 UID 在 informer 中查不到，会 `continue` 尝试下一个解析器，而不会退回解析器自身缓存的详情——因为这类解析器本就不维护完整 PodInfo。

第三步是纯粹的兜底：只有当本地解析器和解析器列表**全部缺席**时（即库消费者未配置任何解析器），才对 informer 做一次 O(n) 线性扫描 `searchPodByIP`。这意味着在 standard 部署中即使禁用 NRI，只要 informer 解析器存在，线性搜索就不会执行。

```mermaid
flowchart TD
    A["GetPodInfoByIP(ip)"] --> B{"LocalResolver.LookupPod 命中?"}
    B -->|"是"| C{"UID 索引中存在且<br/>PodOwnsIPs 校验通过?"}
    C -->|"是"| D["以 informer 详情构造 PodInfo"]
    C -->|"否"| E["以本地解析器缓存构造 PodInfo"]
    B -->|"否"| F{"遍历 resolvers 命中 UID?"}
    F -->|"是"| G{"informer 中存在且归属有效?"}
    G -->|"是"| D
    G -->|"否"| F
    F -->|"遍历结束"| H{"local 与 resolvers 均未配置?"}
    H -->|"是"| I["线性扫描 informer<br/>searchPodByIP"]
    H -->|"否"| J["返回 nil, false"]
    I -->|"找到"| D
    I -->|"未找到"| J
    D --> K["返回 PodInfo, true"]
    E --> K
```

`getPod` 中的归属校验揭示了另一个精妙的边界处理：本地解析器可能仍指向一个已进入终态的 Pod（例如 Job 结束瞬间），此时 informer 中该 Pod 的 `PodOwnsIPs` 已为 false——源码注释的解读是"沙箱还在拆除中，这个包是该 Pod 的最后一个包"，归属信息此时应改由本地解析器提供，于是 `getPod` 返回失败、外层回退到 `local.GetPodInfoByIP`。最终详情构造由 `podInfo` 方法完成：从 NamespaceLister 补 namespace 标签、从 NodeLister（若配置）补 node 标签，再调用 `api.NewPodInfo` 组装。

Sources: [podinfo.go](pkg/podinfo/podinfo.go#L64-L157), [helper.go](pkg/api/helper.go#L34-L75)

单元测试以表格驱动的方式固化了这条回退链的九个场景，其中最具代表性的几个如下表所示。测试通过给伪造对象打上 `source` 标签来区分详情来源（informer vs nri），直接验证了"能取 informer 详情时必取 informer"与"本地解析器在 informer 滞后时接管"两条核心不变量。

| 场景 | informer 中 | 本地解析器 | 结果归属 | 详情来源 |
|---|---|---|---|---|
| 双方一致 | uid-1 持有 IP | uid-1 | web | informer（含容器端口） |
| 新 Pod 未上报，旧 Job 已完成且仍持有 IP | uid-old(Succeeded) + uid-1(Pending) | uid-1 | web | informer |
| informer 完全滞后 | 空 | uid-1 | web | nri |
| 同名不同 UID（重建） | uid-old 持有 IP | uid-new | web-0 | nri |
| Pod 已终态但沙箱未拆 | uid-1(Succeeded) | uid-1 | job | nri |
| 本地不认识该 IP（远程 Pod） | uid-1 持有 IP | 未命中 | remote | informer |
| 禁用 NRI 且 Pod 已 Failed | uid-1(Failed) | 无 | 未找到 | — |

Sources: [podinfo_test.go](pkg/podinfo/podinfo_test.go#L60-L152)

## InformerResolver：IP 索引与所有权评分

`InformerResolver` 是解析器列表的默认成员，它在共享的 pod informer 上另建一个 **IP → Pod 索引**（`PodIPIndex`）。索引函数在写入时就应用了 `PodOwnsIPs` 过滤，因此 host-network Pod 和终态 Pod 从一开始就不会进入 IP 索引——测试证实"Succeeded 的 Pod 不可查，但同 IP 的新 Pending Pod 可查"。

它的亮点在于处理 **IP 复用窗口期的多归属冲突**。apiserver 中可能出现两个 Pod 同时声称持有同一 IP：正在删除的 Pod（沙箱已消失但 status 仍报告 Running 与 IP）和新分配到该 IP 的 Pod。`LookupPod` 用 `ownershipRank` 对候选打分取最高者：无 `DeletionTimestamp` 加 2 分，`Phase == Running` 加 1 分。

| 状态组合 | 排名 | 语义 |
|---|---|---|
| 未删除 + Running | 3 | 最可能真正持有 IP |
| 未删除 + 非 Running | 2 | 新建 Pod，沙箱已就绪 |
| 删除中 + Running | 1 | "僵尸"条目，IP 大概率已易主 |
| 删除中 + 非 Running | 0 | 最低可信度 |

测试用例精确覆盖了评分的排序效果：同一 IP 上"Pending 新 Pod 战胜 Terminating 旧 Pod"（2 > 1）、"Running 战胜 Pending"（3 > 2），以及删除中的 Pod 在无竞争时仍可被查到（避免删除窗口期误判为无归属）。源码注释解释了这一设计的动机：被删除的 Pod 在沙箱消失后仍报告 Running 和 IP，而那时另一个 Pod 可能已经拥有这个 IP。

Sources: [ipresolver.go](pkg/podinfo/ipresolver.go#L32-L101), [ipresolver_test.go](pkg/podinfo/ipresolver_test.go#L69-L159)

## UID 的正确性：镜像 Pod 与身份对齐

归因链的两端必须使用同一个 UID 语义：运行时（NRI）上报的 UID 与 informer 索引键。对普通 Pod 两者都是 `pod.UID`，但对 kubelet 为静态 Pod 创建的镜像 Pod 则不然——镜像 Pod 自己的 UID 与 kubelet 交给运行时的静态 Pod UID 不同。`api.PodUID` 通过检查 `kubernetes.io/config.mirror` 注解解决对齐问题：存在该注解时返回注解中的静态 Pod UID，这正是 kubelet 传给运行时、因而 NRI 会报告的值。`PodUIDIndex` 索引函数与本地解析器的 `LookupPod` 返回值都经由这一辅助函数，保证镜像 Pod 场景下"运行时 UID → informer 详情"的查询不会失配。测试专门构造了带镜像注解的 Pod 验证此路径：NRI 报告静态 UID，informer 详情仍然胜出。

Sources: [helper.go](pkg/api/helper.go#L9-L21), [podinfo.go](pkg/podinfo/podinfo.go#L36-L43), [podinfo_test.go](pkg/podinfo/podinfo_test.go#L92-L103)

## 本地解析器：NRI 作为运行时的权威视图

`LocalResolver` 接口的参考实现是 `pkg/podinfo/nri` 中的 `NRIResolver`，它同时满足 `podinfo.IPResolver` 和 `api.PodInfoProvider` 两个接口（文件顶部的接口断言静态验证了这一点）。它通过 NRI 插件监听容器运行时事件维护两张内存表：`podInfoByIP`（IP → PodInfo）与 `sandboxes`（沙箱 ID → PodInfo）。`RunPodSandbox` 在运行时配好网络后登记 IP 归属，`StopPodSandbox` 与 `RemovePodSandbox` 触发 `release` 释放——且释放时会保护已被新沙箱接管、不应被旧沙箱回收的 IP。

与 informer 的关系上，NRI 解析器刻意保持"轻详情"：它构造的 PodInfo 只有名称、标签、命名空间名、节点名和 IP，命名空间标签是唯一会从 informer 补充的部分。容器端口、Node 标签等完整信息必须由 `InformerProvider` 从 informer 侧补齐——这正是上一节"informer 详情优先"规则的动因。此外它有两类健壮性设计：与运行时断连时（`onClose`）直接清空本地状态、退回 apiserver 信息直到重连后 `Synchronize` 快照重建；对 containerd 2.1 之前不通过 NRI API 上报 IP 的版本，则进入沙箱网络命名空间用 netlink 读取 `eth0` 地址作为回退。

本页仅概述其在归因体系中的角色，NRI 事件流、重试策略与部署前提的完整解析见 [NRI 运行时集成：从容器运行时直接获取 Pod IP 以消除竞态条件](18-nri-yun-xing-shi-ji-cheng-cong-rong-qi-yun-xing-shi-zhi-jie-huo-qu-pod-ip-yi-xiao-chu-jing-tai-tiao-jian)。非 Linux 平台由构建标签隔离，`resolver_stub.go` 提供恒不命中的桩实现并让构造函数直接返回错误。

```mermaid
graph TB
    RT["容器运行时<br/>(containerd / CRI-O)"] -->|"RunPodSandbox / StopPodSandbox"| NRI["NRIResolver<br/>podInfoByIP + sandboxes"]
    API["apiserver"] -->|"Pod 事件"| INF["pod informer"]
    INF -->|"PodUIDIndex / PodIPIndex"| P["InformerProvider"]
    NRI -->|"本地归属(权威)"| P
    NRI -.->|"仅补 ns 标签"| NSL["NamespaceLister"]
    P -->|"*api.PodInfo"| PE["PolicyEngine"]
```

Sources: [resolver.go](pkg/podinfo/nri/resolver.go#L23-L38), [resolver.go](pkg/podinfo/nri/resolver.go#L101-L165), [resolver.go](pkg/podinfo/nri/resolver.go#L171-L236), [resolver.go](pkg/podinfo/nri/resolver.go#L238-L263), [resolver.go](pkg/podinfo/nri/resolver.go#L275-L324), [resolver_stub.go](pkg/podinfo/nri/resolver_stub.go#L17-L33)

## FallbackPodInfoProvider：iptracker 变体的两级回退

`InformerProvider` 的组合逻辑面向"有 apiserver informer"的场景；而 iptracker 变体运行在 apiserver 视图之外，Pod 信息的远程来源是 **ipcache 客户端**（跨集群 IP 状态服务，详见 [kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)）。`FallbackPodInfoProvider` 为这一变体提供了结构相同但组合对象不同的回退：本地提供者换成 NRI 解析器，远程提供者换成 ipcache。

其判定规则依然是"本地决定归属、远程补全细节"：本地命中后，若 ipcache 也有该 IP 且 **UID 相同**，返回 ipcache 的详情（它包含容器端口等更完整信息）；UID 不同说明 ipcache 中是同一个 IP 上一任主人的过期条目，此时信任本地、返回 NRI 缓存；本地未命中（远程 Pod 或未知 IP）则原样返回 ipcache 的查询结果。注释特别指出本地提供者"在运行时创建沙箱的瞬间就知道归属，早于信息到达 ipcache"，而 ipcache"可能仍保有前一个同 IP Pod 的条目"——两个方向的时差都被这条规则覆盖。

| 场景 | ipcache | 本地 NRI | 返回 |
|---|---|---|---|
| 双方是同一 Pod | uid-1（含端口） | uid-1 | ipcache 详情 |
| ipcache 尚未同步 | 空 | uid-1 | 本地 NRI |
| ipcache 是上一任主人 | uid-old（陈旧） | uid-1 | 本地 NRI |
| 远程 Pod | uid-r | 空 | ipcache |
| 双方皆无 | 空 | 空 | 未找到 |

Sources: [fallback_provider.go](pkg/podinfo/fallback_provider.go#L10-L48), [fallback_provider_test.go](pkg/podinfo/fallback_provider_test.go#L16-L44), [main.go](cmd/kube-network-policies/iptracker/main.go#L182-L193)

## 组装视图与消费路径

standard 二进制的装配代码把上述组件串联成完整链路：先创建带 `SetTransform`（剥离 managedFields 以省内存）的共享 informer factory；随后构造 `InformerResolver`；再视 `--disable-nri` 决定是否把 `NRIResolver` 赋给 `localResolver`（失败时降级为仅 apiserver 信息）；最后以 `podInformer + nsInformer + nil nodeInformer + localResolver + [informerResolver]` 调用 `NewInformerProvider`，并把结果交给 `PolicyEngine`。iptracker 变体则不创建任何 informer 级解析器，Pod 信息提供者整体替换为 ipcache 客户端或其上的 `FallbackPodInfoProvider`。

消费端的一致性约束同样关键：`PolicyEngine.EvaluatePacket` 对每个数据包**只调用一次** `GetPodInfoByIP`（源、目的各一次），以保证同一条包在 egress 与 ingress 流水线中看到一致的归因快照，同时避免重复解析开销。解析失败不阻塞评估——源或目的无法归因时记入 `unresolved` 指标并以 nil 传递，由各评估器自行决定语义（外部流量通常按无 Pod 处理）。指标体系详见 [Prometheus 指标体系：数据面与策略引擎的关键度量与 :9080 指标端点](23-prometheus-zhi-biao-ti-xi-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian)。

```mermaid
flowchart LR
    subgraph "standard 二进制装配"
        F["SharedInformerFactory"] --> PI["pod informer<br/>+ PodUIDIndex + PodIPIndex"]
        F --> NS["namespace informer"]
    end
    PI --> IR["InformerResolver"]
    IR -->|"resolvers 列表"| P["InformerProvider"]
    RT["运行时(NRI)"] -->|"localResolver"| P
    P -->|"每个包解析一次"| E["PolicyEngine.EvaluatePacket"]
    E --> EV["评估器流水线"]
```

Sources: [main.go](cmd/kube-network-policies/standard/main.go#L107-L157), [main.go](cmd/kube-network-policies/standard/main.go#L178-L180), [engine.go](pkg/networkpolicy/engine.go#L27-L63), [main.go](cmd/kube-network-policies/iptracker/main.go#L161-L193)

## 设计要点总结

这一组件体系体现了一组贯穿性的设计原则，可归纳为下表。所有提供者与解析器都是无锁读或细粒度互斥的内存结构，解析本身发生在每包路径上，任何 O(n) 操作都被限定在不启用的兜底分支中。

| 维度 | 决策 | 依据 |
|---|---|---|
| 身份键 | UID 而非名称 | 名称可复用，UID 唯一；镜像 Pod 需注解换算 |
| 归属权威 | 本节点由运行时决定 | apiserver 上报滞后且释放滞后（k8s#85966） |
| 详情权威 | informer 优先 | 唯一拥有容器端口与 Node 标签的来源 |
| 冲突消解 | ownershipRank 评分 | 删除中/终态 Pod 的 status 不可信 |
| 失效防护 | `PodOwnsIPs` 统一过滤 | host-network 与终态 Pod 的 IP 已不属于它 |
| 库式扩展 | IPResolver 可插拔列表 | 第三方项目可注入自定义解析器（如 ipcache） |

若要继续深入这一主题，建议按以下路线阅读：先看 [NRI 运行时集成：从容器运行时直接获取 Pod IP 以消除竞态条件](18-nri-yun-xing-shi-ji-cheng-cong-rong-qi-yun-xing-shi-zhi-jie-huo-qu-pod-ip-yi-xiao-chu-jing-tai-tiao-jian) 理解本地解析器的事件流实现；再看 [DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi) 了解另一种流量归因维度；跨集群场景则继续阅读 [kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd) 与 [编写自定义策略插件：基于 IPTrackerNetworkPolicy 的扩展范式](22-bian-xie-zi-ding-yi-ce-lue-cha-jian-ji-yu-iptrackernetworkpolicy-de-kuo-zhan-fan-shi)。归因结果如何被策略引擎消费，可回溯 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue) 与 [标准 NetworkPolicy 评估器实现：标签选择器与 Peer 匹配逻辑](10-biao-zhun-networkpolicy-ping-gu-qi-shi-xian-biao-qian-xuan-ze-qi-yu-peer-pi-pei-luo-ji)。