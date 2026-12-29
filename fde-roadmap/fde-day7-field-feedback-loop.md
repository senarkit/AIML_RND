# Forward Deployed Engineering — Day 7: The Field Feedback Loop

> Part of the [FDE Roadmap](README.md) — Day 7 of 13.

## Core idea

Solving the same problem separately for every customer is not engineering — it is repetitive manual labour. If you build the same custom LMS connector for customer 1, customer 2, and customer 3, the real fix is a **native, reusable connector in the product**.

The FDE's job includes feeding field reality back to the product team so recurring solutions become part of the product.

```mermaid
flowchart LR
    F["Field: solve<br/>customer problem"] --> R{"Recurring across<br/>customers?"}
    R -->|"One customer"| NOISE["Noise<br/>solve locally"]
    R -->|"Multiple customers"| SIGNAL["Strong signal"]
    SIGNAL --> REP["Report: problem · frequency ·<br/>severity · workaround ·<br/>solution · business impact"]
    REP --> PROD["Product team builds<br/>native capability"]
    PROD --> NEXT["Next customer never<br/>faces the problem"]
```

## The Field Feedback Loop

1. Solve the customer's problem in the field.
2. Notice when the same problem recurs across customers.
3. Report it to the product team with evidence.
4. The solution becomes a product feature (e.g., a native LMS connector).
5. The next customer never faces that problem at all.

## Noise vs signal

Do not turn every customer demand into a product feature.

- **Noise:** one customer's unique problem — solve it locally, don't bloat the product.
- **Strong signal:** the same problem recurring across multiple customers — this belongs on the product roadmap.

## Feedback that actually changes the roadmap

A complaint alone changes nothing. Report six things:

1. **Problem** — what exactly is happening.
2. **Frequency** — how many customers have faced it.
3. **Severity** — how serious it is for them.
4. **Workaround** — what you had to do in the field to get past it.
5. **Possible solution** — what you propose building.
6. **Business impact** — what fixing it is worth (time saved, deals unblocked, churn avoided).

## Good engineer vs great FDE

- A good engineer solves the customer's problem.
- A great FDE helps create a solution so the **next** customer never faces that problem in the first place.

## One-line summary

Field work is product intelligence: separate noise from signal, report recurring problems with frequency, severity, workaround, solution, and impact — and turn repeated custom work into native product capability.

---

← [Forward Deployed Engineering — Day 6: Handoff & Monitoring](fde-day6-handoff-monitoring.md) · [Index](README.md) · [Forward Deployed Engineering — Day 8: RAG vs AI Agent & Harness Engineering](fde-day8-rag-vs-agent-harness.md) →
