# Workshop Slides

Slides from my work teaching and presenting on **Artificial Intelligence**, **Machine Learning**, and **Finance**: workshops and talks I have been invited to give on AI and markets, courses and education series I built, my weekly Substack updates on the AI landscape and markets, and lectures from the two clubs I founded and led at UIUC: Agentic AI @ UIUC and the Macro Investing Association.

---

## Repository Structure

```
Workshop-Slides/
├── AI/
│   ├── ai-update/                     # Weekly Substack AI landscape update (models, apps, chips, semis)
│   │   ├── README.md
│   │   ├── ARC Research AI Update — Open models after the distillation crackdown, Nov 20, 2026.pdf
│   │   ├── ARC Research AI Update — NVIDIA after Jensen, Nov 12, 2026.pdf
│   │   ├── ARC Research Special Topics — Anthropic’s S-1 The IPO Teardown.pdf
│   │   ├── ARC Research AI Update — AI Models & Semis, Nov 7, 2026.pdf
│   │   ├── Cooling the AI GPU.pdf
│   │   ├── AI Data Centers Are Going to Space.pdf
│   │   └── ARC Research AI Update — Sept 19–25, 2026.pdf
│   ├── student-club-education/        # Agentic AI @ UIUC (club I founded at UIUC) lectures and workshops
│   │   ├── README.md
│   │   ├── spring-lectures/           # Agents, prompting, memory, RAG, RL, evals, MCP, voice agents
│   │   └── claude-code-workshops/     # Hands-on Claude Code and OpenClaw workshops
│   ├── education/
│   │   ├── personal-education/        # Slides from my personal YouTube videos on AI and agents
│   │   │   ├── README.md
│   │   │   ├── ai-psychosis-2-rsi-and-robotics.pdf
│   │   │   ├── coding-agents-how-they-work.pdf
│   │   │   ├── Education-Series-2- from-prompt-to-agent.pdf
│   │   │   ├── how-anthropic-trains-and-aligns-claude.pdf
│   │   │   └── prompt_to_graph_engineering.pdf
│   │   └── quantitative-analyst-course/   # Course I built for Gies MSBA students: AI, ML & Financial Markets
│   │       ├── README.md
│   │       ├── Jev-tech-education.pdf
│   │       ├── jev_ticket_triage.ipynb
│   │       ├── llm-foundations-part0.pdf
│   │       ├── msba-ch00-workshop-intro.pdf
│   │       ├── msba-ch01-intro-to-ai-agents.pdf
│   │       └── workshop-2-prompt-context-engineering.pdf
│   └── public-workshop/               # Invited workshops and talks on AI and trends in AI
│       ├── README.md
│       ├── Agentic_Coding_Workshop.pdf
│       ├── Agentic-AI-UIUC-Workshop.pdf
│       ├── evolution-of-ai-agents-rl.pdf
│       ├── Gies_Buildathon_Opening_Ceremony.pdf
│       ├── Project-CKM_Capital.pdf
│       ├── Project-Reserv-Pitch.pdf
│       ├── Research-Paper-MedAgent .pdf
│       └── Venture-Voice-to-Viva-BADM372-lecture.pdf
└── Finance/
    ├── market-update/                 # Weekly Substack market updates
    │   ├── README.md
    │   ├── llm-public-markets.pdf
    │   ├── The Long-Term Macro Portfolio.pdf
    │   ├── How we got to the AI trade.pdf
    │   ├── Data Centers on the Ballot.pdf
    │   ├── Brazil 2026.pdf
    │   ├── Where Money Goes Next.pdf
    │   ├── ARC Research Daily Market Update — Nov 9, 2026.pdf
    │   ├── Weekly Market Update — Nov 6, 2026.pdf
    │   ├── Weekly Market Update — Oct 30, 2026.pdf
    │   ├── Weekly Market Update — Oct 16, 2026.pdf
    │   └── Weekly Market Update — Sept 18, 2026.pdf
    ├── student-club-education/        # Macro Investing Association (club I founded at UIUC) lectures
    │   ├── README.md
    │   └── MIA Lecture Complete Lecture Module.pptx.pdf
    └── workshop/                      # Invited workshops sharing my knowledge of markets
        ├── README.md
        └── Workshop_Presentation.pptx.pdf
```

---

## AI Workshops

Workshops and talks I have been invited to give on AI and trends in AI. Full list with summaries: [`AI/public-workshop/README.md`](./AI/public-workshop/README.md).

### 1. Agentic Coding Workshop (2026)
**File:** [`AI/public-workshop/Agentic_Coding_Workshop.pdf`](./AI/public-workshop/Agentic_Coding_Workshop.pdf) · 46 slides

A hands-on workshop on **agentic coding** — the practice of building AI agents that can plan, act, self-check, and retry in order to automate real software workflows.

**Topics covered:**
- **The history of AI-assisted coding** — from Stack Overflow snippet hunting (2010s) → GitHub Copilot autocomplete (2021) → ChatGPT copy-paste (2022–23) → LLMs that read and refactor entire repos (2023–24) → agents that write, run, and ship autonomously (2025–today)
- **Why agentic coding matters** — most knowledge work (tickets, reports, code reviews, glue code) is repetitive; agents take goals instead of keystrokes, eliminating context switches
- **What an agent actually is** — a reasoning loop: Goal → Tools → Check → Retry, with judgment at each step
- **OpenClaw** — a demo agent project showcasing real-world agentic automation
- **How to build an agent** — practical step-by-step guide to constructing your own agentic pipeline

---

### 2. MedAgent — Trustworthy Personalized Consumer Health Search (SIEDS 2026)
**File:** [`AI/public-workshop/Research-Paper-MedAgent .pdf`](./AI/public-workshop/Research-Paper-MedAgent%20.pdf)

A research presentation submitted to **SIEDS 2026** introducing **MedAgent**, a multi-agent AI system designed to solve the problem of untrustworthy, generic, and hard-to-understand consumer health information online.

**Background & Motivation:**
- 58.5% of U.S. adults search for health information online
- 88% have less than proficient health literacy
- Low health literacy costs the U.S. healthcare system $106–238 billion annually
- Plain LLMs hallucinate in clinical decision support at rates of 50–82%; RAG improves accuracy by ~6.6 percentage points

**System Architecture — Four Specialized Agents:**
| Agent | Role |
|-------|------|
| **Agent A** — Query Understanding | Classifies query into 1 of 20 health categories and expands it using HyDE |
| **Agent B** — Retrieval Planning | Builds a personalized user knowledge subgraph and selects sources |
| **Agent C** — Evidence Synthesis | Performs hybrid search and generates literacy-tailored LLM responses |
| **Agent D** — Verification | Applies confidence scoring, uncertainty flags, and medical disclaimers |

**Key Design Principles:**
- **Multi-agent decomposition** — interpretable and modular pipeline
- **Tiered source strategy** — distinguishes authoritative medical literature from community Q&A
- **Personal Health Knowledge Graphs** — per-user subgraph built from history drives context-aware retrieval and reranking

**Authors:** Ashleyn Castelino, Blazej Madrzyk, Keshav Trikha, Aram Bahrini  
*(Gies College of Business & Siebel School of Computing and Data Science)*

---

## Education

### Quantitative Analyst Course — Gies MSBA (Fall 2026)
*The course I built for MSBA students on AI, ML, and Financial Markets.*

**Folder:** [`AI/education/quantitative-analyst-course`](./AI/education/quantitative-analyst-course) · [background & full curriculum](./AI/education/quantitative-analyst-course/README.md)

A nine-session workshop series taught for the Gies MSBA program, taking students from their first AI agent, through machine-learning foundations, to applying both in investment research — the toolkit of a modern **quantitative analyst**. Every chapter is set at a fictional equity research firm where students play the new quant analyst.

| Part | Sessions |
|------|----------|
| **I · Agents** | Introduction to AI Agents · Prompt and Context Engineering · Memory, Retrieval and RAG |
| **II · Machine Learning** | ML Foundations I · ML Foundations II |
| **III · Systems & Decisions** | Agent Systems · When to Use ML, Agents, or Neither |
| **IV · Finance** | Financial Markets and AI as an Investment Theme · AI for Financial and Investment Research |

**Videos:** [Recording 1](https://www.youtube.com/watch?v=6wJaIfLtamU) · [Recording 2](https://www.youtube.com/watch?v=70fGo-DmbZE) · [Recording 3](https://www.youtube.com/watch?v=TuWWd335S1c)

### Personal Education — AI Engineering Series (2026)
Slides from my personal YouTube videos sharing education on AI and agents. Videos: [AI Psychosis #1: Opus 5.6, OpenAI Voyager & Anthropic's Alignment Research Explained](https://www.youtube.com/watch?v=R6ML5AsFZbE) · [From Prompt to Graph](https://www.youtube.com/watch?v=xTCEF4jJhNs) · [Intro to Coding Agents](https://www.youtube.com/watch?v=D5-rEqr8ogk) · [folder README](./AI/education/personal-education/README.md)

- [`ai-psychosis-2-rsi-and-robotics.pdf`](./AI/education/personal-education/ai-psychosis-2-rsi-and-robotics.pdf) · 55 slides — **AI Psychosis #2: Thoughts on RSI and Robotics**: what recursive self-improvement is and how to spot it, then three papers — Waiting for Gödel (agents that edit their harness), SelfWrite (a model that edits its own weights) and AuroRUA (a robot agent trained on its own repaired failures) — combined into one loop.
- [`how-anthropic-trains-and-aligns-claude.pdf`](./AI/education/personal-education/how-anthropic-trains-and-aligns-claude.pdf) · 52 slides — **How Anthropic Trains and Aligns Claude**: pretraining, supervised fine-tuning, the two RL phases and the constitution, walked through from Anthropic’s December 21, 2026 report, with how OpenAI, Gemini and the open-weight labs compare.
- [`coding-agents-how-they-work.pdf`](./AI/education/personal-education/coding-agents-how-they-work.pdf) · 70 slides — **Coding Agents**: how they work, why they work, and how they differ — the loop inside every coding agent, the harness and sandbox around it, and a comparison of the main products.
- [`prompt_to_graph_engineering.pdf`](./AI/education/personal-education/prompt_to_graph_engineering.pdf) · 48 slides — **From Prompt to Graph**: the five layers wrapped around the model (prompt, context, harness, loop, graph) and why each one had to exist.
- [`Education-Series-2- from-prompt-to-agent.pdf`](./AI/education/personal-education/Education-Series-2-%20from-prompt-to-agent.pdf) · 41 slides — **From Prompt to Agent**: the same five layers taught through one business case, a small e-commerce team building a support agent week by week.

---

### Agentic AI @ UIUC — Club Lectures & Workshops
*Agentic AI @ UIUC is the AI club I founded and ran at UIUC.*

**Folder:** [`AI/student-club-education`](./AI/student-club-education) · [README](./AI/student-club-education/README.md) · [source repo](https://github.com/Agentic-AI-UIUC/Spring-Slides)

Agentic AI @ UIUC taught **AI, AI agents, and Claude Code** through weekly lectures and hands-on workshops, and grew to 500+ members, making it the largest AI club at UIUC.

| Type | Sessions |
|------|----------|
| **Spring Lectures** | Intro to Agents · Prompt Engineering · Memory Management · RAG · Reinforcement Learning · Evals · MCP · Voice Agents |
| **Claude Code Workshops** | Claude Code Workshop #1 (first-principles deep dive) · Workshop #2 · From LLMs to Autonomous Engineers (Ralph Wiggum loop & Super Ralph) · OpenClaw: build your personal agent |

---

## AI Update

My weekly update on the AI landscape for my Substack, covering models, applications, AI chips, and semiconductors.

**Folder:** [`AI/ai-update`](./AI/ai-update) · [README](./AI/ai-update/README.md)
- [`ARC Research AI Update — Open models after the distillation crackdown, Nov 20, 2026.pdf`](./AI/ai-update/ARC%20Research%20AI%20Update%20%E2%80%94%20Open%20models%20after%20the%20distillation%20crackdown%2C%20Nov%2020%2C%202026.pdf) · 37 slides — **Open models after the distillation crackdown (Nov 20, 2026)**: labs cut off distillation: Anthropic's harvest down 90–99%, open models' gap widened as the benchmark changed, the US–China gap back to 12.8 points, and why Gemini may be the next teacher
- [`ARC Research AI Update — NVIDIA after Jensen, Nov 12, 2026.pdf`](./AI/ai-update/ARC%20Research%20AI%20Update%20%E2%80%94%20NVIDIA%20after%20Jensen%2C%20Nov%2012%2C%202026.pdf) · 69 slides — **NVIDIA after Jensen (Nov 12, 2026)**: jensen Huang's exit: the probe, interim CEO Colette Kress, a $99.4B balance sheet, the Apple comparison and why this is not a Tim Cook moment
- [`ARC Research Special Topics — Anthropic’s S-1 The IPO Teardown.pdf`](./AI/ai-update/ARC%20Research%20Special%20Topics%20%E2%80%94%20Anthropic%E2%80%99s%20S-1%20The%20IPO%20Teardown.pdf) · 86 slides — **Anthropic's S-1: the IPO teardown (Nov 10, 2026)**: Anthropic's IPO at $70–$78 a share: $33.2B of revenue in nine months, a $104B loss that is mostly accounting, an $895B compute bill and founder control · [watch the talk](https://www.youtube.com/watch?v=Mpze8dW0fSo)
- [`ARC Research AI Update — AI Models & Semis, Nov 7, 2026.pdf`](./AI/ai-update/ARC%20Research%20AI%20Update%20%E2%80%94%20AI%20Models%20%26%20Semis%2C%20Nov%207%2C%202026.pdf) · 46 slides — **AI models & semis update (Nov 7, 2026)**: how Thinking Machines and Cognition trained their new models, METR on AI R&D speed, TSMC's 3D DRAM and DeepSeek on Ascend
- [`Cooling the AI GPU.pdf`](./AI/ai-update/Cooling%20the%20AI%20GPU.pdf) · 37 slides — **Cooling the AI GPU (Oct 26, 2026)**: single-phase vs two-phase liquid cooling: why AI racks need it, OCP's specs, the fluid risk and who profits
- [`AI Data Centers Are Going to Space.pdf`](./AI/ai-update/AI%20Data%20Centers%20Are%20Going%20to%20Space.pdf) · 22 slides — **AI Data Centers Are Going to Space (Sep 24, 2026)**: Google's Project Suncatcher, and the five engineering problems between a design paper and an orbital AI cluster
- [`ARC Research AI Update — Sept 19–25, 2026.pdf`](./AI/ai-update/ARC%20Research%20AI%20Update%20%E2%80%94%20Sept%2019%E2%80%9325%2C%202026.pdf) — week of Sept 19–25, 2026.

---

## Finance Workshops

Workshops I have been invited to lead to share my knowledge of markets, plus my club lectures and weekly market updates.

### 3. Overview of Global Financial Markets
**File:** [`Finance/workshop/Workshop_Presentation.pptx.pdf`](./Finance/workshop/Workshop_Presentation.pptx.pdf)

From the invited workshops I lead to share my knowledge of markets. A comprehensive introductory workshop on **global financial markets**, covering macro trends, portfolio construction, and key concepts for investors navigating today's environment.

**Topics covered:**
- **Market Background** — The S&P 500's ~178% return since 2015 vs. the Information Technology sector's 450%+ surge; the "Magnificent Seven" tech companies' 698% combined return (2015–2024), nearly 4× the average S&P 500 company
- **Market Concentration** — Top 7 tech companies grew from 12% to 34%+ of the S&P 500 between 2015 and 2025
- **Past Macro Environment** — Zero Interest Rate Policy (ZIRP), supply chain globalization, Dollar Exceptionalism (DXY rising from ~98 in 2016 to peaks above 114 in 2022)
- **Key Economic Data Points:**
  - S&P 500 average annual return since 2015: ~12.9%
  - Gold CAGR over last decade: ~13.6% (from $1,060/oz in 2016 to ~$4,320/oz in 2026)
  - U.S. national debt growth: $19 trillion (2016) → $38+ trillion (2026)
  - U.S. debt-to-GDP ratio: ~104% (2016) → 120%+ (today)
- **Key Concepts & Terminology** — Core vocabulary for understanding financial markets
- **Introduction to the Federal Reserve** — The Fed's tools and how monetary policy affects markets
- **Portfolio Construction** — Principles for building and managing an investment portfolio

---

### 4. Macro Investing Association (MIA) — Complete Lecture Module
**File:** [`Finance/student-club-education/MIA Lecture Complete Lecture Module.pptx.pdf`](./Finance/student-club-education/MIA%20Lecture%20Complete%20Lecture%20Module.pptx.pdf)

A full-semester lecture guide from the **Macro Investing Association (MIA)**, the club I founded and led as president while a student at UIUC. MIA taught multi-asset investing through a global macro framework, covering both fundamental and technical analysis. The guide is designed to take analysts from beginner to portfolio manager level.

**Substack:** [Macro Investing Association on Substack](https://substack.com/@macroinvestingassociation/notes)

**Full Curriculum:**

| Module | Topics |
|--------|--------|
| **Intro to Macro Investing** | Top-down approach, asset class overview (equities, fixed income, commodities, FX, crypto, alternatives), discretionary vs. systematic vs. thematic macro strategies (Soros vs. Dalio) |
| **Macroeconomic Indicators** | GDP, CPI, PCE, unemployment rate — how to read and apply them |
| **Central Banks & Monetary/Fiscal Policy** | Fed tools, interest rate policy, fiscal stimulus |
| **Fixed Income** | Introduction to bonds, government bonds, corporate bonds, credit markets |
| **Equities** | Business cycle investing, sector rotation, developed and emerging markets |
| **Commodity Markets** | Energy, industrials, agriculture, gold |
| **FX & Crypto Markets** | Fundamental and macro drivers of currencies and crypto assets |
| **Futures & Options** | Derivatives basics for macro positioning |
| **Technical Analysis** | Chart-based tools to complement macro views |

**Club Goals:**
- Develop real-world investment skills through hands-on research
- Gain experience across investment research, financial analysis, and macroeconomic strategy
- Connect with industry professionals and explore career opportunities in finance
- Top-performing analysts are promoted to Portfolio Manager (PM) roles

---

### 5. Market Update — Weekly Substack Decks
**Folder:** [`Finance/market-update/`](./Finance/market-update)

Slides for my **weekly Substack market updates** on global macro, markets, and AI. New decks are added each week.

- [`NVIDIA Q3 FY27 earnings the beat, the sell-off, and the market.pdf`](./Finance/market-update/NVIDIA%20Q3%20FY27%20earnings%20the%20beat%2C%20the%20sell-off%2C%20and%20the%20market.pdf) · 38 slides — **Market Update #9: NVIDIA, the Fed and the AI trade (Nov 19, 2026)**: NVIDIA's $115.8B quarter beat by $7.8B with a $130B Q4 guide, but the S&P 500 fell 2.0% for a sixth loss; demand looks intact, and leadership is now the risk
- [`ARC Research Daily Market Update — Nov 16, 2026.pdf`](./Finance/market-update/ARC%20Research%20Daily%20Market%20Update%20%E2%80%94%20Nov%2016%2C%202026.pdf) · 42 slides — **Market Update #8: A chip-led slide before Nvidia (Nov 16, 2026)**: chips fell 5.3% and the S&P 500 1.92% before Nvidia's results, leaving the Nasdaq in correction; only 2 of 11 sectors rose, while small caps and India held up
- [`ARC Research Daily Market Update — Nov 11, 2026.pdf`](./Finance/market-update/ARC%20Research%20Daily%20Market%20Update%20%E2%80%94%20Nov%2011%2C%202026.pdf) · 30 slides — **Market Update #7: The AI trade is back, but narrow (Nov 11, 2026)**: CoreWeave's beat lifted chips 5.7% and the S&P 500 1.31%, but the average stock lagged; Nvidia then fell 8% after hours on CEO reports
- [`ARC Research Daily Market Update — Nov 10, 2026.pdf`](./Finance/market-update/ARC%20Research%20Daily%20Market%20Update%20%E2%80%94%20Nov%2010%2C%202026.pdf) · 35 slides — **Market Update #6: Hot CPI, a narrow slip, Nvidia hit (Nov 10, 2026)**: hot October CPI (+0.4%) lifted the 2-year yield ~19bp; the S&P 500 slipped 0.38%, mostly on Nvidia's 5.5% drop, as CoreWeave beat
- [`ARC Research Daily Market Update — Nov 9, 2026.pdf`](./Finance/market-update/ARC%20Research%20Daily%20Market%20Update%20%E2%80%94%20Nov%209%2C%202026.pdf) · 28 slides — **Market Update #5: A broad 2% rebound, minus Nvidia (Nov 9, 2026)**: every major index gained over 2% as oil slid and chips bounced; Nvidia fell 4.2% on a board inquiry, with CPI next
- [`Weekly Market Update — Nov 6, 2026.pdf`](./Finance/market-update/Weekly%20Market%20Update%20%E2%80%94%20Nov%206%2C%202026.pdf) · 55 slides — **Market Update #4: The AI unwind (Nov 2–6, 2026)**: an election rally, then the Nov 5 AI crash: chips fell 12.1% on the week; the rotation, the fundamentals and Asia
- [`Weekly Market Update — Oct 30, 2026.pdf`](./Finance/market-update/Weekly%20Market%20Update%20%E2%80%94%20Oct%2030%2C%202026.pdf) · 40 slides — **Market Update #3: Rotation week: tech sinks, small caps hold (Oct 26–30, 2026)**: money left megacap tech for small caps as Alphabet and Intel sank, the Fed held 10–2 and Anthropic filed its S-1
- [`Weekly Market Update — Oct 16, 2026.pdf`](./Finance/market-update/Weekly%20Market%20Update%20%E2%80%94%20Oct%2016%2C%202026.pdf) · 38 slides — **Market Update #2: Tech blinks, the Dow holds (Oct 12–16, 2026)**: money left AI hardware and AI credit for defensives and energy, as CoreWeave fell and oil topped $100
- [`Weekly Market Update — Sept 18, 2026.pdf`](./Finance/market-update/Weekly%20Market%20Update%20—%20Sept%2018,%202026.pdf) · 28 slides — **Market Update #1** (week ending Sept 18, 2026): central banks hiking into $100 oil; equities, global rates, FX, commodities, Bitcoin, Japan, AI, and the Anthropic IPO
- [`llm-public-markets.pdf`](./Finance/market-update/llm-public-markets.pdf) · 55 slides — **How LLMs Became a Capital Markets Story**: how LLMs work, why better models need far more capital, and how debt and equity markets now shape the AI buildout
- [`The Long-Term Macro Portfolio.pdf`](./Finance/market-update/The%20Long-Term%20Macro%20Portfolio.pdf) · 80 slides — **The Long-Term Macro Portfolio (Dec 7, 2026)**: six themes to own for 5–10 years (AI 30%, energy and nuclear 20%, aging populations 15%, defense and space 15%, India and Vietnam 10%, gold and silver 10%) and why long bonds stopped hedging
- [`How we got to the AI trade.pdf`](./Finance/market-update/How%20we%20got%20to%20the%20AI%20trade.pdf) · 116 slides — **How we got to the AI trade (Nov 11, 2026)**: eight chapters from ChatGPT in late 2022 to the November 2026 selloff: Nvidia's run, power and TSMC, the memory squeeze, DeepSeek, circular deals and the IPOs · [watch the talk](https://archresearch.substack.com/p/special-topic-6-how-we-got-to-the)
- [`Data Centers on the Ballot.pdf`](./Finance/market-update/Data%20Centers%20on%20the%20Ballot.pdf) · 28 slides — **Data Centers on the Ballot (Nov 5, 2026)**: a 50-state rules index, $450B of announced projects, what the 2026 winners said, and voters turning against them · [watch the talk](https://archresearch.substack.com/p/data-center-buildout-not-to-be-worried)
- [`Brazil 2026.pdf`](./Finance/market-update/Brazil%202026.pdf) · 57 slides — **Brazil 2026: the runoff, the market, the Congress (Oct 8, 2026)**: Brazil's Lula vs Flávio Bolsonaro runoff, how markets reacted, the new Congress and the macro backdrop
- [`Where Money Goes Next.pdf`](./Finance/market-update/Where%20Money%20Goes%20Next.pdf) · 23 slides — **Where Money Goes Next (Sep 28, 2026)**: how AI, energy, government debt, metals and crypto connect, and where capital may be positioned next

---

## Getting Started

Browse the slides by navigating into the relevant folder:
- [`/AI/public-workshop`](./AI/public-workshop) — Invited workshops and talks on AI and trends in AI
- [`/AI/student-club-education`](./AI/student-club-education) — Agentic AI @ UIUC club lectures and Claude Code workshops
- [`/AI/ai-update`](./AI/ai-update) — Weekly Substack AI landscape update
- [`/AI/education/personal-education`](./AI/education/personal-education) — Slides from my personal YouTube education videos
- [`/AI/education/quantitative-analyst-course`](./AI/education/quantitative-analyst-course) — Gies MSBA workshop series on agents, ML, and finance
- [`/Finance/workshop`](./Finance/workshop) — Invited finance workshops on markets
- [`/Finance/student-club-education`](./Finance/student-club-education) — Macro Investing Association lectures
- [`/Finance/market-update`](./Finance/market-update) — Weekly Substack market update decks

All slides are provided as PDF files and can be opened with any standard PDF viewer.
