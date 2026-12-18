# FUMO 微内核与共享宿主 `FumoHost`（v3.0.0）

FuFuCode 3.0 采用严格下三角依赖的纯 C# **FUMO v4** 微内核，并由单实例守护进程 **`FumoHost`（WebSocket IPC 协议 v3）** 统一托管所有客户端的实时会话。

## 1. 微内核三层 + 标准底座

- `FuFuCode.Fumo.Kernel`（零外部依赖）：能力描述符、效应标志、并发池调度器、`ModelAuthority`、`PermissionGovernance`、事件总线与只追加 JSONL 事件存储原语。
- `FuFuCode.Fumo.Protocols`：原生 HTTP/SSE 驱动（OpenAI Chat / Responses、Anthropic Messages、Google Gemini）与 `/models` 目录发现。
- `FuFuCode.Fumo.Scripting`：预算受限的进程内动态工具（JSON / `Jint` / `LuaCSharp` / Roslyn C# AST 重写器）与内建技能。
- `FuFuCode.Fumo`：Agent 编码底座——9 个内置基础工具、元工具、代际前缀缓存、摘要压缩与 `recall`、影子 Git / `FuFuReFS` 工作区、MCP 客户端、安全评估与成员模板。

## 2. `FumoHost` 协议 v3 与四端同宿

- **四端共用**：Desktop App、FUI、CLI 与浏览器扩展同级前端 `src/web/` 全部经本机回环 `127.0.0.1` WebSocket 连接同一个 `FumoHost`。
- **帧序号与断点补发**：同一会话在所有订阅端看到的帧序号完全一致；关闭任一客户端不中断运行中的回合，重连按 `(epoch, lastSeq)` 精确补发或下发快照（超环形缓冲预算自动退回快照）。
- **自适应内存调优（`AdaptiveResourceProfile`）**：按主机静态内存档位与实时压力动态调整 WebSocket 接收缓冲保留上限、补发环预算、空闲 LOH 压缩阈值与 64 KiB 分块序列化，避免大消息进入 LOH。
- **高权限可见性**：握手 `HostWelcome` 与 `HostStatus` 如实汇报 `IsElevated`、`Pid` 与 `HostEpoch`；普通终端连接管理员权限宿主时会明确预警。
- **原子热升级**：Windows 上 `FumoHost.exe` / `fui.exe` / `FuFuCode.App.exe` 通过原生 `hostfxr` 加载器读取 `current.txt` 指针实现版本目录原子切换。
