# We analyzed 2,147 real user reviews of AI models — here's what actually matters

> Every week a new model tops a benchmark. Every week someone pays for it and finds out it's slower, dumber, or more expensive than the chart suggested. So we did the boring thing: read what users actually said after paying.

---

## The problem with benchmarks

Benchmarks measure models on someone else's curated tasks. They answer "how high can this model score on MMLU?" — not the questions that actually decide a purchase:

- Does the API hold up under a real workload?
- Does the "cheap" model turn out expensive after retries?
- Is the quality drop at the budget tier worth the savings?
- What do people who *paid* think three months in?

Launch-day enthusiasm is a terrible predictor of long-term satisfaction. A model can demo brilliantly and then fall apart the first time you ask it to refactor a real codebase.

So instead of running yet another benchmark, we collected what users themselves wrote — **verbatim, sourced, and tagged** — and turned it into one number per model: the **worth-it percentage**.

## What we did

We gathered **2,147 real reviews** of **83 mainstream AI models** from communities where people talk about what they actually use:

- **Reddit** (r/LocalLLaMA, r/ClaudeAI, r/OpenAI, r/programming, …)
- **Hacker News**
- **YouTube** creator reviews and comment sections
- **V2EX** and **Bilibili** (Chinese-language communities)
- Technical blogs and vendor forums

Every quote was stored **exactly as written**, tagged `positive` / `negative` / `mixed`, and linked back to the original thread. No paraphrasing, no invented opinions, no SEO filler.

The score itself is simple:

```
worth_pct = worth_votes / (worth_votes + not_worth_votes) × 100
```

Reviews feed the votes; the percentage is always the same formula. It's not a capability score — it's a **"was this worth paying for"** score.

## What the data shows

A few things stood out from the snapshot.

### 1. The models users rate highest are often not the ones benchmarks crown

At the time of the snapshot, the top of the worth-it leaderboard looked like this:

| Model | Worth-it | Category |
| --- | --- | --- |
| DeepSeek Harness | 76% | Agent |
| MiniMax Speech 2.8 | 73% | Audio |
| Claude Opus 5.5 | 70% | Chat |
| Qwen 3.8 Flash | 70% | Chat |
| Grok Bot | 68% | Agent |
| Hunyuan Hy4 Flash | 68% | Chat |

The pattern: **agents and budget models punch above their weight**. People don't rate a tool by its ceiling — they rate it by whether it reliably does the job they need, at a price that makes sense.

### 2. Price and worth-it are only loosely correlated

Some of the most expensive frontier models sit in the middle of the leaderboard, while cheap or free models rank near the top. Users are clearly weighing **cost-per-result**, not raw capability. A model that's 10% better but 3× the price doesn't automatically win.

### 3. Category matters more than brand

The same lab can have one model users love and one they regret. Scores within a category spread much more than scores across brands — a reminder that "which brand" is the wrong question, and "which model for my task" is the right one.

### 4. Negative reviews cluster around the same handful of issues

Across categories, complaints repeat: rate limits that hit mid-task, context compaction that silently drops work, output formatting that breaks downstream parsing, and price surprises at the budget tier. These are *operational* problems — exactly the ones benchmarks never measure.

## How to read this (honestly)

This data has limits, and we'd rather say them out loud:

- **It's sentiment, not capability.** A model can be objectively strong and still feel not worth it at its price.
- **Communities are opinionated.** Reddit and HN skew toward developers; V2EX and Bilibili add a different lens, but no sample is neutral.
- **Timing matters.** A model's reputation moves — a launch-period score can look very different three months later. The snapshot is dated for that reason.

What it *is* good for: a fast, sourced check before you commit money, and a starting point for deeper reading.

## The takeaway

If you're choosing a model, the question isn't "which one scores highest on the benchmark." It's **"which one do people like me actually keep using?"** That's a question only real usage can answer — and it's worth reading before you pay, not after.

We publish the whole dataset as open data (CC BY 4.0), so you can check our work, chart it yourself, or build on it.

- **Explore the scores:** https://highworth.ai
- **Download the dataset:** https://github.com/NadirAI/highworth-ai-data
- **Raw CSV/JSON:** https://nadirai.github.io/highworth-ai-data/

*If you've used a model, you can submit your own review — accepted reviews earn $1–50.*
