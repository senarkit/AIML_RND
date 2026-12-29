<div align="center">

![Day 3 of 13](https://img.shields.io/badge/Day%2003%20%2F%2013-0f172a?style=flat-square)
![Track: Customer Lifecycle](https://img.shields.io/badge/Track-Customer%20Lifecycle-14b8a6?style=flat-square)

# Forward Deployed Engineering — Day 3: Scoping Before Coding

`▰▰▰▱▱▱▱▱▱▱▱▱▱` · **3 / 13** · [← Day 2](fde-day2-customer-discovery.md) · [📚 Index](README.md) · [Day 4 →](fde-day4-poc-sprint.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Understanding the customer's problem does **not** mean coding starts immediately.
>
> **1. Discovery** (understand the problem) → **2. Scoping** (set the boundary) → **3. Engineering** (only then write code).
>
> An engineer is made by good decisions, not by how fast they open the laptop.

```mermaid
flowchart TD
    A["<b>1. Discovery</b><br/>understand the problem"]:::neutral --> B["<b>2. Scoping</b><br/>set the boundary"]:::lifecycle
    B --> C["<b>3. Engineering</b><br/>write code"]:::outcome
    B --> SD["<b>Scope Document</b>"]:::foundation
    SD --> S1["Problem statement"]:::item
    SD --> S2["Success metric"]:::item
    SD --> S3["Data sources"]:::item
    SD --> S4["Technical dependencies"]:::item
    SD --> S5["<b>Out of scope</b>"]:::warn
    SD --> S6["Timeline"]:::item

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:2px,color:#134e4a
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef item fill:#ffffff,stroke:#94a3b8,stroke-width:1.2px,color:#1e293b
    classDef warn fill:#fef2f2,stroke:#ef4444,stroke-width:1.8px,color:#7f1d1d
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
```

---

## 1. Write a Scope Document First

Before building, put the agreement between customer and engineer in writing. It must contain **six things**:

| # | Section | What It Locks Down |
| :---: | :--- | :--- |
| **1** | **Problem statement** | What exactly is broken or slow |
| **2** | **Success metric** | How everyone will know it worked |
| **3** | **Data sources** | Where the data lives and who owns it |
| **4** | **Technical dependencies** | APIs, access, systems it must connect to |
| **5** | **Out of scope** | What is explicitly *not* being built |
| **6** | **Timeline** | What ships, and by when |

> [!WARNING]
> **Why "out of scope" matters most:** Without a written boundary, scope creep is guaranteed — today a chatbot, tomorrow a dashboard, the day after a mobile app, on the same budget. Defining out-of-scope items protects both the timeline and the relationship.

Key questions to answer before coding: ***What*** is being built, ***how much*** of it, and ***by when***?

---

## 2. Translation Ladder: Business Problem → Technical Solution

Convert a business problem into a technical design in this order — deciding the **AI component last**:

| Step | Layer | Example / Focus |
| :---: | :--- | :--- |
| **1** | **Business pain** | A lawyer spends ~3 hours reviewing one contract |
| **2** | **User workflow** | How the user actually works today |
| **3** | **Data flow** | Where data enters, moves, and exits |
| **4** | **System integration** | Which existing systems must connect |
| **5** | **AI component** | *Only now* decide where AI fits |

---

## 3. Minimal AI Component Principle

Use the smallest AI piece that delivers the value; keep the rest manual or conventional.

**Contract-review example** — instead of an autonomous agent that reads email, reviews the contract, and approves it:

| Handled by AI | Kept Manual |
| :--- | :--- |
| Extract clauses | Email handling |
| Compare clauses against standard terms | Final approval |
| Generate a deviation report | — |

Less complexity, more value, fewer failure modes.

---

## 4. Scoping Spike Before Committing

If data availability is uncertain, run a **1–2 day investigation** before promising anything:

- [ ] Is the data actually accessible?
- [ ] In what format?
- [ ] What is its quality?

> [!TIP]
> **Investigate first, commit second.** Saying no upfront beats making excuses three weeks later if the project cannot be delivered.

---

## 5. Choose the Architecture by Problem Type

| Need | Architecture |
| :--- | :--- |
| Pull structured information out of documents | **Structured LLM extraction** |
| Answer questions from a knowledge base | **RAG** (retrieval-augmented generation) |
| Multi-step tasks needing tools | **Agentic workflow** |

Use constrained LLM output where possible. Do not apply the heaviest AI approach everywhere — match the architecture to the problem.

---

## 6. Calculate Cost Before Building

A proof-of-concept and production have completely different economics. Estimate:

- **Token consumption** per request
- **Request volume** (daily / monthly)
- **Latency** under real load
- **Total operating cost** at production scale

---

## 7. Maintain a Risk Register

List each risk with **probability**, **impact**, and a **mitigation plan**. Typical FDE risks to track:

| Typical FDE Risk | Probability | Impact | Mitigation Plan |
| :--- | :---: | :---: | :--- |
| Data quality is worse than promised | `TBD` | `TBD` | *Run scoping spike early* |
| API / access approvals get delayed | `TBD` | `TBD` | *Start with mock APIs / sample data* |
| Model fails on domain-specific data | `TBD` | `TBD` | *Benchmark against real evaluation set* |
| Token budget is exceeded | `TBD` | `TBD` | *Estimate volume + enforce ceilings* |
| Latency grows under production load | `TBD` | `TBD` | *Load-test early and track latency* |

> [!NOTE]
> **One-line summary:** Discovery tells you the problem, scoping draws the boundary, and engineering comes after both — scope document, translation ladder, minimal AI, right-sized architecture, honest costing, and a risk register, all before the first line of code.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 2: Customer Discovery](fde-day2-customer-discovery.md) | [📚 Index](README.md) | [Day 4: The POC Sprint →](fde-day4-poc-sprint.md) |
