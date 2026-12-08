# AI 职业规划与面试助手

一个面向求职场景的前后端项目。Vue 页面提供注册、登录、个人资料和对话，FastAPI 接收请求并通过 LangGraph 执行职业规划、岗位查询或模拟面试流程。

## 功能

- 根据用户资料推荐职业方向，生成分阶段的**职业发展计划**。
- 按岗位、城市和薪资要求**查询职位**，整理数据库中的匹配结果。
- 进行**模拟面试**，完成出题、收集回答和评价。
- 浏览简历模板，**上传 PDF 或 DOCX** 提取简历资料。
- 通过 SSE 流式返回**多轮对话**。Redis 管理会话及互斥锁，PostgreSQL 保存 LangGraph 检查点，ChromaDB 保存长期记忆。

## 业务流程

### 从注册到对话

1. 用户在前端输入邮箱。后端通过 SMTP 发送验证码，并把验证码存入 Redis。验证通过后返回一次性注册凭证，创建账号时校验并消费凭证，将密码的 bcrypt 哈希写入 PostgreSQL 的 `student` 表。
2. 登录接口校验邮箱和密码，返回用户 ID、邮箱和姓名。进入聊天页后，前端调用 `POST /chat/create_session` 创建或确认会话，保存返回的 `session_id`。
3. 发送消息时，前端调用 `GET /chat/chat`，传入问题、用户 ID、会话 ID 和邮箱。后端校验会话归属，用 Redis 锁控制同一会话的并发处理。
4. 后端把本轮用户消息写入窗口记忆，并读取历史摘要、长期记忆和能力画像组装上下文。LangGraph 使用 `session_id` 作为 `thread_id`，从 PostgreSQL 检查点延续对话状态。
5. `main_manager` 检查 `current_domain`。有正在进行的业务时，直接进入对应的管理节点，例如继续上一轮面试。空闲时，`intent` 结合当前输入和最近消息识别意图。
6. 业务节点通过 SSE 返回模型文字或固定提示。前端逐段追加内容，收到 `done` 后结束本轮。后端保存累计的模型答复，并提交后台记忆更新任务。

```mermaid
flowchart TD
    A[Vue 对话页面] --> B[创建或复用会话]
    B --> C[发送消息到 FastAPI]
    C --> D[Redis 会话校验与加锁]
    D --> E[读取记忆并组装上下文]
    E --> F{LangGraph 是否有进行中的业务}
    F -->|有| G[继续当前业务]
    F -->|空闲| H[识别消息意图]
    H --> I[职业规划 / 模拟面试 / 岗位查询 / 普通聊天]
    G --> J[通过 SSE 返回本轮结果]
    I --> J
    J --> K[保存本轮答复并调度记忆更新]
```

### 四条对话分支

| 分支 | 实际处理 | 多轮如何衔接 |
| --- | --- | --- |
| 职业规划 | 读取用户专业、年级和目标岗位。缺少专业或年级时提示完善资料；缺少目标岗位时，先按专业推荐候选岗位。确定目标后，结合年级、项目经历与岗位资料生成计划。 | 推荐后结束当前轮，保留规划状态。下一轮识别所选岗位，再进入计划生成。 |
| 模拟面试 | 识别目标岗位、科目和题数。默认 5 题，可在 1 至 50 题内调整。按科目逐道从题库取题，排除本次已出题目，收集回答后进行整体评价。 | 条件不足时追问。每出一题等待一轮回答；达到题数或题库用尽后生成报告。提供邮箱时，评价流程还会尝试更新用户的面试能力画像。 |
| 岗位查询 | 从对话提取岗位、城市和薪资范围。岗位方向映射到数据库已有名称；先按岗位与城市查询，再按薪资条件筛选和排序，最多取前 15 条交给模型整理报告。 | 缺岗位时先追问，后续一轮补充。查询完成后结束岗位搜索状态。 |
| 普通聊天 | 结合本轮问题与上下文生成回答。 | 一轮结束后回到空闲，下一条消息可重新识别意图。 |

### 状态和记忆

| 数据 | 存放位置 | 读写时机 |
| --- | --- | --- |
| 会话归属和锁 | Redis | 开始聊天前校验归属，同一会话同时只执行一条请求。 |
| 窗口记忆 | Redis | 收到问题、生成答复后各写入一条消息。默认保留最近 10 条消息，滑动过期时间为 24 小时。 |
| LangGraph 检查点 | PostgreSQL | 按 `session_id` 保存节点状态，下一轮可以接着完成岗位确认、答题等操作。 |
| 对话摘要 | PostgreSQL | 后台按 `SUMMARY_INTERVAL` 累计消息数触发摘要更新，按会话保存。 |
| 长期记忆 | ChromaDB | 后台每累计 6 条消息触发一次长期信息提取。新问题会按用户标识检索相关内容，默认取 3 条。 |
| 能力画像 | PostgreSQL | 构建对话上下文时按邮箱读取。模拟面试评价可更新 `student` 表的能力字段。 |

摘要和长期记忆提取使用配置的本地 Ollama 模型。窗口记忆和检查点支撑本轮及下一轮状态，摘要和长期记忆在响应后后台更新。

### 简历和资料

- 模板接口扫描 `backen/storage/resumes/`，按同名文件配对下载文档和可预览的 PDF。
- 上传接口接收 PDF 或 DOCX，并要求提供邮箱。PDF 提取文字层，DOCX 读取正文和表格。
- 提取文本最多取前 6,000 字符，交给在线模型按 `ResumeProfile` 提取技能、证书、项目和实习等字段。
- 后端调用保存函数，按邮箱向 PostgreSQL 的 `student` 表写入简历字段，然后把提取结果返回给前端。资料页通过单独的资料接口查询或更新用户信息。

核心入口可从 [对话页面](frontend/src/components/Chat.vue)、[对话 API](backen/api/v1/chat.py)、[LangGraph 编排](backen/agent/graph/graph.py) 和 [简历服务](backen/services/resume_service.py) 继续阅读。

## 目录

```text
backen/               Python 后端（目录名与仓库一致）
├── main.py           FastAPI 入口与服务初始化
├── api/              登录注册、对话、个人资料和简历接口
├── agent/            LangGraph 工作流、节点、提示词和记忆
├── db/               数据库连接与查询
├── services/         用户、会话和简历业务逻辑
└── storage/          模板和本地存储目录
frontend/             Vue 3 + Vite 页面
```

## 本地运行

### 1. 准备后端服务

准备 Python 环境、PostgreSQL、MySQL 和 Redis。后端启动时会初始化 LangGraph 检查点表，岗位、用户等业务表需要提前准备。当前仓库有前端依赖锁文件，后端尚缺依赖清单和业务数据库初始化脚本，完整启动需要现有的后端环境和数据库结构。

在 `backen/.env` 按本地环境配置连接信息。可以从以下配置组核对变量名。

| 用途 | 环境变量 |
| --- | --- |
| 百炼在线模型 | `DASHSCOPE_API_KEY`、`MODEL_LINE_NAME`、`OPENAI_API_BASE` |
| 本地 Ollama 模型 | `OLLAMA_BASE_URL`、`OLLAMA_MODEL_NAME` |
| PostgreSQL | `POSTGRESQL_URL`、`POSTGRESQL_HOST`、`POSTGRESQL_PORT`、`POSTGRESQL_DATABASE`、`POSTGRESQL_USER`、`POSTGRESQL_PASSWORD` |
| MySQL | `MYSQL_HOST`、`MYSQL_PORT`、`MYSQL_DATABASE`、`MYSQL_USER`、`MYSQL_PASSWORD` |
| Redis 与会话 | `REDIS_HOST`、`REDIS_PORT`、`REDIS_DB`、`REDIS_PASSWORD`、`SESSION_TTL` |
| 记忆更新 | `WINDOW_MEMORY_ROUNDS`、`WINDOW_MEMORY_TIME`、`SUMMARY_INTERVAL` |
| ChromaDB | `CHROM_PATH`（代码中的实际变量名） |
| 邮箱注册 | `SENDER_EMAIL`、`SENDER_EMAIL_PASSWORD`、`SMTP_HOST`、`SMTP_PORT` |

模型密钥和数据库口令保存在本地环境变量中。`OPENAI_API_BASE` 填写与密钥匹配的百炼 OpenAI 兼容地址。`CHROM_PATH` 推荐指向独立的本地目录。

### 2. 启动后端

从项目根目录执行以下命令。启动后可通过 `http://localhost:8080/docs` 查看接口。

```powershell
cd backen
python -m uvicorn main:app --host 127.0.0.1 --port 8080
```

### 3. 启动前端

在另一个终端从项目根目录执行。Vite 依赖要求 Node.js 20.19+（20.x）或 22.12+，开发页面地址为 `http://localhost:5174`。

```powershell
cd frontend
npm ci
npm run dev
```

前端默认请求 `http://localhost:8080/`，后端 CORS 已允许 `http://localhost:5174`。修改端口时请同步修改 `frontend/src/main.js`、`frontend/vite.config.js` 和 `backen/main.py` 中对应配置。

## 主要接口

| 接口 | 用途 |
| --- | --- |
| `POST /login/register` | 发送邮件验证码 |
| `GET /login/check` | 校验验证码并获取一次性凭证 |
| `POST /login/create` | 使用凭证创建账号 |
| `POST /login/login` | 登录并获取用户标识 |
| `POST /chat/create_session` | 创建或检查对话会话 |
| `GET /chat/chat` | 通过 SSE 返回对话结果 |
| `GET /resume/templates` | 列出简历模板 |
| `POST /resume/upload` | 上传 PDF 或 DOCX 简历 |

接口参数与响应以运行中的 Swagger 页面为准。

