# Veritas
**Indian Equity (NSE) Research & Practice Portfolio Desk for Indian Investors**

## Participant
- **Name:** Aarush Pathak
- **GitHub:** @qonstellations
- **Team:** Solo
- **Teammates:** None
  
## Project
- **Repository:** [https://github.com/qonstellations/Veritas](https://github.com/qonstellations/Veritas)
- **Demo / video:** [https://youtu.be/wsa4IiH9STE](https://youtu.be/wsa4IiH9STE)
  
### Problem
Everyday retail, naive and first time investors often avoid or struggle with investing mainly for two reasons - firstly, money is a valuable resource and one is always very conscious while spending it, and the second being that the existing financial market is too saturated with data and is very overwhelming.
Users are expected to know frequently used tools, and the tools themselves - they always hide the research leaving behind a black box which makes the user dependent on them instead of actually learning about the techniques used in the market.
Veritas aims to solve this very problem - the knowledge gap between first-time investors and seasoned experts. Rather than focusing on fancy over-engineering, I set out to solve this barrier - making the stock market accessible for non-experts, while keeping everything transparent.

### Approach
VERITAS splits the work between deterministic Python math (computing returns, Nifty 50 spreads, volatility, and capped ₹10L position weights strictly before the cutoff date) and an adversarial 4-seat debate loop built with asyncio and OpenAI-compatible LLMs.
Live NSE quotes, V3 candles, fundamentals, and corporate news come from the read-only Upstox API with yfinance fallback, paired with monthly sharded Google News RSS, ET/Livemint/RBI feeds, and curated NSE/BSE filings.
A sanitizer and citation verifier quarantine unverified rumors and prompt injections before the Chair combines the math baseline with a bounded materiality shift (-22 to +22) into a plain-English Buy, Wait, or Skip verdict.

### Tech stack
**Backend:** Python 3.13, FastAPI, Pydantic v2, SQLite (for caching)
 - Third-Party: Any OpenAI-compatible APIs, Upstox SDK, yfinance
   
**Frontend:** React 19, TypeScript, Vite

## My contribution
All the core ideas behind VERITAS were mine. From making a 2-step Engine (Deterministic Quant + LLM Reasoning), to designing the 4-seat adversarial debate system, the orchestration between them, news pipeline, rumor detection system, and the UI design.
Antigravity (agy-cli) helped me refine parts of the architecture and frontend design, and my agents handled building and shipping the core product, test suite, and CI pipeline.

## What I learned
- **The Big Impact AI makes here:** In the pre AI era, quantitative models could make predictions, but they were an entire black box where you couldn't see the reasoning - adding an LLM orchestration layer in between smoothens out the learning gradient because watching the agents argue makes it interactive and helps you understand.
- **AI Accessibility is a deal-breaker:** The main thing I fell short of was AI compute. Only having access to free tiers and a MacBook without enough capacity to load good local models prevented extensive testing across different models, and having only 24 hours forced me to keep the practice portfolio rough and hold back a lot of small ideas that would have made the platform more accessible.
- **Solving the right problem:** Building under that time crunch taught me what to prioritize and what not to waste time on so the product stays focused on bridging the gap between the naive investor and the seasoned investor, not just a technically heavy product with buzz keywords.
- **Future Plans:** Next, I want to test properly across stronger models, polish the practice portfolio, and build out those smaller accessibility features - like letting users view the full debate directly.
