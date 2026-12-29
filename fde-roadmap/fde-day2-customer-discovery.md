# Forward Deployed Engineering — Day 2: Customer Discovery

> Part of the [FDE Roadmap](README.md) — Day 2 of 13.

## Core idea

When a customer asks for an "AI chatbot", do not immediately reach for LangChain, a vector database, and RAG. That is prescribing medicine without a diagnosis.

**FDE rule: understand the problem first, choose technology second.**

```mermaid
flowchart TD
    C["Customer asks:<br/>'We need an AI chatbot'"] --> Q{"Problem understood?"}
    Q -->|"No"| DISC["Customer discovery"]
    DISC --> S["Executive sponsor<br/>budget + decisions"]
    DISC --> E["Domain expert<br/>daily work + real pain"]
    DISC --> T["Technical contact<br/>data + access"]
    S & E & T --> REC["Record: Pain · Workflow · Data · Time · Success metric"]
    REC --> BASE["Baseline: time + errors today"]
    BASE --> TECH["Only now: choose technology"]
```

## 1. Talk to three people

Customer discovery starts with three distinct roles:

1. **Executive sponsor** — holds the budget and decision-making power.
2. **Domain expert** — does the daily work and knows where it actually hurts.
3. **Technical contact** — knows where the data lives and how access is granted.

Talking only to leadership is not enough. The owner may understand the business, but the person doing the work knows where the process breaks. Golden rule: *ask the person who does the work.*

## 2. Ask the right questions

1. What is the current workflow?
2. Where does the process fail?
3. What workaround do people use when it fails?
4. How much time does it take?
5. Where is the data?

Record every answer in five columns:

| Pain | Workflow | Data | Time | Success metric |
|---|---|---|---|---|
| Where it hurts | How work flows today | Source, format, access | Time currently spent | How improvement will be measured |

## 3. AI is not always the answer

Good AI use cases:
- Multi-step workflows.
- Knowledge retrieval.
- Repetitive decision-making.

If simple automation solves it, use simple automation. Do not add AI just because AI is available.

## 4. Discovery completion checklist

Discovery is complete only when these are answered:

- Is the data available **and** accessible?
- Is the success measure realistic?
- Is the customer's deadline realistic?
- Who inside the organisation owns the problem?

## 5. Establish a baseline before AI

Measure the current state first:
- How much time does the task take today?
- How many errors occur today?
- What will model inference cost?

Without a baseline, there is no way to prove the AI improved anything. Measure first, then change.

## One-line summary

Discovery is investigation, not presentation: collect evidence about pain, workflow, data, time, and success metrics from the sponsor, domain expert, and technical contact — and keep the architecture discussion closed until the problem is clear.

---

[← Forward Deployed Engineering — Day 1: What Is an FDE?](fde-day1-what-is-an-fde.md) · [Index](README.md) · [Forward Deployed Engineering — Day 3: Scoping Before Coding](fde-day3-scoping-before-coding.md) →
