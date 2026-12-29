<div align="center">

![Day 1 of 13](https://img.shields.io/badge/Day%2001%20%2F%2013-0f172a?style=flat-square)
![Track: Foundation](https://img.shields.io/badge/Track-Foundation-6366f1?style=flat-square)

# Forward Deployed Engineering — Day 1: What Is an FDE?

`▰▱▱▱▱▱▱▱▱▱▱▱▱` · **1 / 13** · [📚 Roadmap Index](README.md) · [Day 2 →](fde-day2-customer-discovery.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> A **Forward Deployed Engineer (FDE)** is an engineer embedded with the customer: they sit where the problem actually lives, understand it in the customer's own context, build a solution that works in that environment, and feed what they learn back into the product.

The role exists because enterprise AI rarely fails on model quality. It fails on unclear problems, inaccessible data, workflows nobody mapped, and systems nobody can operate after the builder leaves. The FDE is the person who closes that gap.

```mermaid
flowchart TD
    CUST["<b>Customer Problem</b><br/>messy · real · specific"]:::neutral --> FDE["<b>Forward Deployed Engineer</b><br/>embedded with the customer"]:::foundation
    FDE --> DISC["<b>Discover + Scope</b><br/>Days 2–3"]:::lifecycle
    DISC --> BUILD["<b>POC + Pilot</b><br/>Days 4–5"]:::lifecycle
    BUILD --> PROD["<b>Production + Handoff</b><br/>Day 6"]:::lifecycle
    PROD --> OUT(["<b>Customer Outcome</b><br/>achieved & sustained"]):::outcome
    FDE --> FEED["<b>Field Feedback</b><br/>Day 7"]:::tech
    FEED --> PRODTEAM["<b>Product Team</b><br/>native capability"]:::tech
    PRODTEAM --> NEXT(["<b>Next Customer</b><br/>starts ahead"]):::outcome

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef tech fill:#fffbeb,stroke:#f59e0b,stroke-width:1.8px,color:#78350f
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
```

---

## FDE vs Adjacent Roles

Many roles touch the same AI system. What separates them is where they sit, what they own, and what *"done"* means.

| Dimension | Data Scientist | ML Engineer | AI Engineer | Software Engineer | Solutions Architect | Consultant | **FDE** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary seat** | Analytics / research team | ML platform team | Product team | Product team | Pre-sales / design | Advisory firm | **Inside the customer** |
| **Core question** | What does the data say? | How do we train and serve models reliably? | How do we build features on LLMs? | How do we build this software well? | How should this be architected? | What should the client do? | **What outcome does this customer need, and how do we get it working here?** |
| **Main output** | Insights, experiments, models | Training pipelines, model serving | LLM features, RAG, agents | Applications and services | Architecture designs | Recommendations | **Working systems in the customer's production** |
| **Works with** | Historical data | Datasets + infra | APIs, prompts, retrieval | Codebase + specs | Diagrams + stakeholders | Interviews + decks | **Live data, real users, messy constraints** |
| **Success measured by** | Insight quality, model accuracy | Model performance at scale | Feature shipped and adopted | Reliable software delivered | Design approved / deal signed | Report delivered | **Customer outcome achieved and sustained** |
| **Customer contact** | Rare | Rare | Occasional | Rare | Frequent, pre-sale | Frequent, advisory | **Constant, hands-on** |
| **Relationship to product** | Informs it | Powers it | Builds on it | Builds it | Explains it | Comments on it | **Improves it from the field** |
| **Typical failure mode** | Insight nobody acts on | Model that never reaches users | Demo that breaks on real data | Software that solves the wrong problem | Design that can't be built as drawn | Advice nobody implements | **Becoming permanent support instead of building independence** |

### The Same Project, Seven Lenses

Take one request: ***"Our support team is drowning; we need an AI chatbot."***

| Role | Focus | Output |
| :--- | :--- | :--- |
| **Data Scientist** | Analyses ticket history: volumes, categories, resolution times, where automation could help. | Evidence |
| **ML Engineer** | If a custom model is needed, builds training and serving for it. | A model endpoint |
| **AI Engineer** | Builds the RAG pipeline and agent on top of an LLM. | A working feature |
| **Software Engineer** | Builds the app, APIs, auth, and integrations with the helpdesk. | Production software |
| **Solutions Architect** | Designs how it fits the customer's stack, security, and scale. | An approved architecture |
| **Consultant** | Assesses readiness, vendors, ROI, and roadmap. | A recommendation |
| **🟣 FDE** | Sits with the support team, discovers the real bottleneck (maybe not tickets at all), scopes a measurable target, proves it on real tickets, pilots with real agents, ships it into their workflow, monitors drift and cost, hands it over, and tells the product team what to build next. | **The outcome — fewer hours per ticket, sustained after they leave** |

### Where FDE Overlaps — and Where It Doesn't

- An FDE uses data science (baselines, evaluation), AI engineering (RAG, agents), and software engineering (production code) — but is **not a substitute** for any of them at depth. Specialists still build the platform and the product.
- An FDE does discovery like a consultant and design like an architect — but unlike both, they **stay to build, ship, and be measured on the result**.
- The FDE's unique ground is the **last mile**: customer-specific data, workflow, integration, adoption, and trust. That is exactly where enterprise AI projects usually die.

> [!TIP]
> **The defining trait:** An FDE owns the **outcome**, not just the deliverable. *"It works on my machine"* is not a sentence an FDE gets to say.

---

## What the Job Actually Involves

| # | Phase | What Happens | Roadmap Link |
| :---: | :--- | :--- | :---: |
| **1** | **Discovery** | Find the real problem behind the requested solution | [Day 2](fde-day2-customer-discovery.md) |
| **2** | **Scoping** | Draw the boundary before writing code | [Day 3](fde-day3-scoping-before-coding.md) |
| **3** | **Proving** | A time-boxed POC on real data, then a pilot with real users | [Days 4–5](fde-day4-poc-sprint.md) |
| **4** | **Shipping & handing over** | Production, monitoring, and a customer who can run it without you | [Day 6](fde-day6-handoff-monitoring.md) |
| **5** | **Feeding back** | Turn recurring field problems into product capability | [Day 7](fde-day7-field-feedback-loop.md) |
| **6** | **Technical depth underneath** | RAG, agents, harness engineering, guardrails, orchestration, frameworks | [Days 8–13](fde-day8-rag-vs-agent-harness.md) |

Roughly half the job is customer-facing judgement; half is engineering. Neither half alone makes an FDE.

---

## The Mindset

- **Problem before technology.** Customers ask for chatbots; they need outcomes.
- **Evidence over assumptions.** Baselines, measurable targets, evaluation before architecture.
- **Smallest thing that delivers value.** Minimal AI, single agent first, simple patterns before multi-agent systems.
- **Build for independence.** Success is the customer running, monitoring, debugging, and maintaining the system without you.
- **Know when to stop, pivot, or escalate.** Engineering judgement includes saying no early, and asking a human when the agent shouldn't decide.

---

## Skills Map

| Area | What It Covers | Where in This Roadmap |
| :--- | :--- | :---: |
| **Customer discovery** | Stakeholders, workflow mapping, baselines | [Day 2](fde-day2-customer-discovery.md) |
| **Scoping & estimation** | Scope documents, cost, risk registers | [Day 3](fde-day3-scoping-before-coding.md) |
| **Experimentation** | POC sprints, pilots, shadow mode | [Days 4–5](fde-day4-poc-sprint.md) |
| **Production engineering** | Monitoring, handoff, human-in-the-loop | [Day 6](fde-day6-handoff-monitoring.md) |
| **Product thinking** | Noise vs signal, field feedback | [Day 7](fde-day7-field-feedback-loop.md) |
| **LLM systems** | RAG, patterns, fine-tuning trade-offs | [Days 8–9](fde-day8-rag-vs-agent-harness.md) |
| **Agent engineering** | Harness, guardrails, orchestration, frameworks | [Days 10–13](fde-day10-harness-reasoning-loop-memory.md) |

## How to Use This Roadmap

Read **Days 2–7** first for the customer lifecycle — that is what distinguishes an FDE from an AI engineer. Then **Days 8–13** for the technical depth that makes the systems survive production. Each day is self-contained, but the sequence is the job.

> [!NOTE]
> **One-line summary:** An FDE is an engineer deployed into the customer's world who owns the outcome end to end: discover the real problem, scope it, prove it, ship it, hand it over, and make the product better for the next customer.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| — | [📚 Index](README.md) | [Day 2: Customer Discovery →](fde-day2-customer-discovery.md) |
