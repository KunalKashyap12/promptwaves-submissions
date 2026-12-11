# SIFT

## Participant
- **Name:** Faida T A
- **GitHub:** @Faidaaa
- **Team:** Krishnavilasam
- **Teammates:** @thisiskishanr-cloud, @hadiaymen, @gokullc

## Project
- **Repository:** https://github.com/Faidaaa/sift
- **Demo / video:** https://www.youtube.com/watch?v=TDeO0YP7IxI

### Problem
Many beginners and everyday users find the stock market difficult to understand because of complicated financial terminology, misleading financial news, and the risks associated with investing real money without sufficient knowledge.
There is a lack of beginner-friendly platforms that combine stock analysis, financial news verification, and risk-free trading practice in one place.

### Approach
Our core principle was simple: the interface must be simple enough for a complete beginner. Everything else in Sift exists to make that simple interface trustworthy, not to make it complicated. So we built a single platform that does three things together — explain a company in plain language, verify the news around it, and let the user practise with fake money before risking real money — and we made the whole experience a seven-step guided checklist in plain English, with every technical term swapped for a one-line explanation and the depth hidden behind tabs and "Show me the proof" links, so a first-time user is never overwhelmed but a serious user can still reach everything.

Behind that simple interface sits a desk of five specialised AI agents — Quant, Fundamental, Sentiment, Integrity, and Judge — that check each other, and every claim they make is verified against the actual source passage it came from, so nothing is presented as fact without proof. The system is grounded in real data: live NSE prices from Yahoo Finance, news from GDELT, and the company's own filings. The fake-news test lets a user paste any headline and check it against verified sources before acting on it, and the Shock Lab tests how a forecast changes when a surprise event hits the market.

And we made learning risk-free. The paper portfolio gives every user ₹10,00,000 of virtual money to practise with, with the same risk limits a real broker would enforce — position size, sector exposure, cash, and drawdown — so a beginner learns the discipline of risk management without losing a rupee. We built this as a full-stack application — a FastAPI backend with a SQLite database and a Next.js frontend, deployed on Render and Vercel — and tested it end to end on the live link, fixing what we could and recording a demo video for what we couldn't make reliable in time.

### Tech stack
- **Frontend:** Next.js 15, React 19, TypeScript, Tailwind CSS v4.
- **Backend:** Python, FastAPI (REST APIs).
- **AI Integration:** Google Gemini API for intelligent market analysis and financial insights.
- **Data Processing:** Pandas, NumPy for financial data processing and analysis.
- **Machine Learning:** Scikit-learn for predictive modelling and trend analysis.
- **Market Data:** Yahoo Finance via yfinance for live NSE market data.
- **News Analysis:** GDELT for financial news metadata and sentiment analysis.
- **Database:** SQLite for structured financial and application data.
- **Testing:** Pytest (backend) and Vitest with React Testing Library (frontend).
- **Version Control:** Git and GitHub.

## My contribution
I built the five-agent research system and wired it to the Gemini API. Each agent has one job — research, debate, forecast, citation, guardrails — so they check each other instead of one model doing everything. Locally it ran live: 56 backend tests passed, and it did a full rerun for a synthetic RBI rate hike. I also built the verdict with its confidence score, the Bull vs Bear debate, and citation links so every claim points back to its source. But on the deployed site the verdict often never loaded. The research run would spin on "Analysing..." and then fail with "Failed to fetch". So the AI part worked in the lab but was unreliable live — the ideas were solid, and the reliability was the gap.

## What I learned
Getting an LLM to produce good output is the easy part. Making it return reliably in production is the hard part. And a demo that depends on a live AI call is fragile — you always need a recorded fallback.
