# bike-sharing-history のCiti Bike在庫履歴

調査日 2027-01-02（日本時間）｜ [要件 L1・L2・V1](../requirements.md)

## 提供元と収録方法（確認済み）

[Max Halfordのプロジェクト](https://github.com/MaxHalford/bike-sharing-history)が複数都市のステーションの状態を収集し、Gitの履歴と月別Parquetを公開している。ニューヨークの識別子は `new-york-city/citibike`。[Citi Bikeの配信](citi_bike_gbfs.md)を収集する第三者の記録である。

- [月別一覧](https://github.com/MaxHalford/bike-sharing-history/blob/main/ARCHIVES.md)で、ニューヨークには2024年4月、同年8月以降の月別ファイルが見られた。2026年11月分の掲載も確認した。月単位の掲載は月内の全時刻・全地点の収録を意味しない。
- 提供者によると現行の取得は約10分間隔。旧方式では内容が変わらなかった場合と取得失敗をGitの差分から識別できない。新方式ではリクエストの時間帯と成否も記録し、成功時は変化がない場合も出力する。
- 旧方式で `committed_at_utc` はコミット時刻で、配信全体の `last_updated` は復元できない。ステーションの最終報告時刻 `last_reported` とは意味が異なる。

## 2025年1月分の時刻・列（実測）

[公開Parquet](https://storage.googleapis.com/bike-sharing-history/stations-v3/new-york-city/citibike/2025/Jan.parquet)を認証なしで取得し、手元の `data/raw/202501/202501-citibike-inventory.parquet` と比較した。

| 項目 | 公開ファイルと手元のファイルで共通の結果 |
| --- | --- |
| 行の単位と総数 | 各記録時点のステーションの状態、6,151,801行 |
| 異なるコミット時刻 | 全地点を通じて2,758時点。2025-01-01 00:27:34〜01-31 23:49:15 UTC |
| 時刻間隔 | 重複を除いた昇順の隣接2,757区間で最短518秒、中央値922秒、最長6,026秒 |
| 地点 | `station_id`, `short_name`, `name`, `external_id`, `latitude`, `longitude`。短縮名 `6801.16` のIDは `1967778612889039234` |
| 在庫と運営状態 | `capacity`, `num_bikes_available`, `num_docks_available`, `num_bikes_disabled`, `num_docks_disabled`, `is_installed`, `is_renting`, `is_returning` |
| 出典 | `city`, `provider`, `git_commit`, `source_path`, `committed_at_utc` |

手元は20列、調査時の公開版は25列。公開版には車両数の2列、`scraped_at_utc`、`source_feature_json`、`source_snapshot_metadata_json` が加わる。この月は `scraped_at_utc` が全行で欠損。公開版の先頭行では `source_feature_json` 内に `properties.last_reported` があった。

## 解釈と未確認事項

- **解釈**　この月の記録間隔は不均一で、各地点の観測間隔はさらに異なり得る。連続する2時点で在庫がゼロでも、その間ずっと貸出不能だったかは確定しない。UTCの月境界もニューヨークの暦月境界と異なる。
- **推測**　手元のファイルは同プロジェクトの別版と整合する。元の取得URL・版、全値の一致は未確認。
- **未確認**　月別出力の確定日、公開遅延の上限、再生成前の版の保持期間、データ自体の再配布許諾。提供者は学術発表での引用を求めている。原配信には[Citi Bikeの利用条件](https://citibikenyc.com/data-sharing-policy)がある。
