### Hi, I'm xli

**BUPT · AI Agent Systems & Harness Engineering**

专注于 **可验证的 AI Agent 系统工程**——围绕 **Agent Harness 与工具接口（Code ACI / MCP）**、**上下文与策略自进化**、**混合检索（Hybrid RAG）** 及 **可复现评测闭环** 构建高可靠智能体；同时结合 **Go + Python 分布式后端底座**，将 Agent 落地于高并发实时网关与生产级微服务链路。

---

#### 核心项目与赛事实践（5 Projects）

| 项目 | 状态与领域 | 核心架构与工程关注点 |
| :--- | :--- | :--- |
| **[OpsGuard-Agent](https://github.com/xiaoxiaoniu1/opsguard-agent)** | `Public` · AIOps & Coding Agent | **多阶段根因诊断、代码修复与自进化 Harness**：实现任务级共享预算隔离、受控 `observe`/`remediate` 取证边界、零依赖语法门控 `Code ACI` 与按需只读分析子智能体；接入 `OpenRCA` 无故障基线（Fault-Free Profiles）与 `SWE-bench` / `Gemma 4` 评测，支持 Dual-Gate 离线策略自进化。 |
| **[modelscope51-personal-agent](https://github.com/xiaoxiaoniu1/modelscope51-personal-agent)** | `Public` · ModelScope AIHT2027 (5.1) | **低并发多模态事件驱动 Personal Agent 框架**：面向端侧单槽低并发（`concurrency=1~2`）推理约束，设计增量上下文状态维护、非阻塞信号调度层（噪音过滤、时间窗合并、急事抢占与自然语言动态规则定制）及多模态高频信号确定性回放基准。 |
| **[OmniDesk](https://github.com/xiaoxiaoniu1/OmniDesk)** | `Public` · Agentic RAG & Go/Python 微服务 | **混合检索多步编排智能客服系统**：Python 引擎基于 `LangGraph` 状态机编排、`PGVector` 稠密+稀疏混合召回、重排与 `RAGAS` 评测；Go 网关承载高并发 HTTP/WebSocket、事务 Outbox/Kafka、`Bleve` 内存 FAQ 检索及经流式 gRPC 隔离的幂等工单工具回调。 |
| **`wsdm2027-agentic-search`** | `Private` · WSDM Cup 2027 | **多步指令轨迹检索 Agent（Agentic Search）**：面向固定非思考模型（`Qwen3.5-9B`）与受限步数预算，设计外部状态账本、自适应语义探索—收敛切换策略以及分域轨迹失败归因评测流水线。 |
| **[PulseFeed](https://github.com/xiaoxiaoniu1/PulseFeed)** | `Public` · Go 高并发系统 & Citation Agent | **带来源引用校验的 AI 创作与高并发信息流平台**：构建基于公开动态检索与引用溯源核验的只读创作 Agent（草稿并发乐观锁与确认发布幂等），底层依托 Go、PostgreSQL Outbox + RabbitMQ、Redis 防旧回填时间线缓存与 OpenTelemetry 全链路追踪。 |

---

#### 技术栈（Tech Stack）

- **Agent Harness & Context Engineering**: `Python` (`asyncio`, `LangGraph`, `Claude Agent SDK`, `MCP`) · Agent-Computer Interface (`Code ACI`) · Sandboxed Tool Isolation · Offline Dual-Gate Policy & Memory Evolution
- **RAG, Evaluation & LLM Serving**: Hybrid Retrieval (`PGVector` Dense/Sparse, `Bleve BM25`, Reranking) · Reproducible Benchmarks (`OpenRCA`, `SWE-bench`, `RAGAS`, `pytest`) · Local Inference (`vLLM`, `Qwen` / `Gemma` Serving on `Slurm`)
- **Distributed Runtime & Backend Infra**: `Go` (`Gin`, `gRPC / Protobuf`, `WebSocket / SSE`, `pgx`, `GORM`) · `PostgreSQL` · `MySQL` · `Redis` · `Kafka` / `RabbitMQ` · `Docker Compose` · `OpenTelemetry` / `Jaeger` · `Linux`
