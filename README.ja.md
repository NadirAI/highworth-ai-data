# Highworth AI — オープンモデルデータ

**主要 AI モデルの worth-it スコア（JSON + CSV）**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-ai-data?style=social)](https://github.com/NadirAI/highworth-ai-data/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)

[highworth.ai](https://highworth.ai)（「AI 界の Rotten Tomatoes」）のモデルデータセットの公開スナップショットです。
ベンダーのベンチマークではなく、**実際に使ったユーザーの評価**でモデルを採点します。

> **worth-it スコアはユーザーの口コミであり、ベンチマークではありません。**

## ファイル

- [`models.json`](models.json) — 全モデル（JSON 配列）
- [`models.csv`](models.csv) — 同データの CSV 版

## 手法（v4.1）

`worth_pct` はポジティブ評価割合のベイズ縮小推定値（Beta-Binomial モデルの事後平均）：

```
score = (M·p₀ + pos + 0.5·mix) / (M + n)
```

- **チャネル別事前分布**（GitHub issue 約 19% ポジティブ、Hacker News 約 56%）、GitHub issue は 0.3× に減重。
- **保守的順位付け**（`p − 1.645·SE`）。
- `worth_pct = worth_votes / (worth_votes + not_worth_votes) × 100` は CSV から再現可能。
- 評価はすべて逐語・出典付き（捏造なし）。

## ライセンス

CC BY 4.0 — 使用時は [highworth.ai](https://highworth.ai) への帰属が必要です。

## リンク

- サイト: https://highworth.ai · ホワイトペーパー: https://highworth.ai/whitepaper
- Zenodo: https://doi.org/10.5281/zenodo.24710023

## Star 履歴

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-ai-data&type=Date)](https://star-history.com/#NadirAI/highworth-ai-data&Date)
