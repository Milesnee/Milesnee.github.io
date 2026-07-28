---
title: "Regime Lab: How I Built a Macro Cycle Research Lab with AI Agents"
date: 2026-07-28
lastmod: 2026-07-28
description: "From AsiaWatch to Regime Lab — a global macro cycle research platform built by an indie developer using AI agents. Features a 3-path scenario model, AI-powered daily macro brief, multi-asset real-time tracking, and AI sector crowding signals."
tags: ["Regime Lab", "macro cycle", "AI agent", "quant research", "indie dev"]
categories: ["Indie Dev"]
series: ["Regime Lab Build Log"]
showToc: true
translationKey: "regimelab-ai-macro-research"
---

## Why I Built This

For the past six months, I've been studying global macro cycles.

Not the "predict tomorrow's price" kind of research — that doesn't exist. What I study is **regime identification**: what cycle phase are we in? What contradictory signals are different assets expressing? Which tail risks are priced in, and which aren't?

This requires continuously tracking a lot of data: Treasury yield curves, credit spreads, VIX, USD, gold, oil, gold/oil ratio, China A-shares, crypto, Asian indices… Each metric needs absolute value, trend direction, and historical percentile checks. Manually, that's at least 40 minutes of data cross-referencing every day.

I come from a data engineering background. I can't stand repetitive work. So I built an automated system using AI agents.

It's now live at [regimelab.ai](https://regimelab.ai).

---

## What It Does

### 1. Real-Time Macro Risk Dashboard (Trigger Board)

Four-level status monitoring across 8 core indicators — from GREEN (safe) to RED (critical trigger).

This is not a "buy/sell signal." It's a **risk perception system**: which indicators are approaching historical extremes? Which are converging, which are diverging?

Core indicators: 10Y/30Y Treasury yield, real yield, HY credit spread, VIX, term spread, breakeven inflation, USD index.

### 2. AI-Powered Daily Macro Brief

Runs every morning. Feeds the LLM 7 days of raw data points and asks it to produce a structured interpretation:

- What is the dominant market narrative right now?
- Where are the risk points?
- Which of the three ABC paths is most probable?
- What should traders/investors be watching?

Note: I'm not asking AI to predict. I'm asking it to perform **information compression + pattern recognition + framework-constrained reasoning** — condensing 100+ data points into a 5-minute read.

### 3. Three-Path Decision Model (ABC Paths)

This is my core analytical framework:

| Path | Scenario | Key Signals |
|------|----------|-------------|
| A — Peace | De-escalation → oil falls → rate hikes recede | WTI<75, VIX<15, USD weakening |
| B — Escalation | Hormuz risk → oil $105+ → rate hikes locked in | WTI>90, HY spread>3.5 |
| C — Fracture | Leverage break → gold & oil fall together → capitulation | HY spread>4.0, VIX>35, gold/oil ratio plunges |

Each path has a corresponding composite risk score (0-100) and a gold/oil ratio discriminator. The goal isn't to predict the future — it's to **identify which path we're currently on**.

### 4. Global Multi-Asset Real-Time Tracking

- **US Equities**: 11 ETFs (SPY/QQQ/SMH/etc.) with real-time quotes
- **Gold**: Live price + 5-dimensional crowding signals
- **Crude Oil**: WTI tracking + support/resistance levels
- **China A-Shares**: Shanghai/Shenzhen/CSI 300/ChiNext/STAR 50 (multi-source fallback)
- **Crypto**: BTC/ETH real-time + BTC-SPY divergence detection
- **Asian Indices**: Hang Seng/Nikkei/KOSPI/Taiwan Weighted

### 5. AI Sector Crowding Monitor

Inspired by the "every generation has its own PetroChina" phenomenon — a **triple-resonance risk model** crossing AI narrative heat × cycle essence × positioning structure.

Five-dimensional signals: Tech concentration (QQQ/SPY) → Chip crowding (SMH/QQQ) → Market breadth (QQQ/RSP equal-weight) → VIX complacency → QQQ 5-day momentum. Composite score from -10 (extreme pessimism/normal) to +10 (extreme crowding).

---

## Technical Architecture

The entire system was built by one person using AI agents (Hermes Agent + Claude Code):

| Layer | Stack | Scale |
|-------|-------|-------|
| Frontend | Vue3 + TypeScript + Vite | 13 cards + 5 shared components |
| Backend | Python (stdlib only) | 20 .py files, 13K lines |
| API | Flask + Gunicorn (port 5100) | 11 routes |
| Storage | SQLite DataBank | 58K rows macro data + historical backfill |
| AI Interpretation | Gemini 3.1 Pro → GLM-5.1 fallback | 7 validation gates |
| Eval | Custom 15-scenario × 6-dimension framework | 99.5% pass rate |
| Deployment | Nginx + Gunicorn + systemd | 2 machines (dev/prod isolated) |

Key design decisions:

- **Data quality over features**: 3-tier cache degradation (DataBank → FRED → empty series), ETF-derived yields only valid when source data ≤3 days old, auto-stale marking
- **Dual-source fallback**: A-shares 4-tier (Tongdaxin → Tencent → Eastmoney → TuShare), Treasury 3-tier (FRED → ETF → Treasury.gov)
- **LLM output governance**: 7 validation gates (hallucination detection, trend keywords, action words) + audit logging
- **Eval-driven iteration**: 15-scenario eval run after every prompt or model change, must pass 70/100 to deploy

---

## This Is Not a "Product"

Regime Lab is currently a **research tool**. I use it myself every day. If you're also tracking macro cycles, check it out.

No signup. No paywall. No push notifications. One page, refresh for the latest data.

I might add email subscriptions (daily brief) later, but I don't want this to become one of those "here's your trading signal" things. **It helps you perceive the environment. You make your own decisions.**

---

## What's Next

This is the first time I've built a complete full-stack system + deployed it using AI agents end-to-end. The process involved many pitfalls, and I've distilled a methodology:

1. How to design data pipelines for timeliness and accuracy in production
2. How to govern LLM interpretation to prevent hallucination
3. The productivity frontier of solo AI-agent-driven development

I'll expand on these in future articles — including architecture design, eval framework construction, and core principles of multi-source data governance.

If you're interested in macro cycle research or AI-agent solo development, follow this series.

Site: [regimelab.ai](https://regimelab.ai)

---

## FAQ

**Q: Why the name change from AsiaWatch to Regime Lab?**

A: "AsiaWatch" implied Asia-only, but the platform covers global multi-asset. "Regime Lab" more accurately captures the core research goal: **identifying market regimes and cycle phases**. Plus, as an independent project, it needs its own brand identity.

**Q: Where does the data come from?**

A: FRED (Federal Reserve Economic Data), Finnhub, CCXT (crypto), TuShare (A-shares), Tongdaxin (A-share real-time), Tencent Finance, Treasury.gov, CoinGecko, and more. Multi-source cross-validation.

**Q: Is the AI interpretation accurate?**

A: It's not about "accuracy." Interpretation ≠ prediction — the AI performs information compression and framework-constrained reasoning. We run 15 eval scenarios continuously, and model hallucination is intercepted through 7 validation gates. But all interpretations are for reference only, not investment advice.

**Q: Will it be monetized?**

A: No monetization plans currently. This is a personal research tool shared publicly because I believe **good tools deserve to be seen**.
