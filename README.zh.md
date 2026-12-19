# Highworth AI — 开放模型数据

**主流 AI 模型的 worth-it 分数，一份 JSON + 一份 CSV。**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-ai-data?style=social)](https://github.com/NadirAI/highworth-ai-data/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)

本仓库是 [highworth.ai](https://highworth.ai) 背后模型数据集的公开快照 —— 一个社区评测平台
（「AI 界的烂番茄」）。与厂商基准不同，每个模型都由**真实用户用过之后的评价**打分。

> **worth-it 分数是用户口碑，不是跑分。** 它衡量的是真实用户是否给了好评，而非原始能力。

## 文件

| 文件 | 说明 |
| --- | --- |
| [`models.json`](models.json) | 全部模型（JSON 对象数组） |
| [`models.csv`](models.csv) | 同数据 CSV 版，供 Excel/pandas 用 |

## 方法（v4.1）

`worth_pct` 是**正面评价比例的贝叶斯收缩估计** —— Beta-Binomial 模型的后验均值：

```
score = (M·p₀ + pos + 0.5·mix) / (M + n)
```

- **分渠道先验**：每个社区有各自的基线（GitHub issue 约 19% 正面，Hacker News 约 56%），模型分数
  不取决于它在哪儿被讨论；GitHub issue 降权（0.3×）。
- **保守排序**：按后验保守下界（`p − 1.645·SE`）排序，而非点估计。
- `worth_votes` / `not_worth_votes` 是收缩后的分数换算成的票数刻度（10 票 = 1 条评价），
  `worth_pct = worth_votes / (worth_votes + not_worth_votes) × 100` 始终可从 CSV 复算。
- **逐字可溯源**：每条评价都是公开来源的逐字引用（附链接），绝不编造。

## 使用

```python
import json
models = json.load(open("models.json"))
top = sorted([m for m in models if m["worth_pct"]], key=lambda m: m["worth_pct"], reverse=True)[:5]
for m in top:
    print(f'{m["name"]:<24} {m["worth_pct"]:>3}%  ({m["category"]})')
```

## 许可证

数据：CC BY 4.0，使用需注明 [highworth.ai](https://highworth.ai)。

## 链接

- 网站：https://highworth.ai
- 白皮书：https://highworth.ai/whitepaper
- 方法：https://highworth.ai/methodology
- Zenodo：https://doi.org/10.5281/zenodo.24710023

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-ai-data&type=Date)](https://star-history.com/#NadirAI/highworth-ai-data&Date)
