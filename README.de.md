[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Updatesystem</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Offizielles Repository für die Auslieferung von Patches und Komponenten der Modifikation <strong>Oblivion Lost Remake</strong>.
</p>

---

## Updates installieren

### Über den Launcher (empfohlen)
1. Starten Sie OLR_Launcher.exe aus dem Hauptverzeichnis des Spiels.
2. Klicken Sie auf Nach Updates suchen und bestätigen Sie die Installation.

### Manuell
1. Laden Sie das aktuelle Archiv olr_hotfix_cumulative.7z von der Seite [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) herunter.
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
* **Discord**: [Server beitreten](https://discord.gg/4k4xDZcte)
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
