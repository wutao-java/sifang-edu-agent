# 四方教育客服 Agent —— 学习与实践计划

> 项目名：**四方教育客服 Agent**（在线 IT 职业教育平台，卖课程套餐）。
> 目标：用 LangChain + LangGraph 从零搭一个企业级智能客服（教培买课场景），
> 以**逐行手敲、每步可运行**的方式，彻底理解 Agent 的实现原理。

---

## 0. 项目定位

**四方教育客服 Agent**：面向「四方教育」平台的智能客服，覆盖「课程咨询 → 购买 → 学习 → 退费」全链路。
技术栈：LangGraph + LangChain + Python 3.11 + FastAPI + OpenAI/Azure + PostgreSQL + Redis。

> 命名约定：产品显示名「四方教育客服 Agent」；代码里 Python 包用 `app`（短、通用），
> 工程名（`pyproject.toml` 的 `name`）用 `sifang-edu-agent`，两者分开、互不冲突。

**学习主线**：先搞懂"零件"（LangChain），再搞懂"流水线"（LangGraph），
最后接上"企业级外壳"（FastAPI / 会话 / RAG / 工具 / 人工转接 / 可观测）。

---

## 1. 学习路径总览

```
阶段 0  环境与工程基础        ── 让空项目先"能跑"
  └─ 0.1 初始化项目 / 0.2 配置管理 / 0.3 日志
阶段 1  认识 LangChain 零件   ── 模型、结构化输出、Prompt
  └─ 1.1 第一个模型调用 / 1.2 结构化输出 / 1.3 Prompt 管理
阶段 2  认识 LangGraph 图     ── 核心中的核心：状态、节点、边、路由
  └─ 2.1 第一个图 / 2.2 状态定义 / 2.3 条件路由 / 2.4 完整骨架图 / 2.5 可视化
阶段 3  接入 FastAPI          ── 把 Agent 变成 HTTP 服务
  └─ 3.1 请求响应模型 / 3.2 /chat 接口 / 3.3 流式 SSE
阶段 4  会话记忆              ── 多轮对话的根基
  └─ 4.1 MemorySaver / 4.2 Postgres checkpoint / 4.3 断点续跑
阶段 5  RAG 知识库            ── 教培 FAQ 检索 + 澄清推荐
  └─ 5.1 分块 / 5.2 向量检索 / 5.3 澄清推荐流 / 5.4 引用溯源
阶段 6  工具调用              ── 业务动作（查课程/进度/退款）
  └─ 6.1 @tool / 6.2 Repository+Mock / 6.3 调用循环 / 6.4 权限上下文
阶段 7  人工转接 HITL         ── 企业级关键：暂停与恢复
  └─ 7.1 interrupt / 7.2 Command(resume) / 7.3 resume 接口
阶段 8  企业化加固            ── 可观测/安全/评估/测试
  └─ 8.1 Langfuse / 8.2 Redis 限流 / 8.3 敏感拦截 / 8.4 评估 / 8.5 测试 CI
```

每个阶段内部的小步都是**可独立运行、可验证**的，前一步是后一步的地基。

---

## 2. 最终目录结构（学习终点）

```
sifang-edu-agent/
├── plan.md                     # 本计划
├── pyproject.toml              # 依赖 + 工程配置
├── .env.example                # 环境变量模板
├── .gitignore
├── Makefile                    # 常用命令快捷方式
├── docker-compose.yml          # postgres(pgvector) + redis + langfuse
├── docs/
│   └── architecture.md         # 设计文档（阶段 2 后补写）
├── src/app/
│   ├── main.py                 # FastAPI 入口 + lifespan
│   ├── config.py               # pydantic-settings 配置
│   ├── api/
│   │   ├── routes.py           # 路由
│   │   └── deps.py             # 依赖注入
│   ├── graph/
│   │   ├── state.py            # 状态定义
│   │   ├── nodes/              # 各节点逻辑
│   │   │   ├── intent.py       # 意图识别
│   │   │   ├── rag.py          # 检索
│   │   │   ├── tools.py        # 工具调用
│   │   │   ├── clarify.py      # 澄清/推荐
│   │   │   ├── handoff.py      # 人工转接
│   │   │   ├── synthesize.py   # 回复合成
│   │   │   └── guard.py        # 输入输出审核/敏感拦截（Step 8.3）
│   │   └── workflow.py         # 组装图 + 路由函数
│   ├── core/
│   │   ├── llm.py              # LLM 工厂（模型路由）
│   │   ├── prompts.py          # Prompt 库
│   │   └── logging.py          # 日志
│   ├── tools/
│   │   └── business.py         # @tool 业务工具
│   ├── repositories/
│   │   ├── base.py             # Repository 接口（Step 6.2）
│   │   └── mock.py             # 内存假数据实现（Step 6.2）
│   ├── rag/
│   │   ├── data.py             # FAQ/文档数据
│   │   └── retriever.py        # 向量化 + 检索
│   ├── infra/
│   │   ├── checkpointer.py     # 会话持久化
│   │   ├── tracing.py          # Langfuse
│   │   └── rate_limit.py       # Redis 限流
│   └── schemas/
│       ├── chat.py             # 请求/响应模型
│       └── intent.py           # 意图识别结构化输出（Step 1.2）
├── tests/                      # 测试
└── evals/                      # 评估集
```

---

## 3. 核心概念地图（动手前先建立心智模型）

### 3.1 LangChain 与 LangGraph 的分工

| 层 | 技术 | 比喻 | 负责 |
|---|---|---|---|
| 编排层 | LangGraph | **流水线** | 状态、节点、边、路由、暂停恢复 |
| 组件层 | LangChain | **零件箱** | 模型、Prompt、工具、检索器、解析器 |

> 一句话：LangChain 提供"能干什么"，LangGraph 决定"按什么顺序干、状态怎么流转"。

### 3.2 三个必须吃透的抽象

- **State（状态）**：图运行过程中共享的数据（对话历史、意图、检索结果……）。
  它是每个节点读入、写出的对象，是理解 LangGraph 的钥匙。
- **Node（节点）**：一个函数，`输入 state → 输出"对 state 的局部更新"`。
- **Edge（边）**：节点之间的连线，普通边是"固定顺序"，条件边是"按 state 分流"。

### 3.3 一条数据流贯穿全项目

```
用户消息 → State.messages
   → 意图识别节点（读 messages，写 intent）
   → 条件路由（读 intent，决定走哪条边）
   → 各业务节点（读 messages + 写 retrieved_docs / tool_results）
   → 回复合成节点（汇总所有状态，写 final_answer，追加 AIMessage 到 messages）
   → 返回给用户
```

**这张数据流图是整个项目的纲，后续每个阶段都在往这张图里加节点。**

---

## 4. 分步计划

> 每步格式：【手敲文件】→ 【核心概念】→ 【验证】。
> 代码在对话里逐段给出，你照着敲，敲完运行验证，遇到不理解的就问。

---

### 阶段 0 · 环境与工程基础（让空项目能跑）

**阶段目标**：建立工程骨架，理解 Python 现代工程规范，为后面所有代码打底。

#### Step 0.1 初始化项目
- **手敲**：`pyproject.toml`、`.gitignore`、目录骨架
- **核心概念**：conda 环境管理、`src/` 布局、`requires-python >= 3.11`、依赖版本范围
- **验证**：`conda create -n sifang-edu python=3.11` 建好环境并装齐依赖，`python -c "import langgraph"` 不报错

#### Step 0.2 配置管理
- **手敲**：`src/app/config.py`、`.env.example`
- **核心概念**：`pydantic-settings`、环境变量注入、`@lru_cache` 单例、配置外部化
- **验证**：写一段脚本读 `Settings()`，改 `.env` 值后能读到新值

#### Step 0.3 结构化日志
- **手敲**：`src/app/core/logging.py`
- **核心概念**：logging 层级、handler/formatter、给 httpx/openai 降噪
- **验证**：`setup_logging()` 后能看到带格式的日志输出

---

### 阶段 1 · 认识 LangChain 零件（模型、结构化输出、Prompt）

**阶段目标**：不碰图，先熟练使用 LangChain 的"零件"，理解模型调用与输出约束。

#### Step 1.1 第一个模型调用
- **手敲**：`src/app/core/llm.py`（`LLMFactory` 极简版）
- **核心概念**：`BaseChatModel`、`ChatOpenAI` / `AzureChatOpenAI`、`ainvoke`、`temperature`、按任务路由模型
- **验证**：异步调用 `llm.ainvoke("你好")` 返回 `AIMessage`

#### Step 1.2 结构化输出
- **手敲**：`src/app/schemas/intent.py`（`Intent` Pydantic 模型），`model.with_structured_output(Intent)`
- **核心概念**：Pydantic 约束 LLM 输出、`Literal` 枚举意图、置信度字段、模型如何"按 schema 回答"
- **验证**：输入"我要退课"，得到 `Intent(intent="refund", confidence=...)`

#### Step 1.3 Prompt 管理
- **手敲**：`src/app/core/prompts.py`
- **核心概念**：`SystemMessage` / `HumanMessage`、把提示词集中管理、角色设定
- **验证**：用 1.1 的模型 + 1.3 的 prompt 拼出一次完整调用

---

### 阶段 2 · 认识 LangGraph 图（核心中的核心）

**阶段目标**：吃透 State / Node / Edge，搭出 P0 最小闭环「意图识别 → 回复合成」。

#### Step 2.1 第一个图（单节点）
- **手敲**：一个 `StateGraph`，只有一个节点 + `START`/`END`
- **核心概念**：图 = 节点 + 边；`add_node` / `add_edge` / `compile` / `invoke`；节点函数签名
- **验证**：`graph.invoke(...)` 能走完单节点并返回结果

#### Step 2.2 状态定义
- **手敲**：`src/app/graph/state.py`（`CustomerServiceState`）
- **核心概念**：`TypedDict`、`Annotated`、`add_messages` reducer——**为什么 messages 是"累加"而不是"覆盖"**
- **验证**：写个小实验观察 reducer 如何归并消息列表

#### Step 2.3 条件路由
- **手敲**：路由函数 + `add_conditional_edges`
- **核心概念**：条件边、路由函数"读 state 返回下一节点名"、多分支分发
- **验证**：不同 intent 走到不同节点（打印节点名确认）

#### Step 2.4 完整骨架图（P0 最小闭环）
- **手敲**：`graph/nodes/intent.py`、`graph/nodes/synthesize.py`、`graph/workflow.py`
- **核心概念**：多节点串联、数据在节点间流转、`LLMFactory` 如何注入图、闭包/工厂模式
- **验证**：`意图识别 → 回复合成` 全链路跑通，回复内容正确

#### Step 2.5 图可视化
- **手敲**：`graph.get_graph().draw_mermaid()` 输出
- **核心概念**：mermaid 图、如何"看见"拓扑、排查连线错误
- **验证**：能画出当前图的 mermaid 文本并看懂结构

---

### 阶段 3 · 接入 FastAPI（把 Agent 变成服务）

**阶段目标**：把阶段 2 的图包成 HTTP 接口，理解依赖注入与应用生命周期。

#### Step 3.1 请求/响应模型
- **手敲**：`src/app/schemas/chat.py`
- **核心概念**：Pydantic `BaseModel`、`thread_id` 的作用（先埋点，阶段 4 用）
- **验证**：`ChatRequest(message="...")` 能实例化并带默认 thread_id

#### Step 3.2 /chat 接口
- **手敲**：`src/app/api/routes.py`、`api/deps.py`、`main.py`
- **核心概念**：FastAPI 依赖注入、`app.state` 存共享对象、lifespan 初始化图
- **验证**：`curl -X POST /chat` 返回 JSON 回复

#### Step 3.3 流式输出 SSE
- **手敲**：`/chat/stream` 端点
- **核心概念**：`astream`、`stream_mode`、SSE 协议、节点级进度推送
- **验证**：流式请求能逐步看到"意图识别中 → 回复中"（阶段 5 加入检索节点后变为三步）

---

### 阶段 4 · 会话记忆（多轮对话的根基）

**阶段目标**：让 Agent 记住上下文，并持久化到数据库，服务重启不丢。

#### Step 4.1 MemorySaver + thread_id
- **手敲**：给图加 `checkpointer=MemorySaver()`，接口传 `thread_id`
- **核心概念**：checkpoint、thread、config、**多轮对话为什么靠 thread_id 区分**
- **验证**：同 thread_id 两轮对话，第二轮能引用第一轮内容

#### Step 4.2 Postgres checkpointer
- **手敲**：`docker-compose.yml`、`src/app/infra/checkpointer.py`
- **核心概念**：`AsyncPostgresSaver`、`setup()`、连接串、为什么生产必须换掉 MemorySaver
- **验证**：`docker compose up` 后，checkpoint 写入 Postgres 表

#### Step 4.3 断点续跑
- **手敲**：（复用 4.2）
- **核心概念**：状态持久化与恢复、重启进程后同 thread 续跑
- **验证**：重启服务，旧 thread_id 继续对话仍记得上下文

---

### 阶段 5 · RAG 知识库（教培 FAQ 检索 + 澄清推荐）

**阶段目标**：让 Agent 能"查资料"回答课程问题，并支持售前多轮澄清。

#### Step 5.1 知识库数据 + 文档分块
- **手敲**：`src/app/rag/data.py`（FAQ 数据 + 示例文档）
- **核心概念**：`Document`、chunking 分块、metadata（分类/来源）
- **验证**：分块函数输出合理的 chunks

#### Step 5.2 向量化与检索
- **手敲**：`src/app/rag/retriever.py`
- **核心概念**：embedding、相似度检索、`retriever.ainvoke`、内存向量库（langchain_core 自带 `InMemoryVectorStore`，零依赖）→ pgvector（`langchain-postgres`）的演进
- **验证**：查"退费政策"能召回相关 FAQ 片段

#### Step 5.3 澄清/推荐流（教培特色）
- **手敲**：`graph/nodes/clarify.py`，course 意图走"追问背景 → 推荐套餐"
- **核心概念**：多轮状态、追问后的状态流转、条件路由再入
- **验证**："我想学编程" → 追问"零基础吗/预算" → 给出套餐推荐

#### Step 5.4 引用溯源
- **手敲**：synthesize 里拼接来源引用
- **核心概念**：metadata 携带来源、生成结果附引用
- **验证**：回复末尾能看到"参考：《退费政策》第X条"

---

### 阶段 6 · 工具调用（业务动作）

**阶段目标**：让 Agent 能"动手"查课程、进度、退费，理解工具如何被模型调用。

#### Step 6.1 定义工具
- **手敲**：`src/app/tools/business.py`（`@tool` 装饰器）
- **核心概念**：`@tool`、docstring 变 schema、输入参数类型约束
- **验证**：直接调用工具函数返回结果，`tool.args_schema` 可见

#### Step 6.2 Repository 抽象 + Mock 数据
- **手敲**：`src/app/repositories/base.py`（`Repository` 接口）+ `src/app/repositories/mock.py`（内存假数据）
- **核心概念**：仓储模式、业务数据与工具解耦、假数据造真
- **验证**：`repo.lookup_order(...)` 返回逼真的假数据

#### Step 6.3 工具调用循环
- **手敲**：`graph/nodes/tools.py`（`bind_tools` + tool_calls 执行）
- **核心概念**：`bind_tools`、`AIMessage.tool_calls`、执行并回填结果、必要时多轮调用
- **验证**："查我的订单 12345" 正确触发 `lookup_order`

#### Step 6.4 权限上下文
- **手敲**：把 `user_id` 注入工具调用上下文
- **核心概念**：多租户隔离、**模型绝不能越权查别人数据**、上下文传递
- **验证**：user A 查不到 user B 的订单

---

### 阶段 7 · 人工转接 HITL（企业级关键）

**阶段目标**：投诉/退款争议时暂停图，坐席介入后恢复。

#### Step 7.1 interrupt 暂停
- **手敲**：`graph/nodes/handoff.py`（`interrupt()`）
- **核心概念**：Human-in-the-loop、`interrupt` 如何冻结图、暂停时状态已持久化
- **验证**：投诉意图走到 interrupt，图停在待审状态

#### Step 7.2 Command(resume) 恢复
- **手敲**：`Command(resume=...)` 恢复逻辑
- **核心概念**：resume 值如何流回 `interrupt` 的返回值、断点续跑
- **验证**：坐席"同意转人工"后图继续走完

#### Step 7.3 /chat/resume 接口 + 待审队列
- **手敲**：`/chat/resume` 端点 + 自建待审记录（`pending_reviews` 表，或扫描 checkpoint 的 `__interrupt__`）
- **核心概念**：坐席恢复入口；注意 **LangGraph 没有内置"待审队列"**——哪些 thread 停在 interrupt 需要自己记录（如落一张表），或用 `get_state` 检查 `__interrupt__`
- **验证**：停住的会话能通过接口恢复，待审列表能查到它

---

### 阶段 8 · 企业化加固（可观测 / 安全 / 评估 / 测试）

**阶段目标**：把"能跑的 demo"变成"敢上线的系统"。

#### Step 8.1 Langfuse 追踪
- **手敲**：`src/app/infra/tracing.py`，挂 callback
- **核心概念**：全链路追踪、每步 token/延迟/成本、run_id 贯穿
- **验证**：Langfuse 面板能看到每次调用树

#### Step 8.2 Redis 限流 / 缓存
- **手敲**：`src/app/infra/rate_limit.py`
- **核心概念**：限流防刷、语义缓存省成本
- **验证**：超限请求被 429 拦截

#### Step 8.3 安全：敏感拦截 / PII 脱敏
- **手敲**：`src/app/graph/nodes/guard.py`（输入输出审核节点）
- **核心概念**：Prompt Injection、就业承诺/贷款话术拦截、个人信息脱敏
- **验证**：诱导贷款的话术被拦截或转人工

#### Step 8.4 评估
- **手敲**：`evals/` 下 Ragas + golden set
- **核心概念**：评测集、忠实度/相关性指标、prompt 变更回归
- **验证**：`python evals/...` 输出评估分数

#### Step 8.5 测试与 CI
- **手敲**：`tests/` 单元测试 + 图集成测试 + ruff/mypy
- **核心概念**：pytest、mock LLM、图快照测试、静态检查
- **验证**：`python -m pytest` 全绿

---

## 5. 里程碑验收标准

| 里程碑 | 验收一句话 |
|---|---|
| 阶段 0-2 完成 | 本地能跑通「意图识别 → 回复合成」的图 |
| 阶段 3 完成 | `/chat` 能返回 JSON，`/chat/stream` 能流式 |
| 阶段 4 完成 | 多轮对话有记忆，重启不丢 |
| 阶段 5 完成 | 能查 FAQ 并附引用，能多轮澄清推荐套餐 |
| 阶段 6 完成 | 能正确调用业务工具且不越权 |
| 阶段 7 完成 | 投诉能暂停、坐席能恢复 |
| 阶段 8 完成 | 可追踪、有限流、有安全、有评估、有测试 |

---

## 6. 学习约定（怎么跟着学）

1. **一次只敲一步**：每步的代码在对话里给出，敲完运行验证，通过后再进下一步。
2. **先懂为什么，再动手**：每步先读"核心概念"，带着问题去敲，别照着抄完就走。
3. **验证是硬标准**：每步都有"验证"栏，跑不通过就说明没理解透，停下来问。
4. **边敲边问**：任何一步的"为什么"（比如 reducer、reducer 之外的细节）随时打断问。
5. **回到那张数据流图**：每学完一个节点，回看 3.3 的数据流图，确认它现在走到哪了。

---

## 7. 依赖与版本（开工时锁定）

- Python ≥ 3.11
- `langchain >= 1.4, < 2.0`、`langchain-openai >= 1.0`
- `langgraph >= 1.2, < 2.0`、`langgraph-checkpoint-postgres >= 2.0`
- `fastapi`、`uvicorn[standard]`、`pydantic-settings`、`redis`、`psycopg[binary,pool]`、`langchain-postgres`、`langfuse`、`ragas`
- 开发：`pytest`、`pytest-asyncio`、`ruff`、`mypy`
- 工具链：conda（项目环境 `sifang-edu`）
