<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> <strong>English</strong></a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Update System</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=Latest%20patch&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-Community-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-Mod%20thread-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Official repository for delivering patches and components of the <strong>Oblivion Lost Remake</strong> modification.
</p>

---

## Installing Updates

### Via the Launcher (Recommended)
1. Run OLR_Launcher.exe from the root game folder.
2. Click Check for Updates and confirm the installation.

### Manually
1. Download the latest olr_hotfix_cumulative.7z archive from the [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) page.
2. Extract the contents into the root game folder, replacing existing files.

> [!NOTE]
> When unpacking manually, automatic patch rollback via the launcher is unavailable.

---

## OLR_Launcher.exe Features

* **Transactional Installation** — verifies file integrity using SHA-256 before applying a patch.
* **Patch Rollback** — reverts to the previous working game state in one click.
* **Emergency Recovery** — restores files after a network drop, crash, or antivirus block.
* **Auto-Update** — updates the launcher itself independently without re-downloading the game.
* **Launch Settings** — choose the renderer, launch parameters, and quickly collect diagnostics.

---

## Bug Reports

If you encounter a crash or bug, post in any of the official channels:
* **Discord**: [Join the server](https://discord.gg/4k4xDZcte)
* **AP-PRO Forum**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### What to Attach to Your Report

| Material | Where to Find | When Needed |
| :--- | :--- | :--- |
| **Game Log** | _appdata_\logs\xray_*.log (or ...\x64\xray_*.log) | Always |
| **Crash Dump** | _appdata_\logs\*.mdmp | On crash to desktop |
| **Savegame** | .sav + .dds pair from _appdata_\savedgames\ | For quest, logic, or stuck bugs |
| **Description** | What you were doing before the crash, on which location | Always |

> [!IMPORTANT]
> Reports without logs, dumps, or a description of reproduction steps will not be reviewed.
