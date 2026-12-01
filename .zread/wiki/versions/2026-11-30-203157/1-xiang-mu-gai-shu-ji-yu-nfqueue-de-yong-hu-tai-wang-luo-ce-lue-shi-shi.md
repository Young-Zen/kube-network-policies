本页是整个文档站的入门起点，面向初次接触本项目的开发者。我们将回答四个问题：这个项目是什么、它为什么选择 NFQUEUE 这一独特的技术路线、整体架构由哪些模块组成、以及代码仓库该如何导航。读完本页后，你将具备阅读后续深入解析章节的基础概念框架。

## 项目是什么：SIG-Network 官方的 NetworkPolicy 实现

`kube-network-policies` 是 Kubernetes SIG-Network 旗下的一个项目，README 对它的定位只有一句话："An implementation of Kubernetes Network Policies"（Kubernetes 网络策略的一种实现）。它以 DaemonSet 形式运行在集群的每个节点上，负责把 Kubernetes API 中的 NetworkPolicy 对象转化为真正生效的数据包过滤行为。

Sources: [README.md](README.md#L1-L3)

项目提供三种开箱即用的部署产物：面向标准 NetworkPolicy 的 `install.yaml` 一键清单、面向 ClusterNetworkPolicy（CNP）的 `install-cnp.yaml`（需先从 network-policy-api 项目安装 CRD），以及位于 `charts/` 目录的 Helm Chart（默认镜像为 `registry.k8s.io/networking/kube-network-policies`）。这三种方式的差异将在部署章节详细展开。

Sources: [README.md](README.md#L11-L27)、[values.yaml](charts/kube-network-policies/values.yaml#L1-L4)

## 核心设计哲学：把策略决策搬回用户态

要理解这个项目，首先要理解它要解决什么问题。源码中一段注释直接道明了动机：网络策略在大规模集群中很难高效实现，**绝大多数现有实现采用同一种思路——把 API 对象"翻译"成数据面规则**（iptables、nftables、eBPF 或 OVS），这意味着所有复杂的策略匹配逻辑都必须用数据面原语来表达，规模越大，规则越复杂，性能和可扩展性越差。

Sources: [controller.go](pkg/dataplane/controller.go#L29-L35)

本项目反其道而行：它利用 netfilter 的 **NFQUEUE** 机制，把"每个连接的第一个数据包"递送到用户态，由 Go 进程完成策略评估并回注判决（accept 或 drop）。这样做的好处是数据面不需要承载任何复杂逻辑——nftables 里只有寥寥几条"投递到队列"的规则，真正的策略语义全部由普通 Go 代码实现。传统路线与本项目的对比如下：

| 维度 | 传统实现（规则翻译型） | kube-network-policies（NFQUEUE 型） |
|------|----------------------|--------------------------------------|
| 策略决策位置 | 内核数据面规则 | 用户态 Go 进程 |
| 数据面复杂度 | 随策略数量线性增长 | 基本恒定的几条队列规则 |
| 每个数据包的开销 | 每包都匹配规则链 | 仅每连接首包进入用户态 |
| 新增策略特性的成本 | 需改造数据面原语 | 只需修改 Go 评估逻辑 |
| 部署依赖 | 任意 CNI 可叠加 | 依赖内核 nftables/conntrack |

Sources: [controller.go](pkg/dataplane/controller.go#L29-L43)

**"仅处理新建连接"是这套设计的性能基石。** 注释明确写道：网络策略只在连接被 conntrack 内核判定为 NEW 状态（即连接发起时刻）时实施一次；一旦连接被放行，后续数据包凭借 conntrack 中打上的 accept 标签在内核直接放行，不再进入用户态。这意味着策略评估的次数与"新建连接数"成正比，而不是与"数据包总数"成正比——这正是它能在压测中达到数千级每秒新建连接吞吐的原因（微基准示例中 ApacheBench 测得约 2316 请求/秒）。

Sources: [controller.go](pkg/dataplane/controller.go#L36-L43)、[README.md](docs/testing/README.md#L52-L60)

可靠性方面，NFQUEUE 的投递规则带有 `bypass`/`FailOpen` 语义：如果用户态控制器不在运行（例如升级重启期间），内核不会把流量丢进无人消费的队列黑洞，而是直接放行。这一行为由 `fail-open` 参数控制，默认开启。

Sources: [controller.go](pkg/dataplane/controller.go#L237-L247)、[cmd.go](pkg/cmd/cmd.go#L33)

## 架构总览：一次判决的完整链路

阅读下面的架构图之前，你需要先了解三个内核概念：**netfilter** 是 Linux 内核的网络包过滤框架，在协议栈的多个钩子点（如 postrouting、prerouting、input）上执行规则；**conntrack** 是其连接跟踪子系统，为每条连接维护状态（NEW、ESTABLISHED 等）；**NFQUEUE** 是 netfilter 的一个动作，把匹配的数据包通过 netlink 套接字递送给用户态程序，等待它回注 accept/drop 判决。

```mermaid
flowchart TB
    subgraph K["内核空间（netfilter / conntrack）"]
        A["Pod 进出流量"] --> B["nftables 表 kube-network-policies<br/>postrouting / input / prerouting 基础链"]
        B -->|"仅 ct state new<br/>且 IP 命中 podips 集合"| C["NFQUEUE 队列（默认编号 100）"]
        B -->|"已建立连接且带 accept 标签"| E["内核直接放行"]
    end
    C -->|"netlink 仅传包头（≤128 字节）"| D["用户态 dataplane.Controller"]
    D --> F["network.ParsePacket<br/>解析五元组与 TCP 标志"]
    F --> G["PolicyEngine 流水线<br/>先出站后入站"]
    H["PodInfo 提供者<br/>IP → Pod 标签映射"] --> G
    G --> I["PolicyEvaluator 插件"]
    I -->|"accept / deny"| J["判决回注内核<br/>accept 时写入 conntrack 标签"]
```

内核侧的工作由 `dataplane.Controller` 承担：它通过 netlink API 在名为 `kube-network-policies` 的 nftables 表中同步基础链与规则——postrouting 链（在 SNAT 之前拦截以兼容 IPVS 路径）承载绝大多数 Pod 流量，input 链处理 Pod 到节点自身的流量，prerouting 链则专门用于绕开一个已知的内核 DNS 竞态缺陷（netfilter bug 1766）。规则中的 `podips-v4`/`podips-v6` IP 集合记录了"受网络策略管理的 Pod IP"，只有命中该集合的**新建连接首包**才会被送入队列，其余流量根本不会打扰用户态。

Sources: [controller.go](pkg/dataplane/controller.go#L565-L628)、[controller.go](pkg/dataplane/controller.go#L992-L1007)、[controller.go](pkg/dataplane/controller.go#L895-L897)

用户态侧，队列回调函数收到包后先解析出五元组（源/目的 IP、端口、协议），再交给 `PolicyEngine`。引擎按固定顺序执行评估流水线——先出站后入站——每个注册的 `PolicyEvaluator` 插件依次给出判决。三个判决语义构成插件契约：**accept**（本阶段放行，最终决定）、**deny**（否决，最终决定）、**next**（交由下一个评估器），全部通过后默认放行。

Sources: [controller.go](pkg/dataplane/controller.go#L253-L300)、[engine.go](pkg/networkpolicy/engine.go#L65-L91)、[engine.go](pkg/networkpolicy/engine.go#L109-L141)、[interfaces.go](pkg/api/interfaces.go#L28-L49)

评估器能正常工作的前提是回答"这个 IP 属于哪个 Pod、带什么标签"。这由 **PodInfo 提供者**完成：它组合多种 IP 解析器，包括基于 apiserver Informer 缓存的解析器，以及可选的 NRI 运行时集成（在 Pod 沙箱创建时、容器启动前就拿到 IP，消除 apiserver 视图滞后的竞态）。`main.go` 中的装配代码清晰展示了这一组合过程。

Sources: [main.go](cmd/kube-network-policies/standard/main.go#L123-L157)、[main.go](cmd/kube-network-policies/standard/main.go#L159-L180)

策略状态变化（如新增一个 NetworkPolicy 或 Pod）如何传导到 nftables 规则？评估器通过 `SetDataplaneSyncCallback` 注册回调，触发数据面重新同步；同步动作由 `BoundedFrequencyRunner` 限频执行（最小间隔 1 秒、失败 1 秒后重试、最长 1 小时强制全量同步），把高频事件合并为单次 netlink 事务。`PolicyEvaluator` 接口还要求评估器报告自己管理的 `ManagedIPs`，供数据面构建精确的 IP 集合——这就是上文"按需捕获流量"优化的来源。

Sources: [interfaces.go](pkg/api/interfaces.go#L52-L90)、[engine.go](pkg/networkpolicy/engine.go#L143-L184)、[controller.go](pkg/dataplane/controller.go#L130-L152)

## 仓库结构导航

整个仓库是一个标准的 Go 工程，核心库全部位于 `pkg/` 下，各目录职责单一、边界清晰。外部依赖也反映了架构分工：`florianl/go-nfqueue` 负责 NFQUEUE 套接字，`google/nftables` 负责 netlink 规则同步，`containerd/nri` 负责容器运行时集成，`sigs.k8s.io/network-policy-api` 提供 CNP 的 API 类型。

```
kube-network-policies/
├── cmd/                      # 各二进制入口（4 个 agent 变体 + kube-ip-tracker）
├── pkg/                      # 可复用的核心库
│   ├── api/                  # PolicyEvaluator 接口与 Verdict 契约
│   ├── cmd/                  # 共享命令行参数与组件启动逻辑
│   ├── dataplane/            # nftables 规则同步 + NFQUEUE 收包/判决
│   ├── dns/                  # DNS 嗅探与域名-IP 缓存（FQDN 策略）
│   ├── ipcache/              # 跨集群 IP 状态存储（local/LRU/bbolt/etcd）
│   ├── network/              # 数据包解析与 netlink 辅助
│   ├── networkpolicy/        # PolicyEngine 与各策略评估器
│   ├── podinfo/              # Pod 元数据提供者（Informer + NRI）
│   └── runner/               # BoundedFrequencyRunner 限频同步器
├── plugins/                  # 外置策略插件（npa、iptracker）
├── charts/                   # Helm Chart
├── tests/                    # BATS 端到端测试套件
├── install*.yaml             # 原生部署清单
└── docs/                     # 测试方法论文档
```

Sources: [go.mod](go.mod#L7-L31)

按"数据包流经的顺序"理解组件分工是最直观的方式：

| 组件 | 代码位置 | 职责 |
|------|---------|------|
| dataplane.Controller | `pkg/dataplane/controller.go` | 同步 nftables 规则；从 NFQUEUE 收包、回注判决 |
| Packet 解析器 | `pkg/network/packet.go` | 从原始字节提取 IP 族、五元组、TCP 标志 |
| PolicyEngine | `pkg/networkpolicy/engine.go` | 串联评估器，执行出站/入站流水线 |
| PolicyEvaluator 契约 | `pkg/api/interfaces.go` | 插件接口：accept/deny/next 与 ManagedIPs |
| 标准 NP 评估器 | `pkg/networkpolicy/networkpolicy.go` | 实现 networking.k8s.io/v1 策略语义 |
| PodInfo 提供者 | `pkg/podinfo/` | IP → Pod UID/标签的解析与多级回退 |
| BoundedFrequencyRunner | `pkg/runner/` | 事件合并、失败重试与周期性强制的同步模型 |

Sources: [packet.go](pkg/network/packet.go#L42-L59)、[engine.go](pkg/networkpolicy/engine.go#L24-L40)

## 运行形态：一个代码库，多种二进制变体

`cmd/` 目录下每个子目录都是一个独立二进制的入口，它们共享同一套数据面与引擎骨架，仅装配的评估器集合不同——这正是插件化架构的价值所在：

| 二进制变体 | 入口 | 装配差异 |
|-----------|------|---------|
| standard | `cmd/kube-network-policies/standard` | 标准 NetworkPolicy 评估器 |
| npa-v1alpha2 | `cmd/kube-network-policies/npa-v1alpha2` | ClusterNetworkPolicy（v1alpha2 API）评估器 |
| npa-v1beta1 | `cmd/kube-network-policies/npa-v1beta1` | ClusterNetworkPolicy（v1beta1 API）评估器 |
| iptracker | `cmd/kube-network-policies/iptracker` | IPTrackerNetworkPolicy 评估器（多集群场景） |
| kube-ip-tracker | `cmd/kube-ip-tracker/standard` | 独立的跨集群 IP 状态跟踪器 |

以 standard 变体为例，`main.go` 把评估器按顺序追加进流水线数组（排序即执行优先级），然后调用共享的 `cmd.Start()` 一并拉起判决日志器、`:9080` 指标端点和数据面控制器。

Sources: [main.go](cmd/kube-network-policies/standard/main.go#L159-L180)、[cmd.go](pkg/cmd/cmd.go#L55-L90)

无论哪种变体，进程都以特权 DaemonSet 运行：需要 `privileged: true` 与 `NET_ADMIN` 能力来操作 nftables 和 NFQUEUE。`strict-mode`（默认开启，策略变更也作用于已建立连接）与 `netfilter-bug-1766-fix`（内核 DNS 竞态 workaround）等关键运行模式均通过命令行参数控制。

Sources: [values.yaml](charts/kube-network-policies/values.yaml#L18-L27)、[cmd.go](pkg/cmd/cmd.go#L31-L45)

本页只需建立"存在多种变体"的认知即可，各变体的组装细节、CRD 安装方式和参数语义请见后续专题页。

## 建议的阅读路径

作为入门篇，推荐按以下顺序推进，每一步都建立在前一步的概念之上：

1. **动手体验** — 先用 KIND 在本地跑起来，直观感受网络策略的拦截效果：[快速开始：使用 KIND 搭建本地集群并部署验证](2-kuai-su-kai-shi-shi-yong-kind-da-jian-ben-di-ji-qun-bing-bu-shu-yan-zheng)
2. **部署深入** — 理解三种安装产物与 CNP CRD 的关系：[部署方式详解：原生清单、Helm Chart 与 ClusterNetworkPolicy CRD](3-bu-shu-fang-shi-xiang-jie-yuan-sheng-qing-dan-helm-chart-yu-clusternetworkpolicy-crd)
3. **运行模式** — 掌握 fail-open、strict-mode 等影响行为的关键开关：[命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)
4. **数据面原理** — 本页设计哲学的完整展开：[数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)
5. **一个包的旅程** — 逐行跟踪判决回注的完整代码路径：[数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)
6. **插件契约** — 理解 accept/deny/next 后，阅读扩展机制的起点：[PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)

如果你更关心"如何把它嵌入自己的项目"，也可以从设计维度直接跳转到 [可嵌入的库式设计：与任意 CNI 叠加共存及第三方项目集成（Kindnet、多集群策略）](7-ke-qian-ru-de-ku-shi-she-ji-yu-ren-yi-cni-die-jia-gong-cun-ji-di-san-fang-xiang-mu-ji-cheng-kindnet-duo-ji-qun-ce-lue)。