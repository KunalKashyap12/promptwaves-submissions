## Participant
- Name: Lavina
- GitHub: @Lavina-korani
- Team: Nnexora
- Teammates: @Mann2029

## Project
- Repository: https://github.com/Mann2029/SignalDesk
- Demo / video: https://www.youtube.com/watch?v=hF64L8L3jqs

## Problem
Retail equity investors in India face noisy tips and unverified social media rumours, LLM hallucinations without passage-level proof, one-sided summaries lacking explicit invalidation triggers, and weak risk controls during sudden macro or market shocks.

## Approach
Built **SignalDesk**, a multi-agent research workflow for NSE equities that fetches live quotes, filings, financial ratios, and news in parallel; screens incoming feeds through a two-stage manipulation and prompt-injection filter with source-domain trust tiers and SSRF validation; runs a two-round debate across distinct open-weight models on Groq with a Chief Judge synthesis; verifies claims verbatim against source passages; generates plain-language briefs (including Hindi and Gujarati options with speech playback); and constructs a risk-capped ₹10,00,000 paper portfolio with stress tests and live Market Shock re-runs.

## Tech stack
- **Frontend & UI/UX:** HTML, CSS, JavaScript, Chart.js
- **Configuration & Backend:** Python, FastAPI, Uvicorn, Pydantic
- **LLM Inference & Guardrails:** Groq API (multi-model debate & prompt guard)
- **Market & Filing Data:** `yfinance`, NSE announcements, Screener.in, Google News RSS, `pypdf`, `BeautifulSoup4`
- **Tooling & Deployment:** Docker, pytest, Ruff

## My contribution
Led the frontend styling, UI/UX design, and shared `config.py` configuration—shaping the dashboard layout, charts, passage citation inspector, multilingual investor briefs (English, Hindi, and Gujarati) with audio support, Market Shock Lab controls, and centralized configuration constants while collaborating with @Mann2029 on backend integration, testing, and demo preparation.

## What I learned
Pairing clear, jargon-free UI/UX—such as visible source passages, shock deltas, and educational disclaimers—with clean centralized configuration makes complex multi-agent financial outputs much easier for retail investors to inspect and trust.
