<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> <strong>Русский</strong></a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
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

<h1 align="center">Oblivion Lost Remake — Система обновлений</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://vk.me/join/TdgSEGCQCDr8nIjGb67DW24C2jimJnahE38="><img src="https://img.shields.io/badge/VK-%D0%91%D0%B5%D1%81%D0%B5%D0%B4%D0%B0-0077FF?logo=vk&logoColor=white" alt="VK"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Официальный репозиторий доставки патчей, хотфиксов и компонентов модификации <strong>Oblivion Lost Remake 3.x</strong>.
</p>

---

## Установка обновлений

### Через лаунчер (рекомендуется)
1. Если лаунчера ещё нет, скачайте актуальную версию и положите её прямо в **корневую папку игры** (рядом с `fsgame.ltx` и папкой `binaries/`):
   * **Windows 10/11**: [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, только RU)**: [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**: [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Все релизы лаунчера и патчей: [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Запустите `OLR_Launcher.exe` (или `OLR_Launcher.AppImage` на Linux) из корневой папки игры.
3. Нажмите проверку обновлений и подтвердите установку.

> [!NOTE]
> **Совместимость с Linux**: проверено на **Fedora** и **Linux Mint** (семейство Ubuntu). **SteamOS / Steam Deck** имеет экспериментальную поддержку (автоопределение Steam Proton + Steam Linux Runtime Sniper), на реальном устройстве пока не проверялось.
> **Запуск**: выдайте права на выполнение (`chmod +x OLR_Launcher.AppImage`); если на свежих Ubuntu/Mint отсутствует FUSE2, установите `libfuse2t64` или запускайте с флагом `--appimage-extract-and-run`.

### Вручную
1. Скачайте актуальный архив OLR_3.x.x.x_Hotfix.7z со страницы [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
2. Распакуйте содержимое в корень игры с заменой файлов.

> [!NOTE]
> При ручной распаковке функция автоматического отката патча через лаунчер недоступна.

---

## Возможности OLR_Launcher.exe

* **Транзакционная установка** — проверка целостности файлов по SHA-256 до применения патча.
* **Откат патча** — возврат предыдущего рабочего состояния игры в один клик.
* **Аварийное восстановление** — восстановление файлов после обрыва сети, сбоя или блокировки антивирусом.
* **Автообновление** — независимое обновление самого лаунчера без перекачки игры.
* **Настройка запуска** — выбор рендера, параметров запуска и быстрый сбор диагностики.

---

## Сообщения об ошибках

Если вы столкнулись с вылетом или багом, напишите в любой из официальных каналов:
* **Discord**: [Присоединиться к серверу](https://discord.gg/HsgncjhMwU)
* **Беседа ВК**: [Вступить в беседу](https://vk.me/join/TdgSEGCQCDr8nIjGb67DW24C2jimJnahE38=)
* **Форум AP-PRO**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Что приложить к репорту

| Материал | Где найти | Когда нужен |
| :--- | :--- | :--- |
| **Лог игры** | _appdata_\logs\xray_*.log (или ...\x64\xray_*.log) | Всегда |
| **Дамп падения** | _appdata_\logs\*.mdmp | При вылете на рабочий стол |
| **Сохранение** | Пара .sav + .dds из _appdata_\savedgames\ | При багах квестов, логики или застревании |
| **Описание** | Что делали перед сбоем, на какой локации | Всегда |

> [!IMPORTANT]
> Репорты без логов, дампов или описания условий воспроизведения не рассматриваются.