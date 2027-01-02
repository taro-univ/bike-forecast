# Citi Bike GBFS のステーション情報と最新在庫

調査日 2027-01-02（日本時間）｜ [要件 R1・R2・L1](../requirements.md)・[Issue #6](https://github.com/taro-univ/bike-forecast/issues/6)

## 配信仕様（確認済み）

[Citi Bike公式案内](https://citibikenyc.com/system-data)が示す[配信一覧](https://gbfs.citibikenyc.com/gbfs/2.3/gbfs.json)の `data.en.feeds` から、以下のJSONを認証なしで取得できた。調査した版は [GBFS 2.3](https://github.com/MobilityData/gbfs/blob/v2.3/gbfs.md)。[システム情報](https://gbfs.lyft.com/gbfs/2.3/bkn/en/system_information.json)の `system_id` は `lyft_nyc`、タイムゾーンは `America/New_York`。

| 配信 | 単位・項目 |
| --- | --- |
| [station_information](https://gbfs.lyft.com/gbfs/2.3/bkn/en/station_information.json) | ステーションごとの `station_id`、名称 `name`、短縮名 `short_name`、緯度・経度 `lat`・`lon`、地域 `region_id`、収容台数 `capacity` |
| [station_status](https://gbfs.lyft.com/gbfs/2.3/bkn/en/station_status.json) | 同じ `station_id` ごとの貸出可能台数 `num_bikes_available`、空きドック数 `num_docks_available`、利用不能台数・ドック数 `num_bikes_disabled`・`num_docks_disabled` |
| 同上 | 設置・貸出・返却の可否 `is_installed`・`is_renting`・`is_returning`、ステーションの最終報告時刻 `last_reported` |
| [system_regions](https://gbfs.lyft.com/gbfs/2.3/bkn/en/system_regions.json) | `region_id` と地域名。NYC、JC、Hobokenの各地区を含む |

`last_updated` は配信側が把握した状態の基準時刻、`last_reported` は各ステーションから運営側への最終報告時刻で、いずれもUnix秒。応答の `ttl` は再取得までのキャッシュ有効秒数であり、各地点の報告間隔を保証しない。

## 取得結果（実測）

2027-01-02の情報配信（`last_updated` 03:18:18 UTC）と在庫配信（同03:18:20 UTC）の全レコードを比較した。どちらも `ttl=60` で、各2,520件、`station_id` の集合は一致した。

- 情報配信の内訳はNYC District 2,401件、JC District 78件、Hoboken District 28件、地域IDなし13件。全件がニューヨーク市内を表すとは限らない。
- 48件で最終報告が配信基準より300秒超古く、うち31件は `last_reported=86400` だった。この値の運営側での意味は未確認。
- 2,097件で貸出可能台数と空きドック数の和が `capacity` と異なった。例として Shore Rd & 86 St は収容12台、貸出可能7台、利用不能1台、空き4ドックだった。
- E 61 St & Madison Ave は `station_id="1967778612889039234"`、`short_name="6801.16"`。[乗車履歴](citi_bike_trip_histories.md)の2025年1月・2026年11月分で同名の貸出地点に `start_station_id=6801.16` があった。

## 解釈と未確認事項

- **解釈**　貸出可能台数が0の状態と貸出停止は別の項目で表される。配信の欠落、古い報告、在庫ゼロも区別できる場合がある。現在の状態だけから過去の貸出・返却件数や再配置台数は確定できない。
- **推測**　上記の地点では乗車履歴のIDと短縮名が対応すると考えられる。全地点・全期間の対応や永続性は未確認。[過去のID調査](../data_science/decisions/0001_station_id.md)には同名地点のID変更例がある。
- **未確認**　固定の更新周期、取得回数の数値上限、過去日時を指定する公式在庫APIの有無。配信一覧で確認できたのは現在の状態で、[第三者の在庫履歴](bike_sharing_history.md)とは提供主体が異なる。

[Data Sharing Policy](https://citibikenyc.com/data-sharing-policy) にデータ単体の再配布、取得手段、商標利用等の制限と、適時性・継続性に関する免責がある。
