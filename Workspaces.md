# 工作区、检查点与分叉交付

**本文对应[主线 2.4.13](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/build/Version.props#L15)**。[下载包 v2.4.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) 没有下文的 `fufucode team` 命令。

工作区是会话实际读写文件的目录。普通会话用**检查点**比较和还原文件。[Labmen 团队](https://github.com/iron-water/FuFuCode/wiki/Labmen)选用 `fork` 时，成员先在独立目录修改文件，`team publish` 尝试把已封存的版本合入团队分支，`team export` 才把该分支的变更提交到本地项目。

## 成员改的文件会马上出现在我的项目里吗？

取决于调集时选的 `workspace`。用 `fufucode team status TEAM` 看 `teams[0].members`，不要只看任务描述。下文的 `TEAM` 是团队 ID，`MEMBER` 是成员 ID。

| `workspace` | 成员能做什么 | 适合什么任务 |
| --- | --- | --- |
| `none` | 只允许会话类操作，不授予文件读写工具 | 根据已提供的材料整理结论 |
| `shared_ro` | 读取上级工作区，不能写文件或执行命令；其他人改动的文件仍可能变化 | 查找代码、核对文档 |
| `shared_rw` | 与上级共用同一份文件。上级直接在项目目录工作时，成员的写入立即影响项目，无需发布 | 已分好互不重叠的文件，接受直接修改 |
| `fork` | 在独立目录中工作。常规文件修改先留在该分叉里 | 试验方案、并行修改、审阅后再决定是否接入项目 |

内置 `default` 模板使用 `shared_rw`。用 `team invoke` 调集时，`tasks` 单项的 `workspace` 优先于顶层 `workspace`，再看模板。未指定模式和模板时，若上级是 `none` 或 `shared_ro`，则沿用上级模式。模板锁定、上级权限和宿主策略仍可限制或拒绝调集。`fork` 内再派共享成员，共享的是**上级分叉**，不是原项目。

**独立目录不是系统沙箱。** 不要假设分叉就是项目的 Git worktree，成员目录不一定有 `.git`。若允许命令、网络或外部工具，仍可能影响目录外的资源。只需调查时优先选 `shared_ro`，参见[只读协作示例](https://github.com/iron-water/FuFuCode/wiki/Labmen)和[权限与审批](https://github.com/iron-water/FuFuCode/wiki/Permissions)。

## 普通会话：先比较，再还原

检查点是宿主记录的工作区文件版本，并不向项目分支提交代码。会话可以记录初始状态，以及受跟踪的写入前后或回合结束时的状态。**检查点不可用或某次记录被跳过时，编辑仍可能成功**。先看实际记录，不要假定每次操作都有撤销点。

1. 在桌面 App 的「内核时间线」查看「工作区检查点」。也可在提供 `workspace` 工具的对话里要求：“列出本会话检查点，用 `diff` 比较最近两次，只展示差异，不还原。”`list` 和 `diff` 是工具动作，不是 CLI 子命令；不指定 `from` 和 `to` 时，`diff` 比较最早与最新的记录，而不是当前未记录的现场。
2. 保存需要保留的本地改动，暂停其他写入者。检查点针对工作区文件，不区分是你、模型还是别的进程改的。还原可能覆盖同一目录里的其他编辑。
3. 会话空闲时，在目标记录上点「还原到此」。这条桌面还原路径会先记录还原前的现场，再恢复文件。它不会删除对话历史，也不能逆转已执行的命令、运行中的进程、数据库服务或网络请求。还原后重新读文件并验证。

### 为什么看不到检查点？

- 先检查启动参数 `--checkpoints auto`、`--checkpoints on`、`--checkpoints off`（或 `--no-checkpoints`）。它优先于项目 `.fumo/workspace.json` 的 `checkpoints`，再到全局 `fumo.checkpoints`。默认 `auto` 有文件数和体积限制，`on` 解除默认规模限制，但不绕过项目显式上限或目录限制。
- **开关和存储后端是两件事。** 主线新会话默认优先使用 FuFuReFS.Store（`refs`），不可用时可回退到影子 Git（`shadow-git`，需要 `git`）；已有时间线保留原有检查点格式。不要拿项目提交号或另一个会话的 ID 当作还原目标。
- **团队 `fork` 另有封存机制。** 宿主为分叉成员和共享该分叉的子成员关闭普通会话检查点，在符合条件的回合结束时封存文件。普通时间线没有记录，不等于团队没有版本；普通会话的检查点也不能交给 `team publish`。

## 团队分叉：封存、发布、导出分三步

若最终要导出，**在这个团队第一次为该项目创建分叉之前**，先到项目的 Git 根目录确认已有本地分支和至少一次提交，建议从干净的工作树开始。非 Git 目录、游离 HEAD 或尚无提交的分支即使可以建立快照，也不能事后补建仓库或切换分支来补绑这份快照。

```sh
git status --short --branch
git log -1 --oneline
```

### 1. 调集分叉成员，等候封存

以下是 PowerShell 7 示例。在目标项目中执行，按需替换任务。它会实际调集一名成员；`doneWhen` 是验收条件文本，不是自动运行的测试，也不会自行开启人工核验。

```powershell
'{"action":"summon","workspace":"fork","goal":"只修正 README.md 中的错字，列出改动，不发布。","doneWhen":"只改错字，不改变命令示例。"}' | fufucode team invoke
```

把返回的 `teams[0].id` 和 `createdMemberIds[0]` 分别代入 `TEAM` 和 `MEMBER`：

```sh
fufucode team wait TEAM MEMBER 60
fufucode team read_result TEAM MEMBER
```

这里最多等 60 秒，超时只结束等待，不会停止成员。`read_result` 返回团队快照，在 `teams[0].members` 中按 `id` 找到成员，核对 `workspace`、`state`、`result` 和 `outputWarning`。结果是成员的报告，不是文件差异。回合阻塞或同一分叉还有其他成员运行时，宿主可能尚未封存最新修改。

### 2. 发布到团队分支

`fufucode team publish TEAM MEMBER` 只接受本团队的 `fork` 成员，使用其**最近一次已封存的版本**，不读取仍在变化的文件。它会尝试推进团队内部的分支，**不修改原项目工作树，不创建项目提交，也不推送**。若提示没有新检查点，先等回合结束。**没有核验要求时，命令可能直接发布，不要用来预览。**

#### 需要人工核验时怎么做？

目标成员或发起发布的成员受 `requirePublishCheck` 限制时，宿主会拦下未经核验的发布并向人类发出请求。若要主动为目标成员开启这项要求，先等该成员及其下属空闲，再在发布前执行（PowerShell 7）：

```powershell
'{"requirePublishCheck":true}' | fufucode team policy TEAM MEMBER
```

1. 发起 `fufucode team publish TEAM MEMBER` 后，用 `fufucode team status TEAM` 查看 `teams[0].inbox` 中宿主发给人类的 `publish_check`。`refs` 依次为分支、目标基线、**候选封存版本**、目标成员。核对实际修改、团队 `doneWhen` 和本批附加条件（如有）。
2. 确认无误后，由人执行 `fufucode team publish TEAM MEMBER --verified-generation FULL_ID`。`FULL_ID` 填候选的完整 ID（`refs[2]`），不是基线、成员 ID 或通知 ID。也可在桌面或终端团队收件箱选择「核对封存版本」→「确认核验并发布」。
3. 核验只授权本次发布。短前缀、旧版本、重复请求或成员自行确认都无效。候选或目标基线变化时，重新查看当前请求并复核。用 `fufucode team bill TEAM` 查看 `teams[0].bill`：`publishChecks` 统计核验请求，`verifiedPublications` 只统计核验后成功的发布。

#### 收到冲突提示，还是已经发布失败？

| 看到的情况 | 如何处理 |
| --- | --- |
| 收件箱 `conflict` 或 `conflict_interrupted` | 前者提示同一合入目标的独立分叉共同修改了某条路径，不代表合并一定失败；后者表示监测中断，需要人工复核。协调后由人执行 `fufucode team resolve-conflict TEAM NOTICE_ID`，填该条通知的 `id`。只解除这条提示，不合并文件。没有提示也不能保证无冲突。 |
| 发布返回的 `message` 提示冲突或分支已被推进 | 本次发布没有推进分支。若有冲突，成员的封存版本和工作文件仍可检查；协调修改、重新封存后再发布。若只是别人先推进了分支，核对新基线后再重试。不要只凭退出码判定成功。 |
| 嵌套分叉已发布，但同步到上级被跳过、冲突或失败 | 子分支的发布仍然保留。先核对上级目录是否已收到修改，再由上级逐层封存、发布到团队根分支。不要直接导出子分支。 |

### 3. 人工导出到真实 Git 仓库

这一步会**写入真实项目**。先核对该项目团队根分支自基线或上次成功导出以来的全部已发布变更，确认都应进入同一次本地提交。

- 仍在创建分叉时绑定的仓库与本地分支上，`HEAD` 与基线或上次成功导出后的提交一致。工作树、暂存区都要干净，不能有未跟踪的非忽略文件。
- 要导出的路径不能夹带首次分叉时已有的未提交编辑。即使后来清理了现场，路径重叠仍会被拒绝。宿主按目标仓库的忽略规则过滤路径；没有可导出的 Git 变更时不会创建空提交。
- 未发布的成员文件、未合入根分支的子分支或没有可验证 Git 基线的快照不能直接导出。遇到拒绝，先保留自己的工作并核对提示，不要强制重置仓库。

检查通过后，**由人执行** `fufucode team export TEAM`。若有多个项目的顶层分叉，用 `fufucode team export TEAM MEMBER` 指定目标项目的顶层 `fork` 成员。**成员 ID 用来选项目，不是只导出该成员的修改。**

成功后，宿主创建一个本地提交，快进当前分支并更新工作树和暂存区，**不会推送到远端**。用 `git show --stat HEAD` 和 `git status --short --branch` 复核，再按项目流程测试、审阅。若导出在写绑定前意外中断，`main` 支持显式重跑 `fufucode team export`：当仍停留在原基线且工作树干净时按预写记录重建导出，当 `HEAD` 恰为预写核验提交时仅补完记录而不重复提交；若目标漂移或有未清理改动则拒绝恢复并保留现场。

## 哪些版本会保留？

- 回合结束不会删除分叉。使用 FuFuReFS.Store 时，被后续发布取代的团队根分支版本也受保护，导出失败不会解除这项保护。成功导出并记录后，若根分支仍对应这次导出，宿主可解除对旧版本的额外保护。其他引用（如事实板钉住的版本）、嵌套分叉和未封存文件不会随这次清理而删除。不要把已导出的历史版本当作永久备份。
- `fufucode team delete TEAM` 删除**整个团队**和由它调集的成员会话，安排回收独立工作区；原对话与接入的会话保留。它不能只删一个成员。先保存所需结果，处理未决提问、审批并等成员和发布操作结束，再考虑删除。

## 实现依据（2.4.13）

- 普通会话：[检查点后端](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/Workspace/CheckpointBackends.cs#L115-L170) · [时间线还原](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/Workspace/WorkspaceTimeline.cs#L229-L262)
- 团队：[CLI 命令](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliTeamCommands.cs#L13-L46) · [工作区选择](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Summon.cs#L112-L135) · [回合封存](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Wait.cs#L109-L134)
- 发布：[核验请求与发布](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Workspace.cs#L107-L208) · [上级同步](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Workspace.cs#L209-L249) · [冲突提示](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Conflicts.cs#L269-L324)
- 导出：[项目选择与清理](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.WorkspaceLifecycle.cs#L104-L145) · [Git 导出校验](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/Workspace/WorkspaceBranch.Export.cs#L49-L122) · [版本保留](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/Workspace/WorkspaceBranch.Retention.cs#L5-L63) · [整队删除](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Retirement.cs#L8-L54)
