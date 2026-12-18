# 扩展、技能、脚本与 MCP

想让 FUI 显示 PlantUML 图，先查 **SDK 扩展**；想让模型每次按同一格式写变更说明，写一个 **技能** 就够了。两者不在同一个列表里。

## 该选哪种方式？

| 想做什么 | 选用 | 在哪里查 |
| --- | --- | --- |
| 加侧栏、图表渲染器、后台服务或独立程序 | **SDK 2 扩展**：由 `manifest.json` 声明编译好的部件 | 终端运行 `fufucode extensions status`；FUI 输入 `/extensions`；App 打开「设置 → 扩展」 |
| 复用一套说明、步骤或输出格式 | **技能**：`SKILL.md` 把说明按需交给模型，本身不注册新工具 | FUI 输入 `/capabilities skills`，用 `/skill:名称` 调用 |
| 把一段可重复计算的逻辑变成工具 | **脚本工具**：JSON、JavaScript、Lua 或受限 C#，可只挂在当前会话 | 让模型用 `script` 的 `list` 查看；先 `test` 试跑，再 `mount` 挂载，`call` 调用，`unmount` 撤回 |
| 接入已有的本机进程或 HTTP 服务 | **MCP**：由外部服务器提供工具 | FUI 输入 `/capabilities mcp`，或让模型用 `mcp` 的 `list_servers` 查状态 |

`script`、`mcp` 是会话里的工具名，不是终端命令。MCP 的 `list_tools` 可能启动进程或连接服务器。项目级 `.fumo/mcp.json` 需要[项目受信任](https://github.com/iron-water/FuFuCode/wiki/Permissions)，还要由用户在 `~/.fumo/mcp.json` 中明确设置 `trustProjectConfig: true`。

## 让外部客户端调用 Labmen（主线 2.4.13）

上面是 FuFuCode **使用**外部 MCP 工具。反过来，若要让另一个应用调用 FuFuCode 团队，在对方的 MCP 客户端中选择 **stdio**，程序填同版本 `fufucode` 的完整路径，参数依次填 `team`、`mcp`、`--project` 和项目绝对路径。先用 `fufucode host status` 确认宿主在线。该程序在标准输入上等协议请求，不会显示聊天提示符。

外部客户端能看到一个 `team` 工具。先用 `{"action":"list"}` 查看团队；获准后，向同一连接发送 `{"action":"attach","teamId":"TEAM"}` 接入，再对根会话的直属成员发送消息、插话或请求停止。替换 `TEAM` 为列表中的实际 ID。连接断开后需重新接入。

**只把此入口交给可信的客户端。** 它能查看已有团队的信息，`--project` 不是团队可见范围的隔离开关。接入只授予外部操作者身份，不是把外部程序变成人或成员。它不能代答人工问题、批准工具、更改权限或发布分叉。支持的参数比 [CLI 的 `team invoke`](https://github.com/iron-water/FuFuCode/wiki/Labmen) 少，按客户端拿到的[工具清单](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/LabmenMcpServer.cs)填写。

## 我的版本带了哪些扩展？

下表比较 [Windows v2.4.0 发布版](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) 与 **主线 2.4.13（`cdf24750`）的原生打包配置**。右列不代表已有 2.4.13 下载包。「随附」表示随原生包安装、清单默认开启；「可选」表示另行安装。已有的手动设置优先于默认值。

| 公开 SDK 扩展 ID | 功能与入口 | v2.4.0 | 主线 2.4.13 |
| --- | --- | --- | --- |
| `diagram.plantuml`、`diagram.drawio` | FUI 渲染 PlantUML、Draw.io 图表 | 可选 | 随附 |
| `sidebar.info`、`sidebar.context` | App / FUI 侧栏：会话信息、上下文用量 | 无独立包 | 随附 |
| `sidebar.plan`、`sidebar.jobs` | App / FUI 侧栏：任务计划、后台命令 | 无独立包 | 随附 |
| `workspace.notifications` | App 收件箱与通知 | 无独立包 | 随附 |
| `workspace.sidechat` | App 临时侧聊 | 无独立包 | 可选 |
| `automation.cron`、`tool.memory` | 定时任务；跨会话记忆及 `memory_save`、`memory_forget` 工具 | 可选 | 可选 |
| `tool.headless-ui` | 独立程序，按需从 `fufucode ui` 调用 | 可选 | 可选 |
| `chat.interactive-ui`、`performance.monitor` | 交互式 UI、性能监视 | 随附 | 封存 |
| `agent.browser-use`、`agent.computer-use`、`workspace.terminal`、`workspace.layerfs`、`tool.sketch`、`service.speech-synthesis`、`tool.seep-reverse-lab` | 旧版独立插件 | 可选 | 封存 |

主线（`cdf24750`）当时为 **7 个随附、4 个可选**公开 SDK 扩展。打包清单中的 `BundledInNativeSetup` 表示是否随附，`AlsoDistZip` 表示是否另发 ZIP；两者可以同时为真。可对照 [v2.4.0 清单](https://github.com/iron-water/FuFuCode/blob/v2.4.0/scripts/packaging/plugins-catalog.psd1) 和 [主线清单（cdf24750）](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/scripts/packaging/plugins-catalog.psd1#L24-L129)。

> **现行主线 `main` 清单调整**：公开随包扩展已调整为 **9 个默认随附 + 1 个可选**——包含跨端会话列表侧栏 `sidebar.sessions`（Core 无头 + 桌面 Fluent 覆写）、灵动岛速率看板 `island.token-meter`（仅 App）、`agent.browser-use`（浏览器外部中继/CDP 控制）与 `tool.antifufu`（跨平台 MCP 逆向工作台），`sidebar.info` / `sidebar.context` / `sidebar.plan` 收口为仅限 `fui` 面；原 `sidebar.jobs`、`workspace.notifications`、`tool.memory`、`automation.cron`、`workspace.sidechat` 已迁入 `ext/future/` 封存（`tool.headless-ui` 保持独立可选 ZIP；最新清单参见 [`plugins-catalog.psd1`](https://github.com/iron-water/FuFuCode/blob/main/scripts/packaging/plugins-catalog.psd1)）。

**封存不是停用。** 主线的 [`ext/future/`](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/ext/future) 是源码档案，不进安装包或插件合集，不能靠 `enable` 恢复。[Chrome / Edge 伴随扩展](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/ext/browser-extension-mv3) 由浏览器加载，不是 `agent.browser-use`；[Magpie 适配器](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/ext/fufu-magpie) 由 Magpie 管理。两者都不计入上表。

## 怎样确认已经装好？

以 `diagram.plantuml` 为例，先在终端运行下面两条命令。它们不会切换扩展状态。

```sh
fufucode extensions status
fufucode extensions status --json
```

在 JSON 的 `extensions` 数组中按 `Id` 找包。`Directory` 是实际位置，`Explicit` 为 `null` 表示沿用清单默认值。

1. **没找到 ID**：看 `roots`（实际扫描目录）和 `errors`（清单错误）。安装版通常查 `<安装目录>/ext/`，源码构建查 `out/ext/`。设置了 `FUFUCODE_EXTENSION_ROOT` 时以它为准，多个根用分号分隔。同一 ID 只取先找到的包。
2. **需要补装**：只用可信、匹配宿主版本和平台的包。以 v2.4.0 为例，下载 `FuFuCode-2.4.0-win-x64-plugins.zip`，对照发布页的 `SHA256SUMS.txt` 核验。解开外层合集，再将所选插件的内层 ZIP 解到独立目录，确保得到 `ext/diagram.plantuml/manifest.json` 和同目录下的 DLL。不要把 ZIP 或多套一层的目录直接放进去。FUI 输入 `/extensions rescan`，再查状态。
3. **找到了，但显示 `off`**：确认要加载后，在终端运行 `fufucode extensions enable diagram.plantuml`。把 `enable` 换成 `disable` 可停用，换成 `reset` 则撤销手动选择，恢复该版本清单的默认值，不会卸载文件。
4. **显示 `on`，却没有效果**：`Enabled` 反映启用设置，不保证加载成功。FUI 输入 `/extensions info diagram.plantuml` 查看是否等待依赖或加载异常。桌面专用的侧聊要去 App 找；`tool.headless-ui` 则看 `ui` 命令能否找到独立程序，不看侧栏或 `Cli` 标记。

## 第一次写技能：一句变更说明

在自己已经信任的练习项目中新建 `.fumo/skills/change-note/SKILL.md`，写入：

```markdown
---
name: change-note
description: 把给定的改动写成一句面向用户的变更说明
disable-model-invocation: true
---
只根据用户提供的文字，输出一句以“修复：”开头的中文说明。
不调用工具，不补充未给出的原因或测试结果。
```

在该项目的 FUI 中用 `/capabilities skills` 找到 `change-note`，然后发送：

```text
/skill:change-note 以前切换主题后要重启才能看到新颜色，现在立即生效。
```

预期回答类似「修复：切换主题后颜色立即生效，无需重启。」`disable-model-invocation: true` 表示只有用户显式调用才加载这份说明，不是权限隔离。要撤回示例，移除刚建的 `SKILL.md` 即可。

## 什么时候需要写 SDK 2 扩展？

如果需要注册真实面板或宿主服务，可从[计划侧栏的清单](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/ext/sidebar-plan/manifest.json)和[实现](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/ext/sidebar-plan/SidebarPlanExtension.cs#L6-L27)读起。

- [清单](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Extensions/ExtensionManifest.cs#L56-L105)要求 `"sdk": 2`、`id`、`name`、`version`，并至少声明一种入口：`fumo` 是无头部件；`faces.app`、`faces.fui`、`faces.cli` 是各端部件；`bin` 是独立程序，声明 `command` 时必须同时有 `bin`。
- DLL 部件实现 [`IExtension.ActivateAsync`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Extensions/IExtension.cs#L5-L53)。通过 `IExtensionScope` 注册贡献和清理动作，停用时按登记的逆序撤回。运行数据写到 `scope.Context.DataDirectory`，不要写入安装目录。

**实现依据**：[目录扫描](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Extensions/ExtensionCatalog.cs) · [CLI 状态与启停](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliExtensionCommands.cs) · [技能发现与调用](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/Backend/Skills/SkillRegistry.cs)
