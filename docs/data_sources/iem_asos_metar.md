# IEM ASOS・METAR の定時報と特別報

調査日 2027-01-02（日本時間）｜ [要件 M2・M3・L1](../requirements.md)・[気象条件の分析記録](../data_science/decisions/0003_weather_effects_on_demand.md)

## 提供仕様（確認済み）

アイオワ州立大学のIowa Environmental Mesonet（IEM）が世界各地の観測所から収集した気象通報を公開している。METARは通報の形式。IEMはアーカイブの品質管理が限定的であると説明している。

- [ダウンロード画面](https://mesonet.agron.iastate.edu/request/download.phtml?network=NY_ASOS)と[HTTP GETの仕様](https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?help)から、観測所 `station`、期間 `sts`・`ets`、出力タイムゾーン `tz`、項目 `data`、通報種別 `report_type` を指定できる。種別は1が高頻度報、3が原則毎時の定時報、4が特別報。
- 1行は1地点の1通報。観測日時 `valid`、気温 `tmpf`（°F）、風速 `sknt`（ノット）、相対湿度 `relh`（%）、現在天気コード `wxcodes`、原文 `metar` などがある。
- `p01i` は直前の毎時リセットから観測時刻までの降水量（インチ）。凍結した降水を含むかどうかは観測機器等による。欠測表記 `missing` と微量の降水の表記 `trace` を指定できる。

## 2013〜2026年の定時報の収録状況（実測）

ニューヨーク現地時間の2013年1月1日00時から2027年1月1日00時直前まで、[NYC](https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?station=NYC&data=tmpf&data=sknt&data=p01i&sts=2013-01-01T05:00Z&ets=2027-01-01T05:00Z&tz=UTC&format=onlycomma&report_type=3&trace=T&missing=M)と[周辺3観測所](https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?station=EWR&station=LGA&station=JFK&data=tmpf&data=sknt&data=p01i&sts=2013-01-01T05:00Z&ets=2027-01-01T05:00Z&tz=UTC&format=onlycomma&report_type=3&trace=T&missing=M)の定時報を取得した。全122,712時間をUTCの正時で区切り、各時間内に通報が1件以上ある枠を数えた。各観測所で全14年に記録がある。

| 観測所 | 通報数 | 通報のある時間枠 | 通報のない時間枠 | 気温がMの通報 | 風速がMの通報 |
| --- | ---: | ---: | ---: | ---: | ---: |
| NYC | 122,353 | 122,343 | 369 | 223 | 13,535 |
| LGA | 122,534 | 122,533 | 179 | 0 | 38 |
| JFK | 122,662 | 122,662 | 50 | 6 | 69 |
| EWR | 122,577 | 122,575 | 137 | 2 | 104 |

同じ時間枠に複数の通報が入る場合がある。欠測表記は `M`、微量の降水は `T` を指定した。NYCでは風速の欠測が全通報の約11%を占める。NYCの最初の通報は05:51 UTCであり、正時の観測とは限らない。[時間別予報との対応](weather.md)では、学習対象の時間帯と観測時刻・降水の集計区間を区別する。

## NYC観測所の定時報・特別報と手元のCSVの比較（実測）

[調査時のリクエスト](https://mesonet.agron.iastate.edu/cgi-bin/request/asos.py?station=NYC&data=all&tz=America%2FNew_York&sts=2025-01-13T05:00Z&ets=2025-01-21T05:00Z&report_type=3&report_type=4&format=onlycomma&latlon=yes)では、認証なしで定時報と特別報をCSVで取得した。観測所は `NYC`（原文では `KNYC`）、出力は `America/New_York`。2025年1月13〜20日の8日間で241行、最初は13日00:51、最後は20日23:51だった。

手元の `data/raw/weather_observations/20250113-20250120-nyc-asos-metar.csv` との全行比較で差があったのは `p01i` の23件のみ。手元の `T` がAPI既定の微量表記 `0.0001` に対応した。

## 解釈と未確認事項

- **解釈**　特別報を含めると同じリセット以降の値を複数回受け取る可能性がある。`p01i` を[1分観測](iem_asos_1min.md)の `precip` と同様に行ごとに加算すると、同一の降水を重複して数え得る。
- **未確認**　2013年より前の収録範囲、通報から公開までの遅れ、訂正履歴の保持範囲、数値での取得上限、再配布条件。
