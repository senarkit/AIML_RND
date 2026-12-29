<div align="center">

![Day 2 of 13](https://img.shields.io/badge/Day%2002%20%2F%2013-0f172a?style=flat-square)
![Track: Customer Lifecycle](https://img.shields.io/badge/Track-Customer%20Lifecycle-14b8a6?style=flat-square)

# Forward Deployed Engineering — Day 2: Customer Discovery

`▰▰▱▱▱▱▱▱▱▱▱▱▱` · **2 / 13** · [← Day 1](fde-day1-what-is-an-fde.md) · [📚 Index](README.md) · [Day 3 →](fde-day3-scoping-before-coding.md)

</div>

---

## Core Idea

> [!IMPORTANT]
> **FDE rule: understand the problem first, choose technology second.**
>
> When a customer asks for an *"AI chatbot"*, do not immediately reach for LangChain, a vector database, and RAG. That is prescribing medicine without a diagnosis.

```mermaid
flowchart TD
    C["<b>Customer asks:</b><br/>'We need an AI chatbot'"]:::neutral --> Q{"Problem<br/>understood?"}:::decision
    Q -->|"No"| DISC["<b>Customer Discovery</b>"]:::lifecycle
    DISC --> S["<b>Executive Sponsor</b><br/>budget + decisions"]:::lifecycle
    DISC --> E["<b>Domain Expert</b><br/>daily work + real pain"]:::lifecycle
    DISC --> T["<b>Technical Contact</b><br/>data + access"]:::lifecycle
    S & E & T --> REC["<b>Record in 5 Columns</b><br/>Pain · Workflow · Data · Time · Success metric"]:::slate
    REC --> BASE["<b>Baseline Today</b><br/>time · errors · inference cost"]:::slate
    BASE --> TECH(["<b>Only now:</b> choose technology"]):::outcome

    classDef neutral fill:#f1f5f9,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    classDef decision fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:1.8px,color:#134e4a
    classDef slate fill:#eef2ff,stroke:#6366f1,stroke-width:1.6px,color:#1e1b4b
    classDef outcome fill:#ecfdf5,stroke:#10b981,stroke-width:2px,color:#064e3b
```

---

## 1. Talk to Three People

Customer discovery starts with three distinct roles:

| Stakeholder | What They Own | Why You Need Them |
| :--- | :--- | :--- |
| **Executive sponsor** | Budget and decision-making power | Aligns on business priority and signs off on outcomes |
| **Domain expert** | Daily work | Knows where the process *actually* hurts |
| **Technical contact** | Systems and credentials | Knows where the data lives and how access is granted |

> [!TIP]
> **Golden rule:** *Ask the person who does the work.* Talking only to leadership is not enough — the owner may understand the business, but the person doing the work knows where the process breaks.

---

## 2. Ask the Right Questions

1. What is the current workflow?
2. Where does the process fail?
3. What workaround do people use when it fails?
4. How much time does it take?
5. Where is the data?

Record every answer in **five columns**:

| Pain | Workflow | Data | Time | Success Metric |
| :--- | :--- | :--- | :--- | :--- |
| Where it hurts | How work flows today | Source, format, access | Time currently spent | How improvement will be measured |

---

## 3. AI Is Not Always the Answer

| Good AI Use Cases | Prefer Simpler Alternatives |
| :--- | :--- |
| Multi-step workflows | Rule-based or deterministic automation |
| Knowledge retrieval | Standard scripts, forms, or integrations |
| Repetitive decision-making | Adding AI just because AI is available |

If simple automation solves it, use simple automation.

---

## 4. Discovery Completion Checklist

Discovery is complete **only** when every box is answered:

- [ ] Is the data available **and** accessible?
- [ ] Is the success measure realistic?
- [ ] Is the customer's deadline realistic?
- [ ] Who inside the organisation owns the problem?

---

## 5. Establish a Baseline Before AI

Measure the current state first:

- How much **time** does the task take today?
- How many **errors** occur today?
- What will **model inference cost**?

> [!WARNING]
> Without a baseline, there is no way to prove the AI improved anything. **Measure first, then change.**

> [!NOTE]
> **One-line summary:** Discovery is investigation, not presentation: collect evidence about pain, workflow, data, time, and success metrics from the sponsor, domain expert, and technical contact — and keep the architecture discussion closed until the problem is clear.

---

| Previous | Roadmap | Next |
| :--- | :---: | ---: |
| [← Day 1: What Is an FDE?](fde-day1-what-is-an-fde.md) | [📚 Index](README.md) | [Day 3: Scoping Before Coding →](fde-day3-scoping-before-coding.md) |
