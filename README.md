# kekkai-maps

日本全国の道路地図のデータです。アプリが、要る場所の分だけを取り寄せて表示するために置いています。データは [Releases](https://github.com/pgmashi/kekkai-maps/releases) にあります。

Road map data for Japan, derived from OpenStreetMap. © OpenStreetMap contributors. Licensed under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

## 出典と利用条件

- © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- [Geofabrikの日本の地域別データ](https://download.geofabrik.de/asia/japan.html)（2026年12月25日のもの）から、道、階段、橋、線路、水辺、森、公園、寺社の境内などを抜き出し、圧縮しました
- このデータは、[Open Database License（ODbL）1.0](https://opendatacommons.org/licenses/odbl/1-0/) で提供します。使うときは、上の出典を示してください。作り変えたデータを公開するときは、同じ条件で公開してください
- 道の表示は、通行できることを示すものではありません

## ファイル

| ファイル | 中身 |
| --- | --- |
| `roads.bin` | 全国の地図。緯度・経度とも0.2度の区画ごとに圧縮し、1つにつないだもの |
| `roads.json` | 区画の一覧。区画ごとの、`roads.bin` の中での始まり（`Offset`）、長さ（`Length`、バイト）、照合用の値（`Sha256`） |

- 区画の番号は、「経度÷0.2の整数部分 × 1000 ＋ 緯度÷0.2の整数部分」です
- `roads.bin` のうち、1つの区画の部分は、gzipで圧縮したJSONです。0.02度ごとの升目に分かれ、鍵は「経度÷0.02の整数部分 × 10000 ＋ 緯度÷0.02の整数部分」、値は線のデータをzlibで圧縮してBase64にしたものです
- 線のデータは、可変長の整数の並びです。線ごとに、始まりの点の升目の中での位置（経度、緯度）、「点の数×16＋種類」、点ごとの差分（経度、緯度）が続きます。単位は10万分の1度で、位置と差分はジグザグ符号です
- 種類は、0から順に、幹線、大通り、通り、小道、階段、線路、海岸線、川、水面、公園や森、境内、社寺の建物、橋です

地図を作り直したときは、新しい日付のReleaseとして置きます。前のものは、古い版のアプリが使うので、残します。
