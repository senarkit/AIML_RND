# Forward Deployed Engineering — Day 11: Guardrails, Observability & AI Review

> Part of the [FDE Roadmap](README.md) — Day 11 of 13.

## Core idea

Giving an AI agent full autonomy is not smart, it's risky. You fitted the accelerator — who fits the brakes? The brakes are **guardrails**.

Example risk: a student asks the AI learning assistant to show another student's personal data. Without guardrails, it just might.

```mermaid
flowchart TD
    REQ["User request"] --> G["Guardrails<br/>scope · budget · output · permission"]
    G --> AGENT["Agent acts"]
    AGENT --> TRACE["Observability<br/>execution trace: calls · tokens · errors"]
    AGENT --> REV{"AI review<br/>self-reflection / critic"}
    REV -->|"Pass"| OUT["Answer to user"]
    REV -->|"Fail, retries left"| AGENT
    REV -->|"Retry limit / sensitive"| HUMAN["Human escalation<br/>approve / reject"]
```

## The 4 guardrails

1. **Scope limits** — what the agent is allowed to do.
2. **Budget ceilings** — how much it is allowed to spend (tokens/API cost).
3. **Output filters** — what it is allowed to say.
4. **Permission controls** — what data it is allowed to access.

## Observability: the agent's CCTV

If the agent still gives a wrong answer, you need to see what happened. Keep an **execution trace** of:
- which API calls were made,
- their results,
- tokens consumed,
- where errors occurred.

Without traces, debugging an agent is guessing.

## AI Review Loop

Check the agent's answer before it reaches the user:
- **Self-reflection** — the same model reviews its own output.
- **Critic model** — a second model checks the output.

Wrong answer? Regenerate — but only within a **retry limit**, otherwise the customer's API budget burns away. (A critic model on every answer also costs money; apply it where the risk justifies it.)

## Human escalation

When the retry limit is exhausted, or the decision is sensitive (e.g., "Should I approve this refund?"), escalate to a human for approve/reject.

## One-line summary

A good AI agent is not one that takes every decision itself — it's one that knows when to decide and when to ask a human. Guardrails + observability + review loop + human escalation.

---

← [Forward Deployed Engineering — Day 10: Harness Engineering (Reasoning Loop, Tools, Memory, Context)](fde-day10-harness-reasoning-loop-memory.md) · [Index](README.md) · [Forward Deployed Engineering — Day 12: Multi-Agent Orchestration](fde-day12-multi-agent-orchestration.md) →
