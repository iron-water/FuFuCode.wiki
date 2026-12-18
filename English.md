# Your first read-only conversation on Windows

Give FuFuCode a folder with one file, ask it to quote a line you wrote, then reopen the conversation. You can check the installation without a model. For the conversation, you need a model provider or local server that supports tool calls. FuFuCode does not include a model or API credits.

This guide uses the **[Windows x64 v2.4.0 release](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0)**. The [2.4.13 source snapshot](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/build/Version.props#L15) is a different version. One way to tell them apart: `fufucode --help` lists [`graph` in v2.4.0](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Cli/Program.cs#L908) but [`team` and `trust` in 2.4.13](https://github.com/iron-water/FuFuCode/blob/cdf24750952fd8e6433d698066ea7b18e6fd1ff5/src/FuFuCode.Cli/Program.cs#L891-L892). You don't need those commands for this walkthrough.

## 1. Verify and install the download

Under **Assets** on the [v2.4.0 release page](https://github.com/iron-water/FuFuCode/releases/tag/v2.4.0), download `FuFuCode-Native-Setup.exe` and `SHA256SUMS.txt` into the same folder. The installer is unsigned. Before running it, open PowerShell in that folder and check the filename and SHA-256 against `SHA256SUMS.txt` ([how the list is generated](https://github.com/iron-water/FuFuCode/blob/v2.4.0/.github/workflows/release.yml#L268-L279)):

```powershell
$asset = 'FuFuCode-Native-Setup.exe'
$hash = (Get-FileHash -LiteralPath $asset -Algorithm SHA256 -ErrorAction Stop).Hash
$sums = Get-Content -LiteralPath .\SHA256SUMS.txt -ErrorAction Stop
if ($sums -contains "$hash  $asset") {
    "Match: $asset"
} else {
    throw 'No match. Do not run this file.'
}
```

Continue **only** if you see `Match:` and the right filename. Otherwise, download both files again from the same release, keeping their original names.

Run the installer, then open a **new** PowerShell window. The [package includes the .NET runtime](https://github.com/iron-water/FuFuCode/blob/v2.4.0/scripts/packaging/package-native.ps1#L352-L371); you don't need the SDK. Install Git and make sure it's on your `PATH` if you want workspace checkpoints.

```powershell
Get-Command fufucode, fui -All
fufucode --help
fui --help
```

Both help screens should open. `fufucode` is the command-line interface (CLI). `fui` opens the full-screen terminal interface (FUI).

## 2. Start in a safe folder

Create a new, empty folder. In a text editor, save a file named `README.md` there. Write `Project codename:` followed by a made-up name of your choice. Use nothing confidential: **read-only mode restricts the agent's tools, but the model provider can still receive file contents**.

Open PowerShell **in that folder** and run `fui`. If prompted about project trust, check the folder path before deciding.

Type commands starting with `/` **in FUI**, not PowerShell. By default, **Ctrl+Enter** submits a message or command while idle. **Enter** inserts a newline in chat and confirms a choice in the setup wizard.

Submit `/mode plan` before your first prompt. Wait for **只读规划** (read-only planning). [New FUI sessions request full access](https://github.com/iron-water/FuFuCode/blob/v2.4.0/src/FuFuCode.Fui/Runtime/FumoTuiSession.cs#L182-L200). The shorter `/plan` shows the task list; it does not change permissions.

## 3. Connect a model and check the answer

Submit `/connect` in FUI. Use the API details from your provider:

1. Pick a preset or **自定义端点** (custom endpoint). Check the base URL before providing credentials. If prompted, choose the matching API: OpenAI Chat Completions, OpenAI Responses, Anthropic Messages or Google Gemini.
2. At **连接 · 凭据** (credentials), enter `env:MY_MODEL_KEY` to reference an existing environment variable named `MY_MODEL_KEY`, or enter the key here to save it in Windows Credential Manager. Never send a key as a chat message.
3. Pick a model. If the catalog is unavailable, enter the exact model ID manually. At **连接确认** (confirm connection), review the protocol, address and model, then press **Enter**.

**已连接** (connected) means the settings were applied. To test an actual request, confirm you still see **只读规划** and send this without revealing the name:

> Read only README.md in this folder. Quote the complete line that gives the project codename. Do not change anything.

Compare the reply with the file. Look for your exact wording and the name you chose.

## 4. Continue the same conversation

After the reply finishes, submit `/quit`. In PowerShell, run `fui --continue` from the same folder to resume the project's most recent conversation. Check that you see the previous exchange and use `/mode plan` again before asking a follow-up.

To pick a specific conversation, run `fufucode sessions list --json`, copy its `id`, and replace `SESSION_ID` in `fui --session SESSION_ID`. Don't combine `--session` with `--continue`.

Prefer a one-shot request? With the endpoint saved, this PowerShell command starts a **separate** read-only conversation:

```powershell
fufucode --new --plan "Read README.md and quote the project codename line."
```

## If something goes wrong

| Symptom | What to check |
| --- | --- |
| A command is missing or the host reports a version mismatch | Reopen PowerShell. In `Get-Command fufucode, fui -All`, check that the selected paths point to `cli` and `fui` under the same installation. |
| The provider rejects the request | Run `fufucode status --json` in PowerShell. Check `endpoint.baseUrl`, `endpoint.modelId` and `endpoint.credentialConfigured`. A local credential does not guarantee provider access. Recheck the protocol and model permissions with your provider. |
| Wrong file or missing conversation | Compare `project` in `fufucode status --json` with the folder containing `README.md`. Return to that folder and list its sessions again. |

Before sharing an error report, remove keys, private URLs, file paths and conversation content.

## More guides & documentation

- [README (English)](https://github.com/iron-water/FuFuCode/blob/main/README.md) · [简体中文 README](https://github.com/iron-water/FuFuCode/blob/main/README.zh-CN.md) · [Wiki Home (中文)](https://github.com/iron-water/FuFuCode/wiki)
- [Installation and ZIP setup](https://github.com/iron-water/FuFuCode/wiki/Getting-Started) · [Linux guide](https://github.com/iron-water/FuFuCode/wiki/Linux) · [Troubleshooting](https://github.com/iron-water/FuFuCode/wiki/Troubleshooting)
- [Models and endpoints](https://github.com/iron-water/FuFuCode/wiki/Models) · [Permissions, trust & locks](https://github.com/iron-water/FuFuCode/wiki/Permissions)
- [Terminal shortcuts (FUI)](https://github.com/iron-water/FuFuCode/wiki/FUI) · [CLI and scripting](https://github.com/iron-water/FuFuCode/wiki/CLI) · [Desktop](https://github.com/iron-water/FuFuCode/wiki/Desktop) · [Labmen](https://github.com/iron-water/FuFuCode/wiki/Labmen) · [Workspaces](https://github.com/iron-water/FuFuCode/wiki/Workspaces) · [Extensions](https://github.com/iron-water/FuFuCode/wiki/Extensions) · [FUMO & FumoHost](https://github.com/iron-water/FuFuCode/wiki/FUMO) · [Build & Test](https://github.com/iron-water/FuFuCode/wiki/Build-and-Test)
