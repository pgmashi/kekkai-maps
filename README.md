# kekkai-maps

日本全国の道路地図のデータです。アプリが、要る場所の分だけを取り寄せて表示するために置いています。データは、日付ごとのフォルダにあります。

| フォルダ | 中身 |
| --- | --- |
| [`roads-2026-12-26`](roads-2026-12-26) | 2026年12月25日版のうち、東京の中心部（北緯35.55〜35.80度、東経139.60〜139.85度にかかる道）だけ、歩けない道を種類13〜15に分けたもの。ほかの所は、2026年12月25日版と同じ |
| [`roads-2026-12-25`](roads-2026-12-25) | 全国。歩けない道を分けていないもの |

Road map data for Japan, derived from OpenStreetMap. © OpenStreetMap contributors. Licensed under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

## 出典と利用条件

- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- [Geofabrikの日本の地域別データ](https://download.geofabrik.de/asia/japan.html)（2026年12月25日のもの）から、道、階段、橋、線路、水辺、森、公園、寺社の境内などを抜き出し、圧縮しました
- 歩けない道の区別は、OpenStreetMapを検索する[Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API)で、2026年12月26日に取ったものです。高速道路（`motorway`、`motorway_link`、`motorroad=yes`）と、歩行者が通れない道（`foot=no`、`foot=use_sidepath`）です
- このデータは、[Open Database License（ODbL）1.0](https://opendatacommons.org/licenses/odbl/1-0/) で提供します。使うときは、上の出典を示してください。作り変えたデータを公開するときは、同じ条件で公開してください
- 道の表示は、通行できることを示すものではありません

## ファイル

緯度・経度とも0.2度の区画ごとに、1つのファイルです。道の記録がない区画のファイルはありません。

- ファイルの名前は「区画の番号.json.gz」です。区画の番号は、「経度÷0.2の整数部分 × 1000 ＋ 緯度÷0.2の整数部分」です
- 中身は、gzipで圧縮したJSONです。0.02度ごとの升目に分かれ、鍵は「経度÷0.02の整数部分 × 10000 ＋ 緯度÷0.02の整数部分」、値は線のデータをzlibで圧縮してBase64にしたものです
- 線のデータは、可変長の整数の並びです。線ごとに、始まりの点の升目の中での位置（経度、緯度）、「点の数×16＋種類」、点ごとの差分（経度、緯度）が続きます。単位は10万分の1度で、位置と差分はジグザグ符号です
- 種類は、0から順に、幹線、大通り、通り、小道、階段、線路、海岸線、川、水面、公園や森、境内、社寺の建物、橋です。13からは歩けない道で、13は幹線、14はほかの道、15は橋です

地図を作り直したときは、新しい日付のフォルダに置きます。前のものは、古い版のアプリが使うので、残します。
