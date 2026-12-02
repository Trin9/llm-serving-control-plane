# LLM 推理服务控制平台

简体中文 | [English](README.md)

基于 Kubernetes 的大模型推理服务控制平台。项目使用 Go 开发 Kubernetes Operator 与推理网关，覆盖模型声明式编排、OpenAI 兼容接口、Token 用量计费、缓存亲和路由、指标驱动弹性伸缩及监控与告警，并在 Azure AKS（NVIDIA T4 GPU）上完成了真实负载压测与五类故障演练。

## 主要功能

- **模型生命周期编排**：通过 `InferenceService` CRD 与 Operator 声明式管理推理 Deployment、Service、GPU 资源预设及调度状态。
- **推理网关与路由**：提供 OpenAI 兼容的 `chat completions` 接口，支持 SSE 流式转发、API Key/JWT 鉴权、限流以及基于 Prefix Cache 的亲和与负载溢出路由。
- **原子化用量计费**：基于 Redis Lua 脚本在单次原子操作中完成请求去重、配额扣减与账本写入，支持断流后的用量待结算与持久化的 outbox 重试。
- **弹性伸缩**：KEDA/HPA 根据 vLLM 的执行中请求数调整 `InferenceService` 副本数；当 GPU 不足导致 Pod Pending 时，由 AKS Cluster Autoscaler 自动供给底层 GPU 节点。
- **可观测性与告警**：接入 Prometheus、Grafana 与飞书告警，监控网关吞吐、TTFT/TPOT 及 GPU 利用率，并配置 Watchdog 心跳检测告警链路静默。

## 核心实验结果一览

以下结果均基于 Azure AKS（NVIDIA T4 GPU）特定实验负载测得，非通用容量保证（TTFT 按客户端收到第一个 SSE 数据事件计算）：

| 实验维度 | 对照基准 / 条件 | 核心策略与改动 | 实测结果 |
|---|---|---|---|
| **Prefix Cache 亲和路由** | 2 副本，40 个不同前缀（~16K 字符），对比随机路由 | `prefix-hash` 一致性哈希路由 | 计算型 prefill **减少 42.2%**，TTFT p50 **1,131 ms → 118 ms** |
| **热点前缀尾延迟优化** | 2×T4 / 2 副本（0.5B），96 并发访问单热点（8K 字符） | `prefix-load`（亲和 + 负载溢出）对比 `prefix-hash` | 三次实验 TTFT p95 中位数 **915 ms → 663 ms** |
| **副本扩展与常备选型** | 192 并发固定/突发负载，1→4 副本（Qwen2.5-0.5B） | 多副本水平扩展与 SLO 拐点评估 | 吞吐 **66.81 → 167.11 请求/秒**；2 个常备副本的首分钟 TTFT p95 达 **99.5 ms** |
| **节点镜像冷启动优化** | 新 GPU 节点拉取 8.6 GB 推理镜像 | DaemonSet 提前预拉取镜像 | Scheduled→Ready 就绪耗时 **4分28秒 → 1分56秒** |
| **弹性伸缩与滚动发布** | 节点池 0→1、1→2 扩容；50 并发流式滚动重启 | `running` 并发拐点触发 + 优雅排空与重试 | 节点扩容端到端验证通过。滚动发布 **零 5xx、零流截断**，少数 TCP 连接拒绝由客户端重试处理 |

## 系统架构

![LLM 推理服务控制平台部署架构](docs/assets/architecture.svg)

Gateway 与模型推理 Pod 独立部署（控制面组件与 GPU 模型节点隔离），核心数据与控制链路分为三条（[PlantUML 源文件](docs/diagrams/architecture.puml)）：

1. **控制面编排**：Operator 监听 `InferenceService` CRD，按资源预设生成 Deployment 与 Service，并将部署进度、就绪状态及 GPU 调度异常实时写入 `Conditions`（Ready、Progressing、Degraded）。
2. **副本与节点扩容**：KEDA 将 vLLM 指标提供给 HPA，HPA 通过 `/scale` 子资源更新 `InferenceService` 期望副本数，Operator 同步至 Deployment；Pod 因 GPU 不足保持 Pending 时标记为不可调度，并由 AKS Cluster Autoscaler 触发节点扩容。
3. **数据面转发与计费**：Gateway 承接鉴权、限流与前缀感知路由，并利用 Redis Lua 脚本在单次原子操作中完成请求去重、配额扣减和账本写入。上游断流导致最终用量缺失时记为 `pending` 待结算；用量已知但入账失败时进入持久化 outbox 队列重试。

## 详细实验与工程验证

### 1. 热点前缀路由：`prefix-hash` 与 `prefix-load`

为充分利用 vLLM 的 Prefix Cache 并应对并发倾斜，Gateway 实现了两级渐进的路由策略：

- **`prefix-hash`**：根据模型名与提取的上下文前缀做一致性哈希选择亲和副本，最大化复用该副本的 Prefix Cache。
- **`prefix-load`**：优先路由至亲和副本；当该副本在途请求数达到阈值时，动态溢出至当前负载最低的后端节点（若无更低负载节点，仍可能落回亲和副本）。

![prefix-hash 与 prefix-load 路由示意](docs/assets/prefix-routing.svg)

在两个副本上对比随机路由和 `prefix-hash`（使用 40 个不同前缀，每个约 16,000 字符）：按前缀路由使实际参与 prefill 计算的 Token 数减少 **42.2%**，TTFT p50 从 **1,131 ms 降至 118 ms**。但同一轮实验中 p95 从 3,455 ms 升至 3,749 ms——暴露了纯一致性哈希在热点前缀集中时容易引发单副本排队的尾延迟代价。

为解决单热点前缀下的排队倾斜，进一步引入了有界负载溢出的 `prefix-load` 策略。在两张 T4、两个 Qwen2.5-0.5B 副本和单个 Gateway 上，以 96 个并发请求访问同一个 8,000 字符前缀：与 `prefix-hash` 对比，`prefix-load` 三次实验的 TTFT p95 中位数从 **915 ms 降至 663 ms**。

![单热点前缀下 prefix-hash 和 prefix-load 的 TTFT p95 对比](docs/assets/prefix-load-ttft.svg)

> 注：当前负载计数仅在单个 Gateway 进程内生效；实验时间较短，两组策略按顺序运行，不同并发分布下结果可能存在差异。详见[实验条件和各次结果](docs/experiments/aks-t4-results.md#prefix-load-vs-prefix-hash)。

### 2. 副本扩容与冷启动优化

在另一组 192 并发固定负载实验中，Qwen2.5-0.5B 从 1 个副本扩到 4 个副本时（每副本独占一张 T4，每档运行一次），系统吞吐从 **66.81 增至 167.11 请求/秒**。多副本扩展收益并非严格线性（受固定客户端并发模型限制，不代表系统极限吞吐）。详见[实验条件和结果](docs/experiments/aks-t4-results.md#replica-scaling)。

![一至四个 T4 副本下的每秒请求数](docs/assets/replica-scaling.svg)

在另一组 192 并发的突发流量实验中，常备 1、2、4 个副本时，首分钟 TTFT p95 分别为 150.3 ms、99.5 ms 和 107.6 ms。结合该负载模型与 100 ms 的延迟目标，最终选定 **2 个常备副本**作为基线配置。

针对冷启动耗时问题：在新 GPU 节点上，Pod 从调度完成（Scheduled）到就绪（Ready）共耗时 4 分 28 秒，其中拉取 8.6 GB 推理镜像就占去 2 分 33 秒。通过部署 DaemonSet 提前在节点侧预拉取镜像后再创建模型副本，同一段就绪耗时缩短至 **1 分 56 秒**。

![预拉取镜像前后，Pod 从调度完成到就绪的耗时对比](docs/assets/cold-start.svg)

### 3. 扩容触发机制与故障演练

- **弹性指标失灵定位与修正**：单个 Qwen2.5-0.5B 副本在 100 并发下持续运行 3 分钟，GPU 利用率达到 100%，执行中的请求数维持在 99–100，但 `vllm:num_requests_waiting` 始终为 0，原触发器没有触发扩容。
  据此将扩容指标改用 `running`，并按单副本压测拐点的 75% 设定阈值（0.5B 取 48，7B AWQ 取 12；同时实测 7B AWQ 在 8 并发时 GPU 利用率即达 100%，而时延拐点在约 16 并发，因此在这个负载下，仅看 GPU 利用率难以区分不同并发档位）。在 0.5B 复测中，HPA 在流量上升后约 15–25 秒即触发将期望副本数从 1 调至 2（压测结束时第二个副本仍在加载）。

> 扩容时序图待补。对照两轮 0.5B 压测的 `running`、`waiting` 和期望副本数，标出负载上升和扩容决策的时刻。

- **节点扩容验证**：在 AKS 上验证了 GPU 节点池从 0 扩到 1、再从 1 扩到 2，覆盖真实 vLLM 请求与计费入账。[实验说明](docs/experiments/aks-t4-results.md#autoscaling-and-gateway-rollout)

- **五类故障演练与问题修复**：覆盖 GPU 节点失联、伸缩指标中断、Redis 故障、Gateway 滚动重启和 vLLM 断流五类异常场景。根据演练暴露的隐患，完成了控制面组件迁至 CPU 节点隔离、Redis 开启 AOF 与持久卷挂载、补齐非流式请求漏计费及 Gateway 优雅排空等修复；并在飞书告警链路中引入 Watchdog 心跳以发现告警静默中断。

#### Gateway 滚动发布演练

| 演练 | 客户端观察结果 |
|---|---|
| 2026-09-20，32 并发，滚动重启后再删除一个 Gateway Pod | 770 个请求成功，27 个连接级错误，0 个 HTTP 5xx。观察到在途 SSE 被切断。删除 Pod 后，新副本在 17 秒内就绪。 |
| 2026-10-11，50 并发，加入优雅排空后执行滚动重启 | 0 个 HTTP 5xx，0 条 SSE 截断。37 次 TCP 连接拒绝由客户端重试处理。 |

两轮演练的并发数和故障操作不同。首轮用于定位在途流中断，第二轮用于验证滚动重启时的优雅排空。[50 并发演练说明](docs/experiments/aks-t4-results.md#autoscaling-and-gateway-rollout)

#### 可观测性附图

这张截图记录了 9 月 20 日 32 并发演练期间的网关 TTFT 和每个输出 Token 的平均耗时（TPOT）。[查看 Grafana 延迟面板](docs/assets/grafana-gateway-rollout.png)

## 架构权衡与生产演进

当前原型在服务发现、负载统计、计费存储和冷启动方面做了以下取舍。

- **服务发现机制**：当前 Gateway 通过定时轮询发现 Kubernetes 后端，在端点变更窗口内模型可能存在短暂不可用。**演进方向**：通过 Informer 监听 Kubernetes `EndpointSlice` 事件，更新 Gateway 的后端列表。
- **负载计数作用域**：`prefix-load` 仅统计单个 Gateway 进程内的在途请求数，未跨实例共享全局负载或 KV Cache 视图，以此避免在转发热路径引入额外的跨节点网络 RTT。**演进方向**：多 Gateway 水平扩展时，可通过前缀一致性哈希分片网关或引入异步状态快照来协调全局负载。
- **Redis 部署形态**：已验证配置中的 Redis 为单实例（持久性取决于部署配置，本地 Compose 测试数据不作保留）。**演进方向**：评估 Redis Sentinel 或 Redis Cluster 部署，并验证限流、Lua 计费和 outbox 在所选部署下的兼容性。
- **零副本冷启动（Scale-from-Zero）权衡**：目前实现了底层 GPU 节点的从零扩容，但未在网关侧引入零副本模型 Pod 的请求挂起唤醒器（Request Activator）。实测表明即便节点预拉取 8.6 GB 镜像，Pod 冷启动至就绪仍需约 1 分 56 秒，无法满足交互式在线推理的延迟 SLO，因此现阶段更倾向于通过常备副本配合并发余量保障稳定性。

## 快速开始：CPU Mock

本示例在纯本地启动 Gateway、Redis 和 Mock vLLM，不需要 Kubernetes 或 GPU。环境需具备 Docker Engine、Docker Compose v2.24.4 或更高版本、Bash、Python 3 和 `curl`。请在仓库根目录的同一个 shell 中执行，确保 `6379`、`8000`、`8080` 端口可用（Redis 未启用认证，仅用于本地功能演示）。

<details>
<summary>展开 CPU Mock 运行命令</summary>

先启动 Redis 与 Mock vLLM。

```bash
export JWT_SECRET='local-demo-only-change-me'
PROJECT="llm-serving-demo-$(date +%s)-$$"
OVERRIDE="$(mktemp)"

# 服务只监听本机，并配置 JWT 密钥。
cat > "$OVERRIDE" <<'YAML'
services:
  redis:
    ports: !override
      - "127.0.0.1:6379:6379"
  mock-vllm:
    ports: !override
      - "127.0.0.1:8000:8000"
  gate-service:
    ports: !override
      - "127.0.0.1:8080:8080"
    environment:
      JWT_SECRET: ${JWT_SECRET}
YAML

docker compose -p "$PROJECT" -f docker-compose.yml -f "$OVERRIDE" \
  up -d --build redis mock-vllm
```

确认 Redis 返回 `PONG`、Mock 返回 `OK` 后，再启动 Gateway：

```bash
docker compose -p "$PROJECT" -f docker-compose.yml -f "$OVERRIDE" \
  exec -T redis redis-cli ping
curl -fsS http://127.0.0.1:8000/health

docker compose -p "$PROJECT" -f docker-compose.yml -f "$OVERRIDE" \
  up -d --build gate-service
curl -fsS http://127.0.0.1:8080/health
```

如果容器仍在启动、健康检查暂时失败，稍后重试。随后发送带认证的流式请求：

```bash
TOKEN="$(bash scripts/mint-jwt.sh readme-demo 3600)"
curl -fsS -N http://127.0.0.1:8080/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"model":"mock-model","messages":[{"role":"user","content":"Say hello."}],"stream":true}'
```

响应应包含 SSE `data:` 事件、末尾的 `usage` 和 `data: [DONE]`。内容由 Mock 生成，不代表真实模型推理。示例 JWT 密钥仅用于本地测试。

结束后清理本次演示的容器、网络和临时数据卷：

```bash
docker compose -p "$PROJECT" -f docker-compose.yml -f "$OVERRIDE" down -v
rm -f "$OVERRIDE"
```

`down -v` 会删除本次演示的 Redis 数据，此配置不适合持久化用途。首次构建镜像需要网络。

</details>

## 目录

| 目录 | 内容 |
|---|---|
| [`app/`](app/) | Gateway、鉴权限流、路由、计费与指标 |
| [`operator/`](operator/) | `InferenceService` API 和控制器 |
| [`helm/`](helm/) | Operator 和监控 Chart |
| [`experiments/azure/phase6/`](experiments/azure/phase6/) | AKS 实验配置与负载生成器 |
| [`scripts/`](scripts/) | 本地工具、实验驱动与证据采集 |
| [`terraform/`](terraform/) | 本地和 AWS 基础设施示例 |

[Operator 指南](operator/README.md)包含部署命令。云上部署和 GPU 实验会产生费用。
