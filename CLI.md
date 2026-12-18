# CLI 命令行指南（`fufucode` / `ffc`）

`fufucode`（短别名 `ffc`）是无头、可脚本化的命令行入口，Windows 与 Linux 双端均随 `.NET 11` 共享运行时完整交付。

## 常用命令速查

```sh
# 交互 REPL 或单轮执行
fufucode
fufucode "定位并修复这个仓库的测试波动"
ffc status --json

# 会话管理
fufucode sessions list --json
fufucode sessions resume <sessionId>

# 配置与权限锁（CapabilityRegistry）
fufucode settings get --json
fufucode settings set --endpoint-url https://api.openai.com/v1 --model gpt-4.1 --api-key-env OPENAI_API_KEY
fufucode settings set ui.sidebar.scripts session
fufucode settings set ui.sidebar.scripts.bound enum:session
fufucode settings set ui.surface.sample-card.locked true

# 跨进程审批与提权回复
fufucode approve list --json
fufucode approve <id> allow

# Labmen 团队与外部 MCP
fufucode team list --json
fufucode team mcp

# 扩展、可选工具链与宿主守护进程
fufucode extensions list --json
fufucode runtime list --json
fufucode host status --json
fufucode host restart
```

## 隔离与自动化约定

- 使用 `--app-data <dir>` 或环境变量 `FUFUCODE_DATA_ROOT` 完全隔离数据根。
- 几乎全部查询命令支持 `--json` 输出结构化结果，便于 CI/脚本集成。
- 人类通过 `CLI` 回复 `ask_user(elevations)` 时可明确选择 `deny` / `session` / `project` / `global`，禁止静默自提权。
