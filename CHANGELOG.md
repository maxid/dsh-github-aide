# Changelog

本仓库的 tag 与 [DeepSeek Harness 官方版本](https://github.com/deepseek-ai/deepseek-harness/releases)一一对应，命名沿用官方的 `dsh-v<版本>`。一个 tag 表示"该插件状态已在这个 DSH 版本上验证"。

## dsh-v0.3.0-rc.4 — 2026-12-19

适配 DSH `0.3.0-rc.4`（当前最新 / 当前桌面版），跟随官方版本发布对应的 rc.4 tag。

### 变更

- `engines.dsh` 由 `^0.3.0-rc.3` 调整为 `^0.3.0-rc.4`（即 `>=0.3.0-rc.4 <0.4.0-0`）：0.3.0-rc.4 及之后的 0.3.x 可安装；0.3.0-rc.3 及更早版本继续固定旧 tag（`dsh-v0.3.0-rc.3` / `dsh-v0.2.1-rc.5`）。
- 版本 `0.1.2` → `0.1.3`；运行时 Host/Client 代码无需改动（沿用 0.1.2 的 `auth: 'required'` 路由准入适配）。
- README / README.en 更新版本对应表、`engines.dsh` 说明与安装命令；新增本条目。

### 验证

- 在隔离的 `DSH_HOME` 中把当前桌面 profile 复制一份，用 `link:` 方式装入本仓库并以 DSH `0.3.0-rc.4` CLI 启动 Web：无本插件相关的跳过/报错。
- Host：`GET /plugins/dsh-github-aide/status` 匿名 401；带登录 Cookie 返回 200，`capabilities.tools/credentials/webServer` 均为 `true`。
- Client：`dsh-github-aide/client.js` 进入客户端 bundle 图；`index.js`、`client.js` 与 `lib/*` 与 0.1.2 逐字节相同（0.1.2 已于 2026-12-18 在 DSH 0.3.0-rc.4 上由无头 Chrome 验证：client bundle 加载、侧边栏「GitHub Aide」入口渲染；其主面板在 0.3.0-rc.3 上验证过点击打开与状态拉取）。
- 离线：`node --test test/*.test.mjs`（128 项）、`test/verify.mjs`（32 项）、`scripts/apply-harness.mjs`（12 项）、`scripts/live-smoke.mjs`（11 项）全部通过。

## dsh-v0.3.0-rc.3 — 2026-12-17

适配 DSH `0.3.0-rc.3`（当前最新正式候选）。DSH 升级到 0.3 后旧声明 `>=0.2.1-rc.3 <0.3.0-0` 被拒绝加载，本版本重新验证并发布 0.3 线的 tag。

### 变更

- `engines.dsh` 由 `>=0.2.1-rc.3 <0.3.0-0` 调整为 `^0.3.0-rc.3`（即 `>=0.3.0-rc.3 <0.4.0-0`）：0.3.0-rc.3 及之后的 0.3.x 可安装；0.2.x 的 DSH 继续用旧 tag `dsh-v0.2.1-rc.5`。
- 版本 `0.1.1` → `0.1.2`。
- Web 路由注册显式声明 `auth: 'required'`，对应 DSH 0.2.2-rc.2 引入的路由准入规则（0.3 中默认即 `required`）：面板接口只对已登录的 DSH 会话开放，匿名请求由 WebServer 返回 401；插件原有的回环 Host/Origin 检查保留。
- README / README.en 更新版本对应表、安装命令与验证步骤；CHANGELOG 增加本条目。

### 升级指南核对（0.2.1-rc.5 → 0.3.0-rc.3）

- `v0.2.2-rc.2/connection-page-peer`（WebServer 路由默认要求认证）：已适配，路由显式 `auth: 'required'`。
- `v0.2.3-alpha.2/tool-registry-roots`：插件只用 `defineTool` + `ctx.tools.register`，0.3 仍保留；未使用已移除的 `setExecutor`、`register(tool, { when })` 等 API。`ToolExecutionInput` 仍提供 `agent` 与 `signal`。
- `v0.2.3-alpha.2/client-packages-dynamic-plugins`：`ui-slots` 等改为 `immediately` 动态插件；插件通过 `ctx.slots.inject` 注册，实测渲染正常。
- `v0.2.3-alpha.2/react-19-client-runtime`：客户端 bundle 不自带 React，只用模块表的 `react` / `react/jsx-runtime` 与 `useState`/`useEffect`/`createElement`，未使用 React 19 已移除 API。
- `v0.2.2-rc.2/client-module-metadata`：本插件是手写、无构建的 client bundle，不生成 CSS Modules，不携带 `meta` 也可加载（0.3 仍允许省略）。
- 其余指南（CUA、Forge、会话存储、模型目录、Office 等）不涉及本插件使用的界面。

### 验证

- **DSH 0.3.0-rc.3（真实安装的桌面运行时）**：把桌面 profile 复制到隔离的 `DSH_HOME`，以 `link:` 方式装本仓库并在 0.3.0-rc.3 CLI 上启动 Web。未修改的 0.1.1 被拒绝：`skipping profile bundle "dsh-github-aide": ... requirements {"engines.dsh":">=0.2.1-rc.3 <0.3.0-0"}`；改为 `^0.3.0-rc.3` 后正常启动，无跳过/报错。
- Host：`GET /plugins/dsh-github-aide/status` 匿名 401，带启动 token 登录后的 Cookie 返回 200，`capabilities.tools/credentials/webServer` 均为 `true`（`apply()` 已完成 3 个工具、设置命名空间与 4 条路由注册）。
- Client：无头 Chrome 打开同一个 Web 实例，DOM 中渲染出侧边栏面板入口 `aria-label="GitHub Aide"` 与插件自绘图标；点击后主面板（`main` keyed slot）渲染出「访问令牌」区域与「保存并校验」「预检（只读）」「发布到 GitHub」按钮，浏览器以已登录会话请求 `/plugins/dsh-github-aide/status` 成功（200），未捕获到 React/页面错误。
- 离线：`node --test test/*.test.mjs`（128 项）、`test/verify.mjs`（32 项）、`scripts/apply-harness.mjs`（12 项，新增路由 `auth: 'required'` 断言）、`scripts/live-smoke.mjs`（11 项）全部通过。

## dsh-v0.2.1-rc.5 — 2026-11-02

适配 DSH `0.2.1-rc.5`，同时保留 `0.2.1-rc.3` 支持。

### 新增

- `package.json` 增加 `engines.dsh: ">=0.2.1-rc.3 <0.3.0-0"`。此前只声明 `@deepseek-ai/dsh-*` peer 依赖，DSH 不做明确的版本区间判断；现在由 `engines.dsh` 主导（DSH 的规则是：声明了 `engines.dsh` 就忽略 peer 版本判断），行为更可预期。
- README 增加「版本对应（tag）」表、按 tag 安装说明和真实 DSH 版本验证步骤。
- 新增本 CHANGELOG。

### 变更

- 版本 `0.1.0` → `0.1.1`。

### 验证

- **DSH 0.2.1-rc.5**：把插件装进独立 profile，真实启动 Web 服务。`GET /plugins/dsh-github-aide/status` 返回 `capabilities.tools/credentials/webServer = true`，说明 `apply()` 在 rc.5 上成功注册了 3 个工具、设置命名空间和 4 条路由；`dsh-github-aide/client.js` 出现在 client bundle 图中并成功加载（`slots` 注册 `sidebar.panellist` 与 `main`，`locale` 注册 `github-aide` 命名空间）。
- **DSH 0.2.1-rc.3**：当前桌面版日常使用验证，工具 `github_publish` / `github_status` / `github_configure` 与 Web 面板均可用。
- 0.2.1-rc.4 与 rc.5 之间只有 ACP 诊断输出修复（见官方 release notes），与 rc.5 行为一致。

## dsh-v0.2.1-rc.3 — 2026-11-02

当前已发布状态（`0.1.0`）在 DSH `0.2.1-rc.3` 上的验证基线，作为 rc.3 对应的 tag。

## 0.1.0 — 2026-10-29

- 合并 `dsh-github-sync` 与 `dsh-github-upload` 为 `dsh-github-aide`：一套令牌解析、一套 GitHub REST 客户端、一套 git 层、一个设置命名空间。
- 修复 Node 22 上 GitHub 请求超时定时器被 unref 导致 Promise 不结算的问题。
