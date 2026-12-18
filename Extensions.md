# 扩展生态与浏览器方案 A（v3.0.0）

## 1. 公开 `sdk: 2` 扩展阵容

FuFuCode **3.0** 将默认随包扩展收敛为 **9 个公开扩展**（共享 `ext/` 目录，Windows/Linux 均可按目标面加载）+ **1 个独立可选扩展**：

| 分类 | 扩展 ID | 适用面 | 说明 |
| --- | --- | --- | --- |
| 随包 | `agent.browser-use` | 全端（经 `FumoHost`） | 浏览器方案 A：统一控制与网页上下文采集 |
| 随包 | `diagram.drawio` | App / FUI | Draw.io 图表渲染（仅详情页状态面板，不占用侧栏） |
| 随包 | `diagram.plantuml` | App / FUI | PlantUML 图表渲染（仅详情页状态面板） |
| 随包 | `tool.antifufu` | 全端（经 `FumoHost`） | 并发多路复用 AntiFuFu MCP 桥接（读循环 + pending 表） |
| 随包 | `sidebar.sessions` | App（Fluent 原生）/ FUI（Core） | 项目会话列表侧栏 |
| 随包 | `sidebar.info` | FUI | 会话元数据信息侧栏 |
| 随包 | `sidebar.context` | FUI | 上下文窗口与缓存命中率侧栏 |
| 随包 | `sidebar.plan` | FUI | 结构化计划侧栏 |
| 随包 | `island.token-meter` | App | `SessionIsland` 实时速率微件 |
| 独立可选 | `tool.headless-ui` | 自动化/测试 | 无头 UI 渲染与截图工具 |

> 历史原型（`cron`、`memory`、`notifications`、`sidechat`、`sidebar-jobs`、`layerfs`、`local-review`、`reverse-lab`、`backend-*` 等）已统一封存至 `ext/future/`，不纳入活动构建、默认包与活动测试。

## 2. 浏览器方案 A（`agent.browser-use` + `src/web/`）

1. **统一扩展能力**：系统 Chrome/Edge MV3 扩展（`ext/browser-extension-src/` → `ext/browser-extension-mv3/`）将**浏览器控制**与**网页上下文采集**合并为一个底层能力，经 `ExternalBrowserBridge` 交给官方 `sdk: 2` 扩展 `agent.browser-use` 注册为 FUMO 工具（不旁路直注核心，不向系统提示词静态前缀塞入易变 URL）。
2. **同级 WEB 前端（`src/web/`）**：作为与 App、FUI、CLI 平级的第四端前端随浏览器扩展分发，直连本机 `FumoHost` 共享同一会话流与审批路由；即使关闭 WEB 界面，所有端的会话仍可正常调用 `agent.browser-use`。
3. **热重载与休眠标签唤醒**：扩展握手携带确定性构建哈希与 `reloadProtocol: 1`，磁盘扩展更新后自动限频热重载；对 Edge Sleeping Tabs（`frozen: true`）通过 CDP 自动无焦点唤醒并设硬超时，避免 `executeScript` 永久挂起。

## 3. Magpie 网关配套插件（`ext/fufu-magpie`）

保持 `fufucode.agent.js` 纯 `moejs` connect-only 形态，支持在 Windows 宿主机将脱敏模型列表同步至 `%LOCALAPPDATA%\FuFuCode\chrix-magpie-sync.json` 并兼容 `FUI on Chrix`（`host.chrix.internal`）。
