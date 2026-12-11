# PRAMAAN

<!-- Copy this whole folder, rename it to your exact GitHub username, and fill in every section below. Delete these comments. -->

## Participant

- **Name:** Bal Krishna Kumar
- **GitHub:** @coderkrishna45
- **Team:** Cloud_9
- **Teammates:** @shrutikumari-19, @coderkrishna45, @dipti-2211, @irfan91991, @kayden-vs

## Project

- **Repository:** https://github.com/kayden-vs/PRAMAAN
- **Demo / video:** https://youtu.be/S8WEO_YDTwg?si=_sJX3RARdwNDkiF_

### Problem

<!-- 2–4 sentences: what problem were you solving? -->
Company financial information is spread across filings and disclosures,
making it difficult for a beginner to understand a business and verify
the figures used in an analysis. AI-generated explanations can make this
harder when their supporting evidence and assumptions are unclear.
PRAMAAN helps users inspect company research, trace figures to their
sources, and explore how different assumptions affect an outlook.

### Approach

<!-- How does it work? Architecture, models, prompts, data sources (e.g. which live market data APIs you used). -->
PRAMAAN collects financial evidence for 14 Indian listed companies and
preserves source references alongside reported figures. It produces
reproducible filing-based outlooks and, with a model configured, uses
three analysts and a separate synthesis judge to examine the evidence.

Users can reopen saved research, inspect citations, and challenge a
report using supported evidence inputs or an explicit hypothetical
scenario. The application preserves the baseline and shows the resulting
comparison. A filing watchlist tracks estimates against later reported
results. Paper-trading examples run in an isolated synthetic simulation;
live market execution requires authorized market inputs.

### Tech stack

<!-- e.g. Python, FastAPI, LangGraph, Claude API, React -->
- Backend and research workflow: Python.
- Frontend: HTML, CSS, and JavaScript.
- Storage: SQLite locally, with PostgreSQL support.
- AI provider: Groq, using openai/gpt-oss-120b as the default model.
- Testing: Python tests, axe-core, jsdom, and browser checks.
- Deployment: Docker and Render.

## My contribution

<!-- What did YOU personally build or decide? Be specific: modules, prompts, integrations, evaluation. Required even if you worked solo. -->
I created PRAMAAN’s demo video and helped improve the user interface to make the application easier to understand and navigate. My contribution combined usability improvements with presenting the project’s core features and user journey clearly, helping viewers understand how the application works through the demonstration.

## What I learned

<!-- 2–4 sentences: what worked, what didn't, what you'd do next. -->
I learned how closely interface usability and a clear demonstration are connected: users and viewers both need an understandable path through the application. Presenting a complete user journey helped explain the project, while communicating complex research features without overwhelming the audience was challenging. Next, I would gather feedback from first-time users and use it to refine both the interface and the demonstration.
