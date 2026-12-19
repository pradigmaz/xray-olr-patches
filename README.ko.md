[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — 업데이트 시스템</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  <strong>Oblivion Lost Remake</strong> 모드의 패치 및 구성 요소를 배포하는 공식 저장소입니다.
</p>

---

## 업데이트 설치

### 런처를 통해 설치 (권장)
1. 게임 루트 폴더에서 OLR_Launcher.exe를 실행합니다.
2. 업데이트 확인을 클릭하고 설치를 확인합니다.

### 수동 설치
1. [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) 페이지에서 최신 olr_hotfix_cumulative.7z 아카이브를 다운로드합니다.
2. 기존 파일을 덮어쓰며 게임 루트 폴더에 압축을 풉니다.

> [!NOTE]
> 수동으로 압축을 풀 경우 런처를 통한 자동 패치 롤백 기능을 사용할 수 없습니다.

---

## OLR_Launcher.exe 기능

* **트랜잭션 설치** — 패치 적용 전 SHA-256으로 파일 무결성을 검증합니다.
* **패치 롤백** — 클릭 한 번으로 이전 정상 작동 상태로 되돌립니다.
* **긴급 복구** — 네트워크 끊김, 충돌 또는 백신 차단 후 파일을 복원합니다.
* **자동 업데이트** — 게임을 다시 다운로드하지 않고 런처 자체만 독립적으로 업데이트합니다.
* **실행 설정** — 렌더러, 실행 매개변수 선택 및 빠른 진단 정보 수집을 지원합니다.

---

## 버그 리포트

충돌이나 버그가 발생한 경우 공식 채널 중 한 곳에 제보해 주세요:
* **Discord**: [서버 참가](https://discord.gg/4k4xDZcte)
* **AP-PRO 포럼**: [Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### 리포트에 첨부할 자료

| 자료 | 위치 | 필요한 경우 |
| :--- | :--- | :--- |
| **게임 로그** | _appdata_\logs\xray_*.log (또는 ...\x64\xray_*.log) | 항상 |
| **충돌 덤프** | _appdata_\logs\*.mdmp | 바탕화면으로 튕길 때 |
| **저장 파일** | _appdata_\savedgames\의 .sav + .dds 쌍 | 퀘스트, 로직, 끼임 버그 시 |
| **설명** | 충돌 전 수행한 작업 및 위치 | 항상 |

> [!IMPORTANT]
> 로그, 덤프 또는 재현 조건 설명이 없는 리포트는 검토되지 않습니다.
