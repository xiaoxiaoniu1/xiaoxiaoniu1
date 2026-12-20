### Hi, I'm xli

**BUPT · Go Backend & AI Agent Systems**

专注于 **Go 后端高可靠服务**（并发控制、事务 Outbox、缓存一致性、gRPC 实时网关）与 **可验证的 AI Agent 工程**（事件驱动 Harness、混合检索 RAG、受控工具隔离与可复现离线评测）。

---

#### 核心项目与赛事实践（5 Projects）

| 项目 | 状态与领域 | 核心架构与工程关注点 |
| :--- | :--- | :--- |
| **[OmniDesk](https://github.com/xiaoxiaoniu1/OmniDesk)** | `Public` · Go + Python 异构微服务 | **智能客服与 Agent 系统**：Go 网关独占 HTTP/WebSocket、MySQL 业务事务、Outbox、`Bleve` 内存 FAQ 检索及幂等工单回调 `BusinessToolService`；Python 引擎负责流式 gRPC、`LangGraph` 路由编排、`PGVector` 混合召回与 `RAGAS` 评测。 |
| **[Murmur-Pro](https://github.com/xiaoxiaoniu1/Murmur-Pro)** | `Public` · Go 后端系统与只读 Agent | **社交内容平台与创作助手**：围绕一条帖子的完整生命周期，实践多实例会话吊销、草稿并发乐观锁与确认发布幂等、Redis 时间线缓存防旧回填、PostgreSQL Outbox + RabbitMQ 可靠通知投递，以及带来源引用校验的只读检索 Agent。 |
| **`OpsGuard-Agent`** | `Private` · Python Agent 系统 | **AIOps 根因诊断与独立修复验证**：实现任务级上下文与共享预算隔离、受控 `observe`/`remediate` 工具边界、独立修复验证器（基于外部健康与测试证据校验修复结果）及离线回归评测流水线。 |
| **[modelscope51-personal-agent](https://github.com/xiaoxiaoniu1/modelscope51-personal-agent)** | `Public` · ModelScope AIHT2027 (5.1) | **低并发事件驱动 Personal Agent 框架**：面向端侧低并发（`concurrency=1~2`）约束，设计多模态高频信号回放基准与非阻塞调度层（噪音过滤、窗口合并、急事抢占与 Chat 自然语言动态规则定制）。 |
| **`wsdm2027-agentic-search`** | `Private` · WSDM Cup 2027 | **Agentic Search over Instruction Trajectories**：围绕受限预算下的多步检索策略开展单变量对照与分域失败归因实验。 |

---

#### 技术栈（Tech Stack）

- **Backend & Infrastructure**: `Go` (`net/http`, `Gin`, `pgx`, `GORM`, `gRPC / Protobuf`, `WebSocket / SSE`) · `PostgreSQL` (`pgvector`) · `MySQL` · `Redis` · `RabbitMQ` / `Kafka`
- **AI Agent & Evaluation**: `Python` (`asyncio`, `FastAPI`, `LangGraph`) · Agent Runtime & Tool Isolation · Hybrid RAG (`Bleve BM25` + Dense/Sparse + Reranker) · Reproducible Evaluation (`pytest`, `RAGAS`)
- **Engineering & Observability**: `Docker Compose` · `OpenTelemetry` / `Jaeger` · `Git` · `Linux`
