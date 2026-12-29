<div align="center">

![Day 10 of 13](https://img.shields.io/badge/Day%2010%20%2F%2013-0f172a?style=flat-square)
![Track: Technical Depth](https://img.shields.io/badge/Track-Technical%20Depth-f59e0b?style=flat-square)

# Forward Deployed Engineering — Day 10: Harness Engineering (Reasoning Loop, Tools, Memory, Context)

`▰▰▰▰▰▰▰▰▰▰▱▱▱` · **10 / 13** · [← Day 9](fde-day9-llm-patterns-rag-vs-finetuning.md) · [📚 Index](README.md) · [Day 11 →](fde-day11-guardrails-observability-review.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Giving an LLM access to ten APIs does **not** make a production-ready AI agent — handing a monkey a laptop doesn't make it a software engineer. The model is the easy part; building a reliable system around it (**the harness**) is the real engineering.

```mermaid
flowchart LR
    PER["<b>Perceive</b><br/>understand request"]:::tech --> REA["<b>Reason</b><br/>decide action"]:::tech --> ACT["<b>Act</b><br/>call tool"]:::tech --> OBS["<b>Observe</b><br/>check result"]:::tech
    OBS -->|"goal not met"| PER
    OBS -->|"goal met"| DONE(["<b>Done</b>"]):::outcome
    MEM["<b>Memory</b><br/>short-term + long-term<br/>(what it can remember)"]:::foundation -.-> PER
    CTX["<b>Context Management</b><br/>(what it needs right now)"]:::lifecycle -.-> REA

    classDef tech fill:#fffbeb,stroke:#f59e0b,stroke-width:1.8px,color:#78350f
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
```

---

## The Reasoning Loop

An agent works in a **loop**, not a single shot:

| Step | Phase | Purpose |
| :---: | :--- | :--- |
| **1** | **Perceive** | Understand the problem / request |
| **2** | **Reason** | Decide what action to take |
| **3** | **Act** | Call a tool |
| **4** | **Observe** | Look at the result, then loop again |

**Example:** *"Analyse my DSA performance and make a 7-day study plan"* — the agent perceives the request, reasons about what data it needs, acts by fetching performance data, observes the result, and continues until the plan is ready.

---

## Tools: Least Privilege

> [!WARNING]
> Do not give the agent every tool. An agent checking student performance has no business holding a `delete-account` API.

| Tool Type | Capability | Example |
| :--- | :--- | :--- |
| **Read** | Fetch data | Read student scores |
| **Write** | Create / update data | Save the study plan |
| **Execution** | Run actions / code | Execute approved operations |

**Rule:** Grant only the access the task actually needs.

---

## Memory vs Context Management

These are different things:

| Concept | Question It Answers | Types / Practice |
| :--- | :--- | :--- |
| **Memory** | What the agent *can remember* | **Short-term** (current session info) · **Long-term** (past sessions, e.g., last week's study plan when the student returns) |
| **Context management** | What the agent *needs to know right now* | **Summarise** old steps · **Retrieve** only relevant info · **Maintain running state** for the current task |

> [!TIP]
> The LLM's context window is limited. Don't carry the whole library to read one chapter, and don't dump all memory into every call.

> [!NOTE]
> **One-line summary:** A production agent = reasoning loop (perceive → reason → act → observe) + least-privilege tools + memory for what it can remember + context management for what it needs now. Buying the model is easy; the harness is the engineering.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 9: LLM Patterns & Fine-Tuning](fde-day9-llm-patterns-rag-vs-finetuning.md) | [📚 Index](README.md) | [Day 11: Guardrails & Observability →](fde-day11-guardrails-observability-review.md) |
