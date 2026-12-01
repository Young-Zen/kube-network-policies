任何基于声明式 API 驱动命令式数据面的控制器都必须回答三个问题：事件风暴时如何避免重复执行昂贵的同步操作？同步失败后如何以有界的方式恢复？在没有任何事件时如何保证数据面状态不会悄然漂移？本仓库的答案集中在 `pkg/runner` 包中的 `BoundedFrequencyRunner`——一个从 Kubernetes 项目继承（文件头保留 2017 年 Kubernetes Authors 版权声明）、但针对本数据面重写的频率受限执行器。本文剖析它的契约、循环机制、重试调度语义，以及它在数据面控制器中的完整布线，并解释其 maxInterval 契约如何成为跨组件的架构参数。

## 为什么需要有界频率的同步器

数据面控制器面临的事件流来自多个 informer：Pod 的增删改、NetworkPolicy 的增删改都可能瞬间形成事件风暴（例如批量调度 Pod、批量更新策略）。而每一次同步动作 `syncNFTablesRules` 都是一次完整的 nftables 规则集事务——读取引擎全部 ManagedIPs、重建 IP 集合、刷写规则——开销与集群中受管 IP 数量成正比，逐事件执行显然不可行。控制器的注释明确指出同步器的职责划分：**minInterval 用于合并快速变更（如多个 Pod 更新）为单次执行，retryInterval 用于失败后的短期重试，maxInterval 保证即使没有事件也周期性重新同步**。

Sources: [controller.go](pkg/dataplane/controller.go#L129-L139)、[controller.go](pkg/dataplane/controller.go#L29-L43)

```mermaid
flowchart LR
    subgraph Events["事件风暴"]
        E1["Pod 事件 x N"]
        E2["NetworkPolicy 事件 x M"]
    end
    E1 --> C["事件合并<br/>容量为 1 的信号通道"]
    E2 --> C
    C --> R["BoundedFrequencyRunner<br/>串行调度"]
    R --> S["一次完整同步<br/>读取当前全量状态"]
    S --> OK["成功: 进入冷却期<br/>下次周期由 maxInterval 决定"]
    S --> Err["失败: min-retryInterval,<br/>maxInterval 内重试"]
```

这一模式本质上是 Kubernetes 生态中经典的**电平触发调和**：同步函数每次执行都不消费事件增量，而是重新读取 lister 的当前全量状态（`GetManagedIPs`），因此中间态事件被合并丢弃是安全的——最后一次执行自然收敛到最新状态。

Sources: [controller.go](pkg/dataplane/controller.go#L517)、[networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L139-L160)

## 核心契约：三个时间参数与两个保证

`NewBoundedFrequencyRunner` 的文档注释给出了精确的语义承诺，理解"测量起点"是正确使用它的关键：

| 参数 | 测量起点 | 保证的语义 | 失败场景下的角色 |
| --- | --- | --- | --- |
| `minInterval` | 上一次执行的**完成时刻** | 下一次执行的最早开始时间（冷却期） | 同样约束重试执行的最早开始时间 |
| `retryInterval` | 上一次**失败执行**的完成时刻 | 失败后不晚于该值再次尝试 | 与 `maxInterval` 取较小值作为下一次调度间隔 |
| `maxInterval` | 上一次执行的完成时刻（或 `Loop` 启动时刻） | 至少每 `maxInterval` 执行一次，无事件也强制 | 为重试间隔封顶，防止无限密集重试 |

两个保证合起来构成完整契约：**最小间隔**防止突发执行（冷却期内调用 `Run()` 被合并并推迟到间隔期满），**最大间隔**保证周期性执行（即使没有任何显式 `Run()` 调用，也用于状态刷新）。构造函数在 `maxInterval < minInterval` 时直接 panic——这是一个编程期错误而非运行期故障。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L44-L61)、[bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L67-L70)

## 实现剖析：单 goroutine、双 Timer 与容量为 1 的信号通道

`BoundedFrequencyRunner` 的全部状态可以用五个字段概括：三个时间间隔、一个**容量为 1 的 `run` 信号通道**、以及两个 `clock.Timer`（`minIntervalTimer` 与 `nextRunTimer`）。结构体注释特别指出 `nextRunTimer` 是"maxInterval 与 retryInterval 逻辑的合并定时器"——这是本实现区别于逐事件排队方案的核心设计：重试与周期性强制不是两个独立机制，而是**同一次"调度未来执行"**。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L28-L42)、[bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L96-L98)

**`Run()` 是完全非阻塞的边沿触发信号**。它通过 `select` + `default` 尝试向通道发送一个空结构体：通道为空则入队，已有待处理信号则直接丢弃。由此形成精确的合并语义——文档原文："一旦有一个待执行的排队请求，后续 `Run()` 调用在其执行前不会产生任何效果"。配合单 goroutine 的 `Loop`，所有 `fn` 执行天然串行化，这对 nftables 的 netlink 事务至关重要（并发的规则集事务会产生竞态）。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L145-L155)、[bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L147-L148)

`Loop` 的每个迭代分为四个阶段，构成完整的同步状态机：

```mermaid
sequenceDiagram
    participant Ev as 事件源
    participant Ch as run 通道（容量 1）
    participant L as Loop goroutine
    participant F as fn 同步函数

    Ev->>Ch: Run() 信号
    L->>F: 阶段1: select 命中信号, 立即执行
    F-->>L: 返回结果
    L->>L: 阶段2: 依据结果重置 nextRunTimer
    L->>L: 阶段3: minInterval 冷却期阻塞
    Ev->>Ch: 冷却期内 Run() x N（合并为 1 个信号）
    L->>L: 冷却结束, 检测到待处理信号
    L->>F: 合并执行一次
    F-->>L: 返回结果
    Note over L: 无事件时 nextRunTimer 到期, 周期性强制执行
```

第一阶段是 `select` 三路等待：stop 信号、`nextRunTimer` 到期（周期强制或已调度的重试）、`run` 信号（`Run()` 触发）。第二阶段先停掉两个定时器（代码注释说明这是为了让使用 fake clock 的测试能与 `fakeClock.HasWaiters()` 同步），再通过 `defer utilruntime.HandleCrash()` 包裹执行工作函数——工作函数 panic 不会击穿 `Loop` goroutine。第三阶段依据执行结果计算下一次调度间隔（下节详述）。第四阶段是**冷却期阻塞**：无条件等待 `minInterval` 过去才进入下一轮 `select`。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L87-L143)、[bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L109-L111)

冷却期语义有一个容易被忽略的推论：`minInterval` 度量的是**上一次执行的完成到下一次执行的开始**，而非两次触发之间的间隔。测试 `Test_BoundedFrequencyRunner` 精确验证了这一点：t=500ms 与 t=999ms 的两次 `Run()` 被合并，t=1000ms 冷却期满时只执行一次（第二次调用）；而冷却期过后若没有任何排队信号，即使时间流逝也不会触发执行。

Sources: [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L90-L162)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L143-L149)

## 失败重试的调度语义：重试是一次"重置"，不是"排队"

`fn` 签名为 `func() error`，返回错误时 `Loop` 进入重试调度分支：`nextInterval` 取 `retryInterval` 与 `maxInterval` 的较小值（保证重试永远被 maxInterval 封顶），并以 V(3) 级别记录调度日志。**成功执行时 `nextInterval` 回落为 `maxInterval`，这等价于取消任何已调度的待定重试**——因为重试不是队列中的条目，而只是 `nextRunTimer` 的一次重置。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L115-L133)

```mermaid
flowchart TD
    A["fn 执行完成"] --> B{"返回 error?"}
    B -- "否" --> C["nextInterval = maxInterval<br/>成功即取消待定重试"]
    B -- "是" --> D["nextInterval = min retryInterval, maxInterval"]
    C --> E["重置 minIntervalTimer 与 nextRunTimer"]
    D --> E
    E --> F["minInterval 冷却期阻塞"]
    F --> G["select: stop / nextRunTimer / run 信号"]
    G -- "到期或信号" --> A
    G -- "stop" --> H["Loop 退出并 close run 通道"]
```

这一设计产生三个可从测试中验证的行为特征。**其一，持续失败产生周期性重试**：`Test_BoundedFrequencyRunnerRetry_RealClock` 验证了失败后按 `retryInterval` 连续多次重试（调用序号 2、3、4 逐次推进）。**其二，成功与重试的竞态天然消解**：`Test_BoundedFrequencyRunnerRetry` 中"Retry was cancelled because we already ran"两处断言证明，只要在重试到期前发生了成功执行，重试定时器就被重置为 maxInterval，不会产生多余的执行。**其三，重试不能穿透冷却期**：`Test_BoundedFrequencyRunnerRetryShorterThanMinInterval` 构造了 `retryInterval (1s) < minInterval (5s)` 的场景，验证重试定时器到期后执行仍要等待 minInterval 冷却结束——第四阶段的阻塞不区分唤醒原因是重试还是事件。

Sources: [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L377-L415)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L220-L230)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L269-L315)

| 边界情形 | 行为 | 证据位置 |
| --- | --- | --- |
| `maxInterval < minInterval` | 构造时立即 panic | [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L67-L70) |
| `retryInterval < minInterval` | 重试被冷却期地板延迟，minInterval 期满后执行 | [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L294-L307) |
| 失败后有成功执行 | 待定重试被取消（定时器重置为 maxInterval） | [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L220-L230) |
| 持续失败 | 以 retryInterval 为周期反复重试，永不放弃 | [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L398-L415) |
| Loop 已退出后再调用 Run() | `defer close(bfr.run)` 已关闭通道，发送将 panic（Go 通道语义） | [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L91) |
| Loop 未运行时调用 Run() | 文档注明信号"可能被无限期推迟"——没有 Loop 消费者就没有执行 | [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L145-L146) |

## 周期性强制的自愈语义与启动时序

`Loop` 启动时两个定时器即被初始化：`minIntervalTimer` 设为 minInterval，`nextRunTimer` 设为 maxInterval。这意味着**即使从未有人调用 `Run()`，首次周期性强制执行也会在 maxInterval 后发生**——`TestBoundedFrequencyRunner_RunAfterMaxInterval_RealClock` 在零 `Run()` 调用的条件下验证了 maxInterval 后恰好出现一次执行。这正是数据面自愈能力的来源：错过的 informer 事件、被内核拒绝的 netlink 事务、或者外部对规则的篡改，最迟都会在一个 maxInterval 周期内被全量重同步修正。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L93-L98)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L359-L375)

数据面控制器的启动顺序刻意安排了 runner 与首次同步的关系：`Controller.Run` 先等待策略引擎所有 evaluator 就绪，注册指标，**随后启动 `syncRunner.Loop`（及 strict 模式下的 `connRunner.Loop`），再直接调用 `syncNFTablesRules` 执行初始同步（绕过 runner 以保证队列打开前规则就位），最后才打开 nfqueue 套接字**。初始同步失败只记录日志不阻塞启动——注释言明"The runner will retry"，后续收敛由事件触发的 `Run()` 或 maxInterval 周期兜底。

Sources: [controller.go](pkg/dataplane/controller.go#L178-L227)

## 在数据面控制器中的布线：事件源 → 引擎 → Runner → 同步函数

完整的信号链路纵贯四个层次。底部是 `api.SyncFunc` 回调类型，插件契约要求"evaluator 在其状态以任何需要重新同步数据面规则的方式变化时，**必须**调用该函数"；中部是 `PolicyEngine.SetDataplaneSyncCallbacks` 将回调扇出给全部 evaluator；顶部是各 evaluator 的 informer 事件处理器——Pod 与 NetworkPolicy 的增删改事件在确认与本地节点相关（Pod 在本节点且被策略选中）后才触发回调，默认初始化为 no-op 空函数以免控制器注册前产生空指针。

Sources: [interfaces.go](pkg/api/interfaces.go#L26-L28)、[interfaces.go](pkg/api/interfaces.go#L79-L82)、[engine.go](pkg/networkpolicy/engine.go#L143-L149)、[networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L36-L38)、[networkpolicy.go](pkg/networkpolicy/networkpolicy.go#L58-L117)

```mermaid
flowchart LR
    subgraph Informer["Informer 事件层"]
        PH["Pod Add Update Delete"]
        NPH["NetworkPolicy Add Update Delete"]
    end
    subgraph Engine["策略引擎层"]
        SNP["StandardNetworkPolicy 等 evaluator"]
        ENG["PolicyEngine.SetDataplaneSyncCallbacks 扇出"]
    end
    subplane[" "]
    subgraph DataPlane["数据面层"]
        CB["syncCallback"]
        SR["syncRunner 1s 1s 1h"]
        CR["connRunner 30s 15s 1h"]
        SYNC["syncNFTablesRules"]
        FE["firewallEnforcer"]
    end
    PH --> SNP
    NPH --> SNP
    ENG --> SNP
    SNP -- "syncCallback" --> CB
    CB --> SR
    CB -- "仅 strict 模式" --> CR
    SR -- "Loop 驱动" --> SYNC
    CR -- "Loop 驱动" --> FE
```

控制器创建了两个参数截然不同的 runner 实例，二者的参数差异直接反映了各自工作函数的成本模型：

| 属性 | `syncRunner` | `connRunner`（仅 strict 模式） |
| --- | --- | --- |
| 实例名 | `kube-network-policies` | `kube-network-policies-firewall-enforcer` |
| 工作函数 | `syncNFTablesRules`：全量重写 nftables 规则集 | `firewallEnforcer`：遍历 conntrack 表并重评估已建立连接 |
| minInterval | 1s | 30s |
| retryInterval | 1s | 15s |
| maxInterval | 1h | `FirewallEnforcerMaxInterval` = 1h |
| 成本考量注释 | 合并快速 Pod 变更 | "低于 nftables 同步频率以避免列举 conntrack 条目造成过载" |

Sources: [controller.go](pkg/dataplane/controller.go#L129-L152)、[controller.go](pkg/dataplane/controller.go#L56-L59)、[controller.go](pkg/dataplane/controller.go#L414-L503)、[controller.go](pkg/dataplane/controller.go#L505-L546)

值得注意的布线细节：`syncCallback` 在 strict 模式下**同时触发两个 runner**——策略变更既影响 nftables 的流量导流集合（新连接评估），也影响已建立连接的有效性（conntrack 重评估），两条调和路径必须一起推进。connRunner 的重试间隔（15s）小于 nftables 同步的重试间隔反而是合理的：重评估失败意味着已建立的连接仍在按过期策略放行，尽快重试的收益更高。

Sources: [controller.go](pkg/dataplane/controller.go#L154-L161)

## maxInterval 作为跨组件契约：DNS 缓存保留时间的推导

这个原语的影响半径超出了 runner 包本身。`FirewallEnforcerMaxInterval` 被导出为公共常量，DNS 域名缓存代理用它推导缓存条目的过期保留时间：`staleRetention = 2 * dataplane.FirewallEnforcerMaxInterval`。其注释给出了完整的推理链——TTL 过期的 DNS 条目对**新连接**立即失效，但已建立连接在 strict 模式下依赖防火墙执行器的周期性运行来刷新匹配；保留时间取"两次运行的最长间隔"的两倍，保证条目存活到最后一个使用它的连接关闭。这是 maxInterval 契约作为**系统级时间上界**被下游组件消费的范例：修改 runner 的周期参数不再只是局部调优，而是对 DNS 缓存语义的隐式修改。

Sources: [dnsagent.go](pkg/dns/dnsagent.go#L36-L44)、[controller.go](pkg/dataplane/controller.go#L56-L59)

## 可测试性设计：fake clock 注入与确定性时序验证

时间驱动逻辑的测试难点在于不能真实等待。本实现通过 `construct` 内部构造函数注入 `clock.Clock` 接口：生产路径使用 `clock.RealClock{}`，测试路径使用 `k8s.io/utils/clock/testing` 的 FakeClock，允许测试用 `fakeClock.Step()` 瞬时推进时间。测试基础设施的另外两个细节同样值得借鉴：`receiver` 的工作函数使用**无缓冲通道阻塞发送**调用序号，使测试对每次执行精确同步；主测试在每次执行后忙等 `fakeClock.Waiters() == 2`，确保两个定时器都已被重置后再推进时钟，消除 goroutine 调度的不确定性。

Sources: [bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L62-L67)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L29-L62)、[bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L107-L111)

fake clock 时序测试之外，文件还包含四个 real-clock 测试（`_RealClock` 后缀），用短间隔（数百毫秒级）验证真实定时器路径下的合并、maxInterval 周期与重试行为——两组测试互为补充：fake clock 组覆盖精确的相对时序断言，real clock 组覆盖生产时钟实现下的行为冒烟。V(3) 日志贯穿 `Loop` 生命周期（启动、停止、重试调度），为生产环境的同步行为提供了最低限度的可观测性。

Sources: [bounded_frequency_runner_test.go](pkg/runner/bounded_frequency_runner_test.go#L317-L415)、[bounded_frequency_runner.go](pkg/runner/bounded_frequency_runner.go#L90-L129)

## 小结

`BoundedFrequencyRunner` 用不到 160 行代码实现了一个完备的调和调度原语：容量为 1 的信号通道提供事件合并，双阶段等待提供冷却期语义，`nextRunTimer` 的统一重置将失败重试与周期性强制合并为单一机制，`HandleCrash` 与单 goroutine 串行化保证了执行安全。它的三个参数不是孤立的配置项，而是与插件回调契约（`SyncFunc`）、DNS 缓存保留时间（`staleRetention`）耦合的系统级时间上界。理解了这个原语，数据面控制器的"何时同步、失败怎么办、多久自愈"三个问题就有了确定性的答案。

若要继续深入这条链路的两端，建议阅读：

- [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue) —— 理解同步模型服务的整体架构
- [nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji) —— `syncRunner` 工作函数 `syncNFTablesRules` 的完整实现细节
- [conntrack 集成与严格模式防火墙执行器：已建立连接的动态重评估](13-conntrack-ji-cheng-yu-yan-ge-mo-shi-fang-huo-qiang-zhi-xing-qi-yi-jian-li-lian-jie-de-dong-tai-zhong-ping-gu) —— `connRunner` 工作函数 `firewallEnforcer` 的深入解析
- [DNS 域名缓存代理：嗅探 DNS 应答实现 FQDN 策略（NPEP-133）与 TTL 过期语义](19-dns-yu-ming-huan-cun-dai-li-xiu-tan-dns-ying-da-shi-xian-fqdn-ce-lue-npep-133-yu-ttl-guo-qi-yu-yi) —— maxInterval 契约的跨组件消费者
- [单元测试与基准测试：引擎、数据面与域名缓存的测试策略](25-dan-yuan-ce-shi-yu-ji-zhun-ce-shi-yin-qing-shu-ju-mian-yu-yu-ming-huan-cun-de-ce-shi-ce-lve) —— 本页 fake clock 测试方法论的体系化展开