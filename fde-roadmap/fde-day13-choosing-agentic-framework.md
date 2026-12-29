# Forward Deployed Engineering — Day 13: Choosing an Agentic Framework

> Part of the [FDE Roadmap](README.md) — Day 13 of 13.

## Core idea

Don't choose a framework because it's popular — architecture decisions aren't influencer hires. Choose by the problem.

**Problem first. Framework second.**

```mermaid
flowchart TD
    P["Problem first"] --> Q{"What do you need?"}
    Q -->|"RAG + tools"| LC["LangChain"]
    Q -->|"Branching, loops, state"| LG["LangGraph"]
    Q -->|"Specialist agent team"| CREW["CrewAI"]
    Q -->|"GPT agents + handoffs"| OAI["OpenAI Agents SDK"]
    Q -->|"Gemini ecosystem"| ADK["Google ADK"]
    Q -->|"Microsoft / AWS"| MS["Agent Framework / Strands"]
    Q -->|"Type-safe Python"| PYD["Pydantic AI"]
    Q -->|"TypeScript"| TS["Mastra / Vercel AI SDK"]
```

## Framework by problem type

| Need | Framework |
|---|---|
| RAG + tool integrations | **LangChain** |
| Branching, loops, state management | **LangGraph** |
| Team of specialist agents | **CrewAI** |
| GPT-based agents + handoffs | **OpenAI Agents SDK** |
| Gemini ecosystem | **Google ADK** |
| Microsoft ecosystem | **Microsoft Agent Framework** (AutoGen is in maintenance mode; stay updated) |
| AWS ecosystem | **Strands Agents** |
| Type-safe Python agents | **Pydantic AI** |
| TypeScript | **Mastra**, **Vercel AI SDK** |

## Learn fundamentals, not every framework

You don't need to memorise all frameworks. Master the fundamentals that transfer across all of them:
- orchestration,
- memory,
- tool calling,
- observability.

## Don't migrate a working customer system lightly

If the customer already uses another framework, do not push a migration without a solid technical reason. You'll leave the project; the customer lives with the maintenance pain.

## One-line summary

Pick the framework that fits the problem and the customer's ecosystem, invest in transferable fundamentals, and never migrate a working system for fashion.

---

← [Forward Deployed Engineering — Day 12: Multi-Agent Orchestration](fde-day12-multi-agent-orchestration.md) · [Index](README.md)
