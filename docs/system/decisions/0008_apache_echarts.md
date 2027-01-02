# ADR 0008　時系列グラフの描画にApache EChartsを採用

- ステータス：採用
- 決定日：2027年1月2日
- 関連Issue：[初期システム構成・技術スタックの選定 #33](https://github.com/taro-univ/bike-forecast/issues/33)

## 決定

ブラウザ上で時系列グラフを描画するライブラリにApache EChartsを採用します。

## 選定理由

本システムでは、貸出・返却件数や在庫台数の推移を同じ時間軸で比較します。在庫不足などの属性が付いた時間帯を強調し、その前後の変化を詳しく確認できることを重視しました。将来の潜在需要分析や運用実績評価では、複数のグラフで同じ時刻の予測値と実績値を照合することも想定しています。

| 候補 | 採否の理由 |
| --- | --- |
| Apache ECharts | 区間の強調表示、時間軸の拡大・縮小、複数のグラフを横断したカーソル位置の連動を標準機能で設定できます。これらの操作を組み合わせる際に、追加ライブラリや独自の処理を抑えられるため採用します。 |
| Recharts | Reactのコンポーネントとしてグラフを組み立てやすく、区間の強調やグラフ間の同期にも対応します。時間軸の拡大・縮小まで含めた操作を標準機能で設定できる点を重視し、Apache EChartsを優先しました。 |
| Chart.js | 複数系列の折れ線グラフを描画できます。区間の強調とズーム操作にはそれぞれプラグインを組み合わせるため、導入後に管理する依存関係が増えます。 |

## 関連するADR・資料

- [ADR 0006　フロントエンドの基本構成](0006_frontend.md) — グラフを描画するブラウザ側の実行環境を定めています。
- [Apache EChartsの設定項目](https://echarts.apache.org/en/option.html) — 区間の強調（`markArea`）、表示範囲の変更（`dataZoom`）、カーソルの連動（`axisPointer.link`）の仕様を確認できます。
- [RechartsのReferenceArea](https://recharts.github.io/en-US/api/ReferenceArea/)・[Chart.jsの領域注釈](https://www.chartjs.org/chartjs-plugin-annotation/latest/guide/types/box.html)・[ズーム操作](https://www.chartjs.org/chartjs-plugin-zoom/latest/guide/) — 各候補で必要な機能を実現する方法を比較しました。
