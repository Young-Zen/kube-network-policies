kube-network-policies 的一个关键定位是：它**不是一个 CNI，而是一个可以被任何 CNI 或第三方项目嵌入的策略执行库**。本页从代码层面解释这一设计如何实现——核心是 `PolicyEvaluator` 接口契约与可组合的 `PolicyEngine`，以及数据面层面对共存环境（任意 CNI、其他 nftables 使用者）的适配。理解本页需要先掌握[数据面架构总览](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)中的 NFQUEUE 拦截模型。

## 设计原点：Go 模块而非网络插件

从仓库的顶层结构即可看出这一设计意图：项目以 `sigs.k8s.io/kube-network-policies` 作为 Go 模块路径发布，`pkg/` 下的每一个包（`dataplane`、`networkpolicy`、`podinfo`、`network`）都是可被外部项目 `import` 的公共库，而 `cmd/` 下的四个二进制（standard、npa-v1alpha2、npa-v1beta1、iptracker）只是这些库的一种"参考装配"。官方文档明确写道：项目"被构建为一个 Go 库，核心组件（数据面控制器、策略引擎和各个评估器）可以被导入并组合进其他项目"，第三方可以借此构建自定义包过滤方案、CNI 插件或多集群网络策略。

Sources: [go.mod](go.mod#L1-L3), [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L39-L43)

从部署形态也能验证"CNI 无关性"：原生清单就是一个普通的 hostNetwork DaemonSet——`hostNetwork: true`、容忍所有污点、仅要求 `kubernetes.io/os: linux`——清单中没有任何 CNI 特定的配置、没有网络初始化步骤、也不创建 CNI 的二进制或 CNI 配置文件。它对集群中的网络拓扑完全透明，这正是它能叠加在任意 CNI 之上的前提。

Sources: [install.yaml](install.yaml#L42-L103)

## 库式架构总览

下图描述了"嵌入者"（宿主项目）与本库之间的组合关系：宿主项目只需实现 `PolicyEvaluator` 接口，把实现注册进 `PolicyEngine`，再把引擎交给 `dataplane.Controller`，即可获得完整的 NFQUEUE 数据面能力。

```mermaid
graph LR
    subgraph Host["宿主项目（Kindnet / GKE 多集群策略 / 自建方案）"]
        Custom["自定义 PolicyEvaluator 实现"]
        Wiring["组装代码<br/>（informer、resolver 等基础设施）"]
    end
    subgraph Lib["kube-network-policies 库（可导入的 pkg/）"]
        Engine["PolicyEngine<br/>评估管线编排"]
        DP["dataplane.Controller<br/>NFQUEUE + nftables"]
        Contract["api.PolicyEvaluator 接口<br/>+ api.Verdict 语义"]
    end
    Kernel["Linux 内核 netfilter"]

    Custom -->|"实现"| Contract
    Wiring -->|"构造并注册"| Engine
    Engine -->|"评估数据包"| Custom
    Wiring -->|"传入引擎"| DP
    DP -->|"拉取包/回注判决"| Kernel
    Engine -.->|"SetDataplaneSyncCallback"| DP
```

Sources: [pkg/api/interfaces.go](pkg/api/interfaces.go#L56-L89), [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L41-L43)

## 核心扩展契约：PolicyEvaluator 接口

嵌入者面对的唯一核心抽象是 `PolicyEvaluator`。它定义在 `pkg/api/interfaces.go` 中，要求实现五个方法：`Name()` 提供评估器标识；`Ready()` 报告初始化是否完成（数据面会阻塞等待所有评估器就绪）；`EvaluateIngress`/`EvaluateEgress` 对数据包做逐方向判决并返回 `Verdict`；`SetDataplaneSyncCallback` 接收数据面的回调，当评估器自身状态变化（例如策略对象增删）时必须触发它以重新同步 nftables 规则；`ManagedIPs` 则向数据面声明"本评估器管理哪些 Pod IP"，用于构建只捕获目标流量的优化 IP 集合。关于 `accept`/`deny`/`next` 三种判决值的精确语义，将在 [PolicyEvaluator 接口与 Verdict 语义](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue) 一页展开。

| 接口方法 | 职责 | 调用方 |
| --- | --- | --- |
| `Name() string` | 返回评估器标识符，用于日志与指标归因 | PolicyEngine（判决日志） |
| `Ready() bool` | 报告评估器是否完成初始化 | dataplane.Controller（启动阻塞等待） |
| `EvaluateIngress / EvaluateEgress` | 对进入/离开 Pod 的数据包做出判决 | PolicyEngine（逐包调用） |
| `SetDataplaneSyncCallback(syncFn SyncFunc)` | 接收数据面同步回调，状态变化时触发重同步 | 评估器自身（策略事件驱动） |
| `ManagedIPs(ctx) (ips, divertAll, err)` | 声明管理的 Pod IP 集合，或要求捕获全部流量 | dataplane.Controller（规则同步） |

Sources: [pkg/api/interfaces.go](pkg/api/interfaces.go#L56-L89)

与之配套的还有两个轻量接口：`PodInfoProvider`（将 IP 解析为 `PodInfo`，供策略匹配标签与命名空间）与 `SyncFunc`（同步回调的函数类型）。标准实现通过 informer 提供 Pod 信息，但接口允许嵌入者替换为任意来源——例如多集群变体中替换为 ipcache 客户端。

Sources: [pkg/api/interfaces.go](pkg/api/interfaces.go#L11-L28)

## 可组合的引擎与数据面装配

`PolicyEngine` 本身就是一个组合器：`NewPolicyEngine(podInfoProvider, evaluators)` 接收任意数量的评估器，按数组顺序构成管线；数据包依次流过每个评估器，首个非 `VerdictNext` 的判决即为终局。评估器之间没有任何硬编码依赖，"管线顺序由调用方决定"——标准二进制把日志评估器放在最前、标准 NetworkPolicy 随后，而多集群二进制则完全替换为自己的插件。

Sources: [pkg/networkpolicy/engine.go](pkg/networkpolicy/engine.go#L25-L41), [pkg/networkpolicy/engine.go](pkg/networkpolicy/engine.go#L109-L141)

数据面同样被设计为"由调用方配置的组件"。`dataplane.Config` 中的 `NFTableName` 字段带着一句关键注释："如果其他项目使用此控制器，它们需要能够使用自己的表名"——即嵌入者可以指定独立的 nftables 表，避免与宿主项目中其他 nftables 使用者（包括 CNI 自身的规则）冲突。控制器创建的规则运行在 `postrouting` 钩子上，优先级取 `NAT-Source` 再减 5 的相对值，而不是占用某个"独占"优先级，进一步降低与既有规则的干扰。

Sources: [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L61-L69), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L572-L582), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L617-L628)

标准二进制 `main.go` 就是这份"嵌入说明书"的最小实例：它创建 informer 工厂与 Pod 信息提供者，向 `evaluators` 切片追加评估器（顺序即管线顺序），最后调用 `cmd.Start(ctx, networkpolicy.NewPolicyEngine(podInfoProvider, evaluators), dpCfg, opts)` 一行完成启动。`cmd.Start` 内部负责把判决日志器、指标服务器和数据面控制器依次拉起，并将数据面的同步回调注册到引擎下所有评估器。

Sources: [cmd/kube-network-policies/standard/main.go](cmd/kube-network-policies/standard/main.go#L159-L180), [pkg/cmd/cmd.go](pkg/cmd/cmd.go#L57-L94), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L154-L163)

## 与任意 CNI 叠加共存：逻辑与（AND）语义

当集群中已有一个带策略功能的 CNI（如 Cilium、Calico、Flannel）时，再部署 kube-network-policies 意味着**两个策略引擎并行运行**。官方文档论证了这种共存是安全的，其根本原因是 Linux 网络栈的分层过滤语义：数据包必须同时通过两套引擎的检查才能放行——只要 CNI 的引擎（eBPF、iptables 等实现）或本项目的用户态引擎（nftables + NFQUEUE）任意一方决定丢弃，数据包即被丢弃，形成天然的"逻辑与"强制。

```mermaid
flowchart TD
    P["数据包"] --> CNI{"主 CNI 策略引擎<br/>（eBPF / iptables）"}
    CNI -->|"drop"| D["丢弃"]
    CNI -->|"accept"| NFP{"kube-network-policies<br/>用户态引擎（NFQUEUE）"}
    NFP -->|"deny"| D
    NFP -->|"accept"| OK["放行"]
    style D fill:#fee
    style OK fill:#efe
```

Sources: [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L59-L66)

这种叠加形态带来三个运维收益。**增量迁移**：可以先在存量集群中引入本项目、逐步过渡策略，而无需关闭现有实现；**关注点分离**：管理员可以用本项目的用户态引擎在主机层专门强制 AdminNetworkPolicy 与 BaselineAdminNetworkPolicy 这类集群级策略，把普通命名空间策略留给应用开发者在主 CNI 中管理；**无干扰审计**：以 `--log-verdicts=all` 与主 CNI 并行运行 agent，即可旁路采集完整的用户态 JSON 判决日志而不改变主 CNI 的数据路径。

Sources: [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L68-L72)

此外，数据面的"仅处理新建连接 + 按需捕获"设计使共存的开销被压到最低：只有被至少一个策略选中的 Pod IP 会进入 nftables 集合并触发 NFQUEUE 捕获，未受策略管辖的流量完全不经过用户态——两个引擎各自只对自己管辖的流量付出代价。这一优化的实现细节见 [nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)。

Sources: [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L29-L40), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L584-L615)

## 第三方集成实例一：Kindnet

官方文档给出的第一个真实嵌入者是 [Kindnet](https://github.com/kubernetes-sigs/kindnet)——KIND（Kubernetes in Docker）默认的轻量级 CNI。Kindnet 在其 CNI 守护进程中直接 import 本项目的包，从而为用户提供用户态的网络策略执行能力：文档同时引用了 kind 仓库与 kindnet 仓库中 `cmd/kindnetd/main.go` 的导入位置与初始化代码作为佐证。这个案例说明，一个 CNI 可以把 kube-network-policies 当作"策略引擎配件"挂载到自己的守护进程中，而不需要独立部署第二个 DaemonSet。

Sources: [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L45-L55)

需要注意，以库形态嵌入时，`install.yaml` 那种独立 DaemonSet 的部署形态就被宿主项目吸收了：Kindnet 的守护进程本身已经是节点级常驻进程，策略引擎随它一并下发，这正是"库式设计"相对"独立组件"在部署上的价值。

Sources: [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L52-L55)

## 第三方集成实例二：多集群策略与 IPTracker 插件

第二个真实嵌入者是 [GKE Labs 的 Multicluster Network Policy](https://github.com/gke-labs/multicluster-network-policy)，它复用本项目的引擎并扩展了一个自定义 `PolicyEvaluator`，用于跨多个 Kubernetes 集群评估和执行网络安全策略。本仓库内的 `plugins/iptracker` 包正是这条路径的仓库内范本：`IPTrackerNetworkPolicy` 用一行类型断言 `var _ api.PolicyEvaluator = &IPTrackerNetworkPolicy{}` 在编译期保证接口契约，其评估逻辑基于远端 ipcache 提供的跨集群 Pod 信息对标准 NetworkPolicy 语义做判决。

Sources: [site/content/docs/concepts/modularity.md](site/content/docs/concepts/modularity.md#L49-L51), [plugins/iptracker/iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L19-L30), [plugins/iptracker/iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L77-L106)

多集群场景下，作用域控制是插件内显式处理的：`getNetworkPoliciesForPod` 只对**本节点**上的 Pod 执行策略（注释明言这是为了不替其他节点的 Pod 执行策略，避免增大故障排查难度与 bug 影响半径），并检查 Pod 携带的 `ClusterId`——若与当前集群 ID 不符则直接放行。集群 ID 取自 `kube-system` 命名空间的 UID，保证多集群环境中的全局唯一性。

Sources: [plugins/iptracker/iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L108-L122), [cmd/kube-network-policies/iptracker/main.go](cmd/kube-network-policies/iptracker/main.go#L152-L156)

该变体的装配再次展示了库的组合能力：Pod 信息提供者被替换为 ipcache 客户端（跨集群 IP 状态的来源），评估器切片中放入的不再是标准 NetworkPolicy 评估器，而是 `pluginsiptracker.NewIPTrackerNetworkPolicy(...)`，最后依然复用同一个 `cmd.Start` 与数据面。ipcache 客户端的存储后端选择（本地、LRU、bbolt、内嵌 etcd）属于 [kube-ip-tracker 与 ipcache](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd) 的主题，此处只关注它如何被当作 `PodInfoProvider` 插入。

```mermaid
flowchart TB
    subgraph CA["集群 A"]
        A1["agent 节点 1<br/>PolicyEngine + IPTrackerNetworkPolicy(clusterID=A)"]
        A2["agent 节点 2"]
    end
    subgraph CB["集群 B"]
        B1["agent + IPTrackerNetworkPolicy(clusterID=B)"]
    end
    T["kube-ip-tracker / ipcache<br/>跨集群 Pod IP 状态"]
    A1 & A2 & B1 <-->|"同步 Pod IP → PodInfo"| T
    P["跨集群数据包"] --> A1
    A1 -->|"ClusterId 不匹配则放行<br/>仅本节点 Pod 受策略约束"| V["判决"]
```

Sources: [cmd/kube-network-policies/iptracker/main.go](cmd/kube-network-policies/iptracker/main.go#L161-L210), [plugins/iptracker/iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L108-L122)

## 嵌入者视角的组件速查表

下表汇总嵌入者可以从本库导入的核心组件及其替换自由度——每一行都对应仓库中真实存在的包与接口：

| 组件 | 包路径 | 嵌入者的自由度 |
| --- | --- | --- |
| 策略评估器 | `pkg/api`（接口）+ 自实现 | 完全自定义，编译期用 `var _ api.PolicyEvaluator` 断言契约 |
| 评估管线 | `pkg/networkpolicy.PolicyEngine` | 评估器数量与顺序由调用方数组决定 |
| 数据面 | `pkg/dataplane.Controller` + `Config` | 可自定义 nftables 表名（`NFTableName`）、队列 ID、fail-open、strict-mode |
| Pod 信息来源 | `pkg/api.PodInfoProvider` | informer 实现、ipcache 客户端、NRI 回退组合均可替换 |
| 启动装配 | `pkg/cmd.Start` | 引擎与数据面配置作为参数传入，一行启动 |

Sources: [pkg/api/interfaces.go](pkg/api/interfaces.go#L11-L28), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L61-L69), [cmd/kube-network-policies/iptracker/main.go](cmd/kube-network-policies/iptracker/main.go#L178-L210)

## 继续阅读路径

本文聚焦"为什么以及如何嵌入"；若要深入以下相邻主题，请按需跳转：评估器契约的判决语义细节见 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)；ANP、标准 NP、BANP 的管线排序见 [评估流水线与策略层级](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)；四个二进制变体的完整组装差异见 [多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)；基于 IPTrackerNetworkPolicy 编写自定义插件的实操范式见 [编写自定义策略插件](22-bian-xie-zi-ding-yi-ce-lue-cha-jian-ji-yu-iptrackernetworkpolicy-de-kuo-zhan-fan-shi)。