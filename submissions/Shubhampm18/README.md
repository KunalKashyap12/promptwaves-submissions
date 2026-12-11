# Stock Signal Desk

## Participant
- **Name:** Shubham Malik
- **GitHub:** @Shubhampm18
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/Shubhampm18/stock-signal-desk
- **Demo / video:** https://drive.google.com/file/d/1h8voOjpeKi7RGbX47NedCcrvpNSR-Q4B/view?usp=sharing

### Problem
AI research assistants for investing hallucinate numbers, present unsourced
claims as fact, and can be quietly steered by planted rumours. A retail
investor cannot check what such a tool actually read or why it reached a
conclusion. Stock Signal Desk only makes claims it can cite, rejects
manipulation attempts loudly, and returns an explicit "no call" when
evidence is too thin.

### Approach
A pipeline ingests NSE prices via yfinance and RSS news from Economic Times
and Moneycontrol, falling back to clearly labelled synthetic fixtures when
feeds yield nothing. Every item passes two-layer screening: deterministic
rules first (injection phrases, invisible unicode, hype words, fraud claims
without a named source), then one NVIDIA NIM classifier call clamped so it
can never whitelist a hard rule. Quarantined items are stored for audit and
excluded from debate. Bull, bear, and a deterministic quant agent argue over
verbatim passages; a judge agent may select only claims that validate
against the SQLite evidence store via Pydantic models, substitutes a clean
no_call when validation fails, and commits a direction with probability
over a 4-week horizon. A non-LLM risk module sizes trades with half-Kelly
conviction under 10 percent position and 30 percent sector caps, a drawdown
stop, and three stress tests (rate hike, largest single-stock drop, broad
index drop). A session paper book applies decisions atomically, and a
Streamlit UI exposes the debate desk, an evidence audit where you add an
item and re-run the debate, and a portfolio editor. Education and paper
trading only — **not investment advice**; forecasts are probabilistic and
promise no returns.

### Tech stack
Python, Streamlit, Pydantic v2, SQLite, LangChain OpenAI-compatible client
on NVIDIA NIM (model `nvidia/nemotron-3.5-lightning-30b-a3b`), yfinance,
feedparser, requests, python-dotenv, uv, pytest.

AI coding assistant disclosure: opencode assisted with scaffolding and
debugging, as disclosed in the repository README. All code was reviewed,
integrated, run and tested by me.

## My contribution
I built the news ingestion path with bounded timeouts (a 10 second RSS
fetch and a 60 second classifier timeout with a single SDK retry), the
deterministic risk module covering Kelly-scaled sizing, position and sector
caps, the drawdown stop and stress tests, and the session paper book that
applies risk decisions atomically with an IST-stamped trade log. I wrote
their test suites, which caught a real floating-point rounding bug in sell
sizing that I then fixed.

## What I learned
Enforcing constraints in code beats prompting for them: validators that
drop uncited claims are stronger than any instruction to cite sources.
Keeping quarantined items instead of deleting them turned moderation into
an auditable trail. Most useful, my own tests caught subtle bugs before
submission, which convinced me to write the test first next time.
