# 安装与第一次对话

这里以 **Windows x64 发行版 [v2.4.0](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0)** 为例。目标很简单：让模型读一份你准备的文件，并回答一个只有读过文件才能答对的问题。下面的对话命令也适用于[主线源码 2.4.13](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/build/Version.props#L15)。

此处的 Windows 包自带运行时，不需要先安装 .NET SDK。它不提供模型或额度。开始对话前，请向模型服务商或本地服务管理员确认 **API 地址、接口协议、模型 ID** 和所需的凭据。暂时没有模型也可以先检查安装。使用 Linux 时请看 [Linux 安装与试用](https://github.com/iron-water/FuFuCode/wiki/Linux)。

## 1. 下载并核对文件

在 [v2.4.0 的 Assets](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0) 下载 `SHA256SUMS.txt`，再选**一个**包，放在同一目录，保留原文件名：

- **`FuFuCode-Native-Setup.exe`**：推荐。安装向导会把两条命令所在的目录加入当前用户的 `PATH`。
- **`FuFuCodeNative.zip`**：不想运行安装程序时选它。需要完整解压，不能只取出两个 `.exe`。

安装包未签名。运行或解压前，在下载目录打开 PowerShell，执行下面的检查。选 ZIP 的话，把第一行的文件名改成 `FuFuCodeNative.zip`。

```powershell
$asset = 'FuFuCode-Native-Setup.exe'
$hash = (Get-FileHash -LiteralPath $asset -Algorithm SHA256 -ErrorAction Stop).Hash
$sums = Get-Content -LiteralPath .\SHA256SUMS.txt -ErrorAction Stop
if ($sums -contains "$hash  $asset") {
    "校验通过：$asset"
} else {
    throw '文件名或 SHA-256 不匹配，请勿运行'
}
```

只在校验通过后继续。找不到匹配项时，检查是否混用了不同版本的清单、浏览器是否给文件名加了序号，再从同一发布页重新下载。

## 2. 让终端找到命令

**安装版**：双击安装程序，完成后关闭旧终端窗口，重新打开 PowerShell。

**ZIP 版**：解压到独立目录。在能同时看到 `cli` 和 `fui` 两个子目录的位置打开 PowerShell，执行下行。这只对当前窗口生效，后续操作留在这个窗口里。

```powershell
$env:Path = "$PWD\cli;$PWD\fui;$env:Path"
```

两种方式都运行：

```powershell
Get-Command fufucode, fui -All
fufucode --help
fui --help
```

`fufucode` 是命令行工具，`fui` 是全屏终端。两份帮助都能显示，就可以开始了。若找到多份程序，先看 `Source` 列，确认两者来自同一安装目录下的 `cli` 和 `fui`。v2.4.0 的 CLI 帮助列出 `graph`，主线 2.4.13 列出 `team` 和 `trust`。仍找不到命令或出现宿主版本错误，见[故障排查](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting)。

## 3. 在小项目中连接模型

新建一个空文件夹，在里面放一个 `README.md`。写一行「演示项目代号：……」，自己填一个不敏感的代号。**在这个文件夹中**打开 PowerShell（ZIP 版请在原窗口用 `Set-Location` 进入），运行：

```powershell
fui
```

如果出现[项目信任提示](https://github.com/iron-water/FuFuCode/wiki/Permissions)，先核对目录。下面带 `/` 的命令都在 **FUI 输入框**里逐条提交，不是在 PowerShell 里运行。默认空闲时用 `Ctrl+Enter` 提交，`Enter` 换行；选择器和连接向导里用 `Enter` 确认。

1. **先提交 `/mode plan`**，看到「只读规划」再继续。新建 FUI 会话会请求完全访问权限；`/plan` 只是查看计划，不能切换权限。
2. 提交 `/connect`。选择服务商预设或「自定义端点」，核对地址；如果出现协议列表，按服务商的 API 文档选择。
3. 到「连接 · 凭据」再输入凭据。Windows 可在这一步把 Key 存入系统凭据库，或用 `env:MY_MODEL_KEY` 引用已有变量。不要把 Key 发到对话里。
4. 选择可用模型，或选「手动输入模型 ID」。在「连接确认」页核对协议、地址和模型，按 `Enter`。不知道该选哪项，见[模型与端点](https://github.com/iron-water/FuFuCode/wiki/Models)。

## 4. 验证第一次对话

在 FUI 中提交下面这句话，不要把代号写进问题：

> 请只读当前目录的 README.md，告诉我演示项目代号，并引用对应的原文。不要修改文件。

把回答和文件逐字比对。**看到「已连接」只说明配置已应用；能答对代号并引用原文，才验证了这次模型请求和文件读取。** 只读模式限制工具操作，不会阻止模型服务收到文件内容。换到真实项目之前，请确认哪些内容可以发给该服务。

想改用命令行？等本轮结束，提交 `/quit` 退出 FUI。在同一项目目录执行下面的命令，用已保存的端点另开一次只读对话：

```powershell
fufucode --new --plan "请只读 README.md，引用写有演示项目代号的那一行。"
```

接下来：[桌面应用](https://github.com/iron-water/FuFuCode/wiki/Desktop) · [FUI 操作与快捷键](https://github.com/iron-water/FuFuCode/wiki/FUI) · [CLI 与脚本](https://github.com/iron-water/FuFuCode/wiki/CLI) · [模型请求失败怎么办](https://github.com/iron-water/FuFuCode/wiki/Models)

**实现依据**：[发布校验清单](https://github.com/iron-water/FuFuCode/blob/v2.4.0/.github/workflows/release.yml#L268-L279) · [Windows 打包布局](https://github.com/iron-water/FuFuCode/blob/v2.4.0/scripts/packaging/package-native.ps1#L352-L380) · [安装程序 PATH](https://github.com/iron-water/FuFuCode/blob/v2.4.0/scripts/packaging/FuFuCode-Native.iss#L126-L131) · [FUI 新会话](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Fui/Runtime/FumoTuiSession.cs#L184-L200) · [CLI 参数](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Cli/Program.cs#L894-L934)
