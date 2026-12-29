<div align="center">

![Day 13 of 13](https://img.shields.io/badge/Day%2013%20%2F%2013-0f172a?style=flat-square)
![Track: Technical Depth](https://img.shields.io/badge/Track-Technical%20Depth-f59e0b?style=flat-square)
![Roadmap Complete](https://img.shields.io/badge/Status-Finale-10b981?style=flat-square)

# Forward Deployed Engineering — Day 13: Choosing an Agentic Framework

`▰▰▰▰▰▰▰▰▰▰▰▰▰` · **13 / 13** · [← Day 12](fde-day12-multi-agent-orchestration.md) · [📚 Index](README.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Don't choose a framework because it's popular — architecture decisions aren't influencer hires. Choose by the problem.
>
> **Problem first. Framework second.**

```mermaid
flowchart TD
    P["<b>Problem First</b>"]:::neutral --> Q{"What do you need?"}:::decision
    Q -->|"RAG + tools"| LC["LangChain"]:::tech
    Q -->|"Branching, loops, state"| LG["LangGraph"]:::tech
    Q -->|"Specialist agent team"| CREW["CrewAI"]:::tech
    Q -->|"GPT agents + handoffs"| OAI["OpenAI Agents SDK"]:::foundation
    Q -->|"Gemini ecosystem"| ADK["Google ADK"]:::foundation
    Q -->|"Microsoft / AWS"| MS["Agent Framework / Strands"]:::lifecycle
    Q -->|"Type-safe Python"| PYD["Pydantic AI"]:::lifecycle
    Q -->|"TypeScript"| TS["Mastra / Vercel AI SDK"]:::lifecycle

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef tech fill:#fef3c7,stroke:#d97706,stroke-width:1.8px,color:#78350f
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
```

---

## Framework by Problem Type

| Need | Framework |
| :--- | :--- |
| RAG + tool integrations | **LangChain** |
| Branching, loops, state management | **LangGraph** |
| Team of specialist agents | **CrewAI** |
| GPT-based agents + handoffs | **OpenAI Agents SDK** |
| Gemini ecosystem | **Google ADK** |
| Microsoft ecosystem | **Microsoft Agent Framework** *(AutoGen is in maintenance mode; stay updated)* |
| AWS ecosystem | **Strands Agents** |
| Type-safe Python agents | **Pydantic AI** |
| TypeScript | **Mastra**, **Vercel AI SDK** |

---

## Learn Fundamentals, Not Every Framework

You don't need to memorise all frameworks. Master the **four fundamentals** that transfer across every one of them:

| # | Transferable Fundamental | Roadmap Connection |
| :---: | :--- | :---: |
| **1** | **Orchestration** | [Day 12](fde-day12-multi-agent-orchestration.md) |
| **2** | **Memory** | [Day 10](fde-day10-harness-reasoning-loop-memory.md) |
| **3** | **Tool calling** | [Day 10](fde-day10-harness-reasoning-loop-memory.md) |
| **4** | **Observability** | [Day 11](fde-day11-guardrails-observability-review.md) |

---

## Don't Migrate a Working Customer System Lightly

> [!CAUTION]
> If the customer already uses another framework, do **not** push a migration without a solid technical reason. You'll leave the project; the customer lives with the maintenance pain.

> [!NOTE]
> **One-line summary:** Pick the framework that fits the problem and the customer's ecosystem, invest in transferable fundamentals, and never migrate a working system for fashion.

---

<div align="center">

### 🎉 End of Roadmap

You've reached **Day 13 of 13** — head back to the **[📚 Full Roadmap Index](README.md)** to review the whole sequence or track your progress.

</div>

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 12: Multi-Agent Orchestration](fde-day12-multi-agent-orchestration.md) | [📚 Index](README.md) | — |
