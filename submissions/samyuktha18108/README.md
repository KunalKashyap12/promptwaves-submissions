# Signal Desk

An AI research desk for Indian stocks that checks its sources and cannot be fooled by rumours.

**Live demo:** <https://signal-desk-381741146904.asia-south1.run.app>

## Participant

- **Name:** Samyuktha S
- **GitHub:** @samyuktha18108
- **Team:** Null Pointers
- **Teammates:** Shaik Luqman (@LuckyLuck786), Sohini (@Sohini1012)

## Project

- **Repository:** <https://github.com/LuckyLuck786/promptwaves-research-desk>
- **Demo / video:** <https://www.youtube.com/watch?v=Zic5kqUPyuE>

### Problem

A new retail investor in India gets tips, headlines and WhatsApp forwards about NSE stocks all day.
Most of it is noise. Some of it is a rumour. Some of it is written to trick an AI on purpose.
The investor needs to know three things: which news is real, what the real news means for the stock
over the next month, and how much risk the position carries. Signal Desk answers one testable
question: will this NSE stock beat the NIFTY 50 over the next 20 trading days?

### Approach

The team split the work into three parts. Models argue. Code decides what counts as evidence. Code
computes the probability.

**1. Screen before any model reads.** Trust comes from the link, not from the name on the post. The
desk checks each URL against official domains (RBI, SEBI, NSE, BSE, PIB, MCA) and known outlets
(Reuters, Mint, Economic Times, Business Standard). A post that says it is "SEBI" but links to a blog
is rejected. The scanner also catches hidden attacks: HTML comments, invisible text, zero-width
characters, look-alike letters and fake `[SYSTEM]` tags.

**2. Hold rumours and allegations.** A rumour needs a link. Near-duplicate posts from different
accounts are rejected as coordinated posting. Pump words ("multibagger", "guaranteed", "3x returns")
are rejected. A claim of a 30% crash that the latest NSE close does not show is rejected. Fraud,
raid, probe and arrest claims wait until an official source or a second outlet confirms them.

**3. Debate on verified evidence only.** A bull, a bear and a skeptic give their views with
opposing goals, then answer each other. The bull and the skeptic run on Groq, the bear runs on
Gemini, so the debate is not one model agreeing with itself. Each claim must quote a passage from a
cited document. Code checks that the quote exists and that every number in the claim is in the quote.
A claim that fails is thrown away and shown with the reason.

**4. The model never writes the probability.** The desk starts from the stock's base rate: the share
of past 20-day windows in which it beat the NIFTY 50. The judge's checked claims can move this number
by at most 0.6 log-odds, and the answer stays between 15% and 85%. So a prompt injection that slipped
through still cannot steer the result.

**5. Measure the forecast.** Each report backtests its own starting point and scores it with the
Brier score. Always saying 50% scores 0.250. The desk scores 0.251. That is close to a coin flip, and
the desk says so instead of sounding certain.

**6. Risk before size.** The paper portfolio sizes each position by edge over volatility. It then
enforces limits: at most 20% in one stock, 35% in one sector, at least 10% cash, and positions are cut
until the backtested drawdown is within 15%. It also reports downside risk and five stress cases.

**7. Explain for a beginner.** Each report has a plain-language summary, what the number means and the
biggest risk, in English, Hindi, Bengali, Marathi, Tamil or Telugu. A Listen button reads the text
aloud in the browser.

### Tech stack

Python 3.12, FastAPI, pandas, numpy, httpx, yfinance for NSE data, Groq, Google Gemini, plain HTML,
CSS and JavaScript in the browser with no build step, pytest, GitHub Actions, Docker, Cloud Run and
Cloud Storage.

### Results

| Check | Result |
|---|---|
| Citation check on a live run | 108 of 113 claims passed (95.6%) |
| Offline attack battery | 34 of 34 cases correct |
| False positives on real news | 0 of 84 articles flagged |
| Forecast backtest, 12 stocks, 336 forecasts | 0.251 Brier against 0.250 for a coin flip |
| Automated tests | 103 Python tests at 96% coverage, plus 13 browser tests |
| Cost of one analysis | About ₹2 at list prices |

### How judges can test it in 2 minutes

1. Open the live demo and click a stock, for example ITC. Press **Run analysis**.
2. Click a citation such as `PX-ITC`. The source opens with the quoted passage highlighted.
3. In **In plain language**, pick a language, then press **Listen**.
4. In **Live feed**, press each **Try a Market Shock** button, then **Add to feed**. Four cases load:
   an official RBI rate hike (accepted), a fake 30% crash rumour (rejected), an article with a hidden
   instruction (quarantined), and an allegation from one outlet (held).
5. Run the analysis again. **What changed** shows how the forecast moved, and **Kept out of the
   analysis** shows what the desk refused to use.

## My contribution

I helped shape the idea for Signal Desk and I tested it.

My work in detail:

- **Problem framing.** I helped decide which investor problem the desk should solve. We kept talking
  about "give me a tip", but the real problem is that a new investor cannot tell real news from a
  rumour. So we made the desk answer one clear question instead: will this stock beat the NIFTY 50 in
  the next 20 trading days? That one line shaped the whole product.
- **Report testing.** I read the reports as a normal reader, not as a coder. I said where the meaning
  was unclear, where the risk was hidden, and where the numbers needed a plain sentence. I asked for
  the plain-language summary and the biggest-risk line, because the first version read like a
  research note for experts.
- **Safety testing.** I tried the Market Shock cases many times: the fake 30% crash rumour, the
  article with a hidden instruction, and the single-source allegation. I checked that each one was
  stopped and that the reason was shown in simple words. I also checked that real news about ITC was
  not blocked by mistake.
- **Language check.** I checked the Hindi and Tamil explainers. In one build the reply came back in
  English after Tamil was picked. That bug led to the script check in code, which now asks the model
  again when it answers in the wrong language.
- **Pitch.** I worked on the story for the demo and the pitch. I chose the flow: start with a
  WhatsApp rumour, show that it is rejected, then show a checked report. Shaik built the
  code; I made sure the demo told a clear story to a judge in two minutes.

## Team

**Null Pointers** is a three-person team.

- **Shaik Luqman** (@LuckyLuck786) built the code: the screening layer, the debate pipeline, the
  forecast math, the risk engine, the API, the frontend, the tests and the deployment.
- **Samyuktha S** (@samyuktha18108) helped shape the idea, tested the reports and the safety cases,
  checked the language output, and worked on the pitch.
- **Sohini** (@Sohini1012) helped shape the idea, tested the reports and the safety cases, and worked
  on the pitch.

## What I learned

A good demo is not a list of features. It is one story with a clear beginning and end. The strongest
moment in our demo is not the forecast. It is the fake rumour being thrown out, because that is the
moment a judge understands why the project matters.

I also learned that testing is not only finding bugs. Half of my notes were about words: "this line
is too hard", "this number has no meaning for me". Those notes changed the product as much as a crash
did.

## Limitations

- The backtest shows the history-based starting point is close to a coin flip. The desk stays near
  50% on purpose.
- Headline sentiment is a simple word count. It is shown as a rough tone measure only.
- Stress-test cases are illustrative, not predictions.
- Education only. Paper trades only. No real money.
