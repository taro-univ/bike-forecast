# 外部データの提供仕様と利用可能時点

調査日 2027-01-02（日本時間）｜ [Issue #33](https://github.com/taro-univ/bike-forecast/issues/33)・[背景](../background.md)・[要件定義書](../requirements.md)・[開発計画](../development_plan.md)

## 予測起点と乗車実績の範囲

[乗車履歴の配布一覧と実ファイル](citi_bike_trip_histories.md)を確認した時点で、ニューヨークの最新月は2026年11月だった。11月分に含まれる12月1日の返却272件は、12月分の実績全体を表さない。月別ZIPの更新日から初回公開日時も特定できない。

[GBFS](citi_bike_gbfs.md)では現在の在庫を確認できるが、ある時点の在庫からその間の貸出件数と返却件数をそれぞれ復元することはできない。

## 学習用の気象実績と翌日・翌々日の予報

[気象データの比較と連携方法](weather.md)に、2013年以降の観測実績、夜間に一括取得する翌日・翌々日分の時間別予報、過去の24時間先予報の違いをまとめた。学習と予測で対応する項目、単位、降水量の集計区間も記載している。

## データソース別の調査結果

| データソース | 提供単位・対象 | 時刻や期間について確認した点 |
| --- | --- | --- |
| [Citi Bike Trip Histories](citi_bike_trip_histories.md) | 乗車ごとの貸出・返却 | ZIP対象月、配布元の更新日、貸出・返却日時 |
| [Citi Bike GBFS](citi_bike_gbfs.md) | 地点別の収容台数・最新在庫 | 配信の基準時刻と地点の最終報告時刻 |
| [bike-sharing-history](bike_sharing_history.md) | 第三者が収集した地点別在庫 | 収集記録の間隔と欠測 |
| [IEM ASOS 1分観測](iem_asos_1min.md) | 観測所ごとの分単位の気象 | 観測から公開までの遅れ |
| [IEM ASOS・METAR](iem_asos_metar.md) | 観測所ごとの定時報・特別報 | 2013〜2026年の4観測所の収録状況と降水量の集計区間 |
| [Open-Meteo](open_meteo.md) | 翌日・翌々日の予報と過去の予報・再解析 | GFSの24時間先予報の項目別収録期間 |
| [NWS気象予報](nws_forecast.md) | 格子ごとの時間別・要素別予報 | 更新時刻と予報対象期間 |
| [NYC PLUTO](nyc_pluto.md) | 課税区画の土地利用・床面積・住宅戸数 | リリース版と分析対象時点 |
| [MTA Subway Stations](mta_subway_stations.md) | 地下鉄・Staten Island Railwayの駅 | 現在の駅と過去の駅位置 |
| [OPM連邦職員向け休日暦](opm_federal_holidays.md) | 休日名と日付 | 暦上の日付と勤務上の休日 |
| [NYCイベント許可情報・開催予定](nyc_permitted_events.md) | 承認済みのイベント申請 | 日次更新と掲載範囲 |
| [NYCイベント許可情報・履歴](nyc_permitted_events_historical.md) | 過去の承認済み申請 | 収録期間と当時の公開状況 |

「確認済み」は提供元の資料に記載された内容、「実測」は記載したファイルやAPI応答で確認した結果を示す。実測値は調査時点のもので、リンク先は更新され得る。「解釈」「推測」は資料や実測に基づく考察、「未確認」は今回の調査で確定できなかった事項を示す。関連要件は調査の背景を示す。
