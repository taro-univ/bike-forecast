# ニューヨーク市のイベント許可情報（履歴）

調査日 2027-01-02（日本時間）｜ [背景 3.1](../background.md)・[要件 M2・V1](../requirements.md)

## 提供仕様（確認済み）

市のイベント調整・管理局（CECM）が[NYC Permitted Event Information - Historical](https://data.cityofnewyork.us/City-Government/NYC-Permitted-Event-Information-Historical/bkfu-528j/about_data)で承認済みのイベント申請を公開している。データセットIDは `bkfu-528j`。[メタデータ](https://data.cityofnewyork.us/api/views/bkfu-528j.json)では2008年以降が対象で、必要時に更新。撮影の許可は少なくとも1本の道路に5日間以上影響するものに限る。

[JSON API](https://data.cityofnewyork.us/resource/bkfu-528j.json)には、イベントID `event_id`、名称 `event_name`、種別 `event_type`、行政区 `event_borough`、場所の文字列 `event_location`、通行規制種別 `street_closure_type` がある。`start_date_time`・`end_date_time` は多くの場合、設営や撤収を含む。申請の初回掲載日時、参加実績、緯度経度の専用列は確認できなかった。

## 収録期間と履歴の解釈

- **実測**　認証なしで[全行を集計](https://data.cityofnewyork.us/resource/bkfu-528j.json?$select=count%28%2A%29,count%28distinct%20event_id%29,min%28start_date_time%29,max%28start_date_time%29)した結果、2,906,868行、異なるイベントIDは425,694件だった。開始日時の最小値は2007-12-31 18:00、最大値は2026-12-27 14:00。応答の日時にUTCオフセットはない。
- **解釈**　開始日時の最小値が2007年でも同年の通年収録は示さない。IDの重複があり、行数から開催件数は確定できない。現在参照できる履歴だけでは、過去の予測時点に[開催予定](nyc_permitted_events.md)として公開済みだったかは分からない。
- **未確認**　タイムゾーン、両データセットにまたがるIDの対応、履歴への収録時期、訂正・中止の扱い、[APIの取得制限](https://dev.socrata.com/docs/app-tokens.html)の個別の数値上限。
