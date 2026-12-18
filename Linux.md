# Linux 3.0 指南

FuFuCode **v3.0.0** 正式提供 **Linux x64（`.NET 11`）** 发布包，并通过 GitHub Actions `linux-tests` 离线回归门禁后双端发布。

## 3.0 平台支持矩阵

| 模块 | 状态 | 说明 |
| --- | --- | --- |
| `CLI`（`fufucode` / `ffc`） | 支持 | 共享 `cli/dotnet/` 运行时，免 `sudo` 安装 |
| `FUI` 全屏终端（`fui`） | 支持 | 支持 2D 拓扑、斜杠命令、Markdown/LaTeX/Mermaid/SIXEL（图像渲染建议安装 `libfontconfig1`） |
| `FumoHost` 守护进程 | 支持 | 单实例本机 WebSocket IPC v3，支持 `systemd` 用户级自启单元渲染 |
| 随包 `sdk: 2` 扩展 | 支持 | `sidebar.info` / `sidebar.context` / `sidebar.plan` / `sidebar.sessions`（Core） / `diagram.*` / `agent.browser-use` / `tool.antifufu` |
| 凭据存储 | 支持 | 优先使用 FreeDesktop Secret Service（`libsecret`）；无头/SSH/WSL 自动回退至 `0600` 本机凭据文件 |
| Avalonia 桌面 App | **3.0 暂不支持** | Linux 包不打入 `FuFuCode.App` |
| `FuFuReFS` 检查点后端 | **3.0 暂不支持** | Linux 自动使用 `shadow-git` 检查点（需安装 `git`） |
| `WriteIsolation` 写入隔离 | **3.0 暂不支持** | 仅 Windows 受限令牌沙箱；各入口会明确提示仅支持 Windows |

## 安装与卸载

```sh
tar -xzf FuFuCode-3.0.0-linux-x64.tar.gz
./fufucode-linux-x64/install.sh               # 安装到 ~/.local/lib/fufucode，软链到 ~/.local/bin/
./fufucode-linux-x64/install.sh --prefix DIR  # 自定义路径
./fufucode-linux-x64/install.sh --uninstall   # 卸载（保留用户数据目录）
```

## 前置条件与数据目录

- x86-64-v2 或更新的 x64 CPU。
- `git`（用于 `shadow-git` 检查点与 Labmen 分叉工作区）。
- `libfontconfig1`（用于 FUI 图表与公式光栅化）。
- 数据根目录默认位于 `~/.local/share/FuFuCode`（或 `$XDG_DATA_HOME/FuFuCode`），可通过 `FUFUCODE_DATA_ROOT` 或安装根 `data-root.txt` 覆盖。

## 与宿主机 Magpie 联动（`FUI on Chrix`）

`ext/fufu-magpie` 支持在 Windows 宿主机将脱敏后的 Magpie 模型清单写入同步文件（回环地址自动映射为 `host.chrix.internal`，零密钥），Linux 侧 FUI 可直接识别并连接。
