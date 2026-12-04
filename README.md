# NetworkSwitch

One-click switching between network profiles (gateway + DNS presets) and a system proxy, from the macOS menu bar or the Windows system tray. Both editions read the same profile config file (`~/.network-switch.conf`), show the measured connection state, live traffic speeds and per-process connections, and update themselves from this repository's releases.

从 macOS 菜单栏或 Windows 系统托盘一键切换网络配置（网关 + DNS 预设）与系统代理。两端共用同一份配置文件（`~/.network-switch.conf`），显示实测连接状态、实时网速与逐进程连接，并从本仓库的 Release 自行更新。

## Screenshots / 截图

![NetworkSwitch on macOS](docs/images/networkswitch-macos.png)

![NetworkSwitch on Windows](docs/images/networkswitch-windows.png)

The macOS menu-bar menu and Settings window, and the Windows tray menu — same profiles, same layout on both ends.

macOS 菜单栏菜单与设置窗口、Windows 托盘菜单——两端同一套配置、同样的布局。

## Editions / 版本

- `macOS/` — Swift menu-bar app (Xcode project, `build.sh` builds an ad-hoc signed Release app; releases ship a `.pkg` installer)
- `Windows/` — single-file C# tray app (`NetworkSwitch.cs`, built by `build.cmd` with the in-box .NET Framework compiler; releases ship `NetworkSwitch.exe`)

Both editions share one version number. Every release carries both platforms' assets; each app downloads only its own.

两端共用一个版本号。每个 Release 同时带两个平台的资产，各端只下载自己那份。

## History / 沿革

Versions before 2.0.0 were published from the per-platform repositories `NetworkSwitch-for-Mac` and `windows-network-switch` (now archived). The two editions were merged into this single repository at v2.0.0.

2.0.0 之前的版本发布在按平台分开的仓库 `NetworkSwitch-for-Mac` 与 `windows-network-switch`（已归档）。自 v2.0.0 起两端合并到本仓库。

Idea: Otakun · Coding: Dash
