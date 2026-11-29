# Portiva

Portiva 2 是 SSH / SFTP 桌面客户端，源码不公开。本仓库用于安装包、更新清单和发布说明。

## 下载

请从 [最新正式版](https://github.com/gshu55/Portiva/releases/latest) 下载安装包。

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | ZIP，解压后运行 `portiva2.exe` |
| Linux AMD64 / ARM64 | DEB 或 TAR.GZ |
| macOS Apple Silicon | DMG 或 APP.TAR.GZ |

每个版本均提供 `SHA256SUMS.txt`。2.x 的应用内更新继续使用本仓库的 `update-v2.json`；旧版 `latest.json` 保留 1.x 的更新信息。

Linux 官方构建以 Ubuntu 24.04 / glibc 2.39 为基线；macOS 最低为 13。macOS 应用使用 ad-hoc 签名，尚未经过 Apple 公证。

## 版本与源码

Portiva 2 的源码不在此仓库发布，第三方组件保留各自的许可证。Portiva 1.x 的源码和原有许可证保留在对应的 `v1.*` 历史标签中。
