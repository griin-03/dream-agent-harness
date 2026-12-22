# Reverse-Engineering Vita Dream's Agent Harness — Day 2 (Option A)

Live interactive architecture diagram + evidence-tagged hypotheses:
**https://griin-03.github.io/dream-agent-harness/**

## Summary
Black-box reverse engineering of Vita Dream (`https://dream.vita.day`) based on 5 structured live probes (383 credits total, 1 image render) plus live MCP protocol probing (`dream.vita.day/api/mcp`).

## Key Discoveries
- **Virtual Read-Only POSIX Context Sandbox:** The agent inspects brand & session state via a `read-only shell` (`Bash` tool) mounted over `/resources/brand/` and `/resources/session/` — with strict cross-session isolation (new sessions do not mount prior sessions' AI-generated gallery artifacts).
- **Event-Driven Two-Turn Async Loop:** Image generation closes Turn 1 at ~14.3s while rendering; frontend polls `/job-progress/summaries` until completion (~35.3s), which automatically triggers a **2nd agent turn** for vision/OCR self-review and auto-saving to `Thư viện` (explaining why external MCP Dispatch — which lacks this wakeup callback — drops async renders).
- **Exact Credit Metering:** Both LLM reasoning turns (fractional credits: `16.7`, `28.0`, `35.9`, `23.2`, `21.0`) and media renders (`258.0`) are metered to the shared brand pool (`97,650 → 97,267 = −383` exact reconciliation).
- **Layered Guardrails & HITL:** Pre-spend 5-step clarification wizard, third-party trademark refusal, mandatory approval cards for outbound connectors, and a separate 11-node ReactFlow Workflow DAG runner with partial downstream replay.
