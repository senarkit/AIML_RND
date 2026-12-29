<div align="center">

![Day 11 of 13](https://img.shields.io/badge/Day%2011%20%2F%2013-0f172a?style=flat-square)
![Track: Technical Depth](https://img.shields.io/badge/Track-Technical%20Depth-f59e0b?style=flat-square)

# Forward Deployed Engineering — Day 11: Guardrails, Observability & AI Review

`▰▰▰▰▰▰▰▰▰▰▰▱▱` · **11 / 13** · [← Day 10](fde-day10-harness-reasoning-loop-memory.md) · [📚 Index](README.md) · [Day 12 →](fde-day12-multi-agent-orchestration.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Giving an AI agent full autonomy is not smart — it's risky. You fitted the accelerator; who fits the brakes? The brakes are **guardrails**.

**Example risk:** a student asks the AI learning assistant to show another student's personal data. Without guardrails, it just might.

```mermaid
flowchart TD
    REQ["<b>User Request</b>"]:::neutral --> G["<b>Guardrails</b><br/>scope · budget · output · permission"]:::warn
    G --> AGENT["<b>Agent Acts</b>"]:::tech
    AGENT --> TRACE["<b>Observability</b><br/>execution trace: calls · tokens · errors"]:::foundation
    AGENT --> REV{"<b>AI Review</b><br/>self-reflection / critic"}:::decision
    REV -->|"Pass"| OUT(["<b>Answer to User</b>"]):::outcome
    REV -->|"Fail, retries left"| AGENT
    REV -->|"Retry limit / sensitive"| HUMAN(["<b>Human Escalation</b><br/>approve / reject"]):::lifecycle

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef warn fill:#fef2f2,stroke:#ef4444,stroke-width:1.8px,color:#7f1d1d
    classDef tech fill:#fffbeb,stroke:#f59e0b,stroke-width:1.8px,color:#78350f
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef decision fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:2px,color:#134e4a
```

---

## The 4 Guardrails

| # | Guardrail | What It Controls |
| :---: | :--- | :--- |
| **1** | **Scope limits** | What the agent is allowed to do |
| **2** | **Budget ceilings** | How much it is allowed to spend (tokens / API cost) |
| **3** | **Output filters** | What it is allowed to say |
| **4** | **Permission controls** | What data it is allowed to access |

---

## Observability: The Agent's CCTV

If the agent still gives a wrong answer, you need to see what happened. Keep an **execution trace** of:

- Which **API calls** were made
- Their **results**
- **Tokens consumed**
- Where **errors** occurred

> [!WARNING]
> Without traces, debugging an agent is guessing.

---

## AI Review Loop

Check the agent's answer before it reaches the user:

| Mechanism | How It Works | Trade-off |
| :--- | :--- | :--- |
| **Self-reflection** | The same model reviews its own output | Lower cost, potential blind spots |
| **Critic model** | A second model checks the output | Extra cost on every answer — apply where risk justifies it |

Wrong answer? Regenerate — **but only within a retry limit**, otherwise the customer's API budget burns away.

---

## Human Escalation

> [!CAUTION]
> When the retry limit is exhausted, or the decision is sensitive (e.g., *"Should I approve this refund?"*), **escalate to a human** for approve / reject.

> [!NOTE]
> **One-line summary:** A good AI agent is not one that takes every decision itself — it's one that knows when to decide and when to ask a human. Guardrails + observability + review loop + human escalation.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 10: Reasoning Loop & Memory](fde-day10-harness-reasoning-loop-memory.md) | [📚 Index](README.md) | [Day 12: Multi-Agent Orchestration →](fde-day12-multi-agent-orchestration.md) |
