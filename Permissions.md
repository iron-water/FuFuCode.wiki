# 权限模型：一表 · 两锁 · 五面 + `ask_user` 提权闭环

FuFuCode **v3.0.0** 重构了全机权限与设置架构，核心目标是**消除多套分散锁存储与“模型盲飞撞墙无出口”**。

## 1. 一表（`CapabilityRegistry`）

工具、技能、扩展、面板、动态 UI 表面（`ui.surface.<id>`）与系统设置全部登记在同一个注册表中：
- 每个条目具备默认值（默认姿势偏向**宽松/开**、尽量不上锁）、风险建议等级与 UI 绑定元数据。
- 纯人类偏好（如 App 通知细节与 FUI 快捷键）标记 `ModelExposed: false, PromptVisible: false, Lockable: false`，不进入模型权限面。

## 2. 两锁（统一存储在 `locks.json`）

| 锁类型 | 文件落点 | 语义 |
| --- | --- | --- |
| **开关锁（`Locked`）** | `<dataRoot>/locks.json`（全局）+ `<project>/.fumo/locks.json`（项目级，仅允许收紧） | 锁住后无论当前值为开或关，模型都严禁修改，仅人类可解锁；人类撤回授权自动上锁 |
| **范围锁（`Bounded`）** | 同上 | 限定枚举白名单或数值上下限；模型可在锁内自由收紧或放宽（不是单向棘轮） |

- 会话级模型自锁记录在会话事件日志中；下属团队权限严格受 **`child ⊆ parent`** 天花板约束。

## 3. 三个运行时闸门

1. **是否对模型开放**：一旦开放，模型均可通过统一工具查改该条目。
2. **是否显式写入系统提示词**：`PermissionCatalogService.BuildPromptSummary()` 统一生成显式摘要，其余开放项按需拉取。
3. **权限锁裁决**：按分层锁与范围锁裁决真实修改权。

## 4. `ask_user(elevations)` 人类直接提权闭环

当模型调用缺少某项 `ModelGrant`（例如 `SaveProject` / `SaveGlobal`）时：
1. `ModelAuthority.Demand` 拒绝文案直接指明精确 `fumo.model-grant.<flag>` 键与申请方式。
2. 模型可通过结构化 `ask_user(elevations)` 发起提权申请（附目标键、建议范围与风险等级）；**严禁模型自提权**。
3. 人类在 **App**（`AskUserDialogModel`）、**FUI**（`FuiAskUserDialog`）或 **CLI** 中明确选择 **`deny` / `session` / `project` / `global`**。
4. 挂起与恢复在实时回合与 K1 持久挂起之间保持原子一致，且始终不超过母会话/宿主天花板。

## 5. 双端设置页操作

- **App**：设置页由注册表 schema 驱动，每个可锁项均通过统一 `SettingsLockControl` 显式区分 **开关锁 + 范围锁 / 仅开关锁 / 不可锁**，并诚实提示跨层残留锁。
- **FUI**：`/settings set <key>.locked|bound <val> [--project]`，支持 `browser.*` 全 5 项权限设置及与 App 对齐的分层锁提示。
