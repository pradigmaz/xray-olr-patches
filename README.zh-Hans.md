<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> <strong>中文</strong> <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski</a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — 更新系统</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%E6%9C%80%E6%96%B0%E8%A1%A5%E4%B8%81&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-%E7%A4%BE%E5%8C%BA-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%E6%A8%A1%E7%BB%84%E4%B8%BB%E9%A2%98-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  <strong>Oblivion Lost Remake 3.x</strong> 模组补丁、热修复与组件的官方分发仓库。
</p>

---

## 安装更新

### 通过启动器（推荐）
1. 如果尚未安装启动器，请下载最新版本并直接放入**游戏根目录**（与 `fsgame.ltx` 和 `binaries/` 文件夹同级）：
   * **Windows 10/11**：[OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7（DirectX 9，仅俄语）**：[OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**：[OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * 所有版本：[Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. 从游戏根目录运行 `OLR_Launcher.exe`（Linux 下运行 `OLR_Launcher.AppImage`）。
3. 点击检查更新并确认安装。

> [!NOTE]
> **Linux 兼容性**：已在 **Fedora** 和 **Linux Mint**（Ubuntu 系列）上测试。**SteamOS / Steam Deck** 提供实验性支持（自动检测 Steam Proton + Steam Linux Runtime Sniper），尚未在真机上测试。
> **运行提示**：请赋予可执行权限（`chmod +x OLR_Launcher.AppImage`）；若较新的 Ubuntu/Mint 缺少 FUSE2，请安装 `libfuse2t64` 或使用 `--appimage-extract-and-run` 参数启动。

### 手动安装
1. 从 [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) 页面下载最新的 OLR_3.x.x.x_Hotfix.7z 压缩包。
2. 将内容解压到游戏根目录并替换现有文件。

> [!NOTE]
> 手动解压时，无法通过启动器自动回滚补丁。

---

## OLR_Launcher.exe 功能

* **事务性安装** — 在应用补丁前使用 SHA-256 校验文件完整性。
* **补丁回滚** — 一键恢复到上一个可正常运行的游戏状态。
* **紧急恢复** — 在网络中断、崩溃或杀毒软件拦截后恢复文件。
* **自动更新** — 独立更新启动器本身，无需重新下载游戏。
* **启动设置** — 选择渲染器、启动参数并快速收集诊断信息。

---

## 错误报告

如果遇到崩溃或错误，请在任一官方渠道提交反馈：
* **Discord**：[加入服务器](https://discord.gg/HsgncjhMwU)
* **AP-PRO 论坛**：[Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### 报告应附带的内容

| 材料 | 查找位置 | 何时需要 |
| :--- | :--- | :--- |
| **游戏日志** | _appdata_\logs\xray_*.log（或 ...\x64\xray_*.log） | 始终需要 |
| **崩溃转储** | _appdata_\logs\*.mdmp | 崩溃至桌面时 |
| **存档文件** | _appdata_\savedgames\ 中的 .sav + .dds 文件对 | 任务、逻辑或卡死问题时 |
| **问题描述** | 崩溃前的操作以及所在位置 | 始终需要 |

> [!IMPORTANT]
> 没有日志、转储文件或复现步骤说明的报告将不予受理。
