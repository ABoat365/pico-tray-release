# PicoTray

**[简体中文](#简体中文) · [English](#english)**

[![release](https://img.shields.io/github/v/release/ABoat365/pico-tray-release?display_name=tag&style=flat-square)](https://github.com/ABoat365/pico-tray-release/releases/latest) [![GitHub downloads](https://img.shields.io/github/downloads/ABoat365/pico-tray-release/total?label=GitHub%20downloads&style=flat-square)](https://github.com/ABoat365/pico-tray-release/releases) [![latest release](https://img.shields.io/github/downloads/ABoat365/pico-tray-release/latest/total?label=latest%20release&style=flat-square)](https://github.com/ABoat365/pico-tray-release/releases/latest)  
[![platform](https://img.shields.io/badge/platform-Windows%2010%201809%2B%20%7C%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)](https://github.com/ABoat365/pico-tray-release/releases/latest) [![license](https://img.shields.io/badge/license-proprietary-lightgrey?style=flat-square)](LICENSE)

Windows 任务栏上的网速 / CPU / 内存监视器，外加屏幕亮度调节、「端口 → 进程」速查和「磁盘禁用 / 启用」开关。
A tiny Windows taskbar monitor for network speed, CPU and memory — plus brightness control, a port-to-process lookup and a one-click disk disable / enable switch.

> 本仓库**只放安装包和 `version.json`**，源码不公开。
> This repository holds **only installers and `version.json`**; the source code is not public.

> 日本語 UI に対応しています。詳しくは [English](#english) をご覧ください。  
> 한국어 UI를 지원합니다. 자세한 내용은 [English](#english)에서 확인하세요.

---

## 简体中文

### 这是什么

在任务栏通知区左侧显示四个数字，占一块 170~190 像素宽的位置：

```
↑: 1.2 KB/s   CPU: 12 %
↓: 3.4 MB/s   内存: 45 %
```

- **两行显示**：每列上下两项，横向占位只有单行时的一半；可切回单行
- **只统计一块网卡**：自动选（已连接网卡里流量最大的那块），也可手动指定
- **屏幕亮度**：每块显示器一条滑杆，拖动即时生效；**笔记本内置屏也支持**
- **端口 → 进程**：列出监听中的 TCP / UDP 端口及对应进程，可直接结束进程
- **磁盘禁用 / 启用**：平时不用的机械盘一键禁用 —— 盘立刻停转，并从资源管理器、磁盘管理和
  任务管理器里彻底消失，不再被后台程序唤醒；要用时一键启用，自己起转、盘符和分区都回来
  （切换盘的状态要管理员权限，每次弹一次 UAC；卸载本程序时会自动把禁用过的盘放回）
- **左键完全可配**：打开亮度 / 端口→进程 / 磁盘禁用启用 / 任务管理器 / 指定的任意程序 / 什么都不做，
  触发方式可选单击或双击（读数贴着托盘、旁边就是别的图标时，双击能少误开）
- **可隐藏托盘图标**：设置里勾上后通知区不再有图标；任务栏读数左键照样开面板、右键照样弹菜单
- **字体、字号、颜色都能改**：字体从系统已装字体里挑，字号 6~16 磅，文字颜色可跟随任务栏或自己指定
- **24 种语言**：简中 / 繁中 / English / 日本語 / 한국어 / Deutsch / Français / Español / Português / Русский /
  Italiano / हिन्दी / Bahasa Indonesia / Bahasa Melayu / Polski / Nederlands / Türkçe / বাংলা / ไทย /
  Čeština / Magyar / Svenska / Українська / Tiếng Việt；读数里的 `内存` 默认在非中日韩语言下写成 `RAM`，
  设置里可以改回本地文字的写法
- 只有文字、没有背景块；深浅色自动切黑字 / 白字；支持副屏和竖向任务栏

| | |
|---|---|
| 系统 | Windows 10 1809+ / Windows 11，64 位 |
| 体积 | exe 346 KB，安装包 2.1 MB，便携版 zip 137 KB |
| 占用 | 私有提交 7.7 MB（任务管理器「内存」列显示 5.1 MB），空闲 CPU 约 0.1% |
| 依赖 | 无（不依赖 VC 运行时 / MFC / .NET） |
| 许可 | 闭源专有，免费使用，见 [LICENSE](LICENSE) |

### 下载与安装

- Gitee：<https://gitee.com/muhe/pico-tray-release/releases>
- GitHub：<https://github.com/ABoat365/pico-tray-release/releases>
- 问题反馈：<https://github.com/ABoat365/pico-tray-release/issues>

下载 `PicoTray-<版本>-setup.exe` 双击安装。默认装到 `%LocalAppData%\Programs\PicoTray`，
**不需要管理员密码**；要给整台机器安装用 `setup.exe /ALLUSERS`。

**不想安装？** 同一个 Release 里还有一个 `PicoTray-<版本>-portable.zip`（137 KB，解压即用）：

- 解压后双击 `pico-tray.exe` 就能跑，不往那个目录写任何文件，删掉目录就等于卸载
- 设置同样存在 `HKCU\Software\pico-tray`，所以**别和安装版同时跑**（两边会互相覆盖）
- 程序里的「检查更新」下载的是安装包，点了等于转成安装版；想一直用便携版，就去 Releases 页
  手动下新的 zip（zip 里的 `README.txt` 也写了这条）

两个包差这么多，是因为安装包 2.1 MB 里约 2 MB 是 Inno Setup 的安装/卸载引擎（装完
`unins000.exe` 还要占 4.4 MB），程序本体其实只有 346 KB —— 便携版只装本体。

**也可以用 scoop 装**（装的就是上面那个便携版，设置同样写注册表）：

```powershell
scoop bucket add pico-tray https://github.com/ABoat365/scoop-pico-tray
scoop install pico-tray
```

装完在开始菜单和 PATH 里都有 `pico-tray`，升级用 `scoop update pico-tray`，卸载用
`scoop uninstall`。不需要管理员权限；和安装版**别同时跑**。

程序内置更新：右键菜单「检查更新」，或启动 15 秒后自动查一次。更新源可在设置里选
（自动 / Gitee / GitHub）。

> 没有购买代码签名证书，第一次运行 Windows SmartScreen 会拦一下 —— 点「更多信息」→「仍要运行」即可。
> 程序自己下载的更新不带"下载标记"，不会触发这个提示。

### 关于 version.json

程序检查更新读的就是仓库根目录这个文件（GitHub 优先，8 秒不通换 Gitee）：

```json
{
  "version": "1.0.0",
  "url": "https://github.com/…|https://gitee.com/…",
  "sha256": "…64 位小写 hex…",
  "size": 2107675,
  "notes": "简短更新说明"
}
```

`url` 可以放多条镜像（`|` 分隔）；`sha256` 是安装包哈希，下载完会核对，不一致就删掉并提示失败。
文件由源码仓库的 `tools/release.py` 生成，不手写。

---

## English

### What it is

Four numbers sitting to the left of the notification area, about 170–190 px wide:

```
↑: 1.2 KB/s   CPU: 12 %
↓: 3.4 MB/s   Mem: 45 %
```

- **Two-row layout** by default — half the width of a single row, switchable in settings
- **Single adapter** only: auto-picks the busiest connected one, or pin a specific adapter
- **Brightness**: one slider per monitor, applied live — **works on laptop internal panels too**
- **Port → process**: lists listening TCP / UDP ports with their owning process, can kill it
- **Disable / enable a disk**: put an idle mechanical drive to sleep with one click — it spins down
  right away and disappears from Explorer, Disk Management and Task Manager, so nothing wakes it up
  again; enabling spins it back up and restores its drive letters and partitions (each toggle asks
  for administrator rights once; uninstalling the app turns any disk it disabled back on)
- **Fully configurable left click**: brightness / port → process / disk panel / Task Manager /
  any program you pick / nothing at all, triggered by a single or a double click
- **Optional tray icon**: hide the notification-area icon in Settings; the taskbar readout still
  opens your panel on left click and the menu on right click
- **Font, size and color are yours**: pick any installed font, 6–16 pt, and either let the text color
  follow the taskbar or choose your own
- **24 UI languages**: Chinese (Simplified / Traditional), English, Japanese, Korean, German, French,
  Spanish, Portuguese, Russian, Italian, Hindi, Indonesian, Malay, Polish, Dutch, Turkish, Bengali,
  Thai, Czech, Hungarian, Swedish, Ukrainian, Vietnamese. Outside CJK locales the readout shows
  `RAM` instead of a translated word — switchable in Settings
- Text only (no background block), auto black/white text, secondary monitors and vertical taskbars supported

| | |
|---|---|
| OS | Windows 10 1809+ / Windows 11, x64 |
| Size | 346 KB exe, 2.1 MB installer, 137 KB portable zip |
| Footprint | 7.7 MB private commit (5.1 MB in Task Manager), ~0.1% idle CPU |
| Dependencies | none (no VC runtime / MFC / .NET) |
| License | proprietary, free to use — see [LICENSE](LICENSE) |

### Download & install

- Gitee: <https://gitee.com/muhe/pico-tray-release/releases>
- GitHub: <https://github.com/ABoat365/pico-tray-release/releases>
- Issues: <https://github.com/ABoat365/pico-tray-release/issues>

Download `PicoTray-<version>-setup.exe` and run it. Installs per-user to
`%LocalAppData%\Programs\PicoTray` — **no admin password needed**. Use `setup.exe /ALLUSERS`
to install for every user on the machine.

**Don't want to install?** The same release also ships `PicoTray-<version>-portable.zip` (137 KB):

- Unzip it and run `pico-tray.exe`. Nothing is written next to the exe; deleting the folder is the
  whole uninstall
- Settings still live in `HKCU\Software\pico-tray`, so do not run the portable and installed builds
  at the same time — they share the same configuration
- "Check for updates" inside the app downloads the installer, so using it turns the portable copy
  into an installed one. To stay portable, grab the new zip from the Releases page by hand (the
  `README.txt` inside the zip says the same)

The size gap is the installer engine: of the 2.1 MB setup, about 2 MB is Inno Setup's install /
uninstall engine (and `unins000.exe` takes another 4.4 MB once installed). The program itself is
346 KB — which is all the portable zip contains.

**Or install it with scoop** (it pulls the same portable build; settings still go to the registry):

```powershell
scoop bucket add pico-tray https://github.com/ABoat365/scoop-pico-tray
scoop install pico-tray
```

That gives you a `pico-tray` command on PATH and a Start Menu entry; `scoop update pico-tray`
upgrades, `scoop uninstall` removes. No admin rights involved — and don't run it alongside the
installed build.

Built-in updater: "Check for updates" in the tray menu, or automatically 15 seconds after
startup. The update source (Auto / Gitee / GitHub) is selectable in Settings.

> The binaries are not code-signed, so SmartScreen will warn you the first time you run the
> installer from a browser — click **More info → Run anyway**. Updates downloaded by the app
> itself carry no mark-of-the-web and do not trigger that prompt.

### version.json

The updater reads this file from the repository root (GitHub first, Gitee as fallback after 8 s):

```json
{
  "version": "1.0.0",
  "url": "https://github.com/…|https://gitee.com/…",
  "sha256": "…64 lowercase hex chars…",
  "size": 2107675,
  "notes": "short release note"
}
```

`url` may contain several mirrors separated by `|`. `sha256` is verified after download; a
mismatch deletes the file and reports a failure. The file is generated by `tools/release.py`
in the (private) source repository — it is never written by hand.
