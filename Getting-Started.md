# 快速上手（FuFuCode 3.0）

## 1. 安装

### Windows x64
1. 前往 [v3.0.0 发布页](https://github.com/iron-water/FuFuCode/releases/tag/v3.0.0) 下载 `FuFuCode-Native-Setup.exe`（或绿色版 `FuFuCodeNative.zip`），核对 `SHA256SUMS.txt`。
2. 完成安装后**重新打开一个终端**，即可直接运行 `fui`、`fufucode` 或短别名 `ffc`；双击桌面图标或 `FuFuCode.exe` 启动桌面端。

### Linux x64（免 `sudo`）
```sh
tar -xzf FuFuCode-3.0.0-linux-x64.tar.gz
./fufucode-linux-x64/install.sh
```
默认安装到 `~/.local/lib/fufucode` 并软链 `~/.local/bin/{fufucode,ffc,fui}`。详见 [Linux 3.0 指南](Linux)。

## 2. 配置模型端点与凭据

```sh
export OPENAI_API_KEY="sk-..."   # Windows PowerShell: $env:OPENAI_API_KEY = "sk-..."
fufucode settings set --endpoint-url https://api.openai.com/v1 --model gpt-4.1 --api-key-env OPENAI_API_KEY
fufucode status --json
```
也可在 FUI（`/settings`）或桌面端设置页中可视化填写 OpenAI Completions / OpenAI Responses / Anthropic Messages / Google Gemini 端点并自动发现模型列表。

## 3. 开始第一次会话

```sh
# 终端工作台
fui --project .

# 命令行单轮执行
fufucode "分析这个仓库的目录结构和构建入口"

# 桌面端（Windows）与 FUI 可打开同一条共享会话
```

## 4. 关键概念一分钟速览

- **共享宿主 `FumoHost`**：关闭终端或桌面窗口不会打断正在执行的回合，重开即可无缝续接。
- **两锁权限 + 直接提权**：在设置页管理 **开关锁（`Locked`）** 与 **范围锁（`Bounded`）**；若模型需要更高授权，会通过 `ask_user(elevations)` 弹窗请你在 `deny` / `session` / `project` / `global` 中当场决定。
- **Labmen 协作**：在对话里让模型调用 `team` 即可调集多个独立成员并行完成任务，并在 App（`F6`）或 FUI 的 `topo` 页面实时查看。
