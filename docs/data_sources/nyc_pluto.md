# NYC PLUTO の土地利用・用途別床面積・住宅戸数

調査日 2027-01-02（日本時間）｜ [要件 N1・N2](../requirements.md)・[周辺環境の分析記録](../data_science/decisions/0004_station_surroundings.md)

## 提供仕様（確認済み）

ニューヨーク市都市計画局（DCP）が市内の課税区画（tax lot）を単位に複数の市機関の情報をまとめている。[NYC Open Data](https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-PLUTO-/64uk-42ks/about_data)のデータセットIDは `64uk-42ks`。CSVと[API](https://data.cityofnewyork.us/resource/64uk-42ks.json)で取得できる。[メタデータ](https://data.cityofnewyork.us/api/views/64uk-42ks.json)では四半期更新で、旧版は[DCPの配布ページ](https://www.nyc.gov/content/planning/pages/resources/datasets/mappluto-pluto-change)に案内されている。

[データ辞書](https://s-media.nyc.gov/agencies/dcp/assets/files/pdf/data-tools/bytes/pluto_datadictionary.pdf)の調査時の版は26v3（2026年11月）。下表の列名はAPIでの表記。

| 項目 | 列 | 定義・単位 |
| --- | --- | --- |
| 識別・版 | `bbl`, `version` | 行政区・街区・区画番号を連結したBBLとリリース版 |
| 位置 | `latitude`, `longitude` | 課税区画のおおよその緯度・経度（WGS 84） |
| 土地・建物 | `landuse`, `bldgclass`, `numbldgs` | 土地利用分類、建物の主用途区分、区画内の建物数 |
| 面積 | `lotarea`, `bldgarea` | 敷地面積、建物の総床面積（平方フィート）。コンドミニアムでは専有面積を用いる場合がある |
| 用途別床面積 | `resarea`, `officearea`, `retailarea`, `comarea` | 住宅、オフィス、小売、商業用途の推計面積（平方フィート）。商業用途にはオフィスや小売が含まれ得る |
| 住宅戸数 | `unitsres` | 区画内の全建物の住宅戸数の合計 |

辞書には、住宅床面積の0は情報なし・非該当の両方を含み得ること、用途別床面積の合計が総床面積と一致しない場合があることが記載されている。

## 公開版と座標の収録状況（実測）

[版別の全行集計](https://data.cityofnewyork.us/resource/64uk-42ks.json?$select=version,count%28%2A%29,count%28latitude%29,count%28longitude%29&$group=version)を認証なしで取得した。26v3の858,312行のうち、緯度・経度それぞれの非欠損件数は857,127件だった。各列で1,185件が欠損している。両列の欠損行が一致するかはこの集計では分からない。

## 解釈と未確認事項

- **解釈**　1区画に複数棟があり得るため、区画の座標を使った半径内集計と各建物の位置を使った集計には差が出得る。既存分析で参照した26v3は2025年1月より後の版であり、その月の土地利用や当時入手できた情報を確定できない。
- **未確認**　項目ごとの現地変化から反映までの遅れ、各過去版の初回公開日時、区画分割・統合前後の対応関係。[APIの制限](https://dev.socrata.com/docs/app-tokens.html)はトークンの有無等で異なる。個別の取得上限は未確認。
