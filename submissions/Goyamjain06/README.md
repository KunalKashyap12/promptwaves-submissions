# Signal Desk

## Participant

- **Name:** Goyam Jain
- **GitHub:** @Goyamjain06
- **Team:** EDGE_TESTCASE
- **Teammates:** Madhav Gaur (Devfolio @madhav__03)

## Project

- **Repository:** https://github.com/Goyamjain06/Hack2Skill
- **Demo / video:** https://www.youtube.com/watch?v=WiSEqxiTwNU

### Problem

First-time Indian investors are surrounded by tips, hype and confident predictions, but rarely get research that shows its sources, admits uncertainty or can be checked later. Signal Desk is an AI research desk on live NSE data that gives a cited, falsifiable view on a stock and is honest about how much skill the forecast really has. It is for education only and uses paper trades only.

### Approach

Signal Desk is a multi-agent research desk built on three design constraints:

1. **Adversarial by construction.** Agents research prices, fundamentals, news, NSE filings and RBI releases. A Bull, a Bear and a Skeptic are rewarded for disagreeing, and a Judge resolves the debate.
2. **Falsifiable output.** The desk must commit to a probability that a stock beats the NIFTY 50 over four weeks, clamped to 30–70%. Forecasts are scored with the Brier score, and the backtest is reported even when it is unflattering.
3. **Untrusted input stays untrusted.** Fetched news, filings and uploads are treated as data, never as instructions.

On top of this, every claim is cited and every number is checked against its source (no source, no claim). Instructions aimed at the model are quarantined, rumours and hype are held out, and fraud allegations need confirmation however they are worded. The desk builds a risk-limited paper portfolio with stress tests and a 60-day walk-forward replay, and explains its reasoning in English and Hindi, with voice and light/dark mode. Judges can add any item (typed, pasted, or a .txt/.pdf upload) and see the verdict, the reason, and which forecasts moved.

### Tech stack

- **Language:** Python (3.11 / 3.12 in CI)
- **App / UI:** Streamlit, Altair for charts, browser text-to-speech for en-IN / hi-IN voice output
- **Data and compute:** pandas, NumPy, feedparser, requests, pypdf
- **LLM:** Google Gemini via the google-genai SDK (default `gemini-3.5-flash-lite`, fallback `gemini-3.5-flash`, overridable with `GEMINI_MODEL`). Gemini is optional: without a key, every agent runs rule-based.
- **Data sources:** Yahoo Finance via yfinance (NSE prices, NIFTY 50 index, fundamentals, ticker news); Google News RSS, India edition (last 30 days of headlines); NSE corporate announcements via the public website API (best effort, often blocked from cloud hosts); Reserve Bank of India press-release RSS; NSE official MCP servers at mcp.nseindia.in for price cross-check and corporate actions, queried through a built-in MCP client (JSON-RPC over Streamable HTTP)
- **Dev and quality tooling:** ruff (with bandit security rules), mypy, pytest with pytest-cov, pip-audit, GitHub Actions for CI

## My contribution

The idea for Signal Desk was mine: the real problem for first-time Indian investors is confident, unverifiable AI research, and the answer is a system that scores itself.

I designed the full system architecture:

- **The debate:** Bull vs Bear vs Skeptic with a Judge agent, so no single framing goes unchallenged.
- **The falsifiable-forecast layer:** probability of beating the NIFTY 50 over four weeks, clamped between 30% and 70%, Brier-scored, with a 60-day walk-forward replay.
- **The trust boundary:** fetched news, filings and uploads are treated strictly as data and never as instruction, with quarantine and confirmation gates.
- **The evidence rule:** every claim cited, every number verified against its source.

Madhav and I wrote the codebase together: agents, orchestration, data layer, scoring and the risk-limited paper portfolio.

Madhav Gaur led testing and adversarial validation. He rewrote our three Market Shock tests 125 different ways to attack our own guard (26 of 32 reworded instruction injections and 19 of 25 reworded fraud claims got through), and built the regression battery into the test suite with a false-alarm check on real headlines. He caught the guardrail blast-radius bug where our advice-language filter corrupted "+13.41% returns", and the crash on partial Yahoo data that broke the risk module. He also ran the backtest that showed four-week calls are close to a coin flip, which is why the desk now reports that and keeps its forecasts modest.

## What I learned

What didn't work at first, and how we fixed it:

- **Our guard only looked strong until we attacked it ourselves.** We rewrote the three Market Shock tests 125 ways: 26 of 32 reworded instruction injections and 19 of 25 reworded fraud claims got past. We rebuilt the patterns and kept the whole battery in the test suite, with a false-alarm check on real headlines.
- **Every stock looked like a winner.** The first version rated all 12 stocks "Outperform". The target was relative to the index but the evidence was not, so we now measure signals against the index and centre evidence across stocks.
- **Our own safety filter corrupted a number.** The advice-language guardrail mangled "+13.41% returns". We rewrote the rules to strip forward-looking promises without touching historical figures.
- **Live data is messy.** Partial Yahoo responses crashed the risk module. It now survives gaps, falls back to the last good fetch, and states which data it is showing.
- **Being honest about skill.** The backtest shows four-week calls are close to a coin flip, so the desk reports that and keeps its forecasts modest.

The main lessons: a safety feature you haven't attacked yourself isn't one. Forcing a scored, falsifiable number changes model behaviour more than any "be accurate" prompting. Guardrails have a blast radius and need their own regression tests. For first-time investors, calibrated modesty is the product.
