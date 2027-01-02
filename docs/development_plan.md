# 開発方針とロードマップ

[要件定義書](requirements.md) ｜ [ロードマップ](https://github.com/users/taro-univ/projects/3/views/2) ｜ [プロダクトバックログ](https://github.com/users/taro-univ/projects/3/views/3) ｜ [スプリントバックログ](https://github.com/users/taro-univ/projects/3/views/4)

## スプリントの運用

2週間を1スプリントとし、土曜に開始して開始日を含む14日目の金曜に締めます。初回は2027年1月2日（土）から1月15日（金）までです。

1. 業務ゴールと成果の確認方法を決め、必要な分析・検証を行います。
2. 結果を踏まえて仕様を具体化し、モデルやロジックを実装して利用機能につなげます。
3. デプロイ先での操作やシミュレーションで成果をレビューします。精度改善が目的の回は、改善しなかった場合も実験結果と採否の根拠を成果にできます。
4. AIと進め方を振り返り、改善点と優先順位を更新します。分析上の知見と採用判断を区別し、分析・モデルの決定は `docs/data_science/decisions/`、システム設計の決定は `docs/system/decisions/` に記録します。

## ロードマップ

MVPの到達点は、運営担当者が地図・検索で既存ステーションを選び、最新の貸出・返却予測と初期在庫から算出した在庫推移を切り替えて確認できることです。初回デモで実際に操作し、表示やデータの扱いに関する気付きを次の開発に反映します。

### MVPの計画案

| 2027年 | 到達点 | レビューで確認すること | 関連Issue |
| --- | --- | --- | --- |
| 1/2〜1/15 | 未来予測のプロトタイプ | 乗車実績を取得・加工し、初期モデルの学習と実行時点から業務対象日の翌日末までの30分単位の予測を実行します。地図・検索で地点を選び、保存済みの貸出・返却予測と在庫推移を切り替えます。時間帯の属性が両グラフに反映されることを確認します。 | [#33](https://github.com/taro-univ/bike-forecast/issues/33) [#22](https://github.com/taro-univ/bike-forecast/issues/22) [#1](https://github.com/taro-univ/bike-forecast/issues/1) [#2](https://github.com/taro-univ/bike-forecast/issues/2) [#3](https://github.com/taro-univ/bike-forecast/issues/3) [#23](https://github.com/taro-univ/bike-forecast/issues/23) [#4](https://github.com/taro-univ/bike-forecast/issues/4) |
| 1/16〜1/29 | 実績の更新と画面の改善 | 公開遅延や再取得時の予測対象期間を確認します。表示期間を30分単位で変更し、予測結果なしと0件・0台を区別できます。初回デモで判明した課題も確認します。 | [#24](https://github.com/taro-univ/bike-forecast/issues/24) [#25](https://github.com/taro-univ/bike-forecast/issues/25) [#26](https://github.com/taro-univ/bike-forecast/issues/26) |
| 1/30〜2/12 | MVPの動作と再現性 | 更新前の予測を追跡でき、デプロイ先で予測から画面表示まで再現できます。構成をレビューし、改修の必要性を判断します。 | [#27](https://github.com/taro-univ/bike-forecast/issues/27) [#5](https://github.com/taro-univ/bike-forecast/issues/5) [#28](https://github.com/taro-univ/bike-forecast/issues/28) |

### MVP以降の見通し

| 2027年の目安 | 開発段階 | 到達点 | 関連Issue |
| --- | --- | --- | --- |
| 2/13〜2/26 | 予測評価・改善 | 保存した地点別予測と後着の実績を照合し、初期モデルと改善候補を比較できます。 | [#29](https://github.com/taro-univ/bike-forecast/issues/29) [#30](https://github.com/taro-univ/bike-forecast/issues/30) |
| 2/27〜3/12 | 実測在庫の連携 | MVPの在庫推移計算に最新の観測値を連携し、不足・満車の見込みを過去の実測値と比較できます。 | [#6](https://github.com/taro-univ/bike-forecast/issues/6) [#7](https://github.com/taro-univ/bike-forecast/issues/7) |
| 3/13〜3/26 | 潜在需要 | 需要予測画面から地点を引き継いで過去の需要を再推定し、地図と在庫履歴から候補地点を調べられます。 | [#16](https://github.com/taro-univ/bike-forecast/issues/16) [#17](https://github.com/taro-univ/bike-forecast/issues/17) |
| 3/27〜4/9 | 需要特性 | 分類と代表波形を検証し、地点別の逸脱や需要の上振れを調査できます。 | [#8](https://github.com/taro-univ/bike-forecast/issues/8) [#15](https://github.com/taro-univ/bike-forecast/issues/15) |
| 4/10〜5/21 | 再配置 | 配送範囲と車両別の回収・補充・訪問順序を確認できます。 | [#9](https://github.com/taro-univ/bike-forecast/issues/9) [#10](https://github.com/taro-univ/bike-forecast/issues/10) [#11](https://github.com/taro-univ/bike-forecast/issues/11) |
| 5/22〜6/4 | 振り返り | 当時の配送範囲と計画を実績と照合し、過去の条件で代替の再配置案を比較できます。 | [#13](https://github.com/taro-univ/bike-forecast/issues/13) [#14](https://github.com/taro-univ/bike-forecast/issues/14) [#18](https://github.com/taro-univ/bike-forecast/issues/18) |
| 6/5〜6/18 | 新規設置 | 履歴のない候補地の需要と利用傾向を比較できます。 | [#19](https://github.com/taro-univ/bike-forecast/issues/19) [#20](https://github.com/taro-univ/bike-forecast/issues/20) [#21](https://github.com/taro-univ/bike-forecast/issues/21) |
| 未定 | 拡張候補 | 車両不足時の割り当て、過去の潜在需要候補のホームへの通知です。 | [#12](https://github.com/taro-univ/bike-forecast/issues/12) [#31](https://github.com/taro-univ/bike-forecast/issues/31) |
| 未定 | 定期実行の自動化 | [運用方針](system/decisions/0003_training_and_forecasting.md)に沿って月次学習と毎晩の需要予測を個別に設定し、実行履歴と失敗を確認できます。 | [#32](https://github.com/taro-univ/bike-forecast/issues/32) |

## バックログの管理

- [要件定義書](requirements.md)の要件IDを複数のIssueから参照できます。直近は動作を確認できる単位に分け、後続の機能は着手が近づいた時点で詳細化します。
- GitHub ProjectsのRoadmapには開発段階の目安を表示します。開始日と終了日は仮置きです。スプリント計画で工数と受け入れ条件を確認したIssueにIterationを割り当てます。
- Product Backlogの優先度は、P0がMVPまで、P1が予測改善から再配置まで、P2が振り返り・新規設置・拡張候補です。Sprint Backlogは現在のIterationに割り当てたIssueを表示します。
- 機能が増えた段階で構成を再点検します。必要なリファクタリングは対応する機能への影響に応じて優先順位を付けます。
