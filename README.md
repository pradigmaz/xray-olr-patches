[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Система обновлений</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://vk.me/join/TdgSEGCQCDr8nIjGb67DW24C2jimJnahE38="><img src="https://img.shields.io/badge/VK-%D0%91%D0%B5%D1%81%D0%B5%D0%B4%D0%B0-0077FF?logo=vk&logoColor=white" alt="VK"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Официальный репозиторий доставки патчей и компонентов модификации <strong>Oblivion Lost Remake</strong>.
</p>

---

## Установка обновлений

### Через лаунчер (рекомендуется)
1. Запустите OLR_Launcher.exe из корневой папки игры.
2. Нажмите проверку обновлений и подтвердите установку.

### Вручную
1. Скачайте актуальный архив olr_hotfix_cumulative.7z со страницы [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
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
* **Discord**: [Присоединиться к серверу](https://discord.gg/4k4xDZcte)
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