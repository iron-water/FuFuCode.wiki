# FUI：全屏终端工作台

`fui` 是全屏终端工作台。**默认按 `Ctrl+Enter` 发送，`Enter` 换行**。想找上次对话，启动时用 `fui --continue`，已在界面中则用 `/resume`。脚本、管道或 JSON 输出请用 [CLI](https://github.com/iron-water/FuFuCode/wiki/CLI)。

## 启动时选哪条会话？

在项目目录的交互终端中选一条运行。`SESSION_ID` 是占位符，用 `fufucode sessions list --project . --json` 中目标 FUMO 会话的 `id` 替换。

| 终端命令 | 效果 |
| --- | --- |
| `fui --help` | 打印启动选项后退出，不打开会话。 |
| `fui --project .` | 从空白对话开始。可能复用本项目中未被占用的空会话，不会自动接上最近有内容的对话。省略 `--project .` 也使用当前目录。 |
| `fui --project . --continue` | 在本项目最近打开的 FUMO 会话中优先选不是已知空白的记录。只有空会话时可回退到空会话；没有候选时会报错，改用 `fui` 开始。 |
| `fui --project . --session SESSION_ID` | 打开指定会话，检查项目归属。支持唯一 ID 前缀，重名时用完整 ID。不能和 `--continue` 一起用。 |

`--project` 指向工作目录，`--app-data` 指向存放设置与会话的数据目录。要从 CLI 接过一条会话，除了会话 ID，还要对齐项目、数据目录和客户端版本。找不到会话时先核对这些信息，参见[故障排查](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting)。

## 第一次提问

1. 如果全屏界面出现前询问[是否信任项目](https://github.com/iron-water/FuFuCode/wiki/Permissions)，先看路径和列出的资源。`1` 信任，`2` 不加载项目技能、脚本与 MCP 配置但继续启动，`3` 退出且不记录选择。这与是否允许模型修改文件是两个决定。
2. 还没有模型时，输入 `/connect`，按提示选择提供商、确认地址与协议、配置凭据和模型。向导中用 `Enter` 继续。详见[连接模型](https://github.com/iron-water/FuFuCode/wiki/Models)。
3. 新建 FUI 会话会请求**完全访问**。首次只想读代码，先在输入框单独提交 `/mode plan`，确认显示“只读规划”。`/mode` 可打开模式选择器；`/plan` 查看的是待办清单，不会切换权限。`Shift+Tab` 在请求编辑、自动批准、完全访问间循环，不含只读规划。
4. 输入“找出项目入口，给出文件路径和函数名”，按 `Ctrl+Enter`。回答出现后，按 `Ctrl+F` 搜索正文，或用 `/context usage` 查看已记录的用量。

## 看帮助、找命令、改按键

- `F1`、空输入框按 `?` 或执行 `/help` 打开按键帮助。用 `↑`、`↓` 或 `PgUp`、`PgDn` 滚动，按 `Esc` 关闭。
- `Ctrl+P` 或 `/commands` 打开命令面板。输入关键词筛选，`↑`、`↓` 选择，`Enter` 执行或进入相应选择器，`Esc` 返回。
- 直接输入 `/` 也能看候选（`main` 按使用频率优先排序）。`Tab` 补全；候选打开时，`Ctrl+Enter` 执行选中的斜杠命令。带参数的命令如 `/mode plan` 要整行提交。要把开头的 `/` 当作正文，写成 `//`，如 `//help 这个路径在哪里定义？`。弹窗与选择器开启时仍支持 `PgUp`/`PgDn` 与消息区回看历史记录。
- `Ctrl+Alt+S` 或 `/settings` 打开与桌面端同构分类及权限锁一致的设置中心。进入分类后可用 `↑`、`↓` 选项；搜索框为空时，`←`、`→` 调整支持直接修改的控件，空格切换开关，`Esc` 返回。`/settings keys` 查看和修改可自定义的快捷键。`/panel` 可开关随包提供的 `sidebar.sessions` / `info` / `context` / `plan` 等左右侧栏标签。

**终端分不清 `Enter` 和 `Ctrl+Enter`？** 从命令面板进入“设置与配置” → “编辑与输入” → “Enter 方案”，改成“Enter 发送”。也可用下面两条命令中的一条切换：

| 输入框命令 | 空闲时 | 回合运行中 |
| --- | --- | --- |
| `/settings set enter-scheme newline`（默认） | `Ctrl+Enter` 发送，`Enter` 换行 | `Ctrl+Enter` 插话，`Shift+Enter` 排队，`Enter` 换行 |
| `/settings set enter-scheme send` | `Enter` 发送，`Shift+Enter` 换行 | `Enter` 插话，`Ctrl+Enter` 排队，`Shift+Enter` 换行 |

插话用于补充当前任务，排队用于让下一条请求等当前回合结束。普通输入框中 `Alt+Enter` 也能换行，`Alt+↑` 尝试取回最后一条待发消息。上表不适用于弹窗、选择器或连接向导，那里按界面提示操作。

`/settings show` 查看配置概览；`/settings path` 显示并尝试复制 FUI 配置文件路径。用外部编辑器修改后执行 `/settings reload`。终端识别或按键仍异常时，运行 `/doctor terminal` 查看终端诊断。

## 在界面里找回和切换会话

1. 按 `Ctrl+Alt+O` 或执行 `/resume`。这是**跨项目**选择器，不必先切换工作目录。输入标题、项目名、路径或 ID 筛选。注意看路径和选中行，别只看相似标题。
2. 用 `↑`、`↓` 选中目标，按 `Enter` 切换，`Esc` 取消。知道 ID 也能执行 `/resume SESSION_ID`；按前缀匹配时先查当前项目。切换前应等当前回合结束，或先 `/stop`。
3. 如果列表里没有预期的记录，按 `Tab` 切换扩展列表，或直接执行 `/resume all`。它可以显示空会话、不可读记录等，**不代表每一条都能恢复**；项目目录已经不存在的记录也可能不显示。

| 想做的事 | 输入框命令或默认快捷键 |
| --- | --- |
| 给会话取个好找的名字 | `/rename 入口与测试核对` |
| 在当前项目重新开始 | `Ctrl+Alt+N` 或 `/new`。`/clear` 是它的别名，不是删除历史。 |
| 从过去的一次提问尝试另一条思路 | `/fork`，从当前分支的用户消息里选择分叉点，成功后进入新会话。 |
| 保留当前标签，另开空白会话 | `/tab new`。`/tab clone` 则是另一个标签查看同一会话，不会分叉。 |
| 切换已打开的标签 | `/tab` 打开列表，或用 `/tab next`、`/tab prev`。 |

**版本差异：** [Windows 发行版 v2.4.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) 还有 `/resume tree` 和 `/move`，扩展列表可包含归档记录。主线源码 2.4.13（`cdf24750`）不再提供这两个入口；新增的 `/team` 用于 [Labmen 协作](https://github.com/iron-water/FuFuCode/wiki/Labmen)，不是普通会话选择器。两版都可使用 `/resume` 和 `/resume all`。

## 对话中的常用操作

| 任务 | 操作 |
| --- | --- |
| 切模型或思考等级 | `Ctrl+Alt+M` / `/model` 选模型，再按提示选档位。只改当前模型的等级用 `Alt+T` / `/thinking`。`Ctrl+T` 只切换思考块的显示。 |
| 找回输入，不是搜索回答 | `Ctrl+R` / `/history` 搜索输入历史，选中后回到草稿。查回答用 `Ctrl+F` / `/transcript`。 |
| 附上项目文件 | 输入 `@` 和部分路径后按 `Tab` 选择，或用 `/attach` 浏览；`/attach preview` 预览，`/attach detach` 移除附件。发送前核对附件。 |
| 粘贴、复制和撤销 | `Ctrl+V` 或 `Shift+Insert` 粘贴，`Alt+V` 尝试粘贴图片；选中文字后 `Ctrl+Shift+C` 复制。`Ctrl+Z` 撤销输入编辑，不会回滚工作区。 |
| 阅读长回答 | `PgUp`、`PgDn` 翻页；向上滚动后 `Ctrl+End` 跳回最新消息。`Ctrl+O` 在工具详情和折叠之间切换。 |
| 看代码变化 | `/diff` 从 Git 变更列表选文件看差异；`/diff review` 直接显示工作区变更概览，不会请求模型审查。 |
| 处理工具审批 | 看清操作后 `F2` 同意一次、`F3` 或 `Esc` 拒绝。只有提示明确提供 `F4` 时，才可允许本会话在该目录启动命令。 |

## 在终端看团队（主线 2.4.13）

输入 `/team` 打开拓扑。用 `/team summon 目标` 会直接发起任务；想精确指定两个只读成员，先用 [Labmen 的 JSON 示例](https://github.com/iron-water/FuFuCode/wiki/Labmen)，再回来查看。

| 在拓扑或收件箱内 | 操作 |
| --- | --- |
| 选择和查看 | `←`、`→` 切团队，`↑`、`↓` 选节点，空格折叠或展开子团队。可点小地图定位，`B` 展开账单，`PgUp`、`PgDn` 翻页。 |
| 进入对话和处理消息 | `Enter` 跟随成员，`Tab` 切换收件箱。选中提问按 `Enter` 回答；审批需回到原会话。`Esc` 返回或取消。 |
| 干预任务 | `N` 调集，`S` 发送后续要求，`I` 插话，`X` 再按一次确认停止。`P` 发布分叉，先看[工作区说明](https://github.com/iron-water/FuFuCode/wiki/Workspaces)。 |
| 改变成员关系与策略 | `A` 将当前普通会话接入所选操作者，`L` 选择整队存活策略（`1–4` 后按 `Y` 确认），`D` 删除的是**整队**。核对目标后才按 `Y` 确认。 |

切到拓扑不等于关闭对话。最后一个对话窗口关闭后，团队还受 `team lifetime` 策略约束；不要只靠普通对话的退出选项判断团队能否继续。

## 停止与退出不是同一件事

- **只停当前回合：** 用 `/stop`。普通输入框没有候选、选区或其他弹窗时也可按 `Esc`。`Ctrl+C` 有选区时先复制；没有选区时，运行中会停止，空闲有草稿会清空，空闲且无草稿会请求退出。
- **退出 FUI：** 按 `Ctrl+D`，或执行 `/quit`（也可用 `/exit`）。仍有标签在运行或等待审批时，默认会询问“后台继续”还是“停止任务”。确认后会记住选择；要恢复询问，执行 `/settings set exit-while-running ask`。
- **回来看后台任务：** 重新运行 `fui --session SESSION_ID`，或用 `/resume` 根据标题和项目定位。多条会话并行时不要只依赖 `--continue` 猜测目标。

**实现依据**：[发行版命令表](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Fui/Workbench/FuiCommands.cs) · [主线命令表](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fui/Workbench/FuiCommands.cs#L10-L69) · [回车方案](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fui/Settings/FuiSettings.cs#L20-L68) · [会话选择](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fui/Runtime/FumoTuiSession.cs#L292-L344) · [退出策略](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fui/Workbench/TuiController.Tabs.cs#L609-L652)
