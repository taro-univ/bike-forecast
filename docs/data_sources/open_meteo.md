# Open-Meteoの翌日・翌々日の予報・過去の予報・再解析

調査日 2027-01-02（日本時間）｜ [気象データの比較](weather.md)・[要件 M2・M3](../requirements.md)

## 翌日・翌々日の時間別予報

[Forecast API](https://open-meteo.com/en/docs)は緯度経度、気象要素、日数を指定して時間別予報を一括取得できる。過去の24時間先予報を取得するAPIとは用途が異なる。

**実測**　マンハッタンの E 61 St & Madison Ave 付近（40.7648, −73.9704）で[モデルをGFSに指定したリクエスト](https://api.open-meteo.com/v1/forecast?forecast_days=3&latitude=40.7648&longitude=-73.9704&hourly=temperature_2m,precipitation,wind_speed_10m&timezone=America%2FNew_York&models=gfs_global)を実行した。現地1月1日〜3日の72時点に気温・降水量・風速があり、翌日と翌々日（1月2日・3日）の計48時点を含んだ。返却格子の中心は40.709396, −73.94531。URLを再実行すると対象日は変わる。

- `forecast_days=3` は当日を含む。降水量は表示時刻までの直前1時間の合計。気温と風速は表示時刻の値。上記の3日分の応答には1月3日23時〜24時の降水量を示す1月4日00時の値が含まれない。両日分の降水量を揃える場合は、例えば `forecast_days=4` で取得し、必要な区間を抽出する。
- `timezone=America/New_York` の日付で確認した。夏時間の切替を扱う際はUTCで時刻を取得し、現地日付で抽出する方法がある。
- [料金・利用条件](https://open-meteo.com/en/pricing)によると無料APIは非商用向けで1日10,000コールの制限がある。データの出典と加工の有無を表示する。公開用途と地点数に応じた利用条件の確認が必要。

## 24時間先予報の収録範囲

[Previous Runs API](https://open-meteo.com/en/docs/previous-runs-api)の `_previous_day1` は予報対象時刻ごとに24時間前の予報を返す。公式説明では多くのモデルが2024年1月以降で、GFSの地上2m気温は2021年3月以降。

**実測**　上記の座標でモデルを `gfs_global` に固定し、UTC暦年で[2024年のリクエスト例](https://previous-runs-api.open-meteo.com/v1/forecast?start_date=2024-01-01&end_date=2024-12-31&latitude=40.7648&longitude=-73.9704&hourly=temperature_2m_previous_day1,precipitation_previous_day1,wind_speed_10m_previous_day1&timezone=GMT&models=gfs_global)の開始・終了日を変えて取得した。各列は全時間枠のうち値がnullでなかった時点数。

| 対象年 | 時間枠 | 気温 | 降水量 | 風速 |
| --- | ---: | ---: | ---: | ---: |
| 2016〜2020 | 43,848 | 0 | 0 | 0 |
| 2021 | 8,760 | 6,792 | 0 | 0 |
| 2022〜2023 | 17,520 | 17,472 | 0 | 0 |
| 2024 | 8,784 | 8,340 | 8,340 | 8,340 |
| 2025 | 8,760 | 8,760 | 8,760 | 8,760 |
| 2026 | 8,760 | 8,760 | 8,760 | 8,760 |

2013年開始の要求には、指定できる開始日の下限が2016年1月1日というエラーが返った。気温の最初の値は2021年3月24日00時。3項目が同時に揃うのは2024年1月19日12時以降で、2026年末まで欠測はなかった。この結果は調査時点の1地点・1モデルに限る。

## 予報の初期時刻を指定する場合

[Single Runs API](https://open-meteo.com/en/docs/single-runs-api)はUTCのモデル初期時刻を指定し、その回の予報をまとめて取得できる。多くのモデルは2026年4月2日以降。ECMWF IFS HRESは2024年3月14日以降で、過去の条件で再計算した予報を含む。全球モデルでは初期時刻から公開まで通常4〜6時間かかるため、初期時刻だけで当時の取得可否は確定できない。

## 学習用の再解析データ

[Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)のERA5は1940年以降、約25km格子・1時間単位。観測とモデルを組み合わせた過去の気象の推定値であり、観測所の実測値や当時の予報とは区別する。[2013年1月1日の取得例](https://archive-api.open-meteo.com/v1/archive?start_date=2013-01-01&end_date=2013-01-01&models=era5&latitude=40.7648&longitude=-73.9704&hourly=temperature_2m,precipitation,wind_speed_10m&timezone=America%2FNew_York)では3項目とも24時点に値があった。
