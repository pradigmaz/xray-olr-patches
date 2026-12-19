[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — System aktualizacji</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  Oficjalne repozytorium dostarczania patchy i komponentów modyfikacji <strong>Oblivion Lost Remake</strong>.
</p>

---

## Instalacja aktualizacji

### Przez launcher (zalecane)
1. Uruchom OLR_Launcher.exe z głównego folderu gry.
2. Kliknij sprawdzenie aktualizacji i potwierdź instalację.

### Ręcznie
1. Pobierz aktualne archiwum olr_hotfix_cumulative.7z ze strony [Releases](https://github.com/pradigmaz/xray-olr-patches/releases).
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
* **Discord**: [Dołącz do serwera](https://discord.gg/4k4xDZcte)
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
