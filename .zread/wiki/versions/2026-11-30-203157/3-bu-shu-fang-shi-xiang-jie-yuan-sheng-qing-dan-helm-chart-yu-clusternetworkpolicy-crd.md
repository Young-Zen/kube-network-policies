本项目将 Kubernetes 网络策略的执行逻辑下沉到每个节点的用户态进程，因此"部署"的核心是：把一个以特权模式运行、挂载节点网络命名空间的 **DaemonSet** 放到每个 Linux 节点上。仓库围绕这个核心提供了三条部署路径：**原生 YAML 清单**（三种功能变体）、**Helm Chart**（参数化安装）以及 **ClusterNetworkPolicy CRD 方案**（在标准策略之上叠加集群级策略）。本文面向初学者，逐一拆解每种方式的资源构成、镜像选择与前置条件，帮助你在不同场景下做出正确的部署决策。

Sources: [README.md](README.md#L16-L45)

## 三条部署路径总览

三种方式共享同一套底层机制——都以 `registry.k8s.io/networking/kube-network-policies` 镜像运行 `/bin/netpol` 二进制、以 hostNetwork 监听 NFQUEUE——差异在于打包形态和启用的策略评估器组合。它们的关系可以概括为下图：

```mermaid
flowchart LR
    subgraph 用户选择
        A[原生清单 install.yaml]
        B[Helm Chart]
        C[原生清单 install-cnp.yaml]
    end

    subgraph 集群资源
        D[DaemonSet<br/>standard 变体]
        E[DaemonSet<br/>npa-v1alpha2 变体]
        F[CRD<br/>policy.networking.k8s.io]
    end

    A --> D
    B --> D
    C --> E
    F -.前置安装.- C
    E -->|list/watch| F
```

三条路径的快速决策表如下：

| 部署方式 | 适用场景 | 产物 | 前置条件 |
| --- | --- | --- | --- |
| `install.yaml` | 只要标准 NetworkPolicy | DaemonSet（standard 变体） | 无 |
| `install-cnp.yaml` | 需要集群级 CNP/BANP 策略 | DaemonSet（npa-v1alpha2 变体） | 先安装 network-policy-api 的 CRD |
| `install-iptracker.yaml` | 多集群/跨集群 IP 归因场景 | Deployment + headless Service + DaemonSet | 无 |
| Helm Chart | 希望用 values.yaml 参数化定制 | DaemonSet + SA/RBAC | 无 |

Sources: [README.md](README.md#L16-L45)

## 方式一：原生清单 install.yaml（标准 NetworkPolicy）

`install.yaml` 是最直接的部署方式，一条命令即可完成安装：

```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/kube-network-policies/main/install.yaml
```

这份清单由四段标准 Kubernetes 资源构成，理解它们就理解了这个组件的运行契约。第一段是 **ClusterRole**，授权读取三类只读数据：`pods` 与 `namespaces` 的 `list/watch`（用于把 IP 归属到 Pod 并获取标签）、`networkpolicies` 的 `list/watch`（用于加载策略规则）。整个组件不需要任何写权限，这是一个典型的"只读观测 + 本地执行"安全模型。

Sources: [install.yaml](install.yaml#L2-L21)

第二段 **ClusterRoleBinding** 与第三段 **ServiceAccount** 将上述权限绑定到 `kube-system` 命名空间下的专用服务账号，避免使用 default 账号。第四段是核心的 **DaemonSet**：它以 `hostNetwork: true` 直接使用节点网络栈（因为要挂 NFQUEUE 钩子处理节点上的真实数据包），通过 `nodeSelector: kubernetes.io/os: linux` 限定 Linux 节点，并用 `tolerations: operator: Exists, effect: NoSchedule` 确保控制面节点也会部署。

Sources: [install.yaml](install.yaml#L23-L44)

DaemonSet 的容器定义揭示了运行时的关键契约：镜像 `v1.1.3` 以 `privileged: true` 并附加 `NET_ADMIN` 能力运行（nftables 规则操作需要内核权限）；启动参数为 `/bin/netpol --hostname-override=$(MY_NODE_NAME) --v=2 --nfqueue-id=98`，其中 NFQUEUE 队列 ID 固定为 98；还挂载了两个 hostPath 卷——`/var/run/nri`（NRI 容器运行时插件套接字，用于无竞态获取 Pod IP）和 `/var/run/netns`（节点网络命名空间视图，配置了 `mountPropagation: HostToContainer`）。

Sources: [install.yaml](install.yaml#L70-L104)

## 方式一（变体）：install-cnp.yaml 与 CRD 前置条件

`install-cnp.yaml` 的整体骨架与 `install.yaml` 完全一致，但有三处关键差异。第一处是镜像标签换成了 `v1.1.3-npa-v1alpha2`，即运行内置了 ClusterNetworkPolicy 评估器的二进制变体；第二处是 NFQUEUE 队列 ID 从 98 改为 89，避免与同节点上可能共存的其他变体冲突；第三处也是最重要的一处——RBAC 扩展了两组权限：`nodes` 的 `list/watch`（用于匹配 CNP 规则中的节点 Peer）和 `policy.networking.k8s.io` API 组下 `clusternetworkpolicies` 的 `list/watch`。

Sources: [install-cnp.yaml](install-cnp.yaml#L7-L29)

这里有一个初学者最容易踩的坑：**`install-cnp.yaml` 本身不包含 CRD 定义**。`policy.networking.k8s.io` 这个 API 组必须由外部项目提供，因此安装是两步操作：

```sh
# 第一步：安装 ClusterNetworkPolicy CRD（来自 network-policy-api 项目）
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/network-policy-api/main/config/crd/experimental/policy.networking.k8s.io_clusternetworkpolicies.yaml

# 第二步：部署 DaemonSet
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/kube-network-policies/main/install-cnp.yaml
```

如果跳过第一步，DaemonSet 中的 Pod 会因为 API Server 不认识 `clusternetworkpolicies` 资源而无法完成 Informer 同步，评估器永远达不到 Ready 状态。

Sources: [README.md](README.md#L25-L37)

从代码视角看，CNP 变体的入口直接引用了 `sigs.k8s.io/network-policy-api` 项目的类型与客户端库，为其创建专属的 Informer 工厂来监听 CR 实例——这解释了为什么 RBAC 必须授权该 API 组。

Sources: [cmd/kube-network-policies/npa-v1alpha2/main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L145-L155)

## 方式一（变体）：install-iptracker.yaml 的双组件拓扑

`install-iptracker.yaml` 是三份清单中最复杂的一份（191 行），它部署的是**两个协作组件**。第一个组件 `kube-ip-tracker` 由三段资源构成：ClusterRole（对 `nodes`、`pods`、`namespaces` 拥有 `get/list/watch` 权限，注意比标准变体多了 `get`）、一个 `clusterIP: None` 的 **headless Service**（暴露 gRPC 端口 10999），以及一个 `replicas: 2` 的 **Deployment**——这是整个项目中唯一使用 Deployment 而非 DaemonSet 的工作负载，因为 IP 追踪是集群级服务，不需要每节点一份。

Sources: [install-iptracker.yaml](install-iptracker.yaml#L2-L85)

第二个组件是常规的 `kube-network-policies` DaemonSet，运行 `v1.1.3-iptracker` 镜像，通过 `--ip-tracker-address=kube-ip-tracker.kube-system.svc.cluster.local:10999` 参数连接到第一个组件。这里藏着一个精妙的 DNS 细节：该 DaemonSet 显式设置了 `dnsPolicy: ClusterFirstWithHostNet`。由于 Pod 以 hostNetwork 运行，默认 DNS 策略无法解析集群内 Service 域名，只有这个策略才能让 `kube-ip-tracker.kube-system.svc.cluster.local` 这个 FQDN 被正确解析——这也是三份清单中唯一必须用 Cluster DNS 的变体。

Sources: [install-iptracker.yaml](install-iptracker.yaml#L146-L163)

三份原生清单的差异汇总如下：

| 维度 | install.yaml | install-cnp.yaml | install-iptracker.yaml |
| --- | --- | --- | --- |
| 镜像标签 | `v1.1.3` | `v1.1.3-npa-v1alpha2` | `v1.1.3-iptracker` |
| 工作负载 | DaemonSet | DaemonSet | Deployment(×2) + DaemonSet |
| NFQUEUE ID | 98 | 89 | 198 |
| dnsPolicy | 未显式设置 | `ClusterFirst` | `ClusterFirstWithHostNet` |
| 策略 API 权限 | pods/ns + networkpolicies | 额外 + nodes + clusternetworkpolicies | iptracker 用 nodes/pods/ns；DaemonSet 用 namespaces + networkpolicies |
| 前置条件 | 无 | 先装 CRD | 无 |

Sources: [install.yaml](install.yaml#L42-L104), [install-cnp.yaml](install-cnp.yaml#L50-L113), [install-iptracker.yaml](install-iptracker.yaml#L106-L191)

## 方式二：Helm Chart 参数化部署

仓库在 `charts/kube-network-policies/` 下提供了一个精简的 Helm Chart（apiVersion v2），适合需要调整节点亲和性、资源配额或注入环境变量的生产场景。Chart 只含三个模板：`_helpers.tpl`（命名与标签辅助函数）、`serviceaccount.yaml`（ServiceAccount + ClusterRole + ClusterRoleBinding 三合一体）和 `daemonset.yaml`。

Sources: [charts/kube-network-policies/Chart.yaml](charts/kube-network-policies/Chart.yaml#L1-L7), [charts/kube-network-policies/templates/_helpers.tpl](charts/kube-network-policies/templates/_helpers.tpl#L1-L64)

安装只需一条命令（README 推荐）：

```sh
helm install kube-network-policies -n kube-system charts/kube-network-policies
```

Chart 生成的 DaemonSet 与 `install.yaml` 高度一致：同样的 hostNetwork、Linux 节点选择器、特权安全上下文、`--nfqueue-id=98` 启动参数。values.yaml 将可定制项收敛为四个维度，初学者重点关注 `daemonset` 段即可：

| values.yaml 参数 | 默认值 | 作用 |
| --- | --- | --- |
| `image.repository` / `tag` | `registry.k8s.io/networking/kube-network-policies` / `v1.1.3` | 镜像与版本 |
| `serviceAccount.name` | `kube-network-policies` | 服务账号名 |
| `daemonset.nodeSelector` | `kubernetes.io/os: linux` | 节点选择 |
| `daemonset.tolerations` | 容忍所有 NoSchedule | 确保覆盖控制面节点 |
| `daemonset.securityContext` | privileged + NET_ADMIN | 内核网络操作所需权限 |
| `daemonset.resources` | 100m CPU / 50Mi 内存 | 资源请求 |
| `daemonset.extraEnv` | `[]` | 注入额外环境变量 |

Sources: [charts/kube-network-policies/values.yaml](charts/kube-network-policies/values.yaml#L1-L30), [charts/kube-network-policies/templates/daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L22-L70)

**初学者必须注意的一个差异**：Helm 版本的 DaemonSet 只挂载了 `/lib/modules`（只读），**没有**挂载原生清单中的 `/var/run/nri` 和 `/var/run/netns`。这意味着默认通过 Helm 部署时，NRI 运行时集成与节点网络命名空间相关功能处于未挂载状态——如果你依赖这些能力，需要自行向模板追加卷挂载，或回退到原生清单方式。

Sources: [charts/kube-network-policies/templates/daemonset.yaml](charts/kube-network-policies/templates/daemonset.yaml#L53-L61), [install.yaml](install.yaml#L92-L99)

RBAC 方面，Chart 与 `install.yaml` 的权限模型一致（pods/namespaces/networkpolicies 的 list/watch），并通过 `_helpers.tpl` 的 `serviceAccountName` 辅助函数保持命名可定制。

Sources: [charts/kube-network-policies/templates/serviceaccount.yaml](charts/kube-network-policies/templates/serviceaccount.yaml#L11-L50)

## 方式三：ClusterNetworkPolicy CRD 方案的工作原理

理解 CNP 部署方式的关键，是分清"**谁提供 API**"与"**谁消费 API**"。CRD 由 `sigs.k8s.io/network-policy-api` 项目安装并注册到 API Server；本项目只提供消费端——一个编译进 `npa-v1alpha2` 变体的策略评估器插件。整个数据流如下：

```mermaid
flowchart TD
    A[network-policy-api 项目<br/>提供 CRD] -->|kubectl apply| B[API Server 注册<br/>policy.networking.k8s.io]
    C[install-cnp.yaml] -->|部署| D[DaemonSet<br/>npa-v1alpha2 变体]
    B -->|list/watch 授权| D
    D -->|Informer 同步| E[CNP 缓存<br/>cnpLister]
    E --> F[策略评估流水线]
    subgraph F [按固定顺序逐个询问]
        F1[CNP AdminTier]
        F2[标准 NetworkPolicy]
        F3[CNP BaselineTier]
    end
```

Sources: [cmd/kube-network-policies/npa-v1alpha2/main.go](cmd/kube-network-policies/npa-v1alpha2/main.go#L177-L212)

评估流水线的组装顺序体现了 Admin/Baseline 的分层语义：Admin 层的 ClusterNetworkPolicy 最先被询问，其次是标准 NetworkPolicy，最后是 Baseline 层兜底。同一个二进制内，两种 CNP（Admin 与 Baseline）复用同一个 `ClusterNetworkPolicy` 插件类型，仅在构造时传入不同的 Tier 参数。

Sources: [plugins/npa-v1alpha2/clusternetworkpolicy.go](plugins/npa-v1alpha2/clusternetworkpolicy.go#L26-L44)

还有一个与部署直接相关的设计细节：CNP 插件的 `ManagedIPs()` 方法返回 `(nil, true)`，即指示数据面**将全部流量导入用户态评估**。这与标准 NetworkPolicy 的"按需捕获目标 IP"模式不同——因为 Baseline 策略要对所有未匹配流量施加默认拒绝，必须看到每一个数据包才能保证语义正确。这也解释了为什么 CNP 变体对节点资源消耗预期更高。

Sources: [plugins/npa-v1alpha2/clusternetworkpolicy.go](plugins/npa-v1alpha2/clusternetworkpolicy.go#L63-L67)

## 镜像体系：一个 Dockerfile 如何产出四种变体

三种部署方式引用的不同镜像标签（`v1.1.3`、`v1.1.3-npa-v1alpha2`、`v1.1.3-iptracker`）来自同一个 Dockerfile。其核心机制是一个 `TARGET_BUILD` 构建参数：构建阶段执行 `make build-${TARGET_BUILD}` 编译对应的 main.go 入口，随后将产物统一复制为 `/bin/netpol`。**入口路径永远相同，变的只是编译进去的策略插件集合**。

Sources: [Dockerfile](Dockerfile#L1-L25)

Makefile 为每个变体定义了对应的构建与推送目标，标签格式为 `$(TAG)-变体名`，默认构建多平台镜像（linux/amd64、arm64、s390x），通过 `make release` 聚合推送全部变体：

| Make 目标 | 编译入口 | 产物镜像标签后缀 |
| --- | --- | --- |
| `build-standard` | `cmd/kube-network-policies/standard` | （无后缀） |
| `build-npa-v1alpha2` | `cmd/kube-network-policies/npa-v1alpha2` | `-npa-v1alpha2` |
| `build-npa-v1beta1` | `cmd/kube-network-policies/npa-v1beta1` | `-npa-v1beta1` |
| `build-iptracker` | `cmd/kube-network-policies/iptracker` | `-iptracker` |
| `build-kube-ip-tracker-standard` | `cmd/kube-ip-tracker/standard` | 独立镜像 `kube-ip-tracker` |

Sources: [Makefile](Makefile#L27-L41), [Makefile](Makefile#L44-L91)

这套变体体系与部署清单一一对应：`install.yaml` 用 standard，`install-cnp.yaml` 用 npa-v1alpha2，`install-iptracker.yaml` 同时用到 iptracker 变体和独立的 kube-ip-tracker 镜像。

## 部署故障排查速查

| 现象 | 可能原因 | 验证方法 |
| --- | --- | --- |
| `install-cnp.yaml` 的 Pod 反复崩溃 | 未先安装 CRD | `kubectl get crd clusternetworkpolicies.policy.networking.k8s.io` |
| iptracker 变体连不上追踪服务 | hostNetwork 下 DNS 策略被改动 | 确认 dnsPolicy 为 `ClusterFirstWithHostNet` |
| 两种变体在同一节点冲突 | NFQUEUE 队列 ID 撞号 | 检查 args 中 `--nfqueue-id`（98/89/198 互不相同） |
| Helm 部署后 NRI 功能不生效 | Chart 默认未挂载 `/var/run/nri` | 对比 daemonset 模板与原生清单的卷挂载 |
| Pod 处于 NotReady | 节点内核缺少 nftables/NFQUEUE 支持 | 确认已挂载 `/lib/modules` 且内核模块可用 |

## 选型建议与阅读进阶

对初学者的选型建议可以浓缩为一句话：**先用 `install.yaml` 验证标准 NetworkPolicy 场景，确有集群级分层策略需求时再切换到 CRD 方案，需要参数化定制时选 Helm**。切换变体时务必注意三份清单使用不同的 NFQUEUE 队列 ID，这是为同一节点共存多个变体预留的隔离机制。

部署完成只是起点，建议按以下路径继续深入：

1. 理解启动参数与运行模式的完整语义：[命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)
2. 搞清楚部署的 DaemonSet 在数据包路径上到底做了什么：[数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)
3. 深入 CNP 变体的 Admin/Baseline Tier 语义：[ClusterNetworkPolicy 评估器：Admin/Baseline 两级集群策略与 Tier 语义](11-clusternetworkpolicy-ping-gu-qi-admin-baseline-liang-ji-ji-qun-ce-lue-yu-tier-yu-yi)
4. 若选择了 iptracker 变体，了解其双组件协作机制：[kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)