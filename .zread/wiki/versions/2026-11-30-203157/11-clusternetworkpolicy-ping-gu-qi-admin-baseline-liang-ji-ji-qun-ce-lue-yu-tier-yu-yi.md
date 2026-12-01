本页深入解析 kube-network-policies 对 Kubernetes Network Policy API（`policy.networking.k8s.io`）中 `ClusterNetworkPolicy`（CNP）的评估器实现。CNP 是一个集群级策略 CRD，通过 `spec.tier` 字段区分 **Admin**（管理员护栏）与 **Baseline**（基线安全姿态）两级语义；本项目用同一个评估器实现实例化出两个插件实例，分别插入策略流水线的不同位置，从而以最小的代码量实现 ANP/BANP 的完整执行顺序契约。读者将看到 tier 过滤、优先级排序、动作映射、Peer 匹配范围、全量分流（`divertAll`）与 FQDN TTL 语义的实现细节，以及支撑这些行为的测试证据。

## 概览：一个 CRD，两级集群策略

标准 `NetworkPolicy` 是命名空间作用域的，开发者用它保护自己的应用；而集群管理员需要两类集群级规则：**不可被开发者绕过的护栏**（Admin），以及**开发者未定义策略时兜底的默认姿态**（Baseline）。network-policy-api 将这两者统一为一个 `ClusterNetworkPolicy` 资源，靠 `spec.tier` 字段表达层级归属。kube-network-policies 官方站点文档也以此模型描述：v1beta1 为存储版本，v1alpha2 为服务版本，两者共享同一 schema 并以相同方式参与策略流水线。

Sources: [clusternetworkpolicy.md](site/content/docs/concepts/clusternetworkpolicy.md#L6-L27)

实现层面的核心决策是：**不为两级策略各写一个评估器，而是让一个实现接受 tier 参数**。`ClusterNetworkPolicy` 结构体持有 `tier` 字段，构造函数 `NewClusterNetworkPolicy` 将其注入，运行时每个实例只负责过滤和评估属于自己 tier 的策略对象。`Name()` 返回 `"ClusterNetworkPolicy" + tier`（如 `ClusterNetworkPolicyAdmin`），该名称会出现在判决日志与指标维度中，用于区分判决来源。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L26-L50)

## 同构双实现：v1alpha2 与 v1beta1 插件

仓库在 `plugins/npa-v1alpha2` 与 `plugins/npa-v1beta1` 下各有一份 `clusternetworkpolicy.go`，两份文件逐行同构（321 行），唯一差异是导入的 API 版本包（`sigs.k8s.io/network-policy-api/apis/v1alpha2` 对 `v1beta1`）及由此派生的类型（`ClusterNetworkPolicyLister`、`ClusterNetworkPolicyRuleAction` 等）。这是"编译期插件"模式的体现：Go 泛型无法跨不同包的同名类型抽象，因此以复制粘贴换取两个 CRD 版本的独立编译。

Sources: [clusternetworkpolicy.go](plugins/npa-v1alpha2/clusternetworkpolicy.go#L1-L46)

每个版本对应一个独立的二进制变体（`kube-network-policies-npa-v1beta1` / `-npa-v1alpha2`），由各自的 `main.go` 装配。部署清单 `install-cnp.yaml` 当前以 `npa-v1alpha2` 镜像交付，并声明了对 `clusternetworkpolicies` 资源的 `list`/`watch` RBAC 权限——评估器完全依赖 Informer 本地缓存，运行时不直接调用 API Server。

Sources: [install-cnp.yaml](install-cnp.yaml#L23-L29)

Sources: [install-cnp.yaml](install-cnp.yaml#L80-L85)

## 一个实现，两个实例：Tier 过滤与流水线占位

两个二进制变体的 `main.go` 以完全相同的顺序装配评估器数组：可选的日志评估器（`-v=4` 时）→ **Admin tier CNP 评估器** → 标准网络策略评估器 → **Baseline tier CNP 评估器**。源码注释明确写道："Standard Network Policy goes after AdminNetworkPolicy and before BaselineAdminNetworkPolicy"——数组顺序即流水线顺序，这正是 ANP/BANP 执行顺序契约的实现方式。

Sources: [main.go](cmd/kube-network-policies/npa-v1beta1/main.go#L173-L216)

流水线引擎对每个数据包依次调用各评估器，**第一个返回 accept 或 deny 的评估器即为最终判决**；所有评估器都返回 next 时默认放行。这意味着：Admin tier 的 Deny 会短路标准策略（管理员护栏不可绕过），而 Baseline tier 只在前面所有阶段都 Pass 时才被咨询（兜底语义）。评估失败（error）按 fail-close 处理为 deny。

Sources: [engine.go](pkg/networkpolicy/engine.go#L109-L141)

Tier 隔离发生在 `getPoliciesForPod` 内：评估器遍历 Lister 中的全部 CNP，跳过 `policy.Spec.Tier != c.tier` 的对象，因此 Admin 实例永远看不到 Baseline 策略，反之亦然。**该变体只实例化了 Admin 与 Baseline 两个实例，任何其他 tier 取值的 CNP 不会被评估**。Subject 匹配采用"Namespaces 选择器命中，或 Pods 的 NamespaceSelector 与 PodSelector 同时命中"的双通道逻辑，与 CNP 规范的 subject 语义一致。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L98-L140)

下面的概念图汇总了两个实例与支撑组件的关系——注意两个实例共享同一个 CNP Informer、NodeLister 与 DNS 域名缓存，区别仅在 tier 参数与流水线位置：

```mermaid
flowchart TB
    subgraph BIN["npa-v1beta1 / npa-v1alpha2 二进制变体"]
        ENG["PolicyEngine<br/>按数组顺序短路求值"]
        A["ClusterNetworkPolicy 评估器<br/>tier = Admin"]
        NP["StandardNetworkPolicy 评估器"]
        B["ClusterNetworkPolicy 评估器<br/>tier = Baseline"]
        ENG --> A --> NP --> B
    end
    INF["CNP Informer（共享本地缓存）"] --> A
    INF --> B
    NTL["NodeLister（Node Peer 匹配）"] --> A
    NTL --> B
    DR["DomainCache（nfqueue-id + 1）"] --> A
    DR --> B
    A -- "ManagedIPs → divertAll=true" --> DP["nftables 数据面"]
    B -- "ManagedIPs → divertAll=true" --> DP
```

Admin 与 Baseline 的职责对比可归纳为下表——两者的评估逻辑完全相同，差异全部来自流水线位置这一"外生"事实：

| 维度 | Admin tier 实例 | Baseline tier 实例 |
|---|---|---|
| 流水线位置 | 标准策略**之前** | 标准策略**之后** |
| 语义角色 | 管理员护栏，可覆盖开发者的标准策略 | 兜底默认姿态，仅在前置阶段全部 Pass 时生效 |
| 可否被标准策略覆盖 | 否（accept/deny 直接短路后续） | 是（标准策略的 accept/deny 使其不被咨询） |
| tier 过滤条件 | `spec.tier == Admin` | `spec.tier == Baseline` |
| Name() 标识 | `ClusterNetworkPolicyAdmin` | `ClusterNetworkPolicyBaseline` |

Sources: [main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L196-L216)

## Tier 内的排序与首匹配判决

同一 tier 内可能存在多个命中同一 Pod 的 CNP，评估顺序必须确定。`getPoliciesForPod` 在过滤后按 **`spec.priority` 升序**排序，优先级相同再按**对象名字典序**决胜——数值越小优先级越高，符合 ANP 规范的优先级语义；名字决胜则消除了 map 遍历的非确定性。排序结果直接决定"谁先判决"。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L132-L138)

判决采用**首匹配即返回**（first-match-wins）：外层遍历策略（已按优先级排序），内层遍历该策略的规则，任何一条规则的协议条件与任一 Peer 命中，立即返回该规则的 Action。这条短路路径意味着同 tier 内低优先级（数值更大）策略的规则不会被咨询——单元测试 "Admin: Deny Egress overrides lower priority Allow" 验证了 priority 50 的 Allow 策略先于 priority 100 的 Deny 策略生效。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L151-L210)

Sources: [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L211-L217)

## 动作到判决的映射：Accept/Deny/Pass 与流水线默认值

CNP 规则的动作是三值语义 `Accept`/`Deny`/`Pass`，评估器末尾的 `actionToVerdict` 将其翻译为项目内部的 `Verdict` 枚举：Accept→`VerdictAccept`、Deny→`VerdictDeny`、Pass→`VerdictNext`；未知或空动作出于安全考虑也映射为 next（放行给后续阶段）。这条映射是 CNP 插入通用流水线的协议适配层，Verdict 语义本身由 `PolicyEvaluator` 契约定义。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L307-L320)

Sources: [interfaces.go](pkg/api/interfaces.go#L30-L54)

**未命中任何规则时默认返回 Pass**（源码注释："Per CNP spec, if no rule matches, the default action is 'Pass'"），这与标准 NetworkPolicy 的隐式拒绝语义形成鲜明对比：CNP 不选中某 Pod 时完全交出判决权，而标准策略一旦选中 Pod 即进入 allowlist 求值。此外入向评估对**来源非 Pod 的外部流量直接 Pass**（`srcPod == nil` 短路），使 Admin/Baseline 的 Ingress 规则只约束 Pod 到 Pod 流量；但出向评估不要求目的为 Pod——即使 `dstPod == nil`，Namespaces/Pods Peer 因判空被跳过，Nodes/Networks/DomainNames Peer 仍可匹配外部地址。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L208-L243)

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L159-L199)

动作映射关系如下表所示，它是理解判决日志中 `evaluator` 归因的关键：

| CNP 动作 | 内部 Verdict | 流水线效果 |
|---|---|---|
| `Accept` | `VerdictAccept` | 最终放行，跳过后续所有评估器 |
| `Deny` | `VerdictDeny` | 最终丢弃，跳过后续所有评估器 |
| `Pass` | `VerdictNext` | 移交下一个评估器（标准策略或 Baseline） |
| 未命中规则 / 未知动作 | `VerdictNext` | 同 Pass，默认交出判决权 |
| 全部评估器均 next | `VerdictAccept`（引擎默认） | 隐式放行，判决日志中 evaluator 为空 |

Sources: [engine.go](pkg/networkpolicy/engine.go#L112-L124)

## Subject 与 Peer 匹配矩阵

Egress 评估支持的 Peer 类型覆盖了 CNP 实验特性集的五种：`namespaces`（命名空间标签选择器）、`pods`（NamespaceSelector + PodSelector 组合）、`nodes`（将 NodeLabelSelector 展开为 NodeLister 查询，比对节点 InternalIP/ExternalIP 与目的 IP）、`networks`（CIDR 包含判断）以及 `domainNames`（经 DNS 缓存间接匹配）。入向评估则只实现 `namespaces` 与 `pods` 两种 Peer——这与 AdminNetworkPolicy API 允许的 Ingress Peer 集合相比是一个有意收窄的实现范围，从代码的 `from` 循环体可直接验证。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L158-L204)

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L229-L239)

协议与端口匹配由独立的 `evaluateProtocols`/`matchPort` 辅助函数实现：规则的 `protocols` 列表为空表示对所有协议生效；否则支持 TCP/UDP/SCTP 三种协议各带一个 `DestinationPort`（精确端口号或 `start..end` 区间），以及 `DestinationNamedPort`——后者在目标 Pod 声明的 ContainerPorts 中按"名字 + 协议 + 端口号"三重匹配，实现 named port 到实际端口的解析。标签选择器匹配复用引擎包的 `MatchesSelector` 辅助函数，PodInfo 携带的命名空间标签由 Pod 信息提供者在 Informer 回调时注入。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L245-L305)

Sources: [helpers.go](pkg/networkpolicy/helpers.go#L9-L17)

各方向与 Peer 类型的支持矩阵如下，编写 CNP 时应以此为实际生效范围（而非 CRD schema 允许的上限）：

| Peer 类型 | Egress | Ingress | 匹配依据 |
|---|---|---|---|
| `namespaces` | ✅ | ✅ | 目的/源 Pod 的命名空间标签 |
| `pods` | ✅ | ✅ | 命名空间标签 + Pod 标签同时命中 |
| `nodes` | ✅ | ❌ | 节点 InternalIP/ExternalIP 等于目的 IP |
| `networks`（CIDR） | ✅ | ❌ | `net.ParseCIDR` 后 `Contains(dstIP)` |
| `domainNames` | ✅ | ❌ | DNS 域名缓存查询（见下节） |
| `protocols`（端口条件） | ✅ | ✅ | 精确端口 / 端口区间 / named port |

## ManagedIPs 与 divertAll：为集群策略放弃 IP 集合优化

CNP 评估器的 `ManagedIPs` 返回 `(nil, true, nil)`——IP 集合为空但 `divertAll = true`。源码注释解释了原因：CNP 可以匹配 Nodes、CIDR 与域名等任意目的地址，无法像标准策略那样预先枚举受管 Pod IP，因此必须让内核把**所有新建连接**都送入用户态评估，才能保证 Admin/Baseline 语义被正确执行。流水线引擎聚合各评估器的 ManagedIPs 时采取"任一评估器要求 divertAll 则整体 divertAll"的保守策略。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L61-L65)

Sources: [engine.go](pkg/networkpolicy/engine.go#L161-L184)

`divertAll` 对数据面的影响是实质性的：nftables 规则生成时，INPUT 链的排队条件从 `ip saddr @podips-v4 ct state new`（仅匹配 IP 集合内的新建连接）退化为无集合查找的 `ct state new`（所有新建连接），且 `podips-v4/v6` 集合被直接删除；严格模式的防火墙执行器扫描 conntrack 时也不再按 IP 集合跳过无关流。这是用吞吐换正确性的权衡——官方文档明确记载"当启用 Admin/Baseline 策略时该优化被禁用"。

Sources: [controller.go](pkg/dataplane/controller.go#L918-L960)

Sources: [controller.go](pkg/dataplane/controller.go#L967-L979)

两种模式的数据面行为对比如下，细节可进一步阅读 IP 集合优化专页：

| 特性 | 仅标准策略（无 CNP） | 存在 CNP 评估器（divertAll） |
|---|---|---|
| nftables 排队条件 | `ip saddr @podips-v4/v6 ct state new` | `ct state new`（无 IP 集合查找） |
| `podips-v4/v6` 集合 | 按 ManagedIPs 填充 | `AddSet` 后立即 `DelSet` 删除 |
| 严格模式 conntrack 扫描 | 按源/反译源 IP 是否在集合内过滤 | 扫描全部带 accept 标签的已建立流 |
| 用户态评估范围 | 仅被策略选中的本地 Pod | 节点上全部新建连接 |

Sources: [controller.go](pkg/dataplane/controller.go#L440-L474)

Sources: [clusternetworkpolicy.md](site/content/docs/concepts/clusternetworkpolicy.md#L54-L62)

## FQDN Peer 与 NPEP-133 的 TTL/established 语义

`domainNames` Peer 使 CNP 能以外域名（如 `*.k8s.io`）作为出向目标。由于数据面工作在 IP 层，评估器借助 `DomainResolver` 接口间接匹配：`ContainsIP(domain, ip, established)` 查询 DNS 域名缓存中该域名解析出的 IP 集合。二进制变体在装配评估器前启动 `dns.NewDomainCache(opts.QueueID + 1)`——DNS 应答被 nftables 重定向到独立的 nfqueue，由后台控制器解析 A/AAAA 记录并建立域名到 IP 的缓存。

Sources: [clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L200-L204)

Sources: [main.go](cmd/kube-network-policies/npa-v1beta1/main.go#L184-L201)

`established` 参数承载了 NPEP-133 的精细 TTL 语义：**DNS 应答过期只阻止新建连接，已建立的连接在应答过期后仍然放行**。数据包结构中的 `Established` 标志（来自内核 conntrack 状态）被 `EvaluateEgress` 原样传入 egress 评估，最终到达 `ContainsIP`。单元测试构造了一个"仅对 established 返回真"的解析器桩，验证了新连接被 `deny-rest` 规则（`0.0.0.0/0` Deny）拒绝、而已建立连接被 `echo-by-domain` 规则（Accept）持续放行的两条路径。

Sources: [packet.go](pkg/network/packet.go#L54-L58)

Sources: [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L641-L728)

## 行为验证：单元测试与 e2e

单元测试表驱动地覆盖了 tier 语义的关键断言，每个用例分别驱动 Admin 实例与 Baseline 实例并各自断言判决。代表性的场景包括：Admin 内优先级决定胜负、Admin 未命中规则时 Pass、Baseline 的 Accept/Deny 在 `wantAdmin = next` 时才生效、Nodes Peer 对节点 IP 的匹配、以及零策略时两实例均 next。测试还通过 `verdictToBool` 显式表达"next 与 accept 在最终放行意义上等价"的口径。

Sources: [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L204-L318)

e2e 层面，`tests/e2e_npa_v1beta1.bats` 在 KIND 集群中安装实验版 CRD 并部署 npa 变体，用真实 CNP 验证端到端行为：两条 Admin tier 策略（priority 45 的 DNS 出向放行 + priority 55 的"按域名放行、`0.0.0.0/0` 兜底 Deny"）实现了 NPEP-133 的域名白名单模式；"Maintaining an allowlist of domains" 用例进一步验证 `10.0.0.0/8` 等内网 CIDR 放行与 `*.k8s.io` 通配域名匹配的组合行为。

Sources: [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L116-L170)

Sources: [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L235-L289)

最关键的 e2e 断言是 **DNS TTL 过期后的连接存活性**：客户端与 headless Service 后端建立长连接，等待 32 秒（超过 CoreDNS 30 秒 TTL）后触发一次数据面同步（严格模式防火墙执行器重评已建立连接），断言既有连接仍能收发数据，而绕过 DNS 直接对 Pod IP 发起的新连接被拒绝。这条测试把"expired answer stops new connections, keeps established ones"从接口注释落到了真实内核行为。

Sources: [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L186-L228)

单元测试场景与断言汇总如下，可作为修改评估器逻辑时的回归清单：

| 测试场景 | Admin 实例判决 | Baseline 实例判决 | 验证的语义 |
|---|---|---|---|
| Deny(priority 100) vs Allow(priority 50) | accept | next | tier 内优先级升序、首匹配短路 |
| 仅 Deny-all 策略，目标不命中 | deny | next | 规则命中即判决，deny 短路 |
| Baseline Accept from ns-foo | next | accept | Baseline 仅在前置 Pass 时生效 |
| Baseline Deny-all + 无 Accept 命中 | next | deny | Baseline 兜底拒绝 |
| Egress to Node IP（Nodes Peer） | accept | accept | 节点地址展开匹配 |
| 无任何策略 | next | next | 未选中 Pod 交出判决权 |

Sources: [clusternetworkpolicy_test.go](plugins/npa-v1beta1/clusternetworkpolicy_test.go#L211-L253)

## 小结与延伸阅读

ClusterNetworkPolicy 评估器的设计精髓在于**用参数化复用代替类层级**：一份约 320 行的评估逻辑，通过 tier 注入 + 流水线占位，完整实现了 ANP（护栏先行）与 BANP（基线兜底）的两级语义；代价是 `divertAll` 放弃了 IP 集合优化，以及 Ingress Peer 与协议字段的实现范围窄于 CRD schema 允许的上限。理解了"数组顺序即策略层级、tier 过滤即实例隔离、首匹配即判决"这三个不变量，就掌握了该评估器的全部行为模型。

建议按以下顺序继续深入：

- 理解 Verdict 契约与 `ManagedIPs` 的完整接口语义：[PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)
- 对比标准策略评估器的选择器与 Peer 实现：[标准 NetworkPolicy 评估器实现：标签选择器与 Peer 匹配逻辑](10-biao-zhun-networkpolicy-ping-gu-qi-shi-xian-biao-qian-xuan-ze-qi-yu-peer-pi-pei-luo-ji)
- 了解全部分流模式下的 nftables 规则同步细节：[nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)
- 深入 DNS 域名缓存的实现与 TTL 语义：[DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi)
- 了解四个二进制变体的组装差异：[多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)