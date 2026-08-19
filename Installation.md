# 安装与更新

## 下载

请从 [Cylheim 官网](https://cylheim.horiztar.com/) 下载最新版。官网会按当前设备标出建议的系统与架构；也可在 [GitHub Releases](https://github.com/Horiztar/Cylheim-Desktop/releases) 下载历史版本。

| 系统 | 支持的架构 | 发行形式 |
| --- | --- | --- |
| Windows 10 及更高版本 | x64、arm64 | 安装程序 |
| macOS | Intel x64、Apple Silicon arm64 | DMG |
| Linux | x64、arm64 | AppImage |

新版 Cylheim 不需要 .NET Desktop Runtime。

## Windows

运行下载的 `setup.exe`，按安装向导选择位置。安装后可将 `.cyl` 项目文件与 Cylheim 关联；若关联失效，可在「设置 → 文件」中使用「修复文件关联」。

## macOS

打开 DMG，将 `Cylheim.app` 移入「应用程序」。当前 macOS 构建未进行代码签名；若系统提示应用「已损坏」或无法打开，请在终端执行：

```bash
xattr -dr com.apple.quarantine "/Applications/Cylheim.app"
```

如安装在其他位置，请换成实际路径。请仅对从 Cylheim 官网或本项目 GitHub Releases 下载的应用执行此命令。

## Linux

为 AppImage 赋予执行权限后运行：

```bash
chmod +x Cylheim-*-linux-*.AppImage
./Cylheim-*-linux-*.AppImage
```

## 更新

Cylheim 会提示新版本。Windows 与 Linux 可按程序内提示完成更新；macOS 由于当前未签名，请前往官网手动下载新版。更新说明统一发布在 [GitHub Releases](https://github.com/Horiztar/Cylheim-Desktop/releases)。
