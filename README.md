# tea-map-data

「Tea Map」アプリが読み込む、紅茶専門店の公開データです。/ Public release data read by the Tea Map app.

## ファイル / Files

| ファイル | 内容 |
|---|---|
| `shops.release.json` | 店舗データ本体（件数は `release.meta.json` の `shop_count`） |
| `release.meta.json` | バージョン情報（`data_version`、`generated_at`、`shop_count` など） |
| `SHA256SUMS.txt` | 上の 2 ファイルの SHA-256 |

アプリは `release.meta.json` を先に読み、新しい版のときだけ `shops.release.json` を取得します。

## 注意 / Notes

- 位置情報は近似です（精度は各店の `coordinate_precision` を参照: manual_verified / address / block / municipality / approximate_legacy_seed）。店舗の正確な位置として扱わないでください（`release.meta.json` の `coordinate_policy` を参照）。
- 住所・URL・営業状況は変わることがあります。お出かけ前に店舗の公式情報をご確認ください。
- このリポジトリのファイルは自動生成物です。手で編集しないでください。内容の変更は生成元で行います。
- 一部の座標は、デジタル庁が公開するアドレス・ベース・レジストリ（ABR、試験公開版を含む。PDL1.0）のデータを利用しています。出典: デジタル庁「アドレス・ベース・レジストリ」。
- 一部の座標は、国土地理院の地図・空中写真（地理院地図）を見て読み取ったものです。出典: 国土地理院「地理院地図」（https://maps.gsi.go.jp/）。
- データ全体のライセンスは未定です（決まり次第ここに記載します）。

This repository holds generated files only; please do not edit them by hand.
Coordinates are approximate. License: to be announced.
