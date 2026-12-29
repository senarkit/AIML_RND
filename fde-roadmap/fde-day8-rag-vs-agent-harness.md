# Forward Deployed Engineering — Day 8: RAG vs AI Agent & Harness Engineering

> Part of the [FDE Roadmap](README.md) — Day 8 of 13.

## Core idea

Using an agent framework like LangGraph does not make a system agentic. What matters is who decides the execution path — you, in advance, or the system, at runtime.

```mermaid
flowchart TD
    subgraph NA["Non-agentic (fixed path)"]
        Q1["Question"] --> R1["Retrieval"] --> L1["LLM"] --> A1["Answer"]
    end
    subgraph AG["Agentic (system decides)"]
        Q2["Goal"] --> PLAN["Plan"] --> TOOL["Choose tools + data"] --> REASON["Reason"] --> MEM["Memory"] --> A2["Answer / action"]
        REASON -->|"not done"| PLAN
    end
    AG --> HARNESS["Harness: tools · memory · context ·<br/>guardrails · observability · review · orchestration"]
```

## Non-agentic vs agentic

### Non-agentic system (e.g., simple RAG)

Fixed path decided in advance:

**Question → Retrieval → LLM → Answer**

Example: "What is binary search?" — retrieve course material, pass it to the LLM, generate the answer. Predictable, constrained, and often exactly right for the job.

### Agentic system

The system itself decides what to do next:

Example: "Analyse my DSA performance and make a personalised 7-day study plan." The system must decide:
- when and what performance data to fetch,
- how to identify weak topics,
- which questions to recommend for each day.

Components involved: question, retrieval, tools, reasoning, memory, planning, LLM, answer.

## A powerful model is not an agent

Buying a Ferrari engine does not give you a Ferrari — you still need steering, brakes, wheels, and chassis. Likewise, a strong reasoning model alone is not production-ready.

## Harness Engineering

The operational infrastructure built around the model is the **harness**, and building it is **Harness Engineering**. It includes:

- **Tools** — APIs and actions the agent can take.
- **Memory** — state across steps and sessions.
- **Context management** — what goes into the model's context, and when.
- **Guardrails** — limits on what the agent may do.
- **Observability** — tracing and monitoring of agent behaviour.
- **AI review loops** — checks on the agent's own output/actions.
- **Orchestration** — coordinating steps, retries, and flow.

The harness is what handles failure: a wrong API call, an infinite loop, or the agent burning through the customer's token budget.

**The LLM provides intelligence; the harness makes the agent reliable in production.**

## Engineering judgement

Forcing an agent into every problem is not engineering. Judgement is knowing:
- where simple RAG is enough (e.g., "What is binary search?"), and
- where a true agent is warranted (e.g., a personalised 7-day study plan).

## One-line summary

Agentic means the system decides its own path at runtime; and a model becomes a reliable production agent only through harness engineering — tools, memory, context, guardrails, observability, review loops, and orchestration.

---

← [Forward Deployed Engineering — Day 7: The Field Feedback Loop](fde-day7-field-feedback-loop.md) · [Index](README.md) · [Forward Deployed Engineering — Day 9: LLM Patterns, RAG vs Fine-Tuning](fde-day9-llm-patterns-rag-vs-finetuning.md) →
