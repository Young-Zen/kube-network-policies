`kube-network-policies` 的数据面完全建立在内核 netfilter 的 NFQUEUE 机制之上：内核把流量的首个包投递到用户态，由用户态策略引擎判决后回注。这种架构的性能优势来自"不把策略逻辑编译进内核规则"，但代价是项目的正确性与内核 netfilter/conntrack 的具体行为深度耦合——内核缺陷会直接穿透到用户态策略执行层。本页盘点代码库中显式处理过的内核级陷阱，核心剖析其中影响面最大的一个：**netfilter bug 1766**（UDP DNS 请求与 conntrack 子系统的竞态），以及项目通过 **DNS PREROUTING 钩子**实现的规避方案。

## 为什么 NFQUEUE 项目必须直面内核缺陷

项目的数据面设计哲学写在数据面控制器的文件头注释中：不把复杂逻辑翻译成 iptables/nftables/eBPF 规则，而是利用 NFQUEUE 在用户态处理每条连接的首包并给出判决，从而把"仅处理 conntrack 所认为的 NEW 状态连接"作为唯一的内核侧过滤条件。这意味着包的捕获点、conntrack 状态判定、NAT 翻译时机，全部依赖内核既有语义，任何一处内核行为的偏差都会成为兼容性陷阱 [controller.go](pkg/dataplane/controller.go#L29-L43)。

历史上项目已经为多个内核行为偏差付出了工程代价，代码中保留了对应的引用与规避逻辑：NFQUEUE 与 conntrack 标签扩展的交互、GSO 大包处理、IPVS 钩子优先级、netlink 事务竞态等。其中 netfilter bug 1766（bugzilla 编号，见 <https://bugzilla.netfilter.org/show_bug.cgi?id=1766>）影响的是集群中最基础也最高频的流量——Pod 对 CoreDNS 的 UDP DNS 查询，因此项目为它单独设置了默认开启的特性开关。理解这一陷阱及其修复，是运维和二次开发此项目绕不开的一课 [cmd.go](pkg/cmd/cmd.go#L46)。

## netfilter bug 1766：UDP DNS 请求与 conntrack 的竞态

该缺陷被代码注释精确定义为"**UDP DNS 请求与 conntrack 处理过程竞态引发的内核 bug**"。项目在其下游 issue #12 中跟踪了该问题，并指明了上游修复位置：Linux 内核 commit `8af79d3edb5fd2dce35ea0a71595b6d4f9962350`；命令行帮助进一步说明该修复已进入 **6.12+ 内核**，此前的内核都需要规避 [controller.go](pkg/dataplane/controller.go#L988-L995)。

修复思路记录在原始提交（`bd6ecd1`，"fix netfilter conntrack race"，PR #95 `workaround_dns`）中：既然缺陷的触发路径是 DNS 包在 POSTROUTING 钩子被排队，那么就把 DNS 包的处理点改到 **PREROUTING 钩子、DNAT 发生之后**——这样既能绕开缺陷路径，又让用户态在评估时看到的是"已解析的目标 IP"，即 kube-dns Service 背后真实的 CoreDNS Pod 地址。这是一次典型的"用钩子位置换正确性"的兼容性设计：不改判决逻辑，只改包被捕获的时机与视角 [controller.go](pkg/dataplane/controller.go#L988-L992)。

对不熟悉 nftables 术语的读者，先补充两个前提概念：**基链（base chain）** 是挂在特定钩子（hook）上的规则入口，注册后持续生效；**优先级（priority）** 决定同一条钩子上多条基链的执行顺序，`dstnat + 5` 表示在 DNAT（目标地址翻译）完成之后再执行。理解了这两点，下面的代码与规则就容易读了。

## 修复的实现：addDNSRacersWorkaroundRules

规避逻辑只在 `Config.NetfilterBug1766Fix` 为 true 时启用，在 nftables 规则同步的末尾被调用 [controller.go](pkg/dataplane/controller.go#L963-L965)。该配置项由 `dataplane.Config` 承载（与 `FailOpen`、`QueueID` 等并列），是数据面的一等配置而非硬编码行为 [controller.go](pkg/dataplane/controller.go#L61-L69)。

函数本体创建了一条名为 `prerouting` 的过滤基链，钩子为 `ChainHookPrerouting`，优先级为 `ChainPriorityNATDest + 5`（即 DNAT 之后）——这正是"DNAT 之后才排队"的关键 [controller.go](pkg/dataplane/controller.go#L996-L1004)。链内先用两条短路规则缩小捕获范围：非 UDP 包直接 `accept`，UDP 但目标端口不是 53 的包也直接 `accept`；换言之，**只有 UDP DNS 请求**会被改道到用户态，TCP DNS 或其他流量仍走原有路径 [controller.go](pkg/dataplane/controller.go#L1006-L1027)。

随后是队列规则，复用主数据面的 `QueueID`（fail-open 时同样带 `bypass` 标志）。在非 divertAll 模式下，按 IPv4/IPv6 × 源地址/目标地址四个维度匹配 `podips-v4`/`podips-v6` 集合后入队——源地址匹配覆盖 Pod 发出的查询（如发往 node-local DNS 或外部解析器），目标地址匹配覆盖发往 Pod 内 DNS 服务器（CoreDNS）的查询 [controller.go](pkg/dataplane/controller.go#L1029-L1080)。值得注意的一个实现细节是：与 `input` 链显式限定 `ct state new` 不同，这里的 queue 规则没有 conntrack 状态表达式，任何命中集合的 UDP/53 包都会入队 [controller.go](pkg/dataplane/controller.go#L1035-L1080)。而在 divertAll 模式（如 ClusterNetworkPolicy 变体拦截全部流量）下，两条过滤规则之后直接跟一条无条件的 queue 规则 [controller.go](pkg/dataplane/controller.go#L1081-L1089)。

POSTROUTING 侧必须有配套动作，否则同一个 DNS 请求会在两个钩子上被排队两次。当修复开启时，主评估链 `postrouting`（优先级 `srcnat - 5`）的第一条规则就是 `udp dport 53 accept`，注释明确写着 "DNS is processed by addDNSRacersWorkaroundRules()"——已被 PREROUTING 处理过的 DNS 请求在这里被直接放行，不再重复排队 [controller.go](pkg/dataplane/controller.go#L617-L645)。

## 数据包流路径对比

下图对比修复开启与关闭时一条 Pod DNS 查询（目标为 Service ClusterIP）的完整路径。请结合前文的钩子与优先级概念阅读：

```mermaid
flowchart TD
    A["Pod 发出 UDP DNS 请求<br/>目标 = kube-dns ClusterIP"] --> B["PREROUTING: kube-proxy DNAT<br/>ClusterIP → CoreDNS Pod IP"]

    subgraph FIX["--netfilter-bug-1766-fix=true（默认）"]
        B --> C["prerouting 基链<br/>priority = dstnat + 5"]
        C -->|"非 UDP 或 dport ≠ 53"| D["accept, 交给后续钩子"]
        C -->|"UDP dport 53 且命中 podips"| E["NFQUEUE: 用户态评估（唯一一次）"]
        E --> F["FORWARD"]
        F --> G["postrouting 基链 srcnat - 5<br/>udp dport 53 accept → 直接放行"]
    end

    subgraph NOFIX["--netfilter-bug-1766-fix=false（旧路径）"]
        B --> X["FORWARD"]
        X --> Y["postrouting 基链 srcnat - 5<br/>无 DNS 放行规则, 命中 podips → NFQUEUE<br/>(触发 bug 1766 竞态路径)"]
        Y --> Z["用户态判决后继续"]
    end

    G --> H["SNAT / 发出"]
    Z --> H
```

修复开启时，用户态评估发生在 DNAT 之后，队列捕获的包与最终注入回内核的包在目标地址上完全一致（都是 CoreDNS Pod IP）；修复关闭时，捕获点回落到 POSTROUTING，这正是 bug 1766 竞态所涉及的路径。

## 渲染后的 nftables 规则对照

单元测试 `TestNetworkPolicies_SyncRules` 在独立的网络命名空间中执行真实同步，用 `nft list table` 断言最终规则集，因此它本身就是这份"规则对照表"的可执行规格 [controller_test.go](pkg/dataplane/controller_test.go#L244-L253)。修复开启（默认）时，规则集包含 prerouting 基链，且 postrouting 以 `udp dport 53 accept` 开头 [controller_test.go](pkg/dataplane/controller_test.go#L280-L328)：

```nft
chain prerouting {
    type filter hook prerouting priority dstnat + 5; policy accept;
    meta l4proto != udp accept
    udp dport != 53 accept
    ip saddr @podips-v4 queue flags bypass to 102
    ip daddr @podips-v4 queue flags bypass to 102
    ip6 saddr @podips-v6 queue flags bypass to 102
    ip daddr @podips-v6 queue flags bypass to 102
}
```

| 维度 | 修复开启（默认） | 修复关闭 |
|---|---|---|
| `postrouting` 首条规则 | `udp dport 53 accept`（DNS 不再排队） | 无此规则，DNS 与普通流量一样排队 |
| `prerouting` 基链 | 存在，priority `dstnat + 5` | 完全不存在 |
| 用户态看到的 DNS 请求 | DNAT 后的真实 Pod IP，在 PREROUTING 评估一次 | POSTROUTING 评估（bug 1766 触发路径） |
| 非 UDP / 非 53 端口流量 | 不受影响，走 postrouting 常规路径 | 同左 |

当 `NetfilterBug1766Fix` 为 false 时（测试中第三个用例，构造 Config 时未设置该字段），期望规则集只剩 `postrouting` 与 `input` 两条基链，postrouting 中也没有 UDP 53 放行规则 [controller_test.go](pkg/dataplane/controller_test.go#L376-L416)。

## 配置、默认值与退出条件

该行为通过 `--netfilter-bug-1766-fix` 命令行开关控制，**默认为 true**，帮助文本同时给出适用边界："在 PREROUTING 钩子处理 DNS 包以规避 conntrack 子系统的竞态，6.12+ 内核不再需要" [cmd.go](pkg/cmd/cmd.go#L40-L49)。开关经 `Options` 结构进入 `dataplane.Config`，随各二进制变体的 main 函数完成装配 [cmd.go](pkg/cmd/cmd.go#L20-L30)、[main.go](cmd/kube-network-policies/standard/main.go#L78-L83)。

官方安装清单 `install.yaml` 并未显式写出这个参数，直接依赖默认值开启，只有 `--hostname-override`、`--v` 与 `--nfqueue-id=98` 被显式传入 [install.yaml](install.yaml#L72-L76)。官方文档的旗标表中同样记录了默认值与语义——"在 PREROUTING 处理 DNS 包，以防止 v6.12 之前内核的 conntrack 竞态缺陷" [flavors-and-architectures.md](site/content/docs/user/flavors-and-architectures.md#L60-L68)。据此可以得出清晰的运维结论：**全部节点内核 ≥ 6.12 后**，可以安全地显式传入 `--netfilter-bug-1766-fix=false` 移除 prerouting 链；混合内核版本的集群应保持默认开启，因为它只对 UDP/53 流量生效，额外开销可以忽略。

## 其余内核级陷阱清单

bug 1766 不是孤例。同一个数据面里还沉淀了多个针对内核行为的防御性设计，它们共同构成了这个项目"内核兼容性"的完整拼图。

**GSO 大包与 netfilter bug 1742。** 打开队列时必须设置 `NfQaCfgFlagGSO`：设置后内核不再对 offload 大包做昂贵的规范化/分段，代价是应用必须能处理超过 MTU 的包；代码注释同时指出这解决了一个 SCTP 相关的 bug，并引用了 bugzilla 1742。主队列的 `MaxPacketLen` 仅设为 128 字节，因为项目只关心头部 [controller.go](pkg/dataplane/controller.go#L229-L250)。

**nf_ct_drop_unconfirmed：related 回复包不能入队。** 内核对 ICMP 错误、TCP RST（如 kube-proxy 对无后端 Service 的 reject）这类 related 状态的回复包有一条铁律：nfqueue 拒绝把"其未确认 conntrack 条目与触发它的包共享"的包送入队列（`nf_ct_drop_unconfirmed`），直接释放且不给判决——客户端于是收不到错误并反复重试直至超时。对策是在队列规则之前显式放行 `ct state related ct direction reply` 的包，它们本就应答于已发出的包、无法新建连接，不做用户态评估是安全的 [controller.go](pkg/dataplane/controller.go#L780-L795)。

**IPVS LOCAL_IN 钩子与 input 链优先级。** 评估 Pod 到节点本机流量的 `input` 基链特意使用 `srcnat + 1` 优先级，注释写明必须运行在 IPVS 的 LOCAL_IN 钩子（使用 `srcnat - 2` 与 `srcnat - 1` 优先级）之后，并链接了内核 `ip_vs_core.c` 的源码位置——否则评估看到的将是 IPVS 翻译前的地址 [controller.go](pkg/dataplane/controller.go#L893-L905)。

**conntrack label 扩展的 ENOSPC 陷阱。** 队列判决通过设置 conntrack label 标记"已接受"的连接，但内核只有在规则集里存在 `ct label set` 表达式时才会为条目分配 label 扩展空间，否则后续的 netlink 写操作会以 ENOSPC 失败。因此在链尾常驻一条用 `Immediate` 数据设置 label 的"哑"规则来启用扩展机制，注释引用了相关内核补丁 [controller.go](pkg/dataplane/controller.go#L880-L891)。

**nfqueue 绑定竞态。** go-nfqueue 先绑定队列再分步发送队列参数，若规则已安装（如 fail-open 下重启），内核在 bind 与 ack 之间就可能投递数据包，导致 "mismatched sequence in netlink reply" 并使控制器退出。对策是 `openQueue` 中带退避的"关闭-重开-重注册"循环——关闭 socket 会解绑队列，让包重新旁路，为下一次尝试清场 [controller.go](pkg/dataplane/controller.go#L331-L359)。

**netlink 事务：被拒绝 vs 已提交。** 规则同步先尝试原地更新，失败时借助 `IsNetlinkRejection` 区分两类错误：内核以裸 errno 拒绝事务（什么都没生效，可以换个事务重建表）；而读不到回复的错误意味着事务可能已提交，只能原样重试。这个判定封装在 `pkg/network` 中，数据面与 DNS 代理共用 [netlink.go](pkg/network/netlink.go#L12-L27)、[dnsagent.go](pkg/dns/dnsagent.go#L160-L179)。这里还藏着一条对运维最重要的内核行为注释：**删除基链会让内核丢弃该网络命名空间中所有 nfqueue 里等待的包**，因此同步优先原地更新、重建表是最后手段 [controller.go](pkg/dataplane/controller.go#L505-L546)。

**CtInfo 状态判定。** 队列配置了 `NfQaCfgFlagConntrack` 后，内核随每个包附带 `NFQA_CT_INFO`，代码按 `nf_conntrack_common.h` 的值常量实现 `isReply`（镜像内核 `CTINFO2DIR()`）与 `isEstablished`，用于把回复方向的包还原为连接的原始方向再评估 [controller.go](pkg/dataplane/controller.go#L254-L278)、[conntrack.go](pkg/dataplane/conntrack.go#L109-L140)。这部分与严格模式下已建立连接的动态重评估直接相关，深入讨论见 [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu)。

## 陷阱速查表

| 陷阱 | 触发场景 | 用户可见表征 | 项目的对策 | 代码位置 |
|---|---|---|---|---|
| bug 1766（DNS × conntrack 竞态） | < 6.12 内核，UDP DNS 经 POSTROUTING 排队 | DNS 解析间歇性失败（issue #12） | PREROUTING `dstnat + 5` 排队 + POSTROUTING 放行，默认开启 | [controller.go](pkg/dataplane/controller.go#L963-L1090) |
| bug 1742（GSO 大包） | 队列未设 GSO flag，内核规范化大包 | SCTP 异常、性能损耗 | `NfQaCfgFlagGSO` 常开，头部拷贝 128 字节 | [controller.go](pkg/dataplane/controller.go#L229-L250) |
| `nf_ct_drop_unconfirmed` | related 回复包（ICMP 错误/RST）落入队列规则 | 客户端收不到错误、重试超时（issue #425） | 队列前放行 `related + reply` 方向 | [controller.go](pkg/dataplane/controller.go#L780-L795) |
| IPVS 钩子优先级 | IPVS 集群中评估节点本机流量 | 评估到翻译前地址 | `input` 链用 `srcnat + 1` 晚于 IPVS | [controller.go](pkg/dataplane/controller.go#L893-L905) |
| conntrack label ENOSPC | 无 `ct label set` 规则时写 label | netlink 操作报 ENOSPC | 链尾常驻哑规则启用扩展 | [controller.go](pkg/dataplane/controller.go#L880-L891) |
| nfqueue 绑定竞态 | 规则已装时重启，bind 与 ack 间隙来包 | 控制器因 sequence 不匹配退出 | 关闭重开重试（最多 5 次退避） | [controller.go](pkg/dataplane/controller.go#L331-L359) |
| 删链丢弃队列中的包 | 同步重建表/基链 | 命名空间内 nfqueue 等待包全丢 | 优先原地更新，重建是最后手段 | [controller.go](pkg/dataplane/controller.go#L505-L546) |

## 与其他子系统的边界

需要划清两条边界，避免把本页内容与相邻机制混淆。其一是 **DNS 域名缓存代理**（FQDN 策略，NPEP-133）虽然名字里也有 DNS，但它在独立表 `kube-network-policies-dnscache` 中用一条 `postrouting`、优先级 `last` 的基链捕获的是 UDP **源端口 53 的 DNS 应答**，与 bug 1766 的请求侧处理互不相干，细节见 [DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi) [dnsagent.go](pkg/dns/dnsagent.go#L202-L231)。其二是 **divertAll 语义**：当存在 AdminNetworkPolicy/ClusterNetworkPolicy 类评估器要求拦截全部流量时，prerouting 链的 queue 规则退化为无条件排队，此时所有 UDP/53 包（不限 Pod IP）都会经过用户态，这是变体行为而非 bug 修复本身的一部分 [controller.go](pkg/dataplane/controller.go#L1081-L1089)。

## 小结与延伸阅读

回到本页的标题：netfilter bug 1766 之于这个项目，是"用户态策略执行器必须内嵌内核兼容性工程"的最佳标本——修复本身只有一条基链加几条规则，却同时涉及钩子优先级（`dstnat + 5`）、NAT 时机（DNAT 之后）、队列去重（POSTROUTING 放行）与版本退出条件（6.12+）。验证当前集群的实际规则集只需 `nft list table inet kube-network-policies`，对照本页的规则片段即可确认 prerouting 链是否存在；规则渲染的正确性则由需要 root 或非特权用户命名空间的单元测试保障 [controller_test.go](pkg/dataplane/controller_test.go#L244-L253)、[controller_test.go](pkg/dataplane/controller_test.go#L833-L841)。

若要继续深入，建议按以下路线阅读：理解整体捕获模型请回看 [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue) 与 [数据包生命周期：从内核拦截、用户态评估到判决回注的完整流程](6-shu-ju-bao-sheng-ming-zhou-qi-cong-nei-he-lan-jie-yong-hu-tai-ping-gu-dao-pan-jue-hui-zhu-de-wan-zheng-liu-cheng)；规则同步与 podips 集合的按需捕获设计见 [nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)；全部命令行旗标的运维参考见 [命令行参数与运行模式：fail-open、strict-mode、nfqueue-id 等核心选项](4-ming-ling-xing-can-shu-yu-yun-xing-mo-shi-fail-open-strict-mode-nfqueue-id-deng-he-xin-xuan-xiang)；队列指标与丢包观测见 [Prometheus 指标体系：数据面与策略引擎的关键度量与 :9080 指标端点](23-prometheus-zhi-biao-ti-xi-shu-ju-mian-yu-ce-lue-yin-qing-de-guan-jian-du-liang-yu-9080-zhi-biao-duan-dian)，KIND 集群上的故障排查技巧见 [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao)。