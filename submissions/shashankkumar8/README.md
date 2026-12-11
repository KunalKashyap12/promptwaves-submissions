# Pramaan

## Participant

- **Name:** Shashank Kumar
- **GitHub:** @shashankkumar8
- **Team:** Solo
- **Teammates:** None

## Project

- **Repository:** https://github.com/shashankkumar8/Pramaan
- **Demo / video:** Not available

### Problem

Fast-moving Indian equity news is fragmented across exchange filings, regulator statements, financial press feeds, and social channels, making it easy for repeated headlines or unverified rumours to look like independent confirmation. Standard AI summaries often blend weakly sourced allegations into fluent prose and invent ungrounded numbers or probabilities. Pramaan addresses the investigation gap between seeing a market-moving claim and verifying what evidence, numeric tie-outs, and quantitative assumptions actually support it.

### Approach

Pramaan separates untrusted external text from deterministic quantitative analysis across five inspectable layers. Incoming news and user-injected market shocks pass through an input sanitizer that strips zero-width Unicode and flags prompt-injection payloads before a tool-less quarantined extraction step (`Q-LLM`), while an event-level quorum graph classifies publishers via a URL-host allowlist (requiring `quorum >= 2.0` for high-severity events and counting each host once so user-typed labels cannot spoof trust). Every claim emitted by the multi-agent debate (Bull, Bear, Macro, and Judge) is checked by a verification compiler for passage offset, quote similarity, and same-passage numeric tie-out, after which Python (`NumPy`, `pandas`, `SciPy`, `scikit-learn`) computes the 5-factor Quant Prior, Bayesian log-odds posterior updates, 1,000-path correlated Monte Carlo VaR/CVaR, and stress scenarios over live NSE `.NS` and `^NSEI` data from `yfinance` and public financial RSS feeds, paired with Gemini/Groq/OpenAI routing or a deterministic local mode and plain-English/Hindi/Hinglish explanations.

### Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, Recharts, Lucide icons, Web Speech API
- **Backend:** Python 3.12, FastAPI, Pydantic v2, Uvicorn, SQLite (session-isolated ledgers)
- **Quantitative & Verification:** NumPy, pandas, SciPy, scikit-learn (TF-IDF span matching), yfinance, feedparser, httpx
- **AI & Deployment:** Configurable `LLM_PROVIDER` (`google-genai` Gemini 2.5 Flash / Flash-Lite, Groq, OpenAI, or deterministic local mode), Docker multi-stage build, Render (`render.yaml`)
- **AI coding assistants used:** Google Antigravity (Gemini) for architecture design, full-stack implementation, and regression test scaffolding

## My contribution

I architected and built Pramaan end to end as a solo participant, intentionally rejecting a prompt-wrapper design so that all probabilities, portfolio sizing, and evidence checks execute deterministically in Python. Specifically, I designed and implemented the five-layer pipeline: the prompt-injection sanitizer and Spotlighting isolation boundary, the URL-host-verified event quorum graph that blocks single-source Tier 3 rumours and prevents unrelated stories from inflating corroboration, the SHA-256 character-offset verification compiler with same-passage numeric tie-out rejection, the Bayesian log-odds updater and 1,000-path Monte Carlo VaR paper-portfolio engine, browser-session SQLite ledger isolation, the editorial React workstation (including the live Judge Shock Control Panel, Evidence Matrix, Bayesian Waterfall, and Hindi/English audio explainer), and the regression test suite covering real shocks, rumour quarantine, injection stripping, and numeric tie-outs.

## What I learned

Building Pramaan showed me that manipulation resistance in financial AI comes from strict control-plane/data-plane architecture rather than clever system prompts alone. Designing the quorum graph and numeric tie-out compiler highlighted subtle edge cases—such as preventing user-typed source labels from bypassing Tier 3 checks, avoiding cross-host double counting, and restricting numeric validation to the exact cited passage rather than unrelated market figures. Next, I would add live article-body fetching verified against publisher domains and a larger point-in-time historical evaluation set for walk-forward calibration.
