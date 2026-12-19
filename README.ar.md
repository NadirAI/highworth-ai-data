# Highworth AI — بيانات النماذج المفتوحة

**درجات worth-it لنماذج الذكاء الاصطناعي الشائعة (JSON + CSV)**

[![GitHub stars](https://img.shields.io/github/stars/NadirAI/highworth-ai-data?style=social)](https://github.com/NadirAI/highworth-ai-data/stargazers)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24710023.svg)](https://doi.org/10.5281/zenodo.24710023)

هذه لقطة عامة لمجموعة بيانات النماذج خلف [highworth.ai](https://highworth.ai) — منصة تقييم مجتمعية
(«Rotten Tomatoes للذكاء الاصطناعي»). بدلًا من معايير البائعين، يُقيَّم كل نموذج بما قاله
**المستخدمون الحقيقيون بعد استخدامه فعليًا**.

> **درجة worth-it هي سمعة المستخدمين، وليست معيارًا.**

## الملفات

- [`models.json`](models.json) — كل النماذج (مصفوفة JSON)
- [`models.csv`](models.csv) — نفس البيانات بصيغة CSV

## المنهجية (v4.1)

`worth_pct` هو التقدير المنكمش بايزيًا لنسبة المراجعات الإيجابية (المتوسط اللاحق لنموذج بيتا-ثنائي الحدين):

```
score = (M·p₀ + pos + 0.5·mix) / (M + n)
```

- **تقديرات قبلية لكل قناة** (مشكلات GitHub إيجابية بنحو 19%، وHacker News بنحو 56%)، مع تخفيض وزن GitHub إلى 0.3×.
- **ترتيب محافظ** (`p − 1.645·SE`).
- `worth_pct = worth_votes / (worth_votes + not_worth_votes) × 100` قابل لإعادة الحساب من CSV.
- التقييمات كلها اقتباسات حرفية منسوبة (لا شيء مُلفَّق).

## الترخيص

CC BY 4.0 — يتطلب الاستخدام الإسناد إلى [highworth.ai](https://highworth.ai).

## روابط

- الموقع: https://highworth.ai · الورقة البيضاء: https://highworth.ai/whitepaper
- Zenodo: https://doi.org/10.5281/zenodo.24710023

## سجل النجوم (Star history)

[![Star History Chart](https://api.star-history.com/svg?repos=NadirAI/highworth-ai-data&type=Date)](https://star-history.com/#NadirAI/highworth-ai-data&Date)
