本文深入剖析 `StandardNetworkPolicy` 评估器的内部实现——它是标准 Kubernetes NetworkPolicy API 的用户态求值器。文档聚焦四个核心问题：策略如何通过 `podSelector` 圈定被保护对象、方向级默认拒绝与策略叠加如何合成判决、规则内 Peer 的三种匹配维度（ipBlock、Pod 选择器、命名空间选择器）如何组合求值，以及错误路径的容错取向。接口契约本身（accept/deny/next 语义）与多评估器流水线的编排顺序不在本文展开，请分别参阅 [PolicyEvaluator 接口与 Verdict 语义](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue) 与 [评估流水线与策略层级](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)。

## 评估器的结构契约与引擎集成

`StandardNetworkPolicy` 是纯缓存驱动的无状态评估器：它持有 NetworkPolicy、Pod、Namespace 三类 Lister 及对应的 Informer 同步标记，外加节点名与数据面同步回调。结构体定义之后紧跟一行编译期断言 `var _ api.PolicyEvaluator = &StandardNetworkPolicy{}`，用类型系统固化插件契约——这是该代码库所有评估器遵循的一致模式。

```mermaid
flowchart LR
    subgraph Engine["PolicyEngine（编排层）"]
        EP["EvaluatePacket<br/>每包一次 IP→PodInfo 解析"]
    end
    subgraph Evaluator["StandardNetworkPolicy"]
        EI["EvaluateIngress<br/>以 dstPod 为策略主体"]
        EE["EvaluateEgress<br/>以 srcPod 为策略主体"]
        GP["getNetworkPoliciesForPod"]
        ED["EvaluatePolicyDirection"]
        ER["evaluateIngress / evaluateEgress"]
    end
    subgraph Cache["Informer 本地缓存"]
        NPL["NetworkPolicyLister"]
        PL["PodLister"]
        NL["NamespaceLister"]
    end
    EP -->|Verdict 序列推进| EI & EE
    EI & EE --> GP --> ED --> ER
    GP --> NPL
    ER --> PL & NL
```

引擎侧与评估器的集成边界非常窄。`EvaluatePacket` 对每个数据包只调用一次 `PodInfoProvider.GetPodInfoByIP` 解析出 `srcPod`/`dstPod`，随后按评估器序列调用：`VerdictNext` 表示"本评估器不发表意见、交给下一个"，`VerdictAccept`/`VerdictDeny` 为终审；若所有评估器都返回 `Next`，流水线默认放行。对于标准评估器，"Next" 的触发条件精确对应一个场景：目标 Pod（Ingress）或源 Pod（Egress）没有任何策略选中——此时流量归其他评估器或默认放行管辖区。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L26-L41), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L185-L213), [engine.go](pkg/networkpolicy/engine.go#L49-L63), [engine.go](pkg/networkpolicy/engine.go#L109-L141), [interfaces.go](pkg/api/interfaces.go#L56-L89)

## 评估输入数据模型：PodInfo

选择器与端口匹配的全部输入收敛在一个 protobuf 消息上：`PodInfo` 携带 Pod 标签（`labels`）、容器端口声明（`container_ports`）、内嵌 `Namespace`（名称 + 命名空间标签）与节点信息。这三个字段与策略匹配是严格的一一对应关系：Pod 标签供 `podSelector` 求值、命名空间标签供 `namespaceSelector` 求值、容器端口声明供命名端口规则求值。采用 protobuf 而非直接传递 `v1.Pod` 对象，是为了让评估逻辑可以脱离 client-go 依赖复用（例如 iptracker 变体从跨集群后端构造 PodInfo）。

`NewPodInfo` 辅助函数负责从完整的 Kubernetes 对象组装该结构：展开 `pod.Status.PodIPs`、扁平化所有容器的 `ContainerPort` 声明、并接受外部传入的命名空间/节点标签映射。值得注意的边界是 `PodInfo == nil` 的语义：引擎解析不到源或目的地 IP 对应的 Pod 时传入 nil，评估器将其解释为**外部流量**——这是理解 Peer 匹配行为的关键前提，后文多处逻辑都以此分支为锚点。

Sources: [kubenetworkpolicies.proto](pkg/api/kubenetworkpolicies.proto#L42-L58), [helper.go](pkg/api/helper.go#L34-L75), [interfaces.go](pkg/api/interfaces.go#L11-L14)

## 策略归属判定：podSelector 圈定被保护对象

评估的第一步是回答"哪些策略管这个 Pod"。`getNetworkPoliciesForPod` 以 Pod 的命名空间为作用域列出全部 NetworkPolicy（NetworkPolicy 是命名空间隔离资源，跨命名空间选择在本 API 中不存在），然后逐个将 `policy.Spec.PodSelector` 转化为 `labels.Selector` 与 Pod 标签求值。空 `podSelector`（`{}`）匹配命名空间内所有 Pod，这是默认拒绝策略的惯用写法；代码注释完整转录了 API 规范中"多策略叠加生效"的语义。

与之对称的还有一个反向查询 `getLocalPodsForNetworkPolicy`：给定策略，找出本节点上被它选中的 Pod。它与正向查询共享同一段 `podSelector` 求值逻辑，但额外施加两个过滤条件——`pod.Spec.NodeName == s.nodeName`（只关心本节点）和 `!pod.Spec.HostNetwork`（排除宿主机网络 Pod）。这个函数服务于两条路径：`ManagedIPs` 收集数据面需要捕获的 IP 集合，以及 Informer 事件处理器判断一次 Pod/策略变更是否值得触发数据面重同步。

标准评估器的 `ManagedIPs` 返回值恒为 `divertAll = false`，注释明确写出理由："Standard K8s NetworkPolicy never requires diverting all traffic"——因为标准策略总是以 Pod IP 为管辖边界，数据面可以用 IP 集合做精确捕获，无需把节点全部流量送入 nfqueue。这一优化设计的完整机制见 [nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L140-L160), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L162-L183), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L215-L243), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L63-L117)

## 方向评估的叠加语义：默认拒绝与允许合并

`EvaluatePolicyDirection` 是判决合成的核心，它实现的是 Kubernetes NetworkPolicy 的**叠加式默认拒绝**模型：只要存在任何一条选中该 Pod 且声明了当前方向的策略，`verdict` 立即翻转为 `false`（默认拒绝基线）；随后遍历所有策略的所有规则，任何一条规则命中即**立即返回 true**（放行）——跨策略的规则是 OR 关系。若遍历完毕无一命中，维持默认拒绝。

这个函数有一个容易误读的参数命名陷阱：`srcPod`/`dstPod` 是从**策略主体**视角命名的，而非数据包视角。Ingress 方向传入的策略主体是数据包的目的地，Egress 方向则是数据包的源。精确映射如下表：

| 函数参数 | Ingress 调用（L194） | Egress 调用（L209） | 实际语义 |
|---|---|---|---|
| `srcPod`（策略主体） | `dstPod`（数据包目的地） | `srcPod`（数据包源） | 被 podSelector 选中的 Pod |
| `srcPort` | `p.DstPort` | `p.SrcPort` | 策略主体侧端口（仅用于日志输出） |
| `dstPod`（对端） | `srcPod`（数据包源） | `dstPod`（数据包目的地） | 通信对端 Peer |
| `dstIP`（对端 IP） | `p.SrcIP` | `p.DstIP` | ipBlock 求值对象 |
| `dstPort`（对端端口） | `p.SrcPort` | `p.DstPort` | 端口规则求值对象 |

规则列表的声明状态存在三层语义区分，这是实现中非常精细的一处：

| `Spec.Ingress`/`Spec.Egress` 状态 | 语义 | 代码路径 |
|---|---|---|
| `nil`（字段未声明） | **隔离**该方向：Pod 被默认拒绝，无任何规则参与放行 | `Spec.Egress == nil` / `Spec.Ingress == nil` 时 `continue`，仅贡献默认拒绝基线 |
| 空非 nil 列表（`ingress: []`） | **放行全部**：该策略的此方向无任何限制 | 进入 `evaluateIngress`/`evaluateEgress` 后 `len == 0` 返回 true |
| 含具体规则 | 逐条 OR 求值 | 规则循环 |

注意 Go 中 `nil` 切片与非 nil 空切片的区分在此有实际 API 含义：YAML 中省略 `ingress` 字段产生 nil，显式写 `ingress: []` 产生空非 nil 列表，两者在本实现中走向完全相反的判决。这正是测试用例 "allow all override deny ingress" 验证的场景：一条 default-deny 策略加一条空规则列表的 allow-all 策略，叠加结果为放行。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L245-L315), [networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L279-L291)

## 规则内 Peer 匹配：ipBlock、选择器与端口的判定维度

`evaluateIngress` 与 `evaluateEgress` 是互为镜像的规则求值器（两个函数刻意不合并，因为 K8s API 中 From/To 的注释语义虽有对称性但结构独立）。每条规则的求值是**三级门控**：先过端口门，`From`/`To` 列表为空则放行全部对端，否则逐个 Peer 求值，任一 Peer 命中即返回 true；全部规则与 Peer 均未命中则返回 false。

Peer 的三种类型在循环内按固定顺序判定：

| Peer 类型 | 求值对象 | 求值逻辑 | 对外部流量（对端 PodInfo 为 nil） |
|---|---|---|---|
| `ipBlock` | 数据包对端 IP | CIDR 包含性检查 + `Except` 排除列表 | **参与匹配**（纯 IP 判定，与 Pod 无关） |
| `podSelector` 单独使用 | 对端 Pod 标签 | 标签匹配 + 必须位于策略自身命名空间 | 跳过，不匹配 |
| `namespaceSelector` 单独使用 | 对端 Pod 命名空间标签 | 命名空间标签匹配；空选择器 = 全部命名空间 | 跳过，不匹配 |
| 两者组合 | 标签 + 命名空间标签 | AND 组合求值 | 跳过，不匹配 |

`ipBlock` 分支有一个值得高级读者注意的行为：它对**数据包 IP 做纯 CIDR 判定，不区分该 IP 是否属于集群内 Pod**。测试 "ip block override deny ingress" 明确验证了这一点——源 IP `192.168.1.11` 是测试夹具中真实 Pod（podA）的地址，仍按 CIDR `192.168.0.0/16` 成员资格放行。这意味着 ipBlock 是把 Pod IP 当作普通 IP 求值的，符合标准 API 语义但常被误解。

`evaluateIPBlocks` 的实现是经典的"包含且未被排除"两段式：先检查 `CIDR.Contains(ip)`，再遍历 `Except` 列表确认不在任何排除网段内。两处 CIDR 解析失败的分支都返回 true，注释标注"this has been validated by the API"——即这条 fail-open 路径理论上不可达，属于防御性编程。

端口门 `evaluatePorts` 支持四种声明形式的判定，判定链为：端口列表为空 → 匹配所有端口；协议不匹配 → 跳过该项；`Port` 为 nil → 匹配所有端口；数值端口做精确相等比较；字符串端口走**命名端口解析**——遍历对端 Pod 的 `ContainerPorts` 声明，要求名称、端口号、协议三者同时相等；最后处理 `endPort` 区间语义，命中条件为 `Port < port ≤ EndPort`（`Port` 本身已由前面的相等分支覆盖，两段合并即闭区间）。

```mermaid
flowchart TD
    A["evaluatePorts(rules, pod, port, proto)"] --> B{"规则列表为空?"}
    B -->|是| R1["true：不限端口"]
    B -->|否| C{"某项协议匹配?"}
    C -->|全部不匹配| R2["false"]
    C -->|"某项 Port == nil"| R1
    C -->|"数值匹配 port"| R1
    C -->|"字符串端口在 pod.ContainerPorts 中<br/>名称+端口号+协议三者一致"| R1
    C -->|"endPort 区间: Port < port ≤ EndPort"| R1
    C -->|其余| R2
```

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L317-L380), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L382-L441), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L498-L523), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L525-L567), [networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L292-L319)

## evaluateSelectors：组合选择器语义剖析

`evaluateSelectors` 是 Peer 匹配中语义密度最高的函数，它用约 50 行顺序代码编码了 K8s Peer 选择器的全部四种组合语义。执行流如下：

```mermaid
flowchart TD
    A{"入参 pod 为 nil?（外部流量）"} -->|是| Z1["返回 false"]
    A -->|否| B{"peerPodSelector 存在?"}
    B -->|是| C["podSelector 与 pod.Labels 求值"]
    C -->|不匹配| Z2["返回 false"]
    C -->|匹配| D{"peerNSSelector 也存在?"}
    D -->|否| Z3["返回 pod 命名空间 == 策略命名空间<br/>（podSelector 单独使用 = 同命名空间约束）"]
    B -->|否| E{"peerNSSelector 存在?"}
    D -->|是| E
    E -->|否| Z7["防御性返回 true<br/>调用方保证双 nil 不会到达"]
    E -->|是| F{"选择器为空?<br/>MatchLabels 与 MatchExpressions 均无"}
    F -->|是| Z4["返回 true：选择全部命名空间"]
    F -->|否| G["nsSelector 与 pod.Namespace.Labels 求值"]
    G -->|匹配| Z5["返回 true"]
    G -->|不匹配| Z6["返回 false"]
```

四条语义分支逐条对应标准 API 规范：

- **podSelector 单独使用**：匹配"策略自身命名空间内"标签命中的 Pod——代码通过 `pod.Namespace.Name == policyNs` 的字符串相等比较实现命名空间约束，注释明确引用了 API 文档。
- **namespaceSelector 单独使用**：用命名空间标签求值，"存在但为空则选择所有命名空间"。空选择器用 `len(MatchLabels)+len(MatchExpressions) == 0` 显式短路，而非依赖选择器求值——因为 PodInfo 中命名空间标签可能为 nil map，显式检查保证了确定性。
- **两者组合**：求值逻辑是 AND 关系——先 Pod 标签命中（不命中直接 false 短路），再落穿到命名空间标签求值。测试 "multiport allow ingress ns and pod selector fail" 验证了反例：podD 与策略同命名空间但标签 `{c:d}` 不匹配 `{a:b}`，即使命名空间条件满足也判定失败。
- **nil PodInfo**：函数入口第一行即返回 false——外部 IP 永远不会被选择器 Peer 放行，这是选择器与 ipBlock 最本质的行为分界。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L443-L496), [networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L446-L473)

## 错误路径的容错取向：fail-open 与 fail-closed

标准评估器内部与同包共享辅助函数在标签选择器解析失败时表现出**相反的容错取向**，这一对比是理解代码库安全边界设计的重要素材：

| 位置 | 错误场景 | 失败行为 | 取向 |
|---|---|---|---|
| `evaluateSelectors`（podSelector 分支） | `LabelSelectorAsSelector` 解析失败 | 返回 true，日志 "Accepting packet" | **fail-open** |
| `evaluateSelectors`（namespaceSelector 分支） | 同上 | 返回 true，同上 | **fail-open** |
| `evaluateIPBlocks`（CIDR 与 Except） | `net.ParseCIDR` 失败 | 返回 true，注释标注 API 层已校验 | **fail-open**（理论上不可达） |
| `MatchesSelector`（包级共享辅助） | 同样的解析失败 | 返回 false，日志 error | **fail-closed** |

`MatchesSelector` 是 `networkpolicy` 包暴露给插件体系的选择器求值辅助（git grep 显示其消费方为 `plugins/npa-v1alpha2` 与 `plugins/npa-v1beta1` 两个 ClusterNetworkPolicy 评估器），它的 fail-closed 取向与集群级策略更严格的安全姿态一致。两个取向共存于同一包中并非矛盾，而是不同威胁模型下的刻意选择：标准 NetworkPolicy 的选择器在准入阶段已被 API 校验，运行期解析失败属于罕见异常态，fail-open 保证不因瞬时数据问题中断业务流量；插件体系的辅助函数则用于跨 Tier 的集群策略判定，宁拒勿放。二级集群策略的 Tier 语义详见 [ClusterNetworkPolicy 评估器](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L455-L459), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L482-L486), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L498-L523), [helpers.go](pkg/networkpolicy/helpers.go#L9-L17)

## 测试锚定的行为边界

`networkpolicy_test.go` 采用表驱动方式，通过 fake clientset 填充 Informer Store 构建集群快照，再走完整引擎路径验证判决。其中测试 harness 的 `getPodInfo` 闭包有一个精妙设计：只有当 Pod 的命名空间同时出现在命名空间夹具列表中，才会构建 PodInfo，否则返回 nil——这使得 podC（命名空间 "blocked" 未列入夹具）天然扮演"外部流量"角色，实证了 nil PodInfo 在选择器匹配中的短路行为。

| 测试场景 | 构造 | 期望 | 锚定的语义 |
|---|---|---|---|
| allow all override deny ingress | default-deny + `Ingress: []` | 放行 | 策略叠加 OR；空非 nil 列表 = 放行全部 |
| ip block override deny ingress | ipBlock 网段覆盖真实 Pod IP | 放行 | ipBlock 对 Pod IP 做纯 CIDR 判定 |
| ip block deny ingress | 源 IP 在网段外 | 拒绝 | CIDR + Except 排除语义 |
| multiport allow egress ns selector fail | 对端命名空间标签不可解析 | 拒绝 | nil PodInfo 视为外部，选择器不匹配 |
| multiport allow ingress ns and pod selector fail | 同命名空间、标签不同的 Pod | 拒绝 | podSelector + namespaceSelector 的 AND 语义 |
| allow egress on named port | `Port: "http"` | 放行 | 命名端口经 ContainerPorts 三元组解析 |
| deny egress on wrong named port | `Port: "https"` | 拒绝 | 命名端口名称必须精确匹配 |

除表驱动集成测试外，`TestEvaluator_evaluateSelectors` 以隔离的 Pod/命名空间夹具直接对选择器组合逻辑做单元级验证，与集成测试形成双层覆盖。完整的测试策略分析见 [单元测试与基准测试](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lve)。

Sources: [networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L214-L526), [networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L559-L580), [networkpolicy_test.go](pkg/networkpolicy/networkpolicy_test.go#L594-L638)

## 小结与延伸阅读

标准 NetworkPolicy 评估器的实现本质上是一条**语义忠实转译管道**：`podSelector` 确定管辖边界，`EvaluatePolicyDirection` 合成叠加式默认拒绝基线，规则内的端口门、ipBlock 纯 IP 判定与选择器 Peer 组合求值共同完成放行判定；nil PodInfo 一致地解释为外部流量，错误路径统一 fail-open 且与插件辅助函数的 fail-closed 形成安全姿态分层。理解这套逻辑后，三条延伸路径值得继续：

- 若要理解多个评估器（ANP/标准 NP/BANP）之间的执行顺序与优先级如何编排，请阅读 [评估流水线与策略层级](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)
- 若要理解集群级策略如何复用本文的选择器辅助并叠加 Tier 语义，请阅读 [ClusterNetworkPolicy 评估器](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)
- 若要理解 `ManagedIPs` 返回的 IP 集合如何转化为数据面捕获规则，请阅读 [nftables 规则同步与 IP 集合优化](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)