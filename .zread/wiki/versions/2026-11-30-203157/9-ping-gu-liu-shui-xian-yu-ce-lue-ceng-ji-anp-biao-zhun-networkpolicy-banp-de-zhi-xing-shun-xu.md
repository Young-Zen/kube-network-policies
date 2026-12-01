本页解释 kube-network-policies 如何将多类策略资源编排为一条确定性的评估流水线。核心结论只有一句话：**`PolicyEngine` 按数组顺序串联评估器，数组顺序即策略层级**——AdminNetworkPolicy（ANP）最先、标准 NetworkPolicy 居中、BaselineAdminNetworkPolicy（BANP）殿后。理解了这一点，本文剩余内容（Verdict 传递语义、Tier 过滤、层内优先级排序、数据面捕获范围）都是这句话的自然推论。

## PolicyEngine：固定顺序的评估流水线

`PolicyEngine` 是流水线的编排中枢，其结构极简：一个 `PodInfoProvider` 加一个 `evaluators []api.PolicyEvaluator` 切片，切片顺序在构造时固定下来，此后不再改变。这种"显式数组顺序"的设计有意放弃了动态优先级调度——层级由二进制装配代码决定，运行期无法被任何策略对象篡改，这是本文后面讨论的三层顺序能够成立的结构性前提。

每个数据包的处理分两步：`EvaluatePacket` 先通过 `podInfoProvider` 对源、目的 IP 各做**一次** Pod 归属解析（跨评估器共享结果，既保证一致性也省去重复查询），然后先跑 Egress 管线、再跑 Ingress 管线。任何一个方向返回 `VerdictDeny` 都立即终止整个包的评估并拒绝；两个方向都未被拒绝则接受。

```mermaid
flowchart TD
    A["数据包进入 NFQUEUE"] --> B["PodInfoProvider 解析 srcPod / dstPod<br/>（每包仅一次，全管线共享）"]
    B --> C["runEgressPipeline<br/>按数组顺序遍历评估器"]
    C --> D{"verdict？"}
    D -- deny --> X["拒绝，结束"]
    D -- next --> E["下一个评估器"]
    E --> D
    D -- accept --> F{"dstPod / dstPort<br/>入向评估"}
    F --> G["runIngressPipeline<br/>按数组顺序遍历评估器"]
    G --> H{"verdict？"}
    H -- deny --> X
    H -- next --> I["下一个评估器"]
    I --> H
    H -- accept --> Y["接受，回注内核"]
    F -- "两个方向均无人表态" --> Z["默认接受"]
```

管线的遍历逻辑值得逐字阅读：对每个评估器调用 `EvaluateEgress`/`EvaluateIngress`，若返回 `VerdictNext` 则继续下一个；`Accept` 或 `Deny` 视为**最终判决**并短路返回，同时记录产生判决的评估器名字（供判决日志归因）。若所有评估器都返回 `VerdictNext`，管线默认返回 `VerdictAccept`——这个默认值正是三层模型得以工作的安全阀，后面会看到每一层如何利用它"表态"或"沉默"。评估器返回错误时按 `VerdictDeny` 处理并中止，这是典型的 fail-closed 取向。

Sources: [engine.go](pkg/networkpolicy/engine.go#L25-L41), [engine.go](pkg/networkpolicy/engine.go#L49-L92), [engine.go](pkg/networkpolicy/engine.go#L109-L141)

## Verdict 三元语义：层级协作的"契约货币"

三层策略能共存于一条流水线，靠的是三个值的严格契约。`api` 包定义的 `Verdict` 枚举只有三个成员，`String()` 方法将其输出为小写单词 `accept`/`deny`/`next`——判决日志与 Prometheus 指标中看到的就是这三个词。

| Verdict | 含义 | 对管线的效应 |
|---------|------|-------------|
| `VerdictAccept` | 本层明确放行 | **最终判决**，短路后续评估器 |
| `VerdictDeny` | 本层明确拒绝 | **最终判决**，短路后续评估器 |
| `VerdictNext` | 本层不表态 | 交棒给流水线中的下一个评估器 |

注意一个容易被忽视的细节：`Accept` 同样是终局判决。ANP 层的 `Accept` 会直接放行数据包，**跳过**后面的标准 NetworkPolicy 与 BANP——这正是 AdminNetworkPolicy API "高优先层 Accept 可以豁免低层约束"语义的实现方式；相反，`Deny` 在任何层出现都无条件拒绝。三层之间的权力不对称（高层的 allow 能压制低层的 deny 语义吗？不能——但高层的 accept 能短路低层的默认拒绝）完全由这条短路规则推导出来。

Sources: [interfaces.go](pkg/api/interfaces.go#L30-L54), [interfaces.go](pkg/api/interfaces.go#L56-L89)

## 三层层级的装配：顺序即优先级

层级顺序不是配置出来的，而是编译出来的。以实现完整三层的 `npa-v1beta1` 二进制变体为例，`main.go` 中的装配代码与执行顺序严格一致：

```go
// Create the evaluators for the Pipeline to process the packets
// and take a network policy action. The evaluators are processed
// by the order in the array.
evaluators := []api.PolicyEvaluator{}

// 0. 日志评估器（仅 klog -v=4 时注入，恒返回 next）
if klog.V(4).Enabled() {
    evaluators = append(evaluators, networkpolicy.NewLoggingPolicy())
}

// 1. AdminNetworkPolicy：ClusterNetworkPolicy(AdminTier)
evaluators = append(evaluators, pluginsnpav1beta1.NewClusterNetworkPolicy(
    npav1beta1.AdminTier, cnpInformer, domainResolver, nodeInformer.Lister()))

// 2. 标准 NetworkPolicy（源码注释明言其位置约束）
// "Standard Network Policy goes after AdminNetworkPolicy
//  and before BaselineAdminNetworkPolicy"
evaluators = append(evaluators, networkpolicy.NewStandardNetworkPolicy(...))

// 3. BaselineAdminNetworkPolicy：ClusterNetworkPolicy(BaselineTier)
evaluators = append(evaluators, pluginsnpav1beta1.NewClusterNetworkPolicy(
    npav1beta1.BaselineTier, cnpInformer, domainResolver, nodeInformer.Lister()))
```

ANP 与 BANP 在 API 上是**同一个 CRD**（`ClusterNetworkPolicy`），差别只在 `Spec.Tier` 字段，因此这里通过给同一个构造函数传入不同的 Tier 常量创建两个独立评估器实例。`AdminTier` 与 `BaselineTier` 常量来自上游 `sigs.k8s.io/network-policy-api`（本项目依赖 v0.3.1）。此外 ANP 评估器依赖 `DomainResolver`（DNS 域名缓存）支持 FQDN 匹配，故装配前会先启动一个 DomainCache goroutine——这也解释了为什么 npa 变体的 NFQUEUE 队列编号默认被 +1 占用。

评估器组合因二进制变体而异，这直接决定了各变体执行哪些层级：

| 二进制变体 | 流水线组成（按执行顺序） |
|-----------|------------------------|
| `standard` | LoggingPolicy（可选）→ 标准 NetworkPolicy |
| `npa-v1beta1` | LoggingPolicy（可选）→ CNP(AdminTier) → 标准 NP → CNP(BaselineTier) |
| `npa-v1alpha2` | LoggingPolicy（可选）→ CNP(AdminTier) → 标准 NP → CNP(BaselineTier) |
| `iptracker` | LoggingPolicy（可选）→ IPTrackerNetworkPolicy |

`LoggingPolicy` 被刻意放在第一位：它记录数据包详情后**永远**返回 `VerdictNext`，只提供 -v=4 级别的逐包追踪可见性，绝不影响判决。`standard` 变体则只含标准 NP 一层——它根本不知道集群策略 API 的存在，这正是"可嵌入库式设计"的体现。

Sources: [main.go](cmd/kube-network-policies/npa-v1beta1/main.go#L173-L221), [main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L173-L221), [main.go](cmd/kube-network-policies/standard/main.go#L159-L180), [main.go](cmd/kube-network-policies/iptracker/main.go#L195-L210), [logging.go](pkg/networkpolicy/logging.go#L14-L53), [go.mod](go.mod#L30)

## 同一 CRD、两个实例：ClusterNetworkPolicy 评估器的 Tier 过滤

两个 `ClusterNetworkPolicy` 评估器实例共享同一个 CNP informer 缓存，各自只对"自己那一层"负责。匹配流程分三步：

1. **Tier 过滤**：`policy.Spec.Tier != c.tier` 的策略直接跳过——AdminTier 实例看不到 Baseline 层的策略，反之亦然；
2. **Subject 匹配**：用 `Spec.Subject` 的 `Namespaces` 命名空间选择器或 `Pods`（NamespaceSelector + PodSelector 组合）匹配当前 Pod 的命名空间标签与 Pod 标签；
3. **排序**：命中策略按 `Spec.Priority` 升序排列，同优先级再按名称字典序，保证判决确定可复现。

无策略命中或 Pod 信息为 nil 时返回 `VerdictNext`，将决定权交给下一层。

```mermaid
flowchart LR
    subgraph 缓存层 ["同一个 CNP Informer 缓存"]
        S["全部 ClusterNetworkPolicy 对象<br/>（含 Admin 层与 Baseline 层）"]
    end
    S --> F1["实例 A：过滤 Spec.Tier == AdminTier<br/>按 Priority + Name 排序"]
    S --> F2["实例 B：过滤 Spec.Tier == BaselineTier<br/>按 Priority + Name 排序"]
    F1 --> E1["EvaluateEgress / EvaluateIngress"]
    F2 --> E2["EvaluateEgress / EvaluateIngress"]
    E1 -- "accept/deny = 终局<br/>pass = next" --> PIPE["PolicyEngine 流水线"]
    E2 -- 同一契约 --> PIPE
```

规则评估按"策略 → 规则 → Peer"嵌套遍历，第一个匹配的 Peer 即返回该规则的 Action。Egress Peer 支持 `Namespaces`、`Pods`、`Nodes`（通过 Node Lister 比对节点 InternalIP/ExternalIP）、`Networks`（CIDR）与 `DomainNames`（经 DNS 域名缓存查询，且区分已建立连接对过期 TTL 的豁免）；Ingress Peer 支持 `Namespaces` 与 `Pods`。规则还可通过 `Protocols` 先做 TCP/UDP/SCTP 与端口（含命名端口）预筛。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L26-L50), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L61-L96), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L98-L140), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L142-L243), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L274-L305)

## Pass 的降级语义：层级间委托的完成方式

`actionToVerdict` 是集群策略动作与管线契约之间的翻译层，也是理解层级协作的关键代码：

| CNP 规则 Action | 翻译结果 | 层级语义 |
|-----------------|---------|---------|
| `Accept` | `VerdictAccept` | 本层放行，短路后续所有层 |
| `Deny` | `VerdictDeny` | 无条件拒绝 |
| `Pass` | `VerdictNext` | **本层弃权，委托下一层** |
| 无规则匹配 | `Pass`（隐式默认） | 同上 |

这实现了 AdminNetworkPolicy 规范中 Pass 动作的精确语义：Admin 层策略对某条流量返回 Pass，数据包带着 `VerdictNext` 落到流水线的下一位——标准 NetworkPolicy 评估器；若标准层也不适用，继续落到 BANP 层。**层级委托不需要任何显式的"delegation"机制，`VerdictNext` 沿数组下移本身就是委托**。Admin 层无人命中时的隐式默认是 Pass 而非 Deny，这保证了"没有 ANP 的集群行为不受影响"的向后兼容。值得注意，Ingress 评估在 `srcPod == nil`（外部来源流量）时直接返回 Pass——集群策略的 Ingress Peer 当前只能表达集群内来源。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L208-L243), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L307-L320)

## 标准 NetworkPolicy：夹在两层之间的隔离判定

标准 NetworkPolicy 评估器的判决逻辑与集群策略截然不同——它实现的是 Kubernetes 网络策略的**隔离模型**而非规则优先级模型。以 Ingress 为例：`getNetworkPoliciesForPod` 取出选中目的 Pod 的全部策略；若**没有任何策略**选中该 Pod，返回 `VerdictNext`（该 Pod 未被隔离，放行权交给后续层）；若有策略选中，则必须在策略的 Ingress 规则中找到至少一条允许规则，否则 `VerdictDeny`——多条策略允许规则叠加（additive）的标准语义在 `EvaluatePolicyDirection` 中完成。Egress 对称地对源 Pod 做同样的判定。

这个评估器在三层模型中的独特之处：它没有"Pass 某条规则"的概念——要么整层不适用，要么直接给出该 Pod 的最终隔离判决。于是三层协作的完整行为浮出水面：**ANP 层的 Accept/Deny 是越权终局，ANP 的 Pass 把 Pod 交给标准层做隔离判定，Pod 未被任何标准策略选中时再由 BANP 层兜底**。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L185-L213), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L215-L230)

## 数据面协同：divertAll 与捕获范围的层级差异

流水线不仅决定判决顺序，还通过 `ManagedIPs` 接口反向决定**哪些流量会被送进这条流水线**。数据面控制器聚合所有评估器的 `ManagedIPs` 结果构建 nftables 集合，且任何一个评估器声明 `divertAll = true` 时系统整体必须捕获全部流量。

| 评估器 | ManagedIPs 返回 | 对数据面的含义 |
|--------|----------------|---------------|
| `LoggingPolicy` | `nil, false` | 不影响捕获范围 |
| `ClusterNetworkPolicy`（两个 Tier 实例相同） | `nil, true`（**divertAll**） | BANP 的 Subject 可匹配任意 Pod，无法预知 IP 范围，故**全量流量进用户态** |
| `StandardNetworkPolicy` | 被任一策略选中的**本地 Pod IP** 集合，`false` | 仅选中 Pod 的新建流量被捕获 |

因此运行 `npa-v1beta1` 变体时，由于 CNP 评估器恒定返回 `divertAll = true`，节点上所有新建连接都会经 NFQUEUE 进入用户态评估——这与 `standard` 变体"只捕获被策略选中的 Pod IP"的按需优化模式形成鲜明对比，是两种变体之间最本质的运维差异。此机制与 nftables IP 集合优化的细节在本库的另一页展开。

Sources: [engine.go](pkg/networkpolicy/engine.go#L161-L184), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L61-L65), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L139-L160)

## 测试验证：顺序契约与层内优先级

流水线的两个核心不变量都有专门的测试守护。`TestPolicyEngine_EvaluatorSorting` 以乱序数组 `{e2, e3, e1}` 构造引擎，断言调用顺序与数组顺序完全一致——证明引擎不做任何隐式排序，**层级完全由装配者负责**，这让 main.go 中的注释成为唯一且权威的顺序声明。

`Test_ClusterNetworkPolicy_Evaluation` 则在同一 informer 中放入优先级 50 与 100 的两条 Admin 层策略，断言 50 的 Allow 压制 100 的 Deny（`wantAdmin: VerdictAccept`），同时断言同一策略集对 Baseline 层实例产生 `VerdictNext`——同一段缓存、两个 Tier 过滤器的行为在同一测试中被同时验证。该表还覆盖了"无策略命中 → 双层均 Next"与 Baseline 层 Deny 优先等边界。

Sources: [engine_test.go](pkg/networkpolicy/engine_test.go#L189-L230), [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L127-L313)

## 小结与延伸阅读

整条评估流水线的认知模型可以压缩为一个三元组：**数组顺序定义层级，VerdictNext 定义委托，短路定义越权**。ANP 以低数字优先级进行层内仲裁，其 Pass/Accept/Deny 分别对应"交给标准层"、"豁免全部低层"、"无条件拒绝"；标准 NetworkPolicy 以隔离模型做中间仲裁；BANP 作为兜底层，其判决同样遵循 Pass 委托语义，只是身后已无人可委托，Pass 即接受。

想在以下方向继续深入，目录中有对应页面：

- 理解 `PolicyEvaluator` 接口全貌与 Verdict 契约的插件视角：[PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)
- 标准 NP 隔离判定的标签选择器细节：[标准 NetworkPolicy 评估器实现：标签选择器与 Peer 匹配逻辑](10-biao-zhun-networkpolicy-ping-gu-qi-shi-xian-biao-qian-xuan-ze-qi-yu-peer-pi-pei-luo-ji)
- CNP 评估器 Subject/Peer 匹配与 Tier 语义的完整拆解：[ClusterNetworkPolicy 评估器：Admin/Baseline 两级集群策略与 Tier 语义](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)
- 各二进制变体的组装差异全景：[多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)
- divertAll 背后的 nftables 规则同步机制：[nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)