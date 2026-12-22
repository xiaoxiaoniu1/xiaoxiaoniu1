### Hi, I'm xli

**BUPT · Go Backend & AI Agent Systems**

专注于 **Go 后端高可靠服务**（并发控制、事务 Outbox、缓存一致性、gRPC 实时网关）与 **可验证的 AI Agent 工程**（事件驱动 Harness、混合检索 RAG、受控工具隔离与可复现离线评测）。

---

#### 核心项目与赛事实践（5 Projects）

| 项目 | 状态与领域 | 核心架构与工程关注点 |
| :--- | :--- | :--- |
| **[OmniDesk](https://github.com/xiaoxiaoniu1/OmniDesk)** | `Public` · Go + Python 异构微服务 | **智能客服与 Agent 系统**：Go 网关独占 HTTP/WebSocket、MySQL 业务事务、Outbox、`Bleve` 内存 FAQ 检索及幂等工单回调 `BusinessToolService`；Python 引擎负责流式 gRPC、`LangGraph` 路由编排、`PGVector` 混合召回与 `RAGAS` 评测。 |
| **[PulseFeed](https://github.com/xiaoxiaoniu1/PulseFeed)** | `Public` · Go 后端系统与只读 Agent | **高并发社交信息流与创作系统**：围绕一条动态的完整生命周期，实践多实例会话吊销、草稿并发乐观锁与确认发布幂等、Redis 时间线缓存防旧回填、PostgreSQL Outbox + RabbitMQ 可靠通知投递，以及带来源引用校验的只读检索 Agent。 |
| **[OpsGuard-Agent](https://github.com/xiaoxiaoniu1/opsguard-agent)** | `Public` · Python Agent 系统 | **AIOps 根因诊断、代码修复与自进化评测**：实现任务级上下文与共享预算隔离、受控 `observe`/`remediate` 取证边界、零依赖语法门控 `Code ACI` + 按需只读分析子智能体、`OpenRCA` 无故障基线（Fault-Free Profiles）适配器及 Dual-Gate 离线自进化闭环。 |
| **[modelscope51-personal-agent](https://github.com/xiaoxiaoniu1/modelscope51-personal-agent)** | `Public` · ModelScope AIHT2027 (5.1) | **低并发事件驱动 Personal Agent 框架**：面向端侧低并发（`concurrency=1~2`）约束，设计多模态高频信号回放基准与非阻塞调度层（噪音过滤、窗口合并、急事抢占与 Chat 自然语言动态规则定制）。 |
| **`wsdm2027-agentic-search`** | `Private` · WSDM Cup 2027 | **Agentic Search over Instruction Trajectories**：围绕受限预算下的多步检索策略开展单变量对照与分域失败归因实验。 |

---

#### 技术栈（Tech Stack）

- **Backend & Infrastructure**: `Go` (`net/http`, `Gin`, `pgx`, `GORM`, `gRPC / Protobuf`, `WebSocket / SSE`) · `PostgreSQL` (`pgvector`) · `MySQL` · `Redis` · `RabbitMQ` / `Kafka`
- **AI Agent & Evaluation**: `Python` (`asyncio`, `FastAPI`, `LangGraph`) · Agent Runtime & Tool Isolation · Hybrid RAG (`Bleve BM25` + Dense/Sparse + Reranker) · Reproducible Evaluation (`pytest`, `RAGAS`)
- **Engineering & Observability**: `Docker Compose` · `OpenTelemetry` / `Jaeger` · `Git` · `Linux`
