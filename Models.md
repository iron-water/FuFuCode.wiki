# 模型、协议适配与凭据（Models & Credentials）

FuFuCode 的 `FuFuCode.Fumo.Protocols` 内置四大原生 HTTP/SSE 流式驱动，无需外部代理层或 Node 运行时。

## 1. 支持的协议驱动

| 协议 ID | 说明 |
| --- | --- |
| `openai-completions` | OpenAI Chat Completions 及绝大多数兼容网关（默认） |
| `openai-responses` | OpenAI Responses API（`store=false` 无状态、加密推理回放与推理摘要） |
| `anthropic-messages` | Anthropic Messages（官方端点 `x-api-key` + 自适应思考 / 签名思考块逐字节回放 + 顶层提示缓存） |
| `google-generative-ai` | Google Gemini `:streamGenerateContent?alt=sse` 与 `/v1beta/models` 目录发现 |

- 支持 `/models` 目录自动拉取并按 `display_name`、`context_length` / `context_window` 与 `reasoning_levels` 归一化。
- 对上游不支持的推理档位（如 `xhigh` / `persistent`）或可选字段提供自动降级重试，对鉴权/非法参数等不可恢复 4xx 立即报错。
- 统一重试策略位于 `ModelRetryPolicy`（限流 429、5xx、传输异常及明确上游瞬时流错误，400ms → 800ms → 1.6s 指数退避封顶 5s）。

## 2. 凭据存储与安全边界

- 配置文件（`settings.json`）默认只保存 API Key 的**环境变量名**，不把明文密钥写入仓库或配置示例。
- **Linux 3.0**：优先读取/写入 FreeDesktop Secret Service（`libsecret`）；无头、SSH 或 WSL 环境自动回退为 `0600` 权限的本机凭据文件。
- **Magpie 联动**：支持读取 `ext/fufu-magpie` 写入的脱敏模型同步文件（兼容 Windows 本机与 `FUI on Chrix` `host.chrix.internal`，不向非本机/非 Chrix 远端下发本机回退密钥）。

## 3. 代际前缀缓存与用量统计

- 内核按代维持稳定的 System 前缀与静态工具声明，易变状态（例如浏览器当前 URL）严禁注入静态前缀。
- `UsageInfo.PromptTokens` 与 `PureUsage.InputTokens` 为含缓存总输入；未命中部分与缓存读写分开展示，便于在 FUI `/context` 与 App `SessionIsland` 中准确核对命中率。
