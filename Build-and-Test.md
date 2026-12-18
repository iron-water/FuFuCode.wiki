# 构建与三档 TIA 测试（v3.0.0）

## 1. 环境前置

- [`.NET 11 SDK`](https://dotnet.microsoft.com/download/dotnet/11.0)（`11.0.100+`，以仓库 `global.json` 为准）
- **Git**、`PowerShell 7（pwsh）`
- Windows 打包另需 MinGW/MSVC 与 **Inno Setup 6**；浏览器扩展与 `src/web/` 需 **Bun**；`fufu-magpie` 需 **Node.js**。

## 2. 构建与双端打包

```sh
# 整解 Release 构建（0 警告 0 错误标准）
dotnet build FuFuCode.sln -c Release -p:TreatWarningsAsErrors=true

# Windows x64 打包（在 Windows 上运行）
pwsh -NoProfile -File scripts/packaging/package-native.ps1 -AppVersion 3.0.0 -RuntimeIdentifier win-x64

# Linux x64 打包（在 Linux / WSL 上运行；自动跳过桌面 App 并验证共享运行时）
pwsh -NoProfile -File scripts/packaging/package-native.ps1 -AppVersion 3.0.0 -RuntimeIdentifier linux-x64
```

## 3. 三档 TIA 测试体系（2026-12-19 重设计）

FuFuCode 共有 **5 个分层控制台测试工程**（非 xUnit；严禁碎片化单开 `.csproj`）：
`FuFuCode.Fumo.Tests`、`FuFuCode.Host.Tests`（含 `--workspace`）、`FuFuCode.Fui.Tests`、`FuFuCode.App.Tests`、`FuFuCode.Extensions.Tests`。

全部 5 个套件均统一支持 `--case a,b`、`--tag fast|heavy`、`--parallel N`、`--list`（未知 ID 或零命中一律返回退出码 `2`）。

| 档位 | 命令 | 说明 |
| --- | --- | --- |
| **T0（Docs-only）** | `pwsh scripts/test.ps1`（仅改文档） | 自动转 `scripts/check-docs.ps1`，0 .NET 构建与测试 |
| **T0（Fast 默认）** | `pwsh scripts/test.ps1` | 按 `scripts/test-map.psd1` 增量单项目构建并只跑最小 `fast` 用例 |
| **T1（Impact）** | `pwsh scripts/test.ps1 -Impact` | 追加关联 `heavy` 用例与 `--workspace`；核心共享契约或未映射路径自动升级 T2 |
| **T2（Full）** | `pwsh scripts/test.ps1 -Full` | 调 `scripts/test-offline.ps1 -MaxParallel 6`（含 JS/Bun 与打包脚本检查） |

### 并发隔离与纯内存仿真

- **安全并发**：`Fumo.Tests` 将 `grep`（进程级句柄增量检测）与 5 项 `EnvMut` 分拆至 2 个独立子进程并发；`Fui.Tests` 将 11 项 `EnvMut` 分拆至 2 个均衡子进程并发；`Host.Tests --workspace` 将 `core-fork-publish`/`crash-recovery`/`migration` 拆入独立夹具并发；`App.Tests` 按 UI 线程亲和保持串行。
- **Labmen 纯内存仿真**：`FuFuCode.Host.Tests/LabmenSimTests.cs`（`--case "daemon:labmen: deterministic simulation"`）使用虚拟时钟与 3 个固定随机种子直接验证 `TeamHooks`、`TeamProjection` 与 `TeamRuntime.RecoverableOutcome` 核心不变式，零 HTTP、零 `Task.Delay`。

## 4. CI 与自动发版

- `privacy-guard.yml`：`scripts/ci/privacy-guard.ps1` + **Gitleaks `8.30.1`** 全历史扫描。
- `release.yml`：由 `build/Version.props` 驱动——Major 版本（`3.0.0`）自动依次运行 **`linux-tests`** → **`package-windows` + `package-linux`** → **`publish`**（回读 GitHub API SHA-256 核验后发布）。
