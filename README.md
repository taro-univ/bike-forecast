# シェアサイクルの予測

[要件定義書](docs/requirements.md) ｜ [開発方針とロードマップ](docs/development_plan.md) ｜ [開発Issue一覧](https://github.com/taro-univ/bike-forecast/issues)

## 開発環境

Ubuntu（WSL 2）のターミナルで、リポジトリ直下から実行する。Pythonは3.12を使う。

```bash
uv sync --locked
mkdir -p data/raw data/processed outputs tests \
  notebooks/work/01_eda notebooks/work/02_model_analysis notebooks/work/99_tmp notebooks/shared \
  docs/ml/experiments docs/data_science/decisions docs/system/decisions
```

ノートブックを開くときは、プロジェクトの `.venv/bin/python` をカーネルとして選ぶ。

## データの置き場所

取得した利用履歴は `data/raw/`、集計や変換で作ったデータは `data/processed/` に置く。出力は `outputs/` に保存する。

[Citi Bikeの利用履歴とデータの説明](https://citibikenyc.com/system-data)  
[Citi Bikeのダウンロード一覧](https://s3.amazonaws.com/tripdata/index.html)

## ノートブックと記録

作業用のノートブックは `notebooks/work/` に置く。基礎分析は `01_eda/`、モデル開発に向けた統計分析は `02_model_analysis/`、その場限りの試行は `99_tmp/` を使う。共有する加工手順や分析のノートブックは `notebooks/shared/` に置く。Gitでは `shared/` 内のノートブックを管理する。実験記録は `docs/ml/experiments/`、分析・予測の意思決定は `docs/data_science/decisions/`、システムの意思決定は `docs/system/decisions/` に置く。
