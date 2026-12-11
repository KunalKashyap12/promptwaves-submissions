# SignalDesk

## Participant
- **Name:** Mann
- **GitHub:** @Mann2029
- **Team:** Nnexora
- **Teammates:** @Lavina-Korani

## Project
- **Repository:** https://github.com/Mann2029/SignalDesk
- **Demo / video:** https://www.youtube.com/watch?v=hF64L8L3jqs

### Problem
Retail equity investors in India face noisy tips and unverified social media rumours, LLM hallucinations without passage-level proof, one-sided summaries lacking explicit invalidation triggers, and weak risk controls during sudden macro or market shocks.

### Approach
Built **SignalDesk**, a multi-agent research workflow for NSE equities that fetches live quotes, filings, financial ratios, and news in parallel; screens incoming feeds through a two-stage manipulation and prompt-injection filter with source-domain trust tiers and SSRF validation; runs a two-round debate across distinct open-weight models on Groq with a Chief Judge synthesis; verifies claims verbatim against source passages, generates plain-language briefs, and constructs a risk-capped ₹10,00,000 paper portfolio with stress tests and live Market Shock re-runs.

### Tech stack
- **Backend & API:** Python, FastAPI, Uvicorn, Pydantic
- **LLM Inference & Guardrails:** Groq API (multi-model debate & prompt guard)
- **Market & Filing Data:** `yfinance`, NSE announcements, Screener.in, Google News RSS, `pypdf`, `BeautifulSoup4`
- **Frontend & Tooling:** HTML, CSS, JavaScript, Chart.js, Docker, pytest, Ruff

## My contribution
Built the backend data ingestion and caching layer, two-stage manipulation firewall and verbatim citation verifier, two-round multi-agent debate and risk-capped ₹10,00,000 paper portfolio engine, FastAPI runtime with rate-limit fallbacks, Docker/Vercel deployment setup, and automated tests, collaborating with @Lavina-Korani on UI/UX integration, configuration, and demo preparation.

## What I learned
Grounding multi-agent financial analysis in verified passages and hard defensive checks before model inference—paired with graceful rate-limit fallbacks and strict risk limits—makes AI research workflows more reliable and auditable during live market shifts.
