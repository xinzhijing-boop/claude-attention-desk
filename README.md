# Claude Attention Desk

一个基于 Electron 的桌面桌宠，用来接收 Claude Code 的本地 Hook 提醒，并用偏橙色的视觉风格和 Codex 版区分开来。

这个仓库由 `codex-attention-desk` 衍生而来，默认定位是 Claude Code 伴随桌宠：

- 默认进入 `hook` 模式，不会自动扫描本机 Codex session
- 默认监听 `http://127.0.0.1:4581`
- 默认主题改成暖橙色系，便于和 Codex 版同时放在屏幕上
- 默认启动位置向左错开一格，尽量避免和 Codex 版重叠

## 功能

- 本地 Hook
  - `POST /api/attention`
  - `POST /api/attention/clear`
  - `POST /api/open`
- Claude Code 风格提醒
  - 默认提醒标题为 `Claude Code needs your attention`
  - 可选自动执行打开命令来“弹出” Claude Code
- 可与 Codex 版共存
  - 不同产品名
  - 不同默认端口
  - 不同默认颜色
  - 不同默认落点
- 兼容模式
  - 仍可切换到 `auto` / `managed` / `external`
  - 这些模式主要用于兼容 Codex app-server 或本地 Codex session 观察

## 快速开始

```bash
npm install
npm run electron
```

PowerShell:

```powershell
npm.cmd install
npm.cmd run electron
```

## Hook 用法

默认地址：

```text
http://127.0.0.1:4581
```

PowerShell 快捷脚本：

```powershell
.\scripts\hook-attention.ps1 -Title "Claude Code needs input" -Detail "Review the latest question" -Open
```

直接调用 HTTP：

```powershell
Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:4581/api/attention `
  -ContentType "application/json" `
  -Body '{"title":"Claude Code needs input","detail":"Review the latest question","open":true}'
```

清除提醒：

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:4581/api/attention/clear
```

只执行打开命令：

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:4581/api/open
```

## 环境变量

```bash
CLAUDE_ATTENTION_PORT=4581
CLAUDE_ATTENTION_OPEN_COMMAND=powershell -NoExit -Command "Set-Location -LiteralPath 'C:\path\to\repo'; claude"
```

如果不设置打开命令，Windows 下默认会弹出一个 PowerShell 窗口并在目标目录里运行 `claude`。

## 托盘

托盘中可配置：

- 显示或隐藏桌宠
- 状态气泡开关
- 气泡详细程度
- 气泡距离
- 大小 `S / M / L`
- 主题颜色
- 连接模式
- 自动弹出 Claude Code
- 打开命令
- 手动测试和清除提醒

## 质量检查

```bash
npm run typecheck
npm run build:electron
```

## 打包

```bash
npm run dist:dir
npm run dist:mac
npm run dist:win
```

GitHub Actions 工作流位于 `.github/workflows/build-desktop.yml`，会生成 `claude-attention-desk-*` 命名的构建产物。

## LICENSE

本项目源码采用 [MIT License](LICENSE) 发布。
