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

<table>
<tr>
<td width="50%"><a href="https://prd-review-panel.streamlit.app"><img src="./assets/prd-review-panel.webp" width="100%" alt="PRD Review Panel" /></a></td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AdityaDGDB/prd-review-panel">PRD Review Panel</a></h3>
<p><b>Purpose</b><br>Cross-functional review of a product spec (engineering, design, data science, finance, legal) with a readiness score and recommended actions</p>
<b>Principle</b><br>Separate perspectives expose trade-offs a single reviewer averages away
<br><br>
<a href="https://prd-review-panel.streamlit.app"><b>Live demo</b></a>
</td>
</tr>
<tr>
<td width="50%"><a href="https://adityadgdb-review-insights.streamlit.app"><img src="./assets/app-review-insights.webp" width="100%" alt="App Review Insights" /></a></td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AdityaDGDB/app-review-insights">App Review Insights</a></h3>
<p><b>Purpose</b><br>Groups app-store reviews into themes and ranks opportunities with RICE</p>
<b>Principle</b><br>The model classifies; the code calculates. Every figure traces to source reviews
<br><br>
<a href="https://adityadgdb-review-insights.streamlit.app"><b>Live demo</b></a>
</td>
</tr>
<tr>
<td width="50%"><a href="https://prompt-ab-test.streamlit.app"><img src="./assets/prompt-ab-eval.webp" width="100%" alt="Prompt A/B Evaluation" /></a></td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AdityaDGDB/prompt-ab-eval">Prompt A/B Evaluation</a></h3>
<p><b>Purpose</b><br>Compares prompt variants on a fixed test set with a position-controlled LLM judge</p>
<b>Principle</b><br>Prompt changes are product changes and need controlled evaluation
<br><br>
<a href="https://prompt-ab-test.streamlit.app"><b>Live demo</b></a>
</td>
</tr>
</table>

## Analytics and AI assistants

<table>
<tr>
<td width="50%"><a href="https://ask-cadence.streamlit.app"><img src="./assets/ask-cadence.webp" width="100%" alt="Ask Cadence" /></a></td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AdityaDGDB/ask-cadence">Ask Cadence</a></h3>
Retrieval-augmented analytics over an Excel workbook of 200k streaming events. Definitions and notes are retrieved from the workbook, numbers come from read-only SQL, and every answer cites its source rows.
<br><br>
<a href="https://ask-cadence.streamlit.app"><b>Live demo</b></a>
</td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/AdityaDGDB/music-streaming-analytics"><img src="./assets/music-streaming-analytics.webp" width="100%" alt="Music Streaming Analytics" /></a></td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AdityaDGDB/music-streaming-analytics">Music Streaming Analytics</a></h3>
Power BI report on the same dataset: star schema, 50+ DAX measures, version-controlled <code>.pbip</code> project, and product recommendations derived from the insights.
</td>
</tr>
</table>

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
