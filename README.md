# NOVA Guard (Open-Source Edition)

![NOVA Guard](assets/nova.svg)

**NOVA Guard** is a free, open-source desktop network guard and isolated account-vault console for AI clients (Claude Desktop, Claude Code CLI, ChatGPT / Codex Desktop, Codex CLI, and Antigravity IDE) on **Windows 10/11 (x64)** and **macOS (Apple Silicon)**.

This open-source edition runs **completely locally with no account sign-in or subscription gate**.

## Features

- **Egress IP & Region Allowlist**: Verifies proxy routes, exit IP addresses, ASN/region rules, and DNS/STUN leak posture before launching managed AI clients.
- **Multi-Account Vaults (`账号仓`)**: Isolated workspaces and proxy bindings for running and switching multiple Claude / Codex / Antigravity accounts cleanly without cross-account cookie or egress contamination. See [Claude Multi-Account Guide](docs/windows-claude-accounts.md).
- **Circuit Breaker & Process Guard**: Automatic policy lock and process containment when exit rules fail; Windows edition includes a dedicated `NovaGuardService` (`LocalSystem`) with WFP network filtering and crash-safe WAL rollback.
- **CleanRoom & Hygiene Checks**: Audits environment variables, Electron/proxy caches, and local traces, with encrypted backups on Windows.
- **Local AI Usage Telemetry**: Reads local Claude / Codex / Antigravity usage windows directly on your machine without third-party servers.
- **Audit & Alerts**: Structured event logs, sanitized diagnostic bundles, desktop notifications, and optional Feishu webhooks.

## Install

Download pre-built installers from [GitHub Releases](https://github.com/tetiplaybill-gif/nova-guard/releases):

- **macOS (Apple Silicon)**: Open `NOVA-Guard-v5.0.3-macOS-arm64.dmg` and drag `NOVA Guard.app` into `Applications`.
- **Windows 10/11 x64**: Run `NOVA-Guard-v5.0.3-setup.exe` (administrator privileges required to register `NovaGuardService`) or extract `NOVA-Guard-v5.0.3-portable.zip`.

After installation, select the AI clients to protect, configure your allowed egress IP or region in **Allowlist (`白名单`)**, and run a network check.

## Build from Source

### Windows 10/11 x64

Requires Visual Studio C++ Build Tools, Windows SDK, Inno Setup 6, and Rust (2024 edition):

```powershell
./make-release.ps1
```

### macOS (Apple Silicon)

Requires Xcode Command Line Tools and Rust (2024 edition):

```bash
bash scripts/package-macos-preview.sh --native
open 'target/macos/NOVA Guard.app'
```

## Documentation & Licensing

- [简体中文 README](README.zh-CN.md)
- [Platform & Build Notes](NOVA.md)
- [Claude Multi-Account Switching Guide](docs/windows-claude-accounts.md)
- [Security Policy](SECURITY.md)
- [Open-Source Licenses & Upstream Notices](NOTICE) (MIT / Apache-2.0, including upstream attributions to ClaudeGuard and CodexBar)
