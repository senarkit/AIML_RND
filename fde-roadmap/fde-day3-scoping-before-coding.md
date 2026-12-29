# Forward Deployed Engineering — Day 3: Scoping Before Coding

> Part of the [FDE Roadmap](README.md) — Day 3 of 13.

## Core idea

Understanding the customer's problem does not mean coding starts immediately. The order is:

1. **Discovery** — understand the problem.
2. **Scoping** — set the boundary of what will be built.
3. **Engineering** — only then write code.

An engineer is made by good decisions, not by how fast they open the laptop.

```mermaid
flowchart TD
    A["1. Discovery<br/>understand the problem"] --> B["2. Scoping<br/>set the boundary"]
    B --> C["3. Engineering<br/>write code"]
    B --> SD["Scope document"]
    SD --> S1["Problem statement"]
    SD --> S2["Success metric"]
    SD --> S3["Data sources"]
    SD --> S4["Technical dependencies"]
    SD --> S5["Out of scope"]
    SD --> S6["Timeline"]
```

## 1. Write a Scope Document first

Before building, put the agreement between customer and engineer in writing. It must contain six things:

1. **Problem statement** — what exactly is broken or slow.
2. **Success metric** — how everyone will know it worked.
3. **Data sources** — where the data lives and who owns it.
4. **Technical dependencies** — APIs, access, systems it must connect to.
5. **Out of scope** — what is explicitly *not* being built.
6. **Timeline** — what ships, and by when.

### Why "out of scope" matters most

Without a written boundary, scope creep is guaranteed: today a chatbot, tomorrow a dashboard, the day after a mobile app — on the same budget. Defining out-of-scope items protects both the timeline and the relationship.

Key questions to answer before coding: *What* is being built, *how much* of it, and *by when*?

## 2. Translation Ladder: business problem → technical solution

Convert a business problem into a technical design in this order, deciding the AI component **last**:

1. **Business pain** — e.g., a lawyer spends ~3 hours reviewing one contract.
2. **User workflow** — how the user actually works today.
3. **Data flow** — where data enters, moves, and exits.
4. **System integration** — which existing systems must connect.
5. **AI component** — only now decide where AI fits.

## 3. Minimal AI Component Principle

Use the smallest AI piece that delivers the value; keep the rest manual or conventional.

Contract-review example: instead of an autonomous agent that reads email, reviews the contract, and approves it, scope AI to just:
- extract clauses,
- compare them against standard terms,
- generate a deviation report.

Email handling and final approval stay manual. Less complexity, more value, fewer failure modes.

## 4. Scoping Spike before committing

If data availability is uncertain, run a 1–2 day investigation before promising anything:
- Is the data actually accessible?
- In what format?
- What is its quality?

Investigate first, commit second. Saying no upfront beats making excuses three weeks later if the project cannot be delivered.

## 5. Choose the architecture by problem type

| Need | Architecture |
|---|---|
| Pull structured information out of documents | Structured LLM extraction |
| Answer questions from a knowledge base | RAG (retrieval-augmented generation) |
| Multi-step tasks needing tools | Agentic workflow |

Use constrained LLM output where possible. Do not apply the heaviest AI approach everywhere — match the architecture to the problem.

## 6. Calculate cost before building

A proof-of-concept and production have completely different economics. Estimate:
- **Token consumption** per request,
- **Request volume** (daily/monthly),
- **Latency** under real load,
- **Total operating cost** at production scale.

## 7. Maintain a Risk Register

List each risk with **probability**, **impact**, and a **mitigation plan**. Typical FDE risks:
- Data quality is worse than promised.
- API/access approvals get delayed.
- The model fails on domain-specific data.
- Token budget is exceeded.
- Latency grows under production load.

## One-line summary

Discovery tells you the problem, scoping draws the boundary, and engineering comes after both — scope document, translation ladder, minimal AI, right-sized architecture, honest costing, and a risk register, all before the first line of code.

---

← [Forward Deployed Engineering — Day 2: Customer Discovery](fde-day2-customer-discovery.md) · [Index](README.md) · [Forward Deployed Engineering — Day 4: The POC Sprint](fde-day4-poc-sprint.md) →
