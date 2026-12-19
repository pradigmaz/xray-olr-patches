[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Système de mise à jour</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Dépôt officiel de distribution des patchs et composants de la modification <strong>Oblivion Lost Remake</strong>.
</p>

---

## Installation des mises à jour

### Via le lanceur (recommandé)
1. Lancez OLR_Launcher.exe depuis le dossier racine du jeu.
2. Cliquez sur Rechercher des mises à jour et confirmez l'installation.

### Manuellement
1. Téléchargez la dernière archive olr_hotfix_cumulative.7z depuis la page [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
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
* **Discord** : [Rejoindre le serveur](https://discord.gg/4k4xDZcte)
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
