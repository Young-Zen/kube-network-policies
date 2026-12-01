本页面向初学者拆解 kube-network-policies 项目的持续集成（CI）与发布体系。项目将**所有构建逻辑收敛到 Makefile**，由 **GitHub Actions** 承担测试门禁与文档发布，最终借助 **Kubernetes 社区的 Cloud Build 基础设施与 image-promoter 脚本**把镜像从 staging 暂存仓库"晋升"到官方 registry.k8s.io。读完本页，你将能理解任何一个 PR 会触发哪些检查、一个 release tag 如何变成用户可拉取的官方镜像。

## 一图看懂：三层构建发布体系

整套体系可以概括为三个层次：**开发者提交 → CI 门禁矩阵 → 发布晋升链路**。前两层保证"合进去的代码是好的"，第三层保证"发布出去的镜像是可追溯的"。

```mermaid
flowchart TB
    subgraph Dev["开发者"]
        PR["Pull Request / Push"]
    end
    subgraph GH["GitHub Actions 门禁"]
        TEST["test.yaml<br/>单测 + race + lint"]
        E2E["e2e.yml<br/>standard 变体"]
        NPA["npa.yml<br/>npa-v1beta1 变体"]
        IPT["iptracker.yml<br/>iptracker 双镜像"]
        BATS["bats.yml<br/>BATS 套件"]
        VAL["validate-images.yaml<br/>清单镜像校验"]
        PAGES["deploy-github-pages.yml<br/>Hugo 文档站点"]
    end
    subgraph Rel["发布链路"]
        TAG["OWNER 打签名 tag"] --> GCB["Cloud Build 执行 make release"]
        GCB --> STAGE["gcr.io/k8s-staging-networking<br/>staging 镜像"]
        STAGE --> PROM["make promote-images"]
        PROM --> K8SIO["kubernetes/k8s.io 晋升 PR"]
        PROM --> MAN["本仓库清单更新 PR"]
    end
    PR --> TEST & E2E & NPA & IPT & BATS & VAL
    PR --> PAGES
```

理解这张图的关键是区分**两种镜像仓库**：`gcr.io/k8s-staging-networking` 是 Kubernetes 社区给每个项目分配的"暂存区"，任何一次代码合并产生的镜像都先进这里；而 `registry.k8s.io` 是社区官方生产仓库，只有经过 image-promoter 流程审批的镜像才能进入。这种设计保证生产镜像始终有明确的审批记录。

Sources: [Makefile](Makefile#L10-L12), [cloudbuild.yaml](cloudbuild.yaml#L6-L11), [hack/image-promoter/.image-promoter.json](hack/image-promoter/.image-promoter.json#L2-L3)

## Makefile：所有构建的单一入口

Makefile 是整个体系的"总开关"。文件顶部定义了三个决定产物形态的核心变量：`IMAGE_NAME`（默认 `kube-network-policies`）、`REGISTRY`（默认 staging 仓库 `gcr.io/k8s-staging-networking`）、`TAG`（默认按 `v日期-git短hash` 自动生成，例如 `v20250101-abc1234`）以及多架构 `PLATFORMS` 列表。特别注意 `CGO_ENABLED=0` 被全局导出——这意味着构建产物是静态链接的二进制，可以直接放进后面会讲到的 distroless 精简镜像中。

Sources: [Makefile](Makefile#L4-L13)

### 五个二进制变体

`make build` 一次性产出五个二进制文件，对应项目的多套运行变体（变体间的功能差异详见[多套二进制变体](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)页面）：

| Make 目标 | 输出二进制 | 源码入口 | 对应镜像 tag |
|---|---|---|---|
| `build-standard` | `kube-network-policies-standard` | `cmd/kube-network-policies/standard` | `{TAG}` |
| `build-npa-v1alpha2` | `kube-network-policies-npa-v1alpha2` | `cmd/kube-network-policies/npa-v1alpha2` | `{TAG}-npa-v1alpha2` |
| `build-npa-v1beta1` | `kube-network-policies-npa-v1beta1` | `cmd/kube-network-policies/npa-v1beta1` | `{TAG}-npa-v1beta1` |
| `build-iptracker` | `kube-network-policies-iptracker` | `cmd/kube-network-policies/iptracker` | `{TAG}-iptracker` |
| `build-kube-ip-tracker-standard` | `kube-ip-tracker-standard` | `cmd/kube-ip-tracker/standard` | `kube-ip-tracker:{TAG}`（独立镜像） |

每个目标通过 `GOOS`/`GOARCH` 环境变量透传实现交叉编译——这是 Dockerfile 能做多架构构建的基础。

Sources: [Makefile](Makefile#L15-L40)

### 测试与质检目标

日常开发最常用的三个目标是 `test`、`lint` 和 `proto`。`test` 目标有一个值得注意的细节：它显式设置 `CGO_ENABLED=1` 并加上 `-race` 竞态检测——与构建时的 `CGO_ENABLED=0` 相反，因为竞态检测器需要 CGO 支持；同时用 `sudo` 运行，因为数据面单元测试涉及 netns、conntrack 等需要 root 权限的网络操作（测试策略详见[单元测试与基准测试](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian)页面）。`lint` 目标通过 `hack/lint.sh` 在官方 golangci-lint v2.15.0 容器中执行静态检查，规则配置在 `.golangci.yaml` 中（启用 errcheck、govet、staticcheck 等核心 linter）。

Sources: [Makefile](Makefile#L42-L52), [hack/lint.sh](hack/lint.sh#L7-L10), [.golangci.yaml](.golangci.yaml#L1-L11)

### 镜像目标三件套：build / push / release

镜像相关的目标分为三组，语义清晰：`image-build-*` 只构建并加载到本地 Docker（供本地调试与 CI e2e 使用）；`image-push-*` 在此基础上加 `--platform="${PLATFORMS}"` 做多架构构建并推送到 registry；聚合目标 `images-build`、`images-push` 把五个变体串联起来，而 `release` 就是 `images-push` 的别名。

| 目标类型 | buildx 参数 | 用途 |
|---|---|---|
| `image-build-*` | `--load`，单平台 | 本地验证、CI e2e 测试 |
| `image-push-*` | `--platform` + `--push` | 正式多架构发布 |
| `release` | = `images-push` | Cloud Build 调用的发布入口 |
| `promote-images` | 执行 `promote-images.py` | staging → registry.k8s.io 晋升 |

多架构构建依赖 `ensure-buildx` 目标预先初始化：`hack/init-buildx.sh` 会检测当前 builder 是否支持 amd64/arm64 双架构，若不支持则在 Linux 上安装 QEMU 用户态模拟（注意脚本中 binfmt 镜像被**固定到 digest**以保证可复现），然后创建名为 `knp-builder` 的 buildx builder 实例。

Sources: [Makefile](Makefile#L54-L139), [hack/init-buildx.sh](hack/init-buildx.sh#L18-L39)

## Dockerfile：一套文件构建多个变体镜像

项目没有为每个变体维护独立 Dockerfile，而是用一个 `ARG TARGET_BUILD` 参数驱动单一 Dockerfile 生产四种镜像——这是典型的"参数化多阶段构建"模式：

```mermaid
flowchart LR
    A["golang:1.27 builder<br/>(BUILDPLATFORM)"] -->|"交叉编译<br/>GOOS=TARGETOS GOARCH=TARGETARCH"| B["make build-${TARGET_BUILD}"]
    B --> C["bin/kube-network-policies-${TARGET_BUILD}"]
    C --> D["distroless/static-debian12"]
    D --> E["/bin/netpol<br/>CMD 统一入口"]
```

builder 阶段使用 `--platform=$BUILDPLATFORM` 锚定在宿主架构上（避免 QEMU 模拟拖慢编译），再通过 buildx 注入的 `TARGETOS`/`TARGETARCH` 参数交叉编译目标架构的二进制；最终阶段基于 `distroless/static-debian12`——一个没有 shell、没有包管理器的极简基础镜像——把二进制统一复制为 `/bin/netpol`。**入口点永远相同**这一设计让部署清单无需感知变体差异，差异全部编码在镜像 tag 后缀里。

| 文件 | 构建的镜像 | 二进制落盘路径 |
|---|---|---|
| `Dockerfile` | `kube-network-policies` 四个变体（standard / npa-v1alpha2 / npa-v1beta1 / iptracker） | `/bin/netpol` |
| `Dockerfile.iptracker` | `kube-ip-tracker`（独立镜像） | `/bin/kube-ip-tracker` |

builder 中 Go 版本来自基础镜像 `golang:1.27`，与仓库根目录 `.go-version` 文件（1.27.4）保持同一条 1.27 线——后者同时被 GitHub Actions 的 setup-go 读取，保证本地、容器、CI 三处 Go 版本一致。

Sources: [Dockerfile](Dockerfile#L1-L25), [Dockerfile.iptracker](Dockerfile.iptracker#L1-L26), [.go-version](.go-version#L1-L1)

## GitHub Actions：七个工作流组成的门禁矩阵

所有工作流位于 `.github/workflows/` 下，职责划分如下：

| 工作流 | 触发条件 | 职责 | 运行器 |
|---|---|---|---|
| `test.yaml` | 所有 push / PR | Go 单测（race）+ golangci-lint | ubuntu-latest |
| `e2e.yml` | push main、tag `v*`、PR main、手动 | standard 变体镜像 + KIND + ginkgo conformance | build: latest / e2e: 22.04 |
| `npa.yml` | 同上 | npa-v1beta1 变体 + 上游 NPAPI conformance | 同上 |
| `iptracker.yml` | 同上 | iptracker + kube-ip-tracker 双镜像 e2e | 同上 |
| `bats.yml` | 同上 | BATS shell 端到端测试 | ubuntu-22.04 |
| `validate-images.yaml` | PR main | 校验部署清单中的镜像引用真实存在 | ubuntu-latest |
| `deploy-github-pages.yml` | push main 触及 `site/**`、PR、手动 | Hugo 构建并发布文档站点 | ubuntu-latest |

安全基线在所有工作流中一致执行：actions 均通过**完整 commit SHA 固定版本**（防止 supply chain 攻击），checkout 时设置 `persist-credentials: false`（不向后续步骤泄露 GITHUB_TOKEN）。

Sources: [.github/workflows/test.yaml](.github/workflows/test.yaml#L1-L21), [.github/workflows/bats.yml](.github/workflows/bats.yml#L13-L14)

### 单测与 lint 工作流

`test.yaml` 是最轻量的门禁：检出代码 → setup-go 按 `.go-version` 装好工具链 → `sudo make test`（即带 race 检测的全量单测）→ `make lint`。它对每次 push 和每个 PR 都会运行，是迭代速度最快的第一道关卡。

Sources: [.github/workflows/test.yaml](.github/workflows/test.yaml#L8-L19)

### e2e 家族：build 与 e2e 两个 job 的接力模式

三个容器化 e2e 工作流（e2e / npa / iptracker）共享同一个两阶段模式，以标准变体为例：

```mermaid
flowchart LR
    subgraph JobA["build job"]
        B1["setup-go<br/>(读 .go-version)"] --> B2["make image-build-standard<br/>TAG=test"]
        B2 --> B3["docker save 导出镜像 tar"]
        B3 --> B4["upload-artifact"]
    end
    subgraph JobB["e2e job × 2 (ipv4 / ipv6 矩阵)"]
        D1["download-artifact"] --> D2["kind create cluster<br/>1 控制面 + 2 worker"]
        D2 --> D3["kind load docker-image<br/>sed 替换 install.yaml 镜像"]
        D3 --> D4["ginkgo --focus=Netpol<br/>--nodes=12"]
    end
    B4 --> D1
```

这个"构建产物通过 artifact 传递"的设计有两个好处：其一，昂贵的镜像构建只做一次，被矩阵中的每个 e2e 任务复用；其二，build job 用 `ubuntu-latest` 快速跑，e2e job 固定在 `ubuntu-22.04`（保证内核版本稳定，对数据面测试很重要）。

e2e 步骤中有几个初学者容易困惑的细节值得展开：KIND 集群配置为三节点（1 控制面 + 2 worker）以模拟真实的多节点调度；部署前先把 kindnet 换成旧版镜像以停掉其内置的网络策略实施（避免与本项目的 DaemonSet 冲突）；最后以 `--nodes=12` 的并行度运行 Kubernetes 上游的 `Netpol` conformance 测试——源码注释详细解释了这个数字的由来：每个 Netpol 规格创建 9 个 Pod，两个 worker 最多承载 220 个 Pod，并行度过高会导致 Pod 因上一轮尚未终止而调度失败。

Sources: [.github/workflows/e2e.yml](.github/workflows/e2e.yml#L22-L64), [.github/workflows/e2e.yml](.github/workflows/e2e.yml#L98-L132), [.github/workflows/e2e.yml](.github/workflows/e2e.yml#L143-L161)

三个变体工作流的差异点在于部署对象与测试类型：

- **npa.yml** 构建的是 `npa-v1beta1` 变体镜像，部署前额外安装 network-policy-api 项目的 ClusterNetworkPolicy CRD，然后运行该上游项目的 conformance profile 测试来验证本项目的 CNP 实现符合规范。
- **iptracker.yml** 最特殊——它一次构建并传递**两个**镜像（`kube-network-policies:test-iptracker` 和 `kube-ip-tracker:test`），部署 `install-iptracker.yaml` 后还要额外等待 tracker Pod 就绪，验证跨集群 IP 追踪的完整链路（架构背景见[kube-ip-tracker 与 ipcache](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd)页面）。
- **bats.yml** 则不走 ginkgo 路线，直接用 bats-core/bats-action 装好 BATS 环境后运行 `tests/` 目录下的三个套件，失败时把 `_artifacts` 上传供排查（测试细节见[BATS 端到端集成测试](26-bats-duan-duan-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao)页面）。

Sources: [.github/workflows/npa.yml](.github/workflows/npa.yml#L38-L47), [.github/workflows/npa.yml](.github/workflows/npa.yml#L113-L140), [.github/workflows/iptracker.yml](.github/workflows/iptracker.yml#L37-L55), [.github/workflows/iptracker.yml](.github/workflows/iptracker.yml#L136-L148), [.github/workflows/bats.yml](.github/workflows/bats.yml#L31-L46)

### 清单镜像校验：防止发布文档指向不存在的镜像

`validate-images.yaml` 是一个精巧的轻量门禁：每次 PR 到 main 时，它用 Python 3.11 运行 `promote-images.py --check`。这个模式会从 `install.yaml`、`install-cnp.yaml`、`install-iptracker.yaml` 和 Helm `values.yaml` 中提取所有形如 `registry:tag` 的镜像引用，逐一通过 Registry v2 API 的 HEAD 请求验证其真实存在——任何一条指向失效镜像的清单修改都会让 PR 直接失败。

Sources: [.github/workflows/validate-images.yaml](.github/workflows/validate-images.yaml#L3-L22), [hack/image-promoter/promote-images.py](hack/image-promoter/promote-images.py#L201-L232)

### 文档站点发布

`deploy-github-pages.yml` 采用路径过滤触发：只有 `site/` 目录或工作流文件本身的变更才会启动，避免无关 PR 浪费构建资源。它用 Hugo extended 0.136.5 + PostCSS 工具链构建站点（`--baseURL` 指向正式域名 `kube-network-policies.sigs.k8s.io`），并在 main 分支上通过 peaceiris/actions-gh-pages 把 `site/public` 发布出去，同时写入 CNAME。PR 触发时只构建验证、不部署。

Sources: [.github/workflows/deploy-github-pages.yml](.github/workflows/deploy-github-pages.yml#L3-L16), [.github/workflows/deploy-github-pages.yml](.github/workflows/deploy-github-pages.yml#L35-L60)

## 镜像发布：从 staging 到 registry.k8s.io 的晋升链路

这是整套体系中最具 Kubernetes 社区特色的部分。发布不是"一条命令推到生产"，而是**两次推送 + 两次 PR 审批**的可追溯流程：

```mermaid
sequenceDiagram
    participant O as OWNER
    participant CB as Cloud Build (Prow)
    participant SR as staging registry
    participant M as 维护者
    participant K8SIO as kubernetes/k8s.io
    participant REG as registry.k8s.io
    O->>O: git tag -s v1.2.0 并推送
    CB->>CB: cloudbuild.yaml → make release
    CB->>SR: 推送 5 个多架构镜像
    M->>M: make promote-images
    M->>SR: 查询各 staging tag 的 digest
    M->>K8SIO: 更新 images.yaml 并提晋升 PR
    K8SIO->>REG: PR 审批合并后镜像正式上线
    M->>M: 基于相同 digest 更新仓库清单，提第二个 PR (/hold)
```

### 第一环：签名 tag 触发 staging 推送

依据 `RELEASE.md`，发布以 OWNER 运行 `git tag -s $VERSION`（签名 tag）并推送为起点。仓库根目录的 `cloudbuild.yaml` 是 Google Cloud Build 的配置：它指定在 `E2_HIGHCPU_32` 高配机器上，用 Kubernetes 测试基础设施提供的 `gcb-docker-gcloud` 镜像执行 `make`（即默认目标 `release` = `images-push`），环境变量把 REGISTRY 固定为 staging 仓库。推送到 staging 的镜像 tag 遵循 Makefile 默认格式 `v{日期}-{commit短hash}`——这个格式不是随意选的，它是下一环晋升的"寻址键"。

Sources: [RELEASE.md](RELEASE.md#L3-L9), [cloudbuild.yaml](cloudbuild.yaml#L1-L12), [Makefile](Makefile#L12)

### 第二环：promote-images.py 自动化晋升

`make promote-images` 调用的 `hack/image-promoter/promote-images.py` 是一个约 400 行的 Python 自动化脚本，其核心逻辑分四步：

1. **重建 staging tag**：给定 release tag（如 `v1.2.0`），用 `git show` 找到它指向的 commit 的日期与 7 位短 hash，拼出 staging tag（如 `v20250601-abc1234`），正好匹配 Makefile 的默认 TAG 格式；
2. **获取 digest**：通过 Registry v2 API 的 HEAD 请求查询每个 staging 镜像的内容摘要（digest）——digest 是镜像内容的唯一指纹，晋升本质上就是"把官方仓库的某个 tag 指向这个指纹"；
3. **提交晋升 PR**：克隆 kubernetes/k8s.io 仓库的 fork，把 digest 追加到 `registry.k8s.io/images/k8s-staging-networking/images.yaml`，用 `gh` CLI 创建 PR——该 PR 经社区审批合并后，镜像才真正在 registry.k8s.io 上线；
4. **更新本仓库清单**：脚本基于 release tag 创建分支，按 `.image-promoter.json` 中的正则规则把 `install.yaml`、`install-cnp.yaml`、`install-iptracker.yaml` 和 Helm `values.yaml` 中的镜像引用批量替换为新 tag，再创建第二个 PR。

第二个 PR 有一个值得学习的发布工程细节：PR 描述以 `/hold` 开头并注明"依赖镜像晋升 PR 合并后才可取消 hold"——这确保用户看到的部署清单永远不会指向尚未上线的镜像。

| promote-images.py 模式 | 触发方式 | 行为 |
|---|---|---|
| `--check` | `validate-images.yaml` 工作流 | 只读校验清单镜像是否存在于 registry |
| `--dry-run` | 手动 | 打印将执行的动作与 PR 正文，不做任何修改 |
| 默认（晋升） | `make promote-images` | 创建两个 PR（k8s.io 晋升 + 本仓库清单更新） |
| `--promotion-pr <url>` | 手动 | 跳过晋升 PR 创建，只更新清单 |

Sources: [hack/image-promoter/promote-images.py](hack/image-promoter/promote-images.py#L16-L26), [hack/image-promoter/promote-images.py](hack/image-promoter/promote-images.py#L178-L185), [hack/image-promoter/promote-images.py](hack/image-promoter/promote-images.py#L295-L364), [hack/image-promoter/promote-images.py](hack/image-promoter/promote-images.py#L366-L406)

### 晋升配置：.image-promoter.json

脚本的行为完全由 `hack/image-promoter/.image-promoter.json` 驱动，两个核心配置块对应上文的第 3、4 步：

- **promotions** 声明"staging 仓库里的哪些镜像、哪些 tag 变体需要晋升"：`kube-network-policies` 的无后缀、`-npa-v1alpha2`、`-iptracker` 三种 tag，以及 `kube-ip-tracker` 镜像，晋升后 tag 模板 `{tag}` 即 release 版本号；
- **repository_manifests** 声明"本仓库哪些清单文件需要用新 tag 更新"，每条规则包含目标文件与正则替换模板——例如 `install.yaml` 中 `image: registry.k8s.io/networking/kube-network-policies:...` 会被替换为 `...\g<1>{tag}`。

注意 promotions 中没有列出 `-npa-v1beta1` 变体——它对应的 `install.yaml`（standard 部署）也不在 repository_manifests 里出现该变体的映射，这与"v1beta1 尚在实验阶段"的项目现状一致。Helm 用户拉取的默认镜像版本可以从 `charts/kube-network-policies/values.yaml` 看到（当前为 `v1.1.3`），每次发版后由 repository_manifests 规则自动更新。

Sources: [hack/image-promoter/.image-promoter.json](hack/image-promoter/.image-promoter.json#L1-L73), [charts/kube-network-policies/values.yaml](charts/kube-network-policies/values.yaml#L1-L4)

## 供应链维护：Dependabot 与固定版本

构建体系的"保鲜"由 `.github/dependabot.yml` 负责，每周自动检查三类生态的更新：Go 模块（`gomod`）、GitHub Actions（`github-actions`）和 Docker 基础镜像（`docker`）。Go 依赖还做了**分组合并**——所有 `k8s.io` 依赖、`go.etcd.io` 依赖、`golang.org/x` 依赖各自归入一个 PR，避免碎片化的小 PR 淹没审查队列；所有自动 PR 统一打上 `area/dependency` 与 `ok-to-test` 标签，后者允许 CI 对这些外部贡献者无法自行触发的 e2e 工作流照常运行。

Sources: [.github/dependabot.yml](.github/dependabot.yml#L7-L41)

## 本地开发速查

| 场景 | 命令 | 说明 |
|---|---|---|
| 快速构建镜像验证 | `hack/build-image.sh mytag` | 最简单的 `docker build`，推到个人 `aojea/kube-netpol` 镜像名 |
| 全量本地镜像 | `make images-build` | 先 init-buildx 再构建五个变体加载到本地 Docker |
| 运行单测 | `sudo make test` | 需要 root（netns/conntrack 测试），启用 race 检测 |
| 静态检查 | `make lint` | golangci-lint v2.15.0 容器运行 |
| 多架构推送 | `make images-push` | 即 release，需 registry 写权限 |
| 晋升演练 | `make promote-images PROMOTE_ARGS="--dry-run"` | 只打印晋升 PR 内容 |

Sources: [hack/build-image.sh](hack/build-image.sh#L7-L11), [Makefile](Makefile#L126-L139)

## 下一步阅读

理解 CI 体系后，建议沿两条路径深入：

- 想搞懂 e2e 门禁到底测什么，请阅读 [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-duan-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao)与[单元测试与基准测试](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian)；
- 想理解被 CI 构建的五套二进制为何存在差异，请阅读[多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)。