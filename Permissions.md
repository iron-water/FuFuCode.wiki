# 项目信任、会话模式与审批

第一次读陌生项目，先决定三件事：项目里的配置能否加载、模型能调用哪些工具、你是否同意这一次操作。三者不能互相替代。

## 只想先看一眼代码

在一个适合分享给所选模型的项目中运行：

```sh
fufucode --new --plan "列出测试项目，说明每个项目检查什么。只引用读到的文件。"
```

`--plan` 选择只读规划模式。与仅在提示中说“不要修改”不同，它限制可用工具，不提供普通文件写入、编辑和命令执行。**只读不是离线，也不是操作系统沙箱。** 读到的片段可能随请求发给模型服务，客户端仍会保存会话。如果内容不允许交给当前服务，请不要开始这次对话。

## 项目为什么要先确认信任？

项目除了源码，还可能带有技能、工具或服务定义。主线会检查例如 `.fumo/mcp.json`、`.fumo/tools`、`.fumo/skills`、`.claude/skills` 以及祖先目录里的项目级 `.agents/skills`。遇到信任提示时，先核对实际路径和项目来源，再查看这些配置。

在 App 或 FUI 的项目提示里选择。**主线 2.4.13** 也可在项目目录里显式记录不信任的决定：

```sh
fufucode trust untrusted --project .
```

这是持久化设置，不是查询。确认配置来源和用途后，才考虑 `fufucode trust trusted --project .`。该命令不启动对话。`v2.4.0` 没有这个 CLI 子命令。即使选择不信任，也不要把它当作对所有文件操作的禁止；是否允许写入仍取决于会话模式等限制。

## 模式和单次审批有什么区别？

以下是主线 CLI 的显式选项。省略选项表示不在这次调用中指定模式，和传 `default` 不是一回事。

| 参数 | 对这次工作的意义 |
| --- | --- |
| `--plan` 或 `--permission-mode plan` | 先看代码、列计划，不动工作区。 |
| `--permission-mode default` | 请求人工确认模式，适合逐项核对将执行的动作。 |
| `--permission-mode auto` | 无外部效应且没有额外审批要求的调用可自动放行，仍可能需要人工操作。 |
| `--permission-mode full` | 请求跳过通常的会话审批。不会凭空获得未授予的能力，也不能解除宿主上限。 |

不要把 `--plan` 和互相矛盾的模式放在同一次调用里。较严格的团队策略可以限制成员可用的模式。

当另一个窗口提示正在等待审批时，可在同一数据根中检查请求：

```sh
fufucode approve list --json
```

对照会话、工作目录、完整命令和影响范围。无法确认时，直接在原窗口拒绝，或执行 `fufucode approve --session SESSION_ID reject REQUEST_ID`（用列表里的真实 ID 替换两个占位符）。团队消息的答复不能代替工具审批。没有预期的请求时，先查[宿主与数据根](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting)，不要为了消除等待而扩大权限。

## 交给团队时

在[主线 Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen) 中，先用 `shared_ro` 调查。需要修改文件时再选[工作区](https://github.com/iron-water/FuFuCode/wiki/Workspaces)。`fork` 隔离项目改动，不限制一切外部操作。要判断为什么一个成员做不了某事，按顺序检查：

1. **宿主和上级授权**决定能给出什么。派发不能超出这条上限。
2. **模板与预填值**决定起点。允许调整的项可以在上限内变化，锁定项不能由模型修改。某项授权不允许继续传递，并不等于本人没有它。
3. **工作区和当前模式**还会限制工具。例如只读成员不能靠请另一个模型转述一句“我已同意”来获得写权限。

需要把某个空闲成员的 `fork` 发布改为先由人核验？在 PowerShell 7 中，将两个占位符换成 `team status` 里的 ID，再提交只包含目标字段的 JSON：

```powershell
'{"requirePublishCheck":true}' | fufucode team policy TEAM MEMBER --json
```

这是更改权限，不是查询。检查返回的 `policy.requirePublishCheck`。它不会补做已结束的发布检查，也不会把共享写入变成分叉。`team policy` 接受的是补丁本身，不包在 `{"action":"policy",...}` 中；字段拼错会报错，不要靠清空整个策略解决。模型和外部客户端都不能代替人做核验。

## 两锁模型与全机能力总表（主线 `main`）

除上述项目信任、执行模式与团队下放权限外，`main` 分支还将设置、策略与元界面控制统一纳入能力总表，并与桌面端、FUI 同构设置页联动：

- **值与锁分层存储**：全局锁写 `<dataRoot>/locks.json`，项目只 tighten-only 叠加 `.fumo/locks.json`，运行时可追加会话自锁。除开关硬锁外，数值/枚举项支持范围锁（`minimum`、`maximum`、`enum`）。
- **三道闸门**：条目分别声明是否开放给模型（`ModelExposed`）、是否在提示词直接暴露（`PromptVisible`）以及是否允许加锁（`Lockable`）。未加锁项可由模型通过 `kernel` 工具的 `permissions` / `search` / `get` 查询并用 `set_permission` 调整（含风险建议）；`kernel(action="lock")` 允许模型在当前会话内只紧不松地自锁，但**只有人类可在设置页或 `locks.json` 中解锁**。

**实现依据**：[项目资源检查](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/ProjectTrust.cs) · [执行模式映射](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Backend/NativeCSharpChatSession.cs) · [会话审批](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/KernelHost.cs) · [能力总表 `CapabilityRegistry`](https://github.com/iron-water/FuFuCode/blob/main/src/FuFuCode.Core/Backend/CapabilityRegistry.cs) · [两锁存储 `PermissionLocks`](https://github.com/iron-water/FuFuCode/blob/main/src/FuFuCode.Core/Backend/PermissionLocks.cs)
