# Go Gin 企业级技术规范（AI Agent 构建版 V1.0）

本文档用于指导 AI 智能体或工程师从零构建一个可维护、可测试、可部署的企业级 Go Gin 项目。文档中的 `MUST` 为强制要求，`SHOULD` 为推荐要求，`MAY` 为可选要求。

版本与兼容性核对时间：2026-05-01。关键版本通过官方文档、pkg.go.dev、GitHub Releases、`go list -m -versions` 核对。

## 0. 目标与边界

### 0.1 交付目标

AI 智能体看完本文档后，MUST 能够生成一个完整项目，至少包含：

1. Gin 应用入口、路由、中间件、Controller、Service、Repository、Model、DTO。
2. Go modules 管理体系：`go.mod`、`go.sum`、`Makefile`、工具版本、CI 命令。
3. 数据库访问：GORM + PostgreSQL/MySQL 驱动 + golang-migrate。
4. Redis、任务队列、文件存储、AI Provider、HTTP Client 的可插拔接口。
5. 认证授权：JWT、Argon2id、RBAC 扩展点。
6. 企业级工程规范：配置、异常、日志、链路追踪、限流、安全、测试、CI、Docker。
7. 示例业务模块：`users` 模块，覆盖 Handler -> Service -> Repository -> DB 全链路。

### 0.2 技术基线

| 类别 | 规范 | 当前建议版本 / 兼容性 |
| --- | --- | --- |
| Go | Go 1.26.x | Go 官方 2026-04-07 已发布 1.26.2；生产 SHOULD 使用当前受支持补丁版 |
| Web 框架 | Gin | `github.com/gin-gonic/gin v1.12.0` |
| ORM | GORM | `gorm.io/gorm v1.31.1` |
| 数据迁移 | golang-migrate | `github.com/golang-migrate/migrate/v4 v4.19.1` |
| PostgreSQL Driver | pgx GORM driver | `gorm.io/driver/postgres v1.6.0` |
| MySQL Driver | GORM MySQL driver | `gorm.io/driver/mysql v1.6.0` |
| Redis | go-redis | `github.com/redis/go-redis/v9 v9.19.0`；官方说明 v9 go.mod 最低 Go 1.24，非官方支持 Redis 7.0+ |
| 参数校验 | validator | `github.com/go-playground/validator/v10 v10.30.2` |
| 配置 | Viper | `github.com/spf13/viper v1.21.0` |
| 日志 | zap | `go.uber.org/zap v1.28.0`；1.x API 稳定 |
| JWT | golang-jwt | `github.com/golang-jwt/jwt/v5 v5.3.1` |
| Metrics | Prometheus Go Client | `github.com/prometheus/client_golang v1.23.2`；支持最近两个 Go major release |
| Tracing | OpenTelemetry | `go.opentelemetry.io/otel v1.43.0` |
| CORS | gin-contrib/cors | `github.com/gin-contrib/cors v1.7.7` |
| Swagger | swaggo | `github.com/swaggo/gin-swagger v1.6.1`；`swag` CLI 需要 Go 1.19+ |
| 测试 | testing + testify | `github.com/stretchr/testify v1.11.1` |
| 任务调度 | robfig/cron | `github.com/robfig/cron/v3 v3.0.1` |
| 异步任务 | asynq | `github.com/hibiken/asynq v0.26.0` |
| UUID | google/uuid | `github.com/google/uuid v1.6.0` |

兼容性规则：

1. `go.mod` MUST 声明当前生产 Go 主版本，例如 `go 1.26`。
2. 生产依赖 MUST 固定在稳定 tag，禁止依赖未固定分支、commit 或 `latest`。
3. 引入新依赖前 MUST 核查：维护状态、license、Go 版本要求、CVE、是否有 v2+ module path。
4. 对 Go 标准库、Gin、GORM、Redis、JWT、OpenTelemetry 等基础组件升级时 MUST 执行完整回归测试。

---

## 1. 架构规范

### 1.1 分层架构（强制）

系统 MUST 采用：

```text
HTTP Layer -> Service Layer -> Repository Layer -> Infrastructure Layer
```

职责边界：

| 分层 | Go 包 | 职责 | 禁止事项 |
| --- | --- | --- | --- |
| HTTP | `internal/handler`、`internal/router`、`internal/middleware` | 路由、参数绑定、认证依赖、响应返回 | 禁止写业务逻辑、禁止直接访问 DB |
| Service | `internal/service` | 业务规则、事务编排、跨仓储协作 | 禁止依赖 `*gin.Context` |
| Repository | `internal/repository` | 数据访问、查询封装、持久化细节 | 禁止处理业务规则、禁止构造 HTTP 响应 |
| Infrastructure | `internal/infra` | DB、Redis、MQ、Storage、LLM、第三方 API | 禁止把具体 SDK 泄漏到业务层 |

AI 智能体生成代码时，MUST 先建立分层目录，再实现业务代码。

### 1.2 模块化项目结构（强制）

```text
.
├── cmd/
│   ├── api/
│   │   └── main.go
│   └── worker/
│       └── main.go
├── internal/
│   ├── app/
│   │   ├── app.go
│   │   └── lifecycle.go
│   ├── config/
│   │   └── config.go
│   ├── handler/
│   │   └── user_handler.go
│   ├── middleware/
│   │   ├── error.go
│   │   ├── request_id.go
│   │   ├── auth.go
│   │   └── logging.go
│   ├── router/
│   │   └── router.go
│   ├── service/
│   │   └── user_service.go
│   ├── repository/
│   │   └── user_repository.go
│   ├── model/
│   │   └── user.go
│   ├── dto/
│   │   ├── common.go
│   │   └── user.go
│   ├── infra/
│   │   ├── db/
│   │   │   └── db.go
│   │   ├── redis/
│   │   │   └── redis.go
│   │   ├── storage/
│   │   │   └── storage.go
│   │   ├── httpclient/
│   │   │   └── client.go
│   │   └── llm/
│   │       └── provider.go
│   ├── security/
│   │   ├── password.go
│   │   └── jwt.go
│   ├── observability/
│   │   ├── logger.go
│   │   ├── metrics.go
│   │   └── tracing.go
│   └── task/
│       ├── cron.go
│       └── asynq.go
├── migrations/
├── test/
├── docs/
├── Dockerfile
├── docker-compose.yml
├── Makefile
├── go.mod
├── go.sum
├── .env.example
└── README.md
```

规则：

1. 可执行入口 MUST 放在 `cmd/`。
2. 不希望被外部项目导入的业务代码 MUST 放在 `internal/`。
3. HTTP Handler、Service、Repository MUST 分包。
4. 新增业务模块时 MUST 同时新增 Handler、DTO、Model、Repository、Service、Test。
5. 禁止使用全局变量承载业务依赖；依赖 MUST 通过构造函数注入。

---

## 2. Go Modules 管理体系

### 2.1 初始化命令

```bash
go mod init example.com/enterprise/ginapp

go get github.com/gin-gonic/gin@v1.12.0
go get github.com/gin-contrib/cors@v1.7.7
go get gorm.io/gorm@v1.31.1
go get gorm.io/driver/postgres@v1.6.0
go get gorm.io/driver/mysql@v1.6.0
go get github.com/redis/go-redis/v9@v9.19.0
go get github.com/go-playground/validator/v10@v10.30.2
go get github.com/spf13/viper@v1.21.0
go get go.uber.org/zap@v1.28.0
go get github.com/golang-jwt/jwt/v5@v5.3.1
go get github.com/prometheus/client_golang@v1.23.2
go get go.opentelemetry.io/otel@v1.43.0
go get golang.org/x/crypto/argon2
go get github.com/google/uuid@v1.6.0

go get github.com/stretchr/testify@v1.11.1
go mod tidy
```

工具安装：

```bash
go install github.com/golang-migrate/migrate/v4/cmd/migrate@v4.19.1
go install github.com/swaggo/swag/cmd/swag@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install golang.org/x/tools/cmd/goimports@latest
```

### 2.2 go.mod 规范

```go
module example.com/enterprise/ginapp

go 1.26

toolchain go1.26.2
```

规则：

1. MUST 提交 `go.mod` 和 `go.sum`。
2. MUST 使用 `go get module@version` 固定核心依赖。
3. MUST 使用 `go mod tidy` 清理未使用依赖。
4. CI MUST 执行 `go mod verify`。
5. 禁止提交 vendor 目录，除非离线构建环境明确要求。
6. 禁止在代码生成之外直接修改 `go.sum`。

### 2.3 Makefile 规范

```makefile
APP_NAME := gin-enterprise-app
PKG := ./...

.PHONY: run test lint fmt tidy build migrate-up migrate-down swagger

run:
	go run ./cmd/api

test:
	go test -race -coverprofile=coverage.out $(PKG)

lint:
	golangci-lint run

fmt:
	gofmt -w .
	goimports -w .

tidy:
	go mod tidy
	go mod verify

build:
	CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o bin/api ./cmd/api

migrate-up:
	migrate -path migrations -database "$$DATABASE_URL" up

migrate-down:
	migrate -path migrations -database "$$DATABASE_URL" down 1

swagger:
	swag init -g cmd/api/main.go -o docs
```

---

## 3. 企业级编码规范

### 3.1 Go 编码规范

1. MUST 遵循 `gofmt`、`go vet`、`golangci-lint`。
2. MUST 使用 `context.Context` 传递取消、超时、trace、request scope 数据。
3. Service 和 Repository 的公共方法第一个参数 MUST 是 `context.Context`。
4. MUST 显式处理 error，禁止忽略 error。
5. MUST 使用小接口，由消费方定义接口。
6. MUST 使用构造函数注入依赖，禁止业务层直接 new 基础设施。
7. MUST 使用结构化日志，禁止 `fmt.Println` 作为业务日志。
8. MUST 使用 `time.Time` 存储时间，并使用 UTC。
9. MUST 使用 `uuid.UUID` 表达外部可见 ID。
10. 禁止在 Handler 中写事务、SQL、跨系统编排。

### 3.2 命名规范

| 对象 | 规范 | 示例 |
| --- | --- | --- |
| 包名 | 简短小写，避免下划线 | `service` |
| 文件 | snake_case | `user_service.go` |
| 接口 | 行为命名或领域命名 | `UserRepository`、`TokenIssuer` |
| 结构体 | PascalCase | `UserService` |
| 私有变量 | camelCase | `userRepo` |
| 常量 | PascalCase 或 camelCase | `DefaultPageSize` |
| API 路径 | 复数资源 | `/api/v1/users` |
| 数据库表 | snake_case 复数 | `users` |

### 3.3 分层调用规则

允许：

```text
handler -> service -> repository -> db
service -> infra
service -> other service
middleware -> security / infra
```

禁止：

```text
handler -> repository
handler -> gorm.DB
repository -> service
model -> service
infra -> handler
service -> gin.Context
```

---

## 4. 配置系统

所有配置 MUST 从环境变量读取。本地开发 MAY 使用 `.env`，生产环境 MUST 使用环境变量、Secret Manager 或 Kubernetes Secret。

`.env.example`：

```dotenv
APP_NAME=gin-enterprise-app
APP_ENV=local
APP_ADDR=:8080
APP_DEBUG=true
APP_SECRET_KEY=change-me-at-least-32-bytes

DATABASE_URL=postgres://app:app@localhost:5432/app?sslmode=disable
REDIS_ADDR=localhost:6379
REDIS_PASSWORD=
REDIS_DB=0

ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_HOURS=168

SENTRY_DSN=
```

`internal/config/config.go`：

```go
package config

import (
	"strings"
	"time"

	"github.com/spf13/viper"
)

type Config struct {
	App      AppConfig
	Database DatabaseConfig
	Redis    RedisConfig
	JWT      JWTConfig
}

type AppConfig struct {
	Name   string
	Env    string
	Addr   string
	Debug  bool
	Secret string
}

type DatabaseConfig struct {
	URL string
}

type RedisConfig struct {
	Addr     string
	Password string
	DB       int
}

type JWTConfig struct {
	AccessTokenTTL  time.Duration
	RefreshTokenTTL time.Duration
}

func Load() (*Config, error) {
	v := viper.New()
	v.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))
	v.AutomaticEnv()

	v.SetDefault("APP_ADDR", ":8080")
	v.SetDefault("APP_ENV", "local")
	v.SetDefault("ACCESS_TOKEN_EXPIRE_MINUTES", 30)
	v.SetDefault("REFRESH_TOKEN_EXPIRE_HOURS", 168)

	cfg := &Config{
		App: AppConfig{
			Name:   v.GetString("APP_NAME"),
			Env:    v.GetString("APP_ENV"),
			Addr:   v.GetString("APP_ADDR"),
			Debug:  v.GetBool("APP_DEBUG"),
			Secret: v.GetString("APP_SECRET_KEY"),
		},
		Database: DatabaseConfig{URL: v.GetString("DATABASE_URL")},
		Redis: RedisConfig{
			Addr:     v.GetString("REDIS_ADDR"),
			Password: v.GetString("REDIS_PASSWORD"),
			DB:       v.GetInt("REDIS_DB"),
		},
		JWT: JWTConfig{
			AccessTokenTTL:  time.Duration(v.GetInt("ACCESS_TOKEN_EXPIRE_MINUTES")) * time.Minute,
			RefreshTokenTTL: time.Duration(v.GetInt("REFRESH_TOKEN_EXPIRE_HOURS")) * time.Hour,
		},
	}
	return cfg, nil
}
```

规则：

1. Secret MUST 校验长度和非空。
2. 生产环境禁止加载开发 `.env` 文件作为唯一配置来源。
3. 配置结构 MUST 在启动时校验，禁止运行中才暴露配置缺失。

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

`internal/dto/common.go`：

```go
package dto

type APIResponse[T any] struct {
	Code    string `json:"code"`
	Message string `json:"message"`
	Data    T      `json:"data,omitempty"`
}

func OK[T any](data T) APIResponse[T] {
	return APIResponse[T]{
		Code:    "OK",
		Message: "ok",
		Data:    data,
	}
}

type PageQuery struct {
	Page     int `form:"page" binding:"omitempty,min=1"`
	PageSize int `form:"page_size" binding:"omitempty,min=1,max=100"`
}

func (q PageQuery) Normalize() PageQuery {
	if q.Page <= 0 {
		q.Page = 1
	}
	if q.PageSize <= 0 {
		q.PageSize = 20
	}
	if q.PageSize > 100 {
		q.PageSize = 100
	}
	return q
}

func (q PageQuery) Offset() int {
	return (q.Page - 1) * q.PageSize
}

type PageResult[T any] struct {
	Items    []T   `json:"items"`
	Total    int64 `json:"total"`
	Page     int   `json:"page"`
	PageSize int   `json:"page_size"`
}
```

---

## 6. 错误处理规范

### 6.1 业务错误

`internal/service/errors.go`：

```go
package service

import "net/http"

type AppError struct {
	Code       string
	Message    string
	HTTPStatus int
}

func (e *AppError) Error() string {
	return e.Message
}

func NewAppError(code string, message string, status int) *AppError {
	return &AppError{Code: code, Message: message, HTTPStatus: status}
}

var (
	ErrNotFound     = NewAppError("NOT_FOUND", "resource not found", http.StatusNotFound)
	ErrUnauthorized = NewAppError("UNAUTHORIZED", "unauthorized", http.StatusUnauthorized)
)
```

### 6.2 Gin 错误中间件

`internal/middleware/error.go`：

```go
package middleware

import (
	"errors"
	"net/http"

	"github.com/gin-gonic/gin"
	"go.uber.org/zap"

	"example.com/enterprise/ginapp/internal/service"
)

func ErrorHandler(logger *zap.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Next()

		if len(c.Errors) == 0 {
			return
		}

		err := c.Errors.Last().Err
		var appErr *service.AppError
		if errors.As(err, &appErr) {
			c.JSON(appErr.HTTPStatus, gin.H{
				"code":    appErr.Code,
				"message": appErr.Message,
				"data":    nil,
			})
			return
		}

		logger.Error("unhandled request error", zap.Error(err))
		c.JSON(http.StatusInternalServerError, gin.H{
			"code":    "INTERNAL_ERROR",
			"message": "internal server error",
			"data":    nil,
		})
	}
}
```

规则：

1. Handler MUST 使用 `c.Error(err)` 把错误交给中间件。
2. 可预期业务错误 MUST 使用 `AppError`。
3. 未知异常 MUST 记录日志并返回统一 500 响应。
4. 生产环境禁止把 stack trace 返回给客户端。

---

## 7. 数据层规范

### 7.1 数据库支持

| 类型 | 技术选型 |
| --- | --- |
| PostgreSQL | GORM + `gorm.io/driver/postgres` |
| MySQL | GORM + `gorm.io/driver/mysql` |
| MongoDB | MongoDB Go Driver，可选 |
| Redis | go-redis/v9 |
| ETCD | 用于服务发现或配置中心，可选 |

默认 SHOULD 使用 PostgreSQL。需要向量检索时 SHOULD 使用 PostgreSQL + pgvector 或 Milvus。

### 7.2 DB 初始化

`internal/infra/db/db.go`：

```go
package db

import (
	"time"

	"gorm.io/driver/postgres"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
)

func Open(databaseURL string) (*gorm.DB, error) {
	gdb, err := gorm.Open(postgres.Open(databaseURL), &gorm.Config{
		Logger: logger.Default.LogMode(logger.Warn),
	})
	if err != nil {
		return nil, err
	}

	sqlDB, err := gdb.DB()
	if err != nil {
		return nil, err
	}

	sqlDB.SetMaxOpenConns(50)
	sqlDB.SetMaxIdleConns(10)
	sqlDB.SetConnMaxLifetime(30 * time.Minute)
	sqlDB.SetConnMaxIdleTime(10 * time.Minute)

	return gdb, nil
}
```

### 7.3 Repository 规范

1. Repository MUST 接收 `*gorm.DB`。
2. Repository 方法 MUST 接收 `context.Context`。
3. Repository 禁止提交跨仓储事务。
4. Repository 返回 Model 或基础类型，不返回 DTO、HTTP 响应或 Gin 类型。

---

## 8. 示例业务模块：Users

### 8.1 Model

`internal/model/user.go`：

```go
package model

import (
	"time"

	"github.com/google/uuid"
	"gorm.io/gorm"
)

type User struct {
	ID             uuid.UUID `gorm:"type:uuid;primaryKey" json:"id"`
	Email          string    `gorm:"size:255;uniqueIndex;not null" json:"email"`
	HashedPassword string    `gorm:"size:255;not null" json:"-"`
	DisplayName    string    `gorm:"size:80;not null" json:"display_name"`
	IsActive       bool      `gorm:"not null;default:true" json:"is_active"`
	CreatedAt      time.Time `gorm:"not null" json:"created_at"`
	UpdatedAt      time.Time `gorm:"not null" json:"updated_at"`
}

func (u *User) BeforeCreate(_ *gorm.DB) error {
	if u.ID == uuid.Nil {
		u.ID = uuid.New()
	}
	return nil
}
```

### 8.2 DTO

`internal/dto/user.go`：

```go
package dto

import (
	"time"

	"github.com/google/uuid"
)

type CreateUserRequest struct {
	Email       string `json:"email" binding:"required,email,max=255"`
	Password    string `json:"password" binding:"required,min=12,max=128"`
	DisplayName string `json:"display_name" binding:"required,min=1,max=80"`
}

type UserResponse struct {
	ID          uuid.UUID `json:"id"`
	Email       string    `json:"email"`
	DisplayName string    `json:"display_name"`
	IsActive    bool      `json:"is_active"`
	CreatedAt   time.Time `json:"created_at"`
}
```

### 8.3 Repository

`internal/repository/user_repository.go`：

```go
package repository

import (
	"context"

	"github.com/google/uuid"
	"gorm.io/gorm"

	"example.com/enterprise/ginapp/internal/model"
)

type UserRepository interface {
	Create(ctx context.Context, user *model.User) error
	GetByID(ctx context.Context, id uuid.UUID) (*model.User, error)
	GetByEmail(ctx context.Context, email string) (*model.User, error)
	List(ctx context.Context, offset int, limit int) ([]model.User, int64, error)
}

type userRepository struct {
	db *gorm.DB
}

func NewUserRepository(db *gorm.DB) UserRepository {
	return &userRepository{db: db}
}

func (r *userRepository) Create(ctx context.Context, user *model.User) error {
	return r.db.WithContext(ctx).Create(user).Error
}

func (r *userRepository) GetByID(ctx context.Context, id uuid.UUID) (*model.User, error) {
	var user model.User
	if err := r.db.WithContext(ctx).First(&user, "id = ?", id).Error; err != nil {
		return nil, err
	}
	return &user, nil
}

func (r *userRepository) GetByEmail(ctx context.Context, email string) (*model.User, error) {
	var user model.User
	if err := r.db.WithContext(ctx).First(&user, "email = ?", email).Error; err != nil {
		return nil, err
	}
	return &user, nil
}

func (r *userRepository) List(ctx context.Context, offset int, limit int) ([]model.User, int64, error) {
	var total int64
	if err := r.db.WithContext(ctx).Model(&model.User{}).Count(&total).Error; err != nil {
		return nil, 0, err
	}

	var users []model.User
	err := r.db.WithContext(ctx).
		Order("created_at DESC").
		Offset(offset).
		Limit(limit).
		Find(&users).Error
	return users, total, err
}
```

### 8.4 Service

`internal/service/user_service.go`：

```go
package service

import (
	"context"
	"errors"
	"net/http"

	"github.com/google/uuid"
	"gorm.io/gorm"

	"example.com/enterprise/ginapp/internal/dto"
	"example.com/enterprise/ginapp/internal/model"
	"example.com/enterprise/ginapp/internal/repository"
	"example.com/enterprise/ginapp/internal/security"
)

type UserService interface {
	Create(ctx context.Context, req dto.CreateUserRequest) (*dto.UserResponse, error)
	Get(ctx context.Context, id uuid.UUID) (*dto.UserResponse, error)
	List(ctx context.Context, query dto.PageQuery) (*dto.PageResult[dto.UserResponse], error)
}

type userService struct {
	users repository.UserRepository
}

func NewUserService(users repository.UserRepository) UserService {
	return &userService{users: users}
}

func (s *userService) Create(ctx context.Context, req dto.CreateUserRequest) (*dto.UserResponse, error) {
	_, err := s.users.GetByEmail(ctx, req.Email)
	if err == nil {
		return nil, NewAppError("USER_ALREADY_EXISTS", "user already exists", http.StatusConflict)
	}
	if !errors.Is(err, gorm.ErrRecordNotFound) {
		return nil, err
	}

	hashedPassword, err := security.HashPassword(req.Password)
	if err != nil {
		return nil, err
	}

	user := &model.User{
		Email:          req.Email,
		HashedPassword: hashedPassword,
		DisplayName:    req.DisplayName,
		IsActive:       true,
	}
	if err := s.users.Create(ctx, user); err != nil {
		return nil, err
	}
	return mapUser(user), nil
}

func (s *userService) Get(ctx context.Context, id uuid.UUID) (*dto.UserResponse, error) {
	user, err := s.users.GetByID(ctx, id)
	if errors.Is(err, gorm.ErrRecordNotFound) {
		return nil, ErrNotFound
	}
	if err != nil {
		return nil, err
	}
	return mapUser(user), nil
}

func (s *userService) List(ctx context.Context, query dto.PageQuery) (*dto.PageResult[dto.UserResponse], error) {
	query = query.Normalize()
	users, total, err := s.users.List(ctx, query.Offset(), query.PageSize)
	if err != nil {
		return nil, err
	}

	items := make([]dto.UserResponse, 0, len(users))
	for i := range users {
		items = append(items, *mapUser(&users[i]))
	}

	return &dto.PageResult[dto.UserResponse]{
		Items:    items,
		Total:    total,
		Page:     query.Page,
		PageSize: query.PageSize,
	}, nil
}

func mapUser(user *model.User) *dto.UserResponse {
	return &dto.UserResponse{
		ID:          user.ID,
		Email:       user.Email,
		DisplayName: user.DisplayName,
		IsActive:    user.IsActive,
		CreatedAt:   user.CreatedAt,
	}
}
```

### 8.5 Handler

`internal/handler/user_handler.go`：

```go
package handler

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"

	"example.com/enterprise/ginapp/internal/dto"
	"example.com/enterprise/ginapp/internal/service"
)

type UserHandler struct {
	users service.UserService
}

func NewUserHandler(users service.UserService) *UserHandler {
	return &UserHandler{users: users}
}

func (h *UserHandler) Create(c *gin.Context) {
	var req dto.CreateUserRequest
	if err := c.ShouldBindJSON(&req); err != nil {
		_ = c.Error(service.NewAppError("INVALID_ARGUMENT", err.Error(), http.StatusBadRequest))
		return
	}

	user, err := h.users.Create(c.Request.Context(), req)
	if err != nil {
		_ = c.Error(err)
		return
	}
	c.JSON(http.StatusCreated, dto.OK(user))
}

func (h *UserHandler) Get(c *gin.Context) {
	id, err := uuid.Parse(c.Param("user_id"))
	if err != nil {
		_ = c.Error(service.NewAppError("INVALID_USER_ID", "invalid user id", http.StatusBadRequest))
		return
	}

	user, err := h.users.Get(c.Request.Context(), id)
	if err != nil {
		_ = c.Error(err)
		return
	}
	c.JSON(http.StatusOK, dto.OK(user))
}

func (h *UserHandler) List(c *gin.Context) {
	var query dto.PageQuery
	if err := c.ShouldBindQuery(&query); err != nil {
		_ = c.Error(service.NewAppError("INVALID_QUERY", err.Error(), http.StatusBadRequest))
		return
	}

	result, err := h.users.List(c.Request.Context(), query)
	if err != nil {
		_ = c.Error(err)
		return
	}
	c.JSON(http.StatusOK, dto.OK(result))
}
```

### 8.6 Router

`internal/router/router.go`：

```go
package router

import (
	"github.com/gin-contrib/cors"
	"github.com/gin-gonic/gin"
	"go.uber.org/zap"

	"example.com/enterprise/ginapp/internal/handler"
	"example.com/enterprise/ginapp/internal/middleware"
)

type Handlers struct {
	Users *handler.UserHandler
}

func New(logger *zap.Logger, handlers Handlers) *gin.Engine {
	r := gin.New()
	r.Use(gin.Recovery())
	r.Use(middleware.RequestID())
	r.Use(middleware.Logger(logger))
	r.Use(middleware.ErrorHandler(logger))
	r.Use(cors.New(cors.Config{
		AllowOrigins: []string{"http://localhost:3000"},
		AllowMethods: []string{"GET", "POST", "PATCH", "DELETE", "OPTIONS"},
		AllowHeaders: []string{"Authorization", "Content-Type", "X-Request-ID"},
	}))

	r.GET("/healthz", func(c *gin.Context) { c.JSON(200, gin.H{"status": "ok"}) })
	r.GET("/readyz", func(c *gin.Context) { c.JSON(200, gin.H{"status": "ready"}) })

	v1 := r.Group("/api/v1")
	users := v1.Group("/users")
	users.POST("", handlers.Users.Create)
	users.GET("", handlers.Users.List)
	users.GET("/:user_id", handlers.Users.Get)

	return r
}
```

### 8.7 应用入口

`cmd/api/main.go`：

```go
package main

import (
	"context"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"go.uber.org/zap"

	"example.com/enterprise/ginapp/internal/config"
	"example.com/enterprise/ginapp/internal/handler"
	"example.com/enterprise/ginapp/internal/infra/db"
	"example.com/enterprise/ginapp/internal/repository"
	"example.com/enterprise/ginapp/internal/router"
	"example.com/enterprise/ginapp/internal/service"
)

func main() {
	logger, _ := zap.NewProduction()
	defer func() { _ = logger.Sync() }()

	cfg, err := config.Load()
	if err != nil {
		logger.Fatal("load config failed", zap.Error(err))
	}

	gdb, err := db.Open(cfg.Database.URL)
	if err != nil {
		logger.Fatal("open database failed", zap.Error(err))
	}

	userRepo := repository.NewUserRepository(gdb)
	userSvc := service.NewUserService(userRepo)
	userHandler := handler.NewUserHandler(userSvc)

	engine := router.New(logger, router.Handlers{Users: userHandler})
	server := &http.Server{
		Addr:              cfg.App.Addr,
		Handler:           engine,
		ReadHeaderTimeout: 5 * time.Second,
		ReadTimeout:       15 * time.Second,
		WriteTimeout:      30 * time.Second,
		IdleTimeout:       60 * time.Second,
	}

	go func() {
		logger.Info("api server started", zap.String("addr", cfg.App.Addr))
		if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			logger.Fatal("server failed", zap.Error(err))
		}
	}()

	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
	<-stop

	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	if err := server.Shutdown(ctx); err != nil {
		logger.Error("server shutdown failed", zap.Error(err))
	}
}
```

---

## 9. 认证与授权

### 9.1 密码规范

| 项目 | 规范 |
| --- | --- |
| Hash | Argon2id |
| 密码长度 | 最小 12 位 |
| 明文密码 | 禁止落库、禁止写日志 |

`internal/security/password.go`：

```go
package security

import (
	"crypto/rand"
	"crypto/subtle"
	"encoding/base64"
	"fmt"
	"strings"

	"golang.org/x/crypto/argon2"
)

const (
	argonTime    uint32 = 1
	argonMemory  uint32 = 64 * 1024
	argonThreads uint8  = 4
	argonKeyLen  uint32 = 32
)

func HashPassword(password string) (string, error) {
	salt := make([]byte, 16)
	if _, err := rand.Read(salt); err != nil {
		return "", err
	}
	hash := argon2.IDKey([]byte(password), salt, argonTime, argonMemory, argonThreads, argonKeyLen)
	return fmt.Sprintf(
		"$argon2id$v=19$m=%d,t=%d,p=%d$%s$%s",
		argonMemory,
		argonTime,
		argonThreads,
		base64.RawStdEncoding.EncodeToString(salt),
		base64.RawStdEncoding.EncodeToString(hash),
	), nil
}

func VerifyPassword(password string, encodedHash string) bool {
	parts := strings.Split(encodedHash, "$")
	if len(parts) != 6 {
		return false
	}

	salt, err := base64.RawStdEncoding.DecodeString(parts[4])
	if err != nil {
		return false
	}
	expected, err := base64.RawStdEncoding.DecodeString(parts[5])
	if err != nil {
		return false
	}

	actual := argon2.IDKey([]byte(password), salt, argonTime, argonMemory, argonThreads, uint32(len(expected)))
	return subtle.ConstantTimeCompare(actual, expected) == 1
}
```

JWT 规则：

1. MUST 使用 `github.com/golang-jwt/jwt/v5`。
2. MUST 固定签名算法，禁止信任 token header 中任意 `alg`。
3. MUST 校验 `exp`、`iat`、`sub`、`typ`、`aud`。
4. Access Token 和 Refresh Token MUST 使用不同过期时间和用途字段。

### 9.2 授权规范

1. RBAC SHOULD 使用 Casbin 或自研轻量策略模块。
2. 权限判断 MUST 放在 Middleware 或 Service 层。
3. 管理后台、开放 API、内部 API SHOULD 使用不同 audience。

---

## 10. 外部 IO 与 Context

规则：

1. 所有 DB、Redis、HTTP、文件、LLM 调用 MUST 接收 `context.Context`。
2. 外部 HTTP MUST 设置 timeout。
3. 禁止无超时调用第三方接口。
4. 长耗时任务 MUST 脱离 HTTP 请求，由任务队列执行。

`internal/infra/httpclient/client.go`：

```go
package httpclient

import (
	"net/http"
	"time"
)

func New() *http.Client {
	return &http.Client{
		Timeout: 10 * time.Second,
	}
}
```

---

## 11. Redis 与缓存

`internal/infra/redis/redis.go`：

```go
package redis

import (
	"context"

	"github.com/redis/go-redis/v9"
)

func Open(addr string, password string, db int) (*redis.Client, error) {
	client := redis.NewClient(&redis.Options{
		Addr:     addr,
		Password: password,
		DB:       db,
	})
	return client, client.Ping(context.Background()).Err()
}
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
| 进程内轻量定时任务 | robfig/cron |
| Redis 异步任务 | asynq |
| 高吞吐事件流 | Kafka |
| RabbitMQ | `github.com/rabbitmq/amqp091-go` |

规则：

1. Handler 禁止执行耗时任务。
2. 耗时任务 MUST 入队并返回任务 ID。
3. 任务函数 MUST 幂等。
4. 任务失败 MUST 有重试、告警、死信或人工补偿机制。

---

## 13. AI 对话系统规范

### 13.1 架构

```text
Handler -> AI Service -> LLM Provider
                    |-> Session Store
                    |-> Vector Store
                    |-> Tool Registry
```

### 13.2 Provider 接口

`internal/infra/llm/provider.go`：

```go
package llm

import "context"

type ChatMessage struct {
	Role    string `json:"role"`
	Content string `json:"content"`
}

type ChatResult struct {
	Content string         `json:"content"`
	Usage   map[string]int `json:"usage"`
}

type Provider interface {
	Chat(ctx context.Context, messages []ChatMessage) (*ChatResult, error)
}
```

规则：

1. Service 依赖 `Provider` 接口，不直接依赖某个厂商 SDK。
2. Prompt、工具调用、上下文裁剪 MUST 可测试。
3. LLM 请求和响应 MUST 记录 request_id，但禁止记录敏感数据。
4. Session SHOULD 存 Redis，Key 为 `ai:session:{user_id}:{session_id}`，并设置 TTL。

---

## 14. 文件存储规范

业务层禁止直接操作文件系统或对象存储 SDK，MUST 通过 Storage 接口。

```go
package storage

import "context"

type Storage interface {
	Upload(ctx context.Context, key string, content []byte, contentType string) (string, error)
	Download(ctx context.Context, key string) ([]byte, error)
	Delete(ctx context.Context, key string) error
}
```

规则：

1. 文件名 MUST 使用服务端生成 key，禁止直接信任用户上传文件名。
2. 上传 MUST 校验大小、扩展名、MIME。
3. 私有文件 MUST 使用短期签名 URL。

---

## 15. 可观测性

### 15.1 日志

| 项目 | 规范 |
| --- | --- |
| 日志库 | zap |
| 格式 | JSON |
| 必备字段 | timestamp、level、request_id、path、method、status_code、duration_ms |
| 禁止字段 | password、token、secret、authorization |

### 15.2 Request ID 中间件

`internal/middleware/request_id.go`：

```go
package middleware

import (
	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
)

const RequestIDKey = "request_id"

func RequestID() gin.HandlerFunc {
	return func(c *gin.Context) {
		requestID := c.GetHeader("X-Request-ID")
		if requestID == "" {
			requestID = uuid.NewString()
		}
		c.Set(RequestIDKey, requestID)
		c.Header("X-Request-ID", requestID)
		c.Next()
	}
}
```

### 15.3 Metrics / Tracing / Error Tracking

| 能力 | 技术 |
| --- | --- |
| Metrics | Prometheus Go Client |
| Tracing | OpenTelemetry |
| Error Tracking | Sentry 或同类系统 |

规则：

1. MUST 暴露 `/metrics` 给 Prometheus。
2. 跨服务调用 MUST 传递 trace context。
3. 5xx 异常 MUST 上报 Sentry 或同类系统。
4. Prometheus client 的 experimental API 禁止作为核心业务依赖。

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
2. MUST 校验 JWT 签名、过期时间、类型、audience。
3. MUST 使用 Gin binding + validator 校验输入。
4. MUST 使用 ORM 参数绑定，禁止 SQL 字符串拼接。
5. MUST 配置 CORS 白名单，禁止生产环境允许任意来源。
6. MUST 限制请求体大小和上传文件大小。
7. MUST 对登录、注册、验证码、AI 接口做限流。
8. MUST 对敏感操作记录审计日志。
9. Gin 生产环境 MUST 设置 `GIN_MODE=release`。

---

## 17. 测试规范

### 17.1 测试分层

| 类型 | 目标 |
| --- | --- |
| Unit Test | Service、工具函数、权限策略 |
| Integration Test | Repository、DB、Redis、外部接口封装 |
| API Test | 路由、响应协议、异常协议 |
| Contract Test | 第三方 API、LLM Provider 协议 |

### 17.2 Handler 测试示例

```go
package handler_test

import (
	"net/http"
	"net/http/httptest"
	"strings"
	"testing"

	"github.com/gin-gonic/gin"
	"github.com/stretchr/testify/require"
)

func TestCreateUser(t *testing.T) {
	gin.SetMode(gin.TestMode)

	r := gin.New()
	r.POST("/api/v1/users", func(c *gin.Context) {
		c.JSON(http.StatusCreated, gin.H{
			"code":    "OK",
			"message": "ok",
			"data": gin.H{
				"email": "user@example.com",
			},
		})
	})

	body := `{"email":"user@example.com","password":"very-secure-password","display_name":"Example User"}`
	req := httptest.NewRequest(http.MethodPost, "/api/v1/users", strings.NewReader(body))
	req.Header.Set("Content-Type", "application/json")
	w := httptest.NewRecorder()

	r.ServeHTTP(w, req)

	require.Equal(t, http.StatusCreated, w.Code)
	require.Contains(t, w.Body.String(), `"code":"OK"`)
}
```

测试规则：

1. 新增 Service MUST 有单元测试。
2. 新增 Handler MUST 有 API 测试。
3. 修复 bug MUST 先补回归测试。
4. CI 覆盖率 SHOULD 不低于 80%。
5. 测试禁止依赖开发者本机服务，必须使用测试容器或 mock。
6. 关键路径 MUST 使用 `go test -race`。

---

## 18. 数据迁移规范

命令：

```bash
migrate create -ext sql -dir migrations -seq create_users_table
migrate -path migrations -database "$DATABASE_URL" up
migrate -path migrations -database "$DATABASE_URL" down 1
```

`migrations/000001_create_users_table.up.sql`：

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    hashed_password VARCHAR(255) NOT NULL,
    display_name VARCHAR(80) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_created_at ON users(created_at);
```

规则：

1. 每次模型变更 MUST 生成迁移脚本。
2. 迁移脚本 MUST 进入代码评审。
3. 禁止生产环境自动 `AutoMigrate()`。
4. 回滚脚本 SHOULD 可用。

---

## 19. Docker 与部署

### 19.1 Dockerfile

```dockerfile
FROM golang:1.26 AS builder

WORKDIR /src

COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o /out/api ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot

WORKDIR /app
COPY --from=builder /out/api /app/api
COPY migrations /app/migrations

EXPOSE 8080
USER nonroot:nonroot

ENTRYPOINT ["/app/api"]
```

### 19.2 docker-compose.yml

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    env_file:
      - .env
    environment:
      GIN_MODE: release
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
  -> Gin API replicas
  -> DB / Redis / MQ / Object Storage
```

规则：

1. 应用 MUST 无状态，状态放入 DB、Redis、对象存储。
2. 健康检查 MUST 提供 `/healthz` 和 `/readyz`。
3. 数据迁移 MUST 作为独立部署步骤执行。
4. Secret MUST 使用 Secret Manager 或 Kubernetes Secret。
5. HTTP Server MUST 支持 graceful shutdown。

---

## 20. CI/CD 规范

CI MUST 至少执行：

```bash
go mod download
go mod verify
gofmt -w .
git diff --exit-code
go vet ./...
golangci-lint run
go test -race -coverprofile=coverage.out ./...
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
      - uses: actions/setup-go@v5
        with:
          go-version: "1.26.2"
          cache: true
      - run: go mod download
      - run: go mod verify
      - run: gofmt -w .
      - run: git diff --exit-code
      - run: go vet ./...
      - uses: golangci/golangci-lint-action@v6
      - run: go test -race -coverprofile=coverage.out ./...
```

---

## 21. AI 智能体构建流程

AI 智能体 MUST 按以下顺序构建项目：

1. 创建 Go modules 项目：生成 `go.mod`，固定核心依赖，生成 `go.sum`。
2. 创建目录结构：按第 1.2 节完整生成目录。
3. 实现配置：`.env.example`、`internal/config/config.go`。
4. 实现统一响应和错误处理：`dto/common.go`、`service/errors.go`、错误中间件。
5. 实现数据库基础设施：`infra/db/db.go`、`migrations/`。
6. 实现安全模块：Argon2id、JWT。
7. 实现 User 示例模块：model、dto、repository、service、handler。
8. 实现 Router 和应用入口：Gin middleware、graceful shutdown。
9. 实现可观测性基础：request_id、zap JSON 日志、metrics 占位。
10. 实现测试：至少覆盖创建用户、查询用户、分页用户、异常响应。
11. 实现 Docker、docker-compose、CI。
12. 执行验证命令：`go mod verify`、`go vet ./...`、`golangci-lint run`、`go test -race ./...`。
13. 生成 README：包含启动、测试、迁移、部署说明。

AI 智能体生成代码时，MUST 遵循以下约束：

1. 不确定业务规则时，先实现可扩展接口和清晰 TODO，不编造外部系统协议。
2. 所有代码必须可运行，示例不能只给伪代码。
3. 每个模块都要有明确导入路径。
4. 不得把多个职责塞进一个大文件。
5. 最终必须给出运行命令和测试命令。

---

## 22. 明确禁止事项

1. 禁止 Handler 写业务逻辑。
2. 禁止 Handler 直接访问数据库、Redis、对象存储、LLM SDK。
3. 禁止 Service 依赖 `*gin.Context`。
4. 禁止硬编码配置、密钥、Token。
5. 禁止未统一响应格式和分页格式。
6. 禁止 Repository 管理跨仓储事务。
7. 禁止生产环境自动迁移。
8. 禁止日志输出密码、Token、Cookie、Authorization。
9. 禁止无测试合并核心业务变更。
10. 禁止依赖未固定版本的核心组件。

---

## 23. 参考资料

1. Go Release History：https://go.dev/doc/devel/release
2. Gin pkg.go.dev：https://pkg.go.dev/github.com/gin-gonic/gin
3. Gin GitHub：https://github.com/gin-gonic/gin
4. GORM pkg.go.dev：https://pkg.go.dev/gorm.io/gorm
5. go-redis GitHub：https://github.com/redis/go-redis
6. validator GitHub：https://github.com/go-playground/validator
7. zap GitHub：https://github.com/uber-go/zap
8. Viper Releases：https://github.com/spf13/viper/releases
9. Prometheus client_golang：https://github.com/prometheus/client_golang
10. swaggo/swag：https://github.com/swaggo/swag
