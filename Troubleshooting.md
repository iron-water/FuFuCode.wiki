# 故障排查

**升级后连不上，或历史会话突然变空？先核对运行的是哪份程序、它在读哪个数据目录、你打开的是哪个项目。** 不要先重装、删数据或重发任务。以下命令在 Windows 上的 PowerShell 7 中执行；以 `/` 开头的是 [FUI](https://github.com/iron-water/FuFuCode/wiki/FUI) 输入框里的命令。

## 找不到 `fufucode` 或 `fui`，或帮助和文档不同

新开一个终端，先查命令来自哪里：

```powershell
Get-Command fufucode, fui -All | Format-Table Name, CommandType, Source
```

- **安装版**：安装程序会把 `cli` 和 `fui` 加到用户 `PATH`。旧终端仍找不到时，退出整个终端程序再打开。若有多份，先确认两条命令来自同一套安装，不要混用旧版和新版。
- **ZIP 版**：按[安装指南](https://github.com/iron-water/FuFuCode/wiki/Getting-Started)核对同一发行页的 `SHA256SUMS.txt`，不匹配就不要运行。完整解压到独立目录，在能看到 `cli`、`fui`、`host` 的目录中用 `.\cli\fufucode.exe --help` 和 `.\fui\fui.exe --help` 绕开 `PATH` 检查。若两份帮助都能显示，用 `$env:Path = "$PWD\cli;$PWD\fui;$env:Path"` 临时修正当前窗口的路径，再查一次 `Get-Command`。不要只复制两个 EXE，它们还依赖包里的共享运行时。
- **源码构建**：下文的 `fufucode`、`fui` 代表你选定的 CLI、FUI。若没有安装到 `PATH`，请用[同一次构建](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test)的实际入口替换，别无意中调用已安装的版本。

确认来源后看 `fufucode --help` 和 `fui --help`。以下特征用来区分这两份版本，不能精确判定其他构建的版本号。

| 版本 | CLI 帮助中的特征 | 与本机 FumoHost 通信的协议 |
| --- | --- | --- |
| [Windows x64 发行版 v2.4.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) | 有 `graph`，没有 `team` | [v2](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Core/Hosting/HostProtocol.cs#L21) |
| [源码 2.4.13（`cdf24750`）](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/build/Version.props#L15) | 有 `team`、`trust` | [v3](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Hosting/HostProtocol.cs#L21) |

不要靠试跑 `team list` 探测版本。旧 CLI 可能把不认识的普通单词当成聊天内容发出。

## 报「协议版本不一致」或 FumoHost 连不上

```powershell
fufucode host status --json
```

先看 `dataRoot`（本次使用的数据目录）、`executable`（客户端找到的宿主程序）、`running` 和 `error`。有端点记录时，`endpoint.Protocol` 是记录里的宿主协议。**这条命令返回 0 也可能是 `running: false`。**

| 看到的情况 | 下一步 |
| --- | --- |
| 「协议版本不一致：宿主 2，客户端 3」或反过来 | 这是本机程序不匹配，改模型地址无效。用匹配宿主的旧客户端继续原任务；要试另一版，按下方隔离数据。 |
| `executable` 为空或指向另一套安装 | 检查包内 `host\FumoHost.exe` 或同批构建的宿主。曾设置过 `FUFUCODE_HOST_EXE` 的，核对它是否指向旧程序。`executable` 是启动候选，不证明正在运行的进程就是它。 |
| `running` 为 `false`，没有端点、没有连接错误 | 确认目录和宿主程序都正确后，运行 `fufucode host start`，再查状态。 |
| 有连接错误，或启动后又退出 | 在同一数据目录运行 `fufucode host log --lines 30`，对照报错时间查看。不要手删 `host.lock` 或 `endpoint.json`，也不要反复启动。 |
| `running` 为 `true`，没有错误 | 本机宿主可达。用 `fufucode host status` 查看活跃和排队回合；模型是否能回答要另外检查。 |

### 两个版本怎样安全切换？

**一个数据目录至多运行一个宿主。不同版本各用一个目录。** CLI 和 FUI 显式传入的 `--app-data` 优先于 `FUFUCODE_DATA_ROOT`；两者都没指定时，Windows 默认用 `%LOCALAPPDATA%\FuFuCode`。`--project` 只选项目，不会分开宿主和会话数据。

要试另一个版本，新开一个专用 PowerShell 窗口，选好该版本的程序，**只运行一次**下面这段，不要同时传 `--app-data`：

```powershell
$env:FUFUCODE_DATA_ROOT = Join-Path $env:LOCALAPPDATA ('FuFuCode-check-' + [guid]::NewGuid().ToString('N'))
$env:FUFUCODE_DATA_ROOT
fufucode host status --json
```

确认 `dataRoot` 和刚输出的路径相同，`executable` 属于目标版本，再在这个窗口启动宿主或 FUI。新目录没有原来的会话和端点设置是正常的。**它不隔离项目文件，也不清除系统凭据或环境变量。** 测试请另选不含敏感信息的小项目。

记下新路径，下次用同一目录，不要重新生成。回到原版时，使用原窗口、原程序和原数据目录。关闭测试窗口不会删除目录，也不代表宿主已停止。若确需停宿主，先确认其他窗口、后台任务和团队都不用它，再用**与该宿主匹配的 CLI** 再次核对 `dataRoot`，在同一窗口运行 `fufucode host stop`。提示忙碌就等任务结束，不强制停止。

## 宿主正常，但没有模型或请求失败

在项目目录运行 `fufucode status --project . --json`。这查的是**本地配置**，不是向服务商试发请求。

- `endpoint` 为空：先排除读错数据目录。确实未配置时，在 FUI 用 `/connect` 连接服务；同一服务换模型用 `/model`。服务不提供模型目录时，可在 `/connect` 中手动输入服务商给出的模型 ID。
- 服务要求凭据：查看 `endpoint.credentialConfigured`。`true` 只说明当前 CLI 能找到值。若刚在新窗口配置环境变量，已经运行的宿主不会自动继承；确认空闲后按上节平滑停止，再从准备好变量的窗口启动。
- 收到 `401/403`：核对凭据来源、账号和模型权限。收到 `404`：对照服务文档检查协议、`endpoint.baseUrl` 路径前缀和 `endpoint.modelId`。不要把密钥贴进对话。详见[模型与端点](https://github.com/iron-water/FuFuCode/wiki/Models)。

## 会话不见了、断线后不知道任务是否完成

回到**原版本、原数据目录、原项目目录**。先查 `fufucode status --project . --json` 的 `project` 和 `projectExists`，再运行：

```powershell
fufucode sessions list --project . --json
```

列表为空不等于历史已删除。若找到目标，从列表复制完整的 `id` 替换下面的 `SESSION_ID`：

```powershell
fufucode sessions show SESSION_ID --project . --offline --json
```

这只查看已落盘的摘要。`partialTail: true` 表示末尾不完整，不能据此断定最后一步成功或失败。要回到原 FUMO 会话，用 `fui --project . --session SESSION_ID`。**恢复对话不会回滚文件。** 先核对实际文件和任务结果，再决定是否重试，尤其是已经开始写入的操作。参见 [CLI 会话管理](https://github.com/iron-water/FuFuCode/wiki/CLI) 和 [FUMO 恢复机制](https://github.com/iron-water/FuFuCode/wiki/FUMO)。

## 要求信任、工具被拒绝，或一直在等审批

- **打开项目时询问信任**：在 FUI 核对路径和项目配置来源，不确定就退出。不要为了消掉提示直接信任项目。
- **只读规划时不能写入**：这是模式限制。只想检查代码时，CLI 用 `--plan`，FUI 用 `/mode plan`；`/plan` 是查看计划。不要把新开的 FUI 会话当成默认只读。
- **有任务在等人确认**：另开同数据目录的终端，确认宿主可达，再运行 `fufucode approve --session SESSION_ID list --json`。宿主不在线时也可能返回 `[]`。核对请求中的会话、命令、路径和影响，在原窗口逐项决定；不清楚就拒绝，不要全局放宽权限。见[项目信任与审批](https://github.com/iron-water/FuFuCode/wiki/Permissions)。

## 团队一直等，或 `wait` 超时（仅源码 2.4.13）

**超时只结束本次等待，不取消成员任务。** 不要重复调集。用 `fufucode team list` 找到团队 ID，替换 `TEAM_ID` 后运行 `fufucode team status TEAM_ID`，对照 `teams[0].members` 和 `teams[0].inbox`：

- `running`、`waiting`、`suspended` 都还没结束。先看 `waitingFor`；若在等另一名成员，查对方的状态。
- `delivery` 为 `ask` 且 `to` 为 `human`：这是给你的问题。在 FUI 提交 `/team`，按 `Tab` 切到收件箱，选中问题按 `Enter` 回复，或用 `fufucode team reply TEAM_ID RECEIPT_ID "你的答复"`，把 `RECEIPT_ID` 换成该问题的 `receiptId`。发消息板不能替代回复。
- `delivery` 为 `approval`：用该条目的 `from` 作为上节的 `SESSION_ID` 查看审批，`team reply` 不能批准工具。
- 无需你处理时，可用 `fufucode team wait TEAM_ID 30` 再等最多 30 秒，然后用 `fufucode team read_result TEAM_ID` 查 `state` 和 `result`。`failed`、`canceled` 也会结束等待，不代表任务成功。更多操作见 [Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen)。

## 仍无法解决？怎样安全反馈

向 [GitHub Issues](https://github.com/iron-water/FuFuCode/issues) 提供系统版本、安装方式、发行版号或源码提交、所用客户端、最短复现步骤、预期和实际结果。宿主问题可注明协议号、`running`、是否用了独立数据目录和**脱敏后的**错误行。模型问题可附协议名和 HTTP 状态码。

不要上传整份日志、诊断 JSON、审批详情、会话导出、数据目录或 `host/endpoint.json`（含连接令牌）。贴文字或截图前，遮去密钥、令牌、内部地址、用户名、绝对路径、会话内容和私有代码。

**实现依据**：[发行版布局](https://github.com/iron-water/FuFuCode/blob/v2.4.0/scripts/packaging/package-native.ps1#L352-L366) · [宿主状态字段](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Cli/CliHostCommands.cs#L60-L126) · [宿主与数据目录](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Hosting/HostEndpoint.cs#L6-L19) · [配置状态](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliStatusCommands.cs#L22-L68) · [审批查询](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/CliApprovalCommands.cs#L52-L109) · [团队等待](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/Labmen/TeamRuntime.Wait.cs#L45-L86)
