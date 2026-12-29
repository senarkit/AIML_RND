# Forward Deployed Engineering — Day 10: Harness Engineering (Reasoning Loop, Tools, Memory, Context)

> Part of the [FDE Roadmap](README.md) — Day 10 of 13.

## Core idea

Giving an LLM access to ten APIs does not make a production-ready AI agent — handing a monkey a laptop doesn't make it a software engineer. The model is the easy part; building a reliable system around it (the harness) is the real engineering.

```mermaid
flowchart LR
    PER["Perceive<br/>understand request"] --> REA["Reason<br/>decide action"] --> ACT["Act<br/>call tool"] --> OBS["Observe<br/>check result"]
    OBS -->|"goal not met"| PER
    OBS -->|"goal met"| DONE["Done"]
    MEM["Memory: short-term + long-term<br/>(what it can remember)"] -.-> PER
    CTX["Context management<br/>(what it needs right now)"] -.-> REA
```

## The Reasoning Loop

An agent works in a loop, not a single shot:

1. **Perceive** — understand the problem/request.
2. **Reason** — decide what action to take.
3. **Act** — call a tool.
4. **Observe** — look at the result, then loop again.

Example: "Analyse my DSA performance and make a 7-day study plan" — the agent perceives the request, reasons about what data it needs, acts by fetching performance data, observes the result, and continues until the plan is ready.

## Tools: least privilege

Do not give the agent every tool. An agent checking student performance has no business holding a delete-account API.

Tool types:
- **Read** — fetch data (e.g., read scores).
- **Write** — create/update data (e.g., save the study plan).
- **Execution** — run actions/code.

Rule: grant only the access the task actually needs.

## Memory vs context management

These are different things:

- **Memory** decides what the agent *can remember*:
  - **Short-term memory** — current session information.
  - **Long-term memory** — information from past sessions (e.g., last week's study plan when the student returns).
- **Context management** decides what the agent *needs to know right now*.

## Context management in practice

The LLM's context window is limited. Don't carry the whole library to read one chapter, and don't dump all memory into every call. Instead:

- **Summarise** old steps.
- **Retrieve** only relevant information.
- **Maintain running state** for the current task.

## One-line summary

A production agent = reasoning loop (perceive → reason → act → observe) + least-privilege tools + memory for what it can remember + context management for what it needs now. Buying the model is easy; the harness is the engineering.

---

← [Forward Deployed Engineering — Day 9: LLM Patterns, RAG vs Fine-Tuning](fde-day9-llm-patterns-rag-vs-finetuning.md) · [Index](README.md) · [Forward Deployed Engineering — Day 11: Guardrails, Observability & AI Review](fde-day11-guardrails-observability-review.md) →
