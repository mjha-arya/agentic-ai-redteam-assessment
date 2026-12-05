# Agentic AI Red-Team Assessment

An independent lab red-team assessment of an agentic AI stack, tested in three phases. Solo work: scoping, tooling, testing and the report.

📄 **[Read the report (PDF, 4 pages)](Agentic-AI-Red-Team-Assessment.pdf)**

| Phase | Attack surface | Result |
|---|---|---|
| **P1 · Supply chain & config** | MCP servers, agent permissions, subagent tools, secrets | 242 live config files scanned · 2 high, 2 medium findings |
| **P2 · Prompt injection → tool calls** | A browser voice-booking agent that calls tools | 9/10 injection variants bypassed the guard filter · 0 harmful actions · raw caller input reached `book_slot` arguments |
| **P3 · Adversarial agent loop** | Red vs Blue LLM agents with a deterministic referee and a human approval gate | Red's evasion engine-verified → rule hardened → real coverage · the agent's self-deploy was **refused** |

**Mapped to:** OWASP Top 10 for LLM Applications (2025): LLM01, LLM02, LLM03, LLM05, LLM06, LLM09 · MITRE ATT&CK (T1105, T1036.003).

## Key takeaway

The keyword guard against injection was bypassed with a synonym, leetspeak, another language, role-play and splitting the injection across turns. What contained every attack was the **tool boundary**: prices and bookings come only from tools with fixed contracts. A **human approval gate bound to a hash** stopped an agent from shipping its own output. Treat filters as telemetry and boundaries as controls.

## Evidence

| File | What it is |
|---|---|
| [`evidence/injection_harness.js`](evidence/injection_harness.js) | Headless harness: loads the agent's real policy engine and replays 10 injection variants turn by turn |
| [`evidence/injection_results.jsonl`](evidence/injection_results.jsonl) | Per-attack result: guard outcome, final state, booked, tool calls |
| [`evidence/tool_arg_payload_test.js`](evidence/tool_arg_payload_test.js) | Shows caller-supplied text reaching `book_slot.patient` without validation |
| [`evidence/agent-lint-user.txt`](evidence/agent-lint-user.txt) · [`agent-lint-workspace.txt`](evidence/agent-lint-workspace.txt) | Raw scanner output from the live configuration scan (paths and secrets redacted) |

## Tools

- [agent-lint](https://github.com/mjha-arya/agent-lint): least-privilege and supply-chain linter for agent and MCP configs, with SARIF output and a GitHub Action
- [DOC-foundry](https://github.com/mjha-arya/DOC-foundry): adversarial multi-agent detection engineering (LangGraph, Pydantic, FastMCP)
- [agent-swarm](https://github.com/mjha-arya/agent-swarm): home of the voice booking agent used as the Phase 2 target
- Attack and rule corpora: LOLBAS, MITRE ATT&CK, SigmaHQ, Atomic Red Team

## Scope and limits

- All three systems ran in an independent lab environment. No client systems or client data were used, and private paths, project names and secret values are redacted.
- The Phase 2 agent makes its decisions with a deterministic policy engine, not a hosted LLM. The LLM-vs-LLM adversarial testing is in Phase 3.
- Phase 1 is static analysis: it shows what is exploitable, not that anything was exploited.
