# 在 Linux 上使用 FuFuCode

先选版本。想在 x64 机器上直接用打包好的程序，可以用 [v2.0.0 的 Linux 包](https://github.com/iron-water/FuFuCode/releases/tag/v2.0.0)。想用 `team`、新版 FumoHost 或 [Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen)，请走[源码构建](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test)。**Windows v2.4.0 的发布页不提供 Linux 安装包。** 不要把旧包的 `host` 子命令当作新版宿主命令使用。

## Linux x64 免安装试用（v2.0.0）

从同一个发布页下载 `Fufucode-2.0.0-linux-x64.tar.gz` 和 `SHA256SUMS.txt`，保留大小写。下面使用 Bash 和 GNU coreutils。在只放这两份文件的新目录里执行：

```bash
grep -E '^[[:xdigit:]]{64}  Fufucode-2\.0\.0-linux-x64\.tar\.gz$' SHA256SUMS.txt | sha256sum --check -
```

确认显示正确的文件名和 `OK` 后再继续。若不匹配、缺文件或没有读到校验行，不要运行该包。

```bash
tar -xzf Fufucode-2.0.0-linux-x64.tar.gz
./fufucode-linux-x64/bin/fufucode --help
./fufucode-linux-x64/bin/fui --help
```

这个包的 [`fufucode` 启动器](https://github.com/iron-water/FuFuCode/blob/v2.0.0/scripts/packaging/linux/fufucode) **不带参数会启动桌面应用**，需要图形会话。SSH 或纯终端请使用 `fui` 或带参数的 `fufucode`。想不安装就进入某个练习项目，用解压目录下 `bin/fui` 的绝对路径启动，避免执行到系统里的其他版本。

## 可选：安装到当前用户目录

[安装脚本](https://github.com/iron-water/FuFuCode/blob/v2.0.0/scripts/packaging/linux/install.sh)默认使用 `~/.local/lib/fufucode`，会替换此处由它安装的旧版，并设置 `~/.local/bin` 下的两个符号链接。若已在用另一版，请先确认安装目录和链接目标。无需 `sudo`。

```bash
./fufucode-linux-x64/install.sh
export PATH="$HOME/.local/bin:$PATH"
command -v fufucode fui
fufucode --help
fui --help
```

`export` 只对当前终端和子进程生效。确认路径正确后，回到一个无敏感信息的练习目录，执行 `fui`。用 `/connect` 按服务商说明配置模型；在凭据步骤可输入 `env:MY_MODEL_KEY` 引用启动前已配置的环境变量。不要把密钥贴进对话。详细命令以 [v2.0.0 FUI 手册](https://github.com/iron-water/FuFuCode/blob/v2.0.0/src/Fufucode.Fui/README.md) 为准。

配置好后，可以退出 FUI，在有 `README.md` 的练习项目里执行：

```bash
fufucode --new --plan '只读 README.md，引用第一行。'
```

## 在同一台机器试用主线

- Linux 区分大小写。v2.0.0 的默认数据目录名是 `Fufucode`，新版[源码](https://github.com/iron-water/FuFuCode/blob/55a7f88ad06ab4456eba4204032e184761e17a7a/src/FuFuCode.Fumo.Kernel/FumoDataRoot.cs)用 `FuFuCode`。不确定在读哪一份数据时，先检查是否设置了 `FUFUCODE_DATA_ROOT`。不要靠移动或合并两个目录排查问题。
- 在新终端里给试用版单独指定一个空目录作为数据根。它只隔离应用数据，不隔离工作区文件。主线需要 .NET 11 SDK，[构建步骤](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test)使用 PowerShell 7，不是 Bash。
- 如果在 Chrix 中使用 FUI，公开[源码 2.4.16 的 Magpie 说明](https://github.com/iron-water/FuFuCode/blob/55a7f88ad06ab4456eba4204032e184761e17a7a/ext/fufu-magpie/README.md)介绍了网关与模型目录同步。它依赖 Windows 侧的适配器和客体网络；同步不代替安装 FUI，也不包含在上面的 v2.0.0 包中。
