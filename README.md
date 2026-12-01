# Portiva

Portiva 2 是 SSH / SFTP 桌面客户端，源码不公开。本仓库用于安装包、更新清单和发布说明。

## 下载

请从 [最新正式版](https://github.com/gshu55/Portiva/releases/latest) 下载安装包。

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | EXE 安装版，或 ZIP 便携版 |
| Linux AMD64 / ARM64 | DEB 或 TAR.GZ |
| macOS Apple Silicon | DMG 或 APP.TAR.GZ |

校验值见发行附件中的 `SHA256SUMS.txt`；v2.0.2 补发的 Windows 安装版另见 `SHA256SUMS-windows-installer.txt`。2.x 的应用内更新继续使用本仓库的 `update-v2.json`；旧版 `latest.json` 保留 1.x 的更新信息。

Linux 官方构建以 Ubuntu 24.04 / glibc 2.39 为基线；macOS 最低为 13。macOS 应用使用 ad-hoc 签名，尚未经过 Apple 公证。

## 版本与源码

Portiva 2 的源码不在此仓库发布，第三方组件保留各自的许可证。Portiva 1.x 的源码和原有许可证保留在对应的 `v1.*` 历史标签中。

## 2.0.7 更新

SFTP 支持从系统文件管理器或本地面板拖入文件和目录，并发上传或下载。右键远端条目可在原行重命名、查看权限、复制路径、下载或删除。再次启动 Portiva 会显示已有主窗口，保留当前会话和传输任务。

[完整发布说明](docs/releases/v2.0.7.md)

## 2.0.6 更新

SSH 断线后按 R 重新连接，按 Enter 关闭当前分屏或会话标签。本地和 SSH 终端现在可保留最多 20 万个屏幕行，改善了浏览长日志和选中超长折行文本时的滚动。

[完整发布说明](docs/releases/v2.0.6.md)

## 2.0.5 更新

修复终端中文、反向拖选和程序重绘后的复制。主机概览可关闭，首页显示当前快捷键，支持快速搜索主机和会话。SSH 在原标签重连时保留分屏、历史和文件目录。

[完整发布说明](docs/releases/v2.0.5.md)

## 2.0.4 更新

修复 Claude Code、Codex 等终端程序中的中文输入法候选栏定位，改善长拼音和中英文混排，并加快大目录读取与终端刷新。

[完整发布说明](docs/releases/v2.0.4.md)

## 2.0.3 更新

自动导入当前用户原版中的 SSH / SFTP 连接，并支持连接、编辑和删除；新增终端与整个界面同步缩放及可修改的快捷键，字号自动限制输入范围；统一应用图标并补充操作图标。默认启动导入旧版连接，保留原版文件和凭据。
