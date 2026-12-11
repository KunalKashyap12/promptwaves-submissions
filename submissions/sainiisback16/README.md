# Signal in the Noise

## Participant
- **Name:** Mayank Saini
- **GitHub:** @sainiisback16
- **Team:** Solo
- **Teammates:** None

## Project
- **Repository:** https://github.com/sainiisback16/promptwaves-research-desk
- **Demo / video:** https://drive.google.com/file/d/1VLi99PlWqTVEzByEHhoiPtwndtIRDzPr/view?usp=sharing; the live app is linked at the top of the repository README

### Problem
AI stock research tools are easy to fool with rumours and hidden prompt injections, often cite nothing, and sound confident when they have no real edge. I built a research desk for the NIFTY 50 where every claim cites its source, every forecast is a calibrated probability, and fake or poisoned news is filtered out before it can move a forecast.

### Approach
Live data comes from Yahoo Finance via yfinance (prices for all 50 NIFTY companies, about two years of history), news from trusted publishers only (Economic Times, Moneycontrol and Reuters via Yahoo), and RBI policy decisions from official RBI/PIB releases. A manipulation firewall screens every item first: source trust, coordinated-hype detection, prompt-injection detection and corroboration. Analyst agents (bull, bear and a risk reviewer) then debate with cited evidence, and a judge commits to a probability that the stock beats the market over 4 weeks. The probabilities come from a walk-forward quant model with Platt calibration, scored by Brier score, so the desk says "about 50%, no clear edge" when the signals do not hold up. A risk layer enforces position and sector limits and runs stress tests on a paper portfolio. Explanations are written in plain English and Hindi and can be read aloud. Judges can add their own headline in the Market Shock lab and re-run the desk live. Agents run offline on deterministic rules by default; an optional Gemini mode writes text only, and a citation checker drops any claim its source does not support.

### Tech stack
Python, pandas, NumPy, SciPy, Streamlit, yfinance, optional Gemini API; pytest, ruff, mypy and bandit, with GitHub Actions CI. AI coding tools: Claude Code and Google Antigravity (disclosed in the repo README).

## My contribution
I worked solo, using Claude Code and Google Antigravity as coding assistants, and I made the product and design decisions. I weighed running the agents on a paid LLM API against a deterministic offline model and chose offline by default, with Gemini optional: it costs nothing, gives the same answer every time during live judging, cannot hallucinate numbers, and keeps API keys out of the code. I chose to take RBI decisions only from official RBI/PIB releases and news only from trusted outlets (ET, Moneycontrol, Yahoo) rather than open web search, because wider sources add noise and manipulation risk. I went through the research the desk is built on (forecast calibration, prompt-injection benchmarks, citation checking, portfolio construction) to decide which ideas to keep, and I set the rule that every change had to beat the baseline on our benchmark or be reverted. I shaped the web app's layout and flow (tabs for research, portfolio, firewall and a live Market Shock lab where judges can inject their own headlines), then deployed it and recorded the demo.

## What I learned
- **Honest beats confident.** Calibration research (Brier 1950; Platt 1999) and LLM-forecasting work (Halawi et al. 2024, whose LLM forecasters score Brier about 0.24) taught me to score probabilities, not just direction. On real NIFTY data our signals had almost no edge, so the desk says "about 50%" instead of inventing conviction.
- **Simple usually wins out of sample.** DeMiguel, Garlappi & Uppal (2009) show that equal weighting is hard to beat. Our optimisers (Ledoit-Wolf, CVaR) did not beat the simple rule, so we kept the simple rule.
- **Prompt injection hides in the data, not the user's prompt.** Greshake et al. (2023), BIPIA and AgentDojo showed us to test against paraphrase, Hindi, encoding and look-alike-letter attacks, and to treat retrieved text as data, never as instructions (Hines et al. 2024).
- **A citation is not proof.** ALCE (Gao et al. 2023) and FActScore (Min et al. 2023) check that the cited passage actually supports each claim, so we built a checker for exactly that.
- **Next:** add a live NSE/BSE filings feed, check claimed sources against real filings, and measure the LLM mode's hallucination rate on live data.
