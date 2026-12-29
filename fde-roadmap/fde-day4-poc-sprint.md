# Forward Deployed Engineering — Day 4: The POC Sprint

> Part of the [FDE Roadmap](README.md) — Day 4 of 13.

## Core idea

After discovery and architecture, do not deploy directly. An architecture that looks good on paper may still fail in production — nobody can predict that. First prove the approach on the customer's actual data and environment with a time-boxed **POC (Proof of Concept) Sprint**.

```mermaid
flowchart LR
    A["Stage 1<br/>Access + setup"] --> B["Stage 2<br/>Data exploration"] --> C["Stage 3<br/>Build + iterate"] --> D["Stage 4<br/>Evaluation + demo"]
    D --> P{"Outcome"}
    P -->|"Works"| PR["Proceed → Pilot"]
    P -->|"Needs changes"| PV["Pivot"]
    P -->|"Not feasible"| ST["Stop<br/>(saves months)"]
```

## Set one clear, measurable target

Example from the reel: an AI Learning Assistant that resolves student doubts from course material.

POC target: **at least 90% correct answers on 100 student questions, within 2 weeks.**

One target, one deadline, no ambiguity about what success means.

## The four POC stages

1. **Access & environment setup** — get credentials, data access, and the working environment ready.
2. **Data exploration** — inspect the real data: quality, format, edge cases.
3. **Build & iterate** — build the end-to-end pipeline and improve it against the target.
4. **Evaluation & demo** — measure against the agreed success metric and demo the business impact.

### Practical tips

- Do not sit idle waiting for customer access: start with **mock APIs and sample data**, then run final evaluation on actual data.
- The demo should show business impact, not just technology — e.g., instructor time per question dropping from minutes to seconds.

## Three possible outcomes

| Outcome | Meaning |
|---|---|
| **Proceed** | The approach works; move to pilot. |
| **Pivot** | The approach needs changes before committing. |
| **Stop** | The approach is not feasible. |

Even a **Stop** is a successful POC: it can save the customer six months and a large amount of money that would have been spent building the wrong thing. Knowing when to stop is engineering judgement.

## Where POC fits in the FDE flow

1. Discovery
2. Architecture
3. **POC**
4. Pilot (limited real users)
5. Production

## One-line summary

Prove it small, on real data, against a measurable target, in about two weeks — then proceed, pivot, or stop based on evidence, not hope.

---

← [Forward Deployed Engineering — Day 3: Scoping Before Coding](fde-day3-scoping-before-coding.md) · [Index](README.md) · [Forward Deployed Engineering — Day 5: The Pilot Phase](fde-day5-pilot-phase.md) →
