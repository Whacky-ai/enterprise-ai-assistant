# 企业 AI 智能助手平台

基于 FastAPI + LangChain 的企业内部制度问答助手：**RAG 文档检索 + Agent 双工具（考勤查询 / 制度检索）+ 多轮会话记忆 + JWT 认证 + 接口限流 + SSE 流式输出**，支持 Docker 一键部署。

## 功能特性

- **RAG 检索**：Chroma 向量库 + `BAAI/bge-small-zh-v1.5` 中文向量模型（fastembed 本地推理，推理不花钱）
- **Agent 工具调用**：自动分流「考勤数据查询（SQLite）」与「制度文档检索」两类工具
- **多轮对话记忆**：Redis 热缓存 + MySQL 持久化，两级存储互为兜底
- **认证与限流**：JWT 登录（Bearer Token）、60 次/分钟限流
- **SSE 流式输出**
- **Docker Compose 一键部署**：FastAPI + MySQL + Redis 三容器

## 技术栈

FastAPI · LangChain · Chroma · fastembed · DeepSeek API · MySQL · Redis · JWT · Docker Compose

## 目录结构

```
app/
  chat.py          问答链路（普通 / 流式 / Agent 工具调用）
  rag.py           切片、入库、检索
  embedding.py     本地向量模型
  tools.py         考勤查询工具 + 制度检索工具
  session_store.py MySQL 会话持久化
  redis_cache.py   Redis 热缓存
  auth.py          JWT 签发/校验
  rate_limit.py    Redis 限流
  config.py        全局配置（全部从 .env 读取）
main.py            FastAPI 接口
static/index.html  聊天网页
docs/              知识库文档（差旅报销制度、考勤管理制度）
init.sql           MySQL 建表脚本
docker-compose.yml Docker 部署
```

## 快速开始（本地）

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量
cp .env.example .env      # 填入 DEEPSEEK_API_KEY、JWT_SECRET_KEY 等

# 3. 初始化数据（只跑一次）
python -m app.tools       # 创建考勤数据库 attendance.db
python -m app.rag         # 文档切片入库（首次会下载向量模型）

# 4. 启动
python -m uvicorn main:app --reload
```

打开 <http://127.0.0.1:8000/> ，用 `.env` 里的 `ADMIN_USERNAME / ADMIN_PASSWORD` 登录后提问。

## Docker 一键部署

```bash
mkdir -p chroma_data          # 挂载点：向量库目录
touch attendance.db           # 挂载点：考勤库文件（必须先建文件，否则 Docker 会建成目录）
docker compose up -d --build

# 首次部署初始化数据（进容器执行一次）
docker compose exec web python -m app.tools
docker compose exec web python -m app.rag
```

启动后访问 `http://<服务器公网IP>:8000/`。

## 环境变量（.env）

| 变量 | 说明 |
|---|---|
| `DEEPSEEK_API_KEY` | DeepSeek API Key |
| `DEEPSEEK_BASE_URL` | 默认 `https://api.deepseek.com` |
| `DEEPSEEK_MODEL` | 默认 `deepseek-chat` |
| `MYSQL_HOST` / `MYSQL_PORT` / `MYSQL_USER` / `MYSQL_PASSWORD` / `MYSQL_DB` | MySQL 连接（Docker 里由 compose 覆盖为服务名） |
| `REDIS_HOST` / `REDIS_PORT` | Redis 连接（Docker 里由 compose 覆盖为服务名） |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | 登录账号密码 |
| `JWT_SECRET_KEY` | JWT 签名密钥（必填，`openssl rand -hex 32` 生成） |
| `JWT_EXPIRE_MINUTES` | Token 有效期（默认 120 分钟） |

## 公网部署注意

- 上线前务必改掉 `ADMIN_PASSWORD` 默认值，并用 `openssl rand -hex 32` 生成新的 `JWT_SECRET_KEY`
- `.env` 不要提交到 git
- `docker compose` 中 MySQL / Redis 端口已绑定 `127.0.0.1`，公网无法访问；服务器防火墙只需开放 8000（或 Nginx 的 80/443）
