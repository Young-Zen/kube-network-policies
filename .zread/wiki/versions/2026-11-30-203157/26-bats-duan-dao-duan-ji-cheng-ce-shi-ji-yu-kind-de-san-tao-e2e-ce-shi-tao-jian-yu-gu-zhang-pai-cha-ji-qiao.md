`tests/` 目录承载了本项目的端到端集成测试层：三套 BATS 测试文件分别驱动 standard、npa-v1beta1、iptracker 三个二进制变体，在一个共享的 KIND（Kubernetes in Docker）双栈集群上验证真实的网络策略执行行为。本文剖析这套测试的架构设计——包括套件生命周期钩子、镜像构建与加载管线、每个用例对应的回归问题，以及从本地迭代到 CI 的完整运行方式与故障排查手段。与 KIND 上跑 Ginkgo 一致性测试的上游 conformance 层（属于 CI 流水线话题）仅作边界区分，不展开。

Sources: [README.md](tests/README.md#L1-L8), [e2e_standard.bats](tests/e2e_standard.bats#L1-L20), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L1-L31), [e2e_iptracker.bats](tests/e2e_iptracker.bats#L1-L23)

## 测试分层中的定位

理解 BATS 套件的位置需要先看清整个测试金字塔。最底层是 Go 单元测试（`make test`，见 [单元测试与基准测试：引擎、数据面与域名缓存的测试策略](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lve)）；中间层就是本文的 BATS 套件——它们把真实构建的容器镜像装进 KIND 集群，用 `kubectl` 操控真实 Pod 流量验证策略行为；最外层则是 CI 中的 Ginkgo conformance 测试（`.github/workflows/e2e.yml` 中 `--focus="Netpol"` 运行上游 `e2e.test`）和 NPA conformance（`npa.yml`），它们属于 [CI 流水线与构建发布：GitHub Actions 工作流、Makefile 与镜像发布](28-ci-liu-shui-xian-yu-gou-jian-fa-bu-github-actions-gong-zuo-liu-makefile-yu-jing-xiang-fa-bu) 的范畴。BATS 层的独特价值在于：它能针对**本项目特定的回归问题**（每个用例头部都标注了对应的 GitHub issue 编号）编写精确断言，这是通用一致性测试做不到的。

```mermaid
flowchart TD
    A[Go 单元测试<br/>make test] --> B[BATS e2e 集成测试<br/>tests/*.bats]
    B --> C[Ginkgo conformance<br/>e2e.yml / iptracker.yml]
    B --> D[NPA conformance profiles<br/>npa.yml]
    B --> E[hack/ci/e2e.sh<br/>K8s 源码级 e2e]
    B -.->|验证回归 issue<br/>#150 #414 #439 等| F[本项目特有行为断言]
    C -.->|上游 Netpol 全量用例| G[标准化合规验证]
```

Sources: [Makefile](Makefile#L42-L43), [e2e.yml](.github/workflows/e2e.yml#L143-L161), [npa.yml](.github/workflows/npa.yml#L133-L140), [e2e.sh](hack/ci/e2e.sh#L144-L208)

## 三套套件总览

三套 BATS 文件共享同一个 KIND 集群和几乎相同的辅助函数骨架，差异集中在被测的二进制变体、镜像构建目标与安装清单上。每个 `setup_file` 都会以本地构建的镜像替换官方清单中的镜像引用，并把日志级别从 `--v=2` 调到 `--v=4` 以便失败时排查。

| 维度 | e2e_standard.bats | e2e_npa_v1beta1.bats | e2e_iptracker.bats |
|---|---|---|---|
| 被测变体 | standard | npa-v1beta1 | iptracker |
| 镜像构建目标 | `make image-build-standard` | `make image-build-npa-v1beta1` | `make image-build-iptracker` + `image-build-kube-ip-tracker-standard` |
| 镜像 tag | `test-standard` | `test-npa-v1beta1` | `test-iptracker` + `kube-ip-tracker:test` |
| 安装清单 | install.yaml | install-cnp.yaml（需先装 CNP CRD） | install-iptracker.yaml（含 Deployment 形态的 tracker） |
| NFQUEUE id | 98 | 89 | 198 |
| 特征用例 | 建立连接断开、IP 复用竞态、hostNetwork 泄漏、判决日志 | DNS TTL 过期语义（#439）、FQDN 域名白名单 | 与 standard 平行的三个基础场景 |
| 额外依赖 | NRI（两个用例会自动 skip） | network-policy-api CRD | kube-ip-tracker 服务地址 10999 端口 |

Sources: [e2e_standard.bats](tests/e2e_standard.bats#L3-L20), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L3-L31), [e2e_iptracker.bats](tests/e2e_iptracker.bats#L3-L23), [Makefile](Makefile#L59-L87), [install.yaml](install.yaml#L72-L76), [install-cnp.yaml](install-cnp.yaml#L81-L85), [install-iptracker.yaml](install-iptracker.yaml#L158-L163)

## 套件生命周期：三层钩子模型

BATS 的钩子机制在这里被用成了一套精密的三层生命周期：**suite 级**（整个集群的创建/销毁）、**file 级**（每个变体的镜像构建与安装/卸载）、**test 级**（命名空间的前置准备与清理）。`setup_suite.bash` 定义了集群的形态——双栈（`ipFamily: dual`）、1 个 control-plane 加 2 个 worker，并把 kindnet 降级到 `kindest/kindnetd:v20230809-80a64d96` 以**停用它自带的网络策略实施**（避免与被测组件竞争 NFQUEUE 规则），同时在 default 命名空间预置一个 `app=web` 的 httpd Pod 作为被访问目标。这些配置对三套套件一视同仁。

```mermaid
sequenceDiagram
    participant S as setup_suite.bash
    participant F as setup_file（每个 .bats）
    participant T as setup/teardown（每个用例）
    Note over S: setup_suite：复用或创建<br/>netpol-test-cluster（双栈 3 节点）
    S->>S: kind get clusters 检测已有集群？
    S->>S: 降级 kindnet、创建 web Pod
    F->>F: make image-build-<variant>
    F->>F: kind load docker-image
    F->>F: sed 替换镜像 tag + --v=4
    F->>F: kubectl apply + wait ready
    T->>T: setup：创建 dev/prod 命名空间
    T->>T: 运行测试体
    T->>T: teardown：删除命名空间
    Note over F: teardown_file：kubectl delete 安装清单
    Note over S: teardown_suite：导出日志到 _artifacts<br/>并删除集群
```

值得注意的一个设计细节是 `setup_suite` 的**幂等复用**：如果 `kind get clusters` 已发现名为 `netpol-test-cluster` 的集群，就直接导出 kubeconfig 到 `BATS_SUITE_TMPDIR` 并跳过创建。这正是本地迭代提速的关键（下文故障排查一节会利用这一点）。套件级超时通过 `BATS_TEST_TIMEOUT=120` 设定，单个用例最多两分钟。

Sources: [setup_suite.bash](tests/setup_suite.bash#L5-L33), [setup_suite.bash](tests/setup_suite.bash#L35-L39), [e2e_standard.bats](tests/e2e_standard.bats#L27-L38)

## 镜像管线：从 Go 源码到集群内 Pod

每个 `setup_file` 的开头都在子 shell 中执行 `make image-build-*`，这串起了完整的构建链：Makefile 中每个 `image-build-*` 目标先编译对应变体的 Go 二进制（如 `cmd/kube-network-policies/standard`），再用 `docker buildx build` 以 `TARGET_BUILD` 构建参数打包并 `--load` 进本地 Docker。构建出的镜像通过 `kind load docker-image` 注入 KIND 节点，随后用 `sed` 对安装清单做两处替换——镜像引用换成测试 tag、`--v=2` 换成 `--v=4`——再通过 stdin 管道 `kubectl apply`。这一"替换而非改清单"的手法保证了测试用的与生产用的清单文件完全同源，只差可观测性参数。

```mermaid
flowchart LR
    A[Go 源码<br/>cmd/kube-network-policies/*] -->|go build| B[bin/* 二进制]
    B -->|docker buildx<br/>TARGET_BUILD 参数| C[本地镜像<br/>registry.k8s.io/networking/...:test-*]
    C -->|kind load<br/>docker-image| D[KIND 节点 containerd]
    E[install.yaml / install-cnp.yaml<br/>/ install-iptracker.yaml] -->|sed：镜像 tag<br/>--v=2→--v=4| F[kubectl apply]
    D --> F
    F --> G[DaemonSet 就绪<br/>kubectl wait]
```

iptracker 套件的管线更复杂一档：`setup_file` 要构建并加载**两个**镜像（`kube-network-policies:test-iptracker` 与 `kube-ip-tracker:test`），安装清单也要做两轮 `sed` 替换；对应的清单里除了 DaemonSet 还有一个 2 副本 `hostNetwork` 的 kube-ip-tracker Deployment，通过 headless Service 暴露 10999 端口，netpol 侧则通过 `--ip-tracker-address` 参数挂接。这与 [kube-ip-tracker 与 ipcache：跨集群 IP 状态同步与存储后端（本地、LRU、bbolt、内嵌 etcd）](21-kube-ip-tracker-yu-ipcache-kua-ji-qun-ip-zhuang-tai-tong-bu-yu-cun-chu-hou-duan-ben-di-lru-bbolt-nei-qian-etcd) 中描述的架构一一对应。

Sources: [Makefile](Makefile#L59-L87), [e2e_standard.bats](tests/e2e_standard.bats#L9-L19), [e2e_iptracker.bats](tests/e2e_iptracker.bats#L8-L22), [install-iptracker.yaml](install-iptracker.yaml#L51-L86), [install-iptracker.yaml](install-iptracker.yaml#L158-L163)

## 测试用例剖析：回归驱动的行为断言

三套套件的用例几乎每一个都锚定一个具体的 GitHub issue，形成了"问题驱动"的回归防线。standard 套件中最能体现本项目设计哲学的是 **"network policy drops established connections"**（对应 issue #440）：它先用 socat 建立一条允许的连接并确认数据往返，删除允许策略后连接继续存活（无策略时不拦截），然后施加 default-deny ingress 策略——由于仅处理新建连接的设计（详见 [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)），用例要 `sleep 31` 等待防火墙执行器 30 秒周期重评估已建立连接（详见 [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)），最后断言 deny 日志中出现了 `tcpFlags="PSH,ACK"` 以证明被拒的是**既有连接的后续包**而非新建连接的 SYN。

| 用例 | 对应 issue | 验证的核心行为 |
|---|---|---|
| liveness probes | #150 | default-deny 下 kubelet 存活/就绪探针不被拦截（restartCount 为 0） |
| allow traffic from a namespace | — | namespaceSelector 正反向匹配（dev 被拒、prod 放行） |
| ICMPv6 ping6 | — | 双栈集群中 IPv6 流量同样受策略管控 |
| 建立连接断开 | #440 | deny 判决日志携带 TCP flags 区分新旧连接 |
| hostNetwork 不泄漏节点 IP | #380/#379 | hostNetwork Pod 的地址不进入受管 IP 集合 |
| 默认清单记录被拒连接 | #415 | `--v=2` 且无 `--log-verdicts` 参数时 deny 日志仍含 srcPod/dstPod/evaluator 字段，且无逐包 "Evaluating packet" 追踪 |
| IP 复用首包即拒 | #414 | NRI 场景下结束 Pod 的 IP 被复用后，新 Pod 从第一个包就按自身策略被拒 |
| 运行时重连后归属不变 | #414 延伸 | Agent 重启重连 runtime、删除已结束 Pod 均不影响复用者的判决 |

Sources: [e2e_standard.bats](tests/e2e_standard.bats#L77-L131), [e2e_standard.bats](tests/e2e_standard.bats#L244-L339), [e2e_standard.bats](tests/e2e_standard.bats#L343-L403), [e2e_standard.bats](tests/e2e_standard.bats#L407-L456), [e2e_standard.bats](tests/e2e_standard.bats#L493-L580), [e2e_standard.bats](tests/e2e_standard.bats#L587-L656)

npa-v1beta1 套件的招牌用例是 **"established connections to a domain survive the expiry of the DNS answer"**（issue #439）：客户端通过 headless Service 的域名建立一条长连接，等待 32 秒（CoreDNS 集群记录 TTL 为 30 秒）让 DNS 应答过期，再通过施加一条无关 NetworkPolicy 触发数据面同步（用例甚至内置了 `enforcer_runs`/`wait_for_enforcer` 辅助函数，通过 grep 日志中 "Completed enforcing firewall policies" 的次数确认执行器确实重跑了），断言**既有连接存活但新建连接被拒**——这正是 [DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lve-npep-133-yu-ttl-guo-qi-yu-yi) 中"过期仅阻止新连接"语义的行为验证。另一个用例按 NPEP-133 规范原文复刻了域名白名单场景（`blog.kubernetes.io`、`*.k8s.io` 通配）。iptracker 套件则把 liveness、namespace 选择器、ICMPv6 三个基础场景在 iptracker 变体上重跑一遍，确保多集群 IP 追踪架构不破坏标准策略行为。

Sources: [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L77-L98), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L101-L233), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L235-L313), [e2e_iptracker.bats](tests/e2e_iptracker.bats#L44-L208)

## 辅助函数与异步时序控制

端到端测试的最大难点是**异步时序**：策略传播有延迟、执行器按周期合并运行、kubectl run 是异步的。三套套件都内嵌了一组共享的辅助函数来驯服这些不确定性。理解它们的语义是编写新用例的前提。

| 辅助函数 | 机制 | 轮询节奏 |
|---|---|---|
| `check_last_line` | 比对临时文件最后一行与期望字符串 | 单次 |
| `busywait` | 循环调用检查函数直至成功或超时 | 10 次 × 0.5s = 5 秒 |
| `enforcer_runs` / `wait_for_enforcer` | grep agent 日志统计执行器完成次数并等待增长 | 60 次 × 1s |
| `agent_logged` | 按 `spec.nodeName` 定位节点上的 agent Pod 并 grep 日志 | 单次（配合 busywait 轮询） |
| `move_ipam_cursor_before` | `docker exec` 进 KIND 节点，回拨 host-local IPAM 的分配游标 | 单次 |
| `wait_ipam_released` | 轮询节点内 IPAM 预留文件是否删除 | 20 次 × 0.5s |

其中 `move_ipam_cursor_before` 最具巧思：KIND 网络用 host-local IPAM，IP 按游标顺序分配，测试通过 `docker exec` 直接把游标拨回已完成 Pod 的地址前一位，**强制**下一个 Pod 复用同一组 IP——这是 issue #414 竞态场景中无法靠调度运气复现的精确控制。而 "Synchronized state with the runtime" 日志探针则被用作 NRI 可用性检测：若运行时未接入 NRI（见 [NRI 运行时集成：从容器运行时直接获取 Pod IP 以消除竞态条件](18-nri-yun-xing-shi-ji-cheng-cong-rong-qi-yun-xing-shi-zhi-jie-huo-qu-pod-ip-yi-xiao-chu-jing-tai-tiao-jian)），相关用例会优雅地 `skip` 而非误报失败。

Sources: [e2e_standard.bats](tests/e2e_standard.bats#L42-L74), [e2e_standard.bats](tests/e2e_standard.bats#L458-L487), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L60-L98), [e2e_standard.bats](tests/e2e_standard.bats#L468-L499)

## 本地运行与故障排查技巧

本地运行的前置条件只有两样：安装 [bats-core](https://bats-core.readthedocs.io/en/stable/installation.html) 和 [kind](https://kind.sigs.k8s.io/)，然后在仓库根目录执行 `bats tests/`。但完整跑一遍代价高昂（构建镜像 × 3、每用例秒级 sleep、双套件间的镜像切换），日常开发需要更精细的控制手段。

**技巧一：单用例过滤与产物留存。** 用 `--filter` 按测试名正则只跑目标用例，`-x` 展开每步执行细节，`--print-output-on-failure` 在失败时打印完整输出，`-o _artifacts` 指定产物目录：

```bash
bats -x -o _artifacts --print-output-on-failure \
  --filter "network policy drops established connections" tests/e2e_standard.bats
```

**技巧二：复用集群避免重建。** 由于 `setup_suite` 天然幂等（检测到同名集群就跳过创建），只注释掉 `teardown_suite` 中的 `kind delete cluster` 一行，集群就会跨运行保留——README 中给出的 diff 补丁正是这个做法。这把"每次 1 分钟建集群"的成本摊销为 0，配合 `--filter` 可以做到秒级失败重现。

**技巧三：读懂日志即读懂失败。** 套件内所有断言几乎都以 agent 日志为证据源（判决日志的 JSON 字段、执行器完成计数、NRI 同步消息），且 `--v=4` 已在安装时启用。失败时先用 `kubectl -n kube-system logs -l k8s-app=kube-network-policies` 检查各节点 agent 的输出，再对照 [判决日志：deny/all/none 模式、脱离包处理路径的异步日志与 JSON 结构化输出](24-pan-jue-ri-zhi-deny-all-none-mo-shi-tuo-chi-bao-chu-li-lu-jing-de-yi-bu-ri-zhi-yu-json-jie-gou-hua-shu-chu) 理解字段语义。CI 中失败的 `kind export logs` 产物（上传为 kind-logs artifact）是本地无法复现时的第一手材料。

**常见故障速查表：**

| 现象 | 根因 | 处置 |
|---|---|---|
| NRI 相关用例被 skip | 运行时未接入 NRI，日志无 "Synchronized state with the runtime" | 预期行为，非故障 |
| 建立连接用例偶发失败 | 30 秒执行器周期 + 传播延迟的竞态 | 用 `--filter` 单独重跑；勿缩短 sleep 31 |
| `kind get clusters` 找不到集群 | 前次 teardown 已删集群或手工删除过 | 让 setup_suite 正常重建即可 |
| DNS TTL 用例超时 | headless Service 域名解析或节点固定失败 | 确认用例通过 `--overrides` 把两端固定在同一 worker 节点 |
| Pod 停在 ContainerCreating | 集群内镜像未加载或 tag 替换未生效 | 核对 `kind load` 的完整镜像名与 `sed` 表达式 |

Sources: [README.md](tests/README.md#L10-L27), [setup_suite.bash](tests/setup_suite.bash#L9-L14), [e2e_standard.bats](tests/e2e_standard.bats#L308-L331), [e2e_npa_v1beta1.bats](tests/e2e_npa_v1beta1.bats#L106-L113)

## CI 集成与上层一致性测试

BATS 套件在 CI 中由 `bats.yml` 驱动：该工作流在 push main、打 tag、PR 和手动触发时运行，通过 `bats-action` 安装 bats 及其库（提供 `BATS_LIB_PATH`），执行 `bats -o _artifacts --print-output-on-failure tests/`——一条命令串起三套套件（它们共享 `setup_suite` 创建的同一个集群），失败或无论如何都会上传 `_artifacts` 目录（含 `kind export logs` 的节点日志）。工作流顶部声明的 `K8S_VERSION`、`KIND_VERSION`、`KIND_CLUSTER_NAME` 环境变量记录了集群版本约定。

更高的一致性验证则由三个独立工作流承担：`e2e.yml` 构建标准镜像后在 ipv4/ipv6 矩阵上创建 KIND 集群并跑上游 `e2e.test` 的 `--focus="Netpol"`（并行度被刻意压在 `--nodes=12`，注释解释了容量算式：每个 Netpol spec 创建 9 个 Pod，两个 worker 各容纳 110 Pod，两轮并行的峰值 12×9×2=216 必须低于 220 上限，否则 Pod 因调度失败挂到 5 分钟超时）；`npa.yml` 安装 CNP CRD 后运行 network-policy-api 项目的 ClusterNetworkPolicy conformance profile；`iptracker.yml` 则用双镜像走同样的 Ginkgo 流程。`hack/ci/e2e.sh` 是面向 Kubernetes 源码树的集成脚本（含 IPv6 离线环境的 CoreDNS 补丁），主要服务于 k8s CI 环境。

| 工作流 | 触发矩阵 | 测试主体 | 产物 |
|---|---|---|---|
| bats.yml | PR/push main/tag/手动 | 三套 BATS 套件（单一双栈集群） | `_artifacts`（含 kind 日志） |
| e2e.yml | 同上 | Ginkgo `e2e.test --focus="Netpol"`，ipv4/ipv6 × iptables | JUnit XML + kind 日志 |
| npa.yml | 同上 | network-policy-api conformance profiles，ipv4/ipv6 | JUnit XML + kind 日志 |
| iptracker.yml | 同上 | Ginkgo Netpol（iptracker 变体），ipv4/ipv6 × iptables | JUnit XML + kind 日志 |

Sources: [bats.yml](.github/workflows/bats.yml#L16-L46), [e2e.yml](.github/workflows/e2e.yml#L54-L62), [e2e.yml](.github/workflows/e2e.yml#L143-L161), [npa.yml](.github/workflows/npa.yml#L133-L140), [iptracker.yml](.github/workflows/iptracker.yml#L160-L178), [e2e.sh](hack/ci/e2e.sh#L159-L176)

## 延伸阅读

- 想先掌握被测对象的行为语义，建议从 [数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng) 入手；
- 深入理解"建立连接断开"与"DNS TTL"两个招牌用例背后的机制，分别阅读 [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu) 与 [DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lve-npep-133-yu-ttl-guo-qi-yu-yi)；
- 若要为 IP 复用竞态用例补背景，参考 [Pod 信息提供者：Informer、本地解析器与多级 IP 解析回退机制](17-pod-xin-xi-ti-gong-zhe-informer-ben-di-jie-xi-qi-yu-duo-ji-ip-jie-xi-hui-tui-ji-zhi)；
- 性能层面的 KIND 集群压测方法论见下一篇 [性能微基准方法论：Prometheus 采集、ApacheBench 压测与 conntrack 容量调优](27-xing-neng-wei-ji-zhun-fang-fa-lun-prometheus-cai-ji-apachebench-ya-ce-yu-conntrack-rong-liang-diao-you)，CI 工作流的完整清单见 [CI 流水线与构建发布：GitHub Actions 工作流、Makefile 与镜像发布](28-ci-liu-shui-xian-yu-gou-jian-fa-bu-github-actions-gong-zuo-liu-makefile-yu-jing-xiang-fa-bu)。