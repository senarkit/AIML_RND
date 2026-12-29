# Forward Deployed Engineering — Day 12: Multi-Agent Orchestration

> Part of the [FDE Roadmap](README.md) — Day 12 of 13.

## Core idea

Hiring five developers doesn't run a company — they need coordination. Same with AI agents: multiple specialised agents only work with coordination, and that coordination is **multi-agent orchestration**.

Stuffing ten agents into every problem is not engineering.

```mermaid
flowchart TD
    START["Problem"] --> SINGLE{"Single agent<br/>enough?"}
    SINGLE -->|"Yes"| ONE["Build one agent<br/>(cheaper, simpler)"]
    SINGLE -->|"No"| PAT{"Pick pattern"}
    PAT --> SEQ["Sequential<br/>output → input"]
    PAT --> PAR["Parallel<br/>independent, together"]
    PAT --> LOOP["Loop<br/>evaluate → improve"]
    PAT --> HIER["Hierarchical<br/>boss + workers"]
    PAT --> HAND["Handoff<br/>transfer responsibility"]
    SEQ & PAR & LOOP & HIER & HAND --> PROD["Handle: state · failure isolation ·<br/>observability · token budget"]
```

## The 5 orchestration patterns

1. **Sequential** — one agent's output is the next agent's input.
2. **Parallel** — independent agents work on the task at the same time.
3. **Loop** — evaluate the output, improve it, repeat until quality criteria are met.
4. **Hierarchical** — one boss agent delegates to worker agents.
5. **Handoff** — one agent transfers responsibility to another.

## The cost of more agents

Every additional agent increases:
- **cost** (more model calls/tokens),
- **latency** (more steps and coordination),
- **debugging complexity**.

## Production concerns

With multiple agents you must handle:
- **State management** — shared state across agents.
- **Failure isolation** — one agent's failure shouldn't crash the whole system.
- **Observability** — tracing across agents.
- **Token budget** — total spend across all agents.

## Engineering judgement

Try to solve the problem with a **single agent first**. Add multiple agents only when genuinely needed.

Building a complex architecture is not talent. Solving a complex problem with a simple architecture is.

## One-line summary

Multi-agent means orchestration patterns (sequential, parallel, loop, hierarchical, handoff) plus state, failure isolation, observability, and budget control — and only when a single agent truly isn't enough.

---

← [Forward Deployed Engineering — Day 11: Guardrails, Observability & AI Review](fde-day11-guardrails-observability-review.md) · [Index](README.md) · [Forward Deployed Engineering — Day 13: Choosing an Agentic Framework](fde-day13-choosing-agentic-framework.md) →
