# AI-control 面试准备

## 项目定位

面试时把本项目定位为：面向 AI 推理服务的多租户资源监控与可观测性平台。

适配岗位：运维实习、DevOps 实习、SRE 实习。

核心表达：

> 我做了一个面向 AI 推理服务的多租户监控控制台，前端用 Vue 3 展示资源和模型指标，后端用 Flask 聚合 Prometheus、Elasticsearch 和 Ollama，支持 Docker Compose 本地部署、Kubernetes 部署和 GitHub Actions CI。

讲述重点不要放在“我会全栈开发”，而是放在“我能把监控、日志、权限、部署和 CI/CD 串起来”。

## 60-90 秒项目介绍

这个项目是一个 AI 资源监控平台，主要解决本地或集群里 AI 推理服务缺少统一监控入口的问题。我用 Vue 3 做前端仪表盘，Flask 做后端 API，PostgreSQL 存用户、租户、RBAC、会话和分析记录，Prometheus 采集 CPU、内存、磁盘、GPU 和 Ollama 推理指标，Elasticsearch 做日志检索。

我比较重视安全和运维可落地性，所以没有把 PromQL 或 Elasticsearch DSL 直接暴露给前端，而是在后端做了白名单指标和租户隔离。部署上支持 Docker Compose 和 Kubernetes，并用 GitHub Actions 做测试、构建和清单校验。这个项目让我完整实践了监控、鉴权、日志分析、容器化和 CI/CD 这一套 DevOps 链路。

## 重点模块讲法

### 1. 整体架构

- 前端：Vue 3、Element Plus、ECharts，负责仪表盘、模型监控、日志、聊天和分析页面。
- 后端：Flask 提供 `/api/*` REST API，路由层处理鉴权、参数校验和响应组织。
- 数据库：PostgreSQL 持久化租户、用户、RBAC、刷新会话、聊天记录、分析记录。
- 监控：Prometheus 统一采集主机、后端、Ollama、GPU 指标。
- 日志：Elasticsearch 提供日志搜索，后端负责租户隔离和字段白名单。
- AI：Ollama 提供聊天和日志/指标分析能力。

### 2. 可观测性设计

- `node-exporter` 采集 CPU、内存、磁盘等主机指标。
- `dcgm-exporter` 采集 GPU 显存、利用率、温度、功耗，作为可选能力启用。
- `ollama-exporter` 统计模型请求速率、平均延迟、并发、错误率、Token 吞吐和模型元数据。
- 后端不提供原始 PromQL 代理，前端只能传 `cpu`、`memory`、`gpu` 等白名单指标 key。

可以强调的设计取舍：

> 直接开放 PromQL 风险较高，用户可能构造高成本查询，也可能看到不该看的指标。所以我选择在后端维护固定指标目录，前端只传业务 key，后端映射为受控 PromQL。

### 3. 权限与多租户

- 登录参数是 `tenantSlug + email + password`。
- 系统级角色是 `system_admin`。
- 租户级角色是 `owner`、`admin`、`viewer`。
- JWT 中携带 `tenant_id`、`membership_id`、`role`、`system_admin`、`session_id`。
- 日志、聊天、分析记录等租户数据都以后端 token 上下文为准，不信任前端临时传入的 `tenant_id`。

可以强调的安全点：

> 前端路由拦截只改善用户体验，真正的权限边界必须放在后端。后端从 JWT 解析租户和角色，再决定用户能访问哪些 API 和数据。

### 4. AI 分析管道

- 后端先从 Prometheus 读取指标概览和时间序列，形成指标快照。
- 再按当前租户从 Elasticsearch 检索日志片段。
- 然后把指标摘要和日志片段交给 Ollama 分析。
- 分析结果落库，包括 summary、anomalies、recommendations、evidence。
- 聊天页面使用 SSE 流式返回，适合服务端持续推送模型输出。

可以强调的难点：

> 难点主要有两个。第一是 Ollama 本身不像传统 Web 服务那样直接暴露完整业务指标，所以我做了 exporter，把请求速率、延迟、并发、Token 吞吐这些指标转换成 Prometheus 可采集格式。第二是权限隔离，前端不能传任意 tenant_id，后端必须从 JWT 中取租户上下文，保证日志、会话和分析记录不会跨租户访问。

### 5. 工程化与部署

- Docker Compose 支持本地一键启动。
- `docker-compose.gpu.yml` 提供 GPU 监控扩展。
- Kubernetes manifests 支持集群部署。
- GitHub Actions 覆盖后端测试、前端测试、前端构建、Compose 校验、K8s 清单渲染、Docker 镜像构建。
- 镜像发布到 GHCR，部署由独立 workflow 控制。

面试时可以强调：

> 这个项目不是只写了页面，而是把开发、测试、镜像、部署和监控链路都串起来了，更接近真实运维场景。

## 高频追问与回答要点

### JWT access token 和 refresh token 怎么设计？

access token 生命周期短，用于访问 API；refresh token 生命周期更长，用于换新 access token。项目里 refresh token 对应服务端会话记录，并保存 `refresh_jti`。刷新时会轮换 `jti`，旧 refresh token 再次使用会被识别为异常。

### RBAC 在哪里校验？

前端路由根据角色做页面跳转和隐藏，后端 API 根据 JWT 中的租户、角色和系统管理员标识做真正权限校验。不能只依赖前端，因为前端逻辑可以被绕过。

### Prometheus 的 pull 模型是什么？

Prometheus 按配置主动拉取 exporter 暴露的 `/metrics`。exporter 负责把目标系统的状态转换成 Prometheus 能识别的指标格式。

### 三类 exporter 分别做什么？

- `node-exporter`：主机 CPU、内存、磁盘等指标。
- `dcgm-exporter`：NVIDIA GPU 显存、利用率、温度、功耗等指标。
- `ollama-exporter`：Ollama 模型元数据和推理请求指标。

### 为什么日志查询要经过后端？

后端可以统一做鉴权、租户隔离、字段限制、查询参数限制和错误处理。前端直接访问 Elasticsearch 会暴露后端地址、索引结构和查询能力，安全边界不清晰。

### SSE 和 WebSocket 的区别是什么？

SSE 是服务端到浏览器的单向流，基于 HTTP，适合模型输出这种服务端持续推送场景。WebSocket 是双向通信，适合实时协作、游戏、双向消息频繁交换等场景。这个项目的聊天流式输出主要是服务端持续返回 token，所以 SSE 足够。

### Docker Compose 和 Kubernetes 部署有什么差异？

Compose 更适合本地开发和单机联调，服务编排简单。Kubernetes 更适合集群环境，具备声明式部署、服务发现、滚动更新、资源限制和环境隔离能力。

### CI 为什么要跑这么多检查？

后端测试保证 API 和服务逻辑正确；前端测试和 build 保证页面逻辑和 TypeScript 类型没问题；Docker build 保证镜像能构建；Compose 和 K8s 渲染校验保证部署清单没有明显格式或引用错误。

### Prometheus 挂了怎么排查？

先看应用 `/prometheus` 页面或接口返回，再检查 Prometheus 容器/Pod 状态，确认 `/-/healthy` 是否正常；然后看 `/targets`，确认 `backend`、`node-exporter`、`ollama-exporter`、`dcgm-exporter` 是否被成功 scrape；最后检查网络、服务名和 `infra/prometheus/prometheus.yml` 配置。

### 模型监控没有数据怎么排查？

先确认 Prometheus 正常，再确认 `ollama-exporter` 健康；然后检查 Ollama 是否运行、是否加载了模型、后端 `OLLAMA_BASE_URL` 是否指向 `ollama-exporter`。如果后端直接连 Ollama，聊天可用但模型推理指标可能不会被 exporter 统计。

## 3-5 分钟 Demo 流程

1. 打开登录页，说明 `tenantSlug + email + password` 的多租户登录。
2. 进入 Dashboard，展示 CPU、内存、磁盘、GPU 指标。
3. 打开 `/prometheus`，说明 target health 和指标目录。
4. 打开 `/models`，说明 Ollama 模型监控指标。
5. 打开 `/logs`，说明按租户检索日志。
6. 打开 AI 分析面板，说明“指标 + 日志 + Ollama”的分析链路。
7. 展示 `.github/workflows/`、`docker-compose.yml`、`k8s/`，强调测试、镜像和部署链路。

## 面试前检查清单

- 能用 `docker compose up -d --build` 启动默认环境。
- 能打开前端、后端、Prometheus 和 ollama-exporter 健康检查。
- 至少准备一张 Dashboard 截图，防止现场环境不可用。
- 能讲清楚 Prometheus、Elasticsearch、Ollama 不是同一类组件。
- 能讲清楚前端路由权限和后端 API 权限的区别。
- 能讲清楚为什么不暴露 PromQL 和 Elasticsearch DSL。
- 能讲清楚本项目和运维实习岗位的关系：监控、日志、部署、CI/CD、故障排查。
