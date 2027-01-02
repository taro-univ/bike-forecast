# ローカル開発環境のシステム構成図

[Issue #33](https://github.com/taro-univ/bike-forecast/issues/33) で設計したMVPの実行環境、通信先、データの保存先を示します。矢印は、通信やファイルアクセスを開始する側から接続先に向いています。

![Bike Forecast のローカル開発環境のシステム構成図](local_architecture.svg)

[編集用ファイル（draw.io）](local_architecture.drawio) · [原寸表示（SVG）](local_architecture.svg)

## 実行環境と接続関係

- **ブラウザ**で動作するReactアプリケーションは、Vite開発サーバーから読み込まれ、FastAPIのREST APIにステーション情報と保存済みの最新予測を問い合わせます。
- **Docker Compose**でフロントエンド開発サーバー、バックエンド、ジョブの各コンテナを管理します。予測値、在庫推移、時間帯ごとの属性はジョブが算出し、バックエンドが保存済みの結果を提供します。
- **WSL 2上のPython仮想環境**でNotebookを実行します。分析・モデル開発環境とジョブ用コンテナは同じ依存関係の定義を使用します。

図中の `data_access` は各Python環境で利用する共通パッケージです。DuckDBは各プロセスに組み込まれ、ローカルファイルに保存した予測結果やジョブ実行履歴を扱います。

## 設計資料

- [ADR 0010　ローカル開発環境とコンテナ化の方針](../decisions/0010_local_development_environment.md)
- [ADR 0002　ローカル開発環境のデータ保存方式とデータアクセス層](../decisions/0002_data_storage.md)
- [ADR 0004　フロントエンドとバックエンドの通信方式](../decisions/0004_rest_api.md)
- [ADR 0012　リポジトリのディレクトリ構成](../decisions/0012_repository_structure.md)

図の粒度と表記は、C4モデルの[配置図](https://c4model.com/diagrams/deployment)と[表記指針](https://c4model.com/diagrams/notation)を参考にしています。図形と線の意味は図下部の凡例に示します。
