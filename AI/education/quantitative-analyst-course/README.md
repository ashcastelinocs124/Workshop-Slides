# Gies MSBA Workshop Series — AI, ML, and Financial Markets

Lecture slides from a nine-session workshop series I designed and taught for the **Gies College of Business MSBA program** (University of Illinois Urbana-Champaign, Fall 2026). The series takes students from their first AI agent, through the machine-learning foundations behind it, to using both in real investment research — the toolkit of a modern **quantitative analyst**.

---

## Background

Quant and research roles increasingly expect analysts to build their own tooling: agents that gather and summarize evidence, ML models that score and forecast, and the judgment to know when neither is the right answer. This series was built to close that gap for business-analytics students who know some Python but have never shipped an agent or a model.

Three ideas shaped the design:

- **One story, start to finish.** Every chapter is set at **Champaign Capital Research**, a fictional independent equity research firm adopting agents and ML one careful step at a time. Students play the firm's **new quantitative analyst**, and each chapter hands them a real task from that job — they do the work rather than watch demos.
- **Hands-on by default.** Each session pairs the slides here with an interactive online textbook: code that runs in the browser, an instant-feedback checkpoint quiz, and a Colab exercise using the campus LLM service. No local setup required.
- **Judgment over tools.** Everything before session 7 is a tool. Session 7 is where students decide which one to reach for — ML, an agent, or neither — before applying it all to financial markets.

Workshop site (interactive textbook): [dl-msba-workshop.azurewebsites.net](https://dl-msba-workshop.azurewebsites.net/intro.html)

---

## Curriculum

Nine Friday sessions, two hours each, in four parts:

| Part | # | Session | Date |
|------|---|---------|------|
| **I · Agents** | 1 | Introduction to AI Agents | Sep 18 |
| | 2 | Prompt and Context Engineering | Sep 25 |
| | 3 | Memory, Retrieval and RAG | Oct 2 |
| **II · Machine Learning** | 4 | ML Foundations I | Oct 16 |
| | 5 | ML Foundations II | Oct 23 |
| **III · Systems & Decisions** | 6 | Agent Systems | Oct 30 |
| | 7 | When to Use ML, Agents, or Neither | Nov 6 |
| **IV · Finance** | 8 | Financial Markets and AI as an Investment Theme | Nov 13 |
| | 9 | AI for Financial and Investment Research | Dec 4 |

Every chapter follows the same shape: **Objectives → Concepts → Try it → Checkpoint → Exercise**.

---

## Slides

| File | Session | Slides |
|------|---------|--------|
| [`msba-ch00-workshop-intro.pdf`](./msba-ch00-workshop-intro.pdf) | Series kickoff — the setting, your role, the nine-week plan, and setup | 12 |
| [`msba-ch01-intro-to-ai-agents.pdf`](./msba-ch01-intro-to-ai-agents.pdf) | Chapter 1 — tell an agent from a workflow, name the three parts every agent has, and design a tool schema that keeps one in bounds | 47 |
| [`workshop-2-prompt-context-engineering.pdf`](./workshop-2-prompt-context-engineering.pdf) | Chapter 2 — prompt and context engineering | |
| [`workshop-3-memory-retrieval-rag.pdf`](./workshop-3-memory-retrieval-rag.pdf) | Chapter 3 — memory, retrieval and RAG: how an agent finds what it never read and remembers what it was told | 94 |
| [`workshop-4-ml-foundations-1.pdf`](./workshop-4-ml-foundations-1.pdf) | Chapter 4 — ML foundations I: supervised learning from data to a tested model (data representation, linear regression, loss, gradient descent, evaluation) | 107 |
| [`workshop-5-ml-foundations-2.pdf`](./workshop-5-ml-foundations-2.pdf) | Chapter 5 — ML foundations II: unsupervised learning (clustering, dimensionality reduction, anomaly detection) | 81 |
| [`workshop-6-self-learning-agents.pdf`](./workshop-6-self-learning-agents.pdf) | Chapter 6 — building self-learning AI agents: the learning harness, memory and experience, recursive language models, rewards and continual learning, evaluation | 195 |
| [`workshop-9-coding-agents-multi-agent-systems.pdf`](./workshop-9-coding-agents-multi-agent-systems.pdf) | Chapter 9 — coding agents and multi-agent systems: from autocomplete to AI teammates, how agents plug into tools, and when a team of agents beats one | 59 |
| [`Jev-tech-education.pdf`](./Jev-tech-education.pdf) | Walkthrough — TypeSafe Jev, a System-1 model that returns typed answers (choice / score / yes-no) with probabilities instead of text | |

## Notebooks

| File | What it does |
|------|--------------|
| [`jev_ticket_triage.ipynb`](./jev_ticket_triage.ipynb) | Support-ticket triage with TypeSafe Jev in Colab — routes each ticket to a department, flags urgency, and scores frustration |

Decks for later chapters are added here as each session is delivered.

---

## Videos

Recorded sessions from the series on YouTube:

- [Recording 1](https://www.youtube.com/watch?v=6wJaIfLtamU)
- [Recording 2](https://www.youtube.com/watch?v=70fGo-DmbZE)
- [Recording 3](https://www.youtube.com/watch?v=TuWWd335S1c)
- [Quick walkthrough over Jev](https://www.youtube.com/watch?v=W8pP1qTRja4)
- [Session 3 — RAG & Agent Memory](https://www.youtube.com/watch?v=Rx-BJtDumqU)
- [Session 4 — ML Foundations I](https://www.youtube.com/watch?v=cr98B6VnI1k)
- [Session 5 — ML Foundations II](https://www.youtube.com/watch?v=bg_Mn7bUbMI)
- [Session 6 — Building Self-Learning AI Agents](https://www.youtube.com/watch?v=BbT-xdsY3f8)
- [Session 9 — Coding Agents, Multi-Agent Systems and a Research Agent](https://www.youtube.com/watch?v=6pdjKFzR_zE)

---

## Related

- [`../personal-education/`](../personal-education/) — the standalone **AI Engineering Education Series** decks (prompt → context → harness → loop → graph)
- [`../../../Finance`](../../../Finance) — macro investing and global markets lectures that complement Part IV
