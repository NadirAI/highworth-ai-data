---
license: cc-by-4.0
language:
  - en
tags:
  - ai
  - llm
  - ai-models
  - benchmark
  - reviews
  - open-data
  - model-comparison
pretty_name: Highworth AI — Model Worth-It Scores
size_categories:
  - n<1K
task_categories:
  - text-classification
---

# Highworth AI — Model Worth-It Scores

A public snapshot of the model dataset behind [highworth.ai](https://highworth.ai) — a community review platform for AI models ("Rotten Tomatoes for AI").

Instead of vendor benchmarks, every model is scored by what real users said after actually using — and paying for — it. This dataset turns **2,147 verbatim community reviews** into one transparent **worth-it percentage** per model, across **83 mainstream AI models**.

## Why it exists

Benchmark numbers are everywhere; sourced summary data about what users actually think is not. This dataset gives researchers, writers, and builders a citable, transparent snapshot rather than anecdotal Reddit threads.

## Files

| File | Description |
| --- | --- |
| `models.json` | 83 models, one JSON object each |
| `models.csv` | Same data as CSV |

## Schema

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Model / product name |
| `slug` | string | URL slug on highworth.ai (`https://highworth.ai/models/<slug>`) |
| `category` | string | `Chat`, `Coding`, `Image`, `Video`, `Audio`, `Retrieval`, or `Agent` |
| `price` | string | Official vendor price (raw string) |
| `worth_pct` | int \| null | Worth-it percentage (0–100) |
| `worth_votes` | int | Community "worth it" votes |
| `not_worth_votes` | int | Community "not worth it" votes |
| `reviews_positive` | int | Reviews tagged positive |
| `reviews_negative` | int | Reviews tagged negative |
| `reviews_mixed` | int | Reviews tagged mixed |
| `last_updated` | string | Official release / GA date (`YYYY-MM-DD`) |
| `tags` | string | Comma-separated feature tags |

## Methodology

`worth_pct` combines two inputs:

1. **Community votes** — on-site 👍 / 👎 counts.
2. **Collected reviews** — verbatim quotes from Reddit, Hacker News, YouTube, V2EX, Bilibili, technical blogs, and vendor forums; each tagged `positive` / `negative` / `mixed` and linked to its source thread.

```
worth_pct = worth_votes / (worth_votes + not_worth_votes) × 100
```

**Not a capability benchmark.** It measures whether users considered the model worth what they paid.

## Usage

```python
import json

models = json.load(open("models.json"))

# Highest worth-it scores
top = sorted(
    [m for m in models if m["worth_pct"] is not None],
    key=lambda m: m["worth_pct"],
    reverse=True,
)[:10]

for m in top:
    print(f'{m["name"]:<24} {m["worth_pct"]:>3}%  ({m["category"]})')
```

## License

Data: **CC BY 4.0** — attribution to [highworth.ai](https://highworth.ai) required.

## Links

- Website: https://highworth.ai
- Leaderboard: https://highworth.ai/models
- Methodology: https://highworth.ai/methodology
- Source repo: https://github.com/NadirAI/highworth-ai-data
