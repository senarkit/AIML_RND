# AIML_RND
Various Research and Capability based exercises per branch

## Forward Deployed Engineering Roadmap

This branch (`LND/fde-roadmap`) contains a complete, standalone learning roadmap for the **Forward Deployed Engineer (FDE)** role — the engineer embedded with the customer who owns the outcome end to end: discover the real problem, scope it, prove it, ship it, hand it over, and make the product better for the next customer.

**Start here → [fde-roadmap/README.md](fde-roadmap/README.md)** for the full index and reading order.

```mermaid
flowchart LR
    D1["Day 1<br/>What is an FDE"] --> L
    subgraph L["Customer lifecycle (Days 2-7)"]
        D2["Discovery"] --> D3["Scoping"] --> D4["POC"] --> D5["Pilot"] --> D6["Handoff"] --> D7["Feedback loop"]
    end
    L --> T
    subgraph T["Technical depth (Days 8-13)"]
        D8["RAG vs Agent"] --> D9["LLM patterns"] --> D10["Harness"] --> D11["Guardrails"] --> D12["Multi-agent"] --> D13["Frameworks"]
    end
```

### Navigate

| Part | Covers | Link |
|---|---|---|
| **Day 1** | What is an FDE? Role comparison vs data scientist, ML/AI/software engineer, architect, consultant | [fde-day1-what-is-an-fde.md](fde-roadmap/fde-day1-what-is-an-fde.md) |
| **Days 2–7** | Customer lifecycle: discovery → scoping → POC → pilot → handoff & monitoring → field feedback loop | [Start at Day 2](fde-roadmap/fde-day2-customer-discovery.md) |
| **Days 8–13** | Technical depth: RAG vs agents, LLM patterns, harness & memory, guardrails & observability, multi-agent orchestration, choosing a framework | [Start at Day 8](fde-roadmap/fde-day8-rag-vs-agent-harness.md) |
| **Full index** | Reading order, one-line summary of every day, and how it maps to a RAG/agentic-AI learning track | [fde-roadmap/README.md](fde-roadmap/README.md) |

Each day is self-contained with its own diagram and prev/next navigation, but the sequence is the job: read Day 1 through Day 13 in order.
