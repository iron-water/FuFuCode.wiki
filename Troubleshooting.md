# 故障排查（Troubleshooting）

## 1. 命令找不到（`fui` / `fufucode` / `ffc`）

- **Windows**：安装完成后必须**新开一个终端**以刷新用户 `PATH`；检查安装根目录下的 `cli\` 与 `fui\` 是否位于旧版本路径之前。
- **Linux**：确认 `~/.local/bin` 已加入 `$PATH`；重新执行 `./fufucode-linux-x64/install.sh` 可重建软链。

## 2. 协议版本不匹配 / 客户端连不上 `FumoHost`

- FuFuCode **3.0** 使用 **协议 v3**；升级后请同步更新 App、FUI、CLI 与浏览器扩展，不要混用 2.x 客户端连接 3.0 `FumoHost`。
- 执行 `fufucode host status --json` 或 `fufucode host restart` 排查；日志位于 `<dataRoot>/host/host.log`。

## 3. 模型提示缺少 `ModelGrant` / 被拒绝保存配置

- 拒绝信息会给出精确的 `fumo.model-grant.<flag>` 键（例如 `SaveProject` / `SaveGlobal`）。
- 可直接让模型通过 **`ask_user(elevations)`** 发起提权申请并由你在 App/FUI/CLI 选择 `deny` / `session` / `project` / `global`，或在设置页检查 `locks.json` 与 `.fumo/locks.json` 的开关锁/范围锁状态。

## 4. 浏览器扩展未热重载或控制休眠标签页卡住

- 3.0 MV3 扩展内置 `reloadProtocol: 1` 与构建哈希校验；若浏览器仍运行旧版缓存脚本，请在扩展管理页点击一次重新加载或重新执行 Native Messaging 登记。
- 休眠/冻结的 Edge 标签页现已通过 CDP 自动无焦点唤醒并设硬超时；如遇浏览器自身受保护页面（如 `edge://settings`），工具会明确报错。

## 5. `team wait` 后会话看起来卡住

- 状态栏会明确显示当前等待原因；按 **`Esc` / `Ctrl+C`** 或点击状态胶囊即可仅解除当前会话的 `team`/`msg` 等待而不误杀正在运行的子成员。
- 重启宿主或重开会话会自动触发脑裂自愈，清理与 `team.jsonl` 不一致的残留内核挂起。

## 6. Linux 上图像不显示或无法使用 `FuFuReFS` / `WriteIsolation`

- **图像/公式渲染**：确认已安装 `libfontconfig1` 且终端支持 SIXEL。
- **检查点与沙箱**：Linux 3.0 暂不支持 `FuFuReFS` 与 `WriteIsolation`，会自动使用 `shadow-git`（需安装 `git`）；桌面端 App 在 3.0 仅交付 Windows x64。
