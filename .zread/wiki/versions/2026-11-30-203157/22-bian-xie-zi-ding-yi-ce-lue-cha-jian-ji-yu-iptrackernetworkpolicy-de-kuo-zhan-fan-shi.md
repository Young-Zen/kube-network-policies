kube-network-policies 的策略能力并非硬编码在数据面中，而是通过 `PolicyEvaluator` 接口以**编译期插件**的形式注入。`plugins/iptracker/` 目录下的 `IPTrackerNetworkPolicy` 是理解这一扩展范式的最佳样本：它演示了如何实现插件契约、如何在判决路径上复用引擎内部工具、如何通过 `PodInfo.ClusterId` 实现多集群归因，以及如何与数据面的 IP 集合优化机制协同。本文以该实现为解剖对象，推导出一套可直接复用的自定义插件编写范式。契约本身的语义细节已在 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue) 中详述，本文聚焦"如何照此模式写出自己的插件"。

Sources: [interfaces.go](pkg/api/interfaces.go#L56-L89) [README.md](plugins/README.md#L1-L2)

## 扩展点定位：插件契约与流水线的协作关系

编写插件前必须建立一个关键认知：`PolicyEvaluator` 是"判决逻辑"与"数据面配置"的**双重契约**。接口的前四个方法（`Name`、`Ready`、`EvaluateIngress`、`EvaluateEgress`）服务于运行时包评估，后两个方法（`SetDataplaneSyncCallback`、`ManagedIPs`）则服务于 nftables 规则的构建——你的插件不仅要决定"包放不放行"，还要告诉数据面"哪些流量需要送到用户态"。

```mermaid
flowchart LR
    subgraph Plugin["你的插件 plugins/&lt;name&gt;/"]
        E["PolicyEvaluator 实现<br/>判决 + 状态声明"]
    end
    subgraph Engine["PolicyEngine 流水线"]
        P["按序迭代 evaluators<br/>Next 继续 / Accept-Deny 终止"]
    end
    subgraph DP["数据面 Controller"]
        NFT["nftables NFQUEUE 规则<br/>基于 ManagedIPs 构建 IP 集合"]
        CT["conntrack 防火墙执行器<br/>严格模式重评估"]
    end
    E -->|"EvaluateIngress/Egress<br/>返回 Verdict"| P
    P -->|"最终判决 accept/deny"| DP
    E -->|"ManagedIPs()<br/>IP 集合或 divertAll"| NFT
    DP -->|"SetDataplaneSyncCallback<br/>状态变更时通知"| E
```

流水线对插件几乎零假设：`PolicyEngine` 只维护一个 `[]api.PolicyEvaluator` 数组，按数组顺序对每个评估器调用方向方法，`VerdictNext` 继续询问下一个评估器，`Accept`/`Deny` 则终止该方向的评估并成为最终判决——数组为空或全部返回 `Next` 时默认放行。这意味着**插件在数组中的位置就是它的策略优先级**，这个排序权掌握在组装二进制的 `main.go` 手中，而非插件自身。

Sources: [interfaces.go](pkg/api/interfaces.go#L56-L89) [engine.go](pkg/networkpolicy/engine.go#L109-L141)

接口方法签名与插件义务的对应关系如下：

| 方法 | 调用时机 | 插件义务 | 返回/副作用 |
|---|---|---|---|
| `Name() string` | 日志、指标、判决日志归因 | 返回唯一标识符 | 字符串名 |
| `Ready() bool` | 数据面启动前的健康门禁 | 报告内部状态（如 informer 缓存）是否同步完成 | 布尔值 |
| `EvaluateIngress / EvaluateEgress` | 每个被 NFQUEUE 捕获的新建连接首个包 | 基于包五元组与 Pod 元数据判决 | `Verdict` + `error` |
| `SetDataplaneSyncCallback(SyncFunc)` | 数据面初始化时注入 | 保存回调，在自身状态变更（策略增删等）时调用它触发规则重同步 | 无返回 |
| `ManagedIPs(ctx)` | nftables 规则同步时 | 声明需要捕获的 IP 集合；返回 `divertAll=true` 放弃 IP 级优化 | `[]netip.Addr, bool, error` |

Sources: [interfaces.go](pkg/api/interfaces.go#L59-L89) [engine.go](pkg/networkpolicy/engine.go#L143-L184)

`SyncFunc` 是一个极简的回调类型，但它承载着**推拉协同**的设计哲学：插件在事件驱动路径上"推"（策略对象变化时主动触发），数据面在 `BoundedFrequencyRunner` 的节流框架内"拉"（合并事件、限频执行实际同步）。插件作者无需关心节流细节，只需保证"状态变了就调回调"这一约定。

Sources: [interfaces.go](pkg/api/interfaces.go#L26-L28) [controller.go](pkg/dataplane/controller.go#L154-L161)

## 剖析参考实现：IPTrackerNetworkPolicy 的结构骨架

`IPTrackerNetworkPolicy` 的实现只有 140 行，但每一行都对应范式中的一个必选项。首先是**编译期接口断言**——`var _ api.PolicyEvaluator = &IPTrackerNetworkPolicy{}` 这一惯用法确保结构体漏实现任何方法时编译立即失败，这是插件开发的第一道防线，也是你自定义插件应当复制的开篇写法。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L19-L30)

结构体持有三类依赖：归因参数（`clusterID`、`nodeName`）、策略状态源（`networkpolicyLister` 及其 `HasSynced` 函数）、数据面回调（`syncCallback`）。构造函数展示了标准的**依赖注入模式**：不自己创建 informer，而是接收上游传入的 `NetworkPolicyInformer`，从中提取 Lister 与同步状态，并注册事件处理器——增、删、改任何 NetworkPolicy 都会触发 `syncCallback()`，使数据面规则随策略状态保持一致。注意构造函数中 `syncCallback` 被初始化为空函数 `func(){}`，这是防止数据面回调尚未注入时事件处理器触发空指针的防御性写法。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L32-L53)

`Name()`、`SetDataplaneSyncCallback()`、`Ready()` 三个方法的实现是模板化的：名称常量返回、回调判空后存储、就绪状态直接委托给 informer 的 `HasSynced`。真正体现该插件个性的，是下面两个部分——判决路径的复用策略与多集群归因守卫。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L55-L70)

## 判决路径：委托而非重写——复用 EvaluatePolicyDirection

`IPTrackerNetworkPolicy` 的 `EvaluateIngress`/`EvaluateEgress` 遵循同一个三段式模板：**筛选适用策略 → 无策略则让路 → 有策略则委托核心评估函数**。Ingress 方向以 `dstPod` 为策略归属方（策略选择的是接收端 Pod），Egress 方向以 `srcPod` 为归属方；若归属 Pod 为空或不被任何策略选中，立即返回 `api.VerdictNext` 把决策权交还给流水线中的后续评估器——这体现了插件体系的**最小干预原则**：不属于自己的流量不要抢答。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L77-L106)

策略确实命中后，插件不自行解析 `NetworkPolicy` 的 ingress/egress 规则，而是调用包级函数 `networkpolicy.EvaluatePolicyDirection`。这个共享函数实现了标准 NetworkPolicy 的完整语义：无策略默认放行、命中任一策略即默认拒绝、规则采用加性允许（additive allow）语义，并逐条匹配端口、协议与 Peer。`EvaluatePolicyDirection` 返回布尔值（允许/拒绝），插件将其翻译为 `VerdictDeny` 或 `VerdictAccept`。这一复用是范式的核心洞察——**自定义插件的重点应放在"哪些策略适用于这个包"，而非"策略规则怎么解析"**。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L245-L315) [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L86-L89)

值得注意的是，`pkg/networkpolicy` 包内的标准 `StandardNetworkPolicy` 评估器走的是完全相同的委托路径：筛选、让路、调用 `EvaluatePolicyDirection`。iptracker 插件与标准实现在判决语义上的唯一差异，就是筛选环节的归属判断逻辑——这正是把"筛选"与"解析"分层带来的可替换性。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L185-L213)

## 多集群归因：两道作用域守卫与 ClusterId 数据链路

`getNetworkPoliciesForPod` 是 iptracker 插件区别于标准评估器的灵魂所在，它包含两道递进的作用域守卫。第一道是**节点作用域**：`pod.Node.Name != s.nodeName` 时直接返回空——本节点代理只执行本节点 Pod 的策略，注释明确说明这是为了避免跨节点执行策略导致调试困难并扩大代理 bug 的影响半径。第二道是**集群归属**：若 `PodInfo.ClusterId` 非空且不等于本代理的 `clusterID`，同样不执行策略。这两道守卫共同保证了：在多集群场景下，每个集群的代理只对其"认领"的 Pod 施加策略。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L108-L139)

这两道守卫之所以可行，依赖一条完整的 `ClusterId` 数据链路。`ClusterId` 是 `PodInfo` protobuf 消息的第 7 号字段；填充发生在**追踪器服务端**：kube-ip-tracker 以 `kube-system` 命名空间的 UID 作为集群身份，调用 `api.NewPodInfo(pod, nsLabels, nodeLabels, clusterID)` 将其写入每个 Pod 的元数据，再随 IP 一起 Upsert 进分布式缓存。代理端则通过 ipcache 客户端（etcd watch 协议）同步这些带 `ClusterId` 的 `PodInfo`，并直接实现 `api.PodInfoProvider` 接口供引擎查询。插件自身不需要任何网络调用——归属信息已经随包评估的输入（`srcPod`/`dstPod`）送达。

```mermaid
sequenceDiagram
    participant Tracker as kube-ip-tracker<br/>(源集群 A)
    participant Cache as 分布式 ipcache<br/>(etcd 协议)
    participant Agent as iptracker 代理<br/>(目标集群 B 节点)
    participant Plugin as IPTrackerNetworkPolicy
    participant Engine as PolicyEngine

    Note over Tracker: clusterID = kube-system UID
    Tracker->>Tracker: NewPodInfo(pod, ns, node, clusterID_A)
    Tracker->>Cache: Upsert(podIP, PodInfo{cluster_id: A})
    Cache-->>Agent: watch 同步 PodInfo 到本地 LRU/Bolt 存储
    Engine->>Agent: GetPodInfoByIP(包 IP)
    Agent-->>Engine: PodInfo（含 ClusterId=A）
    Engine->>Plugin: EvaluateIngress(packet, srcPod, dstPod)
    Plugin->>Plugin: 守卫① pod.Node.Name == 本节点名?
    Plugin->>Plugin: 守卫② pod.ClusterId == 本集群 clusterID?
    alt 守卫通过
        Plugin->>Plugin: EvaluatePolicyDirection → Accept/Deny
    else 守卫拦截（非本节点或外集群 Pod）
        Plugin-->>Engine: VerdictNext（交还流水线）
    end
```

Sources: [kubenetworkpolicies.proto](pkg/api/kubenetworkpolicies.proto#L52-L53) [helper.go](pkg/api/helper.go#L34-L75) [main.go](cmd/kube-ip-tracker/standard/main.go#L163-L168) [main.go](cmd/kube-ip-tracker/standard/main.go#L205-L213) [main.go](cmd/kube-network-policies/iptracker/main.go#L152-L156) [ipcache.go](pkg/ipcache/ipcache.go#L24-L31)

代理端的 `clusterID` 同样取自 `kube-system` UID，但与追踪器不同，它是通过实时 API 调用（而非 informer）获取的，因为插件构造必须发生在 informer 启动之前。这个"双端同源"的约定——**集群身份统一锚定在 kube-system 命名空间 UID 上**——是整个多集群归因方案能够成立的隐式协议，编写自定义插件时若需要集群级判别，应当沿用这一锚点而非发明新的身份标识。

Sources: [main.go](cmd/kube-network-policies/iptracker/main.go#L152-L156)

## 与数据面的协同契约：divertAll 与同步回调的广播机制

`ManagedIPs` 的实现只有一行：`return nil, true, nil`。这个看似偷懒的返回实则是深思熟虑的架构决策——`divertAll=true` 声明"本插件需要评估所有流量，请放弃 IP 集合按需捕获优化，将全部新建连接送入 NFQUEUE"。原因在于 ipcache 是**远端集群状态**：任何 IP 都可能属于被策略选中的跨集群 Pod，本地无法预知哪些 IP 需要捕获，因此只能全量捕获。流水线的聚合逻辑 `GetManagedIPs` 保证只要**任意一个**评估器返回 `divertAll=true`，整个系统就退化为全量捕获模式。这是编写插件时的关键权衡点：若你的策略只影响可枚举的本地 IP 集合，应返回精确列表以换取数据面性能；若策略语义依赖无法预枚举的外部状态（如远端 IP 缓存、全集群基线策略），`divertAll` 是唯一的正确答案。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L72-L75) [engine.go](pkg/networkpolicy/engine.go#L161-L184)

同步回调的传播路径同样值得理解：数据面控制器构造时创建一个 `syncCallback`（触发 nftables 同步 runner，严格模式下还触发 conntrack 防火墙执行器 runner），通过 `PolicyEngine.SetDataplaneSyncCallbacks` **广播**给所有评估器；iptracker 插件将其存下，并在 NetworkPolicy informer 的增删改事件中触发。于是形成闭环：策略对象变化 → 插件感知 → 调用回调 → 数据面重同步 nftables/conntrack 规则。`Ready()` 的聚合逻辑类似——引擎要求所有评估器就绪才放行数据面启动，iptracker 将就绪绑定在 informer 缓存同步上，确保冷启动期间不会基于不完整的策略列表做判决。

Sources: [controller.go](pkg/dataplane/controller.go#L154-L161) [engine.go](pkg/networkpolicy/engine.go#L143-L159)

## 三套插件实现的模式对比

仓库中三个 `plugins/` 目录的实现在同一契约上呈现三种典型形态，对比它们的差异可以精确定位你自己的插件应当继承哪种骨架：

| 维度 | StandardNetworkPolicy（引擎内置） | ClusterNetworkPolicy（npa-v1beta1 插件） | IPTrackerNetworkPolicy（iptracker 插件） |
|---|---|---|---|
| 策略来源 | 本集群 NetworkPolicy informer | ClusterNetworkPolicy CRD informer（network-policy-api） | 本集群 informer + **远端 ipcache** |
| 归属筛选 | 命名空间 + podSelector | Tier 过滤 + 命名空间/Pod 双层选择器 | 节点守卫 + **ClusterId 守卫** |
| 判决核心 | `EvaluatePolicyDirection` 复用 | 自研 `evaluateClusterIngress/Egress`（规则带动作） | `EvaluatePolicyDirection` 复用 |
| `ManagedIPs` | 本地被选中 Pod 的 IP 精确列表 | `nil, true`（全量捕获） | `nil, true`（全量捕获） |
| 同步回调 | 触发数据面重同步 | **No-op**（策略变更不直接影响捕获范围） | 触发数据面重同步 |
| `Name()` | 固定字符串 | Tier 动态拼接（区分 Admin/Baseline 实例） | 固定字符串 |
| 典型适用场景 | 标准 K8s 策略 | 集群级分层策略 | 跨集群 Pod 归因执行 |

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L185-L243) [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L26-L96) [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L55-L139)

对比揭示出一个精妙细节：npa 插件支持**同一结构的多次实例化**——通过 `NewClusterNetworkPolicy(tier, ...)` 以 Admin 和 Baseline 两个 Tier 各创建一个实例并注入同一个流水线数组，`Name()` 返回 `"ClusterNetworkPolicy" + tier` 以便判决日志区分来源。如果你的自定义插件需要以不同配置多次注册（例如多个策略域），这是可借鉴的参数化实例模式。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L38-L50)

另一个启示是同步回调的取舍得当：ClusterNetworkPolicy 的策略变化不改变"哪些流量需要被捕获"（始终全量），故回调为 no-op 是正确实现而非偷懒；而 ManagedIPs 返回精确列表的评估器**必须**实现回调，否则 IP 集合会与策略状态脱节。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L56-L65)

## 动手实践：编写自定义插件的七步范式

基于以上解剖，编写一个自定义插件的完整流程如下。整个过程是**编译期集成**——插件与主程序在同一 Go 模块中编译为单一二进制，这也是 `plugins/README.md` 中 "compile-time plugins" 的含义：没有动态加载，集成成本就是一个 import 与一行注册代码。

```mermaid
flowchart TD
    S1["① 创建 plugins/&lt;your-plugin&gt;/ 包"] --> S2["② 定义结构体 + 编译期断言<br/>var _ api.PolicyEvaluator = &YourPlugin{}"]
    S2 --> S3["③ 构造函数注入 informer/lister<br/>注册事件处理器 → syncCallback"]
    S3 --> S4["④ 实现判决方法<br/>筛选适用性 → 无则 VerdictNext → 有则委托/自研"]
    S4 --> S5["⑤ 实现数据面契约<br/>ManagedIPs 精确列表或 divertAll<br/>SetDataplaneSyncCallback 保存回调"]
    S5 --> S6["⑥ 新建 cmd 变体 main.go<br/>组装 PodInfoProvider + evaluators 数组"]
    S6 --> S7["⑦ Makefile 添加构建/镜像目标<br/>编写 e2e 测试验证"]
```

各步骤的落地要点与仓库内可参照的位置如下表：

| 步骤 | 关键动作 | 参照实现 | 常见陷阱 |
|---|---|---|---|
| ① 建包 | 独立包，import 主模块 `pkg/api` | `plugins/iptracker/` | 不要 import `pkg/dataplane`（应保持插件无数据面依赖） |
| ② 断言 | `var _ api.PolicyEvaluator = &X{}` | iptracker L29-30 | 缺失断言导致漏实现方法只在运行时暴露 |
| ③ 注入 | 接收 informer，提取 Lister + HasSynced，`syncCallback` 初始化为空函数 | iptracker L33-53 | 忘记注册事件处理器导致策略变更后 nftables 规则过期 |
| ④ 判决 | 空归属/无策略 → `VerdictNext`；命中 → 委托 `EvaluatePolicyDirection` 或自研 | iptracker L78-106 | 对不相关的流量返回 Accept/Deny，破坏流水线让路语义 |
| ⑤ 数据面契约 | 状态可枚举 → 返回 IP 列表；依赖外部状态 → `divertAll=true` | iptracker L72-75 | 返回了不精确列表却未实现同步回调 |
| ⑥ 组装 | `evaluators = append(evaluators, NewYourPlugin(...))`，顺序即优先级 | iptracker main.go L198-206 | 忽略 Logging 评估器应置于数组首位（verbose 模式） |
| ⑦ 构建与验证 | Makefile 目标 + Dockerfile 构建参数 + BATS 套件 | Makefile L31-33, L77-80 | 镜像 tag 与安装清单不一致 |

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L29-L106) [main.go](cmd/kube-network-policies/iptracker/main.go#L195-L210) [Makefile](Makefile#L31-L33)

第⑥步的组装代码值得完整理解，因为它揭示了二进制变体的本质。iptracker 变体的 `main.go` 完成 four 件事：以 `kube-system` UID 确定集群身份；构建 ipcache 存储链（bbolt 持久层 → LRU 热层 → etcd watch 客户端，客户端因嵌入 `Store` 接口而直接满足 `PodInfoProvider`），可选地叠加 NRI 解析器作为回退来源；将 `NewIPTrackerNetworkPolicy(clusterID, nodeName, networkPolicyInformer)` 追加进评估器数组；最后把 `networkpolicy.NewPolicyEngine(podInfoProvider, evaluators)` 交给共享的 `cmd.Start` 完成数据面接线。**你的自定义插件要成为独立变体，本质上就是复制这个组装骨架并替换第③⑥两步的评估器构造**。注意 `informersFactory.Start(ctx.Done())` 必须在评估器构造之后调用——informer 的事件处理器注册先行，启动随后。

Sources: [main.go](cmd/kube-network-policies/iptracker/main.go#L158-L210) [client.go](pkg/ipcache/client.go#L44-L58)

第⑦步的验证遵循仓库既有的 e2e 模式：BATS 套件在 setup_file 中构建 iptracker 与 kube-ip-tracker 双镜像、加载进 KIND 集群、应用 `install-iptracker.yaml` 并等待 Pod 就绪，随后以真实的 NetworkPolicy 对象验证行为（如 default-deny 下的探针存活问题）。自定义插件应复制此结构，建立 `tests/e2e_<your-plugin>.bats` 与对应的安装清单。工程构建侧，`make image-build-iptracker` 展示了通过 `--build-arg TARGET_BUILD` 让单个 Dockerfile 按变体产出镜像的模式。

Sources: [e2e_iptracker.bats](tests/e2e_iptracker.bats#L3-L23) [Makefile](Makefile#L77-L80)

## 范式背后的两条设计公理

回望整个扩展范式，可以提炼出两条支撑性公理。其一是**判决与捕获解耦**：插件用 `Evaluate*` 表达语义层面的"该不该放行"，用 `ManagedIPs` 表达机制层面的"哪些流量值得送来评估"，两者由引擎与数据面分别消费——这让策略逻辑完全不必感知 nftables 细节。其二是**元数据先于判决**：插件永远基于引擎解析好的 `PodInfo` 工作，IP 到 Pod（乃至到集群）的归因由 PodInfoProvider 层解决，iptracker 范式的贡献在于证明了这一层可以携带任意自定义字段（如 `ClusterId`）而不需要改动判决接口。遵守这两条公理，你的插件就能与标准策略、AdminNetworkPolicy、基线策略在同一个流水线中按序共存。

Sources: [interfaces.go](pkg/api/interfaces.go#L56-L89) [engine.go](pkg/networkpolicy/engine.go#L50-L63)

若要继续深入相邻主题，建议按以下路线阅读：先回到契约源头 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue) 补齐 Verdict 的边界语义，再通过 [多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi) 理解变体组装的全景，深入了解本文引用的远端状态层则参见 [kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)；完成插件后如何量化验证，可衔接 [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao)。