# DIE 管理工作台

第一阶段管理前端，UI 参考 [Skyroc](https://github.com/Ohh-889/skyroc) 的布局与主题，使用 React、TypeScript、Vite、shadcn/ui、Tailwind、TanStack Query/Table、React Hook Form 和 Zod 实现。

## 已完成

- 工作台：展示真实公共 API 状态、已发布资料数量和本地草稿。
- 公共资料：症状、检查分类、文章的分类筛选、搜索、分页、只读详情及创建派生草稿。
- 本地草稿：编辑、纯文本预览、浏览器持久化、JSON 备份导入/导出、删除确认。
- 客户端配置与系统状态：读取现有 FastAPI 接口，明确区分已接入能力和待实施能力。
- Skyroc 风格侧栏、单层面包屑、浅色/深色/跟随系统、窄屏抽屉导航。
- 导航仅保留顶部一条面包屑；首页采用紧凑的数据卡片和操作区，移除宣传横幅、页脚文案和重复的统计/入口说明。
- 页面、字段和能力说明统一收进「?」帮助提示，支持点击、键盘与触控；编辑弹窗内按 Esc 先关闭帮助，不关闭表单。错误、未保存确认及操作状态仍直接显示。
- 统一编辑关闭检查：遮罩、右上角、Esc、取消；规范化提交值比较；改回原值不提示；保存成功主动关闭；保存中锁定输入及关闭。
- Web Locks 串行化本地写入，更新时校验版本，避免多窗口旧内容覆盖；存储损坏/配额不足时保留输入并明确报错。

## 当前边界

**这是本地开发工作台，尚未接入管理员登录、服务端权限、审核、发布或患者云同步。** 所有现有 API 调用均为 GET，编辑只保存本地草稿，没有未鉴权的服务端写入接口。本轮不修改原后端数据库结构和患者 iOS 数据。

浏览器草稿不是服务端草稿，也不能用备份 JSON 直接调用现有 CLI 发布。未来应经身份校验后迁入审核工作流。本地备份采用 `{ schemaVersion: 1, drafts: [...] }`，最多 1000 条、序列化后 5 MB；导入跳过已有 ID 或相同分类/编码，不覆盖既有草稿。备份无加密，仅用于公共内容，禁止填入患者资料。

公共 v1 API 没有跨分类一致性快照：当前读取全部分页（每分类最多 100 页），在前端做搜索和展示分页；后续管理 API 接入时切换服务器筛选/分页。请求失败不把失败当零条成功结果。前端使用 Zod 校验响应；OpenAPI 生成客户端、OIDC 和服务端持久化仍属于后续集成工作。

## 本地运行

使用受支持的 Node 版本（至少 22.12，当前验证为 26.12.1）与 pnpm 11.25.0。依赖按 `pnpm-lock.yaml` 冻结安装。

先按 [backend README](../backend/README.md) 安装 Python 依赖并运行迁移，在一个终端启动现有服务：

```sh
cd /Users/markqin/Github/dyj/backend
uv sync --frozen
uv run alembic upgrade head
uv run uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-access-log --log-config app/logging.json
```

另一个终端运行：

```sh
cd /Users/markqin/Github/dyj/admin
pnpm install --frozen-lockfile
pnpm dev
```

打开 [本地工作台](http://127.0.0.1:5173/)。Vite 把 `/api` 和 `/health` 代理到 `http://127.0.0.1:8000`；可在 `admin/.env.local` 设置 `DYJ_API_TARGET` 指向其他本地后端。监听固定的 127.0.0.1:5173，端口被占用会报错，不自动换端口。

后端未启动时依然可以整理本地草稿，公共数据区域显示连接错误。请保持同一域名和端口访问；localhost 与 127.0.0.1 的浏览器存储互不相通。Web Locks 要求 localhost 或 HTTPS 安全上下文，不支持时拒绝写入。

## 验证

```sh
pnpm build
pnpm test
pnpm test:e2e
```

首次浏览器测试需要安装对应 Chromium：`pnpm exec playwright install chromium`。也可通过 `PLAYWRIGHT_CHROMIUM_EXECUTABLE` 指定已安装的 Chrome 可执行文件。Playwright 会在没有开发服务器时自动启动 Vite。

2026-11-02 验证：

- TypeScript 检查和 Vite 生产构建通过，业务页面与编辑器按需加载。
- 4 项数据规则测试、8 项 Chrome 浏览器测试通过。
- 浏览器测试覆盖真实交互，公共 API 使用测试 fixture；另使用临时 SQLite 数据库运行真实 Alembic + FastAPI，人工核对代理连接、空资料状态和工作台展示。
- 浅/深色和编辑 Dialog 已截图检查，390px 窄屏导航及无整页横向溢出测试通过。
- 验证只启动本机服务，未部署线上。预览截图位于 [output/admin](../output/admin/)。

## 工程入口

- `src/app/App.tsx`：应用布局、路由与主题。
- `src/features/`：工作台、公共目录、本地草稿、编辑器、配置与状态。
- `src/components/ui/`：从 shadcn 官方 registry 生成的基础组件。
- `src/lib/data.ts`：数据 schema、提交规范化与公共 API 读取。
- `src/lib/drafts.ts`：本地草稿持久化、版本检查、写入锁与备份。
- `src/workspace.css`：主题及布局样式。

完整后端目标见 [架构设计](../backend/docs/ARCHITECTURE.md)。生产静态托管需配置 SPA fallback 和同源 API 反向代理；Vite 开发代理不会随 `dist` 构建产物部署。生产上线前仍须完成管理员身份与权限、服务端草稿/审核/发布，以及运维验收。

## 来源

Skyroc 仅作为 UI 布局和主题参考，未拷贝其后台实现或整套工程。shadcn/ui 组件的 MIT 许可保留在 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)；本项目对组件的调整为统一 `cn` 工具和中文关闭标签。
