# First_Tapeout_2026

設計 Project 用の Github repository です。Slack channel と同じ識別子で Project folder を分けています。

## Folder 構成（各プロジェクト共通）

```
<project_id>/
├── Presentations/       # 発表資料（Kick_off / Workshop / Final など）
│   ├── Kick_off_presentation.pdf
│   ├── Workshop_presentation.pdf
│   └── Final_presentation.pdf
├── Documentation/       # 週報、議事録、その他ドキュメント
├── Schedule/            # スケジュール、WBS
├── Design_Spec/         # 設計仕様書（要件定義、ブロック図、ピン配置、回路/RTL仕様など）
├── Source/              # 設計ソースコード、回路図、レイアウト元データなど
├── Scripts/             # 設計・シミュレーション・解析・自動化スクリプトなど
├── GDSII/               # テープアウト用 GDSII（.gds.gz / SHA256SUMS / Release リンク用 README）
├── Test_Spec/           # テスト仕様（検証計画、テストベンチ仕様、DRC/LVS/PEX結果、チップテスト項目など）
└── Evaluation/          # 評価準備・実測評価（評価ボード設計、測定系セットアップ、評価スクリプト、実測データなど）
```

| フォルダ名 | 用途・格納する内容の例 |
| :--- | :--- |
| `Presentations` | Kick-off・Workshop・Final 等の発表資料 |
| `Documentation` | 週報（Weekly Report）、議事録、調査メモなどの各種ドキュメント |
| `Schedule` | 開発スケジュール、WBS |
| `Design_Spec` | 設計仕様書、要件定義書、アーキテクチャ・ブロック図、ピン配置、レジスタマップ、回路・レイアウト仕様 |
| `Source` | RTL（Verilog/SystemVerilog）、回路図、シミュレーションデータ、レイアウト元データ |
| `Scripts` | 設計フロー、シミュレーション、データ解析・可視化用のスクリプト |
| `GDSII` | テープアウト用 GDSII（`.gds.gz`）、`SHA256SUMS`、GitHub Release 案内用 `README.md` |
| `Test_Spec` | テスト仕様書、検証計画、テストベクタ、DRC/LVS/PEX などのサインオフ確認結果、チップ評価項目 |
| `Evaluation` | 評価準備資料、評価ボード（PCB/回路図）設計、パッケージ・ボンディング仕様、測定環境・機材リスト、評価用ソフト、実測結果 |

> **注記**：各空フォルダには Git 管理用の `.gitkeep` を配置しています（実ファイルを追加した後は削除しても構いません）。また、既に小文字フォルダで運用中の既存構成（例：`first_tapeout_eeg/documentation`, `first_tapeout_eeg/source`）は既存ブランチとの整合性のためそのまま維持しています。

各プロジェクトフォルダの下は、Creator/PM で管理お願いします。公開可能なファイル以外は、各自で管理ください。必要に応じて PR をしていただければ、事務局で main をアップデートします。他の Project とも共有をお願いします。

## GDSII ファイルのアップロードガイドライン

GitHub には **1 ファイル 100 MB の上限**（50 MB 以上で警告）があり、また大容量バイナリをリポジトリに直接コミットすると、他プロジェクトを含む全員の `git clone` が重くなります。GDSII ファイルは以下の方針で管理してください。

### 1. 基本ルール（`.gds.gz` への圧縮）

* 非圧縮の `.gds` はそのままコミットせず、**必ず `gzip -9` で `.gds.gz` に圧縮**してください。
  * GDSII は圧縮率が高く、多くの場合 1/5〜1/15 程度まで縮小できます。
  * KLayout や Magic などの主要ツールは `.gds.gz` を解凍せずそのまま閲覧でき、`gunzip` で元ファイルとバイト単位で完全一致復元できます。
* 圧縮前に、不要な階層展開（flatten）などで意図せずサイズが大きくなっていないかも確認してください。
* リポジトリ履歴の肥大化を防ぐため、途中経過の頻繁なコミットは避け、**マイルストーン版・最終提出版のみ**アップロードしてください。
* 検証用として、元ファイルと圧縮ファイルの SHA-256 ハッシュ値（`SHA256SUMS`）を必ず作成してください。

```bash
# 元ファイルを残したまま最大圧縮
gzip -9 -k <design>.gds

# SHA-256 ハッシュ値の生成（macOS / Linux）
shasum -a 256 <design>.gds <design>.gds.gz > SHA256SUMS
```

### 2. サイズ別の格納方針

圧縮後（`.gds.gz`）のサイズに応じて、格納先を以下のように分けます。

| 圧縮後（`.gds.gz`）のサイズ | 格納先 | 備考 |
| :--- | :--- | :--- |
| **50 MB 未満** | `<project>/GDSII/` に直接コミット | `<design>.gds.gz` と `SHA256SUMS` を通常の PR で提出 |
| **50 MB 以上**（特に 100 MB 超） | **GitHub Releases**（最大 2 GB / ファイル） | リポジトリ本体には置かず、下記の提出フローで Release に登録 |

> **注意**：本リポジトリでは **Git LFS は使用しません**（無料枠の帯域上限に達すると全員の取得が停止するため）。また、公開できないファイル（NDA 対象など）はリポジトリ・Release のいずれにもアップロードせず、各自で管理してください。

### 3. 50 MB 以上（GitHub Releases 利用時）の提出フロー

1. **Creator / PM**：`.gds.gz` と `SHA256SUMS` を作成し、`.gds.gz` を自身の fork の GitHub Release または共有ストレージ（Google Drive 等）に一時アップロードします。
2. **Creator / PM**：`<project>/GDSII/` に以下の軽量ファイルのみを配置し、PR を作成します（バイナリ本体はコミットしないでください）。
   * `README.md`（一時ダウンロード URL、版数、ファイルサイズ等を記載）
   * `SHA256SUMS`
   * `layout_preview.png`（任意：レイアウト全体のプレビュー画像）
3. **事務局**：一時 URL から `.gds.gz` を取得して展開・`shasum -a 256 -c SHA256SUMS` で整合性を確認した後、本リポジトリの **GitHub Release**（タグ例：`<project_id>-tapeout-v1`）にアセットとして登録し、`GDSII/README.md` のリンクを正式な Release URL に更新して PR をマージします。

### 4. `GDSII/README.md` 記載例（Release 利用時）

````markdown
# GDSII (<Project Name>)

- **Version / Tag**: `first_tapeout_xxx-tapeout-v1`
- **File**: `<design>.gds.gz` (圧縮後: XX MB / 展開後: XXX MB)
- **Download**: https://github.com/OpenSUSI/First_Tapeout_2026/releases/tag/first_tapeout_xxx-tapeout-v1
- **Tools / PDK**: OpenLane / KLayout / SKY130 など（任意）
- **Notes**: 変更点や確認事項があれば記載

## 検証方法

```bash
gunzip -k <design>.gds.gz
shasum -a 256 -c SHA256SUMS
```
````
