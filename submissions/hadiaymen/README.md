# <Project name>

SIFT

## Participant

- **Name:** Hadi Aymen P
- **GitHub:** @hadiaymen
- **Team:** Krishnavilasam
- **Teammates:** @thisiskishanr-cloud @Faidaaa @krishnadivakar143 @gokullc

## Project

- **Repository:** https://github.com/hadiaymen/Sift
- **Demo / video:** https://youtu.be/TDeO0YP7IxI?si=bcCr3XnOLQUkeH6C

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

I built the FastAPI backend that powers the whole app, and wired up yfinance to pull live NSE prices — Reliance, TCS, HDFC Bank, ICICI Bank and more. The price list worked: ten companies with live prices on the deployed site. I also designed the SQLite database that holds companies, prices, portfolio holdings and research runs, and built the API endpoints the rest of the app calls — including the research run endpoint that Faida's agents trigger. But the backend ended up being the flakiest part of the project. The research endpoint kept crashing with a SQLite "database is locked" error, and requests would time out. I spent a large part of the day debugging why it worked fine locally and failed on Render, and Krishna caught the crash during live testing and flagged it to me. The root cause was SQLite itself: it only allows one write at a time, which is fine for a prototype and a real problem once several requests write at once.

## What I learned

I built the FastAPI backend that powers the whole app, and wired up yfinance to pull live NSE prices — Reliance, TCS, HDFC Bank, ICICI Bank and more. The price list worked: ten companies with live prices on the deployed site. I also designed the SQLite database that holds companies, prices, portfolio holdings and research runs, and built the API endpoints the rest of the app calls — including the research run endpoint that Faida's agents trigger. But the backend ended up being the flakiest part of the project. The research endpoint kept crashing with a SQLite "database is locked" error, and requests would time out. I spent a large part of the day debugging why it worked fine locally and failed on Render, and Krishna caught the crash during live testing and flagged it to me. The root cause was SQLite itself: it only allows one write at a time, which is fine for a prototype and a real problem once several requests write at once.
