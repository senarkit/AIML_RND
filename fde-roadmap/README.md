# Forward Deployed Engineering Roadmap

Read in this order: what the role is (Day 1), the customer lifecycle (Days 2–7), then the technical depth underneath it (Days 8–13).

## The roadmap at a glance

```mermaid
flowchart LR
    subgraph L["Customer lifecycle (Days 2-7)"]
        D1["Day 1<br/>What is an FDE"] --> D2["Day 2<br/>Discovery"] --> D3["Day 3<br/>Scoping"] --> D4["Day 4<br/>POC"] --> D5["Day 5<br/>Pilot"] --> D6["Day 6<br/>Handoff"] --> D7["Day 7<br/>Feedback loop"]
    end
    subgraph T["Technical depth (Days 8-13)"]
        D8["Day 8<br/>RAG vs Agent"] --> D9["Day 9<br/>LLM patterns"] --> D10["Day 10<br/>Harness"] --> D11["Day 11<br/>Guardrails"] --> D12["Day 12<br/>Multi-agent"] --> D13["Day 13<br/>Frameworks"]
    end
    L --> T
```

## Start here

0. **Day 1 — What Is an FDE?** ([fde-day1-what-is-an-fde.md](fde-day1-what-is-an-fde.md))
   The role, how it differs from adjacent roles, the mindset, and a skills map for the whole roadmap.

## The customer lifecycle — what an FDE actually does

1. **Day 2 — Customer Discovery** ([fde-day2-customer-discovery.md](fde-day2-customer-discovery.md))
   Problem before technology. Executive sponsor, domain expert, technical contact; workflow, failure points, workarounds; set a baseline before building.
2. **Day 3 — Scoping Before Coding** ([fde-day3-scoping-before-coding.md](fde-day3-scoping-before-coding.md))
   Discovery → scoping → engineering. Scope document, Translation Ladder (business pain → technical design, AI decided last), minimal AI, scoping spike, cost and risk register.
3. **Day 4 — POC Sprint** ([fde-day4-poc-sprint.md](fde-day4-poc-sprint.md))
   ~2 weeks, real customer data, one measurable target. Outcome: proceed, pivot, or stop — stop is a win if it saves months.
4. **Day 5 — Pilot Phase** ([fde-day5-pilot-phase.md](fde-day5-pilot-phase.md))
   POC tests technology, pilot tests the real world. ~20 real users, shadow mode, judge reliability/adoption/trust segment-wise.
5. **Day 6 — Handoff & Monitoring** ([fde-day6-handoff-monitoring.md](fde-day6-handoff-monitoring.md))
   Deployment isn't the finish. Maintainable code, docs, formal handoff; monitor latency, errors, output quality, cost/query, engagement.
6. **Day 7 — Field Feedback Loop** ([fde-day7-field-feedback-loop.md](fde-day7-field-feedback-loop.md))
   Separate noise (one customer) from signal (recurring). Report problem, frequency, severity, workaround, proposed fix, business impact.

## The technical depth — building systems that survive production

7. **Day 8 — RAG vs AI Agent & Harness Engineering** ([fde-day8-rag-vs-agent-harness.md](fde-day8-rag-vs-agent-harness.md))
   A fixed Question → Retrieval → LLM → Answer path is non-agentic. The harness (tools, memory, context, guardrails, observability, review, orchestration) makes a model production-ready.
8. **Day 9 — LLM Patterns & RAG vs Fine-Tuning** ([fde-day9-llm-patterns-rag-vs-finetuning.md](fde-day9-llm-patterns-rag-vs-finetuning.md))
   Most enterprise problems: classification, extraction, summarisation, Q&A. RAG = knowledge, fine-tuning = behaviour (only after prompting fails). Wrong answers → check retrieval first.
9. **Day 10 — Harness: Reasoning Loop & Memory** ([fde-day10-harness-reasoning-loop-memory.md](fde-day10-harness-reasoning-loop-memory.md))
   Perceive → reason → act → observe; least-privilege tools; short/long-term memory vs context management.
10. **Day 11 — Guardrails, Observability & AI Review** ([fde-day11-guardrails-observability-review.md](fde-day11-guardrails-observability-review.md))
    Scope/budget/output/permission guardrails, execution traces, self-reflection or critic-model review with retry limits, human escalation.
11. **Day 12 — Multi-Agent Orchestration** ([fde-day12-multi-agent-orchestration.md](fde-day12-multi-agent-orchestration.md))
    Sequential, parallel, loop, hierarchical, handoff. More agents = more cost, latency, debugging. Single agent first.
12. **Day 13 — Choosing an Agentic Framework** ([fde-day13-choosing-agentic-framework.md](fde-day13-choosing-agentic-framework.md))
    LangChain (RAG+tools), LangGraph (branching/state), CrewAI (specialist teams), OpenAI Agents SDK, Google ADK, and others. Problem first, framework second.

## How this maps to a RAG and Agentic AI learning track

- **Already aligned:** prompting foundations underpin Day 9's "prompting before fine-tuning"; LangChain/LCEL is Day 13's default RAG+tools choice; RAG study is Day 8–9's retrieval core.
- **The gap the certificate won't fill:** Days 2–7 — discovery, scoping, POC/pilot discipline, handoff, feedback loops. That's the FDE-specific half, and it's customer-facing, not model-facing.
- **Worth probing in any FDE roadmap session:** how they teach/assess Days 2–7 skills, what portfolio evidence beats certificates, and where course-path candidates fall short in the first 90 days.

---

Start with [Day 1 — What Is an FDE?](fde-day1-what-is-an-fde.md) and read through to Day 13.
