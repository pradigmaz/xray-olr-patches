<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski</a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> <strong>Українська</strong></a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Система оновлень</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%B8%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BF%D1%96%D0%BB%D1%8C%D0%BD%D0%BE%D1%82%D0%B0-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Офіційний репозиторій доставки патчів, хотфіксів і компонентів модифікації <strong>Oblivion Lost Remake 3.x</strong>.
</p>

---

## Встановлення оновлень

### Через лаунчер (рекомендовано)
1. Якщо лаунчера ще немає, завантажте актуальну версію та покладіть її прямо в **кореневу папку гри** (поруч із `fsgame.ltx` і папкою `binaries/`):
   * **Windows 10/11**: [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, лише RU)**: [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**: [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Усі релізи: [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Запустіть `OLR_Launcher.exe` (або `OLR_Launcher.AppImage` на Linux) з кореневої папки гри.
3. Натисніть перевірку оновлень і підтвердіть встановлення.

> [!NOTE]
> **Сумісність із Linux**: перевірено на **Fedora** та **Linux Mint** (сімейство Ubuntu). **SteamOS / Steam Deck** має експериментальну підтримку (автовизначення Steam Proton + Steam Linux Runtime Sniper), на реальному пристрої поки не перевірялося.
> **Запуск**: надайте права на виконання (`chmod +x OLR_Launcher.AppImage`); якщо на свіжих Ubuntu/Mint відсутній FUSE2, встановіть `libfuse2t64` або запускайте з прапорцем `--appimage-extract-and-run`.

### Вручну
1. Завантажте актуальний архів OLR_3.x.x.x_Hotfix.7z зі сторінки [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
2. Розпакуйте вміст у корінь гри із заміною файлів.

> [!NOTE]
> При ручному розпакуванні функція автоматичного відкату патча через лаунчер недоступна.

---

## Можливості OLR_Launcher.exe

* **Транзакційне встановлення** — перевірка цілісності файлів за SHA-256 до застосування патча.
* **Відкат патча** — повернення попереднього робочого стану гри в один клік.
* **Аварійне відновлення** — відновлення файлів після обриву мережі, збою або блокування антивірусом.
* **Автооновлення** — незалежне оновлення самого лаунчера без повторного завантаження гри.
* **Налаштування запуску** — вибір рендера, параметрів запуску та швидкий збір діагностики.

---

## Повідомлення про помилки

Якщо ви зіткнулися з вильотом або багом, напишіть у будь-який з офіційних каналів:
* **Discord**: [Приєднатися до сервера](https://discord.gg/HsgncjhMwU)
* **Форум AP-PRO**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Що додати до репорту

| Матеріал | Де знайти | Коли потрібен |
| :--- | :--- | :--- |
| **Лог гри** | _appdata_\logs\xray_*.log (або ...\x64\xray_*.log) | Завжди |
| **Дамп падіння** | _appdata_\logs\*.mdmp | При вильоті на робочий стіл |
| **Збереження** | Пара .sav + .dds з _appdata_\savedgames\ | При багах квестів, логіки або застряганні |
| **Опис** | Що робили перед збоєм, на якій локації | Завжди |

> [!IMPORTANT]
> Репорти без логів, дампів або опису умов відтворення не розглядаються.
