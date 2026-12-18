# FuFuCode 3.0 — Revolution & Upheaval (革新与激变)

**A local-first coding agent workbench powered by the pure-C# FUMO microkernel, uniting Desktop App, FUI, CLI, and Browser WEB (`src/web/`) over one `FumoHost` Protocol v3 daemon.**

## Highlights of v3.0.0

- **Labmen Unified Collaboration**: replaces legacy `subagent` and `graph_*`. Every member is a resumable `FumoHost` session with `team` / `msg` / `board`, cursor-based pull reports, Ribbon topology canvas, floating Inspector, sidebar Inbox, and isolated `FuFuReFS` / `shadow-git` forks.
- **CapabilityRegistry & Two-Lock Permissions**: one table (`locks.json` + `.fumo/locks.json`) governing **`Locked`** (toggle lock) and **`Bounded`** (range lock), 3-gate visibility, and direct human elevation via **`ask_user(elevations)`** (`deny` / `session` / `project` / `global`).
- **Four-Head Shared Host & Browser Plan A**: Chrome/Edge MV3 companion unifies browser control and page-context capture under `agent.browser-use` (`sdk: 2`) and ships the sibling `src/web/` client alongside App, FUI, and CLI.
- **Windows 11 Settings Fluent 2 Desktop & FUI 2D Topology**: layered Win11 gray/overlay theme, Mica, modular `SessionIsland`, FUI 2D topology navigation, expandable session action cards, resume-command clipboard, SIXEL / KaTeX / Typst / TikZ / 15 Mermaid engines.
- **Official Linux x64 `.NET 11` Release**: ships **CLI + FUI + FumoHost + bundled extensions** (Desktop App, `FuFuReFS`, and `WriteIsolation` are Windows-only in 3.0).
- **3-Tier TIA Test Runner**: `scripts/test.ps1` (T0/T1/T2), unified `--case`/`--tag`/`--parallel`/`--list`, safe parallel & worker isolation, and `LabmenSimTests` pure-memory simulation.

## Quick Start

```sh
# Windows: run FuFuCode-Native-Setup.exe (open a new terminal afterwards)
# Linux:
tar -xzf FuFuCode-3.0.0-linux-x64.tar.gz
./fufucode-linux-x64/install.sh

# Configure endpoint (stores env var name, never raw API key)
fufucode settings set --endpoint-url https://api.openai.com/v1 --model gpt-4.1 --api-key-env OPENAI_API_KEY
fufucode status --json

# Launch FUI or run headless CLI
fui --project .
fufucode "Find the root cause of this failing test and fix it"
```

Verify downloads with `SHA256SUMS.txt` on the [v3.0.0 release page](https://github.com/iron-water/FuFuCode/releases/tag/v3.0.0).

## Chinese Deep-Dive Pages

[Home](Home) · [Getting Started](Getting-Started) · [Linux 3.0](Linux) · [Labmen](Labmen) · [Permissions](Permissions) · [FUMO](FUMO) · [Desktop](Desktop) · [FUI](FUI) · [CLI](CLI) · [Models](Models) · [Workspaces](Workspaces) · [Extensions](Extensions) · [Build & Test](Build-and-Test) · [Troubleshooting](Troubleshooting)
