# ニューヨーク市のイベント許可情報（開催予定）

調査日 2027-01-02（日本時間）｜ [背景 3.1](../background.md)・[要件 M3](../requirements.md)

## 提供仕様（確認済み）

市のイベント調整・管理局（CECM）が[NYC Permitted Event Information](https://data.cityofnewyork.us/City-Government/NYC-Permitted-Event-Information/tvpp-9vvx/about_data)で承認済みのイベント申請を公開している。データセットIDは `tvpp-9vvx`。[メタデータ](https://data.cityofnewyork.us/api/views/tvpp-9vvx.json)では日次更新、対象は今後1か月。撮影の許可については、少なくとも1本の道路に5日間以上影響するものに限る。

| [JSON API](https://data.cityofnewyork.us/resource/tvpp-9vvx.json)の列 | 内容 |
| --- | --- |
| `event_id`, `event_name`, `event_type`, `event_agency` | イベントID、名称、種別、許可担当機関 |
| `start_date_time`, `end_date_time` | 許可に関する開始・終了日時。多くは設営開始から撤収までを含む |
| `event_borough`, `event_location`, `event_street_side`, `street_closure_type` | 行政区、場所、道路のどちら側か、通行規制種別。場所は文字列で、緯度経度の専用列はない |

## 掲載期間と予測時点での利用可能性

- **実測**　認証なしで[公開中の全行を集計](https://data.cityofnewyork.us/resource/tvpp-9vvx.json?$select=count%28%2A%29,count%28distinct%20event_id%29,min%28start_date_time%29,max%28start_date_time%29)したところ、6,064行、異なるイベントIDは2,088件だった。開始日時は2026-09-23 14:00〜2027-12-30 12:00で、説明の「今後1か月」の外にも開始日時があった。応答の日時にUTCオフセットはない。
- **解釈**　同じIDで複数行あるため、行数はイベント数を表さない。遠い将来の日付が含まれていても、その期間の申請がすべて収録されたとは判断できない。許可から実際の開催や来場者数は確定できない。
- **未確認**　期間外の行の理由、タイムゾーン、承認から掲載までの時間、変更・中止の反映時期、過去のある日に掲載されていた予定の復元可否。[履歴版](nyc_permitted_events_historical.md)には別の公開条件がある。[APIの取得制限](https://dev.socrata.com/docs/app-tokens.html)に関する個別の数値上限は未確認。
