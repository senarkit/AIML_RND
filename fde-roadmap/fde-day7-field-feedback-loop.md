<div align="center">

![Day 7 of 13](https://img.shields.io/badge/Day%2007%20%2F%2013-0f172a?style=flat-square)
![Track: Customer Lifecycle](https://img.shields.io/badge/Track-Customer%20Lifecycle-14b8a6?style=flat-square)

# Forward Deployed Engineering — Day 7: The Field Feedback Loop

`▰▰▰▰▰▰▰▱▱▱▱▱▱` · **7 / 13** · [← Day 6](fde-day6-handoff-monitoring.md) · [📚 Index](README.md) · [Day 8 →](fde-day8-rag-vs-agent-harness.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> Solving the same problem separately for every customer is not engineering — it is repetitive manual labour. If you build the same custom LMS connector for customer 1, customer 2, and customer 3, the real fix is a **native, reusable connector in the product**.

The FDE's job includes feeding field reality back to the product team so recurring solutions become part of the product.

```mermaid
flowchart LR
    F["<b>Field</b><br/>solve customer problem"]:::lifecycle --> R{"Recurring across<br/>customers?"}:::decision
    R -->|"One customer"| NOISE["<b>Noise</b><br/>solve locally"]:::neutral
    R -->|"Multiple customers"| SIGNAL["<b>Strong Signal</b>"]:::tech
    SIGNAL --> REP["<b>6-Point Report</b><br/>problem · frequency · severity ·<br/>workaround · solution · impact"]:::foundation
    REP --> PROD["<b>Product Team</b><br/>native capability"]:::outcome
    PROD --> NEXT(["<b>Next Customer</b><br/>never hits it"]):::outcome

    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef tech fill:#fef3c7,stroke:#d97706,stroke-width:1.8px,color:#78350f
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
```

---

## The Field Feedback Loop

1. **Solve** the customer's problem in the field.
2. **Notice** when the same problem recurs across customers.
3. **Report** it to the product team with evidence.
4. **Productise** — the solution becomes a native feature (e.g., a native LMS connector).
5. **Compound** — the next customer never faces that problem at all.

---

## Noise vs Signal

Do not turn every customer demand into a product feature.

| Type | Pattern | Right Response |
| :--- | :--- | :--- |
| 🔇 **Noise** | One customer's unique problem | Solve it locally; don't bloat the product |
| 📡 **Strong signal** | Same problem recurring across multiple customers | Put it on the product roadmap |

---

## Feedback That Actually Changes the Roadmap

A complaint alone changes nothing. Report **six things**:

| # | Field | What to Include |
| :---: | :--- | :--- |
| **1** | **Problem** | What exactly is happening |
| **2** | **Frequency** | How many customers have faced it |
| **3** | **Severity** | How serious it is for them |
| **4** | **Workaround** | What you had to do in the field to get past it |
| **5** | **Possible solution** | What you propose building |
| **6** | **Business impact** | What fixing it is worth (time saved, deals unblocked, churn avoided) |

---

## Good Engineer vs Great FDE

> [!TIP]
> - A **good engineer** solves the customer's problem.
> - A **great FDE** helps create a solution so the **next** customer never faces that problem in the first place.

> [!NOTE]
> **One-line summary:** Field work is product intelligence: separate noise from signal, report recurring problems with frequency, severity, workaround, solution, and impact — and turn repeated custom work into native product capability.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 6: Handoff & Monitoring](fde-day6-handoff-monitoring.md) | [📚 Index](README.md) | [Day 8: RAG vs AI Agent & Harness →](fde-day8-rag-vs-agent-harness.md) |
