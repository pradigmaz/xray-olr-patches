<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> <strong>Français</strong></a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski</a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Système de mise à jour</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=Dernier%20patch&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-Communaut%C3%A9-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-Sujet%20du%20mod-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Dépôt officiel de distribution des patchs, correctifs et composants de la modification <strong>Oblivion Lost Remake 3.x</strong>.
</p>

---

## Installation des mises à jour

### Via le lanceur (recommandé)
1. Si vous n'avez pas encore le lanceur, téléchargez la dernière version et placez-la directement dans le **dossier racine du jeu** (à côté de `fsgame.ltx` et du dossier `binaries/`) :
   * **Windows 10/11** : [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, RU uniquement)** : [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux** : [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Toutes les versions : [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Lancez `OLR_Launcher.exe` (ou `OLR_Launcher.AppImage` sous Linux) depuis le dossier racine du jeu.
3. Cliquez sur Rechercher des mises à jour et confirmez l'installation.

> [!NOTE]
> **Compatibilité Linux** : testé sur **Fedora** et **Linux Mint** (famille Ubuntu). **SteamOS / Steam Deck** dispose d'une prise en charge expérimentale (détection automatique de Steam Proton + Steam Linux Runtime Sniper), pas encore testée sur matériel réel.
> **Note de lancement** : rendez le fichier exécutable (`chmod +x OLR_Launcher.AppImage`) ; si FUSE2 manque sur les versions récentes d'Ubuntu/Mint, installez `libfuse2t64` ou lancez avec `--appimage-extract-and-run`.

### Manuellement
1. Téléchargez la dernière archive OLR_3.x.x.x_Hotfix.7z depuis la page [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
2. Extrayez le contenu dans le dossier racine du jeu en remplaçant les fichiers existants.

> [!NOTE]
> Lors d'une extraction manuelle, la restauration automatique du patch via le lanceur n'est pas disponible.

---

## Fonctionnalités de OLR_Launcher.exe

* **Installation transactionnelle** — vérification de l'intégrité des fichiers par SHA-256 avant l'application du patch.
* **Annulation du patch** — retour à l'état fonctionnel précédent du jeu en un clic.
* **Récupération d'urgence** — restauration des fichiers après une coupure réseau, un plantage ou un blocage antivirus.
* **Mise à jour automatique** — mise à jour indépendante du lanceur sans retélécharger le jeu.
* **Paramètres de lancement** — choix du moteur de rendu, des paramètres de lancement et collecte rapide des diagnostics.

---

## Rapports de bogues

Si vous rencontrez un plantage ou un bogue, écrivez-nous sur l'un des canaux officiels :
* **Discord** : [Rejoindre le serveur](https://discord.gg/HsgncjhMwU)
* **Forum AP-PRO** : [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Que joindre au rapport

| Matériel | Où le trouver | Quand nécessaire |
| :--- | :--- | :--- |
| **Journal du jeu** | _appdata_\logs\xray_*.log (ou ...\x64\xray_*.log) | Toujours |
| **Vidage de plantage** | _appdata_\logs\*.mdmp | En cas de retour au bureau |
| **Sauvegarde** | Paire .sav + .dds depuis _appdata_\savedgames\ | Pour les bogues de quête, de logique ou de blocage |
| **Description** | Ce que vous faisiez avant le plantage, dans quel lieu | Toujours |

> [!IMPORTANT]
> Les rapports sans journaux, vidages ou description des conditions de reproduction ne seront pas examinés.
