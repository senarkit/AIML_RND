<div align="center">

![Day 5 of 13](https://img.shields.io/badge/Day%2005%20%2F%2013-0f172a?style=flat-square)
![Track: Customer Lifecycle](https://img.shields.io/badge/Track-Customer%20Lifecycle-14b8a6?style=flat-square)

# Forward Deployed Engineering — Day 5: The Pilot Phase

`▰▰▰▰▰▱▱▱▱▱▱▱▱` · **5 / 13** · [← Day 4](fde-day4-poc-sprint.md) · [📚 Index](README.md) · [Day 6 →](fde-day6-handoff-monitoring.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> A successful POC does **not** mean straight to production. The POC tests the **technology**; the **pilot** tests the technology in the **real world** — real users, live data, real authentication, and integration with existing systems.

Answering 100 test questions correctly (even at 92% accuracy) does not prove the system can handle everyone.

```mermaid
flowchart TD
    POC["<b>POC Passed</b><br/>technology works"]:::neutral --> PILOT["<b>Pilot: ~20 Real Users</b><br/>live data + real systems"]:::lifecycle
    PILOT --> SHADOW["<b>Shadow Mode</b><br/>human answer shown,<br/>AI answer recorded"]:::foundation
    SHADOW --> CMP["<b>Compare + Catch Failures</b>"]:::lifecycle
    CMP --> PILLARS{"Reliability · Adoption · Trust"}:::decision
    PILLARS -->|"All hold"| PROD(["<b>Full Production</b>"]):::go
    PILLARS -->|"Any weak"| EXT["<b>Extend Pilot + Fix</b>"]:::warn
    EXT --> PILOT

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:1.8px,color:#1e1b4b
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef go fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
    classDef warn fill:#fef2f2,stroke:#ef4444,stroke-width:1.8px,color:#7f1d1d
```

---

## Run a Small, Real Pilot

Example: a RAG-based AI Learning Assistant for a customer.

- Start with a small group — e.g., **20 real students**.
- Use **live data**, **real authentication**, and integrate with the **existing LMS**.
- Watch for real-world behaviour: Will users actually use it? What odd questions will they ask? Will they trust the answers?
- Resist scope creep during the pilot (e.g., suddenly adding automated grading) — stick to the agreed requirements.

---

## Shadow Mode: De-risk Wrong Answers

If there is a risk the AI teaches something wrong:

1. The student's question goes to **both** the instructor and the AI.
2. The student receives the **instructor's** answer.
3. The AI's answer is **recorded in the background** for comparison.

Compare the two, catch failures, validate reliability — then move to an active pilot where users see AI answers directly.

---

## Three Pillars of Pilot Success

| Pillar | Question to Answer | Example Signal |
| :--- | :--- | :--- |
| **Reliability** | Does the system work consistently correctly? | Segment-level accuracy holds up |
| **Adoption** | Are users actually using it? | 16 of 20 students = **80% adoption** |
| **Trust** | Do users believe the output without verifying every answer? | If an instructor still checks everything, true trust is not there yet |

> [!WARNING]
> **Beware the average trap:** An overall **90%** accuracy can hide a weak segment — e.g., only **72%** on AI Engineering questions. Always break results down by category, course, or user segment before celebrating the average.

---

## Decision Rule

- If reliability, adoption, and trust are not satisfactory: **extend the pilot and fix**.
- Only proceed to full deployment when **all three pillars** hold up.

## Before Production Handover

Confirm these three before leaving pilot:

- [ ] **Owner** — who owns the system after handover?
- [ ] **Support** — who handles issues?
- [ ] **Monitoring** — how are failures and quality tracked?

A pilot proves the technology works; deployment proves it works for the customer **without the builder present**. Do not hand over and disappear.

> [!NOTE]
> **One-line summary:** POC proves the tech, pilot proves it with real users — shadow mode first, then judge reliability, adoption, and trust (segment-wise, not just averages) before full production.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 4: The POC Sprint](fde-day4-poc-sprint.md) | [📚 Index](README.md) | [Day 6: Handoff & Monitoring →](fde-day6-handoff-monitoring.md) |
