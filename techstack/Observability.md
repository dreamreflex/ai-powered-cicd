# 轻量级企业可观测性替代方案

关注维度: 开源协议 | 仓库地址 | 自部署能力 | 替代对象 | 技术栈 | 资源占用 | 小团队适用性

---

## 1. OpenObserve — Logs / Metrics / Traces 一体化

- 网站: https://openobserve.ai
- 仓库: https://github.com/openobserve/openobserve
- 协议: AGPL-3.0

### 替代对象

| 目标 | 替代程度 |
|------|----------|
| ELK | 完全 |
| Loki | 完全 |
| Splunk | 完全 |
| Datadog | 部分 |
| Jaeger | 部分 |

### 技术栈

| 项目 | 技术 |
|------|------|
| 语言 | Rust |
| 存储 | Parquet + S3 |
| 协议 | OpenTelemetry |
| 部署 | 单二进制 |

### 特性

- 单二进制部署，无外部依赖
- Logs / Metrics / Traces 一体化
- OpenTelemetry 原生支持
- S3-first 存储架构
- 查询性能高，存储占用极低

### 资源占用 (小规模)

| 资源 | 占用 |
|------|------|
| RAM | 512MB ~ 1GB |
| CPU | 1~2 Core |
| 磁盘 | 极低 (Parquet 压缩) |

### 优劣

- 优势: 现代架构，资源占用极低，替代 ELK 体验好，小团队友好
- 劣势: 生态不如 ELK，全文搜索弱于 Elasticsearch，插件较少

---

## 2. VictoriaMetrics — Metrics 时序数据库

- 网站: https://victoriametrics.com
- 仓库: https://github.com/VictoriaMetrics/VictoriaMetrics
- 协议: Apache-2.0

### 替代对象

| 目标 | 替代程度 |
|------|----------|
| Prometheus TSDB | 完全 |
| Thanos | 部分 |
| Cortex | 部分 |

### 技术栈

| 项目 | 技术 |
|------|------|
| 语言 | Go |
| 存储 | 自研 TSDB |
| 协议 | PromQL |
| 部署 | 单节点 / 集群 |

### 特性

- Prometheus / PromQL / Grafana 全兼容
- 单二进制，无第三方依赖
- 极高压缩率，存储成本远低于 Prometheus
- 支持 vmagent / vmauth 等配套组件

### 资源占用

| 资源 | 占用 |
|------|------|
| RAM | 200MB ~ 800MB |
| CPU | 极低 |
| 磁盘 | 远小于 Prometheus (10~20x 压缩) |

### 优劣

- 优势: 几乎无痛替换 Prometheus，资源占用极低，单 VPS 可运行
- 劣势: UI 不如 Grafana，专注 metrics 不覆盖 logs

---

## 3. GlitchTip — Error Tracking

- 网站: https://glitchtip.com
- 仓库: https://gitlab.com/glitchtip/glitchtip (主仓库在 GitLab)
- 协议: MIT

### 替代对象

| 目标 | 替代程度 |
|------|----------|
| Sentry | 完全 |

### 技术栈

| 项目 | 技术 |
|------|------|
| Backend | Python / Django |
| Queue | Celery |
| DB | PostgreSQL |
| Cache | Redis |

### 特性

- Sentry SDK / API 完全兼容
- Docker Compose 一键部署
- Error Tracking + Uptime Monitoring + Performance Tracking
- 对比 Sentry 官方部署 (Kafka + ClickHouse + Snuba + Relay + Redis + Postgres) 显著轻量

### 资源占用

| 资源 | 占用 |
|------|------|
| RAM | 500MB ~ 1.5GB |
| CPU | 中低 |
| 磁盘 | 较低 |

### 优劣

- 优势: Sentry 无痛迁移，Docker Compose 部署简单，小团队适用
- 劣势: 高级分析较弱，UI 不如 Sentry，大规模场景有限
