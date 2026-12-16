# CLI：命令行与脚本

用 `fufucode` 跑一轮对话、处理管道输入或导出会话。想在全屏界面里挑选历史对话、查看差异，请用 [FUI](https://github.com/iron-water/FuFuCode/wiki/FUI)。

以下示例在项目目录的 **PowerShell 7** 中运行。Windows 安装包的 `cli\ffc.exe` 是 `cli\fufucode.exe` 的短名；安装根目录的 `FuFuCode.exe` **不带参数时打开桌面端**。需要交互命令行时可明确运行 `fufucode chat`。

## 先检查，不发送消息

```powershell
fufucode --help
fufucode status --project . --json
fufucode sessions list --project . --json
```

`status` 查看项目路径、模型、端点配置、会话数量等，不会打开对话，也不能证明模型能正常回答。`sessions list` 返回按最近打开时间排序的数组，空项目是 `[]`。还没配置服务时，先[连接模型](https://github.com/iron-water/FuFuCode/wiki/Models)。

**先看本机帮助再选命令。** 未识别的首个普通单词可能被当作聊天内容，而不是报“未知命令”。不要用试跑新子命令的方式探测版本。

| 入口 | [Windows 发行版 v2.4.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) | 主线源码 2.4.13（`cdf24750`） |
| --- | --- | --- |
| 查看专门帮助 | `fufucode help graph` | `fufucode help trust`、`fufucode help team` |
| 记录“不信任此项目” | `fufucode graph trust untrusted --project .` | `fufucode trust untrusted --project .` |
| 切换模型和思考等级 | `fufucode models set MODEL_ID`，再用 `fufucode models thinking LEVEL` | 也可一次执行 `fufucode models set MODEL_ID LEVEL`；[Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen) 成员只保存到本会话 |

`MODEL_ID` 和 `LEVEL` 是占位符，分别从 `fufucode models list` 和当前模型的 `fufucode models thinking` 中选取。这两条查询都可能打开或新建会话。切换模型会保存设置，只为一轮指定模型可用 `fufucode chat --new --plan --model MODEL_ID "概括这个项目的用途。"`。

上表的信任命令会**保存选择**，不是查询。遇到未确认项目也可以先在 FUI 中查看具体资源再决定。参见[项目信任与审批](https://github.com/iron-water/FuFuCode/wiki/Permissions)。

## 一轮问答、继续追问、进入交互

```powershell
fufucode chat --new --plan "找出这个项目的程序入口，列出文件和函数名。"
fufucode --continue --plan "哪个测试覆盖了这个入口？"
fufucode chat --continue --plan
```

前两行各执行一轮。第三行没有问题也没有管道输入，会进入交互提示符 `>`。在这里输入普通问题或以下命令，每次一行：

```text
/help
/status
/models list
/models thinking
/chat /help 这个字符串在代码中出现在哪里？
/exit
```

- `--plan` 请求只读规划。省略它不会自动选只读。`--max-iterations 5` 给每轮设置正整数迭代预算，不是秒数。
- CLI 对话默认继续本项目最近打开的会话；没有会话才新建。`--continue`（`-c`）明确使用该行为。要隔离上下文用 `--new`，要锁定会话用 `--session SESSION_ID`。三种选择互斥。`--resume`（`-r`）后若跟普通单词，会把它当成 ID；只想继续并提问时用 `-c`。
- `fufucode chat --new --plan -- "--help 选项有什么用？"` 把 `--` 后的内容当作原文。交互中用 `/chat` 发送以 `/` 开头的文字。`/exit`、`/quit` 或输入结束可退出交互；前台回合中 `Ctrl+C` 请求停止并退出。

## 把 Git 差异交给模型

先确认未暂存的差异可以发送给所选模型服务。把问题和补丁一起写入标准输入，避免差异为空时误发问题：

```powershell
$patch = git diff --no-ext-diff
if ($LASTEXITCODE -ne 0 -or -not $patch) { throw '没有可审阅的差异，或 Git 命令失败' }
$body = $patch -join [Environment]::NewLine
"仅根据以下补丁列出回归风险和应补的测试：`n$body" | fufucode chat --new --plan
```

没有位置参数时，非空管道内容就是整条问题。若同时提供问题和管道，CLI 会在问题后追加 `[Piped Input]:` 和读到的内容。**v2.4.0** 在已有问题参数时只短暂等待读取（50 毫秒），慢管道可能被忽略；**主线**会读到 EOF，所以上游要关闭输出流。上例只走管道，适用于两者。

## 找到会话，查看、分叉或导出

以下 `SESSION_ID` 用 `sessions list` 返回的完整 `id` 替换。`ENTRY_ID` 是同一会话中一条消息的 ID，不是会话 ID。项目不在当前目录时，各条命令都加相同的 `--project` 路径；使用过 `--app-data` 指定数据目录时也要保持一致。

```powershell
fufucode sessions list --json
fufucode sessions show SESSION_ID --offline --json
fufucode usage show --session SESSION_ID --json
fufucode changes list --scope session --session SESSION_ID --json
fufucode sessions export SESSION_ID --format md -o ./review.md
```

- 独立的 `sessions show` 默认读已落盘记录，`summary` 最多含最近 100 条消息或摘要，`partialTail` 提示日志末尾不完整。`--live` 通过 FumoHost 打开并查看会话；交互中查看当前会话默认走实时路径。两者都是摘要，不是完整导出。
- `usage show` 统计已记录的全部分支；`changes list --scope session` 根据当前分支的写入记录整理。要看整个工作区，用 `fufucode changes list --scope workspace`。
- 导出的是当前分支。`--format md` 取用户与助手的文本，`--format json` 还可包含工具参数。省略 `-o` 时正文直接写到标准输出；指定 `-o` 要求父目录已存在且目标文件不存在。加 `--json` 只改变写文件后的回执，不替代 `--format json`。分享前检查路径、对话和工具参数。
- 想试另一种方案，从 `summary` 中找 `onCurrentBranch` 为 `true`、`role` 为 `user` 的实际提问，取其 `id`：`fufucode sessions fork SESSION_ID ENTRY_ID --json` 返回新会话的 `id`。交互中可直接执行 `/sessions fork ENTRY_ID`，成功后自动切到新会话。分叉不是 Git 分支操作。
- 指定已有会话继续问：`fufucode chat --session SESSION_ID --plan "汇总这次讨论"`。同一版本和数据目录下的 FUMO 会话也可用 `fui --session SESSION_ID` 打开。

## 提交后台任务，拿到准确的会话 ID

```powershell
$ticket = fufucode chat --new --plan --detach --json "整理项目入口与测试的对应表。" | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or -not $ticket.sessionId) { throw '未收到提交回执' }
$sid = $ticket.sessionId
fufucode sessions show $sid --live
fufucode approve list --session $sid --json
```

`--detach`（`-d`）需要问题或非空管道。成功只表示宿主已接收，**不表示模型已完成**。回执有 `sessionId`、`detached`、`delivery` 和 `model`。空闲时 `delivery` 是 `immediate`，已有回合忙碌时会作为 `followup` 排队。`show --live` 也只查看当时的状态；可以用 `fui --session $sid` 跟进。

## 脚本怎样读输出和退出码

普通前台对话把文本流式写到标准输出；提示符、诊断和错误走标准错误。`--json` 的前台对话按行输出 JSON，不是逐字增量。正常结算行含 `outcome`、`text`、`error`、`durationMs`、`toolCalls`、`model`、`usage`（最后一次报告，可为空）和 `totalUsage`（本轮累计），**没有 `sessionId`**。例如，下面的示例假设本轮无需审批：

```powershell
$lines = fufucode chat --new --plan --json "只用一句话说明什么是单元测试，不调用工具。"
$code = $LASTEXITCODE
if ($code -ne 0) { throw "对话未完成，退出码 $code" }
$result = $lines | ForEach-Object { $_ | ConvertFrom-Json } | Where-Object { $_.outcome } | Select-Object -Last 1
$result.text
```

如果需要审批，结算前可能先输出 `type` 为 `approval_request` 的行。`--json` 不等于自动批准。前台若从管道读完问题，审批时再读到 EOF 会取消请求并报错；需要人工决定时，使用交互终端，或按上面的后台流程检查待办。不要把标准错误合并进 JSON；启动失败、参数错误或中断时可能没有结算行。

| 对话退出码 | 如何处理 |
| --- | --- |
| `0` | 回合完成，或输入已被处理而未产生模型回合（`handled`）。后台提交时仅表示接收成功。 |
| `2` | 检查命令参数或审批答复；如果 `outcome` 是 `truncated`，表示回合被截断，不能当作完整结果。 |
| `3` | 运行失败，例如无法打开会话、审批被拒绝或取消。查看标准错误和可用的 `error` 字段。 |
| `130` | 操作取消或回合中断。 |

**实现依据**：[发行版参数与管道](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Cli/Program.cs) · [主线入口与退出码](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/Program.cs) · [对话输出与审批](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliChatRunner.cs#L143-L303) · [会话摘要与导出](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliSessionCommands.cs#L42-L185)
