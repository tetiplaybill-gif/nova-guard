# NOVA Guard（开源无登录版）

![NOVA Guard](assets/nova.svg)

**NOVA Guard** 是一款面向 **Windows 10/11 (x64)** 与 **macOS (Apple Silicon)** 的开源桌面网络守护与多账号隔离客户端，支持守护 Claude Desktop、Claude Code CLI、ChatGPT / Codex 桌面端、Codex CLI 与 Antigravity IDE。

本开源版本**无任何账号登录与住宅 IP 购买限制**，所有守护、账号仓、清理室与本地用量统计均在本地直接运行。

## 核心能力

- **出口 IP / 地区白名单门禁**：在启动受管 AI 客户端前自动核验代理链路、出口 IP、地区/ASN 与 DNS/STUN 防漏状态。
- **多账号隔离仓（账号仓）**：为不同 Claude / Codex / Antigravity 账号提供独立目录、独立代理绑定与有序切换流程，避免串号或串 IP。双号切换说明见 [Claude 账号仓指南](docs/windows-claude-accounts.md)。
- **熔断与进程防护**：出口异常时自动锁定启动并按策略处置；Windows 安装版内置 `NovaGuardService` 守护服务、WFP 网络过滤与 WAL 防火墙回滚。
- **清理室与环境体检**：检查代理环境变量、Electron 缓存与异常痕迹，支持备份与诊断包脱敏导出。
- **本地 AI 用量监控**：直接读取本机 Claude / Codex / Antigravity 用量与重置窗口，不依赖任何中转服务器。
- **审计与通知**：完整事件审计、脱敏诊断包导出、系统通知与可选飞书 Webhook 告警。

## 安装使用

前往 [GitHub Releases](https://github.com/tetiplaybill-gif/nova-guard/releases) 下载对应平台安装包：

- **macOS (Apple Silicon)**：打开 `NOVA-Guard-v5.0.3-macOS-arm64.dmg`，将 `NOVA Guard.app` 拖入「应用程序」文件夹。
- **Windows 10/11 x64**：运行 `NOVA-Guard-v5.0.3-setup.exe`（需要管理员权限以注册 `NovaGuardService` 守护服务），或解压 `NOVA-Guard-v5.0.3-portable.zip`。

安装后，先在「白名单与目标」勾选需要守护的 AI 客户端并配置允许的出口 IP/地区，再点击一次巡检即可使用。

## 从源码构建

### Windows 10/11 x64

需要 Visual Studio C++ 构建工具、Windows SDK、Inno Setup 6 和支持 Rust 2024 的工具链：

```powershell
./make-release.ps1
```

### macOS (Apple Silicon)

需要 Xcode Command Line Tools 和支持 Rust 2024 的工具链：

```bash
bash scripts/package-macos-preview.sh --native
open 'target/macos/NOVA Guard.app'
```

## 文档与开源声明

- [English README](README.md)
- [各平台能力与构建说明](NOVA.md)
- [Claude 双账号 / 多账号切换说明](docs/windows-claude-accounts.md)
- [安全政策](SECURITY.md)
- [开源许可与上游声明](NOTICE)（基于 MIT / Apache-2.0，保留 ClaudeGuard 与 CodexBar 上游声明）
