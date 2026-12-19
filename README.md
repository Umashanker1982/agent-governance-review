# Agent Architecture & Governance Review: SupportPilot

Module 3 assessment, AI Agentic Engineering & FDE course. **Author: Umashanker.**

A design review for **SupportPilot**, a secure, production-ready AI agent that triages and resolves customer support tickets for a SaaS company. It can issue refunds, so it operates under strict governance.

📄 **Start here: [design-review.md](design-review.md)**

| Required item | Where in [design-review.md](design-review.md) |
|---|---|
| Architecture: components, data flow, integration points | §1 |
| Session management | §2 |
| Skills / reusability | §3 |
| Subagent strategy | §4 |
| Permission model (least privilege) | §5, plus [config/permissions.yaml](config/permissions.yaml) |
| Human oversight: approval gates, logging, escalation | §6 |
| Cost management | §7 |
| Risk analysis | §8 |
| **Architecture diagram** (users, orchestrator, tools, subagents, data stores, external APIs) | "Architecture Diagram" (Mermaid, renders on GitHub) |
| **Rationales** (decision → why → risk addressed) | "Rationale" table, 13 decisions |
| **Cost / risk summary** | "Cost & Risk Summary": quantified cost estimate (about $0.014 per ticket, about $430 a month at 30k tickets) and a risk register with likelihood and impact |

**Key design choices:**
- The Orchestrator never holds payment credentials. Refunds go through an isolated Refund Subagent, and only after a human approves anything over $50.
- Every tool call is checked server-side for ticket ownership and logged to an append-only audit store.
- Haiku handles high-volume lookups, Sonnet handles reasoning, and prompt caching plus per-ticket budgets cap the cost.

References: Anthropic *Building with Claude*, OWASP Top 10 for LLM Applications, the NIST AI RMF, and the AWS Well-Architected ML Lens.
