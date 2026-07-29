# CodexGF Live Releases

CodexGF Live 的官方公开下载仓库。

本仓库只用于发布经过构建和校验的 macOS、Windows 安装包，以及对应的
SHA-256 校验文件，不包含 CodexGF Live 的产品源代码。

## 下载

请前往 [Releases](https://github.com/zhulin025/CodexGF-Live-Releases/releases)
下载最新版本。

### macOS

下载：

- `Codex.QQ.Skin.app.zip`
- `Codex.QQ.Skin.app.zip.sha256`

当前安装包同时支持 Apple Silicon 和 Intel Mac。首次打开时，macOS
可能显示来自未识别开发者的安全提示。

### Windows

下载：

- `ChatGPT.QQ.Skin.Setup.3.0.0.exe`
- `ChatGPT.QQ.Skin.Setup.3.0.0.exe.sha256`

当前 Windows 安装包适用于 Windows 10/11 x64。

### 可选主题

macOS 与 Windows 安装包不再内置大黄蜂和钢铁侠的大体积资源。用户可以在
皮肤库或 Windows 安装器中按需下载，应用会校验固定 SHA-256 后导入本地皮肤库：

- `bumblebee.codexskin`
- `ironman-arc-reactor.codexskin`

## 安全校验

下载后建议使用同一 Release 中的 `.sha256` 文件校验安装包完整性。

macOS：

```bash
shasum -a 256 -c Codex.QQ.Skin.app.zip.sha256
```

Windows PowerShell：

```powershell
Get-FileHash '.\ChatGPT.QQ.Skin.Setup.3.0.0.exe' -Algorithm SHA256
```

## 说明

- CodexGF Live 是非官方第三方界面增强工具，不隶属于 OpenAI。
- 使用前需要用户自行安装并正常使用官方 Codex/ChatGPT 桌面端。
- GitHub 在每个 Release 下自动生成的 `Source code (zip)` 和
  `Source code (tar.gz)` 只包含本下载仓库的说明文档，不是产品源码。
- 开源 Community 版本仍保留在
  [Codex-QQ-Skin](https://github.com/zhulin025/Codex-QQ-Skin)。
