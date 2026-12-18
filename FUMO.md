# FUMO 与 FumoHost：一次请求如何执行

假设用户发来一句「读一下 `global.json`，告诉我需要哪个 SDK」。即使只读一个文件，也可能有两次模型请求。**FumoHost 负责让多个客户端使用同一场会话；FUMO 负责在这场会话里执行回合。** 下面沿[主线 2.4.13](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5)的共享会话路径跟一次请求。

## 从发送到回答

1. **提交消息。** App、FUI 或 CLI 通过 `RemoteSession.SendAsync` 发出 `session.send`。这是本机 WebSocket 上的[宿主协议 v3](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Hosting/HostProtocol.cs#L13-L45)，不是发给模型的协议。[`HubSession.SendAsync`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/HubSession.Commands.cs#L83-L180) 对立即发送检查会话是否空闲、申请执行名额，再交给会话。发送成功只表示已受理，不代表模型已经回答。
2. **组装回合。** [`NativeCSharpChatSession.RunTurnAsync`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Backend/NativeCSharpChatSession.Turns.cs#L380-L469) 把本次消息、可用工具定义、模型和推理档位组为 `PureModelRequest`。`RoundRecorder` 接收流式文本、用量和工具回调。`PureCSharpAgentEngine` 串行推进同一会话的回合，检查历史尾部，追加本次输入，再进入模型循环。
3. **第一轮：模型要求读文件。** [`NativeAgentLoop.ExecuteLoopAsync`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Backend/NativeAgentLoop.cs#L121-L252) 记录 `model-request`，调用模型客户端。假设返回 `read_file(path="global.json")`，内核先记下带调用 ID 的助手消息，再安排执行。即使助手已经输出过几句文字，只要还有工具调用，这一轮就不是最终回答。
4. **工具回填。** [调度器](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/ExecutionScheduler.cs#L148-L195)按资源冲突和容量安排调用。两个独立读取可以并行，同一路径的读写需排队。普通结果按**模型声明顺序**回填，`ToolCallId` 对上原调用；并发完成顺序不改变对话顺序。工具被拒绝也会得到错误回执。
5. **第二轮：模型看到结果。** 没有新工具调用，也没有待处理的插话时，循环返回最终文本。会话记录 `settled` 并发出 [`TurnSettled`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Backend/NativeCSharpChatSession.Turns.cs#L482-L547)。客户端应检查结果：挂起、预算截断、中断和失败都不同于正常完成。

## 改哪一层？

| 想改变的行为 | 从这里读起 |
| --- | --- |
| 多端订阅、排队、共享资源、协作身份 | `FuFuCode.Daemon` 编译为 `FumoHost`。[`HostRuntime`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/HostRuntime.cs#L137-L192) 向每个会话提供 `KernelHost`。后者只是身份、工作区、预算与授权的契约，不是守护进程。 |
| 将模型、工具、安全策略和历史组装为产品会话 | `FuFuCode.Core` 的 [`NativeSessionFactory.Create`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Backend/NativeSessionFactory.cs#L180-L241)。工具实现和工作区后端在 `FuFuCode.Fumo`，模型协议适配在 `FuFuCode.Fumo.Protocols`，脚本工具在 `FuFuCode.Fumo.Scripting`。 |
| 何时再问模型、如何配对工具结果、如何重建上下文 | [`FuFuCode.Fumo.Kernel`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/FuFuCode.Fumo.Kernel.csproj) 只依赖 .NET 基础库。用 `IPureModelClient` 和 `IPureToolDispatcher` 可在测试中替换模型和工具，无须启动桌面或宿主。 |

## 模型下一次实际看见什么？

- **同一代内复用前缀。** [`BuildGenerationPrompt`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Core/Backend/NativeCSharpChatSession.Context.cs#L65-L129) 汇集基础提示、项目指令、规则和能力目录。工作区路径、计划和目录变更作为尾部注记加入，不回写旧消息。`GenerationFrame` 另记模型、推理档位和工具声明。新的一轮请求不等于换代。
- **接近窗口时压缩视图。** [请求前检查](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Backend/PureCSharpAgentEngine.Compaction.cs#L77-L109)优先比较上次输入 token 用量与模型窗口，默认阈值为 85%；缺用量时用字符数估算，窗口未知时才用字符上限。压缩不拆散工具组，成功后把摘要、状态台账、保留的指令、计划和近期历史写入新一代视图。摘要中的 `recall from=… to=…` 指向原事件序号。
- **查历史和查请求要分开。** [`ContextRenderer.Render`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/EventStorage.cs#L403-L440) 以最新代的 `View` 为起点，再追加后续消息；`Transcript` 则收集各代的原始消息。界面仍能翻到一段旧对话，不表示它还全文出现在模型请求里。

## 工具出现在清单里，为什么仍会被拒绝？

1. **声明与模式。** [`CapabilityDescriptor`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/Capabilities.cs#L46-L78) 描述效应和资源。宿主先过滤可用能力，循环核对本次请求是否声明了该工具。Plan 还检查 `PlanSafeFor(call)`，因此同一个集合工具可以允许查询，却禁止修改。
2. **策略与审批。** [`SecurityToolDispatcher`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo/Security/SecurityToolDispatcher.cs#L62-L110) 先执行策略判定，需要时走审批，等待后复核模式和策略快照；`CapabilityBus` 派发时重新查找当前可用路由。`Full` 不能恢复被撤回的能力，也不会覆盖显式拒绝。
3. **改变内核能力另需授权。** [`ModelAuthority`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/ModelAuthority.cs#L13-L44) 对用户授权、宿主上限和成员权限取交集。允许一次工具调用不等于允许修改内核参数。模型只能收紧审批，不能自行放宽。用户操作见[项目信任与审批](https://github.com/iron-water/FuFuCode/wiki/Permissions)。

## 断线、挂起和崩溃，分别恢复什么？

**客户端断线**时，按会话装载标识 `Epoch` 和帧序号 `Seq` [重新订阅](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Daemon/HubSession.cs#L143-L188)。缓冲仍覆盖缺口就补帧，否则用整份快照替换客户端状态。不要为补画面重发用户消息。

**会话重新装载**时，依据的是另一套序号：`KernelEventLog` 在 `sessions/<projectId>/fumo/<sessionId>.jsonl` 中按 `Sequence` 追加事件，外置图片在相邻的 `.jsonl.assets/` 目录。[读取时校验](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/EventStorage.cs#L33-L69)末行完整性和事件连续性；残行不会被当成成功写入。重建对话不会还原工作区文件，文件恢复见[工作区与检查点](https://github.com/iron-water/FuFuCode/wiki/Workspaces)。

- **挂起不是完成。** `suspended` 留下占位，阻塞型等待会暂停回合。模型服务可能在新一批调用中复用历史 ID，因此[挂起索引](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/KernelInbound.cs#L29-L80)按批次和调用 ID 配对，无法唯一匹配的旧答复不解除等待。匹配的回复以 [`resumed`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Kernel/KernelInbound.cs#L132-L174) 记录，循环在安全时机消费回复，不把新消息插到工具组中间。
- **崩溃后补回执，不重跑工具。** 如果工具已经返回，进程却在写入工具消息前退出，下次回合的 [`CompleteInterruptedBatch`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Fumo.Kernel/Backend/PureCSharpAgentEngine.cs#L259-L309) 按批次和调用 ID 找回 `result`。只有 `dispatched` 时，完成状态未知，必须先核对实际结果。

- **权限总表与元界面交互（`main`）：** 除了审批阶梯与 `ModelGrant`，开放配置均纳入 `CapabilityRegistry`（`locks.json` 两锁存储），经 [`KernelCapability`](https://github.com/iron-water/FuFuCode/blob/main/src/FuFuCode.Fumo.Kernel/Kernel/KernelCapability.cs) 暴露查询/调整/只紧不松自锁；并通过 [`SurfaceCapability`](https://github.com/iron-water/FuFuCode/blob/main/src/FuFuCode.Core/Backend/SurfaceCapability.cs) 与 [`SurfaceStore`](https://github.com/iron-water/FuFuCode/blob/main/src/FuFuCode.Core/Surfaces/SurfaceStore.cs) 在 App 侧栏/`SessionIsland` 与 FUI 间实时热挂载和排版动态界面。

想复现最后一种情况？[`KernelEventLifecycleTests.InterruptedBatch`](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/tests/FuFuCode.Fumo.Tests/KernelEventLifecycleTests.cs#L25-L68) 在回调里模拟掉电，重新加载日志，断言工具只执行了一次。[构建与测试](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test)给出了单独运行 `kernel-events` 的命令。
