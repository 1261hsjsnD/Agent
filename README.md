# AI 职业规划与面试助手

一个面向求职场景的前后端项目。Vue 页面提供注册、登录、个人资料和对话，FastAPI 接收请求并通过 LangGraph 执行职业规划、岗位查询或模拟面试流程。

## 功能

- 根据用户资料推荐职业方向，生成分阶段的**职业发展计划**。
- 按岗位、城市和薪资要求**查询职位**，整理数据库中的匹配结果。
- 进行**模拟面试**，完成出题、收集回答和评价。
- 浏览简历模板，**上传 PDF 或 DOCX** 提取简历资料。
- 通过 SSE 流式返回**多轮对话**。Redis 管理会话及互斥锁，PostgreSQL 保存 LangGraph 检查点，ChromaDB 保存长期记忆。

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
| `POST /chat/create_session` | 创建或检查对话会话 |
| `GET /chat/chat` | 通过 SSE 返回对话结果 |
| `GET /resume/templates` | 列出简历模板 |
| `POST /resume/upload` | 上传 PDF 或 DOCX 简历 |

接口参数与响应以运行中的 Swagger 页面为准。

