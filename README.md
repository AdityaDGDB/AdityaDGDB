<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <img src="./assets/hero-light.svg" width="100%" alt="Aditya Gayen. Data professional moving into AI Product and research." />
</picture>

**[Product toolkit](#product-toolkit)** &nbsp;&nbsp;&nbsp; **[Analytics and AI assistants](#analytics-and-ai-assistants)** &nbsp;&nbsp;&nbsp; **[Approach](#approach)** &nbsp;&nbsp;&nbsp; **[Skills](#skills)**

I build AI-powered tools on top of real business data and evaluate them the way products should be evaluated: against a clear problem, a defined user and measurable outcomes.

Currently Data Analyst at **SVF Entertainment (Hoichoi)**, working with music streaming and media data and building AI assistants used by content, music and ad-sales teams.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adityadgayen-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/adityadgayen)

## Product toolkit

Tools for recurring product management work, each built around one principle of AI product design.
All of them run live in the browser, with no sign-in or API key needed.

### [PRD Review Panel](https://github.com/AdityaDGDB/prd-review-panel) &nbsp;&middot;&nbsp; **[Live demo](https://prd-review-panel.streamlit.app)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/prd-review-panel-dark.svg" />
  <img src="./assets/prd-review-panel-light.svg" width="100%" alt="How it works: a draft spec goes to five AI reviewers (engineering, design, data science, finance, legal), who return a readiness score and what to fix first." />
</picture>

**Purpose:** Cross-functional review of a product spec (engineering, design, data science, finance, legal) with a readiness score and recommended actions

**Principle:** Separate perspectives expose trade-offs a single reviewer averages away

<br>

### [App Review Insights](https://github.com/AdityaDGDB/app-review-insights) &nbsp;&middot;&nbsp; **[Live demo](https://adityadgdb-review-insights.streamlit.app)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/app-review-insights-dark.svg" />
  <img src="./assets/app-review-insights-light.svg" width="100%" alt="How it works: app-store reviews are grouped into themes and counted, then ranked into a to-do list using reach, impact, confidence and effort." />
</picture>

**Purpose:** Groups app-store reviews into themes and ranks opportunities with RICE

**Principle:** The model classifies; the code calculates. Every figure traces to source reviews

<br>

### [Prompt A/B Evaluation](https://github.com/AdityaDGDB/prompt-ab-eval) &nbsp;&middot;&nbsp; **[Live demo](https://prompt-ab-test.streamlit.app)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/prompt-ab-eval-dark.svg" />
  <img src="./assets/prompt-ab-eval-light.svg" width="100%" alt="How it works: two prompts answer the same 8 test cases, an AI judge compares them twice in both orders, and a prompt wins only when both readings agree. In the recorded run Prompt B won 5 of 8." />
</picture>

**Purpose:** Compares prompt variants on a fixed test set with a position-controlled LLM judge

**Principle:** Prompt changes are product changes and need controlled evaluation

<br>

## Analytics and AI assistants

### [Ask Cadence](https://github.com/AdityaDGDB/ask-cadence) &nbsp;&middot;&nbsp; **[Live demo](https://ask-cadence.streamlit.app)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ask-cadence-dark.svg" />
  <img src="./assets/ask-cadence-light.svg" width="100%" alt="How it works: ask a question in plain English; the app finds definitions in the Excel workbook, runs a read-only SQL query for the number, and answers with source rows and SQL shown." />
</picture>

Retrieval-augmented analytics over an Excel workbook of 200k streaming events. Definitions and notes are retrieved from the workbook, numbers come from read-only SQL, and every answer cites its source rows.

<br>

### [Music Streaming Analytics](https://github.com/AdityaDGDB/music-streaming-analytics)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/music-streaming-analytics-dark.svg" />
  <img src="./assets/music-streaming-analytics-light.svg" width="100%" alt="How it works: 200k plays and 1.2k tracks are connected in a star schema with 50+ measures and shown in a four-page report." />
</picture>

Power BI report on the same dataset: star schema, 50+ DAX measures, version-controlled `.pbip` project, and product recommendations derived from the insights.

<br>

## Approach

- **Start from the decision.** Define what someone will do differently before choosing data or models.
- **Keep numbers deterministic.** Language models classify and summarise; figures come from queries and code.
- **Make results verifiable.** Every AI answer exposes its SQL, source records or rationale.
- **Evaluate before shipping.** Prompt and model changes are tested against a fixed set of cases.
- **Design for immediate use.** Every project runs with one command, and the product toolkit works without an API key.

## Skills

| Area | |
|---|---|
| Product | Product requirements, prioritisation (RICE), experiment design, success metrics |
| AI | Gemini API, prompt design, LLM evaluation, tool use and agents, retrieval over structured data |
| Data | Python, SQL, BigQuery, pandas, Power BI (DAX, Power Query), Looker |
| Engineering | Streamlit, React, Node.js, SQLite, Git |
