# FUI 全屏终端工作台（`fui`）

**FUI** 是 FuFuCode 的高性能全屏终端工作台，Windows 与 Linux **双端均完整交付**。

## 3.0 核心特性

- **与 App 同宿的 `chat` 与 `topo` 双视图**：
  - `chat` 页面：差分渲染、流式代码/Markdown、**KaTeX 数学公式、Typst、TikZ 与 15 种 Mermaid 图表**，以及 **SIXEL** 原生图像预览。
  - `topo` 页面：完整镜像桌面端 Labmen 拓扑体验——功能区命令栏、**2D 方向键拓扑导航**、悬浮成员详情与侧栏收件箱（`ask` / `approval` / `publish_check` / 冲突解除）。
- **可展开操作卡片与原生终端联动**：恢复可展开的会话操作卡片与原生终端标签页启动；退出时自动将续接命令写入剪贴板，页头支持右键复制。
- **智能粘贴与路径解析**：FIFO 异步粘贴队列 + 延迟提交防吞键；支持中文弯引号、外部绝对路径（严格区分 `[外部文件]` 与 `[项目文件]`）、`file://` URI 与 WSL `/mnt/x` 路径归一。
- **斜杠命令频率排序**：按下 `/` 后的候选命令按个人使用频率动态排序。
- **同源设置与提权弹窗**：
  - `/settings` 接入 `CapabilityRegistry` 与 `browser.*` 全 5 项设置，支持 `/settings set <key>.locked|bound <val> [--project]`，明确标注 `开关锁 + 范围锁 / 仅开关锁 / 不可锁`。
  - `FuiAskUserDialog` 完整支持结构化 `ask_user(elevations)` 提权确认（`deny` / `session` / `project` / `global`）。
- **等待挂起可见性与 `Esc` 脱困**：等待协作回复时状态栏明确提示原因，按 `Esc` / `Ctrl+C` 或点击状态胶囊即可仅解除当前会话等待而不误杀运行中子成员。
- **活动随包侧栏扩展**：默认提供 `sidebar.sessions`（左侧）、`sidebar.context`（右侧）、`sidebar.info`、`sidebar.plan`；右下角直接点击上下文指标直达上下文详情。
