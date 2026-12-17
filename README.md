# Sodato — 製品LP

iPhone アプリ「Sodato 観葉植物の水やり記録」（ホーム画面の表示名は Sodato、内部名 PlantCareLog）の製品紹介ページ。GitHub Pages（main）で公開している。

- 内容の版: **ver-4.1（ストア 4.1・2026-12-18 公開）**
- 文言の正本: **この LP 自身**。ASC の説明文（`plant-care-log/docs/appstore/asc-paste/`）と揃えなくてよい（2026-10-04 CEO 決裁）。機能の事実関係はアプリ側を参照し、下の「書いてはいけない」は引き続き守る

- 公開URL: https://shoheicraftdev-design.github.io/sodato-lp/
- App Store: **公開中**。`https://apps.apple.com/jp/app/id6798340201`
  （2026-08-24、`index.html` 2箇所を `<a class="cta">` に差し替え済み）
- サポート / プライバシーポリシー / 利用規約: https://shoheicraftdev-design.github.io/sodato-support/

## 位置づけ

えも日LP（`emo-diary-lp`）と同じく、**匿名ライン（note・Xで製品名を出さない）を維持したまま
アプリ名とストアURLを出せるチャネル**。ASC のマーケティングURLに**この LP を設定している**（ストア 3.0 から・2026-10-02 CEO 指示。`plant-care-log/docs/appstore/ver-3.0-submission.md` #31）。
サポート・法務ページは別リポジトリ `sodato-support` が持つ（ここには置かない）。

## 素材

`images/` のスクリーンショットは、アプリ側リポジトリ `plant-care-log` の
`docs/appstore/screenshots/v4.1/source/screens/`（`03_home-list.png`）と `docs/appstore/screenshots/v4.0/source/screens/`（それ以外。4.1 は一覧の画面だけ撮り直したため）の素の撮影画像（キャプションなし。掲載スクショはインパクト版の合成なので使わない）を
長辺640pxへ縮小したもの（`sips -Z 640`）。
差し替える場合は元の 1206×2622 から作り直すこと。`appicon.png` は
`PlantCareLog/Assets.xcassets/AppIcon.appiconset/AppIcon-1024.png` の縮小。

| ファイル | 元 |
| :--- | :--- |
| `shot-01.png` | v4.1 の `03_home-list.png`（一覧・リスト表示） |
| `shot-02.png` | `04_care-picker.png` |
| `shot-03.png` | `05_care-timeline-all.png`（タイムラインのお世話の記録側） |
| `shot-04.png` | `07_monthly-intervals.png` |
| `shot-05.png` | `08_settings-notification.png` |
| `shot-06.png` | `06_care-timeline-photos.png`（タイムラインの写真側。「写真で、成長を振り返る」カード） |
| `shot-07.png` | `01_plant-detail.png`（植物の詳細画面） |
| `hero.jpg` | ファーストビューの背景写真（商用フリー素材・CEO 提供 2026-10-04） |

レイアウトは 2026-10-04 にリデザイン（Design キャンバス https://claude.ai/artifact/8GHiPuySZCkCPpq6YNRbhN で作成→静的HTMLに書き出し）。
本文の手動改行（`<br>`）は PC 用。760px 以下では `p br, li br, figcaption br` を非表示にしている。

## 文言のルール（アプリ側 `docs/appstore/v1-store-listing.md` の禁止事項を継承。ver-2.0 の差分は `v2-store-listing.md`）

書いてはいけない:

- **「完全オフライン」「一切通信しない」「第三者に通信しない」「広告なし」** … CloudKit と StoreKit で Apple と通信し、ver-3.4 から無料版は広告のために Google と通信する。広告は「無料版では、植物一覧の画面下部に広告を表示します。480円の購入で、広告は表示されなくなります。」の言い方で書く
- **「枯れません」「枯らさない」の断定** … 効能の断定になる
- **「AI」「自動診断」「種類判定」** … 実装していない
- **「写真も同期されます」** … 同期しているのは写真の**参照**であって画像ではない
- **「タグ」「比較」** … Ver1 に無い

月別間隔のグラフ（インラインSVG）の数値は **`normal`（標準的）カテゴリの実値**（12/12/7/7/7/5/5/5/7/7/7/12 日）。
換算表の正本は `plant-care-log/docs/reference/watering-category-table.md`。アプリ側で表を変えたらここも直す。

⚠️ `shot-04`（月別間隔の編集画面）に写っている 7/7/4/4/4/3/3/3/4/4/4/7（夏は3日、冬は7日）は **`moist`（湿り気を好む）** の値で、
グラフの `normal` とは別カテゴリ。同じ数字だと思って揃えないこと。
