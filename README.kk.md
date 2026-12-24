<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> <strong>Қазақша</strong></a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> Polski</a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — Жаңарту жүйесі</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D3%A8%D0%B7%D0%B5%D0%BA%D1%82%D1%96%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-%D2%9A%D0%B0%D1%83%D1%8B%D0%BC%D0%B4%D0%B0%D1%81%D1%82%D1%8B%D2%9B-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%9C%D0%BE%D0%B4%20%D1%82%D0%B0%D2%9B%D1%8B%D1%80%D1%8B%D0%B1%D1%8B-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  <strong>Oblivion Lost Remake 3.x</strong> модификациясының патчтары, хотфикстері мен компоненттерін жеткізуге арналған ресми репозиторий.
</p>

---

## Жаңартуларды орнату

### Лаунчер арқылы (ұсынылады)
1. Егер лаунчер әлі болмаса, өзекті нұсқасын жүктеп алып, тікелей **ойынның түбірлік қалтасына** салыңыз (`fsgame.ltx` және `binaries/` қалтасының жанына):
   * **Windows 10/11**: [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, тек RU)**: [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**: [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Барлық нұсқалар: [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Ойынның түбірлік қалтасынан `OLR_Launcher.exe` (немесе Linux жүйесінде `OLR_Launcher.AppImage`) іске қосыңыз.
3. Жаңартуларды тексеру түймесін басып, орнатуды растаңыз.

> [!NOTE]
> **Linux үйлесімділігі**: **Fedora** және **Linux Mint** (Ubuntu отбасы) жүйелерінде тексерілген. **SteamOS / Steam Deck** жүйесінде эксперименттік қолдау бар (Steam Proton + Steam Linux Runtime Sniper автоанықтау), нақты құрылғыда әлі тексерілмеген.
> **Іске қосу ескертпесі**: орындалатын файл етіп белгілеңіз (`chmod +x OLR_Launcher.AppImage`); жаңа Ubuntu/Mint жүйелерінде FUSE2 болмаса, `libfuse2t64` орнатыңыз немесе `--appimage-extract-and-run` параметрімен іске қосыңыз.

### Қолмен
1. [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) бетінен өзекті OLR_3.x.x.x_Hotfix.7z мұрағатын жүктеп алыңыз.
2. Мазмұнын файлдарды ауыстыра отырып, ойынның түбірлік қалтасына шығарыңыз.

> [!NOTE]
> Қолмен шығарған кезде лаунчер арқылы патчты автоматты түрде кері қайтару функциясы қолжетімсіз.

---

## OLR_Launcher.exe мүмкіндіктері

* **Транзакциялық орнату** — патчты қолданбас бұрын файлдардың тұтастығын SHA-256 арқылы тексеру.
* **Патчты кері қайтару** — бір басу арқылы ойынның алдыңғы жұмыс күйіне оралу.
* **Апаттық қалпына келтіру** — желі үзілген, ақау болған немесе антивирус бұғаттағаннан кейін файлдарды қалпына келтіру.
* **Автожаңарту** — ойынды қайта жүктемей-ақ лаунчердің өзін дербес жаңарту.
* **Іске қосу баптаулары** — рендерді, іске қосу параметрлерін таңдау және диагностиканы жылдам жинау.

---

## Қателер туралы хабарламалар

Егер сіз ойыннан шығып кетуге немесе қатеге тап болсаңыз, кез келген ресми арнаға жазыңыз:
* **Discord**: [Серверге қосылу](https://discord.gg/HsgncjhMwU)
* **AP-PRO форумы**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Есепке не тіркеу керек

| Материал | Қайдан табуға болады | Қашан қажет |
| :--- | :--- | :--- |
| **Ойын логы** | _appdata_\logs\xray_*.log (немесе ...\x64\xray_*.log) | Әрқашан |
| **Ақау дампы** | _appdata_\logs\*.mdmp | Жұмыс үстеліне шығып кеткенде |
| **Сақтау файлы** | _appdata_\savedgames\ ішіндегі .sav + .dds жұбы | Квест, логика немесе тұрып қалу қателерінде |
| **Сипаттама** | Ақау алдында не істегеніңіз, қай локацияда болғаныңыз | Әрқашан |

> [!IMPORTANT]
> Логтарсыз, дамптарсыз немесе қайталау шарттарының сипаттамасынсыз есептер қарастырылмайды.
