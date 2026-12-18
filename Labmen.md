# Labmen：让两个成员分别核对文档和测试

**本页对应[主线源码 2.4.13](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5)，不是 Windows v2.4.0 下载版。** 先看 `fufucode --help`，确认列出了 `team` 再运行 `fufucode team help`。旧版请先看[如何构建并隔离试用](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test)。

普通对话就能分派任务，不必切到另一个开发模式。每个成员有自己的会话、记录和工作区权限。可以在对话里提出这样的要求：

> 用两个 `shared_ro` 成员分别查 README 中的测试命令和测试项目里的入口。各自引用路径和行号。最后对照两份报告，列出不一致之处。不要执行命令或修改文件。

成员报告是证据线索，不是实际测试结果。想精确指定工作区和拿到每份原始报告，可以用下面的 CLI 示例。

## 一次运行，按任务顺序取结果

在带有 README 和测试的小项目里打开 **PowerShell 7**。先[配置模型](https://github.com/iron-water/FuFuCode/wiki/Models)，确认项目内容可以交给这个服务。用 `fufucode host status` 确认同版本 FumoHost 正在运行，必要时用 `fufucode host start`。若项目需要确认[信任](https://github.com/iron-water/FuFuCode/wiki/Permissions)，先核对配置。

```powershell
$job = @'
{
  "action": "summon",
  "goal": "核对项目如何运行测试",
  "doneWhen": "报告引用可复查的文件和行号，没找到就明确说明",
  "workspace": "shared_ro",
  "tasks": [
    {"name": "docs", "prompt": "只读 README，找出测试命令，给出路径和行号。没有就说明未找到。"},
    {"name": "tests", "prompt": "只读测试目录，找一个测试入口，给出路径、行号和它验证的行为。"}
  ]
}
'@
$raw = $job | fufucode team invoke --project . --wait --json
$code = $LASTEXITCODE
if (-not $raw) { throw "没有收到结果，退出码 $code。检查错误提示和 team list。" }
$batch = $raw | ConvertFrom-Json
$batch.teamId
$batch.members | Format-List name, id, state, result, outputWarning
if ($code -ne 0) { Write-Warning "本批未全部成功，退出码 $code" }
```

- `shared_ro` 把成员的工具效应限制在读取和会话操作。它不禁止模型请求，也不免除费用。普通 `team summon "目标"` 使用模板和上级授权，内置默认模板通常是**共享可写**的。工作区选择见[工作区与检查点](https://github.com/iron-water/FuFuCode/wiki/Workspaces)。
- `--wait` 只等**本次新建**的成员，按 `tasks` 顺序输出。两人都 `idle` 时退出码为 `0`；拿到结果但有失败或取消时为 `3`。`idle` 只说明这一轮已结束，仍要核对报告、路径和 `outputWarning`。CLI 不会另请模型汇总。
- 想限制自己等多久，加 `--timeout 60`，单位是秒，作用于整批等待。**不指定就不设等待期限，超时也不会停止成员。** 若终端没返回，用另一个同数据目录的终端查看 `team list` 和 `team status`，不要重新调集一遍。
- `doneWhen` 是验收说明，不是要执行的命令，也不会自动开启发布核验。任务可单独指定 `template`、`workspace`、`model` 和 `effort`。先查可用模型与档位；若超出模板、锁或宿主授权，调集可能被拒绝。

## 先取回执，稍后再查

下面是**替代上例执行部分**的写法。复用上面的 `$job`，不要两种都跑，否则会发起两批任务。

```powershell
$created = $job | fufucode team invoke --project . --json | ConvertFrom-Json
if ($LASTEXITCODE -ne 0 -or -not $created.createdMemberIds) { throw '未获得调集回执' }
$team = $created.teams[0]
$team.id
$team.members | Format-Table name, id, operatorId, workspace, state
$created.createdMemberIds
```

省略 `--session` 时，CLI 创建一个无窗口的起始会话，它也在 `members` 中，`operatorId` 为空。回执中的 `createdMemberIds` 才是这批新成员。要在已有会话中调集，在 `invoke` 后加 `--session SESSION_ID`。

```powershell
$report = fufucode team read_result $team.id --json | ConvertFrom-Json
$report.teams[0].members | Where-Object { $_.id -in $created.createdMemberIds } |
    Format-List name, state, waitingFor, result
```

`read_result` 返回当时的快照，不等待成员完成。`running` 还在处理，`suspended` 或 `waiting` 时检查收件箱和等待关系。`failed`、`canceled` 都不等于成功。

## 跟进团队

下表中 `TEAM` 换成团队 ID，`MEMBER`、`OTHER` 换成成员 ID，不是显示名。`--json` 让普通快照紧凑输出；`--wait --json` 的批次结果格式与快照不同。

| 要做什么 | 命令 |
| --- | --- |
| 找回团队，查看连接、成员和收件箱 | `fufucode team list`，再用 `fufucode team status TEAM` |
| 给成员排一条后续任务 | `fufucode team send TEAM MEMBER "补充测试文件的路径"` |
| 在本轮插话，不强行打断已启动的工具 | `fufucode team steer TEAM MEMBER "只看单元测试"` |
| 等一个成员，最多等 60 秒 | `fufucode team wait TEAM MEMBER 60` |
| 临时引介两名成员，连接保留 300 秒 | `fufucode team connect TEAM MEMBER OTHER --timeout 300`，省略期限则不自动到期 |
| 查看账单 | `fufucode team bill TEAM --json`，看 `teams[0].bill` |
| 停止成员及其下属，不撤销已经发生的修改 | `fufucode team stop TEAM MEMBER` |

**[桌面 App](https://github.com/iron-water/FuFuCode/wiki/Desktop)** 用 `F6` 在对话和拓扑之间切换，顶部功能区含「调集」「存活策略」「接入当前对话」「删除整队」「收件箱」与「统计」。**[FUI](https://github.com/iron-water/FuFuCode/wiki/FUI)** 输入 `/team`，左右键切换团队，上下键选成员，空格展开子团队，`Tab` 看收件箱，`Enter` 跟随成员或处理待办，`L` 选存活策略，`B` 看账单。跟随时请核对成员及其工作区。

`main` 默认还会根据 `settings.json` 中的 `teamReports` 控制上行汇报节奏（支持在 App/FUI 设置页与 CLI 调整）：默认 `completionDelivery = "pull"` 仅在自然回合按结果游标摘要未读成果，`busyOperatorSend = "in_turn"` 在安全点插队消费而不制造幽灵回合，`idleRootSend = "passive"` 避免普通上行汇报擅自唤醒空闲根对话。

## 什么时候发消息，什么时候发到事实板？

成员用 `msg` 沿连接发消息、提问、答复。同队不意味着彼此都能私聊。想让某人现在行动，给它 `send` 或 `steer`。想留一条所有人都可以查的约定，用 `board`，发帖本身不会叫醒普通成员。

```sh
fufucode team board post TEAM "核对范围" "只统计单元测试，报告附路径和行号。"
fufucode team board list TEAM
fufucode team board read TEAM ENTRY_ID
```

标题用一行。`list` 看 `teams[0].board`，取条目的 `id` 替换 `ENTRY_ID`，`read` 看 `entry.body`。

## 等待时，应该由谁处理？

查看 `teams[0].inbox` 的 `delivery`、`to`、`from`，再对照成员的 `waitingFor`：

- **`ask` 且 `to` 是 `human`**：在 App 侧栏收件箱回复或在 FUI 收件箱按 `Enter`。CLI 用 `fufucode team reply TEAM RECEIPT_ID "只统计单元测试"`。优先使用问题唯一的 `receiptId`，仅唯一匹配时可用原 `id`；成员间的双向 `ask` 也要求答复方同时具备有效回程连线。普通消息、发帖不能解除这次提问。
- **`approval`**：这是工具执行申请。FUI 按 `Enter` 前往原会话；CLI 用 `fufucode approve --session MEMBER list` 查看详情，`MEMBER` 取请求的 `from`。核对后用 `fufucode approve --session MEMBER reject REQUEST_ID` 拒绝，确实同意才把 `reject` 换成 `accept`。`team reply` 不能授权。
- **`publish_check` 或冲突**：先核对目标分支和封存版本，按[工作区交付步骤](https://github.com/iron-water/FuFuCode/wiki/Workspaces)处理。确认冲突通知不会自动合并文件。
- **没有人的待办**：检查被等待成员的状态，或重新打开团队中的对话。`result` 是报告，无须答复。

## 关掉窗口以后

切到拓扑、收件箱或设置不会解除已有对话窗口的挂钩。只开拓扑或只读观察不会新增对话挂钩。`fufucode team lifetime TEAM suspend` 改的是**最后一个对话窗口离开团队时**的策略，不是立即暂停。

| 策略 | 行为 |
| --- | --- |
| `auto` | 无窗口起源可继续；交互团队若近 5 分钟内还有别的窗口离开过该队则挂起，否则取消下属任务。 |
| `suspend` | 挂起可暂停的工作，重开团队对话时尝试恢复。 |
| `cancel` | 取消下属任务，不回滚文件。 |
| `finish` | 允许宿主在没有窗口时继续，不会替人回答问题或批准操作。 |

## 怎样读账单

`effectiveParallelism` 是活跃时间总和与墙钟耗时之比，不等于比单个模型快多少。`lossSeconds` 是墙钟时间与估算关键路径的非负差值。没有串行对照，不能从这两项推出加速倍数。

如果 `unknownTokenMessages` 大于零，`tokens` 只是已知部分。界面中 `≥` 表示下界，`?` 表示用量未知；没有发布或缺失用量时，`tokensPerPublication` 为空。`publishChecks` 是核验请求数，`verifiedPublications` 才是核验后成功发布的次数。`completionMet` 是可选脚本的判断，不是人工核验或测试通过的证明。

**实现依据**：[CLI 参数](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliTeamCommands.cs) · [批次等待](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliTeamCommands.Wait.cs) · [调集与权限](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Summon.cs) · [团队和账单字段](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Hosting/Labmen.cs) · [窗口策略](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamHooks.cs)
