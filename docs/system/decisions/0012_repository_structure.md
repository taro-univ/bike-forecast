# ADR 0012　リポジトリのディレクトリ構成

- ステータス：採用
- 決定日：2027年1月2日
- 関連Issue：[初期システム構成・技術スタックの選定 #33](https://github.com/taro-univ/bike-forecast/issues/33)

## 決定

分析・モデル開発、ジョブ、バックエンド、フロントエンドを単一のリポジトリで管理します。実行環境と処理の責務に沿って配置を分け、各領域の内部は機能の追加に応じて細分化します。

## 初期構成

以下は実装時の配置先です。ディレクトリは対応するコードやデータを追加するときに作成します。

```text
bike-forecast/
├── src/
│   └── bike_forecast/
│       ├── __init__.py
│       ├── cli.py             # ジョブの選択・引数の検証
│       ├── jobs/              # ジョブごとの実行手順
│       ├── ingestion/         # 外部データの取得
│       ├── preprocessing/     # データの加工・集計
│       └── forecasting/       # 学習・需要予測・在庫推移の算出・属性判定
├── tests/                     # 分析・モデル・ジョブのテスト
├── pyproject.toml             # 分析・モデル開発とジョブの依存関係
├── uv.lock
├── Dockerfile                 # ジョブ用
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPIの起動点
│   │   └── routers/           # APIの定義
│   ├── tests/
│   ├── pyproject.toml
│   ├── uv.lock
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── main.tsx           # Reactの起動点
│   │   ├── api/               # バックエンドとの通信
│   │   ├── components/        # UIコンポーネント
│   │   └── pages/             # 画面の構成
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   └── Dockerfile
├── data_access/               # 共通のデータアクセス用Pythonパッケージ
├── data/
│   ├── raw/                   # 取得時の形式で保存した生データ
│   ├── processed/             # 加工済みのParquetなど
│   └── db/                    # DuckDBのデータベースファイル
├── outputs/
│   └── models/                # 学習済みモデル
├── notebooks/
├── docs/
├── compose.yaml
├── .env.example
├── .gitignore
├── AGENTS.md
└── README.md
```

## 分割の理由

### 実行環境ごとの依存関係

予測処理から画面表示までの変更をまとめて管理できるよう、モノレポを採用します。依存関係はリポジトリ直下の分析・モデル開発用Pythonプロジェクト、`backend/`、`frontend/` で個別に管理します。

分析・モデル開発には既存の `src/bike_forecast/` を維持します。インストール対象を `bike_forecast` パッケージにまとめ、リポジトリ直下の他のディレクトリと区別します。

### ジョブの実行手順と個々の処理

`cli.py` が実行条件を受け取り、`jobs/` がデータ取得・加工・学習・予測に必要な処理をジョブごとに組み合わせます。実行手順をモデル側のパッケージに置くことで、手動実行と定期実行で同じジョブを利用でき、バックエンドを起動せずに実行できます。

個々の処理は `ingestion/`、`preprocessing/`、`forecasting/` に分け、Notebookでの実験や単体テストからも呼び出せるようにします。

### データアクセス層の共有

`data_access/` は独立したローカルPythonパッケージとし、分析・モデル開発側とバックエンド側の両環境にインストールします。保存先に依存するSQLやファイル操作を集約し、バックエンドがモデル開発用のライブラリに依存せずに保存済みの結果を取得できるようにします。

## 関連するADR

- [ADR 0002　ローカル開発環境のデータ保存方式とデータアクセス層](0002_data_storage.md) — データの保存形式と読み書きの責務を定めています。
- [ADR 0010　ローカル開発環境とコンテナ化の方針](0010_local_development_environment.md) — 依存関係の管理単位と各処理の実行環境を定めています。
- [ADR 0011　ジョブの実行インターフェースに専用CLIを採用](0011_job_cli.md) — ジョブの種類と実行条件の指定方法を定めています。
