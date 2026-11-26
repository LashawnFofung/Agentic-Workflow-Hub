<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/readme-header-dark.svg"><img src="assets/readme/readme-header-light.svg" width="880" alt="Agentic Workflow Hub: five n8n labs that build a multi-agent market-intelligence dashboard."></picture></p>

<div align="center">

**n8n · Google Gemini · Mistral AI · Hugging Face FLUX · Cheerio · Google Drive API** · Mar 2026 – May 2026

[![PRDs & Case Study](https://img.shields.io/badge/PRDs_&_Case_Study-Wayfair_Agentic_BI-6E40C9?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/Wayfair-Agentic-BI)
[![Demos](https://img.shields.io/badge/Demo_Videos-Watch-FF0000?style=flat&logo=youtube&logoColor=white)](https://youtu.be/gi0bSrUmX9E)
[![AI Portfolio](https://img.shields.io/badge/AI_Portfolio-View-2EA44F?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/AI-Portfolio)

</div>

## Quick Tour

The coral card is the capstone that ties the agents together.

<table>
<tr>
<td><a href="#-lab-01--moodboard-generator-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-01-moodboard-generator-dark.svg"><img src="assets/readme/card-01-moodboard-generator-light.svg" width="420" alt="Moodboard Generator: Seasonal moodboards. Agent."></picture></a></td>
<td><a href="#-lab-02--market-trend-discovery-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-02-market-trend-discovery-dark.svg"><img src="assets/readme/card-02-market-trend-discovery-light.svg" width="420" alt="Market Trend Discovery: Trends before sales data. Agent."></picture></a></td>
</tr>
<tr>
<td><a href="#-lab-03--competitor-monitoring-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-03-competitor-monitoring-dark.svg"><img src="assets/readme/card-03-competitor-monitoring-light.svg" width="420" alt="Competitor Monitoring: Pricing and moves. Agent."></picture></a></td>
<td><a href="#-lab-04--insights--content-agent"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-04-insights-content-dark.svg"><img src="assets/readme/card-04-insights-content-light.svg" width="420" alt="Insights &amp; Content: A 3-tab content strategy app. Agent."></picture></a></td>
</tr>
<tr>
<td><a href="#-lab-05--dashboard-builder-agent-capstone"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-05-dashboard-builder-dark.svg"><img src="assets/readme/card-05-dashboard-builder-light.svg" width="420" alt="Dashboard Builder: Capstone: one dashboard. Capstone."></picture></a></td>
<td><a href="https://github.com/LashawnFofung/Wayfair-Agentic-BI"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/card-06-product-side-dark.svg"><img src="assets/readme/card-06-product-side-light.svg" width="420" alt="Product Side: 4 PRDs and the case study. Companion."></picture></a></td>
</tr>
</table>

---

## Contents
[TL;DR](#tldr) · [How the Agents Fit Together](#how-the-agents-fit-together) · [The Labs](#the-labs) · [Key Design Decisions](#key-design-decisions) · [What I Learned](#what-i-learned) · [Repo Guide](#repo-guide) · [My Role](#my-role)

---

## TL;DR

| | |
|---|---|
| **Problem** | Retail category managers piece together trends and competitor moves from scattered sources, so insight arrives late and in separate reports. |
| **What I built** | A chain of n8n agents that scrapes product and trend data, analyzes it with LLMs, writes reports, and merges everything into one executive dashboard. |
| **Agents** | Moodboard Generator · Market Trend Discovery · Competitor Monitoring · Insights & Content · Dashboard Builder |
| **Output** | Trend reports, a competitor analysis, a 3-tab content strategy app, and a unified Market Intelligence Dashboard, generated in under a minute |
| **Companion repo** | The product side — four PRDs, the prototype, and the case study — lives in **[Wayfair-Agentic-BI](https://github.com/LashawnFofung/Wayfair-Agentic-BI)** |

> *8-week technical externship project using Wayfair as the business case. Not affiliated with or endorsed by Wayfair.*

---

## How the Agents Fit Together

```mermaid
flowchart LR
    A[🛒 Amazon, Wayfair, Walmart<br/>product pages] --> T[Lab 02<br/>Market Trend<br/>Discovery Agent]
    B[📱 Social & design-blog<br/>trend signals] --> T
    A --> C[Lab 03<br/>Competitor<br/>Monitoring Agent]
    T --> D[(Google Drive<br/>Category / Date folders)]
    C --> D
    T --> I[Lab 04<br/>Insights & Content<br/>Agent]
    C --> I
    D --> X[Lab 05<br/>Dashboard Builder<br/>Agent]
    X --> O[📊 Market Intelligence<br/>Dashboard]
    I --> S[📝 Content Strategy<br/>App]
    M[Lab 01<br/>Moodboard Agent] -. image generation .-> T
```

Each agent started as a standalone lab. By Lab 05, the trend and competitor agents save their reports to dated Google Drive folders, and the Dashboard Builder pulls the latest of each into one view.

---

## The Labs

### 🧪 Lab 01 — Moodboard Generator Agent
**Goal:** Turn a simple décor idea ("Scandinavian round jute rug") into a moodboard image.

**How it works:** Chat trigger → Gemini agent with a system prompt acting as an image-prompt engineer → JavaScript node that cleans the output for the API → Hugging Face **FLUX.1-schnell** generates the image.
**Also in this lab:** environment check ("Hello World"), conditional branching with If nodes, and a standalone prompt generator.

<img src="Lab%20Artifacts/Lab%201/Moodboard%20Agent%20Output%20Round%20Jute%20Rug%20Scandinavian.png" width="420" alt="Generated moodboard for a Scandinavian round jute rug">

📄 [Lab write-up](Labs/Lab%2001:%20Moodboard%20Generator%20AI%20Agent.md) · 🎥 [Logic walkthrough](https://youtu.be/NTS5aiap6MQ) · [Live run](https://youtu.be/d6nro9oYpK4) · 🧩 [Workflow JSON](N8N%20Workflow/moodboard-agent-n8n-workflow.json)

---

### 🧪 Lab 02 — Market Trend Discovery Agent
**Goal:** Spot emerging product micro-segments before competitors do.

**How it works (7 stages):** input and routing → Amazon product extraction and social/blog trend signals in parallel → **Mistral** normalizes and classifies products → **Gemini** synthesizes insights → FLUX generates trend imagery → merge → HTML trend report.

📄 [Lab write-up](Labs/Lab%2002%20Discovery%20AI%20Agent.md) · 📊 [Sample output: Shag Rug Trend Report](Lab%20Artifacts/Lab%202/Shag%20Rug%20Trend%20Report.pdf) · 🎥 [Stage walkthrough](https://youtu.be/c-Kibixr2IA) · [Node detail](https://youtu.be/JWo-M8jyzRA) · 🧩 [Workflow JSON](N8N%20Workflow/market-trend-discovery-agent.json)

---

### 🧪 Lab 03 — Competitor Monitoring Agent
**Goal:** Benchmark pricing and find "whitespace" gaps across retailers.

**How it works (6 stages):** parse target URLs and categories → scrape Wayfair as the baseline → scrape Amazon (product and category paths in parallel) → scrape Walmart → **Gemini 2.0 + Mistral Large** analyze pricing and gaps → assemble a styled HTML report saved to Google Drive.

<img src="Lab%20Artifacts/Lab%203/Competitor%20Monitoring%20%26%20Benchmarking.png" width="700" alt="Competitor Monitoring workflow in n8n">

📄 [Lab write-up](Labs/Lab%2003%20Competitor%20Monitoring%20AI%20Agent.md) · 📊 [Sample output: Area Rugs Competitor Report](Lab%20Artifacts/Lab%203/Competitor%20Analysis%20Report%20-%20Area%20Rugs.pdf) · 🎥 [Walkthrough](https://youtu.be/gi0bSrUmX9E) · 🧩 [Workflow JSON](N8N%20Workflow/competitor-monitoring-ai-agent.json)

---

### 🧪 Lab 04 — Insights & Content Agent
**Goal:** Turn the trend and competitor reports into brand-aligned marketing assets.

**Starting point:** an inherited n8n content workflow, which I reverse-engineered and extended.

**What I added:**
- **Personalization:** Style Persona dropdown (e.g., Minimalist, Maximalist) and custom Vibe Keywords on the input form.
- **Output guardrails:** a strict JSON schema plus an "anti-AI-ism" filter that strips generic corporate filler.
- **Moodboard assets:** a required JSON block with color hex codes, textures, and layout ideas.
- **App conversion:** turned a static HTML report into a 3-tab app (Strategy · Design · Creative) with To Do / Drafting / Ready status tracking and click-to-copy captions.

📄 [Lab write-up](Labs/Lab%2004%20AI%20Insight%20and%20Content%20Agent.md) · 📊 [Sample output: Area Rug Content Strategy](Lab%20Artifacts/Lab%204/wayfair-area-rug-content-strategy.html) · 🧩 [Workflow JSON](N8N%20Workflow/content-strategy-ai-agent.json)

---

### 🧪 Lab 05 — Dashboard Builder Agent (Capstone)
**Goal:** Replace scattered reports with one decision-ready executive briefing.

**How it works:**
1. Upgraded the Lab 02 and Lab 03 agents to save their reports automatically to Google Drive, in `Wayfair Reports / [Category] / [YYYY-MM-DD]` folders created on the fly.
2. The Dashboard Builder finds the newest date folder and downloads the latest trend report, competitor report, and dashboard template together.
3. A **Cheerio** parser turns each HTML report into structured JSON: micro-segments, color swatches, market size, CAGR, and risks from Lab 02; product counts, price gaps, stock gaps, and suppliers from Lab 03.
4. The data is injected into a responsive dashboard with Overview, Market Trends, and Competitor Insights tabs. Color names render as real swatches, and missing fields show a clean fallback instead of breaking the layout.

📄 [Lab write-up](Labs/Lab%2005%20Final%20AI%20Agent.md) · 📊 [Sample output: Area Rug Dashboard](Lab%20Artifacts/Lab%205/area-rug-dashboard-2026-05-08.html) · 🧩 Final workflows: [Dashboard Builder](N8N%20Workflow/Final%20Deliverables/dashboard-builder-agent.json) · [Trend Discovery v2](N8N%20Workflow/Final%20Deliverables/market-trend-discovery-v2.json) · [Competitor Monitoring v2](N8N%20Workflow/Final%20Deliverables/competitor-monitoring-ai-agent-v2.json)

---

## Key Design Decisions

| Decision | Why | Trade-off |
|---|---|---|
| **Use different LLMs for different jobs** | Mistral handles cleanup and classification; Gemini handles synthesis and writing | Two providers to manage and prompt |
| **Force JSON output with a strict schema** | Downstream nodes break on free-form text; a schema keeps the pipeline stable | Less creative freedom, so I added a separate tone filter |
| **Clean LLM output in code before API calls** | Markdown and line breaks from one model broke the image API | An extra node to maintain |
| **Save each agent's output to dated Drive folders** | Turns one-off reports into a history the dashboard can always find | Depends on consistent folder naming |
| **Parse HTML reports with Cheerio** | Lets one agent's report become structured input for the next, without rebuilding upstream agents | Parser must change if report layouts change |
| **Fallbacks for missing fields** | One failed scrape shouldn't break the whole dashboard | Gaps can be less visible, so the empty state is labeled |

---

## What I Learned

- **The value is in the pipeline, not one report.** Connected agents that rerun on their own beat a single impressive output.
- **Agents need contracts.** Strict JSON schemas between steps mattered more than clever prompts.
- **Scraping is the fragile part.** Retailer pages change and push back on automated traffic, so a real product would use official data feeds or licensed APIs instead.
- **PM + builder is a real advantage.** Building the agents myself made the PRDs in the companion repo more realistic about scope, failure modes, and data needs.

---

## Repo Guide

| Folder | What's inside |
|---|---|
| [`Labs/`](Labs) | Write-ups for each of the five labs |
| [`N8N Workflow/`](N8N%20Workflow) | Importable n8n workflow JSON files; final versions are in `Final Deliverables/` |
| [`Lab Artifacts/`](Lab%20Artifacts) | Screenshots, generated images, and sample reports from each lab |

**To try a workflow:** in n8n, choose *Import from File*, select a JSON file, then add your own credentials (Gemini, Mistral, Hugging Face, Google Drive). No API keys are stored in this repo.

---

## My Role

Built during an 8-week technical externship. I designed, built, and documented all five agents, extended an inherited content workflow (Lab 04), and wrote the matching PRDs and case study in [Wayfair-Agentic-BI](https://github.com/LashawnFofung/Wayfair-Agentic-BI).

---

<div align="center">

**Lashawn Fofung** · Technical Product Manager · [LinkedIn](https://www.linkedin.com/in/lashawnfofung/) · [AI Portfolio](https://github.com/LashawnFofung/AI-Portfolio) · [MBA Portfolio](https://github.com/LashawnFofung/MBA-IT-Management-Portfolio)

</div>

---

<p align="center"><sub>Built by Lashawn Fofung · LF™ · Learn. Apply. Grow. Repeat.</sub></p>
