# 从源码构建和测试 FuFuCode

这里从[主线源码 2.4.13](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5)构建 `FuFuCode.sln`，再用同一批产物跑回归。不需要先安装 FuFuCode、配置模型或打包安装器。下面的命令在 **Windows 或 Linux 的 PowerShell 7** 中执行，起点是含 `FuFuCode.sln` 的源码根目录，不是 Wiki 仓库。

如果还没有源码，在父目录的 PowerShell 里执行以下命令，得到一份**固定版本**的独立检出，不影响现有安装。想跟随最新 `main` 则省略最后一行。

```powershell
git clone https://github.com/iron-water/FuFuCode.git FuFuCode-src
Set-Location FuFuCode-src
git switch --detach cdf24750952fd8e6433d698066ea7b18e6fd1ff5
```

## 1. 核对工具链

```powershell
$PSVersionTable.PSVersion
git --version
dotnet --list-sdks
dotnet --version
```

- `git`、`dotnet`、`pwsh` 要在 `PATH` 上。工作区测试会在临时目录中使用真正的 Git 仓库。
- [global.json](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/global.json) 要求 **.NET SDK 11.0.100**，允许同一 `11.0` 系列的更新功能带（`latestFeature`），不接受预览版。以仓库根目录下 `dotnet --version` 实际选中的版本为准。仅有运行时不够。
- [主项目目标框架](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/Directory.Build.props#L6-L14)为 `net11.0`。[FUMO 工程](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/FuFuCode.Fumo.csproj#L13-L25) 默认引用仓库中的 `vendor/FuFuReFS`，不需要另找一份检出。
- **离线指不调用真实模型，不代表整台机器断网。** 首次构建通常要从 NuGet 还原依赖；部分测试会启动本机服务。全套回归还会检查 Node.js 和 Bun，分别用于 Magpie 和浏览器扩展测试。若要覆盖后者，可先在 `ext/browser-extension-src` 中执行 `bun install --frozen-lockfile`，然后回到仓库根目录。

## 2. 单独放置本次构建的产物

下面各段共用同一个 PowerShell 窗口。每次从头开始都会生成一个新目录，避免并行构建争用同一份 `bin`、`obj`。

```powershell
$run = Join-Path $PWD ('tmp/check-' + [guid]::NewGuid().ToString('N'))
$artifacts = Join-Path $run 'artifacts'
$report = Join-Path $run 'offline'
$run

dotnet build ./FuFuCode.sln -c Debug --nologo -m:1 --artifacts-path "$artifacts"
if ($LASTEXITCODE -ne 0) { throw '构建失败，请先处理上面的错误。' }
```

检查构建摘要是否为 **0 个错误、0 个警告**。`-m:1` 限制 MSBuild 并行度，`--artifacts-path` 指定产物根目录。只想运行程序可直接跳到文末的试用步骤。改用 `Release` 时，后面也要改为 `-Configuration Release`，直接运行程序集时则使用 `release` 子目录。

## 3. 跑离线回归并读报告

[解决方案中的五个测试工程](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/FuFuCode.sln#L14-L23)都是可执行程序。仓库公开的[离线入口](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/scripts/test-offline.ps1)会启动这些程序；仅运行 `dotnet test` 不能替代它。

```powershell
pwsh -NoProfile -File ./scripts/test-offline.ps1 -Configuration Debug `
    -NoBuild -ArtifactsPath "$artifacts" -OutputDirectory "$report"
$exitCode = $LASTEXITCODE
Get-Content -Raw -LiteralPath (Join-Path $report 'results.json') | ConvertFrom-Json |
    Format-Table Suite, Status, Seconds, SkippedChecks
if ($exitCode -ne 0) { throw "回归失败，查看 $report 中的日志。" }
```

- `-NoBuild` 复用上一步的产物，`-ArtifactsPath` 必须指向**同一个根目录**，不是它下面的 `bin`。若想一次完成构建和测试，跳过上一步的 `dotnet build`，保留变量赋值，在这里去掉 `-NoBuild`。此时构建输出在报告目录的 `build.log`。
- `-OutputDirectory` 放报告，不放编译产物。运行器给各 .NET 测试进程分别设置 `FUFUCODE_DATA_ROOT` 和临时测试目录，移除真实模型探测开关，跳过 CLI 的交互 UI 组。离线回归通过不代表已实测桌面交互或真实模型。
- `results.json` 按任务而非按工程列出结果。`Failed` 或 `TimedOut` 会导致非零退出码，先看对应的 `Log`。`Skipped` 表示整项未跑，例如缺少 Node.js 或 Bun；`SkippedChecks` 列出套件内部跳过的检查。**退出码为零不等于零跳过。**

## 4. 定位到一个套件或一个用例

`-Suite` 接受下表的工程名，不带路径和 `.csproj`。可以在全套回归之前先做定向验证。

| 修改位置 | `-Suite` 参数值 | 运行内容举例 |
| --- | --- | --- |
| [FUMO](https://github.com/iron-water/FuFuCode/wiki/FUMO) | `FuFuCode.Fumo.Tests` | 工具调度、模型协议、压缩与恢复；运行器传 `--all`（`main` 分支已将原 `15`/`overnight` 归并，原 `17` grep 用例整合为 `--case grep`） |
| 共享宿主、CLI、工作区 | `FuFuCode.Host.Tests` | 常规套件和额外的 `--workspace` 进程，因此会有两份结果 |
| 全屏终端 | `FuFuCode.Fui.Tests` | 输入、渲染、工作台与会话侧栏（`sessions`/`info`/`context`/`plan`）交互 |
| 桌面应用 | `FuFuCode.App.Tests` | 无头 Avalonia、设置和消息时间线 |
| 扩展 | `FuFuCode.Extensions.Tests` | 扩展装配、能力门禁、多面侧栏/灵动岛与工具扩展回归 |

```powershell
$focused = Join-Path $run 'fumo-only'
pwsh -NoProfile -File ./scripts/test-offline.ps1 -Configuration Debug `
    -NoBuild -ArtifactsPath "$artifacts" -OutputDirectory "$focused" `
    -Suite FuFuCode.Fumo.Tests -MaxParallel 1 -TimeoutSeconds 600
if ($LASTEXITCODE -ne 0) { throw "检查 $focused 中的套件日志。" }
```

`-Suite` 只筛选运行任务，不缩小默认构建范围，也不运行额外的 Node.js、Bun 和打包检查。`-MaxParallel` 控制同时运行的任务数（默认 4），`-TimeoutSeconds` 是每个任务的超时（默认 600 秒）。改了源码要重新构建，不能继续用旧产物判断修复是否有效。

如果日志已经定位到事件恢复，直接运行 [FUMO 测试程序](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/tests/FuFuCode.Fumo.Tests/Program.cs#L27-L74)的 `--case kernel-events`。这是测试程序的参数，不是 PowerShell 运行器的参数。该用例用模拟模型和临时日志，不启动真实会话。

```powershell
$dll = Join-Path $artifacts 'bin/FuFuCode.Fumo.Tests/debug/FuFuCode.Fumo.Tests.dll'
$previousRoot = $env:FUFUCODE_DATA_ROOT
try {
    $env:FUFUCODE_DATA_ROOT = Join-Path $run 'case-data'
    dotnet "$dll" --case kernel-events
    if ($LASTEXITCODE -ne 0) { throw 'kernel-events 未通过。' }
} finally {
    $env:FUFUCODE_DATA_ROOT = $previousRoot
}
```

预期看到 `CASE kernel-events: PASS`。若运行器报 `Missing apphost`，先核对配置、产物路径和上次构建结果；若只有直接运行 DLL 报找不到运行时，核对 `dotnet --list-runtimes` 中是否有对应的 .NET 11。保留复现所需的日志后，只清理本次 `$run` 指向的目录。

## 可选：不安装，直接试用这一版

先检查实际生成的命令帮助，不走 `PATH` 中已经安装的版本：

```powershell
$bin = Join-Path $artifacts 'bin'
$exe = if ($IsWindows) { '.exe' } else { '' }
$cli = Join-Path $bin "FuFuCode.Cli/debug/FuFuCode.Cli$exe"
$terminal = Join-Path $bin "FuFuCode.Fui/debug/fui$exe"
& $cli --help
& $cli team help
& $terminal --help
```

要[试用 Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen)，请在本次构建的 PowerShell 窗口中使用一个**新的数据目录**。以下变量只改当前进程及随后启动的子进程。先切到一个可以分享给模型的练习项目，再启动测试宿主：

```powershell
$env:FUFUCODE_DATA_ROOT = Join-Path $run 'try-data'
$env:FUFUCODE_HOST_EXE = Join-Path $bin "FuFuCode.Daemon/debug/FumoHost$exe"
& $cli host start
& $cli host status --json
& $cli team list --json
```

检查 `running`、`dataRoot` 和 `executable`。新数据目录的团队列表应为空。用 `& $terminal` 进入 FUI，按[模型与端点](https://github.com/iron-water/FuFuCode/wiki/Models)配置。其他页面里的 `fufucode` 命令在这里要换成 `& $cli`，例如 `& $cli team status TEAM`。不要混用已安装的客户端。

切换数据目录**不会隔离项目文件、用户主目录下的配置或系统凭据库**。结束试用时，先确认没有在跑或待处理的任务，再在这个窗口里运行 `& $cli host stop`，退出这个 PowerShell 窗口即可还原环境。若要保留会话，别清理 `$run` 下的 `try-data`。
