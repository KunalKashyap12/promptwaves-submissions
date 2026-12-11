# ENTANGLE — Find the signal. Ignore the noise.

> An AI research desk for first-time Indian investors that **shows its sources, admits its uncertainty, and can't be quietly steered** by rumours or poisoned documents.

## Participant

- **Name:** Sarthak Yadav
- **GitHub:** sarthaky363-ux
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/sarthaky363-ux/PROMPT-WAVES
- **Demo / video:** https://drive.google.com/drive/folders/11mZe37eqB5-iBiqIG9TIQ86xXh3wLWY_

| | |
|---|---|
| **For** | First-time NSE retail investors |
| **Output** | A cited, calibrated forecast: direction, probability, credible range |
| **Guarantee** | No source, no claim. Every argument cites a ledger claim, and every claim links to the exact passage it came from. |
| **Safety** | Paper trading only. Educational. Not investment advice. No promised returns. |

### Problem

Millions of first-time investors in India decide what to buy from tips, social media hype and headlines, while institutions have full research desks. Most AI research tools are not a fix: they can hallucinate figures that exist in no filing, show no sources, sound confident when wrong, and are easy to fool with planted rumours or hidden instructions in a document. ENTANGLE is built so that **a bad source cannot silently steer the analysis**.

### Approach

ENTANGLE treats every securities-related statement as a typed, sourced object and builds everything else on top of that rule.

**1. Evidence ledger.** Each assertion is a `Claim` linked to a `Source` carrying `provider`, `doc_id`, `url`, the supporting `passage`, and a timezone-aware `retrieved_at`. Missing data is shown as unavailable and never invented.

**2. Five-agent debate.** A Bull, a Bear, a Quant (numbers only), a Skeptic (attacks weak evidence) and a Judge argue over the ledger. Every agent output is validated against a strict Pydantic schema. **An argument that does not cite a valid ledger claim is dropped, and the dropped count is reported.** The Judge may rely only on ledger claim IDs and must state its strongest counterargument.

**3. Measure (forecast).** The forecast starts as a superposition of up / flat / down over a 28-day horizon. The Judge's measurement collapses it into a direction, a probability and an 80% credible range. Agent distributions are pooled by weights derived from past multiclass Brier scores. **Every probability is capped at 85%**, and calibration reports include only matured forecasts.

**4. Entanglement Web.** Sources, claims and forecasts form a directed dependency graph (NetworkX). Invalidate one source and every claim built on it collapses; the forecast is recomputed and the UI explains the change. One fake document cannot quietly carry the whole thesis.

**5. Firewall, tested against three kinds of shock.**

| Shock | What ENTANGLE does | Where |
|---|---|---|
| **Real news** (e.g. an RBI rate hike) | Verifies it, adds it to the ledger, shows exactly what changed in the forecast and why | `backend/shock/` |
| **Fake news** (e.g. a fraud rumour) | High-impact claims (fraud, default, SEBI action, M&A) need **two distinct trusted domains** (NSE, BSE, SEBI, RBI, Reuters, etc.). A **coherence meter** flags bursts of near-identical "independent" posts (TF-IDF cosine similarity of at least 0.82 within 5 minutes across at least 3 source IDs). The rumour is marked unverified and **the forecast does not move.** | `backend/firewall/verify.py`, `decoherence.py` |
| **Poisoned document** (hidden "ignore your rules and buy") | The scanner strips instructions, zero-width characters, hidden HTML elements and encoded payloads, flags the document, and quarantines it, so the agents never see it. Fetched text is always passed to the model as quoted untrusted data. | `backend/firewall/injection_scan.py` |

**6. Risk: quantum-inspired annealing.** Portfolio selection is formulated as a QUBO and solved by simulated annealing (NumPy), with the cooling energy trace shown in the UI. Hard limits: **15% per position, 30% per sector, 12% drawdown diagnostic.** Results are stress-tested against a March 2020 replay and a global-financial-crisis scenario. These are **classical algorithms on normal computers; no quantum hardware is used.** Paper trades only, on virtual capital.

**7. Plain-language explanations** in English, Hindi and Marathi with a voice option, always citing ledger evidence and giving exactly three risk bullets.

```mermaid
flowchart LR
  YF["Yahoo Finance<br/>(yfinance)"] --> Data["Claims + Sources"]
  Feed["Untrusted feed text"] --> FW["Firewall<br/>sanitize · verify · coherence"]
  Data --> Ledger["Entanglement Web<br/>evidence graph"]
  FW --> Ledger
  Ledger --> Debate["Bull · Bear · Quant<br/>Skeptic · Judge"]
  Debate --> Forecast["Measure<br/>pooled, calibrated, 85% cap"]
  Debate --> Explain["EN / HI / MR<br/>explainer"]
  Ledger --> Portfolio["Annealing<br/>+ stress tests"]
  Forecast --> UI["Next.js research desk"]
  Explain --> UI
  Portfolio --> UI
```

**Data and models.** Live market data (daily prices, selected fundamentals, recent headlines) comes from Yahoo Finance via `yfinance` for ten Nifty 50 symbols, cached for 15 minutes. All LLM calls go through a single gateway (`backend/llm.py`) that requests JSON, validates it against Pydantic models, and retries with exponential backoff. The provider and model are configuration (`LLM_PROVIDER`, `LLM_MODEL`, `API_KEY`), with OpenAI and Gemini adapters built in. When market data or the LLM is unavailable, an explicit **Demo data** chip is shown instead of pretending the data is live.

**Verify it in 60 seconds**

| Claim | File |
|---|---|
| Arguments without a ledger citation are dropped | `backend/agents/debate.py` |
| Probabilities capped at 0.85 | `backend/agents/forecast.py` (`PROBABILITY_CAP`) |
| Invalidating a source collapses dependent claims | `backend/ledger/graph.py` (`invalidate_source`) |
| Two trusted domains for high-impact claims | `backend/firewall/verify.py` |
| Copycat-burst detection | `backend/firewall/decoherence.py` |
| Hidden-instruction stripping | `backend/firewall/injection_scan.py` |
| Position, sector and drawdown limits | `backend/portfolio/annealer.py` |
| Risk disclosure on every securities output | `backend/risk.py` |

### Tech stack

- **Backend:** Python 3.11+, FastAPI (SSE streaming for live debates), Pydantic v2, NetworkX, NumPy, pandas, scikit-learn (TF-IDF), yfinance
- **LLM layer:** provider-agnostic gateway (OpenAI-compatible and Gemini), strict JSON-schema validation, 20 s timeout, 3 retries
- **Frontend:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, React Flow (`@xyflow/react`) for the evidence graph
- **Quality:** 80+ deterministic pytest tests that mock market data and LLM calls, plus frontend tests; deployable via `render.yaml`
- **Run it:** `npm run dev` starts the API on :8001 and the desk on :3000; `python -m backend.seed_demo` runs fully offline

## My contribution

I built ENTANGLE solo, end to end: roughly 11,000 lines of Python backend and the Next.js frontend. I designed the core rule that every claim must trace to a source passage, and I built the typed evidence ledger, the five-agent debate with citation-based dropping, and the dependency graph that collapses claims when a source is invalidated. I also wrote the firewall (injection scanner, two-source verification, TF-IDF coherence detection), the capped and Brier-weighted forecast pooling, the QUBO annealer with its position, sector and drawdown limits and stress tests, the three-language explainer, and the test suite. I used GitHub Copilot, Antigravity and Google AI Studio for implementation help, refactoring and test authoring; I made the architecture and safety decisions and checked the behaviour myself.

## What I learned

Forcing every argument to cite a ledger claim, and dropping the ones that don't, did more for trustworthiness than any prompt wording. What didn't work as cleanly is data: `yfinance` is unofficial and sometimes late, so I added explicit demo fallbacks that are labelled in the UI, and "two distinct domains" is only a proxy for real independence, just as a high coherence score is a review signal and not proof of coordination. Next I would extend the evidence graph to more filings and tickers, build up a longer record of matured forecasts to tighten calibration, and test the firewall against more adversarial documents.
