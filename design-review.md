# Design Review: SupportPilot — Agentic Customer Support System

**Scenario.** SupportPilot triages and resolves inbound customer support tickets (web widget, email, Slack) for a SaaS company: it looks up account/order data, searches a knowledge base, drafts replies, and can issue refunds up to a threshold, escalating anything riskier to a human agent. Built on the Claude Agent SDK, deployed behind a company API gateway.

## 1. Architecture

**Components.** A Gateway authenticates the customer/agent and routes each ticket to an **Orchestrator** (Claude Sonnet) that owns the conversation. The Orchestrator calls narrow **tools** exposed as MCP servers — crm.lookup_customer, orders.get_order, kb.search, payments.issue_refund, comms.send_reply — and delegates to two **subagents**: a Research Subagent (gathers context) and a Refund Subagent (drafts and executes payment actions). Data stores: Redis (session state), Postgres (append-only audit log), a vector index (KB). External APIs: Stripe, the CRM, and the shipping/order system. A Human Oversight layer (Slack approval bot + escalation queue) sits between the Refund Subagent and Stripe.

**Data flow.** Customer message → Gateway → Orchestrator → Research Subagent (parallel read-only lookups) → Orchestrator drafts a response or refund action → if the action is sensitive, it stops at the Human Approval Gate → on approval, the Refund Subagent executes the write → the audit log records the full chain → the reply is sent back through the Gateway.

**Integration points.** All external calls are mediated by tool wrappers, never by direct model network access — this is what makes the permission model and audit logging enforceable in one place instead of scattered across prompts.

## 2. Session Management

Each ticket thread is a Redis-backed session (key = ticket ID) holding conversation history, retrieved facts, and any pending-approval state, with a 30-minute idle timeout that auto-summarizes the session and archives it to Postgres. On a crash or restart, the Orchestrator rehydrates from the last Redis checkpoint and the audit log, and replays only unacknowledged steps — write actions carry idempotency keys so a replay can never issue a duplicate refund.

## 3. Skills / Reusability

Work is decomposed into single-purpose, independently versioned tools with narrow JSON schemas (lookup, search, and one write action per tool) rather than one broad "do anything" tool. This keeps each tool's blast radius small, lets us unit-test tools in isolation, and means adding a new capability (e.g., subscriptions.cancel) is a new tool registration, not a rewrite of the Orchestrator's prompt or logic.

## 4. Subagent Strategy

We delegate when a task needs an isolated context window or a different permission tier than the Orchestrator. The **Research Subagent** runs on Haiku, is read-only, and can fan out lookups in parallel — this keeps the Orchestrator's context small and cheap. The **Refund Subagent** is the only component holding payment-write credentials; the Orchestrator never touches Stripe directly. This isolation means a prompt-injection or reasoning error in the main conversation cannot, by itself, move money — the payment path has its own narrower agent, its own tool schema, and its own approval checkpoint.

## 5. Permission Model

Every tool and subagent gets its own short-lived, scoped credential from a secrets manager, not a shared master key. Orchestrator token: read-only CRM/orders/KB. Refund Subagent token: create-refund only on a Stripe **restricted key**, with a server-side cap (not just a prompt instruction) on amount and currency. The Gateway additionally enforces that an agent can only act on tickets assigned to its authenticated owner, so even a fully-scoped tool call fails if it targets a ticket outside the current session.

## 6. Human Oversight

Any refund over $50, or any action tagged sensitive (account deletion, discount override, policy exception), routes to a Slack approval gate; a human reviewer must Approve/Deny, and that decision — with reviewer identity and timestamp — is written to the audit log alongside the model's stated rationale. Every tool call and model decision tied to a ticket is logged append-only (who, what, when, why). Escalation to a human queue is automatic on: self-reported low model confidence, two failed resolution attempts, or detected customer frustration signals.

## 7. Cost Management

Cheap, high-volume work (triage, classification, the Research Subagent) runs on Haiku; Sonnet is reserved for the Orchestrator's reasoning and refund drafting, where judgment quality matters more than unit cost. System prompts and KB documents are prompt-cached, since they repeat across nearly every ticket — this is the single largest lever, cutting input-token cost substantially on repeat context. Each ticket has a hard token budget (~50K tokens) and a max tool-call count; if exceeded, the ticket auto-escalates to a human rather than looping. Non-urgent analytics (e.g., nightly cost/quality reporting) uses the batch API.

## 8. Risk Analysis

| Failure mode / abuse scenario | Mitigation |
|----|----|
| Prompt injection via customer message or scraped KB content | All external content is untrusted input; tool-call arguments are schema-validated server-side; payment caps enforced outside the prompt |
| Hallucinated policy claims | Answers grounded in KB search with required source citations; no supporting doc → flagged, not answered |
| Refund abuse / social engineering for repeat refunds | Idempotency keys, per-customer daily refund velocity limits, anomaly alerting on the audit log |
| PII leakage to logs or lower-tier models | Output redaction before logging to observability tooling; field-level encryption at rest; PII stripped before Haiku calls |
| Runaway cost / infinite tool-call loop | Per-ticket token budget and tool-call cap with circuit breaker to human handoff |
| Cross-tenant data leak / session hijack | Server-side ticket-ownership check on every tool call, independent of what the Orchestrator claims |
| Model/vendor outage | Session state persisted in Redis/Postgres so no data loss; automatic fallback to human queue |

# Architecture Diagram

SupportPilot, an agentic customer support system. GitHub renders this Mermaid diagram natively.

```mermaid
flowchart LR
    subgraph Users
      C["Customer<br/>(web / email / Slack)"]
      H["Human Support Agent<br/>(reviewer)"]
    end
    subgraph Core["Agent Core"]
      G["Gateway<br/>authN · rate limit · routing"]
      O["Orchestrator<br/>Claude Sonnet"]
      R["Research Subagent<br/>Claude Haiku · read-only"]
      F["Refund Subagent<br/>Claude Sonnet · scoped write"]
    end
    subgraph Tools["Tools (MCP servers)"]
      T1[crm.lookup_customer]
      T2[orders.get_order]
      T3[kb.search]
      T4[payments.issue_refund]
      T5[comms.send_reply]
    end
    subgraph Oversight["Human Oversight"]
      AG{"Slack Approval Gate<br/>> $50 or sensitive action"}
      EQ["Escalation Queue<br/>low confidence / repeated failure"]
    end
    subgraph Stores["Data Stores"]
      RS[("Redis<br/>session state, TTL 30m")]
      PG[("Postgres<br/>append-only audit log")]
      VI[("Vector index<br/>knowledge base")]
    end
    subgraph Ext["External APIs"]
      ST["Stripe<br/>restricted refund key"]
      CRM[CRM system]
      OAPI[Order / shipping API]
    end
    C --> G --> O
    O <--> RS
    O --> R
    R --> T1 & T2 & T3
    T1 --> CRM
    T2 --> OAPI
    T3 --> VI
    O -- "sensitive action" --> AG
    AG -- approve --> F
    AG -- "deny / escalate" --> EQ
    H -- reviews --> AG
    H --> EQ
    O -- "low confidence" --> EQ
    F --> T4 --> ST
    O --> T5 --> C
    O -. log .-> PG
    F -. log .-> PG
    AG -. log .-> PG
    T4 -. log .-> PG
```

**Reading the diagram:** the Orchestrator never calls Stripe directly. Only the Refund Subagent can, and only after the Human Approval Gate. Every write, and every approval decision, is logged to the append-only audit store, independent of what the model reports about itself.

# Rationale

Why each major design decision was made, and the specific risk it addresses.

| # | Decision | Rationale | Risk addressed |
|----|----|----|----|
| 1 | All external calls go through typed MCP tool wrappers, never direct model network access | Centralizes where auth, validation, and logging happen, instead of scattering trust decisions across prompts | Uncontrolled/unauditable model actions; inconsistent enforcement |
| 2 | Session state in Redis, keyed by ticket ID, with idle-timeout summarization to Postgres | Cheap, fast state for active conversations; bounded memory growth; nothing is lost when a ticket goes idle | Session bloat/cost creep; state loss on restart |
| 3 | Idempotency keys on all write tool calls (especially refunds) | Crash recovery replays unacknowledged steps; a replay must not become a duplicate action | Duplicate refunds / double-charging on retry or crash |
| 4 | One tool = one narrow capability (lookup, search, or single write), not broad multi-purpose tools | Small blast radius per tool; independently testable and versionable; new capability = new registration, not a prompt rewrite | Over-privileged tools; hard-to-audit "do anything" actions |
| 5 | Research Subagent on Haiku, read-only, parallel fan-out | Bulk of ticket volume is lookup/summarization — a cheaper model is sufficient and keeps the Orchestrator's context lean | Cost overrun on high-volume, low-complexity work |
| 6 | Refund Subagent isolated with its own credentials; Orchestrator never holds payment-write access | Limits what a compromised or manipulated main conversation can do — payment actions require crossing into a separately-scoped agent | Prompt injection or reasoning error leading directly to unauthorized payment |
| 7 | Per-tool, short-lived, least-privilege credentials from a secrets manager (e.g., Stripe restricted key, capped amount) | No shared master key; a leaked or misused credential only grants the one narrow capability it was issued for | Credential compromise having broad, unbounded impact |
| 8 | Server-side ticket-ownership check on every tool call | The model's claims about which ticket it's acting on are not trusted as the sole access check | Cross-tenant data leakage / session hijacking |
| 9 | Human approval gate for refunds over $50 or any sensitive action | Bounds autonomous financial/account impact to a threshold humans have accepted; anything larger gets a second set of eyes | Financial loss and reputational risk from fully autonomous high-impact actions |
| 10 | Append-only audit log for every tool call, model rationale, and approval decision | Enables after-the-fact investigation and accountability; reviewer identity and timestamp are recorded, not just the outcome | Disputed actions with no record of why they happened or who approved them |
| 11 | Automatic escalation on low self-reported confidence, repeated failure, or frustration signals | Keeps humans in the loop before a bad interaction compounds, without requiring the model to always be right | Customer harm / churn from an agent persisting on a path it shouldn't |
| 12 | Prompt caching for system prompt + KB content; per-ticket token/tool-call budget with circuit breaker | Removes the largest recurring cost driver (repeated static context) and bounds the worst case (loops, runaway tool use) | Cost overrun; infinite-loop or excessive-tool-call failure mode |
| 13 | KB-grounded answers with required source citation; no supporting doc → flagged instead of answered | Model is not the source of truth for policy; every claim traces to a document | Hallucinated policy answers given to customers |

# Cost & Risk Summary

## Cost

| Driver | Approach | Effect |
|----|----|----|
| Model selection | Haiku for triage & Research Subagent; Sonnet for Orchestrator reasoning and Refund Subagent | Cheap model absorbs the high-volume, low-complexity share of work |
| Prompt caching | System prompt + KB documents cached, reused across nearly every ticket | Largest lever — cuts repeated input-token cost substantially |
| Token/tool-call budget | ~50K token cap and max tool-call count per ticket | Bounds worst-case cost per ticket; forces handoff instead of runaway spend |
| Batch API | Nightly cost/quality analytics run as batch, not real-time | Non-urgent work priced and scheduled off the critical path |
| Parallel read-only lookups | Research Subagent fans out CRM/order/KB calls concurrently | Lower latency without added model cost |

## Cost estimate (quantified)

Assumptions: **30,000 tickets a month**. Claude Sonnet 5.5 costs $2 input, $10 output and $0.10 cache read per million tokens. Claude Haiku 5.5 costs $0.10 input and $0.50 output (Dec 2026 list prices). 10% of tickets involve a refund.

| Step (per ticket) | Model | Tokens (in / cached / out) | Cost |
|---|---|---|---|
| Triage / classification | Haiku | 1,500 / 0 / 100 | $0.0002 |
| Research Subagent (parallel lookups) | Haiku | 4,000 / 0 / 600 | $0.0007 |
| Orchestrator reasoning + reply | Sonnet | 2,000 / 4,000 / 800 | $0.0124 |
| Refund Subagent (10% of tickets) | Sonnet | 3,000 / 0 / 400 | $0.0010 (averaged) |
| **Total per ticket** | | | **≈ $0.014** |

| Scenario | Per ticket | Per month (30k tickets) |
|---|---|---|
| **This design** (tiered models + prompt caching) | ≈ $0.014 | **≈ $430** |
| Same design without prompt caching | ≈ $0.022 | ≈ $660 |
| Single Sonnet model for everything, no caching | ≈ $0.039 | ≈ $1,170 |
| Hard cap (50K-token budget per ticket, worst case) | ≤ $0.20 | n/a, bounded by circuit breaker |

**Budget guardrails:** alert at 80% of a $600/month budget. Per-ticket circuit breaker at 50K tokens or 15 tool calls, after which the ticket is handed to a human. Weekly review of cost per resolved ticket.

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|----|----|----|----|
| Prompt injection (customer message or KB content) | Medium | High | Untrusted-input treatment; server-side schema validation; payment caps enforced outside the prompt |
| Hallucinated policy claim | Medium | Medium | KB-grounded answers with required citation; unsupported claims flagged, not answered |
| Refund abuse / repeat social engineering | Low | High | Idempotency keys, per-customer refund velocity limits, anomaly alerts on the audit log |
| PII leakage (logs, lower-tier model) | Low | High | Redaction before logging; encryption at rest; PII stripped before Haiku calls |
| Runaway cost / infinite tool loop | Low | Medium | Per-ticket token and tool-call caps with circuit breaker to human handoff |
| Cross-tenant data leak / session hijack | Low | High | Server-side ticket-ownership check on every tool call |
| Model or vendor outage | Low | Medium | State persisted in Redis/Postgres; automatic fallback to human queue |
| Credential compromise | Low | High | Short-lived, least-privilege, per-tool credentials from secrets manager; no shared master key |

**Residual risk summary.** After mitigation, the highest remaining risk is **prompt injection leading to an unwanted refund**. It's bounded three ways: payments live in a separately credentialed subagent, there's a $50 human gate, and Stripe enforces a restricted-key amount cap. The worst case for a single ticket is therefore one refund of $50 or less without review. Risk owners: Support Operations owns approvals and escalations, Security owns credentials and injection testing, and Finance owns refund velocity limits.
