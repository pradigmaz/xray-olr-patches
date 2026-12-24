<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/20x15/ru.png" width="18" alt="RU"> Русский</a> &nbsp;·&nbsp;
  <a href="README.en.md"><img src="https://flagcdn.com/20x15/gb.png" width="18" alt="EN"> English</a> &nbsp;·&nbsp;
  <a href="README.zh-Hans.md"><img src="https://flagcdn.com/20x15/cn.png" width="18" alt="ZH"> 中文 <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.de.md"><img src="https://flagcdn.com/20x15/de.png" width="18" alt="DE"> Deutsch</a> &nbsp;·&nbsp;
  <a href="README.es.md"><img src="https://flagcdn.com/20x15/es.png" width="18" alt="ES"> Español <sup>WIP</sup></a> &nbsp;·&nbsp;
  <a href="README.fr.md"><img src="https://flagcdn.com/20x15/fr.png" width="18" alt="FR"> Français</a> &nbsp;·&nbsp;
  <a href="README.kk.md"><img src="https://flagcdn.com/20x15/kz.png" width="18" alt="KK"> Қазақша</a> &nbsp;·&nbsp;
  <a href="README.pl.md"><img src="https://flagcdn.com/20x15/pl.png" width="18" alt="PL"> <strong>Polski</strong></a> &nbsp;·&nbsp;
  <a href="README.uk.md"><img src="https://flagcdn.com/20x15/ua.png" width="18" alt="UK"> Українська</a>
</p>

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — System aktualizacji</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=Aktualny%20patch&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/HsgncjhMwU"><img src="https://img.shields.io/badge/Discord-Spo%C5%82eczno%C5%9B%C4%87-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-W%C4%85tek%20moda-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Oficjalne repozytorium dostarczania patchy, hotfixów i komponentów modyfikacji <strong>Oblivion Lost Remake 3.x</strong>.
</p>

---

## Instalacja aktualizacji

### Przez launcher (zalecane)
1. Jeśli nie masz jeszcze launchera, pobierz aktualną wersję i umieść ją bezpośrednio w **głównym folderze gry** (obok `fsgame.ltx` oraz folderu `binaries/`):
   * **Windows 10/11**: [OLR_Launcher.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.exe)
   * **Windows 7 (DirectX 9, tylko RU)**: [OLR_Launcher_Win7.exe](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher_Win7.exe)
   * **Linux**: [OLR_Launcher.AppImage](https://github.com/pradigmaz/xray-olr-patches/releases/download/launcher-v2.0.7/OLR_Launcher.AppImage)
   * Wszystkie wydania: [Releases](https://github.com/pradigmaz/xray-olr-patches/releases)
2. Uruchom `OLR_Launcher.exe` (lub `OLR_Launcher.AppImage` na Linuxie) z głównego folderu gry.
3. Kliknij sprawdzenie aktualizacji i potwierdź instalację.

> [!NOTE]
> **Kompatybilność z Linuxem**: przetestowano na **Fedora** i **Linux Mint** (rodzina Ubuntu). **SteamOS / Steam Deck** ma wsparcie eksperymentalne (automatyczne wykrywanie Steam Proton + Steam Linux Runtime Sniper), nie było jeszcze testowane na rzeczywistym sprzęcie.
> **Uwaga dotycząca uruchamiania**: nadaj uprawnienia do wykonywania (`chmod +x OLR_Launcher.AppImage`); jeśli na nowszych Ubuntu/Mint brakuje FUSE2, zainstaluj `libfuse2t64` lub uruchom z flagą `--appimage-extract-and-run`.

### Ręcznie
1. Pobierz aktualne archiwum OLR_3.x.x.x_Hotfix.7z ze strony [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
2. Rozpakuj zawartość do głównego folderu gry, zastępując istniejące pliki.

> [!NOTE]
> Przy ręcznym rozpakowaniu funkcja automatycznego cofania patcha przez launcher jest niedostępna.

---

## Funkcje OLR_Launcher.exe

* **Instalacja transakcyjna** — sprawdzanie integralności plików za pomocą SHA-256 przed zastosowaniem patcha.
* **Cofanie patcha** — powrót do poprzedniego działającego stanu gry jednym kliknięciem.
* **Awaryjne przywracanie** — odzyskiwanie plików po przerwaniu sieci, awarii lub blokadzie antywirusa.
* **Autoaktualizacja** — niezależna aktualizacja samego launchera bez ponownego pobierania gry.
* **Ustawienia uruchamiania** — wybór renderera, parametrów uruchomienia i szybkie zbieranie diagnostyki.

---

## Zgłaszanie błędów

Jeśli napotkasz awarię lub błąd, napisz na dowolnym oficjalnym kanale:
* **Discord**: [Dołącz do serwera](https://discord.gg/HsgncjhMwU)
* **Forum AP-PRO**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### Co dołączyć do zgłoszenia

| Materiał | Gdzie znaleźć | Kiedy potrzebny |
| :--- | :--- | :--- |
| **Log gry** | _appdata_\logs\xray_*.log (lub ...\x64\xray_*.log) | Zawsze |
| **Zrzut awarii** | _appdata_\logs\*.mdmp | Przy wyjściu do pulpitu |
| **Zapis gry** | Para .sav + .dds z _appdata_\savedgames\ | Przy błędach zadań, logiki lub zablokowania |
| **Opis** | Co robiłeś przed awarią, na jakiej lokacji | Zawsze |

> [!IMPORTANT]
> Zgłoszenia bez logów, zrzutów lub opisu warunków odtworzenia błędu nie są rozpatrywane.
