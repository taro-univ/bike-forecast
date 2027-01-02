# MTA Subway Stations の駅位置と識別子

調査日 2027-01-02（日本時間）｜ [要件 N1・N2](../requirements.md)・[周辺環境の分析記録](../data_science/decisions/0004_station_surroundings.md)

## 提供仕様（確認済み）

[ニューヨーク州の公開データ](https://data.ny.gov/Transportation/MTA-Subway-Stations/39hk-dx4f/about_data)でMetropolitan Transportation Authority（MTA）が公開する地下鉄・Staten Island Railwayの駅一覧。データセットIDは `39hk-dx4f`。対象地域はニューヨーク市。[メタデータ](https://data.ny.gov/api/views/39hk-dx4f.json)では対象期間は現在、更新は必要時とされている。

| 項目 | [API](https://data.ny.gov/resource/39hk-dx4f.json)の列 | 定義 |
| --- | --- | --- |
| 駅・乗換駅群 | `station_id`, `complex_id` | 駅と駅複合体の各管理番号（MRN） |
| 公共交通データのID | `gtfs_stop_id` | GTFSの駅識別子。文字列 |
| 名称と路線 | `stop_name`, `borough`, `line`, `daytime_routes` | 駅名、行政区、運行上の路線、平日に停車する系統 |
| 位置 | `gtfs_latitude`, `gtfs_longitude` | 駅の中心点の緯度・経度 |

## 件数と位置の解釈

- **実測**　認証なしで[全行を集計](https://data.ny.gov/resource/39hk-dx4f.json?$select=count%28%2A%29,count%28distinct%20station_id%29,count%28distinct%20complex_id%29)すると496行、異なる駅管理番号は493件、駅複合体管理番号は445件だった。行数と各IDの数は一致しない。
- **解釈**　候補地周辺の駅数は集計単位によって変わり得る。駅の中心点までの距離から最寄り出入口までの徒歩距離は確定しない。Citi Bikeの同名列 `station_id` とは発行主体も対象も異なる。
- **未確認**　過去日時を指定した駅一覧の取得方法、駅開設・閉鎖から反映までの遅れ、管理番号の経年の一貫性、個別の再配布条件と取得上限。[API共通の制限](https://dev.socrata.com/docs/app-tokens.html)ではトークンなしのリクエストは送信元IP単位で制限され得る。
