[RU](README.md) | [EN](README.en.md) | [ZH](README.zh-Hans.md) | [DE](README.de.md) | [ES](README.es.md) | [FR](README.fr.md) | [JA](README.ja.md) | [KK](README.kk.md) | [KO](README.ko.md) | [PL](README.pl.md) | [UK](README.uk.md)

<p align="center">
  <img src="assets/logo.png" alt="Oblivion Lost Remake" width="140">
</p>

<h1 align="center">Oblivion Lost Remake — アップデートシステム</h1>

<p align="center">
  <a href="https://github.com/pradigmaz/xray-olr-patches/releases"><img src="https://img.shields.io/github/v/release/pradigmaz/xray-olr-patches?label=%D0%90%D0%BA%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%B0%D1%82%D1%87&color=blue" alt="Releases"></a>
  <a href="https://discord.gg/4k4xDZcte"><img src="https://img.shields.io/badge/Discord-%D0%A1%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%BE-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/"><img src="https://img.shields.io/badge/AP--PRO-%D0%A2%D0%B5%D0%BC%D0%B0%20%D0%BC%D0%BE%D0%B4%D0%B0-orange" alt="AP-PRO"></a>
</p>

<p align="center">
  <strong>Oblivion Lost Remake</strong> MODのパッチおよびコンポーネントを配信する公式リポジトリです。
</p>

---

## アップデートのインストール

### ランチャー経由（推奨）
1. ゲームのルートフォルダから OLR_Launcher.exe を起動します。
2. 更新の確認をクリックし、インストールを確定します。

### 手動インストール
1. [Releases](https://github.com/pradigmaz/xray-olr-patches/releases) ページから最新の olr_hotfix_cumulative.7z アーカイブをダウンロードします。
2. 内容をゲームのルートフォルダに展開し、既存ファイルを上書きします。

> [!NOTE]
> 手動で展開した場合、ランチャーによるパッチの自動ロールバックは利用できません。

---

## OLR_Launcher.exe の機能

* **トランザクションインストール** — パッチ適用前に SHA-256 でファイルの整合性を検証します。
* **パッチロールバック** — ワンクリックで以前の動作状態に戻します。
* **緊急復旧** — ネットワーク切断、クラッシュ、アンチウイルスによるブロック後にファイルを復元します。
* **自動更新** — ゲーム全体を再ダウンロードすることなく、ランチャー自体を個別に更新します。
* **起動設定** — レンダラーの選択、起動パラメータ、迅速な診断情報の収集が可能です。

---

## バグ報告

クラッシュやバグが発生した場合は、以下の公式チャンネルのいずれかにご報告ください：
* **Discord**：[サーバーに参加](https://discord.gg/4k4xDZcte)
* **AP-PRO フォーラム**：[Oblivion Lost Remake 3.0 Open Beta](https://ap-pro.ru/forums/topic/6654-oblivion-lost-remake-30-open-beta/)

### 報告に添付するもの

| 資料 | 保存場所 | 必要な場合 |
| :--- | :--- | :--- |
| **ゲームログ** | _appdata_\logs\xray_*.log（または ...\x64\xray_*.log） | 常に必要 |
| **クラッシュダンプ** | _appdata_\logs\*.mdmp | デスクトップへクラッシュした場合 |
| **セーブデータ** | _appdata_\savedgames\ の .sav + .dds ペア | クエスト、ロジック、進行不能バグの場合 |
| **説明** | クラッシュ前の操作と発生した場所 | 常に必要 |

> [!IMPORTANT]
> ログ、ダンプ、または再現手順の説明がない報告は審査されません。
