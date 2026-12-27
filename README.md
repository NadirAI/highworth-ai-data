# Highworth AI — Open Model Data

**Worth-it scores for mainstream AI models, in one JSON and one CSV.**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-ai-data?style=social)](https://github.com/NadirAI/highworth-ai-data/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)
[![Models](https://img.shields.io/badge/models-131-7c3aed.svg)](#files)
[![Languages](https://img.shields.io/badge/readme-4-7c3aed.svg)](#other-languages)

This repository is a public snapshot of the model dataset behind [highworth.ai](https://highworth.ai) — a
community review platform for AI models ("Rotten Tomatoes for AI"). Instead of vendor benchmarks, every
model is scored by **what real users said after actually using it**.

**Why publish it?** Benchmark numbers are everywhere; sourced summary data about what users actually think
is not. We publish our snapshot so researchers, writers, and builders can quote it, chart it, or check it.

> **The worth-it score is user word-of-mouth, not a benchmark.** It measures whether real users gave a
> model a positive review — not raw capability.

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
| `worth_votes` | integer | Shrunk vote-scale count for "worth it" (10 votes = 1 review) |
| `not_worth_votes` | integer | Shrunk vote-scale count for "not worth it" |
| `review_count` | integer | Collected reviews across all sources |
| `input_price_usd` | number \| null | Token input price in USD (null for non-token pricing) |
| `output_price_usd` | number \| null | Token output price in USD |
| `context_window` | integer \| null | Context window in tokens |
| `released` | string | Official release / general-availability date (ISO `YYYY-MM-DD`) |
| `tags` | string | Comma-separated feature tags |
| `description` | string | One-line description |
| `url` | string | Model page on highworth.ai |

---

## Methodology (v4.1)

`worth_pct` is the **Bayesian-shrunk share of positive reviews** — the posterior mean of a Beta-Binomial
model:

```
score = (M·p₀ + pos + 0.5·mix) / (M + n)
```

- **Per-channel priors** — each community has its own base rate (GitHub issues run ~19% positive, Hacker
  News ~56%), so a model's score doesn't depend on where it happens to be discussed. GitHub issues are
  downweighted (0.3×) because a bug tracker samples the unhappy, not the average user.
- **Conservative ordering** — the leaderboard ranks by a conservative lower bound (`p − 1.645·SE`), not the
  point estimate, so a handful of enthusiastic reviews can't own the top spot.
- `worth_votes` / `not_worth_votes` are the shrunk score expressed on a vote scale (10 votes = 1 review).
  `worth_pct = worth_votes / (worth_votes + not_worth_votes) × 100` is always reproducible from the CSV.
- **Reviews are verbatim and attributable** — every stored evaluation is a verbatim quote from a public
  source (Reddit, Hacker News, V2EX, Zhihu, YouTube, Bilibili, GitHub, vendor forums, …) with a link where
  one exists. Nothing is fabricated.

**What the data is not:** it is not a benchmark. It does not measure raw model capability — it measures
whether real users found the model worth using. A model can top a leaderboard and still frustrate its users.

---

## Usage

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

---

## Coverage

Mainstream AI models and agents across seven categories: **Chat, Coding, Image, Video, Audio, Retrieval,
Agent**. The list is deliberately curated — models people actually use, not everything ever announced.

---

## Update cadence

The live site updates its leaderboard weekly and collects new reviews daily. This repository is refreshed
as a snapshot; see the latest commit date for the current snapshot.

---

## License

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use it, chart it, quote it — attribution
to [highworth.ai](https://highworth.ai) required.

---

## Links

- **Website:** https://highworth.ai
- **Model leaderboard:** https://highworth.ai/models
- **Whitepaper:** https://highworth.ai/whitepaper
- **Methodology:** https://highworth.ai/methodology
- **Dataset on Zenodo:** https://doi.org/10.5281/zenodo.24710023

## Other languages

- [中文](README.zh.md) · [日本語](README.ja.md) · [العربية](README.ar.md)

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-ai-data&type=Date)](https://star-history.com/#NadirAI/highworth-ai-data&Date)

## Quarterly report

- Q4 2026: https://highworth.ai/en/reports/q4-2026
