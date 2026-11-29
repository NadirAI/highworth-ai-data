# Highworth AI — Open Model Data

**Worth-it scores for mainstream AI models, in one JSON and one CSV.**

This repository is a public snapshot of the model dataset behind [highworth.ai](https://highworth.ai) — a community review platform for AI models ("Rotten Tomatoes for AI"). Instead of vendor benchmarks, every model is scored by what real users said after actually using — and paying for — it.

**Why publish it?** Benchmark numbers are everywhere; sourced summary data about what users actually think is not. We publish our snapshot so researchers, writers, and builders can quote it, chart it, or check it.

---

## Files

| File | Description |
| --- | --- |
| [`models.json`](models.json) | All models, one JSON object each |
| [`models.csv`](models.csv) | Same data as CSV, for spreadsheets and pandas |

---

## Data dictionary

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Model / product name |
| `slug` | string | URL slug on highworth.ai (`https://highworth.ai/models/<slug>`) |
| `category` | string | One of `Chat`, `Coding`, `Image`, `Video`, `Audio`, `Retrieval`, `Agent` |
| `price` | string | Current official price as published by the vendor (raw string) |
| `worth_pct` | integer \| null | Worth-it percentage (0–100), or `null` if not enough data |
| `worth_votes` | integer | Community votes for "worth it" |
| `not_worth_votes` | integer | Community votes for "not worth it" |
| `reviews_positive` | integer | Collected reviews tagged positive |
| `reviews_negative` | integer | Collected reviews tagged negative |
| `reviews_mixed` | integer | Collected reviews tagged mixed |
| `last_updated` | string | Official release / general-availability date (ISO `YYYY-MM-DD`) |
| `tags` | string | Comma-separated feature tags |

---

## Methodology

`worth_pct` is computed from two inputs:

1. **Community votes** — the on-site 👍 / 👎 votes (`worth_votes` + `not_worth_votes`).
2. **Collected reviews** — verbatim quotes from Reddit, Hacker News, YouTube, V2EX, Bilibili, technical blogs, and vendor forums. Each quote is tagged `positive`, `negative`, or `mixed` and kept with a link back to the original thread.

The percentage is essentially:

```
worth_pct = worth_votes / (worth_votes + not_worth_votes) * 100
```

Reviews feed the vote counts; the published percentage is always the same formula, so anyone can audit it.

**What the data is not:** it is not a benchmark. It does not measure raw model capability — it measures whether users considered the model worth what they paid.

---

## Quick start

```python
import json

models = json.load(open("models.json"))

# Top 5 by worth-it score
top = sorted(
    [m for m in models if m["worth_pct"] is not None],
    key=lambda m: m["worth_pct"],
    reverse=True,
)[:5]

for m in top:
    print(f'{m["name"]:<24} {m["worth_pct"]:>3}%  ({m["category"]})')
```

```python
# Cheapest models first (very rough — price is a raw string)
for m in models:
    if "Free" in m["price"]:
        print(m["name"], "—", m["price"])
```

---

## Coverage

Mainstream AI models and agents across seven categories: **Chat, Coding, Image, Video, Audio, Retrieval, Agent**. The list is deliberately curated — models people actually use, not everything ever announced.

---

## Update cadence

The live site updates its leaderboard weekly and collects new reviews daily. This repository is refreshed as a snapshot; see the latest commit date for the current snapshot.

---

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, chart it, quote it — attribution to [highworth.ai](https://highworth.ai) required.

---

## Links

- **Website:** https://highworth.ai
- **Model leaderboard:** https://highworth.ai/models
- **Compare any 2–4 models:** https://highworth.ai/compare
- **Methodology:** https://highworth.ai/methodology
- **Write a review:** https://highworth.ai/submit
