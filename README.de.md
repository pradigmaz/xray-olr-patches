<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> <strong>Deutsch</strong></a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski</a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Updatesystem</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=Aktueller%20Patch&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-Community-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-Mod--Thread-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Offizielles Repository für die Auslieferung von Patches, Hotfixes und Komponenten der Modifikation <strong>Oblivion Lost Remake 3.x</strong>.
</p>

---

## Updates installieren

### Über den Launcher (empfohlen)
1. Falls der Launcher noch fehlt, laden Sie die aktuelle Version herunter und legen Sie sie direkt in das **Hauptverzeichnis des Spiels** (neben `fsgame.ltx` und den Ordner `binaries/`):
   * **Windows 10/11**: [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, nur RU)**: [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**: [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Alle Launcher- und Patch-Releases: [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Starten Sie `OLR_Launcher.exe` (oder `OLR_Launcher.AppImage` unter Linux) aus dem Hauptverzeichnis des Spiels.
3. Klicken Sie auf Nach Updates suchen und bestätigen Sie die Installation.

> [!NOTE]
> **Linux-Kompatibilität**: getestet auf **Fedora** und **Linux Mint** (Ubuntu-Familie). **SteamOS / Steam Deck** hat experimentelle Unterstützung (automatische Erkennung von Steam Proton + Steam Linux Runtime Sniper), auf echter Hardware noch nicht getestet.
> **Hinweis zum Start**: ausführbar machen (`chmod +x OLR_Launcher.AppImage`); falls FUSE2 unter neueren Ubuntu/Mint-Versionen fehlt, installieren Sie `libfuse2t64` oder starten Sie mit `--appimage-extract-and-run`.

### Manuell
1. Laden Sie das aktuelle Archiv OLR_3.x.x.x_Hotfix.7z von der Seite [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) herunter.
2. Entpacken Sie den Inhalt in das Hauptverzeichnis des Spiels und überschreiben Sie vorhandene Dateien.

> [!NOTE]
> Beim manuellen Entpacken ist das automatische Zurücksetzen von Patches über den Launcher nicht verfügbar.

---

## Funktionen von OLR_Launcher.exe

* **Transaktionale Installation** — Überprüfung der Dateiintegrität per SHA-256 vor dem Anwenden eines Patches.
* **Patch-Rollback** — Rückkehr zum vorherigen funktionierenden Spielzustand mit einem Klick.
* **Notfallwiederherstellung** — Wiederherstellung von Dateien nach Netzwerkabbruch, Absturz oder Antivirus-Blockierung.
* **Auto-Update** — Unabhängige Aktualisierung des Launchers ohne erneutes Herunterladen des Spiels.
* **Starteinstellungen** — Auswahl von Renderer, Startparametern und schneller Diagnoseerfassung.

---

## Fehlerberichte

Wenn Sie auf einen Absturz oder Fehler stoßen, melden Sie sich in einem der offiziellen Kanäle:
* **Discord**: [Server beitreten](https://discord.gg/HsgncjhMwU)
* **AP-PRO-Forum**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Was dem Bericht beigefügt werden sollte

| Material | Fundort | Wann erforderlich |
| :--- | :--- | :--- |
| **Spiel-Log** | _appdata_\logs\xray_*.log (oder ...\x64\xray_*.log) | Immer |
| **Absturz-Dump** | _appdata_\logs\*.mdmp | Bei Absturz auf den Desktop |
| **Spielstand** | .sav + .dds Paar aus _appdata_\savedgames\ | Bei Quest-, Logik- oder Hänger-Fehlern |
| **Beschreibung** | Was Sie vor dem Absturz getan haben, auf welcher Karte | Immer |

> [!IMPORTANT]
> Berichte ohne Logs, Dumps oder Beschreibung der Reproduktionsschritte werden nicht bearbeitet.
