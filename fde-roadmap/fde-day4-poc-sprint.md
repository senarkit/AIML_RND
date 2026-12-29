<div align="center">

![Day 4 of 13](https://img.shields.io/badge/Day%2004%20%2F%2013-0f172a?style=flat-square)
![Track: Customer Lifecycle](https://img.shields.io/badge/Track-Customer%20Lifecycle-14b8a6?style=flat-square)

# Forward Deployed Engineering — Day 4: The POC Sprint

`▰▰▰▰▱▱▱▱▱▱▱▱▱` · **4 / 13** · [← Day 3](fde-day3-scoping-before-coding.md) · [📚 Index](README.md) · [Day 5 →](fde-day5-pilot-phase.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> After discovery and architecture, **do not deploy directly.** An architecture that looks good on paper may still fail in production — nobody can predict that. First prove the approach on the customer's actual data and environment with a time-boxed **POC (Proof of Concept) Sprint**.

```mermaid
flowchart LR
    A["<b>Stage 1</b><br/>Access + setup"]:::lifecycle --> B["<b>Stage 2</b><br/>Data exploration"]:::lifecycle --> C["<b>Stage 3</b><br/>Build + iterate"]:::lifecycle --> D["<b>Stage 4</b><br/>Evaluation + demo"]:::lifecycle
    D --> P{"Outcome"}:::decision
    P -->|"Works"| PR(["<b>Proceed</b> → Pilot"]):::go
    P -->|"Needs changes"| PV(["<b>Pivot</b>"]):::pivot
    P -->|"Not feasible"| ST(["<b>Stop</b><br/>saves months"]):::stop

    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef decision fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
    classDef go fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
    classDef pivot fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef stop fill:#fef2f2,stroke:#ef4444,stroke-width:2px,color:#7f1d1d
```

---

## Set One Clear, Measurable Target

Example: an AI Learning Assistant that resolves student doubts from course material.

> **POC target:** at least **90% correct answers** on **100 student questions**, within **2 weeks**.

One target, one deadline, no ambiguity about what success means.

---

## The Four POC Stages

| Stage | Name | Focus |
| :---: | :--- | :--- |
| **1** | **Access & environment setup** | Get credentials, data access, and the working environment ready |
| **2** | **Data exploration** | Inspect the real data: quality, format, edge cases |
| **3** | **Build & iterate** | Build the end-to-end pipeline and improve it against the target |
| **4** | **Evaluation & demo** | Measure against the agreed success metric and demo the business impact |

> [!TIP]
> **Practical tips:**
> - Do not sit idle waiting for customer access — start with **mock APIs and sample data**, then run final evaluation on actual data.
> - Demo **business impact**, not just technology — e.g., instructor time per question dropping from minutes to seconds.

---

## Three Possible Outcomes

| Outcome | Meaning |
| :--- | :--- |
| 🟢 **Proceed** | The approach works; move to pilot. |
| 🟡 **Pivot** | The approach needs changes before committing. |
| 🔴 **Stop** | The approach is not feasible. |

Even a **Stop** is a successful POC: it can save the customer six months and a large amount of money that would have been spent building the wrong thing. Knowing when to stop is engineering judgement.

---

## Where POC Fits in the FDE Flow

1. Discovery
2. Architecture
3. **→ POC** *(you are here)*
4. Pilot *(limited real users)*
5. Production

> [!NOTE]
> **One-line summary:** Prove it small, on real data, against a measurable target, in about two weeks — then proceed, pivot, or stop based on evidence, not hope.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 3: Scoping Before Coding](fde-day3-scoping-before-coding.md) | [📚 Index](README.md) | [Day 5: The Pilot Phase →](fde-day5-pilot-phase.md) |
