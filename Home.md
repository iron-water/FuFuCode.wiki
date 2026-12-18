# FuFuCode 3.0 — 革新与激变

**基于纯 C# FUMO 微内核、单宿主四端同源（Desktop App · FUI · CLI · Browser WEB）的本地优先编码 Agent 工作台。**

FuFuCode **v3.0.0** 是一次面向底座与交互的彻底重构：所有端统一接入 **`FumoHost`（协议 v3）**，历史 `subagent` / `graph_*` 合一为 **Labmen** 多成员协作引擎，工具、扩展、表面与设置收敛为 **CapabilityRegistry（一表 · 两锁 · 五面）** 并打通 **`ask_user(elevations)`** 人类直接提权闭环，同时正式恢复 **Linux x64（`.NET 11`）** 双端发布。

- [English Handbook](English) · [GitHub 仓库](https://github.com/iron-water/FuFuCode) · [v3.0.0 Release（革新与激变）](https://github.com/iron-water/FuFuCode/releases/tag/v3.0.0)

## v3.0.0 下载与平台范围

| 平台 | 发布包 | 运行时 | 3.0 范围说明 |
| --- | --- | --- | --- |
| **Windows x64** | `FuFuCode-Native-Setup.exe` / `FuFuCodeNative.zip` | `.NET 11`（共享 `cli\dotnet\`） | 完整交付 **App + FUI + CLI + FumoHost + 9 随包扩展** + `FuFuReFS` + Windows `WriteIsolation`。安装器未签名，请用 `SHA256SUMS.txt` 校验。 |
| **Linux x64** | `FuFuCode-3.0.0-linux-x64.tar.gz` | `.NET 11`（共享 `cli/dotnet/`） | 交付 **CLI + FUI + FumoHost + 随包扩展**。3.0 暂不包含桌面 App、`FuFuReFS`（自动用 `shadow-git`）与 `WriteIsolation`。 |

## 文档导航

| 主题 | 页面 |
| --- | --- |
| 5 分钟上手 | [快速上手](Getting-Started) · [模型与端点](Models) |
| 3.0 核心变革 | [Labmen 多成员协作](Labmen) · [权限、双锁与直接提权](Permissions) · [FUMO 微内核与宿主](FUMO) |
| 四端与浏览器 | [桌面端 App（Win11 Fluent 2）](Desktop) · [FUI 终端工作台](FUI) · [CLI（`fufucode` / `ffc`）](CLI) · [扩展与浏览器方案 A](Extensions) |
| 平台与工程 | [Linux 3.0 指南](Linux) · [工作区与检查点](Workspaces) · [构建与三档 TIA 测试](Build-and-Test) · [故障排查](Troubleshooting) |

## 从 1.x / 2.x 升级提示

- **1.x → 3.0**：2.x/3.x 采用只追加 `.jsonl` 事件日志，不迁移旧 `.json` 会话快照；升级前请先备份数据目录。
- **2.x → 3.0**：升级至协议 v3 后请同步更新所有客户端（App / FUI / CLI / 浏览器 MV3 扩展）；历史 `locks` 已统一收口至 `<dataRoot>/locks.json` 与 `<project>/.fumo/locks.json`。
