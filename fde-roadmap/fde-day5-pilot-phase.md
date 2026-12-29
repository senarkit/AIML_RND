# Forward Deployed Engineering — Day 5: The Pilot Phase

> Part of the [FDE Roadmap](README.md) — Day 5 of 13.

## Core idea

A successful POC does not mean straight to production. The POC tests the **technology**; the **pilot** tests the technology in the **real world** — real users, live data, real authentication, and integration with existing systems.

Answering 100 test questions correctly (even at 92% accuracy) does not prove the system can handle everyone.

```mermaid
flowchart TD
    POC["POC passed<br/>technology works"] --> PILOT["Pilot: ~20 real users<br/>live data + real systems"]
    PILOT --> SHADOW["Shadow mode<br/>human answer shown,<br/>AI answer recorded"]
    SHADOW --> CMP["Compare + catch failures"]
    CMP --> PILLARS{"Reliability · Adoption · Trust"}
    PILLARS -->|"All hold"| PROD["Full production"]
    PILLARS -->|"Any weak"| EXT["Extend pilot + fix"]
    EXT --> PILOT
```

## Run a small, real pilot

Example: a RAG-based AI Learning Assistant for a customer.

- Start with a small group — e.g., **20 real students**.
- Use **live data**, **real authentication**, and integrate with the **existing LMS**.
- Watch for real-world behaviour: Will users actually use it? What odd questions will they ask? Will they trust the answers?
- Resist scope creep during the pilot (e.g., suddenly adding automated grading) — stick to the agreed requirements.

## Shadow Mode: de-risk wrong answers

If there is a risk the AI teaches something wrong:

1. The student's question goes to both the instructor and the AI.
2. The student receives the **instructor's** answer.
3. The AI's answer is **recorded in the background** for comparison.

Compare the two, catch failures, validate reliability — then move to an active pilot where users see AI answers directly.

## Three pillars of pilot success

1. **Reliability** — Does the system work consistently correctly?
2. **Adoption** — Are users actually using it? (Example: 16 of 20 students = 80% adoption.)
3. **Trust** — Do users believe the output without verifying every answer? If an instructor still checks everything, true trust is not there yet.

## Beware the average trap

An overall 90% accuracy can hide a weak segment — e.g., only 72% on AI Engineering questions. Always break results down by category/course/user segment before celebrating the average.

## Decision rule

- If reliability, adoption, and trust are not satisfactory: **extend the pilot and fix**.
- Only proceed to full deployment when all three pillars hold up.

## Before production handover

Confirm:
- **Owner** — who owns the system after handover?
- **Support** — who handles issues?
- **Monitoring** — how are failures and quality tracked?

A pilot proves the technology works; deployment proves it works for the customer **without the builder present**. Do not hand over and disappear.

## One-line summary

POC proves the tech, pilot proves it with real users — shadow mode first, then judge reliability, adoption, and trust (segment-wise, not just averages) before full production.

---

← [Forward Deployed Engineering — Day 4: The POC Sprint](fde-day4-poc-sprint.md) · [Index](README.md) · [Forward Deployed Engineering — Day 6: Handoff & Monitoring](fde-day6-handoff-monitoring.md) →
