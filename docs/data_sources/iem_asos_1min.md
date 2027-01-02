# IEM ASOS の1分気象観測

調査日 2027-01-02（日本時間）｜ [要件 M2・M3・L1](../requirements.md)・[気象条件の分析記録](../data_science/decisions/0003_weather_effects_on_demand.md)

## 時間別の学習データへの利用

[時間別予報との比較](weather.md)に使う過去の気象実績の候補。正時区切りの降水量や降雪の継続時間が必要な場合、期間を指定して1分値を一括取得し、欠測と観測されたゼロを区別して集計する。観測粒度が1分でも、取得処理を毎分実行する必要はない。気温や風速の長期の収録状況は[定時報の全期間集計](iem_asos_metar.md)を参照。

## 提供仕様（確認済み）

米国の自動地上気象観測システム（ASOS）の1分観測を、NOAAの国立環境情報センター（NCEI）からアイオワ州立大学のIowa Environmental Mesonet（IEM）が取得・整形している。

- [ダウンロード画面](https://mesonet.agron.iastate.edu/request/asos/1min.phtml)ではNCEIによる月別アーカイブの提供を説明している。[API仕様](https://mesonet.agron.iastate.edu/cgi-bin/request/asos1min.py?help)には観測から利用可能になるまで約24時間の遅れがあると記載されている。月別の提供単位と直近データの遅延は別の記述である。
- HTTP GETで観測所 `station`、開始・終了 `sts`・`ets`、出力タイムゾーン `tz`、変数 `vars`、間隔 `sample` を指定できる。1分より長い間隔の指定は行の抽出で、期間内の合計や平均は計算されない。
- 1行は1観測所の1時点。緯度・経度、時刻、気温 `tmpf`（°F）、風速 `sknt`（ノット）、1分降水量 `precip`（インチ）、降水種別コード `ptype` などを含む。[降水量の説明](https://mesonet.agron.iastate.edu/ASOS/precipnote.phtml)によると集計区間は約60秒で、時計の分境界とはずれがある。

## NYC観測所の取得結果（実測）

[調査時のリクエスト](https://mesonet.agron.iastate.edu/cgi-bin/request/asos1min.py?station=NYC&vars=tmpf,dwpf,sknt,drct,gust_sknt,gust_drct,precip,ptype,pres1,pres2,pres3,vis1_coeff,vis1_nd,vis2_coeff,vis2_nd,vis3_coeff,vis3_nd&tz=America%2FNew_York&sts=2025-01-13T05:00Z&ets=2025-01-21T05:00Z&sample=1min&what=download&delim=comma&gis=yes)では、認証なしでCSVを取得できた。観測所は `NYC`（北緯40.7790度、西経73.9693度）。2025-01-13 00:00から01-21 00:00までをニューヨーク時間で指定し、出力も `America/New_York` とした。

- 全10,316行を手元の `data/raw/weather_observations/20250113-20250120-nyc-asos-1min.csv` と比較し、全項目が一致した。
- 最初の記録は1月13日08:10、最後は20日23:59。対象8日間の11,520分に対し、1,204分は行がなかった。行がある場合も `ptype` が `M` のものが2件、`?2` のものが172件あった。

## 解釈と未確認事項

- **解釈**　この観測所の履歴から各ステーションの路面状態までは分からない。観測された時刻にその値がすでに取得できたとはいえず、予測時点から先の[気象予報](nws_forecast.md)とも異なる。
- **未確認**　地点ごとの収録開始日、欠測の原因、`ptype` 全コードの定義、観測ごとの初回公開時刻、取得回数の上限、再配布条件。関連する[METAR](iem_asos_metar.md)とは時刻と降水量の集計区間が異なる。
