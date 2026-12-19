[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — 更新系统</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  <strong>Oblivion Lost Remake</strong> 模组补丁与组件的官方分发仓库。
</p>

---

## 安装更新

### 通过启动器（推荐）
1. 从游戏根目录运行 OLR_Launcher.exe。
2. 点击检查更新并确认安装。

### 手动安装
1. 从 [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) 页面下载最新的 olr_hotfix_cumulative.7z 压缩包。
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
* **Discord**：[加入服务器](https://discord.gg/4k4xDZcte)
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
