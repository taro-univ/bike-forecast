# 米国国立気象局の時間別予報と格子別予報

調査日 2027-01-02（日本時間）｜ [要件 M2・M3・V1](../requirements.md)

## 提供仕様（確認済み）

[米国国立気象局（NWS）のAPI仕様](https://www.weather.gov/documentation/services-web-api)では、緯度・経度から担当予報事務所と約2.5 km四方の格子を引き、応答にあるURLから予報を取得する。地点と格子の対応は変更される場合がある。

- `/points/{緯度},{経度}` の `forecastHourly` は今後7日間の時間別予報、`forecastGridData` は気象要素ごとの格子別予報を指す。
- 無料の公開APIで、アプリケーションを識別する `User-Agent` が必要。取得回数の制限値は非公開。調査時はAPIキーなしでJSONを取得できた。

## マンハッタンでの取得結果（実測）

[GBFS](citi_bike_gbfs.md) の E 61 St & Madison Ave の座標を小数第4位に丸めた[地点照会](https://api.weather.gov/points/40.7648,-73.9704)では、格子は `OKX/34,44`、タイムゾーンは `America/New_York` だった。

| 取得先 | 確認した値と時刻 |
| --- | --- |
| [時間別予報](https://api.weather.gov/gridpoints/OKX/34,44/forecast/hourly) | `updateTime` は2027-01-02 00:21:46 UTC、`generatedAt` は同日02:40:23 UTC。各期間に `startTime`・`endTime`、気温（°F）、降水確率（%）、風速（mph）、予報の短文などがある |
| 同上の予報対象期間 | 2027-01-01 21:00から01-08 09:00まで（UTC−05:00）の156区間。今回の応答は168件に満たなかった |
| [格子別予報](https://api.weather.gov/gridpoints/OKX/34,44) | `quantitativePrecipitation`（降水量）と `snowfallAmount`（降雪量）はmm。各値に `validTime` があり、先頭の値は6時間分（`PT6H`）。`weather` や降水確率は別の区間を持つ |

## 解釈と未確認事項

- **解釈**　予報の更新時刻、応答内の生成時刻、予報の対象期間は別々に記録されている。降水確率と降水量では単位も対象期間も異なる。現在取得した予報や後日の[観測値](iem_asos_1min.md)から過去の任意の予測起点で参照できた予報は確定できない。
- **未確認**　固定の更新周期、更新から取得可能になるまでの遅延、同じAPIで過去の発表時点を指定して当時の予報を復元する方法。
