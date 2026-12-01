本页是策略引擎与插件体系的核心参考：完整解析 `pkg/api` 包中定义的 `PolicyEvaluator` 接口——任何策略插件（标准 NetworkPolicy、AdminNetworkPolicy 的 Admin/Baseline 两级实现、IPTracker 跨集群策略）接入本系统的唯一契约，以及 `Verdict` 三值判决（`accept`、`deny`、`next`）在流水线与数据面两个层面的精确语义。你将理解判决值如何被策略引擎消费、错误如何被处理、以及插件必须遵守的数据面协同约定。评估器的具体排列顺序不在本页展开（见 [评估流水线与策略层级：ANP、标准 NetworkPolicy、BANP 的执行顺序](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)）。

## Verdict：三值判决类型的定义

`Verdict` 是一个基于 `iota` 的整型枚举，定义在 `pkg/api/interfaces.go` 中，是所有数据包评估的返回值类型。三个常量按声明顺序分别为 `VerdictAccept = 0`、`VerdictDeny = 1`、`VerdictNext = 2`，并配有 `String()` 方法将其渲染为单个小写单词 `"accept"`、`"deny"`、`"next"`——这个字面量直接出现在判决日志与调试输出中。

接口注释对每个值的语义边界做了精确界定：`VerdictAccept` 允许数据包，但在方向性流水线中仅表示"该阶段放行"；`VerdictDeny` 是对该方向的最终决定；`VerdictNext` 则将决策权移交流水线中的下一个评估器。

```go
const (
    VerdictAccept Verdict = iota // 0：该方向放行
    VerdictDeny                  // 1：该方向的最终拒绝
    VerdictNext                  // 2：移交下一个评估器
)
```

一个值得插件作者警惕的实现细节：由于 `VerdictAccept` 恰好是 `iota` 的起点，**`Verdict` 类型的零值就是 accept**。任何未显式赋值就返回的 `Verdict` 变量都会表达"放行"，这在编写插件时必须显式意识并规避。

| Verdict 值 | 字符串字面量 | 语义 | 流水线效果 |
|---|---|---|---|
| `VerdictAccept` (0) | `"accept"` | 本方向放行该数据包 | 终止本方向流水线，另一方向仍会被评估 |
| `VerdictDeny` (1) | `"deny"` | 本方向的最终拒绝 | 终止本方向流水线；在引擎层面导致整包被拒 |
| `VerdictNext` (2) | `"next"` | 本评估器不适用或未做决定 | 继续调用流水线中的下一个评估器 |

Sources: [interfaces.go](pkg/api/interfaces.go#L30-L54)

## PolicyEvaluator：插件的六方法契约

`PolicyEvaluator` 是策略插件接入系统的完整接口。接口文档明确指出其双重职责：**既负责对数据包做运行时评估，又负责向数据面提供必要的配置**。六个方法天然分为两组：

**运行时评估组**（引擎在每个数据包上调用）：
- `EvaluateIngress(ctx, p, srcPod, dstPod)` —— 对进入 Pod 方向的流量做判决；
- `EvaluateEgress(ctx, p, srcPod, dstPod)` —— 对离开 Pod 方向的流量做判决。

**数据面协同组**（控制路径上调用）：
- `Name()` —— 返回评估器标识符，用于日志与指标归因；
- `Ready()` —— 报告评估器是否完成初始化；
- `SetDataplaneSyncCallback(syncFn)` —— 接收数据面注册的回调；接口契约要求：**每当评估器自身状态发生变化、需要重新同步数据面规则时，必须调用此回调**；
- `ManagedIPs(ctx)` —— 声明本评估器管理的 Pod IP 集合，数据面据此构建优化的 nftables 集合；还可返回 `divertAll = true` 信号，表示所有流量都必须送入 nfqueue，从而禁用 IP 集合优化。

```mermaid
classDiagram
    class PolicyEvaluator {
        <<interface>>
        +Name() string
        +Ready() bool
        +EvaluateIngress(ctx, p, srcPod, dstPod) Verdict, error
        +EvaluateEgress(ctx, p, srcPod, dstPod) Verdict, error
        +SetDataplaneSyncCallback(syncFn SyncFunc)
        +ManagedIPs(ctx) ips, divertAll, err
    }
    class PolicyEngine {
        -evaluators []PolicyEvaluator
        +EvaluatePacket(ctx, packet) bool, error
        +GetManagedIPs(ctx) allIPs, divertAll, err
        +SetDataplaneSyncCallbacks(syncFn)
        +Ready() bool
    }
    class StandardNetworkPolicy
    class ClusterNetworkPolicy
    class IPTrackerNetworkPolicy
    class LoggingPolicy
    PolicyEngine o-- PolicyEvaluator : 按序调用
    PolicyEvaluator <|.. StandardNetworkPolicy : pkg/networkpolicy
    PolicyEvaluator <|.. ClusterNetworkPolicy : plugins/npa-v1beta1
    PolicyEvaluator <|.. IPTrackerNetworkPolicy : plugins/iptracker
    PolicyEvaluator <|.. LoggingPolicy : 管道头部透传
```

评估签名中的 `srcPod` 与 `dstPod` 是 `*PodInfo` 类型，携带策略选择所需的全部上下文：Pod 标签、命名空间标签、节点标签、容器端口、IP 列表与集群 ID（由 `NewPodInfo` 辅助函数从 Kubernetes 对象构造）。接口文档同时定义了一个关键的**空值契约**：当流量的源端或目的端不是 Kubernetes Pod（例如外部流量）时，对应的 PodInfo 参数为 `nil`——**每个插件实现都必须妥善处理 nil**，后文的实现对比将展示各插件的处理方式。

Sources: [interfaces.go](pkg/api/interfaces.go#L56-L89), [helper.go](pkg/api/helper.go#L34-L75)

引擎侧还定义了一个轻量适配类型 `EvaluatorFunc`（函数签名与评估方法一致）和 `Evaluator` 结构体（名称 + 函数），作为接口的函数式简化形态，但插件接入的规范契约始终是完整的 `PolicyEvaluator` 接口。

Sources: [engine.go](pkg/networkpolicy/engine.go#L16-L23)

## 流水线消费规则：next 的链式传递与最终判决

Verdict 的语义最终由消费者定义。`PolicyEngine` 的两条流水线方法 `runEgressPipeline` 与 `runIngressPipeline` 以完全相同的规则消费判决值：**按序遍历评估器，`VerdictNext` 继续前进，`accept` 或 `deny` 是终局判决，立即返回该结果及其产生者**。当所有评估器都返回 `VerdictNext`（或流水线为空）时，流水线返回 `VerdictAccept` 与 `nil` 评估器——这就是标准 Kubernetes NetworkPolicy 的缺省语义：没有适用的策略即放行。

```mermaid
flowchart TD
    A["EvaluatePacket"] --> B["解析 srcPod / dstPod（每包一次）"]
    B --> C["Egress 流水线"]
    C --> D{"评估器 i 返回？"}
    D -- "VerdictNext" --> E{"还有下一个评估器？"}
    E -- "是" --> F["调用下一个 EvaluateEgress"] --> D
    E -- "否" --> G["默认 VerdictAccept<br/>(evaluator = nil)"]
    D -- "VerdictAccept" --> H["Egress 放行"]
    D -- "VerdictDeny" --> I["整包拒绝<br/>直接返回 false"]
    D -- "error" --> J["转换为 VerdictDeny<br/>整包拒绝"]
    G --> K["Ingress 流水线<br/>（同一套规则）"]
    H --> K
    K --> L{"Ingress 判决"}
    L -- "Deny / error" --> I
    L -- "Accept" --> M["整包放行<br/>返回 true"]
```

`EvaluatePacket` 的方向编排揭示了 accept 的"阶段性"本质：**egress 流水线先于 ingress 执行**，egress 的 `deny` 会让引擎立即返回 `false`——此时 ingress 根本不会被评估；而 egress 的 `accept` 只是本阶段放行，数据包仍必须通过 ingress 流水线。最终放行要求两个方向都没有产生拒绝。此外还有一个一致性保证：`srcPod` 与 `dstPod` 由 `podInfoProvider` **每个数据包只解析一次**，同一流水线中的所有评估器看到的是相同的 Pod 信息快照，既保证跨评估器一致性也避免重复查询。

| 判决结果 | 对本方向流水线 | 对整个数据包 |
|---|---|---|
| 全部 `next` | 以默认 accept 结束（评估器为 nil） | 交由另一方向继续评估 |
| 某评估器 `accept` | 立即结束，后续评估器被跳过 | 另一方向仍需通过 |
| 某评估器 `deny` | 立即结束 | 引擎立即返回拒绝，不再评估另一方向 |
| 评估器返回 error | 转换为 deny 结束 | 整包拒绝（见下节） |

Sources: [engine.go](pkg/networkpolicy/engine.go#L109-L141), [engine.go](pkg/networkpolicy/engine.go#L49-L92)

## 错误契约：fail-closed 语义

两条流水线对评估器错误的处理完全一致：**任何评估器返回非 nil error 时，引擎立即以 `VerdictDeny` 结束该方向流水线并将错误向上传播**。也就是说，插件评估过程中的故障（例如 lister 查询失败）不会被静默吞掉，而是转化为拒绝判决——这是典型的 fail-closed（故障即关闭）设计，宁可误拒也不放行无法验证的流量。引擎上层（数据面控制器）会记录该错误并继续处理后续数据包或 conntrack 条目，而不会中断整个控制循环。

值得注意的是 `plugins/npa-v1beta1` 中出现的一种搭配写法：`return api.VerdictNext, err`——评估器在内部出错时同时返回 `next` 与错误。由于引擎的错误检查先于判决检查，`next` 值本身在此场景下不起作用，最终仍由错误触发 deny。对插件作者而言，规范做法是显式返回错误，让引擎统一执行 fail-closed 转换。

Sources: [engine.go](pkg/networkpolicy/engine.go#L114-L117), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L71-L74)

## 数据面协同契约：Ready、同步回调与 ManagedIPs

除逐包评估外，`PolicyEvaluator` 的另外四个方法构成了插件与数据面之间的控制路径契约。三者由 `PolicyEngine` 统一聚合后暴露给数据面控制器：

**Ready 聚合**：`PolicyEngine.Ready()` 对所有评估器的 `Ready()` 做逻辑与——**任何一个评估器未就绪，整个引擎即报告未就绪**。数据面控制器在启动路径上轮询此方法，保证在 NFQUEUE 开始收包之前所有策略状态（informer 缓存等）已同步完毕。

**同步回调广播**：数据面控制器启动时调用 `PolicyEngine.SetDataplaneSyncCallbacks`，引擎将同一个 `SyncFunc` 注册到每个评估器。此后评估器在策略对象增删改时触发回调（例如 StandardNetworkPolicy 与 IPTrackerNetworkPolicy 在 informer 事件处理器中调用 `syncCallback()`），驱动 nftables 规则与 IP 集合重新同步。接口还隐含一个防御性惯例：实现应在构造时将回调初始化为空操作 `func() {}`，避免真实回调注册前触发 nil 调用。

**ManagedIPs 聚合与 divertAll 信号**：`PolicyEngine.GetManagedIPs` 遍历所有评估器，将各方声明的 IP 合并为去重集合，并执行一条关键聚合规则：**只要任何一个评估器返回 `divertAll = true`，整个系统就必须全量捕获**——方法立即返回 `(nil, true, nil)`，其余评估器的 IP 集合被整体忽略。

```mermaid
flowchart LR
    subgraph 控制路径
        A["dataplane.Controller"] -- "SetDataplaneSyncCallbacks(syncFn)" --> B["PolicyEngine"]
        B -- "逐个注册回调" --> C["Evaluator 1"]
        B --> D["Evaluator 2"]
        B --> E["Evaluator n"]
        A -- "轮询 Ready()" --> B
    end
    subgraph 状态变化
        C -- "策略对象增删改" --> F["syncCallback() 触发同步"]
        F --> A
    end
    subgraph 数据面同步
        A -- "GetManagedIPs(ctx)" --> B
        B -- "合并各评估器 IP 集合<br/>任一 divertAll=true 则整体全量捕获" --> A
        A --> G["构建 nftables 规则与 IP 集合"]
    end
```

`divertAll` 信号在数据面有两个具体消费点：一是 nftables 规则同步（`syncNFTablesRules` 将其传递给规则写入逻辑）；二是已建立连接的防火墙强制执行——当 `divertAll` 为真时，conntrack 巡检跳过 IP 集合过滤、评估所有带 accept 标签的连接；为假时，仅源 IP（含 DNAT 反向流的转换后 IP）落在受管 IP 集合内的连接才会被重评估。这使 `ManagedIPs` 成为性能与正确性的交汇点：返回精确集合可获得最小化捕获，返回 `divertAll = true` 则将评估责任完全交给用户态。

Sources: [engine.go](pkg/networkpolicy/engine.go#L143-L184), [controller.go](pkg/dataplane/controller.go#L161-L161), [controller.go](pkg/dataplane/controller.go#L189-L189), [controller.go](pkg/dataplane/controller.go#L434-L445), [controller.go](pkg/dataplane/controller.go#L466-L474), [controller.go](pkg/dataplane/controller.go#L517-L526), [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L36-L59), [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L43-L50)

## 四种评估器实现对比

代码库中存在四个 `PolicyEvaluator` 实现，它们在相同契约下展现了截然不同的策略取舍，是理解接口设计意图的最佳教材：

| 实现位置 | ManagedIPs 策略 | divertAll | Ready 条件 | 同步回调行为 | 判决模式 |
|---|---|---|---|---|---|
| `StandardNetworkPolicy`（pkg/networkpolicy） | 精确列出被策略选中的本节点 Pod IP | `false`——注释明确"标准 K8s NetworkPolicy 永不要求全量捕获" | Pods、NetworkPolicies、Namespaces 三个 informer 全部同步 | 存储回调；Pod/策略事件条件触发 | 无适用策略→`next`；不匹配→`deny`；匹配→`accept` |
| `ClusterNetworkPolicy`（plugins/npa-v1beta1） | 返回空集合 | `true`——注释说明需全量进入用户态以保证 BaselineAdminNetworkPolicies 正确应用 | CNP informer 同步 | 显式空操作（不直接控制数据面规则） | 无适用策略→`next`；由 ANP action 映射产生 accept/deny/next |
| `IPTrackerNetworkPolicy`（plugins/iptracker） | 返回空集合 | `true` | NetworkPolicy informer 同步 | 存储回调；所有策略事件无条件触发 | 与标准实现相同的 next/deny/accept 三段式 |
| `LoggingPolicy`（pkg/networkpolicy） | 返回空集合 | `false` | 恒为 `true` | 空操作 | **恒返回 `next`**——纯观察者，设计为流水线头部透传 |

两处实现差异特别值得注意。其一是 **ManagedIPs 的两种哲学**：`StandardNetworkPolicy` 利用标签选择器算出精确的受管 Pod IP 集合（L139-L160），让数据面只为受策略影响的流量付出 NFQUEUE 成本；而 `ClusterNetworkPolicy` 与 `IPTrackerNetworkPolicy` 声明 `divertAll = true`（前者注释道明原因——Baseline 级别的默认策略语义无法预先收敛为 IP 集合），配合引擎的"任一为真即全量"聚合规则，这两个评估器的存在本身就决定了整个部署的全量捕获模式。其二是 **nil Pod 处理**：`IPTrackerNetworkPolicy` 与 `ClusterNetworkPolicy` 的策略查找函数都以 `if pod == nil { return nil }` 开头，另外前者还实现了节点归属过滤（仅处理本节点 Pod）与集群 ID 过滤（跨集群流量不归本代理管理），这些正是接口空值契约的具体履行方式。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L134-L160), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L52-L65), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L99-L102), [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L67-L75), [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L108-L122), [logging.go](pkg/networkpolicy/logging.go#L28-L53), [logging.go](pkg/networkpolicy/logging.go#L43-L53)

标准实现的三段式判决逻辑值得完整引述：ingress 评估先查目的 Pod 的适用策略集合——**没有策略则返回 `VerdictNext`**（本插件不适用，交给流水线下游）；有策略但规则不匹配则返回 `VerdictDeny`；匹配则返回 `VerdictAccept`。egress 对称地以源 Pod 为查找对象。这个"无策略即 next、有策略即必给终局判决"的模式是所有面向 NetworkPolicy 语义的插件的标准范式。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L185-L198), [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L77-L106)

## API 动作到 Verdict 的映射模式

`plugins/npa-v1beta1` 中的 `actionToVerdict` 函数展示了外部策略 API 接入本契约的标准翻译层写法。AdminNetworkPolicy API 定义了 `Accept`、`Deny`、`Pass` 三种规则动作，与内部 Verdict 形成近乎一一对应的映射：

| ANP RuleAction | 内部 Verdict | 语义对齐 |
|---|---|---|
| `ClusterNetworkPolicyRuleActionAccept` | `VerdictAccept` | 放行并终止本方向 |
| `ClusterNetworkPolicyRuleActionDeny` | `VerdictDeny` | 拒绝并终止 |
| `ClusterNetworkPolicyRuleActionPass` | `VerdictNext` | 跳过本层，交给流水线下游（例如交给 Tier 中更低优先级或标准 NetworkPolicy） |
| 未知/空动作 | `VerdictNext` | **缺省为 pass 行为**——函数注释明确这是未知值下最安全的选择 |

这个映射再次印证了三值设计的对偶性：ANP 规范的 Pass 与本系统的 `VerdictNext` 在语义上完全同构。评估器实例的 `Name()` 还会拼接其负责的 Tier 名称（如 `"ClusterNetworkPolicy" + tier`），使同一接口的多个实例（Admin 层与 Baseline 层各一个）在日志中可区分——这是多实例评估器命名契约的参考实现。v1alpha2 插件与 v1beta1 共享相同结构（见 [ClusterNetworkPolicy 评估器：Admin/Baseline 两级集群策略与 Tier 语义](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)）。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L307-L319), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L48-L50)

## 编译期契约校验与自定义插件要点

代码库在所有实现处统一使用 Go 的接口断言惯用法进行**编译期契约校验**：`var _ api.PolicyEvaluator = &StandardNetworkPolicy{}`（标准实现）、`var _ api.PolicyEvaluator = &IPTrackerNetworkPolicy{}`（iptracker 插件）、`var _ api.PolicyEvaluator = &ClusterNetworkPolicy{}`（v1beta1 插件）。任何方法签名的漂移都会在编译阶段而非运行时暴露，这是自定义插件应当继承的工程实践。

综合前述规则，自定义插件（扩展范式详见 [编写自定义策略插件：基于 IPTrackerNetworkPolicy 的扩展范式](22-bian-xie-zi-ding-yi-ce-lue-cha-jian-ji-yu-iptrackernetworkpolicy-de-kuo-zhan-fan-shi)）必须遵守的契约清单如下：实现全部六个方法并加编译期断言；评估方法妥善处理 `srcPod`/`dstPod` 为 `nil` 的外部流量；无适用策略时返回 `VerdictNext` 而非 accept（把缺省放行的决定权留给引擎）；错误显式返回交由引擎执行 fail-closed；状态变化时通过 `SetDataplaneSyncCallback` 注册的回调驱动数据面同步；`ManagedIPs` 在能收敛出精确 IP 集合时返回精确集合，否则诚实地声明 `divertAll = true`。

Sources: [networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L40-L41), [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L29-L30), [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L35-L35)

## 小结与延伸阅读

`PolicyEvaluator` 接口将"策略评估"与"数据面配置声明"统一为单一插件契约，`Verdict` 三值则以极简的语义支撑起整条评估流水线：`next` 表达"不适用"，`accept` 表达"本方向放行"，`deny` 表达"最终拒绝"；错误统一被引擎转换为拒绝，空流水线统一缺省放行。理解了这套契约，你就掌握了本项目中所有策略变体（standard、npa-v1alpha2、npa-v1beta1、iptracker，见 [多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)）共同遵循的底层语言。

建议按以下路径继续深入：了解评估器在流水线中的具体排序与策略层级语义，请阅读 [评估流水线与策略层级：ANP、标准 NetworkPolicy、BANP 的执行顺序](9-ping-gu-liu-shui-xian-yu-ce-lue-ceng-ji-anp-biao-zhun-networkpolicy-banp-de-zhi-xing-shun-xu)；深入标准实现的选择器匹配细节，请阅读 [标准 NetworkPolicy 评估器实现：标签选择器与 Peer 匹配逻辑](10-biao-zhun-networkpolicy-ping-gu-qi-shi-xian-biao-qian-xuan-ze-qi-yu-peer-pi-pei-luo-ji)；了解 `ManagedIPs` 如何转化为 nftables IP 集合优化，请阅读 [nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)；若想回溯判决在整个数据包生命周期中的位置，请参阅 [数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)。