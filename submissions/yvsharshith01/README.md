# SENTINEL AI

## Participant
- **Name:** Yalamarthi Viswa Sri Harshith
- **GitHub:** @yvsharshith01
- **Team:** Codeblooded_02


## Project
- **Repository:** https://github.com/yvsharshith01/sentinel-ai-promptwaves
- **Demo / video:** https://youtu.be/-BdXPrYRWQ0\

### Problem
Retail investors in India often rely on unverified social media tips, sensational headlines, and opaque AI summaries that hallucinate numbers, lack source citations, and can be steered by planted rumours or hidden prompt injections. Our goal was to build an autonomous multi-agent equity research desk for Indian NSE stocks that grounds every claim in verifiable passages, resists adversarial manipulation, manages portfolio risk, and explains decisions clearly to first-time investors.

### Approach
SENTINEL AI runs a five-stage multi-agent pipeline over live NSE market telemetry (crumb-free Yahoo Finance v8 Chart API with `yfinance` fallback for `.NS` tickers and `^NSEI`), live Google News India RSS feeds, and PyMuPDF document uploads. First, a deterministic Security Sentinel scans and sanitizes every document for zero-width Unicode smuggling, HTML comment injections, Base64 payloads, prompt-override directives, and unverified hype/rumours before anything reaches the BM25 passage retriever. Next, Research Evidence, Bull Strategist, and Bear Risk Challenger agents stream an adversarial debate over SSE using structured JSON outputs (`Groq` / `Gemini` free-tier LLMs with automatic deterministic grounded fallback), while a calibrated `scikit-learn` logistic model commits to a 4-week directional probability against NIFTY 50. Finally, a Judge & Citation Verifier enforces an Evidence-or-Reject gate (dropping any unsourced or quarantined claim), constructs a ₹10,00,000 simulated paper portfolio capped at 20% position, 35% sector, 15% cash buffer, and 10% stress drawdown limits, and delivers an English and Hindi plain-language brief with voice readout.

### Tech stack
Python, FastAPI, Uvicorn, Pydantic v2, SQLite, scikit-learn, Pandas, NumPy, PyMuPDF, yfinance, Yahoo Finance v8 Chart API, Google News RSS, Groq / Gemini Free Tier APIs, React 19, TypeScript, Tailwind CSS v4, Vite, Docker

## My contribution
I designed and implemented the end-to-end SENTINEL AI architecture, including the multi-layer pre-retrieval Prompt-Injection and Manipulation Shield, the BM25 passage indexer and Evidence-or-Reject citation verifier, the 5-agent SSE orchestration pipeline, the `scikit-learn` quantitative probability calibrator, and the risk-constrained paper portfolio stress tester. I also built the custom frosted-glass React intelligence desk featuring the Executive Summary, zero-jargon Visual Signals infographics, Live Market Shock injector, Click-to-Verify citation inspector, automated pytest suite, and Docker deployment on Render.

## What I learned
Deploying to live cloud infrastructure exposed real-world edge cases that local testing missed—specifically Yahoo Finance returning `401 Invalid Crumb` errors on shared cloud IPs and model ID mismatches (`404`) on external LLM endpoints—which led me to build a crumb-free v8 chart loader, dynamic Groq model fallback discovery, and deterministic grounded synthesis. I also learned that enforcing citation verification and prompt-injection quarantine programmatically in Python, rather than relying purely on LLM system prompts, is essential for reliable manipulation resistance. Next, I would integrate official NSE/BSE corporate filing PDFs with vector embeddings and historical walk-forward backtesting of the probability calibration model.
