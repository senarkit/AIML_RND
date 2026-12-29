<div align="center">

<img src="assets/hero-banner.svg" alt="Forward Deployed Engineering Roadmap" width="100%" />

<br />

[![Days](https://img.shields.io/badge/curriculum-13%20days-0f172a?style=flat-square)](fde-day1-what-is-an-fde.md)
[![Foundation](https://img.shields.io/badge/foundation-Day%201-6366f1?style=flat-square)](fde-day1-what-is-an-fde.md)
[![Customer Lifecycle](https://img.shields.io/badge/customer%20lifecycle-Days%202--7-14b8a6?style=flat-square)](fde-day2-customer-discovery.md)
[![Technical Depth](https://img.shields.io/badge/technical%20depth-Days%208--13-f59e0b?style=flat-square)](fde-day8-rag-vs-agent-harness.md)

<p>
  <strong>Read in order:</strong> what the role is (Day 1) → the customer lifecycle (Days 2–7) → the technical depth underneath it (Days 8–13).
</p>

<p>
  <a href="../README.md">← Back to Repository Home</a> ·
  <a href="fde-day1-what-is-an-fde.md">Start Day 1 →</a>
</p>

</div>

---

## The Roadmap at a Glance

```mermaid
flowchart LR
    subgraph L["Track 1 · Role & Customer Lifecycle (Days 1–7)"]
        direction LR
        D1["<b>Day 1</b><br/>What Is an FDE"]:::foundation --> D2["<b>Day 2</b><br/>Discovery"]:::lifecycle --> D3["<b>Day 3</b><br/>Scoping"]:::lifecycle --> D4["<b>Day 4</b><br/>POC"]:::lifecycle --> D5["<b>Day 5</b><br/>Pilot"]:::lifecycle --> D6["<b>Day 6</b><br/>Handoff"]:::lifecycle --> D7["<b>Day 7</b><br/>Feedback Loop"]:::lifecycle
    end

    subgraph T["Track 2 · Technical Depth (Days 8–13)"]
        direction LR
        D8["<b>Day 8</b><br/>RAG vs Agent"]:::tech --> D9["<b>Day 9</b><br/>LLM Patterns"]:::tech --> D10["<b>Day 10</b><br/>Harness"]:::tech --> D11["<b>Day 11</b><br/>Guardrails"]:::tech --> D12["<b>Day 12</b><br/>Multi-Agent"]:::tech --> D13["<b>Day 13</b><br/>Frameworks"]:::tech
    end

    L --> T

    classDef foundation fill:#eef2ff,stroke:#6366f1,stroke-width:2px,color:#1e1b4b
    classDef lifecycle fill:#f0fdfa,stroke:#14b8a6,stroke-width:2px,color:#134e4a
    classDef tech fill:#fffbeb,stroke:#f59e0b,stroke-width:2px,color:#78350f
    style L fill:#f8fafc,stroke:#14b8a6,stroke-dasharray: 5 5,color:#0f172a
    style T fill:#f8fafc,stroke:#f59e0b,stroke-dasharray: 5 5,color:#0f172a
```

---

## 🟣 Start Here — Foundation

| Day | Module | Core Takeaway |
| :---: | :--- | :--- |
| **01** | [What Is an FDE?](fde-day1-what-is-an-fde.md) | The role, how it differs from adjacent roles, the mindset, and a skills map for the whole roadmap. |

## 🟢 The Customer Lifecycle — What an FDE Actually Does

| Day | Module | Core Takeaway |
| :---: | :--- | :--- |
| **02** | [Customer Discovery](fde-day2-customer-discovery.md) | Problem before technology. Executive sponsor, domain expert, technical contact; workflow, failure points, workarounds; set a baseline before building. |
| **03** | [Scoping Before Coding](fde-day3-scoping-before-coding.md) | Discovery → scoping → engineering. Scope document, Translation Ladder (business pain → technical design, AI decided last), minimal AI, scoping spike, cost and risk register. |
| **04** | [The POC Sprint](fde-day4-poc-sprint.md) | ~2 weeks, real customer data, one measurable target. Outcome: proceed, pivot, or stop — stop is a win if it saves months. |
| **05** | [The Pilot Phase](fde-day5-pilot-phase.md) | POC tests technology, pilot tests the real world. ~20 real users, shadow mode, judge reliability/adoption/trust segment-wise. |
| **06** | [Handoff & Monitoring](fde-day6-handoff-monitoring.md) | Deployment isn't the finish. Maintainable code, docs, formal handoff; monitor latency, errors, output quality, cost/query, engagement. |
| **07** | [The Field Feedback Loop](fde-day7-field-feedback-loop.md) | Separate noise (one customer) from signal (recurring). Report problem, frequency, severity, workaround, proposed fix, business impact. |

## 🟠 The Technical Depth — Building Systems That Survive Production

| Day | Module | Core Takeaway |
| :---: | :--- | :--- |
| **08** | [RAG vs AI Agent & Harness Engineering](fde-day8-rag-vs-agent-harness.md) | A fixed Question → Retrieval → LLM → Answer path is non-agentic. The harness (tools, memory, context, guardrails, observability, review, orchestration) makes a model production-ready. |
| **09** | [LLM Patterns & RAG vs Fine-Tuning](fde-day9-llm-patterns-rag-vs-finetuning.md) | Most enterprise problems: classification, extraction, summarisation, Q&A. RAG = knowledge, fine-tuning = behaviour (only after prompting fails). Wrong answers → check retrieval first. |
| **10** | [Harness: Reasoning Loop & Memory](fde-day10-harness-reasoning-loop-memory.md) | Perceive → reason → act → observe; least-privilege tools; short/long-term memory vs context management. |
| **11** | [Guardrails, Observability & AI Review](fde-day11-guardrails-observability-review.md) | Scope/budget/output/permission guardrails, execution traces, self-reflection or critic-model review with retry limits, human escalation. |
| **12** | [Multi-Agent Orchestration](fde-day12-multi-agent-orchestration.md) | Sequential, parallel, loop, hierarchical, handoff. More agents = more cost, latency, debugging. Single agent first. |
| **13** | [Choosing an Agentic Framework](fde-day13-choosing-agentic-framework.md) | LangChain (RAG+tools), LangGraph (branching/state), CrewAI (specialist teams), OpenAI Agents SDK, Google ADK, and others. Problem first, framework second. |

---

## How This Maps to a RAG & Agentic AI Learning Track

> [!TIP]
> **Already aligned:** Prompting foundations underpin Day 9's *"prompting before fine-tuning"*; LangChain/LCEL is Day 13's default RAG+tools choice; RAG study is Day 8–9's retrieval core.

> [!WARNING]
> **The gap the certificate won't fill:** Days 2–7 — discovery, scoping, POC/pilot discipline, handoff, feedback loops. That's the FDE-specific half, and it's **customer-facing**, not model-facing.

> [!NOTE]
> **Worth probing in any FDE roadmap session:** How they teach/assess Days 2–7 skills, what portfolio evidence beats certificates, and where course-path candidates fall short in the first 90 days.

---

<details>
<summary><strong>✅ Self-Study Progress Tracker (0 / 13 completed)</strong></summary>

<br />

- [ ] **Day 01** — [What Is an FDE?](fde-day1-what-is-an-fde.md)
- [ ] **Day 02** — [Customer Discovery](fde-day2-customer-discovery.md)
- [ ] **Day 03** — [Scoping Before Coding](fde-day3-scoping-before-coding.md)
- [ ] **Day 04** — [The POC Sprint](fde-day4-poc-sprint.md)
- [ ] **Day 05** — [The Pilot Phase](fde-day5-pilot-phase.md)
- [ ] **Day 06** — [Handoff & Monitoring](fde-day6-handoff-monitoring.md)
- [ ] **Day 07** — [The Field Feedback Loop](fde-day7-field-feedback-loop.md)
- [ ] **Day 08** — [RAG vs AI Agent & Harness Engineering](fde-day8-rag-vs-agent-harness.md)
- [ ] **Day 09** — [LLM Patterns & RAG vs Fine-Tuning](fde-day9-llm-patterns-rag-vs-finetuning.md)
- [ ] **Day 10** — [Harness: Reasoning Loop & Memory](fde-day10-harness-reasoning-loop-memory.md)
- [ ] **Day 11** — [Guardrails, Observability & AI Review](fde-day11-guardrails-observability-review.md)
- [ ] **Day 12** — [Multi-Agent Orchestration](fde-day12-multi-agent-orchestration.md)
- [ ] **Day 13** — [Choosing an Agentic Framework](fde-day13-choosing-agentic-framework.md)

</details>

---

<div align="center">

Start with **[Day 1 — What Is an FDE?](fde-day1-what-is-an-fde.md)** and read through to **Day 13**.

</div>
