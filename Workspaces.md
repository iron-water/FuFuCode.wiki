# 工作区与检查点（Workspaces & Checkpoints）

FuFuCode 为普通会话与 Labmen 多成员协作提供可回退、可隔离的工作区与检查点机制。

## 1. 两种后端与平台支持

| 后端 | 平台 | 适用场景与特点 |
| --- | --- | --- |
| **`FuFuReFS`（Store v2）** | **仅 Windows（ReFS Dev Drive）** | 利用 `FSCTL_DUPLICATE_EXTENTS_TO_FILE` 块克隆实现极速隔离分叉与并行删除；共享依赖目录去重缓存 |
| **`shadow-git`** | **Windows & Linux** | 默认通用回退后端（Linux 3.0 唯一后端），在 `<dataRoot>/workspace-history/` 维护独立影子 Git 仓库，**不污染用户仓库的 `.git/index` 与 `HEAD`** |

- 普通会话每次修改均可产生检查点并在时间线中查看/还原（还原操作可撤销并告知模型）。
- 若检查点前序子进程尚未释放文件句柄，回收凭证会持久化并在下次租约获取时自动清扫。

## 2. Labmen 隔离分叉、`publish` 与 `export`

- 成员工作区落盘于 `<dataRoot>/labmen-workspaces/`，优先 `FuFuReFS`，缺组件或 Linux 自动使用 `shadow-git`。
- **`publish`**：把成员视图差异合成为独立候选引用（`refs/fumo/candidates/<id>`），不直接改动用户工作树。
- **`export`**：仅在确认后把已发布变更集快进导出到项目工作树，保留用户私有排除规则并在用户 `HEAD` 漂移时安全拒绝。

## 3. 写入隔离（`WriteIsolation`）

- 仅 Windows 提供基于受限令牌与可撤回 ACL 的写入隔离沙箱；Linux 3.0 明确标记不支持并在各入口给出诚实提示。
- 涉及真实 ReFS Dev Drive 的验证可通过 `pwsh scripts/test-refs-workspace.ps1 -DevDrive R:\` 执行。
