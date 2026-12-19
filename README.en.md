[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Update System</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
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
