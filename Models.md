# 模型与端点

**适用版本：[v2.4.0 发行版](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) 和[主线 2.4.13](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5)**。首次安装请从[第一次对话](https://github.com/iron-water/FuFuCode/wiki/Getting-Started)开始。

在 FUI 里，**换服务用 `/connect`，同一服务换模型用 `/model`，只改推理强度用 `/thinking`**。切换前先等当前回合完成。`/connect` 会更新应用的端点设置，不只是切换当前窗口。

## 按请求地址选协议

找服务商文档中**发起对话的请求示例**，看请求路径，不要只看模型名。比如网关把某个 Claude 模型放在 `/v1/chat/completions` 后面，就选 **OpenAI Chat Completions**，不是 Anthropic Messages。

| 服务商给出的请求路径示例 | FUI 协议 | CLI 配置的 `api` | Base URL 示例 |
| --- | --- | --- | --- |
| `/v1/chat/completions` | OpenAI Chat Completions | `openai-completions` | `https://api.openai.com/v1` |
| `/v1/responses` | OpenAI Responses | `openai-responses` | `https://api.openai.com/v1` |
| `/v1/messages` | Anthropic Messages | `anthropic-messages` | `https://api.anthropic.com/v1` |
| `/v1beta/models/{模型}:streamGenerateContent` | Google Gemini | `google-generative-ai` | `https://generativelanguage.googleapis.com/v1beta` |

- **Base URL** 是 API 的公共前缀，不是网页登录页。自建网关若给的是 `https://gateway.example.com/ai/v1/chat/completions`，保留 `/ai/v1`。远程服务请使用 HTTPS。
- 连接第三方网关时，在 `/connect` 里选「自定义端点」，避免沿用官方预设的凭据名。向导也能识别完整操作地址。只填 `/v1` 结尾的地址无法区分 Chat 和 Responses，要按文档选。URL 里不要带用户名、密码、`?key=…` 或 `#` 片段。
- **模型 ID** 是请求中的 `model` 值，不一定是展示名。保留原有大小写和分组前缀，例如目录给出 `group/model-a` 就原样使用，不再拼一次服务商名。让模型查文件、改代码时，优先选明确支持工具调用的模型。

## 不把密钥写进命令

先核对域名，再进入 `/connect` 的凭据步骤。向导会在下一步用凭据查询模型目录，**不是等最后一次确认才访问服务**。

- **Windows 凭据库**：只在「连接 · 凭据」这一步直接输入 Key。提交这一步就会保存；之后取消连接不会撤销已保存的凭据。
- **已有环境变量**：在向导中输入 `env:MY_MODEL_KEY`，其中 `MY_MODEL_KEY` 是变量名，而非 Key 本身。非 Windows 版 FUI 使用此方式。环境变量要在启动客户端和后台 `FumoHost` 前就准备好，已经运行的宿主不会自动继承新窗口的变量。
- **同名时**：Windows 先查凭据库，找不到再读环境变量。不同服务建议使用不同的凭据名，尤其不要让第三方网关复用官方服务的密钥。

不要把 Key 写进提示词、命令参数、仓库、截图或问题反馈。环境变量引用能避免把值放进端点配置，不等于把环境变量加密。

### 可选：只用 CLI 配置

若已运行 `/connect`，跳过这一步。下面是 **PowerShell 7.3+** 在默认参数传递方式下的示例。先替换示例地址和模型 ID，确保 `MY_MODEL_KEY` 已由你的环境提供。这里的 `apiKeyEnvironmentVariable` **只写变量名，不加 `env:`**。

```powershell
$endpoint = @{
    providerName = 'my-gateway'
    baseUrl = 'https://gateway.example.com/ai/v1'
    api = 'openai-completions'
    modelId = 'group/model-a'
    apiKeyEnvironmentVariable = 'MY_MODEL_KEY'
} | ConvertTo-Json -Compress
fufucode settings set endpoint $endpoint
fufucode settings get endpoint --json
```

`settings set endpoint` 会替换应用的端点配置，不验证远程服务。请新开对话验证，不要假设正在运行的会话已切换。若提示 JSON 无效，优先改用 FUI 向导，避免在旧版 PowerShell 中反复修改引号。

## 切换模型与思考强度

在项目目录里运行 CLI 命令；斜杠命令在 FUI 中提交。下表中的 `MODEL_ID` 和 `medium` 要换成目录中的实际 ID 和该模型支持的档位。

| 目的 | FUI | CLI |
| --- | --- | --- |
| 查询当前端点的模型 | `/model` 打开选择器 | `fufucode models list --json` |
| 选定模型 | `/model MODEL_ID` | `fufucode models set MODEL_ID` |
| 查看思考档位 | `/thinking`，别名 `/effort` | `fufucode models thinking` |
| 只调整档位 | `/thinking medium` | `fufucode models thinking medium` |
| 一条命令同时指定模型和档位，**仅主线 2.4.13** | `/model MODEL_ID medium` | `fufucode models set MODEL_ID medium` |

v2.4.0 可在 `/model` 选择器中依次选模型和档位，或分两条命令设置。正常独立会话里，切换会更新应用默认值；主线的 [Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen) 团队成员切换模型或档位只影响该成员会话。想单独试一次，可以另开会话，用 `--model` 和 `--thinking` 指定，不改应用默认值：

```powershell
fufucode --new --plan --model MODEL_ID --thinking medium "只读 README.md，概括项目用途。"
```

**怎么选档位？** 简单问答先用 `off`（不请求额外推理）或 `low`，一般分析可试 `medium`；遇到需要权衡的复杂问题再试 `high`。更高强度可能增加等待时间和费用，不会放宽文件权限。`off` 不保证服务端完全停止内部推理。

v2.4.0 的基础档位为 `off`、`low`、`medium`、`high`、`xhigh`、`max`。主线还识别 `minimal`、`ultra`、`persistent` 和服务声明的自定义档位。**客户端认识的名字不代表每个模型都支持**。优先看模型目录中的 `reasoningLevels` 和服务文档；未声明时，选择器显示的是候选值，不是服务保证。

## 如何判断卡在哪一步？

1. **本机有没有配置？** 运行 `fufucode status --json`，看 `endpoint.baseUrl`、`endpoint.modelId` 和 `endpoint.credentialConfigured`。`endpoint` 为空说明没有读到端点；凭据为 `true` 只说明这个进程能找到值，不说明服务端已经接受。
2. **目录能不能查？** `fufucode models list --json` 会访问服务。如果没有目录接口、返回空列表或请求超时，仍可用 `/connect` →「手动输入模型 ID」试发短消息。`/model`、`/thinking` 等操作需要核对目录，可能仍不可用。
3. **目录正常但发不出消息？** `401/403` 先核对凭据来源和账号的模型权限；`404` 核对协议、路径前缀及模型 ID；提示不支持推理参数时，改用该模型声明的档位或 `/thinking off`。能列出模型不等于账号能调用它。

如果客户端能读到凭据、宿主却读不到，或换了版本后设置看似消失，继续查[宿主和数据目录](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting)。不要直接贴出完整诊断结果，其中可能含项目路径、会话名和内部服务地址。

**实现依据**：[协议目录](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Fumo.Protocols/ModelApi.cs#L17-L43) · [FUI 凭据和模型发现](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Fui/Workbench/TuiController.Provider.cs#L326-L419) · [凭据查找顺序](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Core/WindowsPasswordVaultCredentialResolver.cs#L20-L39) · [发行版思考档位](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Core/Backend/NativeSessionCoordinator.cs#L239-L256) · [主线档位解析](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Backend/ThinkingLevels.cs#L14-L35) · [主线命令行](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/Program.cs#L219-L232)
