# Labmen 多成员协作（v3.0.0）

在 FuFuCode 3.0 中，历史 `subagent` 与旧 `AutoDev` / `Graph` 已彻底退役，统一收敛为 **Labmen**：**每一个团队成员都是一条独立的、可恢复的 `FumoHost` 会话**。

## 核心模型

- **工具装配**：普通会话默认持有 `team` 工具；加入团队后的成员按授权追加 `msg` 与 `board`。
- **身份与上限**：成员权限通过 `AgentIdentity` 逐级派生，子成员权限与子团队范围严格满足 **`child ⊆ parent`**。
- **持久化与恢复**：团队事件以只追加 JSONL 存储在 `<dataRoot>/teams/<团队ID哈希>/team.jsonl`，`index.sqlite` 为可随时删除重建的派生索引；重启后基于持久结算边界（`SettledThrough`）与已消费入站记录安全恢复，不靠墙钟猜测。
- **生命周期与窗口挂钩（`TeamHooks`）**：支持 `auto` / `suspend` / `cancel` / `finish` 与无头定时团队；连接的世代编号防止重连竞态与旧窗口误关团队。

## 上行汇报与事实板（游标拉取）

- **事实板（`board`）**：只追加共享事实，不等于主动唤醒。
- **游标拉取汇报（`teamReports`）**：
  - `team.completion-delivery`：默认 `pull`（经 `team(wait)` / `team(read_result)` 读取后去重，未读项于自然回合合并为轻量宿主通知），可选 `passive` / `followup`。
  - `team.busy-operator-send`：默认 `in_turn`（忙碌上级在工具批安全点消费上行 `msg(send)`，不拆散工具组）。
  - `team.idle-root-send`：默认 `passive`（空闲根会话不被动打断；需人类或上级拍板请用 `msg(ask)`）。

## 同构拓扑界面（App & FUI `topo` 页面）

- App（`F6`）与 FUI 的 **`topo` 页面**共享同一 `TeamTopology` 投影：
  - **Ribbon 功能区命令栏**：分组展示常用动作、调集与存活策略；
  - **2D 拓扑画布**：支持平移/缩放/方向键导航与折叠子树异常冒泡；
  - **悬浮成员信息块**：点击节点查看状态、模型/档位、用量与操作；
  - **共享侧栏收件箱**：统一处理 `ask` 答复、`approval` 审批、`publish_check` 与冲突解除。

## 隔离工作区

成员工作区存放在 `<dataRoot>/labmen-workspaces/`：Windows 支持 `FuFuReFS` 区块克隆，缺组件或 Linux 3.0 自动回退至 `shadow-git`。`publish`（生成候选引用）与 `export`（导出至项目工作树）严格分离。

## 外部 MCP 通道

```sh
fufucode team list --json
fufucode team mcp   # 独立外部协作入口（受 AllowAttach 与边界约束，与人类控制通道隔离）
```
