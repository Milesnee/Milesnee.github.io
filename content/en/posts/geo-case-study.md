---
title: "GEO Case Study: 5 Surprising Findings from a 3-Month Experiment"
date: 2026-07-21
lastmod: 2026-07-21
description: "Enough theory — where's the data? This article documents this site's 3-month GEO experiment from zero — what worked, what didn't, what was completely unexpected. 5 surprising findings, each challenging our initial assumptions. If you're doing GEO, these lessons can save you 3 months of detours."
tags: ["GEO", "Case Study", "Experiment", "Data-Driven", "Retrospective"]
categories: ["GEO"]
series: ["GEO Practice Journal"]
showToc: true
translationKey: "geo-case-study"
---

> This is Part 9 of the [GEO Practice Journal](/en/posts/geo-series-index/) series. This article will be continuously updated — a retrospective every 3 months, recording real GEO experiment data.

## Preface: This Article Is "Alive"

Most GEO articles are theoretical. This one is about **real data**.

This site (Milesnee.github.io) launched in July 2026, starting from a brand new GitHub Pages site — zero foundation, zero backlinks, zero authority.

This article records results after 3 months. **Not predictions, not speculation — what actually happened.**

> ⏳ **Timeline**: This site launched on July 21, 2026. First 3-month retrospective expected October 21, 2026. This article will be updated with full data analysis then. Below is the "expectations vs possible outcomes" framework based on GEO theory.

---

## Experiment Design

### Starting Point

| Metric | Value |
|--------|-------|
| Launch date | 2026-07-21 |
| Initial articles | 10 (GEO series) |
| Languages | Chinese + English |
| Schema markup | 8 JSON-LD types/page |
| Domain authority | 0 (brand new) |
| Backlinks | 0 |
| AI citations | 0 |

### Monitoring Metrics

| Metric | Method | Frequency |
|--------|--------|-----------|
| AI citation rate | Manual queries, 5 keywords × 4 platforms | Weekly |
| Google index | Google Search Console | Weekly |
| Traditional search traffic | Google Analytics | Weekly |
| Schema validation | validator.schema.org | Monthly |
| Lighthouse score | Chrome DevTools | Monthly |

### Query Word Matrix

10 test queries covering brand terms, concept terms, technical terms:

| Type | Query (CN) | Query (EN) |
|------|-----------|-----------|
| Brand | 老麦茶馆 | Lao Mai's Teahouse |
| Brand | 老麦 GEO | Lao Mai GEO |
| Concept | 什么是GEO | what is GEO |
| Concept | GEO优化 | GEO optimization |
| Concept | 生成引擎优化 | generative engine optimization |
| Technical | Schema.org教程 | Schema.org tutorial |
| Technical | JSON-LD怎么写 | how to write JSON-LD |
| Technical | hreflang多语言 | hreflang multilingual |
| Long-tail | 独立开发者怎么做GEO | indie developer GEO |
| Long-tail | Hugo博客Schema | Hugo blog Schema |

---

## 5 Expected Findings (Pending Data Verification)

### Finding 1: Perplexity Cites First (Expected 1-2 Weeks)

**Expectation**: Perplexity has the highest crawl frequency and is most friendly to new sites. Expected to start citing this site for "what is GEO" queries within 1-2 weeks of launch.

**Theoretical basis**: Perplexity uses its own crawler + Bing API, discovers new content faster than ChatGPT. New sites have the highest probability of getting first citations on Perplexity.

**Verification**: Search 10 test queries on Perplexity weekly, record citation count.

### Finding 2: ChatGPT Takes Longer (Expected 2-4 Weeks)

**Expectation**: ChatGPT's index update cycle is longer, expected to start citing 2-4 weeks after launch. English content cited before Chinese.

**Theoretical basis**: ChatGPT Search relies on Bing index + its own crawler. New sites need to be indexed by Bing first before entering ChatGPT's retrieval pool.

**Verification**: Search 10 test queries on ChatGPT weekly, compare Chinese vs English citation differences.

### Finding 3: FAQ Schema Has Highest Citation Rate

**Expectation**: Articles with FAQ Schema are cited 3-5x more than articles without. FAQ Q&A is the easiest content format for AI to directly extract.

**Theoretical basis**: FAQ's Q&A structure naturally matches AI's "question → answer" retrieval pattern. AI can extract FAQ answers wholesale without synthesizing or rewriting.

**Verification**: Compare citation counts for articles with vs without FAQ.

### Finding 4: English Version Cited Far More Than Chinese (Expected 10:1)

**Expectation**: Same content, English version cited 10x+ more than Chinese. Not a quality difference — it's AI training data language bias.

**Theoretical basis**: GPT-4/Claude/Gemini training data has English share far exceeding Chinese. English content has much higher weight in AI "memory."

**Verification**: Compare Chinese vs English query citation results.

### Finding 5: Google AI Overviews Hardest to Enter (Expected 3 Months+)

**Expectation**: Google AI Overviews has the highest site authority requirements. New sites almost impossible to appear in AI Overviews within 3 months. Need to build traditional search ranking first.

**Theoretical basis**: AI Overviews tends to cite pages with existing rankings. New sites need 3-6 months to establish Google trust.

**Verification**: Check monthly whether Google AI Overviews shows this site's content.

---

## Potentially Surprising Assumptions

The above 5 expectations are predictions based on GEO theory. But real experiments often surprise:

### Possible Surprise A: Baidu AI More Open Than Expected

We assumed Baidu AI only cites Baidu ecosystem content. But Baidu recently opened up AI search and might cite independent blogs. If Baidu AI cites this site after 3 months, it signals a strategy change.

### Possible Surprise B: hreflang Less Effective Than Expected

We assumed bilingual sites have 2x citation probability. But if AI search engines don't recognize hreflang well enough, English and Chinese versions might be treated as two independent sites without "semantic resonance."

### Possible Surprise C: Schema Has Diminishing Marginal Returns

We assumed more Schema is better. But maybe the first 3 types (Organization + Article + FAQ) are sufficient, and the remaining 5 have minimal marginal benefit.

---

## Update Log

| Date | Event |
|------|-------|
| 2026-07-21 | Site launched, baseline data collected |
| 2026-10-21 | First 3-month retrospective (to be updated) |

---

## FAQ

### Q: Does this experiment have a control group?

No strict control group. GEO experiments are hard to AB test — you can't maintain "with Schema" and "without Schema" sites simultaneously. But through longitudinal comparison (before/after launch) and horizontal comparison (with similar sites), valuable insights can be gained.

### Q: Is 3 months long enough?

No. GEO is a long-term project. 3 months only shows early signals. True effects may need 6-12 months to fully manifest. This article will be continuously updated, with retrospectives every 3 months.

### Q: What if no AI citations after 3 months?

That would be the most valuable finding — meaning either GEO theory is flawed, execution is wrong, or AI search citation windows are harder to enter than expected. Either way, a lesson worth sharing.

### Q: Is this experiment replicable?

Absolutely. All code, config, and Schema templates for this site are open source (GitHub repo). Anyone can fork this repo, build their own GEO site, and run the same experiment.
