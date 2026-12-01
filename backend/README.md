# DIE 公共服务后端

完整目标设计见 [后端与管理后台架构](docs/ARCHITECTURE.md)（2026-11-02）：涵盖管理员与权限、审核发布、模板分发、运维，以及后续患者云同步。该文档为待实施方案；以下仍描述当前已实现的公共服务。

2026-11-02 已新增 [React 管理工作台基础版](../admin/README.md)：Skyroc 风格 UI、公共资料查询、本地草稿整理及配置/状态查询。当前只读调用本服务，服务端管理员认证、写入和审核发布仍待实施。

FastAPI 模块化单体，Python 3.12+。本服务提供公共字典、已审核内容和客户端版本配置；患者症状、报告文件、OCR 结果、治疗记录及个人日历仍留在 iPhone。本目录没有患者账户、健康数据上传、云 OCR 或云文件存储接口。

## 快速运行

在 `backend` 目录执行（需要安装 uv）：

```sh
uv sync --frozen
cp .env.example .env
uv run alembic upgrade head
uv run python -m app.cli import-catalog examples/catalog.json
uv run uvicorn app.main:create_app --factory --reload --no-access-log --log-config app/logging.json
```

打开 http://127.0.0.1:8000/docs 查看 OpenAPI 文档。示例只导入两种检查分类和一篇不可公开的草稿，不含患者信息或医疗建议。重复导入已有记录会失败，避免静默覆盖；更新时填写 `expected_revision`（当前版本）。整批导入在同一个事务内完成，任意错误都会回滚。

本地数据库由 Alembic 显式建表；服务启动不会自动建表、迁移或插入示例数据。运行命令的工作目录应为 `backend`。

## 架构与边界

```text
app/
  main.py                 应用工厂、生命周期、请求追踪、路由装配
  core/                   环境配置与统一错误处理
  db/                     数据库引擎、请求独立会话、模型基类
  modules/
    catalog/              公共字典与内容：router → service → repository → model
    client/               版本配置与服务能力声明
  cli.py                  运维侧公共内容导入（无公网写接口）
migrations/               可审查的数据库结构迁移
examples/                 显式导入的示例公共数据
tests/                    API、迁移、事务及边界测试
```

采用单进程可运行、按业务模块组织的分层架构。路由处理协议与参数，服务处理公开可见性及分页，仓储负责 SQL，CLI 在业务操作边界提交事务。每个请求独立 AsyncSession，应用生命周期管理连接池。当前只需公共读取，不引入 Redis、Celery、微服务、通用仓储基类或患者认证系统；后续有明确负载和业务需求再增加。

开发与测试默认 SQLite；部署设计使用 PostgreSQL + asyncpg。SQLAlchemy 2.0 负责异步持久化，Alembic 管理结构演进，Pydantic 校验输入与环境变量。依赖解析结果保存在 `uv.lock`，构建使用冻结锁文件。

`article` 与分类项共用轻量发布表；只有 `published=true` 可通过 API 查询。发布前的专业审核属于运营流程，当前版本没有多角色审批或后台 UI。CLI 仅供拥有数据库访问权限的运维人员使用；不得将 CLI 包装成未鉴权的远程执行接口。公共标题/正文也不能混入患者资料，模式校验无法自动判断自由文本的隐私属性。

## API

| 方法与路径 | 用途 |
| --- | --- |
| GET `/health/live` | 进程存活 |
| GET `/health/ready` | 数据库连接和必需表可用；不可用返回 503 |
| GET `/api/v1/catalog/{kind}` | 已发布记录；kind 为 symptom、exam_type、article |
| GET `/api/v1/catalog/{kind}/{code}` | 已发布记录详情，草稿与不存在项均返回 404 |
| GET `/api/v1/client/config` | iOS 构建版本与后端能力开关 |

列表参数 `limit` 为 1–100，`after_id` 为上页返回的 `next_after_id`，用于顺序遍历，不是增量同步游标。不同请求之间可能发生发布或撤回，客户端应刷新全量公共数据并原子替换缓存；当前不承诺快照分页或增量同步。接口失败时客户端应使用随 App 打包的默认字典和上次成功缓存，不能阻塞本地记录。

错误返回 `error.code`、通用 `error.message` 和 `error.request_id`；响应带 `X-Request-ID`。请求日志只包含路由模板、方法、状态和耗时，不记录查询串、请求体、IP 或认证信息。启动命令禁用 Uvicorn 默认访问日志；反向代理也应采用同样的日志边界。意外异常返回通用 500，不向客户端暴露数据库或堆栈内容。

## PostgreSQL / Docker

```sh
docker compose up --build -d
```

若本机 8000 端口已占用，可用 `DYJ_HTTP_PORT=18080 docker compose up --build -d`。

容器镜像不包含示例目录，若需要导入，将审核后的文件以只读卷挂载：

```sh
docker compose run --rm -v "$PWD/examples:/imports:ro" api python -m app.cli import-catalog /imports/catalog.json
```

Compose 是本机集成环境：数据库不暴露宿主端口，API 绑定 127.0.0.1；示例口令仅用于该环境。迁移作为单独的一次性服务在 API 启动前执行，应用容器以非 root 用户运行。停止用 `docker compose down`；不要随意加 `-v`，它会删除数据库卷。

正式部署应设置 `DYJ_ENVIRONMENT=production`、PostgreSQL URL、明确的 `DYJ_ALLOWED_HOSTS`、`DYJ_DOCS_ENABLED=false`，按需设置 CORS 来源。通过部署平台注入数据库凭据，配置 TLS 反向代理、请求大小限制、连接超时、速率限制、备份恢复和告警。数据库迁移使用独立部署任务与迁移账号；应用账号只授予读取公共表的权限。CLI 发布账号与应用账号分开管理。

本版不宣称已具备完整生产运维体系：未提供后台身份管理、发布审计历史、分布式追踪、限流网关或云部署。文件和 OCR 不在此服务扩展，除非先明确变更本地健康数据边界。系统日历授权也由客户端完成。

## 验证

```sh
uv run ruff check .
uv run pytest -q
uv run alembic check
```

测试在临时 SQLite 数据库上执行真实 Alembic 迁移，覆盖发布可见性、分页、乐观版本冲突、事务回滚、撤回、错误脱敏、生产配置约束和迁移往返。本次另已完成 Docker 镜像构建、PostgreSQL 17 初始化迁移与健康检查，并通过真实 API 验证公共示例读取、草稿隔离和客户端配置；临时验证容器随后清理。正式部署仍需按目标环境验证。

设计参考：[FastAPI 生命周期](https://fastapi.tiangolo.com/advanced/events/)、[SQLAlchemy 异步会话](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)、[Alembic 异步迁移](https://alembic.sqlalchemy.org/en/latest/cookbook.html#using-asyncio-with-alembic)。

2026-10-26 验证结果：Ruff 检查与格式检查通过，9 项测试通过。测试依赖 Starlette 对 httpx 发出一条弃用提示，目前不影响通过；后续依赖升级时一并迁移测试客户端。

## 公共模板分发（2026-11-02）

新增数据库迁移 `0002`，存储不可变公共模板发布包。首批种子位于
`examples/templates.json`，包含当前 iOS 的 12 个检查、5 个病症及 3 个治疗记录模板。
只含公共字段定义，没有患者值。种子复制自内置 JSON，后续发布以审核后的文件为准，
并在需要更新离线兜底的 App 版本中同步内置资源。

在 `backend` 目录执行：

```sh
uv run alembic upgrade head
uv run python -m app.cli publish-templates examples/templates.json
```

- `GET /api/v1/templates/manifest?build=1&schema=1`：最新兼容版本、SHA-256、字节数。
- `GET /api/v1/templates/releases/{sha256}`：固定版本完整 JSON，可长期缓存。
- 尚无兼容发布时返回 404，App 保留已有缓存/内置模板。
- 发布校验重复 ID、字段类型、跨模板引用及病灶标识；失败不写入。
- 相同内容重复提交幂等；新内容生成新摘要，不覆盖旧包。高 build 门槛的发布不会影响旧 App。
- 本批采用受控 CLI 发布，未提供未鉴权 HTTP 写入口。管理员编辑、审核、撤回/回退操作和发布审计界面仍待实施；重复导入旧包不会将其提升为最新发布。

正式 API 域名需通过 iOS 的 `DYJ_PUBLIC_API_URL` 构建设置指定，详见 iOS README。

本批验证：Ruff 通过，后端 12 项测试通过（含迁移往返、内容摘要、幂等发布、旧 build 兼容、
非法引用/字段拒绝和种子一致性）；iOS 独立模拟器已完成真实 GET 下载与缓存摘要核对。
