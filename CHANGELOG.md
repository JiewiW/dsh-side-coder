# Changelog

## v0.1.4

- **修复 DSH 0.3.0 下侧栏文件改动列表返回 400**：`serve()` 会调用 `connection.requestRejection(req)` 做逐请求鉴权，而该方法在 0.3.0 已被移除（官方迁移到 `webServer.register({ auth })` 路由级准入，见 `docs/upgrade-guide/v0.2.2-rc.2/connection-page-peer`）。调用不存在的方法抛出 `TypeError`，被 `dsh-host-webserver` 的 dispatch catch 统一回写成 400 空 body，于是每次页面加载 `/side-coder/listFileChanges` 都失败。改为按能力探测调用：方法存在时保持 0.2.x 的逐请求校验，不存在时交给路由默认的 `auth: "required"` 准入。
- **验证**：0.2.2-rc.5 上行为不变；0.3.0-rc.1 隔离实例中 `/side-coder/listFileChanges` 由 400 变为 200。

## v0.1.3

- **修复文件标签白底白字（激活标签文字与背景同色）**：`.dsh-cc-tab[data-active="true"]` 原来用 `color: var(--dsw-alias-brand-primary-invert)` + `background: var(--dsw-alias-brand-primary)`。这两个 token 在宿主的同一主题模式下**取值完全相同**（浅色均为近黑 `rgb(15,17,21)`、深色均为近白 `rgb(249,250,251)`），所以激活标签在任何主题下都是同色不可见。改为宿主配套的成对 token：`background: button-primary-fill` + `color: label-primary-foreground`（浅色黑底白字 / 深色白底黑字）。
- **修复 Monaco 编辑器不跟随主题（浅色主题下仍是黑色编辑器）**：主题监听器调用的是编辑器实例上的 `setTheme()`，而 Monaco 的 `setTheme` 只存在于 `monaco.editor` 命名空间，实例上没有该方法——每次切主题都抛 `setTheme is not a function`，编辑器永远停在创建时的主题。改为 `monaco.editor.setTheme(...)` 并加 API 存在性守卫与 try/catch。
- **`--dsw-alias-brand-primary` 不再当蓝色强调色**：该 token 实为「品牌反差色 / 主按钮填充色」。所有文字、边框场景改用真正的蓝色语义色 `--dsw-alias-state-business-primary`（浅 `deepseek-500` / 深 `deepseek-400`）。
- **移除 5 个不存在的 token**：`--dsw-alias-fg-1` / `fg-2` / `fg-3` / `bg-hover` / `bg-active` / `danger` 在宿主主题表里都没有定义，一直靠 fallback 硬编码色兜底。分别改为 `label-primary` / `label-secondary` / `interactive-bg-hover` / `interactive-bg-active` / `state-error-primary`。
- **移除全部 `var()` 的硬编码 fallback**：`var(--x, #14171c)` 这类写法在主题变量缺失时会退化成深底配深字，且会掩盖 token 名拼错的问题。改为不带 fallback。
- **状态色只做色点与淡底，不做正文字色**：文件改动类型图标（新增/修改/删除/重命名）由硬编码 `#3fb950` / `#d29922` / `#f85149` / `#58a6ff` 改为对应语义色 + `color-mix` 淡底。
- **更新横幅改为主题自适应**：原 `#bb8009` 底 + `#1a1500` 字是深色专供配色，浅色主题下刺眼。改为 warn 淡底 + warn 边框 + 主文字色。
- **提升小字号可读性**：状态栏、编辑器空态提示的 `label-tertiary`（浅色底仅 3.71 对比度）提级到 `label-secondary`（浅色 5.80 / 深色 9.25）；激活态按钮（列表/跟随/弹出/仅本会话改动）文字改 `label-primary`，语义由边框 + 淡底承担（`business-primary` 当 11px 文字在浅色底仅 4.23）。
- **验证**：在隔离实例中对面板全部 378 个文本节点做 WCAG 对比度实测，深色 378/378、浅色 378/378 均 ≥ 4.5；Monaco 编辑器随主题双向切换（`vs-dark` ↔ `vs`）实测通过。

## v0.1.2

- 移除左侧边栏底部「侧栏编程」按钮。

## v0.1.1

- 行范围中心定位 + 琥珀高亮闪烁渐隐（diff 视图同步可见）。

## v0.1.0

- 首次发布：真右栏停靠的 Monaco 编辑器 + AI 改动实时红绿对比。
