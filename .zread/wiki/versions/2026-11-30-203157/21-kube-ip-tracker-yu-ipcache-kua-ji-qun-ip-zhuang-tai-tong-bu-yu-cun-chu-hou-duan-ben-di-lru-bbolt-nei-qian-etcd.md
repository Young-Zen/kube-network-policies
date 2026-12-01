本页深入解析仓库中的"IP 状态面"子系统：独立二进制 `kube-ip-tracker`（服务器端）与 `pkg/ipcache` 包（客户端及其存储后端）。该子系统将"IP → Pod 元数据"的归因数据从每个节点代理中剥离出来，集中到一台内嵌 etcd 的跟踪服务上，再通过 revision 恢复 + 增量 watch 的同步协议分发到各个 `kube-network-policies` 的 iptracker 变体代理，从而支撑跨集群（以及本集群跨节点）的策略评估。存储侧则提供了四种可组合的后端：纯内存 `LocalIPCache`、装饰器式的 `LRUStore`、持久化的 `BoltStore`（bbolt）与服务器端 `EtcdStore`（内嵌单成员 etcd）。

Sources: [main.go](cmd/kube-ip-tracker/standard/main.go#L54-L79)、[ipcache.go](pkg/ipcache/ipcache.go#L23-L48)

## 设计动机：为什么需要独立的 IP 状态面

标准变体的策略评估器依赖节点代理本地的 Pod/Namespace Informer 来完成"数据包 IP → Pod 标签"的归因，这在单集群内是自洽的；但一旦流量对端是其他集群（或该节点代理没有完整的 Pod 视图），本地 Informer 就无法给出答案。iptracker 变体把归因数据源替换为一个集中式的 **ipcache**：`kube-ip-tracker` 用一组 Informer 监听自己集群的 Pod、Namespace、Node，把每个 Pod IP 对应的 `PodInfo`（含 Pod/Namespace/Node 标签、容器端口、UID、cluster_id）写入内嵌 etcd；节点代理则以 etcd 客户端身份与之同步，在本地维护一份可持久化、带 LRU 热缓存的只读副本，并将它直接实现为 `api.PodInfoProvider` 接口。这样，评估引擎拿到的 `GetPodInfoByIP` 语义不变，但数据来源从"本地 API 服务器"变成了"远端 IP 状态服务"。

Sources: [interfaces.go](pkg/api/interfaces.go#L11-L14)、[main.go](cmd/kube-network-policies/iptracker/main.go#L161-L182)

## 总体拓扑与组件关系

整体数据流分为三段：**采集**（tracker 的 Informer 事件 → `NewPodInfo` → `EtcdStore` 写入）、**同步**（agent 的 `Client` 通过 etcd v3 协议做全量 + 增量同步到本地 bbolt/LRU 栈）、**消费**（策略评估器通过 `PodInfoProvider` 读取本地副本）。下面这张架构图标注了各组件所在的文件与关键接口：

```mermaid
flowchart TB
    subgraph TrackerCluster["kube-ip-tracker（中心服务，Deployment × 2）"]
        INF["Pod/Namespace/Node Informers<br/>cmd/kube-ip-tracker/standard/main.go"] -->|"Add/Update/Delete 事件"| UPD["updatePodInCache /<br/>deletePodFromCache"]
        UPD -->|"Upsert / DeleteIfOwner"| ETCD["EtcdStore（内嵌 etcd 单成员）<br/>pkg/ipcache/etcd.go"]
        ETCD --- DISK1[("etcd 数据目录<br/>--etcd-dir")]
    end
    subgraph AgentNode["kube-network-policies iptracker 变体（每节点 DaemonSet）"]
        CLI["ipcache.Client（etcd clientv3）<br/>pkg/ipcache/client.go"] -->|"全量同步 + 增量 watch"| ETCD
        CLI -->|"写穿透/读穿透"| LRU["LRUStore(256)"] --> BOLT["BoltStore<br/>(os.TempDir()/ipcache.bolt)"]
        CLI -->|"实现 PodInfoProvider"| FBP["FallbackPodInfoProvider<br/>(ipcache + NRI)"]
        FBP --> PE["PolicyEngine /<br/>IPTrackerNetworkPolicy"]
    end
    SVC["headless Service<br/>kube-ip-tracker:10999"] -.-> TrackerCluster
    AgentNode -.->|"gRPC/etcd + 可选双向 TLS"| SVC
```

注意两个实现细节：tracker 侧的内嵌 etcd 同时监听外部 TCP 地址和一个**内部 Unix socket**（`ipcache-internal.sock`），服务器自身的读写走 socket 以获得更好的性能；agent 侧的 `Client` 直接内嵌（embed）了本地 `Store`，因此它本身就同时满足 `Store` 与 `api.PodInfoProvider` 两个接口断言。

Sources: [etcd.go](pkg/ipcache/etcd.go#L132-L165)、[client.go](pkg/ipcache/client.go#L44-L58)、[client.go](pkg/ipcache/client.go#L57-L58)、[install-iptracker.yaml](install-iptracker.yaml#L37-L50)

## 数据契约：PodInfo protobuf

跨进程传输的数据契约定义在 `pkg/api/kubenetworkpolicies.proto` 中。`PodInfo` 是唯一在网络上传输的记录类型，它携带策略评估所需的全部归因信息：

| 字段 | 类型 | 用途 |
| --- | --- | --- |
| `name` / `labels` | string / map | Pod 名与标签，用于 `podSelector` 匹配 |
| `container_ports` | repeated ContainerPort | 容器端口（名称/端口号/协议） |
| `namespace` | Namespace 消息 | 命名空间名与标签，用于 `namespaceSelector` |
| `node` | Node 消息 | 节点名与标签，用于本地作用域判断 |
| `last_updated` | int64 | 记录更新时间戳 |
| `cluster_id` | string | 归属集群标识（kube-system 的 UID） |
| `IPs` | repeated string | 该 Pod 持有的全部 IP |
| `UID` | string | Pod UID，用于 IP 复用竞态下的所有权判定 |

Sources: [kubenetworkpolicies.proto](pkg/api/kubenetworkpolicies.proto#L22-L58)

记录的构造统一走 `api.NewPodInfo(pod, nsLabels, nodeLabels, clusterID)` 辅助函数：它把 `status.podIPs` 展开为 `IPs`、遍历所有容器的端口生成 `ContainerPorts`，并用 `api.PodUID` 取 Pod UID——对于静态 Pod 的镜像 Pod，会优先使用 `kubernetes.io/config.mirror` 注解中的 UID，使 kubelet 与容器运行时（NRI 路径）报告的身份保持一致。这一点在后文讨论 IP 所有权删除时是关键前提。

Sources: [helper.go](pkg/api/helper.go#L34-L75)、[helper.go](pkg/api/helper.go#L9-L21)

## kube-ip-tracker 服务端：从 Informer 事件到内嵌 etcd

### 启动流程与命令行选项

`kube-ip-tracker` 的启动顺序是：先创建 etcd 数据目录并启动 `EtcdStore` 缓存服务器，再根据 `--kubeconfig` 或 in-cluster 配置创建 clientset，最后启动三个 Informer 并等待缓存全量同步。只有 Informer 同步完成、且从 `kube-system` 命名空间对象上取到 UID（作为 `clusterID`）之后，进程才置位 `ready` 并进入服务状态——也就是说，服务器在"知道自己是谁"之前不会对外宣称就绪。

| 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `--listen-address` | `http://0.0.0.0:19090` | 缓存服务器（etcd 客户端协议）监听地址；官方清单中改为 `:10999` |
| `--kubeconfig` | 空 | 为空时使用 in-cluster 配置 |
| `--etcd-dir` | `./ipcache.etcd` | 内嵌 etcd 数据目录（权限 0700） |
| `--tls-ca-file` / `--tls-cert-file` / `--tls-key-file` | 空 | 三者同时提供时启用服务器端 TLS，并要求客户端证书认证 |

Sources: [main.go](cmd/kube-ip-tracker/standard/main.go#L43-L52)、[main.go](cmd/kube-ip-tracker/standard/main.go#L65-L100)、[main.go](cmd/kube-ip-tracker/standard/main.go#L158-L172)、[etcd.go](pkg/ipcache/etcd.go#L84-L95)

### 事件处理与缓存更新路径

Pod 事件处理器体现了几个明确的工程取舍。**Add** 时只要 Pod 拥有 IP 就写入；**Update** 分两条路径：如果 Pod 从"拥有 IP"变为"不拥有 IP"（如进入 Succeeded/Failed），立即释放其 IP 记录；否则仅当 `status.podIPs` 或 `labels` 发生 DeepEqual 差异时才重写，避免高频 status 更新（如重启计数）造成无谓的 etcd 写放大。**Delete** 处理了 Informer 的 tombstone 情况后走所有权校验删除。此外，Namespace 的标签变更会触发一次该命名空间内全部 Pod 的重写——因为 `namespaceSelector` 匹配依赖缓存在每条记录里的 ns 标签，而 tracker 并不订阅 Pod 之外的细粒度关联。

```mermaid
flowchart TD
    E["Pod 事件"] --> A{"AddFunc?"}
    A -- 是 --> O{"PodOwnsIPs 且有 IP?"}
    O -- 否 --> SKIP["跳过（hostNetwork/终态/无 IP）"]
    O -- 是 --> NS{"Namespace 存在?"}
    A -- 否 --> U{"UpdateFunc?"}
    U -- "失去 IP 所有权" --> DEL["deletePodFromCache"]
    U -- "PodIPs 或 Labels 变化" --> O
    U -- 其他 --> SKIP
    NS -- 是 --> N["读取 Node 标签 → NewPodInfo(clusterID)"]
    N --> W["对 status.podIPs 逐个 Upsert"]
    NS -- 否 --> WARN["告警并放弃本次更新"]
    DEL --> CAS["DeleteIfOwner(ip, uid)：仅删除仍归本 Pod 所有的记录"]
```

Sources: [main.go](cmd/kube-ip-tracker/standard/main.go#L102-L137)、[main.go](cmd/kube-ip-tracker/standard/main.go#L141-L156)、[main.go](cmd/kube-ip-tracker/standard/main.go#L181-L214)

值得注意的一个抽象是：事件处理器并不直接依赖 `EtcdStore` 的完整接口，而是面向一个只含 `Upsert` 与 `DeleteIfOwner` 两个方法的窄接口 `podStore` 编程——这让 `TestPodIPReuse` 等单元测试可以用内存 fake 精确复现 etcd 的所有权语义。

Sources: [main.go](cmd/kube-ip-tracker/standard/main.go#L175-L179)、[main_test.go](cmd/kube-ip-tracker/standard/main_test.go#L29-L43)

## IP 所有权与复用竞态的工程处理

IP 复用是这类状态服务最经典的一致性陷阱：Job Pod 结束后其 IP 仍残留在 `status.podIPs` 里，直到 TTL 控制器延迟删除 Pod 对象；期间新 Pod 可能已经拿到同一个 IP。`api.PodOwnsIPs` 从源头过滤——hostNetwork Pod 上报的是节点 IP，Succeeded/Failed Pod 的 IP 已被运行时释放，二者都视为"不拥有 IP"。删除路径则靠 UID 校验兜底：`deletePodFromCache` 用 `api.PodUID(pod)` 调用 `EtcdStore.DeleteIfOwner`，后者先读取现存记录、比较 `UID`，再以 `ModRevision` 作为比较条件执行 etcd 事务的 compare-and-delete——如果读取之后有更新的 Pod 抢先写入了该 IP，事务会静默失败，旧 Pod 的迟到删除不会误伤新主人的记录。

```mermaid
sequenceDiagram
    participant Job as Job Pod（uid-job）
    participant Trk as kube-ip-tracker
    participant Etcd as 内嵌 etcd
    participant Web as 新 Pod web（uid-web，复用同一 IP）
    Job->>Trk: 运行中 Upsert(ip, uid-job)
    Trk->>Etcd: PUT ipcache_data/ip = PodInfo{UID: uid-job}
    Job->>Trk: Succeeded（IP 残留在 status）
    Trk->>Etcd: DeleteIfOwner(ip, uid-job) → UID 匹配，删除
    Web->>Trk: Upsert(ip, uid-web)
    Trk->>Etcd: PUT ipcache_data/ip = PodInfo{UID: uid-web}
    Note over Trk: TTL 控制器此时才删除 Job 对象
    Job->>Trk: DeleteFunc → DeleteIfOwner(ip, uid-job)
    Trk->>Etcd: GET 得到 uid-web ≠ uid-job → 保留<br/>（Txn 比较 ModRevision 双保险）
```

`cmd/kube-ip-tracker/standard/main_test.go` 中的 `TestPodIPReuse` 完整覆盖了上述时序：终态 Pod 不再被 upsert（即使 Namespace 触发重同步）、迟到的删除不丢失新主人的记录、新主人自己删除时正常释放。`TestEtcdStore_DeleteIfOwner` 则在真实内嵌 etcd 上验证了同样三种情形。

Sources: [helper.go](pkg/api/helper.go#L23-L32)、[main.go](cmd/kube-ip-tracker/standard/main.go#L216-L230)、[etcd.go](pkg/ipcache/etcd.go#L239-L273)、[main_test.go](cmd/kube-ip-tracker/standard/main_test.go#L53-L96)、[etcd_test.go](pkg/ipcache/etcd_test.go#L118-L152)

## ipcache.Store 抽象与四种存储后端

### 接口定义与实现矩阵

`Store` 接口只有六个方法（按 IP 查询、写入、删除、全量列表、清空、关闭），是整个包的组合基础。实现上形成了一个刻意的分层：`LocalIPCache` 是最简的并发 map；`LRUStore` 是可叠加在任意 `Store` 之上的装饰器；`BoltStore` 与 `EtcdStore` 都是持久化后端，且额外实现了 `SyncMetadataStore`（保存同步元数据）。四个实现（含 `Client`）都通过 `var _ Store = &X{}` 和 `var _ api.PodInfoProvider = &X{}` 在编译期断言同时满足这两个接口。

```mermaid
classDiagram
    class Store {
        <<interface>>
        +GetPodInfoByIP(ip) (*PodInfo, bool)
        +Upsert(ip, info) error
        +Delete(ip) error
        +List() ([]*PodInfo, error)
        +Clear() error
        +Close() error
    }
    class SyncMetadataStore {
        <<interface>>
        +GetSyncMetadata() (*SyncMetadata, error)
        +SetSyncMetadata(meta) error
    }
    class LocalIPCache
    class LRUStore {
        -lru *lru.Cache
        -store Store
    }
    class BoltStore {
        -db *bbolt.DB
    }
    class EtcdStore {
        -etcd *embed.Etcd
        -client *clientv3.Client
    }
    class Client {
        -etcdClient *clientv3.Client
        -syncStore SyncMetadataStore
    }
    Store <|.. LocalIPCache
    Store <|.. LRUStore : 装饰任意 Store
    Store <|.. BoltStore
    Store <|.. EtcdStore
    Store <|.. Client : 委托内嵌本地 Store
    SyncMetadataStore <|.. BoltStore
    SyncMetadataStore <|.. EtcdStore
    LRUStore o-- Store
    Client o-- SyncMetadataStore
```

Sources: [ipcache.go](pkg/ipcache/ipcache.go#L23-L48)、[local.go](pkg/ipcache/local.go#L32-L33)、[lru.go](pkg/ipcache/lru.go#L36-L37)、[bbolt.go](pkg/ipcache/bbolt.go#L48-L50)、[etcd.go](pkg/ipcache/etcd.go#L80-L82)、[client.go](pkg/ipcache/client.go#L57-L58)

### 后端横向对比

| 后端 | 存储介质 | 并发控制 | 键编码 | 值编码 | 元数据 | 典型用途 |
| --- | --- | --- | --- | --- | --- | --- |
| `LocalIPCache` | 进程内 `map[netip.Addr]*PodInfo` | `sync.RWMutex` | `netip.Addr`（解析后为键） | 指针直存 | 无 | 单元测试、纯内存 provider |
| `LRUStore` | 内存 LRU + 底层 `Store` | `sync.Mutex`（串行化所有操作） | 透传 IP 字符串 | 透传 | 委托底层 | 热读缓存，size=0 表示不限容量 |
| `BoltStore` | bbolt 文件 | bbolt 单写者事务 | IP 字符串直接作键 | `proto.Marshal(PodInfo)` | `ipcache_meta` bucket（大端编码 3 个 uint64/int64） | agent 本地持久化副本 + 同步元数据 |
| `EtcdStore` | 内嵌 etcd（单成员） | etcd MVCC/事务 | `ipcache_data/<ip>` 前缀键 | `proto.Marshal(PodInfo)` | `ipcache_meta/` 前缀，事务原子写 3 个键 | 中心服务器端状态存储 |

Sources: [local.go](pkg/ipcache/local.go#L26-L94)、[lru.go](pkg/ipcache/lru.go#L30-L130)、[bbolt.go](pkg/ipcache/bbolt.go#L30-L41)、[etcd.go](pkg/ipcache/etcd.go#L39-L56)

### LRUStore：读写穿透的装饰器

`LRUStore` 的语义可以用"写穿透、读穿透"概括：`Upsert`/`Delete` 先操作 LRU 再转发底层 store；`GetPodInfoByIP` 未命中时回源底层并回填 LRU。所有操作都在同一把 `sync.Mutex` 下串行化，保证两层视图一致。两个边界行为值得注意：`List` 永远绕过 LRU 直查底层，且在底层 store 为 nil 时显式返回错误（纯内存 LRU 不支持全量列举）；`Clear` 与 `Close` 则同时作用于两层。`NewLRUStore(store, 0)` 允许构造无容量上限的实例，而测试 `TestLRUStore` 验证了容量为 2 时第三条记录会挤出最早条目、但底层 store 仍完整保留。

Sources: [lru.go](pkg/ipcache/lru.go#L39-L109)、[lru_test.go](pkg/ipcache/lru_test.go#L27-L124)

### BoltStore：单文件持久化与可清空的元数据

`BoltStore` 打开 bbolt 数据库（超时 1 秒，避免与残留进程锁冲突）并确保 `ipcache_data` 与 `ipcache_meta` 两个 bucket 存在。数据操作都是标准的 bbolt View/Update 事务包裹 protobuf 序列化。最有意思的是 `Clear`：它在一个事务里删除并重建**两个** bucket——这意味着清空数据的同时会连带清空同步元数据，下一次 `GetSyncMetadata` 将返回零值 revision，客户端自然走全量同步路径。元数据的编码是手工的大端序定长字节（各 8 字节），三个键分别为 `lastRevision`、`lastClusterID`、`lastMemberID`。

Sources: [bbolt.go](pkg/ipcache/bbolt.go#L53-L75)、[bbolt.go](pkg/ipcache/bbolt.go#L132-L156)、[bbolt.go](pkg/ipcache/bbolt.go#L164-L207)

### EtcdStore：把 etcd 服务器嵌进进程

`EtcdStore` 并非"连接 etcd 的客户端"，而是通过 `go.etcd.io/etcd/server/v3/embed` 在进程内启动一个**单成员 etcd**。其配置有三个鲜明的取舍：`UnsafeNoFsync = true` 放弃 fsync 换取吞吐（可接受，因为数据是可由 Informer 重建的派生态）；禁用 peer 监听 URL（单成员无需 raft 间通信）；同时监听内部 Unix socket 与外部 URL，内部客户端固定走 socket。启动有 60 秒超时与 `Status` 健康检查双重保护。`WithTLS` 选项在配置客户端 TLS 的同时打开 `ClientCertAuth`，即**强制双向认证**——官方部署中的 CA/证书/密钥三件套即为此设计。此外它还提供 `GetServerIdentity`（返回 ClusterID/MemberID），这是客户端判断"服务器换人了"的依据；`DeleteIfOwner` 如前所述用 `ModRevision` 事务实现条件删除。

Sources: [etcd.go](pkg/ipcache/etcd.go#L97-L182)、[etcd.go](pkg/ipcache/etcd.go#L294-L329)、[etcd.go](pkg/ipcache/etcd.go#L364-L385)

## Client：全量同步与增量 Watch 的同步协议

### 同步状态机

`Client` 是协议的核心。`NewClient` 是**阻塞式**构造：先做 5 秒超时的 `Status` 健康检查，随后在后台 goroutine 中执行同步，调用方会一直等待 `readyChan` 关闭（初始同步完成）或 `Err()` 通道收到致命错误。同步状态机如下：

```mermaid
sequenceDiagram
    participant C as Client
    participant Meta as SyncMetadataStore（bbolt）
    participant S as EtcdStore（远端）
    C->>Meta: GetSyncMetadata()
    C->>S: Status() 取 ClusterID/MemberID
    alt revision==0 或 ClusterID/MemberID 变化
        C->>S: Get(ipcache_data/, WithPrefix) 全量拉取
        C->>C: Clear 本地 → 逐条 Upsert
        C->>Meta: SetSyncMetadata(新 revision/ID)
        C->>Meta: 重读元数据
    end
    C->>S: Watch(ipcache_data/, WithRev(meta.Revision+1))
    loop 每次 watch 响应
        alt CompactRevision > 当前 revision
            C-->>C: 返回错误 → 触发 fullSync 重建
        else 正常事件批
            C->>C: processEvents：PUT/DELETE 应用到本地 Store
            C->>Meta: revision 单调递增则持久化
        end
    end
```

三个协议保障值得展开：其一，**可恢复性**——watch 从 `meta.Revision + 1` 起步，重启后无需重新全量拉取（`TestClientRestart` 验证新客户端打开同一 bbolt 文件即可立即读到历史数据）；其二，**身份感知**——远端 ClusterID/MemberID 与本地元数据不符时强制全量同步并清空本地（`TestFullSyncOnServerRestart` 验证切换到空服务器后本地数据被收敛为空），这对 tracker 以 Deployment 运行、Pod 重建后 etcd 数据目录随之丢失的场景至关重要；其三，**压缩感知**——服务器 etcd 压缩掉客户端所需的 revision 时，watch 响应携带 `CompactRevision`，客户端返回错误进入重试并自动降级为全量同步。

Sources: [client.go](pkg/ipcache/client.go#L60-L110)、[client.go](pkg/ipcache/client.go#L180-L233)、[client.go](pkg/ipcache/client.go#L236-L274)、[integration_test.go](pkg/ipcache/integration_test.go#L373-L427)、[integration_test.go](pkg/ipcache/integration_test.go#L429-L486)

### 重试策略与本地变更回调

重试采用指数退避：初始 1 秒、按 2 的幂增长、封顶 30 秒，连续失败 10 次后放弃并将最终错误推入 `Err()` 通道。一个细节是 `wasSuccessful` 标志——如果连接曾经建立过（哪怕 watch 中途失败），重试计数会归零，避免长连接偶发抖动耗尽重试预算。`processEvents` 中还埋着一个面向数据面的钩子：当某条 PUT/DELETE 涉及**本节点**的 Pod（`podInfo.Node.Name == c.nodeName`）时调用 `syncCallback`。该回调默认是 no-op，可通过 `SetSyncCallback` 注入（例如需要重建 nftables 集合的评估器），当前仓库内的两个二进制均未注入，属于为插件预留的扩展点。

| 参数 | 值 | 出处 |
| --- | --- | --- |
| 最大连续重试 | 10 次 | `maxRetries` |
| 初始退避 | 1 秒 | `initialBackoff` |
| 退避上限 | 30 秒 | `maxBackoff` |
| etcd 拨号/健康检查超时 | 5 秒 | `NewClient` |
| 服务器操作超时（etcd.go） | 单次操作 5s、List 300s、启动 60s | `timeoutOperation/timeoutList/timeoutStartup` |

Sources: [client.go](pkg/ipcache/client.go#L36-L40)、[client.go](pkg/ipcache/client.go#L119-L165)、[client.go](pkg/ipcache/client.go#L112-L115)、[client.go](pkg/ipcache/client.go#L277-L323)、[etcd.go](pkg/ipcache/etcd.go#L39-L48)

## Agent 侧组装：iptracker 变体的存储栈

iptracker 变体的组装代码是理解各后端协作的最佳样本，它把前文所有组件串成一条链：`BoltStore`（持久化到 `os.TempDir()/ipcache.bolt`）→ `LRUStore(256)` → `Client`（`store` 传 LRU 栈、`syncStore` 传同一个 BoltStore 实例、`nodeName` 传本机节点名）。随后 `ipcacheClient` 直接被赋给 `api.PodInfoProvider` 接口变量；若 NRI 未被禁用且初始化成功，再包一层 `FallbackPodInfoProvider(ipcacheClient, nriIPResolver)`。最后评估器流水线只挂 `IPTrackerNetworkPolicy`（以及在 `-v=4` 下启用的日志评估器），不再装配标准 NetworkPolicy 评估器。连接参数 `--ip-tracker-address` 为必填，缺省时进程直接退出；可选的 `--ip-tracker-{ca,cert,key}-file` 三件套构造双向 TLS 客户端配置。

```mermaid
flowchart LR
    subgraph AgentStartup["cmd/kube-network-policies/iptracker/main.go run()"]
        A["BoltStore<br/>os.TempDir()/ipcache.bolt"] --> B["LRUStore(256)"]
        B --> C["ipcache.NewClient(<br/>address, tlsConfig, LRU, bolt, nodeName)"]
        C -->|"阻塞至初始同步"| D["podInfoProvider = ipcacheClient"]
        D -->|"若启用 NRI"| E["FallbackPodInfoProvider<br/>(cache, nri)"]
        E --> F["PolicyEngine +<br/>IPTrackerNetworkPolicy"]
        F --> DP["数据面 NFQUEUE 控制器"]
    end
```

`FallbackPodInfoProvider` 的仲裁规则与 IP 复用竞态一脉相承：本地 NRI provider 在 Pod Sandbox 创建那一刻就知道本节点 IP 的归属（快于信息到达 ipcache），因此本地结果优先；但若 ipcache 中的记录 UID 与本地一致，则采用 ipcache 的记录——它包含容器端口等更丰富的字段。本节点之外的 IP 则只能来自 ipcache。

Sources: [main.go](cmd/kube-network-policies/iptracker/main.go#L113-L121)、[main.go](cmd/kube-network-policies/iptracker/main.go#L152-L156)、[main.go](cmd/kube-network-policies/iptracker/main.go#L165-L193)、[main.go](cmd/kube-network-policies/iptracker/main.go#L198-L210)、[fallback_provider.go](pkg/podinfo/fallback_provider.go#L10-L48)

NRI 集成与多级解析回退的完整语义属于 Pod 信息子系统的主题，详见 [Pod 信息提供者：Informer、本地解析器与多级 IP 解析回退机制](17-pod-xin-xi-ti-gong-zhe-informer-ben-di-jie-xi-qi-yu-duo-ji-ip-jie-xi-hui-tui-ji-zhi) 与 [NRI 运行时集成：从容器运行时直接获取 Pod IP 以消除竞态条件](18-nri-yun-xing-shi-ji-cheng-cong-rong-qi-yun-xing-shi-zhi-jie-huo-qu-pod-ip-yi-xiao-chu-jing-tai-tiao-jian)。

## 策略作用域与跨集群隔离

ipcache 让每节点代理"看见"了远超本节点的 IP 世界，但 `IPTrackerNetworkPolicy` 用两道闸门把**执行**范围收窄回本地：只有 `pod.Node.Name == s.nodeName` 的记录才会被匹配 NetworkPolicy（注释明确指出，跨节点强制会造成难以调试、扩大 agent 缺陷的爆炸半径）；只有 `pod.ClusterId == s.clusterID`（或为空）的记录才会被执行——`cluster_id` 由 tracker 用其集群 `kube-system` UID 打戳，agent 用自己集群的同名 UID 比对。两道闸门共同实现"**全局可见、本地执行**"的跨集群模型：不同集群的 agent 可以共享同一 tracker 或互相同步，IP 重叠也不会导致误执行。另一个容易忽略的细节是 `ManagedIPs` 固定返回 `(nil, true, nil)`——`divertAll=true` 告知数据面放弃"按需 IP 集合捕获"优化、把全部新建连接送入 NFQUEUE，因为该评估器无法静态枚举受管 IP 集合。

Sources: [iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L108-L139)、[iptracker_networkpolicy.go](plugins/iptracker/iptracker_networkpolicy.go#L72-L75)、[main.go](cmd/kube-ip-tracker/standard/main.go#L163-L168)

评估器契约与 Verdict 语义的完整讨论见 [PolicyEvaluator 接口与 Verdict 语义：accept、deny、next 的插件契约](8-policyevaluator-jie-kou-yu-verdict-yu-yi-accept-deny-next-de-cha-jian-qi-yue)，`divertAll` 与 nftables 集合优化的关系见 [nftables 规则同步与 IP 集合优化：ManagedIPs 按需捕获流量的性能设计](12-nftables-gui-ze-tong-bu-yu-ip-ji-he-you-hua-managedips-an-xu-bu-huo-liu-liang-de-xing-neng-she-ji)。基于该评估器的自定义插件范式见 [编写自定义策略插件：基于 IPTrackerNetworkPolicy 的扩展范式](22-bian-xie-zi-ding-yi-ce-lue-cha-ji-yu-iptrackernetworkpolicy-de-kuo-zhan-fan-shi)。

## 部署拓扑与构建产物

`install-iptracker.yaml` 描绘了官方参考拓扑。tracker 以 **Deployment（2 副本）+ hostNetwork + headless Service（`kube-ip-tracker:10999`，clusterIP: None）** 部署——headless Service 意味着客户端拿到的是各 tracker Pod 的地址而非虚拟 IP，结合前述 ClusterID/MemberID 身份检查，客户端可以容忍 tracker 在副本间漂移或重启（内嵌 etcd 数据目录随 Pod 重建而清空后，客户端会自动全量重建）。tracker 的 RBAC 仅需对 nodes/pods/namespaces 的 get/list/watch。Agent DaemonSet 的关键参数包括 `--hostname-override=$(MY_NODE_NAME)`（供 Client 与评估器做节点作用域比对）、`--nfqueue-id=198`、`--ip-tracker-address=kube-ip-tracker.kube-system.svc.cluster.local:10999`，并挂载 `/var/run/nri` 与 `/var/run/netns` 两个宿主机路径。

Sources: [install-iptracker.yaml](install-iptracker.yaml#L1-L50)、[install-iptracker.yaml](install-iptracker.yaml#L51-L86)、[install-iptracker.yaml](install-iptracker.yaml#L127-L190)

构建侧，仓库为该子系统维护了独立的构建与镜像目标：`make build-iptracker` / `build-kube-ip-tracker-standard` 分别产出 agent 与 tracker 二进制；tracker 镜像通过专用的 `Dockerfile.iptracker`（`TARGET_BUILD` 参数选择构建目标，distroless 静态底座，入口固定 `/bin/kube-ip-tracker`）打包为 `kube-ip-tracker` 镜像。依赖上，`go.mod` 中同时引入 `go.etcd.io/etcd/{api,client,server}/v3`（v3.7.4）与 `go.etcd.io/bbolt`（v1.5.0），这解释了"客户端与服务器共享 etcd 协议栈"的体积代价。

Sources: [Makefile](Makefile#L31-L37)、[Makefile](Makefile#L77-L87)、[Dockerfile.iptracker](Dockerfile.iptracker#L17-L26)、[go.mod](go.mod#L15-L18)

四种二进制变体整体的组装差异与选型建议详见 [多套二进制变体：standard、npa-v1alpha2、npa-v1beta1、iptracker 的组装差异](20-duo-tao-er-jin-zhi-bian-ti-standard-npa-v1alpha2-npa-v1beta1-iptracker-de-zu-zhuang-chai-yi)。

## 测试对架构语义的覆盖

`pkg/ipcache` 的测试矩阵几乎逐条对应上文每个架构决策，是高级读者验证理解的最好材料：

| 测试 | 验证的架构语义 |
| --- | --- |
| `TestServerClientIntegration`（含 TLS 子测试） | 全量同步、增量 upsert/update/delete 传播、自签 CA 双向 TLS |
| `TestClientRestart` | bbolt 元数据使新客户端免全量、立即读取历史 |
| `TestFullSyncOnServerRestart` | ClusterID/MemberID 变化触发清空重建（服务器漂移安全） |
| `TestStress` | 5 客户端 × 4000 记录（含 IPv6）并发读写无竞态 |
| `TestServerProxyClientIntegration` | Server ← CacheProxy(EtcdStore+Client) ← Client 的链式拓扑 |
| `TestScalability` | 1000 万记录 @1024 QPS 的传播延迟/内存/磁盘测量（非 short 模式） |
| `TestEtcdStore_DeleteIfOwner` | 未知 IP no-op、所有者删除、迟到删除保留新主人 |
| `TestPodIPReuse`（tracker 侧） | 终态 Pod 不回写、Job TTL 迟到删除不误伤 |

Sources: [integration_test.go](pkg/ipcache/integration_test.go#L243-L371)、[integration_test.go](pkg/ipcache/integration_test.go#L488-L566)、[integration_test.go](pkg/ipcache/integration_test.go#L664-L748)、[integration_test.go](pkg/ipcache/integration_test.go#L765-L916)、[etcd_test.go](pkg/ipcache/etcd_test.go#L118-L152)、[main_test.go](cmd/kube-ip-tracker/standard/main_test.go#L53-L96)

基于 KIND 集群的端到端验证（`tests/e2e_iptracker.bats`）则以黑盒方式覆盖了用户可见行为：default-deny 下的 liveness/readiness 探针不被拦截（对应 issue #150）、`namespaceSelector` 允许跨命名空间流量、IPv6 ICMP 在策略下的放行与拒绝等。端到端套件的运行方法与故障排查见 [BATS 端到端集成测试：基于 KIND 的三套 e2e 测试套件与故障排查技巧](26-bats-duan-dao-duan-ji-cheng-ce-shi-ji-yu-kind-de-san-tao-e2e-ce-shi-tao-jian-yu-gu-zhang-pai-cha-ji-qiao)。

Sources: [e2e_iptracker.bats](tests/e2e_iptracker.bats#L8-L22)、[e2e_iptracker.bats](tests/e2e_iptracker.bats#L44-L134)

## 小结与延伸阅读

kube-ip-tracker/ipcache 子系统的设计可以浓缩为三个关键词：**派生态可重建**（UnsafeNoFsync、随 Pod 丢失的 etcd 目录都不影响正确性，因为客户端具备身份感知的全量重建能力）、**所有权显式化**（UID + ModRevision 的事务删除把 IP 复用竞态收敛为确定性行为）、**可见与执行的分离**（ipcache 全局可见，评估器以 node + cluster 双闸门把执行收窄回本地）。若要继续深入，建议按以下顺序阅读：数据包从 NFQUEUE 进入评估引擎的路径见 [数据面架构总览：nftables NFQUEUE 与仅处理新建连接的设计哲学](5-shu-ju-mian-jia-gou-zong-lan-nftables-nfqueue-yu-jin-chu-li-xin-jian-lian-jie-de-she-ji-zhe-xue)；归因数据如何被策略匹配消费见 [标准 NetworkPolicy 评估器实现：标签选择器与 Peer 匹配逻辑](10-biao-zhun-networkpolicy-ping-gu-qi-shi-xian-biao-qian-xuan-ze-qi-yu-peer-pi-pei-luo-ji)。