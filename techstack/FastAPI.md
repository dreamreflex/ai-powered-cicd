# FastAPI 企业级技术规范（AI Agent 构建版 V2.0）

本文档用于指导 AI 智能体或工程师从零构建一个可维护、可测试、可部署的企业级 FastAPI 项目。文档中的 `MUST` 为强制要求，`SHOULD` 为推荐要求，`MAY` 为可选要求。

## 0. 目标与边界

### 0.1 交付目标

AI 智能体看完本文档后，MUST 能够生成一个完整项目，至少包含：

1. FastAPI 应用入口、路由、服务、仓储、模型、Schema、统一响应。
2. uv 项目管理体系：`pyproject.toml`、`uv.lock`、依赖分组、运行脚本。
3. 异步数据库访问：SQLAlchemy 2.x Async + Alembic。
4. Redis、任务队列、文件存储、AI Provider 的可插拔接口。
5. 认证授权：JWT、Argon2、RBAC 扩展点。
6. 企业级工程规范：配置、异常、日志、链路追踪、限流、安全、测试、CI、Docker。
7. 示例业务模块：`users` 模块，覆盖 API -> Service -> Repository -> DB 全链路。

### 0.2 技术基线

| 类别 | 规范 |
| --- | --- |
| Python | 3.12+ |
| 包管理 | uv |
| Web 框架 | FastAPI |
| ASGI | Uvicorn；生产使用 Gunicorn + Uvicorn Worker |
| 数据库 ORM | SQLAlchemy 2.x Async |
| 数据迁移 | Alembic |
| DTO / 校验 | Pydantic v2 |
| 配置 | pydantic-settings |
| 密码哈希 | Argon2 |
| HTTP Client | httpx AsyncClient |
| 测试 | pytest + pytest-asyncio + httpx |
| 代码质量 | ruff + mypy |
| 容器化 | Docker |

---

## 1. 架构规范

### 1.1 分层架构（强制）

系统 MUST 采用：

```text
API Layer -> Service Layer -> Repository Layer -> Infrastructure Layer
```

职责边界：

| 分层 | 职责 | 禁止事项 |
| --- | --- | --- |
| API | 路由声明、请求参数接收、依赖注入、响应返回 | 禁止写业务逻辑、禁止直接访问数据库 |
| Service | 业务规则、事务编排、跨仓储协作、领域校验 | 禁止依赖 FastAPI Request/Response |
| Repository | 数据访问、查询封装、持久化细节 | 禁止处理业务规则 |
| Infrastructure | DB、Redis、MQ、Storage、LLM、第三方 API 封装 | 禁止把具体 SDK 泄漏到业务层 |

AI 智能体生成代码时，MUST 先建立分层目录，再实现业务代码。

### 1.2 模块化项目结构（强制）

```text
.
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py
│   │       └── users.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── exceptions.py
│   │   ├── logging.py
│   │   ├── middleware.py
│   │   ├── responses.py
│   │   └── security.py
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── session.py
│   │   └── migrations/
│   ├── models/
│   │   ├── __init__.py
│   │   └── user.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── common.py
│   │   └── user.py
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── user.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── user.py
│   ├── infra/
│   │   ├── __init__.py
│   │   ├── redis.py
│   │   ├── storage.py
│   │   ├── mq.py
│   │   ├── http_client.py
│   │   └── llm.py
│   ├── tasks/
│   │   ├── __init__.py
│   │   ├── scheduler.py
│   │   └── celery_app.py
│   └── observability/
│       ├── __init__.py
│       ├── metrics.py
│       └── tracing.py
├── tests/
│   ├── conftest.py
│   └── test_users.py
├── alembic.ini
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── uv.lock
├── .env.example
├── .gitignore
└── README.md
```

规则：

1. 通用能力放在 `core/` 或 `infra/`。
2. 业务模型放在 `models/`、`schemas/`、`repositories/`、`services/`。
3. API 版本 MUST 使用 `/api/v1` 前缀。
4. 新增业务模块时 MUST 同时新增 router、schema、repository、service、test。

---

## 2. uv 项目管理体系

uv 是本项目唯一 Python 项目管理工具。依赖声明以 `pyproject.toml` 为准，锁定结果以 `uv.lock` 为准。根据 uv 官方文档，`uv run` 会在执行前检查 lockfile 与环境同步状态，`uv sync` 会基于锁文件同步项目环境。

### 2.1 初始化命令

```bash
uv init --app --python 3.12
uv add fastapi "uvicorn[standard]" gunicorn pydantic-settings
uv add sqlalchemy alembic asyncpg aiomysql redis httpx
uv add argon2-cffi pyjwt python-multipart email-validator
uv add loguru prometheus-client opentelemetry-api opentelemetry-sdk sentry-sdk
uv add --dev pytest pytest-asyncio pytest-cov ruff mypy httpx
uv lock
uv sync
```

### 2.2 依赖分组规范

`dependencies` 只放运行期必需依赖。测试、格式化、类型检查工具 MUST 放入 dev 组。

推荐 `pyproject.toml`：

```toml
[project]
name = "fastapi-enterprise-app"
version = "0.1.0"
description = "Enterprise FastAPI application"
requires-python = ">=3.12"
dependencies = [
  "fastapi>=0.115.0",
  "uvicorn[standard]>=0.34.0",
  "gunicorn>=23.0.0",
  "pydantic-settings>=2.8.0",
  "sqlalchemy>=2.0.0",
  "alembic>=1.14.0",
  "asyncpg>=0.30.0",
  "aiomysql>=0.2.0",
  "redis>=5.2.0",
  "httpx>=0.28.0",
  "argon2-cffi>=23.1.0",
  "pyjwt>=2.10.0",
  "loguru>=0.7.0",
  "prometheus-client>=0.21.0",
  "opentelemetry-api>=1.29.0",
  "opentelemetry-sdk>=1.29.0",
  "sentry-sdk[fastapi]>=2.20.0"
]

[dependency-groups]
dev = [
  "pytest>=8.3.0",
  "pytest-asyncio>=0.25.0",
  "pytest-cov>=6.0.0",
  "ruff>=0.9.0",
  "mypy>=1.14.0",
  "httpx>=0.28.0"
]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "ASYNC", "S"]
ignore = ["S101"]

[tool.mypy]
python_version = "3.12"
strict = true
plugins = ["pydantic.mypy"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]
addopts = "-q --cov=app --cov-report=term-missing"
```

### 2.3 常用命令

| 场景 | 命令 |
| --- | --- |
| 同步环境 | `uv sync` |
| CI 冻结同步 | `uv sync --frozen` |
| 运行 API | `uv run uvicorn app.main:app --reload` |
| 运行测试 | `uv run pytest` |
| 代码检查 | `uv run ruff check .` |
| 代码格式化 | `uv run ruff format .` |
| 类型检查 | `uv run mypy app` |
| 新增依赖 | `uv add package-name` |
| 新增开发依赖 | `uv add --dev package-name` |
| 升级单个依赖 | `uv lock --upgrade-package package-name` |

### 2.4 依赖治理规则

1. MUST 提交 `pyproject.toml` 和 `uv.lock`。
2. MUST 使用 `uv add` / `uv remove` 修改依赖，禁止手工只改 `uv.lock`。
3. CI MUST 使用 `uv sync --frozen`，防止依赖漂移。
4. Docker 构建 SHOULD 先复制 `pyproject.toml` 和 `uv.lock`，再执行依赖安装，以利用镜像缓存。
5. 禁止同时混用 Poetry、Pipenv、requirements.txt 作为主依赖源。

---

## 3. 企业级编码规范

### 3.1 Python 编码规范

1. MUST 使用类型注解，公共函数禁止缺失参数和返回值类型。
2. MUST 使用 Pydantic Schema 表达 API 输入输出。
3. MUST 使用 `datetime.UTC` 或 timezone-aware datetime，禁止 naive datetime。
4. MUST 使用 `UUID` 表达主键或外部可见 ID。
5. MUST 使用枚举表达有限状态，禁止魔法字符串散落在业务代码中。
6. MUST 使用结构化日志，禁止 `print()`。
7. MUST 小函数、小类、单一职责，单个函数 SHOULD 不超过 60 行。
8. 禁止在业务代码中吞异常：`except Exception: pass`。
9. 禁止在 API 层直接拼装 SQL 或直接调用 SDK。
10. 禁止把密码、Token、密钥写入代码、日志、测试快照。

### 3.2 命名规范

| 对象 | 规范 | 示例 |
| --- | --- | --- |
| 文件 / 模块 | snake_case | `user_service.py` |
| 类 | PascalCase | `UserService` |
| 函数 / 变量 | snake_case | `get_user_by_id` |
| 常量 | UPPER_SNAKE_CASE | `ACCESS_TOKEN_EXPIRE_MINUTES` |
| API 路径 | kebab-case 或复数资源 | `/api/v1/users` |
| 数据库表 | snake_case 复数 | `users` |

### 3.3 分层调用规则

允许：

```text
api -> service -> repository -> db
service -> infra
service -> other service
```

禁止：

```text
api -> repository
api -> db
repository -> service
model -> service
infra -> api
```

### 3.4 事务规范

1. 事务边界 SHOULD 放在 Service 层。
2. Repository 只负责 `add`、`select`、`update`、`delete`，不自行 `commit`。
3. 一个请求涉及多个 Repository 时，MUST 由 Service 统一提交或回滚。
4. 查询接口禁止开启不必要事务。

---

## 4. 配置系统

所有配置 MUST 从环境变量读取，禁止硬编码。

`.env.example`：

```dotenv
APP_NAME=fastapi-enterprise-app
APP_ENV=local
APP_DEBUG=true
APP_SECRET_KEY=change-me

DATABASE_URL=postgresql+asyncpg://app:app@localhost:5432/app
REDIS_URL=redis://localhost:6379/0

ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

SENTRY_DSN=
```

`app/core/config.py`：

```python
from functools import lru_cache
from typing import Literal

from pydantic import AnyUrl, Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    app_name: str = "fastapi-enterprise-app"
    app_env: Literal["local", "dev", "test", "staging", "prod"] = "local"
    app_debug: bool = False
    app_secret_key: str = Field(min_length=32)

    database_url: str
    redis_url: str = "redis://localhost:6379/0"

    access_token_expire_minutes: int = 30
    refresh_token_expire_days: int = 7

    sentry_dsn: AnyUrl | None = None


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

---

## 5. API 规范

### 5.1 路径规范

```text
GET    /api/v1/users
POST   /api/v1/users
GET    /api/v1/users/{user_id}
PATCH  /api/v1/users/{user_id}
DELETE /api/v1/users/{user_id}
```

规则：

1. URL MUST 使用名词复数。
2. API MUST 带版本号。
3. 查询条件使用 query 参数。
4. 创建使用 POST，部分更新使用 PATCH。

### 5.2 统一响应

所有业务响应 MUST 使用：

```json
{
  "code": "OK",
  "message": "ok",
  "data": {}
}
```

`app/core/responses.py`：

```python
from typing import Generic, TypeVar

from pydantic import BaseModel

T = TypeVar("T")


class ApiResponse(BaseModel, Generic[T]):
    code: str = "OK"
    message: str = "ok"
    data: T | None = None


def ok(data: T | None = None) -> ApiResponse[T]:
    return ApiResponse(data=data)
```

### 5.3 分页协议

所有分页接口 MUST 返回：

```json
{
  "items": [],
  "total": 0,
  "page": 1,
  "page_size": 20
}
```

`app/schemas/common.py`：

```python
from typing import Generic, TypeVar

from pydantic import BaseModel, Field

T = TypeVar("T")


class PageQuery(BaseModel):
    page: int = Field(default=1, ge=1)
    page_size: int = Field(default=20, ge=1, le=100)

    @property
    def offset(self) -> int:
        return (self.page - 1) * self.page_size


class PageResult(BaseModel, Generic[T]):
    items: list[T]
    total: int
    page: int
    page_size: int
```

---

## 6. 异常处理规范

### 6.1 业务异常

`app/core/exceptions.py`：

```python
class AppError(Exception):
    code = "APP_ERROR"
    status_code = 400
    message = "application error"

    def __init__(self, message: str | None = None, code: str | None = None) -> None:
        self.message = message or self.message
        self.code = code or self.code
        super().__init__(self.message)


class NotFoundError(AppError):
    code = "NOT_FOUND"
    status_code = 404
    message = "resource not found"


class UnauthorizedError(AppError):
    code = "UNAUTHORIZED"
    status_code = 401
    message = "unauthorized"
```

### 6.2 全局异常注册

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

from app.core.exceptions import AppError


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppError)
    async def handle_app_error(_: Request, exc: AppError) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"code": exc.code, "message": exc.message, "data": None},
        )
```

规则：

1. 业务可预期错误 MUST 抛出 `AppError` 子类。
2. 未知异常 MUST 记录日志并返回统一 500 响应。
3. 生产环境禁止把 traceback 返回给客户端。

---

## 7. 数据层规范

### 7.1 数据库支持

| 类型 | 技术选型 |
| --- | --- |
| PostgreSQL | SQLAlchemy Async + asyncpg |
| MySQL | SQLAlchemy Async + aiomysql |
| MongoDB | motor，可选 |
| Redis | redis-py asyncio |
| ETCD | 用于服务发现或配置中心，可选 |

默认 SHOULD 使用 PostgreSQL。需要向量检索时 SHOULD 使用 PostgreSQL + pgvector 或 Milvus。

### 7.2 SQLAlchemy 基础设施

`app/db/base.py`：

```python
from datetime import UTC, datetime
from uuid import UUID, uuid4

from sqlalchemy import DateTime
from sqlalchemy.dialects.postgresql import UUID as PG_UUID
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class TimestampMixin:
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=lambda: datetime.now(UTC),
        nullable=False,
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=lambda: datetime.now(UTC),
        onupdate=lambda: datetime.now(UTC),
        nullable=False,
    )


class UUIDPrimaryKeyMixin:
    id: Mapped[UUID] = mapped_column(PG_UUID(as_uuid=True), primary_key=True, default=uuid4)
```

`app/db/session.py`：

```python
from collections.abc import AsyncGenerator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

from app.core.config import get_settings

settings = get_settings()

engine = create_async_engine(
    settings.database_url,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
)

AsyncSessionLocal = async_sessionmaker(
    bind=engine,
    autoflush=False,
    expire_on_commit=False,
)


async def get_db_session() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        yield session
```

### 7.3 Repository 基类

`app/repositories/base.py`：

```python
from typing import Generic, TypeVar
from uuid import UUID

from sqlalchemy import Select, func, select
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.base import Base

ModelT = TypeVar("ModelT", bound=Base)


class BaseRepository(Generic[ModelT]):
    model: type[ModelT]

    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def get_by_id(self, entity_id: UUID) -> ModelT | None:
        return await self.session.get(self.model, entity_id)

    async def add(self, entity: ModelT) -> ModelT:
        self.session.add(entity)
        await self.session.flush()
        return entity

    async def count(self, statement: Select[tuple[ModelT]]) -> int:
        count_statement = select(func.count()).select_from(statement.subquery())
        result = await self.session.execute(count_statement)
        return result.scalar_one()
```

规则：

1. Repository MUST 接收 `AsyncSession`。
2. Repository 禁止 `commit`。
3. Repository 查询 MUST 返回 ORM 模型或基础类型，不返回 API Response。

---

## 8. 示例业务模块：Users

### 8.1 ORM Model

`app/models/user.py`：

```python
from sqlalchemy import Boolean, String
from sqlalchemy.orm import Mapped, mapped_column

from app.db.base import Base, TimestampMixin, UUIDPrimaryKeyMixin


class User(Base, UUIDPrimaryKeyMixin, TimestampMixin):
    __tablename__ = "users"

    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    display_name: Mapped[str] = mapped_column(String(80), nullable=False)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True, nullable=False)
```

### 8.2 Schema

`app/schemas/user.py`：

```python
from datetime import datetime
from uuid import UUID

from pydantic import BaseModel, ConfigDict, EmailStr, Field


class UserCreate(BaseModel):
    email: EmailStr
    password: str = Field(min_length=12, max_length=128)
    display_name: str = Field(min_length=1, max_length=80)


class UserRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    email: EmailStr
    display_name: str
    is_active: bool
    created_at: datetime
```

### 8.3 Repository

`app/repositories/user.py`：

```python
from sqlalchemy import select

from app.models.user import User
from app.repositories.base import BaseRepository


class UserRepository(BaseRepository[User]):
    model = User

    async def get_by_email(self, email: str) -> User | None:
        result = await self.session.execute(select(User).where(User.email == email))
        return result.scalar_one_or_none()

    async def list_users(self, offset: int, limit: int) -> list[User]:
        result = await self.session.execute(
            select(User).order_by(User.created_at.desc()).offset(offset).limit(limit)
        )
        return list(result.scalars().all())
```

### 8.4 Service

`app/services/user.py`：

```python
from uuid import UUID

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.exceptions import AppError, NotFoundError
from app.core.security import hash_password
from app.models.user import User
from app.repositories.user import UserRepository
from app.schemas.common import PageQuery, PageResult
from app.schemas.user import UserCreate, UserRead


class UserAlreadyExistsError(AppError):
    code = "USER_ALREADY_EXISTS"
    status_code = 409
    message = "user already exists"


class UserService:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session
        self.users = UserRepository(session)

    async def create_user(self, payload: UserCreate) -> UserRead:
        exists = await self.users.get_by_email(payload.email)
        if exists:
            raise UserAlreadyExistsError()

        user = User(
            email=payload.email,
            hashed_password=hash_password(payload.password),
            display_name=payload.display_name,
        )
        await self.users.add(user)
        await self.session.commit()
        await self.session.refresh(user)
        return UserRead.model_validate(user)

    async def get_user(self, user_id: UUID) -> UserRead:
        user = await self.users.get_by_id(user_id)
        if user is None:
            raise NotFoundError("user not found")
        return UserRead.model_validate(user)

    async def list_users(self, query: PageQuery) -> PageResult[UserRead]:
        statement = select(User)
        total = await self.users.count(statement)
        items = await self.users.list_users(offset=query.offset, limit=query.page_size)
        return PageResult(
            items=[UserRead.model_validate(item) for item in items],
            total=total,
            page=query.page,
            page_size=query.page_size,
        )
```

### 8.5 API Router

`app/api/v1/users.py`：

```python
from uuid import UUID

from fastapi import APIRouter, Depends
from sqlalchemy.ext.asyncio import AsyncSession

from app.core.responses import ApiResponse, ok
from app.db.session import get_db_session
from app.schemas.common import PageQuery, PageResult
from app.schemas.user import UserCreate, UserRead
from app.services.user import UserService

router = APIRouter(prefix="/users", tags=["users"])


def get_user_service(session: AsyncSession = Depends(get_db_session)) -> UserService:
    return UserService(session)


@router.post("", response_model=ApiResponse[UserRead], status_code=201)
async def create_user(
    payload: UserCreate,
    service: UserService = Depends(get_user_service),
) -> ApiResponse[UserRead]:
    return ok(await service.create_user(payload))


@router.get("/{user_id}", response_model=ApiResponse[UserRead])
async def get_user(
    user_id: UUID,
    service: UserService = Depends(get_user_service),
) -> ApiResponse[UserRead]:
    return ok(await service.get_user(user_id))


@router.get("", response_model=ApiResponse[PageResult[UserRead]])
async def list_users(
    query: PageQuery = Depends(),
    service: UserService = Depends(get_user_service),
) -> ApiResponse[PageResult[UserRead]]:
    return ok(await service.list_users(query))
```

`app/api/v1/router.py`：

```python
from fastapi import APIRouter

from app.api.v1 import users

api_router = APIRouter(prefix="/api/v1")
api_router.include_router(users.router)
```

### 8.6 应用入口

`app/main.py`：

```python
from collections.abc import AsyncGenerator
from contextlib import asynccontextmanager

from fastapi import FastAPI

from app.api.v1.router import api_router
from app.core.config import get_settings
from app.core.exceptions import register_exception_handlers
from app.core.middleware import register_middlewares
from app.observability.metrics import register_metrics


@asynccontextmanager
async def lifespan(_: FastAPI) -> AsyncGenerator[None, None]:
    yield


def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(title=settings.app_name, debug=settings.app_debug, lifespan=lifespan)
    register_middlewares(app)
    register_exception_handlers(app)
    register_metrics(app)
    app.include_router(api_router)
    return app


app = create_app()
```

---

## 9. 认证与授权

### 9.1 密码规范

| 项目 | 规范 |
| --- | --- |
| Hash | Argon2 |
| 密码长度 | 最小 12 位 |
| 明文密码 | 禁止落库、禁止写日志 |

`app/core/security.py`：

```python
from datetime import UTC, datetime, timedelta
from typing import Any

import jwt
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

from app.core.config import get_settings

password_hasher = PasswordHasher()


def hash_password(password: str) -> str:
    return password_hasher.hash(password)


def verify_password(password: str, hashed_password: str) -> bool:
    try:
        return password_hasher.verify(hashed_password, password)
    except VerifyMismatchError:
        return False


def create_access_token(subject: str, claims: dict[str, Any] | None = None) -> str:
    settings = get_settings()
    expire_at = datetime.now(UTC) + timedelta(minutes=settings.access_token_expire_minutes)
    payload: dict[str, Any] = {"sub": subject, "exp": expire_at, "type": "access"}
    if claims:
        payload.update(claims)
    return jwt.encode(payload, settings.app_secret_key, algorithm="HS256")
```

### 9.2 授权规范

1. RBAC SHOULD 使用 Casbin 或自研轻量策略模块。
2. 权限判断 MUST 放在依赖或 Service 层，不散落在 Repository。
3. 管理后台、开放 API、内部 API SHOULD 使用不同 Token audience。

### 9.3 微信小程序登录

必须支持：

```text
code -> openid/session_key -> 用户绑定 -> JWT
```

微信 SDK 调用 MUST 封装在 `infra/`，Service 只关心 `openid` 和用户绑定结果。

---

## 10. 异步与外部 IO

规则：

1. DB、Redis、HTTP、文件、LLM 调用 MUST 使用 async。
2. 禁止在 async 路由中调用同步阻塞 SDK。
3. 无异步 SDK 时，MUST 封装在线程池或任务队列，并标明原因。
4. 外部 HTTP MUST 设置 timeout、重试、错误映射。

`app/infra/http_client.py`：

```python
from collections.abc import AsyncGenerator

import httpx


async def get_http_client() -> AsyncGenerator[httpx.AsyncClient, None]:
    timeout = httpx.Timeout(connect=3.0, read=10.0, write=10.0, pool=3.0)
    async with httpx.AsyncClient(timeout=timeout) as client:
        yield client
```

---

## 11. Redis 与缓存

`app/infra/redis.py`：

```python
from redis.asyncio import Redis, from_url

from app.core.config import get_settings

settings = get_settings()
redis_client: Redis = from_url(settings.redis_url, decode_responses=True)
```

缓存规则：

1. Key MUST 有命名空间：`app:{env}:{module}:{id}`。
2. 缓存 MUST 设置 TTL，禁止永久缓存业务数据。
3. 删除或更新数据后 MUST 主动失效相关缓存。
4. 分布式锁 MUST 设置过期时间和唯一 owner token。

---

## 12. 后台任务系统

| 场景 | 技术 |
| --- | --- |
| 进程内轻量定时任务 | APScheduler |
| 耗时任务 / 重试 / 分布式任务 | Celery + Redis 或 RabbitMQ |
| 高吞吐事件流 | Kafka |

规则：

1. API 层禁止执行耗时任务。
2. 耗时任务 MUST 进入队列并返回任务 ID。
3. 任务函数 MUST 幂等。
4. 任务失败 MUST 有重试、告警、死信或人工补偿机制。

---

## 13. AI 对话系统规范

### 13.1 架构

```text
API -> AI Service -> LLM Provider
              |-> Session Store
              |-> Vector Store
              |-> Tool Registry
```

### 13.2 Session 存储

| 项目 | 规范 |
| --- | --- |
| 存储 | Redis |
| Key | `ai:session:{user_id}:{session_id}` |
| TTL | 必须支持 |
| 内容 | messages、context、metadata |

### 13.3 Provider 接口

`app/infra/llm.py`：

```python
from typing import Protocol

from pydantic import BaseModel


class ChatMessage(BaseModel):
    role: str
    content: str


class ChatResult(BaseModel):
    content: str
    usage: dict[str, int] = {}


class LLMProvider(Protocol):
    async def chat(self, messages: list[ChatMessage]) -> ChatResult:
        ...
```

规则：

1. Service 依赖 `LLMProvider` 协议，不直接依赖某个厂商 SDK。
2. Prompt、工具调用、上下文裁剪 MUST 可测试。
3. LLM 请求和响应 MUST 记录 request_id，但禁止记录敏感数据。

---

## 14. 文件存储规范

业务层禁止直接操作文件系统或对象存储 SDK，MUST 通过 Storage 接口。

```python
from typing import Protocol


class Storage(Protocol):
    async def upload(self, key: str, content: bytes, content_type: str) -> str:
        ...

    async def download(self, key: str) -> bytes:
        ...

    async def delete(self, key: str) -> None:
        ...
```

| 类型 | 技术 |
| --- | --- |
| 本地 | aiofiles |
| S3 / MinIO | aioboto3 或线程池封装 boto3 |
| OSS | SDK 封装到 infra |

规则：

1. 文件名 MUST 使用服务端生成 key，禁止直接信任用户上传文件名。
2. 上传 MUST 校验大小、扩展名、MIME。
3. 私有文件 MUST 使用短期签名 URL。

---

## 15. 可观测性

### 15.1 日志

| 项目 | 规范 |
| --- | --- |
| 日志格式 | JSON |
| 必备字段 | timestamp、level、request_id、path、method、status_code、duration_ms |
| 禁止字段 | password、token、secret、authorization |

### 15.2 Request ID 中间件

```python
from uuid import uuid4

from fastapi import FastAPI, Request
from starlette.middleware.base import BaseHTTPMiddleware


class RequestIdMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request_id = request.headers.get("X-Request-ID", str(uuid4()))
        request.state.request_id = request_id
        response = await call_next(request)
        response.headers["X-Request-ID"] = request_id
        return response


def register_middlewares(app: FastAPI) -> None:
    app.add_middleware(RequestIdMiddleware)
```

### 15.3 Metrics / Tracing / Error Tracking

| 能力 | 技术 |
| --- | --- |
| Metrics | Prometheus |
| Tracing | OpenTelemetry |
| Error Tracking | Sentry |

规则：

1. MUST 暴露 `/metrics` 给 Prometheus。
2. 跨服务调用 MUST 传递 trace context。
3. 5xx 异常 MUST 上报 Sentry 或同类系统。

---

## 16. 限流与安全

### 16.1 限流

| 维度 | 默认策略 |
| --- | --- |
| IP | 200 req/min |
| 用户 | 100 req/min |
| 登录 | 5 req/min |
| AI 对话 | 按用户套餐或配额 |

分布式限流 MUST 使用 Redis。单实例开发环境 MAY 使用内存限流。

### 16.2 安全要求

1. MUST 启用 HTTPS。
2. MUST 校验 JWT 签名、过期时间、类型。
3. MUST 使用 Pydantic 校验输入。
4. MUST 使用 ORM 参数绑定，禁止 SQL 字符串拼接。
5. MUST 配置 CORS 白名单，禁止生产环境 `allow_origins=["*"]`。
6. MUST 限制请求体大小和上传文件大小。
7. MUST 对登录、注册、验证码、AI 接口做限流。
8. MUST 对敏感操作记录审计日志。

---

## 17. 测试规范

### 17.1 测试分层

| 类型 | 目标 |
| --- | --- |
| Unit Test | Service、工具函数、权限策略 |
| Integration Test | Repository、DB、Redis、外部接口封装 |
| API Test | 路由、响应协议、异常协议 |
| Contract Test | 第三方 API、LLM Provider 协议 |

### 17.2 API 测试示例

`tests/test_users.py`：

```python
import pytest
from httpx import AsyncClient


@pytest.mark.asyncio
async def test_create_user(client: AsyncClient) -> None:
    response = await client.post(
        "/api/v1/users",
        json={
            "email": "user@example.com",
            "password": "very-secure-password",
            "display_name": "Example User",
        },
    )

    assert response.status_code == 201
    body = response.json()
    assert body["code"] == "OK"
    assert body["data"]["email"] == "user@example.com"
```

测试规则：

1. 新增 Service MUST 有单元测试。
2. 新增 API MUST 有 API 测试。
3. 修复 bug MUST 先补回归测试。
4. CI 覆盖率 SHOULD 不低于 80%。
5. 测试禁止依赖开发者本机服务，必须使用测试容器或 mock。

---

## 18. Alembic 迁移规范

命令：

```bash
uv run alembic init app/db/migrations
uv run alembic revision --autogenerate -m "create users table"
uv run alembic upgrade head
```

规则：

1. 每次模型变更 MUST 生成迁移脚本。
2. 迁移脚本 MUST 进入代码评审。
3. 禁止生产环境自动 `create_all()`。
4. 回滚脚本 SHOULD 可用。

---

## 19. Docker 与部署

### 19.1 Dockerfile

```dockerfile
FROM python:3.12-slim AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_SYSTEM_PYTHON=1

WORKDIR /app

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/* \
    && curl -LsSf https://astral.sh/uv/install.sh | sh

ENV PATH="/root/.local/bin:${PATH}"

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

COPY app ./app
COPY alembic.ini ./

EXPOSE 8000

CMD ["uv", "run", "gunicorn", "app.main:app", "-k", "uvicorn.workers.UvicornWorker", "-w", "4", "-b", "0.0.0.0:8000"]
```

### 19.2 docker-compose.yml

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: app
      POSTGRES_DB: app
    ports:
      - "5432:5432"

  redis:
    image: redis:7
    ports:
      - "6379:6379"
```

### 19.3 生产部署

```text
Client
  -> CDN / WAF
  -> Nginx / Ingress
  -> FastAPI replicas
  -> DB / Redis / MQ / Object Storage
```

规则：

1. 应用 MUST 无状态，状态放入 DB、Redis、对象存储。
2. 健康检查 MUST 提供 `/healthz` 和 `/readyz`。
3. 数据迁移 MUST 作为独立部署步骤执行。
4. Secret MUST 使用 Secret Manager 或 Kubernetes Secret。

---

## 20. CI/CD 规范

CI MUST 至少执行：

```bash
uv sync --frozen
uv run ruff format --check .
uv run ruff check .
uv run mypy app
uv run pytest
```

GitHub Actions 示例：

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: uv sync --frozen
      - run: uv run ruff format --check .
      - run: uv run ruff check .
      - run: uv run mypy app
      - run: uv run pytest
```

---

## 21. AI 智能体构建流程

AI 智能体 MUST 按以下顺序构建项目：

1. 创建 uv 项目：生成 `pyproject.toml`，安装依赖，生成 `uv.lock`。
2. 创建目录结构：按第 1.2 节完整生成目录和 `__init__.py`。
3. 实现配置：`.env.example`、`app/core/config.py`。
4. 实现统一响应和异常：`responses.py`、`exceptions.py`。
5. 实现数据库基础设施：`db/base.py`、`db/session.py`、Alembic。
6. 实现安全模块：密码哈希、JWT。
7. 实现 User 示例模块：model、schema、repository、service、router。
8. 实现应用入口：`main.py`、API router、中间件注册。
9. 实现可观测性基础：request_id、JSON 日志、metrics 占位。
10. 实现测试：至少覆盖创建用户、查询用户、分页用户、异常响应。
11. 实现 Docker、docker-compose、CI。
12. 执行验证命令：`uv run ruff check .`、`uv run mypy app`、`uv run pytest`。
13. 生成 README：包含启动、测试、迁移、部署说明。

AI 智能体生成代码时，MUST 遵循以下约束：

1. 不确定业务规则时，先实现可扩展接口和清晰 TODO，不编造外部系统协议。
2. 所有代码必须可运行，示例不能只给伪代码。
3. 每个模块都要有明确导入路径。
4. 不得省略 `__init__.py`。
5. 不得把多个职责塞进一个大文件。
6. 最终必须给出运行命令和测试命令。

---

## 22. 明确禁止事项

1. 禁止 API 层写业务逻辑。
2. 禁止 API 层直接访问数据库、Redis、对象存储、LLM SDK。
3. 禁止同步 IO 阻塞 async 路由。
4. 禁止硬编码配置、密钥、Token。
5. 禁止未统一响应格式和分页格式。
6. 禁止 Repository 提交事务。
7. 禁止生产环境自动建表。
8. 禁止日志输出密码、Token、Cookie、Authorization。
9. 禁止无测试合并核心业务变更。
10. 禁止混用多个 Python 包管理器作为主依赖系统。

---

## 23. 参考资料

1. FastAPI 官方文档：https://fastapi.tiangolo.com/
2. SQLAlchemy AsyncIO 文档：https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
3. Pydantic Settings 文档：https://docs.pydantic.dev/latest/concepts/pydantic_settings/
4. uv 官方项目文档：https://docs.astral.sh/uv/guides/projects/
5. uv 项目结构文档：https://docs.astral.sh/uv/concepts/projects/layout/
6. Alembic 文档：https://alembic.sqlalchemy.org/
