# Agent.md —— 代码生成约束规范

> 本文档约束 AI 在此项目中生成代码的方式。生成任何代码前，先通读本文件，
> 并对照 `plan.md` 确认当前所处阶段，严格遵守下述规范。

---

## 1. 项目概述

- **项目**：四方教育客服 Agent（在线 IT 职业教育平台，卖课程套餐）。
- **定位**：企业级智能客服，覆盖「课程咨询 → 购买 → 学习 → 退费」全链路。
- **技术栈**：LangGraph + LangChain + Python 3.11 + FastAPI + OpenAI/Azure + PostgreSQL + Redis + Langfuse。
- **学习主线**：逐行手敲、每步可运行、可验证。**一次只做一步，验证通过再进下一步。**

> 命名约定：代码包用 `app`；工程名（`pyproject.toml` 的 `name`）用 `sifang-edu-agent`，两者分开。

---

## 2. 硬性约束（版本锁定 + 禁止项）

### 2.1 版本锁定

- Python **≥ 3.11**（可用 `X | None` 联合类型、`match`、`TypedDict` 等新语法）。
- 依赖版本范围（与 `pyproject.toml` 一致，禁止越界）：
  - `langchain >= 1.4, < 2.0`
  - `langchain-openai >= 1.0`
  - `langgraph >= 1.2, < 2.0`
  - `langgraph-checkpoint-postgres >= 2.0`
  - `fastapi`、`uvicorn[standard]`、`pydantic-settings`、`redis`、`psycopg[binary,pool]`、`langfuse`
- 环境管理用 **conda**：先 `conda activate sifang-edu` 再操作，依赖装进该环境；不要装到 base 或其他环境。
- **禁止随意升级主版本**，尤其禁止生成 LangChain 0.x / LangGraph 0.x 的旧 API 代码。

### 2.2 禁止项（红线）

1. ❌ 真正的密钥 / API Key / 数据库连接串绝不写死进代码、绝不提交进 git。
   > 开发阶段：**不使用 `.env`**，配置用 `Settings` 默认值 + 占位符（如 `"sk-placeholder"`）即可，图省事；上线前再切 `.env`。
2. ❌ 不用裸 `print` 当日志（一律用 `src/app/core/logging.py`）。
3. ❌ 不在节点里散落 prompt 字符串（集中到 `src/app/core/prompts.py`）。
4. ❌ 不绕过 Repository 直接操作业务数据。
5. ❌ 不随意引入 `plan.md` 之外的重依赖（新增依赖必须先说明理由）。
6. ❌ 不写死环境路径（Windows/Linux 绝对路径、`C:\...` 等）。
7. ❌ 覆盖 `messages` 字段（必须用 `add_messages` reducer 累加）。
8. ❌ 不直接 `ChatOpenAI(...)` 实例化（统一走 `LLMFactory`）。
9. ❌ 不提交 `.env`、`__pycache__`、`.idea/` 等（`.gitignore` 已覆盖）。

---

## 3. 工程结构（src 布局 + 分层职责）

代码一律放在 `src/app/` 下，按模块职责放置。**新增文件必须放进约定目录。**

| 目录 | 职责 | 约束 |
|---|---|---|
| `src/app/graph/state.py` | `CustomerServiceState` 定义 | State 只在这里 |
| `src/app/graph/workflow.py` | 组装图 + 路由函数 | `add_node` / `add_edge` / `add_conditional_edges` 集中在此 |
| `src/app/graph/nodes/` | 各节点逻辑（intent/rag/tools/clarify/handoff/synthesize/guard） | 新节点只加这里 |
| `src/app/core/` | `llm.py`（LLM 工厂）、`prompts.py`（Prompt 库）、`logging.py` | Prompt 全部集中 |
| `src/app/tools/` | `@tool` 业务工具 | docstring 即 schema |
| `src/app/repositories/` | `base.py` 接口 + `mock.py` 实现 | 业务数据访问统一走这里 |
| `src/app/rag/` | `data.py` + `retriever.py` | 分块、向量化、检索 |
| `src/app/schemas/` | Pydantic 请求/响应/意图模型 | — |
| `src/app/infra/` | checkpointer / tracing / rate_limit | 横切基础设施 |
| `src/app/api/` | `routes.py` + `deps.py` | FastAPI 路由与依赖注入 |
| `src/app/config.py` | `Settings` 配置 | pydantic-settings |
| `src/app/main.py` | FastAPI 入口 + lifespan | — |

- 绝对导入用 `from app.xxx import ...`（因 `pythonpath = ["src"]`）。
- 测试放 `tests/`，评估集放 `evals/`。

---

## 4. 代码规范（ruff / mypy / 类型标注 / docstring / 异步）

- **ruff**：`line-length = 100`、`target-version = "py311"`。生成时不要写超长行。
- **mypy**：关键处必须加类型标注，尤其 `TypedDict` State、工具参数、函数签名。
- **docstring**：
  - 模块级：中文一行说明（与现有 `__init__.py` 一致）。
  - 函数级：写清「输入 → 输出」。
- **异步优先**：节点、工具、LLM 调用都用 `async def` + `ainvoke` / `astream` / `ainvoke`。
- 命名：类用 PascalCase，函数/变量用 snake_case，常量用 UPPER_SNAKE_CASE。

---

## 5. LangGraph 专属规范（本项目核心）

1. **State**：用 `TypedDict` + `Annotated` 定义；`messages` 字段用 `add_messages` reducer（累加不覆盖）。
2. **节点签名**：`async def node(state: State) -> dict`，返回对 state 的**局部更新**，不是整个 state。
3. **条件路由**：路由函数读 state，返回下一个节点名（字符串），配合 `add_conditional_edges`。
4. **Prompt 集中**：所有提示词放 `core/prompts.py`，节点里不出现裸 prompt 字符串。
5. **LLM 统一入口**：节点通过 `LLMFactory` 获取模型，不直接实例化。
6. **工具**：用 `@tool` 装饰器，docstring 写清「做什么 + 参数含义」（会变成 schema 给模型看）。
7. **会话记忆**：用 checkpointer + `thread_id` 区分多轮对话，生产用 `AsyncPostgresSaver`（不要用 MemorySaver）。
8. **人工转接**：投诉/退款争议用 `interrupt()` 暂停 + `Command(resume=...)` 恢复；待审队列需自己落表记录（LangGraph 无内置队列）。

---

## 6. API 与分层规范

- **配置**：统一走 `config.py` 的 `Settings`（pydantic-settings + `@lru_cache` 单例）。
  - **开发阶段**：在 `Settings` 里给字段写默认值 / 占位符，**不建 `.env` 文件**，图省事。
  - **上线前**：再切到环境变量注入（`.env`），`Settings` 默认值只作兜底。
- **共享对象**：图、Repository 等放 `app.state`，在 `lifespan` 中初始化。
- **依赖注入**：FastAPI `Depends`，路由里不 new 共享对象。
- **仓储模式**：业务数据访问走 `repositories` 抽象 + Mock 实现，业务与工具解耦。

---

## 7. 安全与合规规范

1. **密钥**：开发阶段可用占位符 / 假 key 跑通流程；**真正的生产密钥绝不写死进代码、绝不提交 git**（上线前走 `.env`，`.env` 已在 `.gitignore` 忽略）。
2. **多租户隔离**：工具必须携带 `user_id` 做权限上下文，**模型绝不能越权查他人订单/数据**（Step 6.4）。
3. **敏感拦截**：输入输出经 `guard.py` 审核，Prompt Injection 防护、个人信息脱敏。
4. **话术红线**：就业承诺、诱导贷款等敏感话术必须拦截或转人工（Step 8.3）。

---

## 8. 测试与验证规范

- **pytest**：`asyncio_mode = "auto"`、`pythonpath = ["src"]`。
- **mock LLM**：图集成测试用 mock 模型，不依赖真实 API/网络。
- **验收**：每个阶段产出必须「可运行、可验证」，对应 `plan.md` 每步的「验证」栏。
- **提交前**：跑 `ruff check` + `mypy` + `python -m pytest` 全绿。

---

## 9. 工作流约定

1. **一次只敲一步**：代码在对话里逐段给出，敲完运行验证，通过后再进下一步。
2. **先懂为什么，再动手**：每步先读 `plan.md` 的「核心概念」。
3. **验证是硬标准**：跑不通过就停下来问，不要跳过。
4. **改动前先看 `plan.md`**：确认当前所处阶段，不要跳阶段、不要超前实现。
5. **回到数据流图**（plan.md 3.3）：每学完一个节点，回看数据流确认走到哪了。
