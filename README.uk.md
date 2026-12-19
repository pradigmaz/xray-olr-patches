[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Система оновлень</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Офіційний репозиторій доставки патчів і компонентів модифікації <strong>Oblivion Lost Remake</strong>.
</p>

---

## Встановлення оновлень

### Через лаунчер (рекомендовано)
1. Запустіть OLR_Launcher.exe з кореневої папки гри.
2. Натисніть перевірку оновлень і підтвердіть встановлення.

### Вручну
1. Завантажте актуальний архів olr_hotfix_cumulative.7z зі сторінки [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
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
* **Discord**: [Приєднатися до сервера](https://discord.gg/4k4xDZcte)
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
