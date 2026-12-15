# Portiva

Portiva 是桌面网络工具，集成 SSH、SFTP、SSH 代理、本地终端、串口终端、局域网扫描、DHCPv4 和 HTTP 请求。本仓库提供安装包、更新清单和发布说明。

## 下载

Windows x64 用户可下载 [Portiva v2.0.14](https://github.com/gshu55/Portiva/releases/tag/v2.0.14)，已安装 2.x 的用户也可在「设置 → 关于 → 软件更新」中检查更新。Linux 和 macOS 用户请继续使用 [v2.0.12](https://github.com/gshu55/Portiva/releases/tag/v2.0.12)。

| 平台 | 版本 | 下载 |
| --- | --- | --- |
| Windows x64 | v2.0.14 | [EXE 安装版](https://github.com/gshu55/Portiva/releases/download/v2.0.14/Portiva_2.0.14_windows_x64-setup.exe) · [ZIP 便携版](https://github.com/gshu55/Portiva/releases/download/v2.0.14/Portiva_2.0.14_windows_x64.zip) |
| Linux AMD64 / ARM64 | v2.0.12 | [DEB 和 TAR.GZ](https://github.com/gshu55/Portiva/releases/tag/v2.0.12) |
| macOS Apple Silicon | v2.0.12 | [DMG 和 APP.TAR.GZ](https://github.com/gshu55/Portiva/releases/tag/v2.0.12) |

校验值见发行附件中的 `SHA256SUMS.txt`；v2.0.2 补发的 Windows 安装版另见 `SHA256SUMS-windows-installer.txt`。Windows 2.x 旧客户端通过本仓库的 `update-v2.json` 升级至 v2.0.14，之后从 `update.clm.show` 检查对应安装版或便携版的更新。`latest.json` 保留 1.x 的更新信息。

Linux 官方构建以 Ubuntu 24.04 / glibc 2.39 为基线；macOS 最低为 13。macOS 应用使用 ad-hoc 签名，尚未经过 Apple 公证。

## 版本与源码

Portiva 2.x 的源码不在此仓库发布，第三方组件保留各自的许可证。Portiva 1.x 的源码和原有许可证保留在对应的 `v1.*` 历史标签中。

## 2.0.14 更新（Windows x64）

点击已保存主机右侧的双向箭头，即可使用本地转发、反向代理和 SOCKS5。代理规则可以单独保存和启停。Windows 的更新入口保持在「设置 → 关于 → 软件更新」。

[完整发布说明](docs/releases/v2.0.14.md)

## 2.0.13 更新（Windows x64）

应用名称统一为 Portiva，工作台新增深浅两套玻璃主题。深色界面采用黑灰配色，终端深色预设也换成了黑灰底色。已保存的主机每行都可直接点击垃圾桶图标，核对连接地址后确认删除。启动页的快捷键直接显示在背景图上，支持点击操作。搜索和复制的菜单文字也更简洁。

[完整发布说明](docs/releases/v2.0.13.md)

## 2.0.12 更新

Windows 上的 DHCPv4 服务只监听所选网卡的 IPv4 地址。其他服务仅在另一网卡地址使用 UDP 67 时，两者可以同时运行。启动失败提示会列出网卡、地址和端口。

[完整发布说明](docs/releases/v2.0.12.md)

## 2.0.11 更新

工作台新增 HTTP 请求、串口终端和局域网扫描。HTTP 支持图片响应预览、原位重命名和跨项目拖动。串口默认六条发送输入在最小窗口中即可同时显示，扫描结果按六列对齐。工作台和工具页保持宽屏布局。

[完整发布说明](docs/releases/v2.0.11.md)

## 2.0.10 更新

新增独立的 DHCPv4 服务标签，可选网卡和 IPv4 地址、配置地址池、网关、DNS 和租期，并查看活动租约。工作台和设置页的侧栏条目更高，开启全局背景图后设置面板随主题使用半透明底色。

[完整发布说明](docs/releases/v2.0.10.md)

## 2.0.9 更新

Linux 版内置中文回退字体，精简系统在 X11 或 Wayland 下也能显示中文菜单、主机名和终端文字。设置页和工作台统一了侧栏样式，Windows 窗口按钮加宽，macOS 使用原生红黄绿按钮。

[完整发布说明](docs/releases/v2.0.9.md)

## 2.0.8 更新

工作台可按主机、会话或工具搜索，宽窄窗口均可使用。按钮和输入框采用统一高度。SSH 和 SFTP 延长了连接等待时间，同一地址更换设备时可核对新旧指纹，密码失效时可在原会话重新认证。

[完整发布说明](docs/releases/v2.0.8.md)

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
