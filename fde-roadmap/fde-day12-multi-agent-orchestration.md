<div align="center">

![Day 12 of 13](https://img.shields.io/badge/Day%2012%20%2F%2013-0f172a?style=flat-square)
![Track: Technical Depth](https://img.shields.io/badge/Track-Technical%20Depth-f59e0b?style=flat-square)

# Forward Deployed Engineering — Day 12: Multi-Agent Orchestration

`▰▰▰▰▰▰▰▰▰▰▰▰▱` · **12 / 13** · [← Day 11](fde-day11-guardrails-observability-review.md) · [📚 Index](README.md) · [Day 13 →](fde-day13-choosing-agentic-framework.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Hiring five developers doesn't run a company — they need coordination. Same with AI agents: multiple specialised agents only work with coordination, and that coordination is **multi-agent orchestration**.
>
> **Stuffing ten agents into every problem is not engineering.**

```mermaid
flowchart TD
    START["<b>Problem</b>"]:::neutral --> SINGLE{"Single agent<br/>enough?"}:::decision
    SINGLE -->|"Yes"| ONE(["<b>Build One Agent</b><br/>cheaper · simpler"]):::outcome
    SINGLE -->|"No"| PAT{"Pick pattern"}:::decision
    PAT --> SEQ["<b>Sequential</b><br/>output → input"]:::tech
    PAT --> PAR["<b>Parallel</b><br/>independent, together"]:::tech
    PAT --> LOOP["<b>Loop</b><br/>evaluate → improve"]:::tech
    PAT --> HIER["<b>Hierarchical</b><br/>boss + workers"]:::tech
    PAT --> HAND["<b>Handoff</b><br/>transfer responsibility"]:::tech
    SEQ & PAR & LOOP & HIER & HAND --> PROD["<b>Production Concerns</b><br/>state · failure isolation · observability · token budget"]:::foundation

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
    classDef tech fill:#fef3c7,stroke:#d97706,stroke-width:1.8px,color:#78350f
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
```

---

## The 5 Orchestration Patterns

| # | Pattern | How Agents Coordinate |
| :---: | :--- | :--- |
| **1** | **Sequential** | One agent's output is the next agent's input |
| **2** | **Parallel** | Independent agents work on the task at the same time |
| **3** | **Loop** | Evaluate the output, improve it, repeat until quality criteria are met |
| **4** | **Hierarchical** | One boss agent delegates to worker agents |
| **5** | **Handoff** | One agent transfers responsibility to another |

---

## The Cost of More Agents

> [!WARNING]
> Every additional agent increases:
> - **Cost** — more model calls and tokens
> - **Latency** — more steps and coordination
> - **Debugging complexity** — harder to trace what went wrong

## Production Concerns

With multiple agents you must handle:

| Concern | Why It Matters |
| :--- | :--- |
| **State management** | Shared state across agents |
| **Failure isolation** | One agent's failure shouldn't crash the whole system |
| **Observability** | Tracing across agents |
| **Token budget** | Total spend across all agents |

---

## Engineering Judgement

> [!TIP]
> Try to solve the problem with a **single agent first**. Add multiple agents only when genuinely needed.
>
> *Building a complex architecture is not talent. Solving a complex problem with a simple architecture is.*

> [!NOTE]
> **One-line summary:** Multi-agent means orchestration patterns (sequential, parallel, loop, hierarchical, handoff) plus state, failure isolation, observability, and budget control — and only when a single agent truly isn't enough.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 11: Guardrails & Observability](fde-day11-guardrails-observability-review.md) | [📚 Index](README.md) | [Day 13: Choosing a Framework →](fde-day13-choosing-agentic-framework.md) |
