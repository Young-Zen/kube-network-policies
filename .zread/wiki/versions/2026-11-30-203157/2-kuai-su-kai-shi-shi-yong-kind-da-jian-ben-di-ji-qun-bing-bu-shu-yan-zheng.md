本页面向初次接触 kube-network-policies 的开发者，目标是让你在本机 Docker 环境中，用大约十五分钟完成一次完整的闭环体验：使用 KIND 创建一个全新的本地 Kubernetes 集群、选择三种方式之一部署 kube-network-policies 代理、并通过一个真实存在的 NetworkPolicy 隔离实验验证"该通的流量通、该断的流量断"。本页所有命令与配置均直接取自仓库中的官方快速开始文档和端到端测试脚本，可以照抄执行。

Sources: [README.md](README.md#L9-L17), [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L7-L21)

## 本指南将完成什么

从第一性原理出发，kube-network-policies 是一个以 DaemonSet 形态运行在每个 Linux 节点上的用户态代理：它向节点的 nftables 注册 NFQUEUE 规则，把"新建连接的首个数据包"送入用户态，由内置策略引擎给出 accept 或 drop 判决后再回注内核。因此在本地验证它，本质上就是三件事：创建一个内核具备 nftables/NFQUEUE 能力的 Linux 环境（KIND 节点容器天然满足）、把代理部署进集群、再用一个最小化的连通性实验确认策略语义正确生效。

Sources: [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L33-L42), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L243-L248)

先通过一张架构总览建立全局认知：开发者用 kubectl 提交 NetworkPolicy 并存入 API Server，代理通过 list/watch 同步策略；节点上业务 Pod 的首个数据包被 NFQUEUE 规则劫持并送入代理评估，判决结果回注内核。理解了这条链路，本页之后的每一步操作都能对应到图中一个具体环节。

```mermaid
flowchart TB
    USER["开发者<br/>kubectl apply NetworkPolicy"] --> API["API Server<br/>存储 NetworkPolicy"]
    API -->|"list / watch 策略"| AGENT["kube-network-policies 代理<br/>DaemonSet，每节点一个<br/>hostNetwork + privileged"]
    AGENT -->|"同步 nftables 规则"| NFT["NFQUEUE 队列<br/>queue num 98"]
    PKT["业务 Pod 的首个数据包"] --> NFT
    NFT -->|"送入用户态评估"| AGENT
    AGENT -->|"accept / drop 判决回注"| NFT
```

Sources: [install.yaml](install.yaml#L42-L103), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L33-L42)

本指南会用到仓库中以下关键文件，建议先在本地克隆代码仓库以便对照：

```
kube-network-policies/
├── README.md                  # 官方 Quick Start 安装命令
├── install.yaml               # 标准 NetworkPolicy 部署清单
├── install-cnp.yaml           # ClusterNetworkPolicy 变体清单
├── charts/kube-network-policies/  # Helm Chart
├── Makefile                   # 本地构建目标（可选进阶）
├── Dockerfile                 # 镜像构建定义（可选进阶）
└── tests/
    ├── setup_suite.bash       # KIND 集群的标准创建方式
    └── e2e_standard.bats      # 第四步实验的原始出处
```

Sources: [README.md](README.md#L1-L17), [tests/setup_suite.bash](tests/setup_suite.bash#L1-L39)

开始之前请确认以下工具已就绪，其中 Go 与 Helm 仅在特定分支步骤中才需要：

| 工具 | 用途 | 说明 |
| --- | --- | --- |
| Docker | 承载 KIND 节点容器 | 必须处于运行状态 |
| KIND | 创建本地 Kubernetes 集群 | 参考 KIND 官方安装文档 |
| kubectl | 与集群交互 | 与集群版本兼容即可 |
| Helm（可选） | 以 Chart 方式安装 | 仅 Helm 安装分支需要 |
| Go 1.27 + make（可选） | 从源码构建本地镜像 | 仅"从源码构建"一节需要 |

Sources: [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L9-L13), [.go-version](.go-version#L1), [charts/kube-network-policies/values.yaml](charts/kube-network-policies/values.yaml#L1-L4)

整个快速开始的完整旅程如下图所示，后续各节将逐一展开：

```mermaid
flowchart TD
    A["准备工具<br/>Docker / KIND / kubectl"] --> B["kind create cluster<br/>创建本地集群"]
    B --> C{"选择安装方式"}
    C -->|"原生清单"| D["kubectl apply -f install.yaml"]
    C -->|"CNP 变体"| E["先装 CRD<br/>再 apply install-cnp.yaml"]
    C -->|"Helm"| F["helm install ...<br/>charts/kube-network-policies"]
    D --> G["确认 kube-system 下<br/>代理 Pod 全部 Running"]
    E --> G
    F --> G
    G --> H["策略隔离实验<br/>按命名空间放行流量"]
    H --> I["查看判决日志与指标<br/>:9080/metrics"]
```

Sources: [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L15-L70)

## 第一步：创建 KIND 集群

最简路径只需一条命令，创建名为 kube-net-pol 的集群。KIND 的节点本质上是 Linux 容器，自带 nftables 与 conntrack 能力，因此无论宿主机是 Windows、macOS 还是 Linux，都可以照此执行。

```sh
kind create cluster --name kube-net-pol
```

Sources: [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L15-L21)

如果希望本地环境与项目 CI 的端到端测试保持一致——双栈网络（同时具备 IPv4 与 IPv6）、一个控制平面节点加两个工作节点——可以改用仓库测试套件中定义的集群配置。配置中的 `ipFamily: dual` 会让每个 Pod 同时获得 IPv4 与 IPv6 地址，方便后续验证 IPv6 策略场景。

```sh
cat <<EOF | kind create cluster \
    --name netpol-test-cluster \
    -v7 --wait 1m --retain --config=-
  kind: Cluster
  apiVersion: kind.x-k8s.io/v1alpha4
  networking:
    ipFamily: dual
  nodes:
  - role: control-plane
  - role: worker
  - role: worker
EOF
```

Sources: [tests/setup_suite.bash](tests/setup_suite.bash#L16-L27)

**新手必读的关键陷阱**：KIND 自带的 CNI 插件 kindnetd 本身也会实施 NetworkPolicy。若不处理，两套组件会对同一批流量各自判决，实验结果将不可信。项目端到端测试的做法是把 kindnetd 的镜像回退到一个不执行网络策略的旧版本，本地实验也强烈建议执行同样操作：

```sh
kubectl -n kube-system set image ds kindnet \
  kindnet-cni=docker.io/kindest/kindnetd:v20230809-80a64d96
```

Sources: [tests/setup_suite.bash](tests/setup_suite.bash#L29-L30)

## 第二步：部署 kube-network-policies

官方提供三种安装入口，按验证目标选择其一即可：只验证标准 Kubernetes NetworkPolicy 用原生清单；要体验集群级的 ClusterNetworkPolicy（Admin 与 Baseline 两级策略）用 CNP 清单；希望参数可定制则用 Helm。三者部署的都是同一形态的 DaemonSet，差异仅在装配的策略引擎变体与 NFQUEUE 队列编号上。

| 安装方式 | 命令要点 | 镜像 | NFQUEUE 队列 | 适用场景 |
| --- | --- | --- | --- | --- |
| 原生清单 install.yaml | `kubectl apply -f <URL>` | `kube-network-policies:v1.1.3` | 98 | 标准 NetworkPolicy 验证 |
| CNP 清单 install-cnp.yaml | 先装 CRD，再 apply 清单 | `kube-network-policies:v1.1.3-npa-v1alpha2` | 89 | 集群级 Admin/Baseline 策略 |
| Helm Chart | `helm install -n kube-system` | repository 与 tag 可在 values.yaml 覆盖 | 继承 chart 默认值 | 需要自定义配置的场景 |

Sources: [README.md](README.md#L11-L33), [install.yaml](install.yaml#L70-L76), [install-cnp.yaml](install-cnp.yaml#L80-L85), [charts/kube-network-policies/values.yaml](charts/kube-network-policies/values.yaml#L1-L4)

**方式 A：标准 NetworkPolicy（推荐首选）**。一条命令安装官方发布镜像：

```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/kube-network-policies/main/install.yaml
```

Sources: [README.md](README.md#L13-L17), [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L27-L34)

**方式 B：ClusterNetworkPolicy 变体**。先安装 Network Policy API 的实验版 CRD，再部署装配了 ClusterNetworkPolicy 引擎的 DaemonSet：

```sh
# 安装 ClusterNetworkPolicy CRD
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/network-policy-api/main/config/crd/experimental/policy.networking.k8s.io_clusternetworkpolicies.yaml

# 部署 CNP 版 DaemonSet
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/kube-network-policies/main/install-cnp.yaml
```

Sources: [README.md](README.md#L19-L27), [install-cnp.yaml](install-cnp.yaml#L23-L29)

**方式 C：Helm Chart**。适合需要在部署时调整镜像仓库、资源配额等参数的场景：

```sh
helm install kube-network-policies -n kube-system charts/kube-network-policies
```

Sources: [README.md](README.md#L29-L33), [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L49-L55)

理解清单内容有助于后续排障。以 install.yaml 为例，它包含三组资源，其分工如下表所示：

| 清单资源 | 作用 |
| --- | --- |
| ClusterRole + ClusterRoleBinding | 授予 list/watch pods、namespaces、networkpolicies 的只读权限 |
| ServiceAccount | 代理在 kube-system 命名空间下的运行身份 |
| DaemonSet | hostNetwork 运行、privileged + NET_ADMIN 能力、执行 `/bin/netpol --nfqueue-id=98`、挂载 `/var/run/nri` 与 `/var/run/netns`、限定 Linux 节点 |

Sources: [install.yaml](install.yaml#L2-L21), [install.yaml](install.yaml#L42-L103)

DaemonSet 为什么需要特权？因为代理必须直接操作宿主机网络命名空间中的 nftables 规则，并打开 NFQUEUE 套接字接收被拦截的数据包；挂载 `/var/run/nri` 用于与容器运行时集成、`/var/run/netns` 用于访问网络命名空间。容器镜像本身极为精简——多阶段构建最终只把编译出的 `/bin/netpol` 二进制复制进 distroless 基础镜像。

Sources: [install.yaml](install.yaml#L77-L102), [Dockerfile](Dockerfile#L19-L25)

## 第三步：验证安装状态

最基本的信号是 kube-system 命名空间下带 `app=kube-network-policies` 标签的 Pod 全部处于 Running 状态。官方快速开始建议的检查命令与期望输出如下：

```sh
kubectl get pods -n kube-system -l app=kube-network-policies
```

期望输出（每个节点一个代理 Pod）：

```
NAME                          READY   STATUS    RESTARTS   AGE
kube-network-policies-xxxxx   1/1     Running   0          30s
```

Sources: [site/content/docs/quick-start.md](site/content/docs/quick-start.md#L57-L70)

更严格的做法是用 `kubectl wait` 显式等待就绪，这也是项目端到端测试的标准动作；随后可查看代理日志确认程序已正常启动——代理在启动时会打印 go 版本与构建信息，便于核对运行的确实是你期望的版本：

```sh
kubectl wait --for=condition=ready pods --namespace=kube-system -l k8s-app=kube-network-policies
kubectl logs -n kube-system -l k8s-app=kube-network-policies --tail=20
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L17-L19), [pkg/cmd/cmd.go](pkg/cmd/cmd.go#L96-L111)

想进一步确认数据面已接管流量，可以进入任意 KIND 节点容器，检查 nftables 规则集中是否出现了指向安装时配置队列号的规则——标准清单使用 `--nfqueue-id=98`，CNP 清单使用 `--nfqueue-id=89`。规则命中后数据包会被送入用户态代理评估，其背后的完整机制将在数据面架构章节展开：

```sh
docker exec kube-net-pol-worker nft list ruleset | grep -i queue
```

Sources: [install.yaml](install.yaml#L72-L76), [install-cnp.yaml](install-cnp.yaml#L81-L85), [pkg/dataplane/controller.go](pkg/dataplane/controller.go#L243-L248)

代理还内置了 Prometheus 指标服务，默认监听 `:9080` 的 `/metrics` 端点，可以观察 NFQUEUE 队列深度、丢弃计数等运行时指标——这是判断代理是否健康工作的另一种方式，无需登录节点容器：

Sources: [pkg/cmd/cmd.go](pkg/cmd/cmd.go#L44), [docs/testing/README.md](docs/testing/README.md#L7)

## 第四步：运行第一个策略验证实验

这是整个快速开始最有价值的部分：我们复刻端到端测试中"按命名空间放行流量"的经典场景。在 default 命名空间部署一个 httpd 服务，创建 dev（打标 purpose=testing）与 prod（打标 purpose=production）两个命名空间，随后应用一条只允许 production 命名空间访问 web 的 NetworkPolicy，最后从两个命名空间分别发起 curl，验证"一通一断"的隔离效果。

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L27-L38), [tests/e2e_standard.bats](tests/e2e_standard.bats#L133-L167)

实验步骤的整体流程如下：

```mermaid
flowchart TD
    S1["创建 dev / prod 命名空间<br/>并打 purpose 标签"] --> S2["default 命名空间<br/>运行 web 服务并暴露 80 端口"]
    S2 --> S3["应用 NetworkPolicy<br/>web-allow-prods<br/>namespaceSelector purpose=production"]
    S3 --> S4["等待策略同步<br/>约 1~2 秒"]
    S4 --> S5["从 dev 客户端 curl<br/>预期 fail"]
    S4 --> S6["从 prod 客户端 curl<br/>预期 ok"]
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L133-L167)

**步骤 1**：创建两个带标签的命名空间，并在 default 命名空间暴露一个 web 服务（与测试套件的准备工作完全一致）：

```sh
kubectl create namespace dev
kubectl label namespace/dev purpose=testing
kubectl create namespace prod
kubectl label namespace/prod purpose=production
kubectl run web --image=httpd:2 --labels="app=web" --expose --port=80
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L27-L38), [tests/setup_suite.bash](tests/setup_suite.bash#L32)

**步骤 2**：应用 `web-allow-prods` 策略——只放行来自 `purpose=production` 命名空间的入站流量，然后等待策略同步到各节点的代理（测试脚本在此处显式 sleep，这一步不可省略）：

```sh
kubectl apply -f - <<EOF
kind: NetworkPolicy
apiVersion: networking.k8s.io/v1
metadata:
  name: web-allow-prods
spec:
  podSelector:
    matchLabels:
      app: web
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          purpose: production
EOF

# 等待策略同步
sleep 2
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L136-L152)

**步骤 3**：分别从两个命名空间发起验证性请求，与端到端测试中的断言完全对应：

```sh
# 从 dev（purpose=testing）访问：预期输出 fail
kubectl run test-dev --namespace=dev --image=registry.k8s.io/e2e-test-images/agnhost:2.39 \
  --restart=Never -i --command -- \
  bash -c "curl -q -s --connect-timeout 5 --output /dev/null http://web.default && echo ok || echo fail"

# 从 prod（purpose=production）访问：预期输出 ok
kubectl run test-prod --namespace=prod --image=registry.k8s.io/e2e-test-images/agnhost:2.39 \
  --restart=Never -i --command -- \
  bash -c "curl -q -s --connect-timeout 5 --output /dev/null http://web.default && echo ok || echo fail"
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L153-L163)

两条命令的预期结果与判定依据汇总如下：

| 操作 | 来源命名空间与标签 | 目标 | 预期输出 | 判定依据 |
| --- | --- | --- | --- | --- |
| 禁止路径 | dev（purpose=testing） | http://web.default | `fail` | 策略仅放行 purpose=production |
| 放行路径 | prod（purpose=production） | http://web.default | `ok` | 命中 namespaceSelector 规则 |

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L153-L163)

如果两条 curl 都返回 ok，最常见的原因是没有等待策略同步——端到端测试在应用策略后专门 sleep 1 到 2 秒再发起请求。另外要注意本项目的核心设计哲学：只拦截"新建连接的首个数据包"，因此验证时不要使用 HTTP keep-alive 等连接复用手段；示例中的 curl 每次都会建立全新连接，恰好是理想的测试模式。

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L151-L152), [docs/testing/README.md](docs/testing/README.md#L11)

实验结束后删除策略与临时 Pod，把集群恢复到干净状态：

```sh
kubectl delete networkpolicy web-allow-prods
kubectl delete pod test-dev test-prod --ignore-not-found
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L165-L167)

**可选进阶实验**：若想体验更强的隔离语义，可以照搬测试套件中的 `default-deny-all` 策略——选中命名空间内全部 Pod 并同时声明 Ingress 与 Egress 两种策略类型；随后部署一个带 TCP 存活探针的应用，验证探针流量在默认拒绝策略下仍能正常工作，这正是 `liveness probes` 端到端测试所覆盖的场景：

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: dev
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L77-L91)

## （可选）从源码构建本地镜像并加载到 KIND

需要调试自己修改过的代码时，可以用 make 构建标准变体镜像并直接加载进 KIND 集群，再用替换镜像引用的方式安装——这正是端到端测试的标准做法。`make image-build-standard` 目标会先编译 `cmd/kube-network-policies/standard` 入口（Go 1.27，产物为 `/bin/netpol`），再通过 buildx 打成 distroless 镜像并 `--load` 到本地 Docker。

Sources: [Makefile](Makefile#L19-L21), [Makefile](Makefile#L59-L63), [Dockerfile](Dockerfile#L4-L22)

| 步骤 | 命令 | 说明 |
| --- | --- | --- |
| 1. 构建镜像 | `TAG=test-standard make image-build-standard` | 编译 standard 变体并加载到本地 Docker |
| 2. 装载进集群 | `kind load docker-image <镜像> --name kube-net-pol` | 把本地镜像推入 KIND 节点 |
| 3. 替换清单镜像引用 | `sed` 替换 install.yaml 中的镜像行 | 测试套件还会同时把 `--v=2` 调为 `--v=4` |
| 4. 应用并等待就绪 | `kubectl apply -f -` + `kubectl wait` | 与第三步相同 |

完整的命令序列如下：

```sh
TAG=test-standard make image-build-standard
kind load docker-image registry.k8s.io/networking/kube-network-policies:test-standard --name kube-net-pol
sed -e "s#registry.k8s.io/networking/kube-network-policies.*#registry.k8s.io/networking/kube-network-policies:test-standard#" install.yaml | kubectl apply -f -
kubectl wait --for=condition=ready pods --namespace=kube-system -l k8s-app=kube-network-policies
```

Sources: [tests/e2e_standard.bats](tests/e2e_standard.bats#L3-L19), [Makefile](Makefile#L10-L13)

## 清理环境

KIND 集群用完即删是一条好习惯。项目测试套件在 teardown 阶段会先把节点日志导出到 `_artifacts` 目录再删除集群——调试失败场景时建议保留这一步，节点级日志对定位数据面问题非常有用：

```sh
kind export logs ./_artifacts --name kube-net-pol
kind delete cluster --name kube-net-pol
```

Sources: [tests/setup_suite.bash](tests/setup_suite.bash#L35-L39)

## 常见问题排查

| 症状 | 可能原因 | 处理方式 |
| --- | --- | --- |
| Pod 处于 ImagePullBackOff | 本地无法拉取 registry.k8s.io 镜像 | 预先拉取镜像并用 `kind load docker-image` 装载（见上一节） |
| 策略不生效，两条 curl 都 ok | KIND 自带 kindnetd 也在实施 NetworkPolicy，或策略尚未同步 | 回退 kindnetd 镜像版本；应用策略后 sleep 1~2 秒再测试 |
| 两条 curl 都 fail | 命名空间标签或 podSelector 不匹配 | 核对 dev/prod 的 purpose 标签与 web 的 app=web 标签 |
| 节点日志出现 nfqueue/nftables 错误 | 内核 netfilter 兼容性问题 | 了解默认开启的 netfilter bug 1766 修复选项 |
| 想观察每个数据包的判决过程 | 默认只记录被拒绝的判决 | 调整 `--log-verdicts=all` 或提高 `--v` 日志级别 |

Sources: [tests/setup_suite.bash](tests/setup_suite.bash#L29-L30), [tests/e2e_standard.bats](tests/e2e_standard.bats#L151-L152), [pkg/cmd/cmd.go](pkg/cmd/cmd.go#L42-L49)

排障时应优先查看代理日志中的判决记录：默认模式下被拒绝的数据包会被异步写入日志（deny 模式），这是判断"代理是否按预期拦截"的第一手证据；若想同时记录被放行的数据包，可通过 `--log-verdicts=all` 开启。需要注意这些命令行参数的完整语义属于部署配置话题，本页不展开。

Sources: [pkg/cmd/cmd.go](pkg/cmd/cmd.go#L49)

## 下一步阅读

完成本页实验后，建议按照以下顺序逐步深入：先了解三种部署方式的完整差异与 CRD 细节（承接第二步），再掌握代理的全部命令行参数与运行模式（承接 install.yaml 中的 args），然后进入数据面架构理解 NFQUEUE 拦截与判决回注的完整生命周期（承接第三步的节点级验证）；第四步实验的完整自动化版本则由 BATS 端到端测试章节覆盖。

| 页面 | 与本页的关系 |
| --- | --- |
| [项目概述：基于 NFQUEUE 的用户态网络策略实施](1-xiang-mu-gai-shu-ji-yu-nfqueue-de-yong-hu-tai-wang-luo-ce-lue-shi-shi) | 先行阅读：理解 NFQUEUE 用户态实施的总体思路 |
| [部署方式详解：原生清单、Helm Chart 与 ClusterNetworkPolicy CRD](3-bu-shu-fang-shi-xiang-jie-yuan-sheng-qing-dan-helm-chart-yu-clusternetworkpolicy-crd) | 第二步的完整展开：清单、Helm、CRD 深度对比 |
| [命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang) | install.yaml 中 args 选项的逐项详解 |
| [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-li-jie-de-she-ji-zhe-xue) | 第三步 NFQUEUE 验证背后的机制 |
| [数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng) | 第四步实验中数据包的完整旅程 |
| [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-dao-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao) | 本页实验的自动化出处与系统排障方法 |
| [Prometheus 指标体系：数据面与策略引擎的关键度量与 :9080 指标端点](23-prometheus-zhi-biao-ti-xi-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian) | 第三步 :9080 端点的指标详解 |
| [判决日志：deny/all/none 模式、脱离包处理路径的异步日志与 JSON 结构化输出](24-pan-jue-ri-zhi-deny-all-none-mo-shi-tuo-chi-bao-chu-li-lu-jing-de-yi-bu-ri-zhi-yu-json-jie-gou-hua-shu-chu) | 排查表中判决日志的深入解读 |