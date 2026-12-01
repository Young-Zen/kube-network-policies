本页解释 kube-network-policies 如何从单一代码库组装出多套二进制变体。这是一个**编译期组装（compile-time assembly）**的典型案例：所有变体共享同一个数据面内核与策略引擎，差异仅在于 `main.go` 入口组装了哪些 informer、客户端与 PolicyEvaluator 插件。理解这一组装矩阵，是阅读本仓库其余代码的前提——你在任何页面看到的 `pkg/` 代码，最终都通过以下五种入口之一被装配进二进制。

## 组装式设计的核心理念：共享内核与可插拔管线

仓库采用 **单模块多入口** 的 Go 项目布局：`cmd/kube-network-policies/` 下有四个 `main.go`（standard、npa-v1alpha2、npa-v1beta1、iptracker），外加一个完全独立的 `cmd/kube-ip-tracker/standard/`。每个入口都遵循相同的组装骨架——构建 `dataplane.Config`、创建 Kubernetes 客户端、组装 `[]api.PolicyEvaluator` 管线、最后调用共享的 `cmd.Start()`。变体之间的全部差异都发生在 `evaluators` 数组的组装逻辑与配套 informer 的选择上。

`plugins/README.md` 明确了这套机制的定位："Source code for compile-time plugins"——插件在编译期静态链接，不存在运行时动态加载。

```mermaid
flowchart TB
    subgraph CMD["cmd/ 入口层（组装差异所在）"]
        STD["standard/main.go"]
        A2["npa-v1alpha2/main.go"]
        B1["npa-v1beta1/main.go"]
        IPT["iptracker/main.go"]
        TRACKER["kube-ip-tracker/standard/main.go<br/>(独立服务端程序)"]
    end

    subgraph SHARED["共享内核 pkg/（所有变体相同）"]
        ENGINE["networkpolicy.PolicyEngine"]
        DP["dataplane 控制器<br/>(nftables + NFQUEUE)"]
        CMDPKG["pkg/cmd: Options + Start"]
    end

    subgraph PLUGINS["plugins/ 编译期插件"]
        CNPA["npa-v1alpha2 CNP"]
        CNPB["npa-v1beta1 CNP"]
        IPNEP["iptracker NP"]
    end

    subgraph INFRA["支撑设施"]
        PODINFO["podinfo (Informer + NRI)"]
        IPCACHE["ipcache (bbolt+LRU+gRPC)"]
        DNS["dns.DomainCache"]
    end

    STD --> ENGINE
    A2 --> CNPA --> ENGINE
    B1 --> CNPB --> ENGINE
    IPT --> IPNEP --> ENGINE
    STD --> PODINFO
    A2 --> PODINFO
    A2 --> DNS
    IPT --> IPCACHE
    ENGINE --> DP
    CMDPKG --> DP
    TRACKER --> IPCACHE
```

这一设计的价值在于：**数据面只认 `PolicyEngine` 与 `PolicyEvaluator` 接口，对策略语义一无所知**。变体的"灵魂"完全由入口的组装顺序决定。

Sources: [README.md](plugins/README.md#L1-L2)、[main.go](cmd/kube-network-policies/standard/main.go#L159-L180)

## 共享组装骨架：所有变体复用的同一套代码

对比四个 `main.go` 的 `run()` 函数，可以提取出一段逐行近乎相同的共享骨架。首先是统一的命令行选项与数据面配置：每个变体都调用 `cmd.NewOptions()` 与 `opts.AddFlags()` 注册 `fail-open`、`nfqueue-id`、`strict-mode` 等公共旗标，并构造完全相同的 `dataplane.Config{FailOpen, QueueID, NetfilterBug1766Fix, StrictMode}`。其次是相同的 Kubernetes 客户端初始化——kubeconfig 或 in-cluster 配置，并启用 protobuf 内容类型以提升大规模下的 API 性能。

最终所有变体都汇聚到同一个启动编排函数 `cmd.Start()`：它挂载判决日志器（verdict logger）、启动 `:9080` Prometheus 指标服务器、创建并运行数据面控制器。这意味着 `cmd.Start(ctx, networkpolicy.NewPolicyEngine(podInfoProvider, evaluators), dpCfg, opts)` 这一行是所有变体共同的心跳起点——变体组装的差异被完全封装在这行调用之前。

| 共享环节 | 代码位置 | 变体间是否一致 |
|---|---|---|
| 命令行选项 `cmd.Options` | `pkg/cmd/cmd.go` | 完全一致 |
| `dataplane.Config` 四字段 | 各 main.go | 完全一致 |
| protobuf API 内容类型 | 各 main.go | 完全一致 |
| `PolicyEngine` 构造 | 各 main.go | 一致（仅注入内容不同） |
| 启动编排 `cmd.Start()` | `pkg/cmd/cmd.go` | 完全一致 |

Sources: [cmd.go](pkg/cmd/cmd.go#L20-L55)、[cmd.go](pkg/cmd/cmd.go#L58-L94)、[main.go](cmd/kube-network-policies/standard/main.go#L78-L105)

## standard 变体：最小组装面

standard 变体是组装面的下界。它只创建三个 informer——Namespaces、NetworkPolicies、Pods——并在 `podinfo.NewInformerProvider` 的 `nodeInformer` 参数位置传入 `nil`，因为标准 NetworkPolicy 的 Peer 匹配不需要节点标签。评估器管线最多两个元素：verbose 级别（`-v=4`）下可选前置的 `LoggingPolicy`，以及必然存在的 `NewStandardNetworkPolicy`。

值得注意的是 informer 的内存优化细节：standard 变体在 Pod informer 上设置了 `SetTransform` 剥除 `managedFields`，这一内存节约措施被后续所有变体继承。整个组装不引入任何 `pkg/` 之外的策略 API 依赖，因此构建产物最小、RBAC 要求最少（只需 pods/namespaces/networkpolicies 的 list/watch 权限）。

Sources: [main.go](cmd/kube-network-policies/standard/main.go#L107-L121)、[main.go](cmd/kube-network-policies/standard/main.go#L149-L176)、[install.yaml](install.yaml#L7-L21)

## npa-v1alpha2 与 npa-v1beta1：三层策略管线的组装

这两个变体引入了 `sigs.k8s.io/network-policy-api` 模块（go.mod 锁定 v0.3.1），组装复杂度显著上升，差异体现在四个维度：

**第一，双客户端架构。** ClusterNetworkPolicy 是 CRD，不支持 protobuf 编码，因此代码对 `rest.Config` 做了浅拷贝 `npaConfig`——核心 clientset 启用 protobuf，而 NPA clientset 保持默认 JSON。这是两个变体独有的"一进程双编码协议"模式。

**第二，新增 Node informer。** `podinfo.NewInformerProvider` 的 `nodeInformer` 参数不再传 `nil`，同时该 informer 的 Lister 被传入 CNP 评估器构造函数，用于节点级策略匹配。

**第三，DNS 域名缓存旁路。** Admin NetworkPolicy 支持 FQDN 规则，因此组装代码额外创建 `dns.NewDomainCache(opts.QueueID + 1)`——注意这个 **`QueueID + 1`**：域名缓存需要自己的独立 NFQUEUE 来嗅探 Pod 的 DNS 应答，它占用了主数据面队列的相邻编号，并在独立 goroutine 中运行。

**第四，三层评估器管线。** 这是组装差异的核心：CN(AdminTier) → StandardNetworkPolicy → CNP(BaselineTier)。管理员策略最先表态，标准 NetworkPolicy 居中，基线策略兜底，完整实现了 NPA 规范的 Tier 语义。

```mermaid
flowchart LR
    PKT["数据包"] --> LOG["LoggingPolicy<br/>(仅 -v=4)"]
    LOG --> T1["CNP AdminTier"]
    T1 -->|next| T2["StandardNetworkPolicy"]
    T2 -->|next| T3["CNP BaselineTier"]
    T3 -->|next| DEFAULT["默认放行"]
    T1 & T2 & T3 -->|deny / accept| VERDICT["判决回注"]
```

Sources: [main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L20-L23)、[main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L101-L135)、[main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L184-L216)、[go.mod](go.mod#L30)

### v1alpha2 与 v1beta1 的差异本质

逐行对比两个入口及其插件代码会发现：`npa-v1beta1/main.go` 与 `npa-v1alpha2/main.go` 的差异**仅在于导入路径与类型名的 API 版本后缀**——`npav1alpha2.AdminTier` 换成 `npav1beta1.AdminTier`、`npaInformerFactory.Policy().V1alpha2()` 换成 `V1beta1()`。插件包同样同构：两个 `clusternetworkpolicy.go` 的结构体字段、构造函数签名、`ManagedIPs`（返回 `nil, true, nil` 表示 divert 全部流量）逐行对应，仅类型参数化于不同 API group version。

这是典型的**多版本 API 支持策略**：NPA 项目历史上 v1alpha2 为 experimental 通道、v1beta1 为 stable 前的通道，两套 CRD 并存于不同集群，因此仓库以"复制而非抽象"的方式维持两个变体——代价是代码重复，收益是各变体可独立跟随上游 API 演进而不互相牵制。

Sources: [clusternetworkpolicy.go](plugins/npa-v1alpha2/clusternetworkpolicy.go#L27-L65)、[clusternetworkpolicy.go](plugins/npa-v1beta1/clusternetworkpolicy.go#L27-L65)、[main.go](cmd/kube-network-policies/npa-v1beta1/main.go#L130-L135)

## iptracker 变体：替换 Pod 信息提供者的组装

iptracker 变体的组装差异是**颠覆性的**——它不是在评估器管线上做加法，而是替换了引擎的输入源。前三个变体都通过 `podinfo.NewInformerProvider` 从本地 APIServer informer 获取 Pod 信息，而 iptracker 变体把 `podInfoProvider` 直接赋值为一个 `ipcache.Client`：一个从 bbolt 持久化存储 + 256 条目 LRU 缓存读取、通过 gRPC 与远端 kube-ip-tracker 服务同步的分布式 Pod 信息提供者。

组装流程揭示了多集群场景的完整意图：程序启动时读取 `kube-system` Namespace 的 UID 作为 `clusterID`（跨集群唯一标识）；`--ip-tracker-address` 是必填旗标（缺省直接退出），指向 kube-ip-tracker 的 headless Service；TLS 三件套旗标（`ip-tracker-ca-file` / `cert-file` / `key-file`）可选启用双向认证。informers 只保留 NetworkPolicy 一个——**不再 watch Pods 和 Namespaces**，因为对端归属判断已外包给 ipcache。

NRI 的角色也随之改变：standard 变体中 NRI 解析器作为 informer 的本地补充，而 iptracker 变体用 `podinfo.NewFallbackPodInfoProvider(ipcacheClient, nriIPResolver)` 将两者包装为回退链——IP 缓存优先，NRI 兜底。评估器管线缩减为单一 `IPTrackerNetworkPolicy`，它实现的是标准 NetworkPolicy 语义，但 Pod 归属查询走跨集群通道。

| 组装要素 | standard / npa-* | iptracker 变体 |
|---|---|---|
| Pod 信息来源 | `podinfo.NewInformerProvider`（本地 informer） | `ipcache.Client`（bbolt+LRU+gRPC） |
| NRI 角色 | `LocalResolver` 注入 provider | `FallbackPodInfoProvider` 回退层 |
| 必需 informer | Pods + Namespaces (+Nodes) | 仅 NetworkPolicies |
| 额外旗标 | 无 | `ip-tracker-address`（必填）+ TLS 三件套 |
| 集群身份 | 无 | `clusterID`（kube-system UID） |
| 评估器 | 1~3 个策略评估器 | 单一 `IPTrackerNetworkPolicy` |

Sources: [main.go](cmd/kube-network-policies/iptracker/main.go#L37-L50)、[main.go](cmd/kube-network-policies/iptracker/main.go#L152-L193)、[main.go](cmd/kube-network-policies/iptracker/main.go#L200-L210)、[iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L33-L53)

## kube-ip-tracker：独立的服务端二进制

`cmd/kube-ip-tracker/standard/` 不是评估器变体，而是一个**完全不同职责的服务端程序**，由独立的 `Dockerfile.iptracker` 打包为独立镜像。它内嵌 etcd 作为存储后端（`--etcd-dir`，默认 `./ipcache.etcd`），监听 HTTP 服务（部署清单中为 10999 端口），把本集群的 Pod/Namespace/Node 状态通过 informer 事件处理器实时写入缓存：Pod 的增删改触发 upsert/delete，Namespace 标签变更触发该命名空间下全部 Pod 的重新同步。

它同样以 `kube-system` UID 作为 `clusterID`——这正是 iptracker 变体在数据面侧读取同一标识的原因：gRPC 客户端必须携带匹配的 clusterID 才能正确归属跨集群 IP。两者构成一对多协议：每个集群部署一套 kube-ip-tracker（清单中 `replicas: 2` + headless Service），而策略实施侧的 iptracker 变体通过 `--ip-tracker-address` 跨集群订阅这些缓存服务。ipcache 的存储后端细节（本地、LRU、bbolt、内嵌 etcd）在下一页展开。

Sources: [main.go](cmd/kube-ip-tracker/standard/main.go#L44-L79)、[main.go](cmd/kube-ip-tracker/standard/main.go#L97-L168)、[install-iptracker.yaml](install-iptracker.yaml#L37-L60)

## 构建与分发：ARG 参数化的镜像复用

Makefile 定义了五个 `build-*` 目标，每个目标把对应的 `cmd/` 目录编译为带变体后缀的二进制（如 `bin/kube-network-policies-npa-v1alpha2`）；`make build` 一次性构建全部五个。镜像层的设计更精巧：**单一 Dockerfile 通过 `ARG TARGET_BUILD` 参数化**，构建阶段执行 `make build-${TARGET_BUILD}`，随后统一把产物复制为 `/bin/netpol`——四个 kube-network-policies 变体共用同一个容器入口点，运行时行为完全由镜像内编译进的二进制决定。

| make 目标 | 二进制产物 | Dockerfile | 镜像 Tag 后缀 | 对应安装清单 |
|---|---|---|---|---|
| `build-standard` | `kube-network-policies-standard` | Dockerfile | （无后缀）v1.1.3 | install.yaml |
| `build-npa-v1alpha2` | `kube-network-policies-npa-v1alpha2` | Dockerfile | `-npa-v1alpha2` | install-cnp.yaml |
| `build-npa-v1beta1` | `kube-network-policies-npa-v1beta1` | Dockerfile | `-npa-v1beta1` | install-cnp.yaml（改 tag） |
| `build-iptracker` | `kube-network-policies-iptracker` | Dockerfile | `-iptracker` | install-iptracker.yaml |
| `build-kube-ip-tracker-standard` | `kube-ip-tracker-standard` | Dockerfile.iptracker | 独立仓库 `kube-ip-tracker` | install-iptracker.yaml |

`image-build-*` / `image-push-*` 目标通过 `--build-arg TARGET_BUILD=<variant>` 驱动 buildx，多平台构建覆盖 amd64/arm64/s390x。`images-build` 与 `images-push` 聚合目标依次执行全部五个变体，`release` 直接指向 `images-push`。

Sources: [Makefile](Makefile#L15-L37)、[Dockerfile](Dockerfile#L1-L25)、[Dockerfile.iptracker](Dockerfile.iptracker#L1-L26)

## 安装清单与 RBAC：变体差异的运维投影

三份安装清单是组装差异在集群侧的直接投影。RBAC 差异精确对应各变体实际创建的 informer：standard 需要 pods/namespaces/networkpolicies；install-cnp.yaml 额外增加 `policy.networking.k8s.io` 组的 `clusternetworkpolicies` 与 `nodes` 资源权限；iptracker 变体的 DaemonSet 反而**不需要 pods 权限**（Pod 信息来自 ipcache），只需 namespaces（读取 kube-system UID）与 networkpolicies——RBAC 最小化原则被贯彻到了组装层面。

nfqueue-id 的分配也体现了变体间的隔离意图：standard 部署默认 `98`，npa 变体用 `89`（其 DNS 域名缓存占用相邻的 `90`，即 `QueueID + 1`），iptracker 用 `198`。镜像引用同样遵循变体后缀约定：`v1.1.3`、`v1.1.3-npa-v1alpha2`、`v1.1.3-iptracker`，kube-ip-tracker 则以独立镜像名发布且以 `replicas: 2` Deployment（非 DaemonSet）部署。

Sources: [install.yaml](install.yaml#L71-L76)、[install-cnp.yaml](install-cnp.yaml#L23-L29)、[install-cnp.yaml](install-cnp.yaml#L80-L85)、[install-iptracker.yaml](install-iptracker.yaml#L92-L106)、[install-iptracker.yaml](install-iptracker.yaml#L157-L163)

## CI 验证矩阵：每个变体的测试路径

`.github/workflows/` 为不同变体铺设了差异化的验证路径。npa.yml 仅构建并测试 v1beta1 变体：安装上游 experimental 通道的 ClusterNetworkPolicy CRD 后，运行 network-policy-api 项目的 ClusterNetworkPolicy conformance profile——这意味着 npa 变体的正确性标准是与上游规范的一致性。iptracker.yml 则需要构建**两个镜像**（kube-network-policies:test-iptracker 与 kube-ip-tracker:test），部署完整拓扑后运行 Kubernetes 官方 e2e.test 的 Netpol 套件——用标准 NetworkPolicy 一致性套件验证 iptracker 变体的语义等价性。standard 变体的验证由 bats.yml 与 test.yaml 承担。

| 变体 | CI 工作流 | 验证基准 | 需构建的镜像数 |
|---|---|---|---|
| standard | bats.yml / test.yaml | BATS 套件 + 单测 | 1 |
| npa-v1beta1 | npa.yml | 上游 CNP conformance profile | 1 |
| npa-v1alpha2 | （无专属 e2e，发布走 Makefile） | — | 1 |
| iptracker + kube-ip-tracker | iptracker.yml | K8s e2e Netpol 套件 | 2 |

Sources: [npa.yml](.github/workflows/npa.yml#L38-L47)、[npa.yml](.github/workflows/npa.yml#L113-L139)、[iptracker.yml](.github/workflows/iptracker.yml#L37-L45)、[iptracker.yml](.github/workflows/iptracker.yml#L136-L148)

## 关键结论与延伸阅读

纵观五套二进制的组装差异，可以提炼出三条架构规律。**其一，接口是组装的边界**：`PolicyEvaluator` 与 `PodInfoProvider` 两个接口定义了变体可替换的最大集合，四个 `main.go` 证明数据面对策略语义完全无感知。**其二，组装差异即运维差异**：RBAC、nfqueue-id、镜像 tag、安装清单逐一对应每个变体在编译期做出的依赖选择，不存在运行时裁剪。**其三，复制优于抽象**：v1alpha2 与 v1beta1 的近乎完全重复是有意的工程取舍，换取两套 API 通道的独立演进。

若要深入理解本文涉及的组件，建议按以下路径继续：

- 理解 `PolicyEvaluator` 接口契约与 Verdict 语义的完整定义 → [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)
- npa 变体三层管线中 Admin/Baseline Tier 的评估细节 → [ClusterNetworkPolicy 评估器：Admin/Baseline 两级集群策略与 Tier 语义](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)
- iptracker 变体依赖的 Pod 信息回退机制 → [Pod 信息提供者：Informer、本地解析器与多级 IP 解析回退机制](17-pod-xin-xi-ti-gong-zhe-informer-ben-di-jie-xi-qi-yu-duo-ji-ip-jie-xi-hui-tui-ji-zhi)
- ipcache 四种存储后端与 gRPC 协议的实现 → [kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)
- 仿照 iptracker 插件编写自己的策略评估器 → [编写自定义策略插件：基于 IPTrackerNetworkPolicy 的扩展范式](22-bian-xie-zi-ding-yi-ce-lue-cha-jian-ji-yu-iptrackernetworkpolicy-de-kuo-zhan-fan-shi)
- 构建与发布体系的完整剖析 → [CI 流水线与构建发布：GitHub Actions 工作流、Makefile 与镜像发布](28-ci-liu-shui-xian-yu-gou-jian-fa-bu-github-actions-gong-zuo-liu-makefile-yu-jing-xiang-fa-bu)