# FuFuCode 使用手册

[English quick start](https://github.com/iron-water/FuFuCode/wiki/English) · [仓库概览 (README)](https://github.com/iron-water/FuFuCode/blob/main/README.zh-CN.md) · [下载发行版](https://github.com/iron-water/FuFuCode/releases/latest) · [源代码](https://github.com/iron-water/FuFuCode) · [问题反馈](https://github.com/iron-water/FuFuCode/issues)

FuFuCode 是一个在本机仓库里工作的编码助手。你提供模型端点，在桌面 App、全屏终端 `fui` 或命令行 `fufucode` 中工作。在 2.4 系列中，会话由同一个后台进程 **FumoHost** 管理。模型可以在本机运行，也可以来自远程服务；选择远程服务时，请先确认哪些代码可以发送出去。

## 第一次用，先做这三件事

1. 安装：[Windows x64](https://github.com/iron-water/FuFuCode/wiki/Getting-Started) · [Linux x64](https://github.com/iron-water/FuFuCode/wiki/Linux)。新开终端，运行 `fufucode --help` 和 `fui --help`，不需要先配模型。
2. [连接模型](https://github.com/iron-water/FuFuCode/wiki/Models)。选对服务协议，填写端点和模型 ID。FuFuCode 不附送模型额度。
3. 在一个你允许模型读取的小项目里，先让它解释代码，不急着让它动手：

```sh
fufucode --new --plan "从 README 出发，找出程序入口和一个对应的测试。给出文件路径，不要修改文件。"
```

回答能指向你打开后可以验证的文件，才算完成第一次试用。如果卡在权限确认，先读[项目信任与审批](https://github.com/iron-water/FuFuCode/wiki/Permissions)。

## 我用的是哪个版本？

| 来源 | 如何辨认 | 读哪部分 |
| --- | --- | --- |
| [Windows 发行版 v2.4.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) | `fufucode --help` 列出 `graph`，宿主协议 v2 | 从安装、模型、命令行和终端开始。该版本不提供 `team`。 |
| [主线源码 2.4.13](https://github.com/iron-water/FuFuCode/tree/cdf24750952fd8e6433d698066ea7b18e6fd1ff5) | 帮助中有 `team` 和 `trust`，宿主协议 v3 | 可以使用 Labmen。需要从源码构建，不能把这里的版本号当作下载链接。 |
| [Linux x64 发行版 v2.0.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.0.0) | `Fufucode-2.0.0-linux-x64.tar.gz` | 看 [Linux 安装与试用](https://github.com/iron-water/FuFuCode/wiki/Linux)，旧包的宿主命令与本手册不同。 |

主线示例固定在可复现的源码版本，不代表最新发行包。`main` 分支后续已合入团队起始对话中断恢复、[`Chrix` 上的 FUI 与 Magpie 同步](https://github.com/iron-water/FuFuCode/wiki/Linux)、`locks.json` 两锁权限模型、`surface` 元界面、桌面端 Labmen 功能区/侧栏收件箱与存活策略，以及 `team export` 中断恢复。完整模块地图见 [中文 README](https://github.com/iron-water/FuFuCode/blob/main/README.zh-CN.md)。

用其他版本时，先看该版本的帮助。**同一数据目录不要混用不同协议的客户端与宿主。** 遇到协议不一致，请看[切换版本与排错](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting)。

## 按任务查找

| 你想做的事 | 入口 |
| --- | --- |
| 在桌面打开项目、设置模型、查看待办 | [Desktop：桌面应用](https://github.com/iron-water/FuFuCode/wiki/Desktop) |
| 把命令输出交给模型，或继续上次的工作 | [CLI：命令行与脚本](https://github.com/iron-water/FuFuCode/wiki/CLI) |
| 在终端选择模型、查看上下文、找回对话 | [FUI：全屏终端](https://github.com/iron-water/FuFuCode/wiki/FUI) |
| 决定哪些操作交给模型，哪些需要自己确认 | [权限与审批](https://github.com/iron-water/FuFuCode/wiki/Permissions) |
| 让两个成员独立查看不同模块，再汇总证据 | [Labmen 团队协作](https://github.com/iron-water/FuFuCode/wiki/Labmen) · 主线 |
| 选择共享或独立工作区，判断结果是否进入 Git | [工作区与检查点](https://github.com/iron-water/FuFuCode/wiki/Workspaces) · 主线 |
| 在技能、脚本、MCP 与插件之间做选择 | [扩展指南](https://github.com/iron-water/FuFuCode/wiki/Extensions) |
| 追踪一次请求、理解挂起与恢复 | [FUMO 内核与宿主](https://github.com/iron-water/FuFuCode/wiki/FUMO) |
| 在自己的机器构建、运行离线回归 | [构建与测试](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test) |
| 命令找不到、没有模型、宿主连不上、会话看似丢失 | [故障排查](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting) |
