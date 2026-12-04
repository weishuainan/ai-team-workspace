# AI Team Workspace

一个可自托管、支持多模型的 AI 产品协作工作台。把需求澄清、用户洞察、MRD、方案设计、UX、PRD 和质量评审组织成可编排的多 Agent 工作流。

![AI Team Workspace](frontend/public/ai-team-logo.png)

## 特性

- **可配置账号体系**：支持本地注册登录、仅 SSO，或两者并存；公开注册可单独关闭。
- **通用 OIDC SSO**：通过 OpenID Connect Discovery 接入 Keycloak、Authentik、Okta、Auth0、Microsoft Entra ID、Google Workspace 等标准身份提供方。
- **多模型网关**：支持 OpenAI Responses、OpenAI Chat Completions、Azure OpenAI、Anthropic、Gemini、Ollama，以及 OpenAI-compatible 服务。
- **广泛模型兼容**：可连接 DeepSeek、通义千问、Kimi、智谱 GLM、MiniMax、OpenRouter、Groq、Together、Mistral、xAI、SiliconFlow、vLLM、LM Studio 等。
- **多 Agent 工作流**：内置需求澄清、洞察、MRD、方案、UX、PRD、评审 Agent，也可以创建自定义 Agent。
- **可视化 DAG 编排**：支持阶段依赖、并行任务、成员和审核人配置。
- **Skill 资产库**：以 `SKILL.md` 为入口上传和复用 Skill 文件夹。
- **项目知识上下文**：支持文本、Markdown、CSV、JSON、YAML、PDF、DOCX、PPTX、XLSX 文件。
- **用户级模型配置**：每个用户可独立设置模型、接口地址和 API Key；密钥在服务端加密保存。
- **完全自托管**：支持 SQLite、PostgreSQL 和 MySQL，不依赖内部服务。

## 一句话看懂 AI Team

从一个模糊的业务问题出发，通过可编排的多 Agent 协作，产出可审核、可追溯、可继续进入下一阶段的需求文档。

AI Team 不是把更多 Agent 塞进聊天窗口，而是把项目目标、协作成员、参考资料、Agent 执行、人工审核和版本化产出组织成一个可持续运转的人机协作闭环：

- **Context 连续**：项目目标、上传资料和已确认产出会进入后续任务的输入快照，无需每轮重新解释背景。
- **协作可编排**：DAG 画布支持阶段依赖、多 Agent 串并行、成员参与和审核人配置。
- **结果可治理**：正式任务产生版本化 Artifact，只有经人工确认的版本才会进入 Shared Context。

### 两种 Agent 交互的边界

- 工作台中的 `@Agent` 适合即时讨论、补充信息和追问，不会主动改变项目状态。
- “任务与流程”中显式执行的正式任务会保存输入快照、运行记录和 Artifact，并进入人工审核。
- 上游结论变更后，系统会生成 Context 影响项，由人决定接受或拒绝，避免下游静默沿用过期假设。

## 5 分钟体验路径

如果你想从零开始，可以以“新用户 7 日留存优化”为示例：注册后未形成持续使用，希望定位关键流失环节，并形成可评审的方案与 PRD。

1. 在首页点击“创建协作项目”，填写项目名称、核心问题、目标和背景，选择默认流程进入项目。
2. 在工作台补充业务背景，尝试输入 `@需求澄清 Agent 帮我看下还有什么需要澄清的`。
3. 进入“任务与流程”，在当前可执行阶段点击“执行任务”。也可先到“文件与产出”上传访谈纪要或数据摘要。
4. 在“文件与产出”中打开新生成的 Artifact，选择“确认通过并进入下一阶段”；如果内容不完整，可选择“要求修改”。
5. 对已确认阶段选择“更新此阶段”生成新版本，再进入“Context 变更”查看对下游阶段的影响。
6. 可选：打开“编辑画布”调整阶段依赖、参与成员、审核人和 Agent，或在“Agent 与 Skill”中查看和维护能力配置。

## 能力地图

| 协作层 | 可用能力 |
| --- | --- |
| 项目与讨论 | 创建项目，维护问题、目标和背景，支持成员协作、`@成员`、`@Agent` 和流式即时回复。 |
| 证据与 Context | 上传并解析常见办公文档，将资料作为正式任务的只读输入，维护 Shared Context 并评估变更影响。 |
| 流程与交付 | DAG 画布、节点依赖、拖拽、自动排版、多 Agent 串并行、阶段审核人与正式任务运行记录。 |
| 专业 Agent | 内置需求澄清、需求洞察、MRD、方案设计、交互设计、PRD 和质量评审 Agent。 |
| 能力资产 | Agent 配置、模型健康检查、Skill 上传、绑定、排序、停用和版本保留。 |

## 扩展 Agent 与 Skill

你可以新建一个“竞品研究 Agent”，挂载对应 Skill，再把它加入任意项目阶段。这种扩展通过配置完成，无需修改固定流程代码。

Agent 可使用 `IDENTITY.md`、`SOUL.md` 和 `AGENT.md` 管理角色定义。每次配置修改都会形成新版本：后续任务使用新配置，历史任务仍保留原始输入快照。Skill 以包含 `SKILL.md` 的文件夹为标准包，可上传、绑定给多个 Agent，并按顺序组合。

## 真实能力边界

项目、任务、产出、审批与 Context 都由真实系统状态驱动。正式任务会保存运行状态、输入快照和产出版本；模型调用异常会明确记录为失败，需要人工检查后重试。

当前版本聚焦“从问题澄清到 PRD”的人机协作闭环，不默认允许 Agent 越权决策，也不将自动发布上线、通用工具调用或无限多轮自主推理视为已实现能力。人始终负责确认事实并掌握流程推进权。

## 界面与架构

```text
Browser (React + Vite)
        │
        ▼
FastAPI ── Local Account / OIDC SSO / Project / Workflow / Skill APIs
        │
        ├── Model Gateway
        │   ├── OpenAI Responses / Chat Completions
        │   ├── Azure OpenAI
        │   ├── Anthropic Messages
        │   ├── Gemini GenerateContent
        │   ├── Ollama Chat
        │   └── OpenAI-compatible providers
        │
        └── SQLite / PostgreSQL / MySQL
```

## 快速开始

### 使用 Docker Compose（推荐）

```bash
cp .env.example .env
```

至少修改 `.env` 中的三个值：

```dotenv
POSTGRES_PASSWORD=change-this-database-password
JWT_SECRET=change-this-to-at-least-32-random-characters
MODEL_CONFIG_ENCRYPTION_KEY=change-this-to-another-32-character-secret
```

启动：

```bash
docker compose up -d --build
```

打开 <http://localhost:3000>。默认使用 PostgreSQL 持久化数据和本地注册登录。

### 本地开发

### 环境要求

- Python 3.11+
- Node.js 18+
- npm 9+

### 1. 启动后端

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

至少修改以下密钥：

```dotenv
JWT_SECRET=replace-with-a-long-random-secret
MODEL_CONFIG_ENCRYPTION_KEY=replace-with-another-long-random-secret
```

启动服务：

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

后端健康检查：<http://localhost:8000/health>

API 文档：<http://localhost:8000/docs>

### 2. 启动前端

```bash
cd frontend
npm install
VITE_API_BASE_URL=http://localhost:8000/api/v1 npm run dev
```

打开 <http://localhost:5173>，注册账号后即可使用。

### 3. 配置认证

认证模式由 `AUTH_MODE` 控制：

| 值 | 行为 |
| --- | --- |
| `local` | 只使用本地账号。 |
| `oidc` | 只使用组织 SSO。 |
| `mixed` | 同时显示 SSO 和本地账号登录。 |

本地账号可进一步设置：

```dotenv
AUTH_MODE=local
LOCAL_LOGIN_ENABLED=1
LOCAL_REGISTRATION_ENABLED=1
```

关闭公开注册时，将 `LOCAL_REGISTRATION_ENABLED=0`。

#### 配置 OIDC SSO

在身份提供方中创建一个 Web/OIDC Client，登录回调地址设为：

```text
https://your-domain.example/auth/oidc/callback
```

然后配置：

```dotenv
AUTH_MODE=mixed
OIDC_PROVIDER_NAME=Company SSO
OIDC_ISSUER=https://id.example.com/realms/company
OIDC_CLIENT_ID=ai-team-workspace
OIDC_CLIENT_SECRET=replace-with-client-secret
OIDC_REDIRECT_URI=https://your-domain.example/auth/oidc/callback
OIDC_ALLOWED_EMAIL_DOMAINS=example.com
OIDC_AUTO_CREATE_USERS=1
OIDC_AUTO_LINK_BY_EMAIL=0
```

`OIDC_ISSUER` 默认通过 `/.well-known/openid-configuration` 自动发现授权、Token 和用户信息端点。如果你的提供方使用特殊发现地址，可直接设置 `OIDC_DISCOVERY_URL`。

SSO 账号默认使用 `sub` 作为稳定外部身份，并读取 `preferred_username`、`email`、`name` 和 `picture`。可通过 `OIDC_USERNAME_CLAIM`、`OIDC_EMAIL_CLAIM` 和 `OIDC_NAME_CLAIM` 修改映射。

> `OIDC_AUTO_LINK_BY_EMAIL=1` 会将首次 SSO 登录关联到相同邮箱的本地账号。只有在信任 IdP 已验证邮箱时才应开启。

### 4. 配置模型

登录后进入：

```text
Agent 与 Skill → 模型连接
```

选择接口协议，填写 Base URL、模型名称和 API Key，然后点击“测试连接”。API Key 不会返回给浏览器。

也可以通过后端环境变量提供默认模型：

```dotenv
MODEL_PROVIDER=openai_responses
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_API_KEY=sk-...
MODEL_NAME=gpt-5-mini
MODEL_API_VERSION=
```

`MODEL_PROVIDER` 可选值：

| 值 | 协议 |
| --- | --- |
| `openai_responses` | OpenAI Responses API |
| `openai_chat` | OpenAI Chat Completions |
| `openai_compatible` | OpenAI-compatible Chat Completions |
| `azure_openai` | Azure OpenAI |
| `anthropic` | Anthropic Messages API |
| `gemini` | Google Gemini GenerateContent |
| `ollama` | Ollama Chat API |

## 数据库

未设置 `DATABASE_URL` 时使用本地 SQLite。生产环境建议使用 PostgreSQL：

```dotenv
DATABASE_URL=postgresql://user:password@localhost:5432/ai_team
```

MySQL 示例：

```dotenv
DATABASE_URL=mysql://user:password@localhost:3306/ai_team
```

启动时会自动创建表，并兼容升级已有数据库字段。

## 测试与构建

后端：

```bash
cd backend
python3 -m unittest discover -s tests -v
```

前端：

```bash
cd frontend
npm run lint
npm run build
```

## 目录结构

```text
.
├── backend/
│   ├── app/main.py           # FastAPI、账号、项目与工作流
│   ├── app/model_gateway.py  # 多模型协议适配层
│   ├── data/                 # 内置 Agent 与 Skill
│   └── tests/                # 后端测试
├── frontend/
│   ├── src/main.tsx          # React 应用
│   └── src/*.css             # 界面样式
└── README.md
```

## 安全说明

- 生产环境必须设置稳定且不同的 `JWT_SECRET` 与 `MODEL_CONFIG_ENCRYPTION_KEY`。
- 生产环境使用 `APP_ENV=production`、HTTPS 和 `COOKIE_SECURE=1`；服务会拒绝明显的默认密钥。
- CORS 只允许 `CORS_ORIGINS` 显式列出的前端来源。
- 不要提交 `.env`、数据库文件、模型密钥或构建产物。
- 面向公网部署时，建议在反向代理层启用 HTTPS、请求限流和安全响应头。
- 用户提供的模型 Base URL 会由后端访问；多租户部署应额外配置网络出口和 SSRF 防护策略。

## 贡献

欢迎提交 Issue 和 Pull Request。请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)、[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) 和 [SECURITY.md](SECURITY.md)。GitHub Actions 会自动运行后端测试、前端类型检查和生产构建。

## License

[MIT](LICENSE)
