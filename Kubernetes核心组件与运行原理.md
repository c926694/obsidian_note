# Kubernetes 核心组件与运行原理

> 面向后端开发与面试学习。以常规 Linux Kubernetes 集群、containerd 容器运行时为例；具体实现随版本和网络、存储插件而异。

## 1. Kubernetes 是什么

Kubernetes（K8s）是容器编排平台。Docker 或 containerd 解决容器运行问题，Kubernetes 解决跨机器部署、调度、服务发现、扩缩容、滚动更新和故障恢复问题。

核心思想是声明式管理：用户描述期望状态，控制器持续观察实际状态并进行协调（Reconcile），最终使两者趋于一致。它不是一次性执行脚本，也不保证所有变化瞬间完成。

## 2. 整体架构

```mermaid
flowchart TD
    U[kubectl / 客户端] --> A
    subgraph CP[Control Plane 控制平面]
        A[kube-apiserver]
        E[(etcd)]
        S[kube-scheduler]
        C[kube-controller-manager]
        A <--> E
        S <--> A
        C <--> A
    end
    subgraph N1[Worker Node A]
        K1[kubelet] --> R1[containerd]
        R1 --> P1[Pod]
        X1[kube-proxy]
        F1[CNI 网络插件]
    end
    subgraph N2[Worker Node B]
        K2[kubelet] --> R2[containerd]
        R2 --> P2[Pod]
        X2[kube-proxy]
        F2[CNI 网络插件]
    end
    K1 <--> A
    K2 <--> A
    X1 --> A
    X2 --> A
    P1 <-->|Pod 网络| P2
```

控制平面负责决策和状态管理，工作节点负责执行。控制平面节点也可以运行工作负载，是否允许取决于污点等配置。

| 组件 | 职责 |
| --- | --- |
| kube-apiserver | 集群 API 统一入口 |
| etcd | 持久化集群资源状态 |
| kube-scheduler | 为未调度 Pod 选择节点 |
| kube-controller-manager | 运行各种资源控制器 |
| cloud-controller-manager | 对接云基础设施，可选 |
| kubelet | 管理当前节点上的 Pod |
| kube-proxy | 实现 Service 网络转发，可被其他实现替代 |
| Container Runtime | 运行容器 |
| CNI / CSI / CoreDNS | 网络、存储、DNS 等能力 |

## 3. kube-apiserver

API Server 是控制平面统一入口。kubectl、调度器、控制器、kubelet 等通过 Kubernetes API 读取和修改资源，而不是直接访问 etcd。

### 3.1 请求处理流程

```mermaid
flowchart TD
    A[客户端请求] --> B[认证 Authentication]
    B --> C[鉴权 Authorization]
    C --> D[准入控制 Admission]
    D --> E[校验与持久化]
    E --> F[(etcd)]
    E --> G[返回响应]
```

- 认证：判断请求者身份，例如客户端证书、ServiceAccount Token。
- 鉴权：判断是否有操作权限，常见实现为 RBAC。
- 准入：对适用的写请求执行变更或校验，例如资源配额、准入 Webhook。
- 持久化：经过 API 处理后将资源保存到 etcd。

例如 `kubectl apply -f deployment.yaml` 成功，只代表声明被 API 接受，不代表应用已经运行成功。可使用 `kubectl rollout status deployment/go-api` 等待部署结果。

### 3.2 List、Watch 与 Informer

如果控制器持续轮询 API Server，会造成大量无意义请求。Kubernetes 提供 List 和 Watch：先获取资源集合，再监听后续变化。

Go 的 client-go Informer 通常使用 Reflector 执行 List/Watch，将变化写入 DeltaFIFO，再更新本地缓存并通知事件处理器。控制器通常将资源 key 放入 workqueue，由 worker 读取最新状态并协调。

```mermaid
flowchart LR
    A[API Server] -->|List / Watch| B[Reflector]
    B --> C[DeltaFIFO]
    C --> D[Informer 本地缓存]
    D --> E[事件处理器]
    E --> F[Workqueue]
    F --> G[Controller Worker]
    G -->|读取或更新资源| A
```

Watch 不是永久可靠的消息队列。断线或历史版本过期后可能需要重新 List。控制器应当基于当前状态进行幂等协调，而不是依赖每个事件恰好执行一次。

### 3.3 资源版本与并发控制

`metadata.resourceVersion` 是资源版本标识，用于 Watch 和乐观并发控制。携带旧版本执行更新可能收到 HTTP 409 Conflict，需要重新读取并重试。不要将它当成可任意计算的业务版本号。

## 4. etcd

etcd 是基于 Raft 的分布式一致性 KV 存储。Kubernetes 使用它保存 Pod、Deployment、Service、Secret、Node 等 API 资源。

它不会保存 MySQL 业务数据、容器镜像或者应用日志。持久卷中的业务文件也不由 etcd 保存。

### 4.1 Raft 与高可用

etcd 集群通过 Leader 和多数派确认复制日志。常见三成员集群需要至少两个成员可用，五成员需要至少三个。

| 成员数 | 多数派 | 可容忍故障数 |
| --- | --- | --- |
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |

失去多数派会导致无法正常提交写入，控制平面无法正常推进状态变更。已经运行的容器不一定立即停止，但调度、扩容和故障恢复等会受影响。

### 4.2 运维要点

- 定期进行 etcd 快照备份并验证恢复流程。
- 磁盘延迟会影响控制平面响应速度。
- Secret 默认的 base64 编码不是加密；应配置访问控制与静态加密等措施。

## 5. kube-scheduler

Scheduler 只负责选择节点，不负责启动容器。

### 5.1 调度过程

```mermaid
flowchart TD
    A[未绑定节点的 Pod] --> B[调度队列]
    B --> C[Filter 过滤不可用节点]
    C --> D[Score 对候选节点评分]
    D --> E[选择合适节点]
    E --> F[Bind 写入绑定结果]
    F --> G[kubelet 执行]
```

Filter 检查资源请求、节点选择器、亲和性、污点容忍、存储拓扑等约束。Score 根据调度策略对可行节点打分。绑定完成后，Pod 的 `spec.nodeName` 指向选定节点。

实际调度框架还包含 PreFilter、Reserve、Permit、PreBind 等扩展点；此处为核心流程简化。

### 5.2 requests 与 limits

```yaml
resources:
  requests:
    cpu: 200m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi
```

- requests：调度器进行资源容量计算的重要依据，并影响运行时资源分配。
- limits：运行时资源限制。CPU 超限通常产生节流；内存超限可能触发 OOMKill。
- `1000m` CPU 表示一个 CPU 核的计算量。

调度器通常依据节点可分配资源（Allocatable）和已分配 requests，而不是简单读取实时 CPU 使用率选择空闲机器。

### 5.3 调度约束

| 机制 | 作用 |
| --- | --- |
| nodeSelector | 按节点标签进行匹配 |
| Node Affinity | 更灵活的节点匹配 |
| Pod Affinity | 倾向与某些 Pod 放在一起 |
| Pod Anti-Affinity | 避免与某些 Pod 放在一起 |
| Taint / Toleration | 节点排斥不满足容忍条件的 Pod |
| Topology Spread Constraints | 尽量将副本分散在节点、可用区等拓扑域 |
| Priority / Preemption | 优先级与必要时抢占低优先级 Pod |

Toleration 仅表示允许调度到有相应污点的节点，并不保证一定调度过去。

## 6. kube-controller-manager

Controller Manager 是多个内置控制器的运行宿主。控制器采用协调循环，而不是执行一次就结束。

```mermaid
flowchart TD
    A[读取期望状态 spec] --> C[比较状态]
    B[观察当前资源状态] --> C
    C --> D{是否需要调整}
    D -->|是| E[创建 / 更新 / 删除资源]
    E --> B
    D -->|否| F[等待后续事件或重新协调]
    F --> B
```

### 6.1 Deployment 与 ReplicaSet Controller

Deployment Controller 管理 ReplicaSet，实现版本变更和滚动更新。ReplicaSet Controller 维护 Pod 副本数量。

```mermaid
flowchart TD
    D[Deployment replicas=3] --> R[ReplicaSet replicas=3]
    R --> P1[Pod 1]
    R --> P2[Pod 2]
    R --> P3[Pod 3]
```

如果一个 Pod 被删除，ReplicaSet 会创建新的 Pod。若只是容器进程退出，通常先由 kubelet 根据 restartPolicy 重启容器，不一定创建新 Pod。

### 6.2 其他控制器

| 控制器 | 职责 |
| --- | --- |
| Node Controller | 监测节点健康，处理失联节点 |
| StatefulSet Controller | 管理稳定身份、顺序及存储关联 |
| DaemonSet Controller | 为符合条件的节点维护 Pod |
| Job Controller | 确保批处理任务完成 |
| CronJob Controller | 按计划创建 Job |
| EndpointSlice Controller | 维护 Service 后端端点 |
| HPA Controller | 根据指标修改工作负载副本数 |
| Garbage Collector | 根据 ownerReferences 等关系回收资源 |

### 6.3 滚动更新

Deployment 新版本产生新的 ReplicaSet，并逐步扩容新版本、缩容旧版本。`maxSurge` 控制额外副本数，`maxUnavailable` 控制允许不可用的副本数。Readiness Probe 决定新实例何时适合接收流量。

回滚可以恢复先前的 Pod 模板版本，但不会自动回滚数据库迁移等外部副作用。

## 7. cloud-controller-manager

可选控制平面组件，负责调用云厂商 API，实现节点信息同步、云路由以及 LoadBalancer 类型 Service 对应的云负载均衡器等功能。裸机集群通常使用其他方案，例如 MetalLB；并非创建 LoadBalancer Service 就必然获得公网 IP。

## 8. kubelet

kubelet 是节点上的管理代理，负责让分配到本节点的 Pod 按声明运行，并向 API Server 上报状态。

### 8.1 Pod 启动

kubelet 获取 PodSpec，处理配置和卷挂载，调用 CRI 创建 Pod sandbox，拉取镜像，启动 init container 和普通容器，并持续执行健康检查。网络通常由容器运行时调用 CNI 插件配置。

```mermaid
flowchart TD
    A[API Server 中已绑定的 Pod] --> B[kubelet]
    B --> C[准备配置与存储卷]
    C --> D[CRI RunPodSandbox]
    D --> E[CNI 配置 Pod 网络]
    E --> F[拉取镜像并启动容器]
    F --> G[健康检查与状态上报]
```

图中为概念顺序，实际内部操作存在并行和重试。

### 8.2 三种探针

| 探针 | 用途 | 失败结果 |
| --- | --- | --- |
| startupProbe | 判断应用是否完成启动 | 达到失败阈值后重启容器 |
| livenessProbe | 判断应用是否需要重启 | 达到失败阈值后重启容器 |
| readinessProbe | 判断应用是否能接收流量 | 标记为未就绪，通常不再接收 Service 新流量 |

readiness 失败不会直接重启容器；不应把短暂的数据库故障简单作为 liveness 失败条件，否则可能造成大规模重启。

### 8.3 节点状态与故障

kubelet 定期更新 Node 状态与 Lease 心跳。控制平面通过这些信息判断节点是否失联。节点长期不可用时，控制器根据污点、容忍时间和驱逐策略处理 Pod，工作负载控制器再创建替代副本。

kubelet 同时处理节点资源压力、容器重启等本地问题。控制平面短暂失联时，已有容器通常仍可运行，但不能保证新的集群管理操作正常完成。

## 9. Container Runtime 与 CRI

CRI（Container Runtime Interface）是 kubelet 调用容器运行时的标准 gRPC 接口。

```mermaid
flowchart TD
    K[kubelet] -->|CRI / gRPC| C[containerd CRI 实现]
    C --> S[containerd shim]
    S --> R[runc 或其他 OCI runtime]
    R --> P[容器进程]
```

containerd 管理镜像、快照和容器生命周期；runc 等 OCI runtime 利用 Linux namespace、cgroup 等机制创建隔离进程；shim 等组件承担进程生命周期管理。Docker Engine 不再是 Kubernetes 内置直接支持的运行时，但 Docker 构建的 OCI 兼容镜像仍可使用，亦可借助 cri-dockerd 接入 Docker Engine。

### 9.1 Pod 为什么不是 Container

Pod 是 Kubernetes 最小调度单位。一个 Pod 可以包含一个或多个容器。通常这些容器共享网络命名空间、IP 和端口空间，可通过 localhost 访问彼此，并可通过卷共享文件。PID 命名空间默认并不共享，可按需配置。

Pod sandbox 用于维持 Pod 级隔离环境；常见 Linux 实现使用 pause 容器维持网络命名空间。

## 10. kube-proxy 与 Service

Pod IP 在重建后可能改变，因此不能把固定 Pod IP 当成稳定服务入口。Service 提供稳定的访问方式。

```mermaid
flowchart TD
    C[调用方 Pod] --> S[Service ClusterIP]
    S -->|节点网络转发规则| P1[Go API Pod 1]
    S --> P2[Go API Pod 2]
    S --> P3[Go API Pod 3]
```

Service 通常通过 label selector 选择后端。EndpointSlice 记录后端地址、端口和就绪状态等信息。kube-proxy 监听 Service 与 EndpointSlice，并配置节点网络转发规则。

kube-proxy 并非必须作为用户态代理逐个转发请求。Linux 常见实现包括 iptables、nftables，以及部分版本中的 IPVS；具体支持状态与版本有关。Cilium 等网络方案也可以实现 kube-proxy replacement。

### 10.1 Service 类型

| 类型 | 作用 |
| --- | --- |
| ClusterIP | 集群内部稳定访问地址，默认类型 |
| NodePort | 通过节点端口暴露服务 |
| LoadBalancer | 请求外部负载均衡实现提供入口 |
| ExternalName | 通过 DNS CNAME 指向外部名称 |
| Headless（clusterIP: None） | 不分配 ClusterIP，DNS 可返回后端地址 |

Headless 是 Service 的配置方式，不是独立的 `type` 枚举。

### 10.2 为什么不是每个请求都重新负载均衡

Service 常在四层建立连接时选择后端。HTTP Keep-Alive、HTTP/2、gRPC 等复用连接的场景可能导致多个请求持续落在同一 Pod。若希望按应用层请求分流，需要合适的七层代理或客户端负载均衡。

## 11. CNI：容器网络

CNI 是容器网络插件接口规范，不是某一种网络产品。常见实现包括 Flannel、Calico 和 Cilium。

Kubernetes 网络模型通常要求 Pod 获得独立 IP，并支持 Pod 之间直接通信（允许网络策略施加限制）。不同节点的 Pod 需要插件建立可达性。

```mermaid
flowchart LR
    subgraph A[Node A]
        P1[Pod A] --> V1[veth / 节点网络]
    end
    subgraph B[Node B]
        V2[节点网络 / veth] --> P2[Pod B]
    end
    V1 <-->|隧道或直接路由| V2
```

- Flannel：常用于较简单的 Pod 网络，典型后端包括 VXLAN。
- Calico：支持路由和网络策略等能力。
- Cilium：利用 eBPF 实现网络、策略、可观测性及可选 Service 转发替代。

NetworkPolicy 是 Kubernetes API 资源，必须由支持该能力的网络插件执行才有效。CNI 与 kube-proxy 职责不同：前者主要提供 Pod 网络，后者主要实现 Service 转发；具体插件可能同时承担两者。

## 12. CoreDNS：服务发现

CoreDNS 为集群内部提供 DNS 服务。默认 DNS 域通常为 `cluster.local`，可以修改。

例如 default 命名空间下的 go-api Service：

```text
go-api
go-api.default
go-api.default.svc.cluster.local
```

普通 ClusterIP Service 的 DNS 通常返回虚拟 IP；Headless Service 可以返回后端地址。DNS 解析仅负责发现访问目标，实际转发由网络数据平面完成。

## 13. Ingress 与 Gateway API

Ingress 是 HTTP/HTTPS 路由规则资源；Ingress Controller 才是执行路由的程序，例如 Traefik 或 HAProxy 等。仅创建 Ingress 对象不会自动产生代理能力。

```mermaid
flowchart LR
    U[互联网用户] --> L[外部入口]
    L --> I[Ingress Controller]
    I -->|/api| S1[Go API Service]
    I -->|/web| S2[Frontend Service]
    S1 --> P1[Go API Pods]
    S2 --> P2[Frontend Pods]
```

Gateway API 是另一套更具表达能力的流量管理 API，包含 GatewayClass、Gateway、HTTPRoute 等资源，同样需要相应控制器。

## 14. CSI：容器持久化存储

CSI（Container Storage Interface）用于接入存储系统。常见概念：

| 资源 | 作用 |
| --- | --- |
| PV | 集群中的持久卷资源 |
| PVC | 应用对持久存储的申请 |
| StorageClass | 存储类型及动态供给配置 |
| VolumeSnapshot | 快照资源，需要相应组件和驱动支持 |

```mermaid
flowchart TD
    P[Pod] --> C[PVC]
    C --> V[PV]
    C -.动态供给.-> S[StorageClass]
    S --> D[CSI Driver]
    D --> B[(实际存储系统)]
    V --> B
```

Pod 删除不必然导致 PVC 或实际数据删除。数据生命周期由工作负载策略、PVC 删除行为、PV reclaimPolicy 和存储驱动共同决定。单节点本地卷并不等于跨节点高可用存储。

## 15. Metrics Server、HPA 与监控

Metrics Server 通常提供节点和 Pod 的 CPU、内存资源指标，供 `kubectl top` 和基于资源指标的 HPA 使用，不是长期时序监控系统。

HPA 控制器根据指标计算目标副本数并更新工作负载的 scale 子资源。简化计算：

```text
desiredReplicas = ceil(currentReplicas × currentMetric / desiredMetric)
```

例如当前 3 个副本，平均 CPU 利用率 80%，目标 50%，简化计算为 5 个副本。实际还会考虑容忍范围、缺失指标、扩缩容策略和稳定窗口。CPU 利用率通常以 requests 为基准。

Prometheus + Grafana 更适合历史指标、告警与可视化；若使用自定义指标驱动 HPA，需要对应 metrics API 适配器等机制。

## 16. 从提交 Deployment 到访问服务

```mermaid
sequenceDiagram
    participant U as kubectl
    participant A as API Server
    participant E as etcd
    participant C as Controllers
    participant S as Scheduler
    participant K as kubelet
    participant R as containerd
    U->>A: 提交 Deployment
    A->>E: 持久化资源
    A-->>U: 返回创建结果
    A-->>C: Watch 资源变化
    C->>A: 创建 ReplicaSet 与 Pod
    A->>E: 持久化 Pod
    A-->>S: 发现未调度 Pod
    S->>A: 绑定 Node
    A->>E: 保存绑定结果
    A-->>K: 发现本节点 Pod
    K->>R: 创建 sandbox 与容器
    R-->>K: 返回运行状态
    K->>A: 更新 Pod 状态
    A-->>C: 更新相关状态
```

后续 EndpointSlice Controller 根据 Service 和 Pod 信息维护后端端点，kube-proxy 或替代实现更新转发规则。Pod 就绪后通常即可接收 Service 流量。以上时序为逻辑示意，不表示所有组件同步串行调用。

## 17. Go 后端部署示例

以下假设已经存在一个能够监听 8080、提供 `/healthz` 和 `/readyz` 的 Go 镜像；`example/go-api:v1` 是占位镜像，需要替换。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: go-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: go-api
  template:
    metadata:
      labels:
        app: go-api
    spec:
      containers:
        - name: go-api
          image: example/go-api:v1
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
          readinessProbe:
            httpGet:
              path: /readyz
              port: 8080
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: go-api
spec:
  selector:
    app: go-api
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

```bash
kubectl apply -f go-api.yaml
kubectl get deployment,replicaset,pod,service
kubectl get pods -o wide
kubectl rollout status deployment/go-api
kubectl port-forward service/go-api 8080:80
```

使用 `http://localhost:8080` 测试；port-forward 用于临时访问，不是生产流量入口。

## 18. 故障场景与恢复机制

| 故障 | 主要处理组件 | 结果 |
| --- | --- | --- |
| 容器进程崩溃 | kubelet、运行时 | 按重启策略重启容器 |
| readiness 失败 | kubelet、端点与网络控制组件 | 通常停止向该 Pod 分配新 Service 流量 |
| Deployment 的 Pod 被删除 | ReplicaSet Controller | 创建替代 Pod |
| 工作节点长期失联 | Node Controller、工作负载控制器、Scheduler | 在符合条件时重建并重新调度 Pod |
| CPU 指标升高 | HPA | 按策略增加副本，需要配置 HPA |
| API Server 不可用 | 控制平面高可用机制 | 已有业务可能继续运行，但管理能力受影响 |
| etcd 失去多数派 | etcd 运维恢复 | 控制平面状态操作受影响 |

Kubernetes 的自愈不代表业务数据一定不会丢失。数据库持久化、数据复制、备份、幂等和故障恢复仍需应用及基础设施共同保证。

## 19. 常用排查命令

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl get endpointslices -l kubernetes.io/service-name=go-api
kubectl get pvc,pv
kubectl top pods
kubectl rollout history deployment/go-api
```

| 状态 | 排查方向 |
| --- | --- |
| Pending | 调度失败、资源不足、污点、PVC 或其他启动前约束 |
| ContainerCreating | 镜像、网络、卷挂载、运行时 |
| ImagePullBackOff | 镜像地址、认证、网络 |
| CrashLoopBackOff | 应用崩溃、启动参数、探针、配置 |
| OOMKilled | 内存限制与应用内存占用 |
| Running 但未 Ready | Readiness Probe、应用依赖 |
| Service 无法访问 | selector、EndpointSlice、端口、DNS、网络策略 |

建议先查看 `describe` 与 Events，再结合日志定位问题。`kubectl top` 需要可用的资源指标 API。

## 20. 面试常见问题

**Q1：Scheduler 和 kubelet 有什么区别？**

Scheduler 决定 Pod 在哪个节点运行；kubelet 负责在指定节点上创建、维护 Pod 并上报状态。

**Q2：为什么所有控制组件通过 API Server 操作资源？**

集中处理认证、鉴权、准入、资源校验、并发控制和持久化，提供统一的一致性访问边界。

**Q3：Controller Manager 和 Scheduler 有什么区别？**

Controller Manager 维护资源期望状态，例如创建缺失 Pod；Scheduler 为未绑定的 Pod 选择节点。

**Q4：Pod 和容器有什么区别？**

Pod 是调度单位和共享环境，容器是实际运行应用进程的隔离单元。一个 Pod 可以包含多个协作容器。

**Q5：为什么需要 Service？**

Pod 生命周期短且 IP 可能变化。Service 提供稳定入口，并通过 EndpointSlice 等机制追踪后端。

**Q6：kube-proxy 和 CNI 有什么区别？**

kube-proxy 实现 Service 转发；CNI 主要负责 Pod 网络。某些网络实现可以同时承担这两种职责。

**Q7：K8s 如何实现自愈？**

kubelet 进行容器级恢复，工作负载控制器维护 Pod 数量，节点控制器处理节点故障，Scheduler 调度替代 Pod。

**Q8：为什么 Watch 之后还需要 Reconcile？**

事件可能重复、合并，断线后也可能重新同步。协调逻辑基于实际状态与期望状态的差异，可以幂等地处理这些变化。

**Q9：Deployment 与 StatefulSet 有何区别？**

Deployment 适用于副本通常可以互换的应用；StatefulSet 提供稳定网络身份、存储关联与顺序管理能力，但不自动保证数据库数据复制一致性。

**Q10：为什么控制平面挂掉后业务可能仍在运行？**

已经启动的容器由节点运行时管理，已有网络规则可能仍然生效。控制平面负责管理和调整状态，而不是每次业务请求的数据路径。

**Q11：K3s 和 K8s 的核心机制一样吗？**

K3s 是 Kubernetes 发行版，保留核心 API 和调度、控制、节点管理机制，通过打包和默认组件降低部署复杂度。单 Server 默认通常使用 SQLite，也支持其他数据存储及高可用配置。

## 21. 推荐学习顺序

1. 容器、镜像、namespace、cgroup。
2. Pod、Deployment、ReplicaSet、Service。
3. API Server、etcd、Scheduler、Controller Manager、kubelet。
4. CNI、CoreDNS、kube-proxy、Ingress。
5. PVC、PV、StatefulSet、CSI。
6. 探针、资源限制、HPA、滚动更新、故障排查。
7. client-go、Informer、Workqueue、CRD、Operator。

## 22. 官方参考资料

- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Scheduler](https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/)
- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [client-go](https://github.com/kubernetes/client-go)

> 本文采用通用架构与示意流程，不绑定特定 Kubernetes 版本；示例 YAML 未在实际集群执行验证。Mermaid 图需要支持 Mermaid 的 Markdown 阅读器渲染。
