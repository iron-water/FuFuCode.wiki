# 桌面端 App（Windows 11 Settings Fluent 2）

FuFuCode **3.0** 的桌面端（`FuFuCode.App`，基于 **Avalonia `12.1.3`**）仅在 **Windows x64** 交付（Linux 3.0 暂不支持 Avalonia GUI）。

## 3.0 视觉与交互升级

- **全面对齐 Windows 11 Settings Fluent 2**：废除旧三档不透明暗色底色，改为完整灰阶与低透明度黑白叠加层（支持 Mica 半透明材质，清晰拉开休息/悬停/按压/禁用层级）；保留主题色 `AppAccent` 与模型强调色 `AppEmphasis` 分离。
- **面包屑导航与平滑转场**：一级标题稳住不闪空，二/三级页面显示可点击完整路径；切换内容使用方向性 `Entrance` / `DrillIn` 转场与 `SelectionIndicator` 竖条拉伸回弹；移除无意义的输入框空闲呼吸脉冲（`motion-system §4.14`）。
- **可交互焦点去重**：双层焦点外框（`InteractiveFocusRing`）仅对真正可交互控件呈现，并与键盘焦点去重。
- **模块化 `SessionIsland`**：标题栏居中胶囊拆分为状态徽章、内置上下文卡 + 动态微件卡片（如随包的 `island.token-meter`）、快捷操作与岛设置菜单，支持热挂载与静默刷新。
- **同构 `chat` 与 `topo` 页面**：主区与左/右/底停靠栏同构；按 `F6` 切换 **Labmen `topo` 视图**（Ribbon 命令栏、缩放画布、悬浮成员信息块、侧栏统一收件箱）。
- **Schema 驱动设置与统一双锁**：通过 `SettingsLockControl` 直接管理 `Locked`（开关锁）与 `Bounded`（范围锁），支持 `browser.*`、`fumo.*` 与 `ui.*` 全量条目；`AskUserDialogModel` 支持当场完成 `ask_user(elevations)` 提权确认。
- **动态元侧边栏（`surfaces.json`）**：支持模型按作用域（默认 `Session`）热挂载动态面板与微件，受 `ui.sidebar.scripts` 与 `Bounded` 锁约束。
