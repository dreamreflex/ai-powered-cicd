# 📘 FastAPI 企业级技术栈规范（V1.0）

---

# 1. 总体架构规范

## 1.1 架构模式（强制）

系统 MUST 采用：

> **三层架构（API / Service / Repository） + Infrastructure 分层**

原因：

* 保证可维护性与扩展性 ([GitHub][1])
* 避免业务逻辑污染 API 层 ([Medium][2])

---

## 1.2 项目结构（强制统一）

```text
app/
 ├── main.py

 ├── api/                # HTTP 层（仅路由）
 │    └── v1/

 ├── core/               # 配置/安全/依赖注入
 │    ├── config.py
 │    ├── security.py
 │    └── middleware.py

 ├── models/             # ORM模型（DB层）
 ├── schemas/            # DTO（Pydantic）

 ├── services/           # 业务逻辑（核心）
 ├── repositories/       # 数据访问抽象层

 ├── infra/              # 外部依赖封装
 │    ├── db/
 │    ├── redis/
 │    ├── etcd/
 │    ├── storage/
 │    └── mq/

 ├── auth/               # 认证系统
 ├── ai/                 # AI模块
 ├── tasks/              # 后台任务

 ├── observability/      # 日志/监控
 ├── limiter/            # 限流

 └── tests/
```

👉 该结构符合生产级 FastAPI 推荐结构（分层 + 模块化） ([Medium][3])

---

# 2. Web & Runtime 规范

## 2.1 Web 框架

| 组件            | 规范                       |
| ------------- | ------------------------ |
| Web Framework | FastAPI（必须）              |
| ASGI Server   | Uvicorn（开发）              |
| 生产运行          | Gunicorn + UvicornWorker |

👉 ASGI 是 FastAPI 标准运行模式 ([Render][4])

---

## 2.2 异步模型（强制）

* 所有 IO 操作 MUST 使用 async
* DB / Redis / HTTP / 文件 IO MUST async

👉 FastAPI 性能依赖 async IO ([Medium][5])

---

# 3. 数据层规范（必须支持）

## 3.1 数据库支持（强制）

| 类型         | 技术选型                  |
| ---------- | --------------------- |
| MySQL      | SQLAlchemy + aiomysql |
| PostgreSQL | SQLAlchemy + asyncpg  |
| MongoDB    | motor                 |
| Redis      | redis-py (async)      |
| ETCD       | etcd3                 |

---

## 3.2 Repository 模式（强制）

```python
class BaseRepository: ...

class UserRepo(BaseRepository): ...
```

规则：

* Service 层 MUST 不直接访问 DB
* 所有 DB 操作 MUST 通过 repository

---

## 3.3 分页规范（统一协议）

所有分页接口 MUST 返回：

```json
{
  "items": [],
  "total": 0,
  "page": 1,
  "page_size": 20
}
```

禁止使用：

* limit/offset 裸返回
* 非统一分页格式

---

# 4. 后台任务系统

## 4.1 任务系统分级（强制）

| 场景   | 技术             |
| ---- | -------------- |
| 轻量任务 | APScheduler    |
| 重任务  | Celery + Redis |

---

## 4.2 规范

* API 层禁止执行耗时任务
* 所有耗时操作 MUST 异步或任务队列

👉 避免阻塞请求线程 ([Medium][5])

---

# 5. AI 对话系统规范

## 5.1 架构（强制）

```text
API → AI Service → LLM Provider
             ↓
        Session Store
```

---

## 5.2 Session 存储（强制）

| 项目  | 规范                   |
| --- | -------------------- |
| 存储  | Redis                |
| Key | user_id + session_id |
| TTL | 必须支持                 |

---

## 5.3 数据结构

```json
{
  "session_id": "uuid",
  "user_id": "uuid",
  "messages": [],
  "context": {}
}
```

---

## 5.4 AI 框架

| 类型     | 技术                |
| ------ | ----------------- |
| LLM 接口 | OpenAI / 本地模型     |
| Agent  | LangChain         |
| 向量数据库  | pgvector / Milvus |

---

# 6. 文件系统规范

## 6.1 抽象接口（强制）

```python
class Storage:
    async def upload(...)
    async def download(...)
```

---

## 6.2 存储支持（必须）

| 类型    | 技术       |
| ----- | -------- |
| 本地    | aiofiles |
| S3    | boto3    |
| OSS   | oss2     |
| MinIO | S3兼容     |

---

## 6.3 规则

* 所有文件操作 MUST 通过 Storage 层
* 禁止业务层直接操作文件系统

---

# 7. 认证体系（强制）

## 7.1 密码算法

| 项目     | 规范         |
| ------ | ---------- |
| Hash算法 | Argon2（必须） |
| 禁止     | bcrypt     |

---

## 7.2 Token

| 类型            | 技术  |
| ------------- | --- |
| Access Token  | JWT |
| Refresh Token | JWT |

---

## 7.3 权限系统

| 类型   | 技术     |
| ---- | ------ |
| RBAC | Casbin |

---

## 7.4 微信小程序

必须支持：

* code → openid
* openid → 用户绑定
* JWT桥接

---

# 8. 可观测性（Observability）

## 8.1 日志

| 项目  | 技术       |
| --- | -------- |
| 日志库 | loguru   |
| 格式  | JSON（强制） |

---

## 8.2 Metrics

| 项目 | 技术         |
| -- | ---------- |
| 指标 | Prometheus |

---

## 8.3 Tracing

| 项目      | 技术            |
| ------- | ------------- |
| Tracing | OpenTelemetry |

---

## 8.4 错误追踪

| 项目    | 技术     |
| ----- | ------ |
| Error | Sentry |

---

# 9. 限流系统（强制）

## 9.1 实现

| 技术      | 说明        |
| ------- | --------- |
| slowapi | FastAPI限流 |
| Redis   | 分布式限流     |

---

## 9.2 策略

```text
用户级：100 req/min
IP级：200 req/min
```

---

# 10. 中间件规范

必须实现：

* Request ID
* Logging Middleware
* Auth Middleware
* CORS Middleware

---

# 11. 配置系统（强制）

使用：

* pydantic-settings

规则：

* 所有配置 MUST 从环境变量读取
* 禁止硬编码

---

# 12. 服务发现 & 配置中心

| 技术    | 用途   |
| ----- | ---- |
| ETCD  | 服务发现 |
| Redis | 配置缓存 |

---

# 13. 消息队列（企业必备）

| 技术               | 用途   |
| ---------------- | ---- |
| Kafka / RabbitMQ | 事件驱动 |

---

# 14. API 规范

## 14.1 路径规范

```text
/api/v1/users
/api/v1/orders
```

---

## 14.2 响应规范

```json
{
  "code": 0,
  "message": "ok",
  "data": {}
}
```

---

# 15. 部署规范

## 15.1 必须组件

| 组件   | 技术             |
| ---- | -------------- |
| 反向代理 | Nginx          |
| 容器化  | Docker         |
| 编排   | Kubernetes（推荐） |

---

## 15.2 架构

```text
Client
 ↓
Nginx
 ↓
FastAPI (多实例)
 ↓
DB / Redis / MQ
```

👉 标准生产架构（负载均衡 + 多实例） ([OneUptime][6])

---

# 16. 安全规范

必须实现：

* HTTPS
* JWT签名验证
* 输入校验（Pydantic）
* SQL注入防护（ORM）
* 限流防刷

---

# 17. 明确禁止事项（关键）

❌ 禁止在 API 层写业务逻辑
❌ 禁止直接访问数据库
❌ 禁止同步 IO
❌ 禁止使用 bcrypt
❌ 禁止未统一分页格式
❌ 禁止硬编码配置

[1]: https://github.com/fastapi-practices/fastapi-best-architecture?utm_source=chatgpt.com "fastapi-practices/fastapi-best-architecture: Enterprise-level ..."
[2]: https://medium.com/%40hadiyolworld007/the-fastapi-repo-pattern-and-folder-structure-you-actually-need-c5aa06c93436?utm_source=chatgpt.com "📁 The FastAPI Repo Pattern and Folder Structure You ..."
[3]: https://medium.com/%40kasimoluwasegun/fastapi-best-practices-for-production-apis-924676d5d134?utm_source=chatgpt.com "FastAPI Best Practices for Production APIs | by kasim Segun"
[4]: https://render.com/articles/fastapi-production-deployment-best-practices?utm_source=chatgpt.com "FastAPI production deployment best practices"
[5]: https://medium.com/%40abipoongodi1211/fastapi-best-practices-a-complete-guide-for-building-production-ready-apis-bb27062d7617?utm_source=chatgpt.com "FastAPI Best Practices: A Complete Guide for Building ..."
[6]: https://oneuptime.com/blog/post/2026-01-26-fastapi-production-ready/view?utm_source=chatgpt.com "How to Build Production-Ready FastAPI Applications"
