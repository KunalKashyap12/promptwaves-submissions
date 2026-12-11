# Signal Desk

## Participant

- **Name:** Madhav Raj Gaur
- **GitHub:** @Madhavraj03
- **Team:** EDGE_TESTCASE
- **Teammates:** @Goyamjain06

## Project

- **Repository:** https://github.com/Goyamjain06/Hack2Skill
- **Demo / video:** https://www.youtube.com/watch?v=WiSEqxiTwNU

### Problem

First-time investors in India pick stocks from tips, social-media hype and headlines. AI tools can summarise markets, but most AI "research" can't be trusted: it hallucinates numbers, gives no sources, sounds confidently wrong, and is easy to fool with a planted rumour or a hidden instruction in a document. Signal Desk is a research desk on live NSE data that is sourced, honest about its own skill, and hard to manipulate. It is for education only and every trade is a paper trade.

### Approach

A multi-agent pipeline researches 12 large NSE companies on live data (Yahoo Finance prices and fundamentals, Google News, NSE filings, NSE's official MCP feed and RBI releases). A Manipulation Guard screens every item first: prompt injections are quarantined, and rumours, pump-style hype, coordinated posts and unconfirmed fraud allegations are held out. Bull, Bear and Skeptic agents then debate each company and a Judge weighs only the claims that pass a Citation Verifier, which rejects any claim whose source or numbers don't match the cited passage.

The desk commits to a testable probability that each stock beats the NIFTY 50 over the next 20 trading days, clipped to 30–70% and scored with the Brier score. A risk manager builds a paper portfolio with position, sector and cash limits and four stress tests, and an explainer describes the result in plain English or Hindi, with voice. The core rule is "the LLM proposes, code disposes": Gemini drafts arguments and explanations, while deterministic, tested code checks citations, sets probabilities and sizes positions. Judges can add any item to the feed and re-run the analysis live.

### Tech stack

- **Language:** Python 3.11 / 3.12
- **App / UI:** Streamlit, Altair, browser text-to-speech (en-IN / hi-IN)
- **Data:** pandas, NumPy, yfinance, feedparser, requests, pypdf; NSE MCP servers through a built-in MCP client; RBI and Google News RSS
- **LLM:** Google Gemini via the google-genai SDK (optional: without a key every agent runs rule-based)
- **Quality:** pytest (298 offline tests, 92% line coverage), ruff with bandit rules, mypy, pip-audit, GitHub Actions CI

## My contribution

I wrote the Signal Desk codebase together with Goyam — the agents, the orchestration, the data layer, the scoring and the risk-limited paper portfolio — and I led testing and adversarial validation, which is where the project's biggest fixes came from.

- **Attacking our own guard.** Our manipulation guard only looked strong until I attacked it myself. I rewrote our three Market Shock tests 125 different ways, and 26 of 32 reworded instruction injections and 19 of 25 reworded fraud claims got straight past our rules. Surfacing that failure rate is what forced us to rebuild the detection patterns. I kept the entire battery in the test suite (`tests/test_shock_battery.py`), along with a false-alarm check against real headlines, so the fix didn't just make the system paranoid.
- **Guardrail blast radius.** I caught the bug where our advice-language filter mangled "+13.41% returns" into nonsense. That led us to rewrite the rules so they strip forward-looking promises without touching historical figures.
- **Messy live data.** I found the crash on partial Yahoo Finance responses that broke the risk module. That led to the gap-tolerant fallback that reports which data it is showing.
- **Honest backtesting.** I ran the backtest that showed our four-week calls are close to a coin flip. We chose to report that honestly and keep the forecasts modest rather than hide it.

## What I learned

- **A safety feature you haven't attacked isn't one.** Our guard passed the original Market Shock tests, but rephrasing the same attack the way a real person would type it broke most of it. Adversarial test batteries belong in the regression suite, next to a false-positive check so the fix doesn't overcorrect.
- **Guardrails have a blast radius.** A filter meant to remove "guaranteed returns" also corrupted real historical numbers. Every safety rule needs tests for what it must leave alone, not only for what it must catch.
- **Live data fails in partial, quiet ways.** A provider rarely goes fully down; it returns gaps and short histories. Code has to tolerate that and say plainly which data it is using.
- **Measure before you claim skill.** Running the backtest changed how we presented the whole product. For first-time investors, a calibrated, modest forecast is more useful than a confident one.
