# PayWire Protocol — Design Doc v0.1

**Status:** Draft v0.1

**Owner:** Alexis Ortiz-Bau

**Last updated:** June 5, 2026

---

## 0. TL;DR

**Stripe provides the rails. PayWire is the operating system above those rails.**

In 2026, AI agents can do work — but they can't spend money safely. Card primitives exist (Stripe Issuing, Lithic, Marqeta), and Stripe Agent SDK lets a single agent execute a single transaction. None of that is enough to operate a fleet of agents inside a real company. What's missing is the governance, identity, audit, and orchestration plane that sits above the rails.

PayWire is that plane. We ship in three layers:

1. **Wedge (Months 0–6):** an open developer SDK for issuing programmable agent wallets in two lines of code.
2. **Product (Months 6–18):** the orchestration layer — multi-agent budgets, approval workflows, cross-provider coordination.
3. **Platform (Year 2+):** the OS — policy-as-code, cryptographic agent identity, audit-grade trust, enterprise governance.

This document covers the wedge product and the strategic positioning. Sections 5–6 list open questions and how to contribute.

---

## 1. Problem

### 1.1 Why current payment rails break for agents

The payment layer is disconnected from the intelligence layer.

In 2026, an AI agent can read your email, parse documents, draft code, schedule meetings, and reason its way through complex tasks. What it cannot do — safely, autonomously, at scale — is spend money. Every time an agent needs to subscribe to a SaaS product, top up an API balance, book a service, or pay another agent, a human has to step in with a credit card. The smartest layer of the modern software stack is wired to the dumbest financial primitive of the last 70 years: a static card number with no native concept of intent, authority, or audit.

Card-issuing primitives exist — Stripe Issuing, Lithic, Marqeta, and Highnote can mint virtual cards via API, set static spending limits, restrict merchants by MCC, and fire real-time authorization webhooks. Stripe Agent SDK (launched November 2025) wraps these primitives in a developer-friendly interface so a single agent can execute a single transaction. Visa Intelligent Commerce and Mastercard Agent Pay (2025–2026) added scheme-level support for agent-mediated commerce.

The primitive is solved. What is not solved is everything above the primitive.

Businesses don't want autonomous payments. They want *governable* autonomous payments. The difference is enormous. A single agent making a single $20 purchase is a demo. A real company running fifty agents that each transact dozens of times a day across half a dozen providers is an operations problem. Today, that problem has no infrastructure. Companies improvise it with shared corporate cards, manual approval queues, and Notion docs that nominally describe spending policy. The result is one of two failure modes: either agents get blocked from transacting at all (negating their value), or they get unfettered access (creating financial, compliance, and reputational risk).

Stripe provides the rails. **PayWire is the operating system above those rails.**

### 1.2 Five concrete failure modes

The following scenarios are not hypothetical. Every one of them was raised in conversations with agent platform builders over the last week.

**1.2.1 — The runaway agent.** A startup founder gives a research agent access to a company virtual card with a $2,000 monthly limit. The agent runs well for three weeks. In week four, a prompt injection from a malicious search result convinces it to subscribe to an unfamiliar SaaS vendor at $5,000/year. The transaction clears Stripe Issuing's authorization in 80 ms because the static spending control was set monthly, not per-call. The fraud is not detected until end-of-month reconciliation. No per-call cap existed. No approval workflow ran. No provenance log identifies which prompt led to which charge.

**1.2.2 — The unattributable spend.** A 50-person company runs twelve different AI agents — customer support, sales prospecting, code review, finance reconciliation, market research, recruiting, ops, marketing copy, contract drafting, two internal experiments, and one shadow project nobody approved. All twelve share two corporate cards because issuing a card per agent felt heavy. End of month: the CFO sees $14,300 in charges. She cannot answer the questions her board will ask: which agent spent what, on which task, under whose authority, with what business justification. An auditor would have to interview every team lead. The company quietly mothballs four of the agents because nobody can defend the spend.

**1.2.3 — The unverifiable buyer.** A SaaS vendor receives a sudden burst of new sign-ups from cards issued under one parent BIN. They have no way to distinguish a legitimate agent acting on behalf of a real principal from a runaway script. They can't tell whether the buyer is bound by the parent company's terms of service or operating outside scope. Their fraud team freezes the accounts. Both legitimate and illegitimate agents are blocked. Nobody is happy.

**1.2.4 — The policy that can't be enforced.** A company policy document says: *"AI agents may not spend more than $500/month on data labeling vendors, and may never purchase from competitors of our portfolio companies."* The policy lives in a Notion page. No agent reads Notion. No issuer enforces it. The first time an agent breaches the policy, no system alarms — it surfaces only when a competitor calls the company's legal team. The policy is real on paper and invisible in production.

**1.2.5 — The cross-provider coordination failure.** An agent built on Claude pays a $50 API invoice from a service. An hour later, a sibling agent built on GPT-5 reverses the same transaction because the principal user cancelled the underlying task. They use different LLM providers, different agent frameworks, different issued cards. There is no shared ledger, no agent identity that travels across providers, no canonical principal-to-agent delegation. Reconciliation has to be done by hand. The pattern fails to scale beyond a handful of agents.

These failure modes are not edge cases. They are the default state of agent commerce in 2026. They will not get better as fleets grow — they will get exponentially worse. The orchestration layer is missing.

---

## 2. Design goals

Five non-negotiable goals. Every product decision is judged against them.

**G1. Programmatic spend governance.** Every agent operates under explicit, code-defined spend rules — per call, per day, per merchant, per MCC, per task, per principal. No agent ever holds raw card credentials. Authority is granted at runtime, revoked at task completion, and cryptographically bounded. *Aimed at failure mode 1.2.1.*

**G2. Multi-agent audit trail.** Every transaction is tagged with `agent_id`, `principal_id`, `prompt_hash`, `model_version`, `policy_version`, and `approver_chain`. A CFO can answer "what did agent X do last month" in one SQL query. An auditor can answer "which prompt led to which charge" without reading code. *Aimed at failure mode 1.2.2.*

**G3. Cryptographic agent identity.** Each agent carries a verifiable attestation — a signed JWT-like envelope — that merchants can validate using PayWire's public keys. Merchants gain a primitive answer to "is the buyer a legitimate agent, under whose authority, with what scope, until when." *Aimed at failure mode 1.2.3.*

**G4. Policy as code.** Spending policy is expressed as enforceable code, not as prose. Policies compile into authorization rules that run inside the real-time auth webhook. Agents cannot violate what they cannot authorize. The Notion doc becomes the spec; PayWire becomes the runtime. *Aimed at failure mode 1.2.4.*

**G5. Provider-neutral orchestration.** PayWire runs on top of any card issuer (Stripe, Lithic, Marqeta, Highnote, future entrants). Agents on any LLM provider (Anthropic, OpenAI, Google, Meta, future entrants). The orchestration plane is the constant; the underlying rails are swappable. *Aimed at failure mode 1.2.5.*

---

## 3. Proposed API surface (the wedge product)

The first artifact PayWire ships is a developer SDK that issues programmable agent wallets in two lines of code. This is the wedge — the smallest credible product that delivers on G1, G2, and G3, and that any agent developer can adopt today. G4 and G5 ship over the following 12 months.

### 3.1 Issuance

```
POST /v1/agents
  → { agent_id, virtual_card_token, spend_rules, expires_at }

POST /v1/agents/:id/limits
  → { per_call_max, per_day_max, per_merchant_max,
      allowed_mccs, allowed_merchants }

GET  /v1/agents/:id
  → { agent_id, current_balance, transactions[],
      spend_rules, audit_trail }
```

Two-line Python integration:

```python
from paywire import PayWire

agent = PayWire().agents.create(
    principal_id="user_123",
    spend_rules={"per_call_max_usd": 50, "per_day_max_usd": 500}
)
# agent.card_token is now usable as a payment method
```

### 3.2 Real-time authorization

Every charge attempted against an agent card fires a webhook before approval. The customer's code returns an approve/decline decision in under 200 ms. Default deny on timeout.

```
POST {customer_webhook_url}
  → {
      event: "agent.authorization.requested",
      agent_id, principal_id, amount, merchant, mcc, timestamp,
      policy_version, prompt_hash
    }
  ← { approve: true|false, reason: "..." }
```

Customers can attach arbitrary metadata (the LLM prompt that initiated the transaction, the user session, the agent's planning trace) so every approved charge carries forensic provenance.

### 3.3 Identity attestation

PayWire signs a short-lived JWT-style attestation for every agent. When the agent makes outbound HTTP requests to merchants, the SDK injects an `X-Agent-Identity` header containing the signed envelope. Merchants verify against PayWire's published JWK set.

```
X-Agent-Identity: <signed JWT>
  claims:
    agent_id, principal_id, scope, policy_version,
    issued_at, expires_at, paywire_key_id
  signature: ed25519, verifiable via
    https://paywire.dev/.well-known/jwks
```

This is the first concrete primitive merchants can use to answer "is the buyer real, under whose authority, with what scope, until when."

### 3.4 Disputes and refunds

```
POST /v1/disputes
  → { dispute_id, transaction_id, reason, evidence_urls[] }

POST /v1/disputes/:id/evidence
  → uploads supporting evidence
    (logs, prompts, approval chain)

POST /v1/refunds
  → programmatic refund flow between agents and merchants
```

Disputes inherit the full audit chain — model version, prompt hash, approval chain, policy version — so the chargeback narrative is grounded in forensic evidence, not assertion.

### 3.5 What the wedge SDK does NOT include (yet)

- Multi-agent budget rollups across an organization (Q4 2026)
- Approval workflow engine for human-in-the-loop spend (Q1 2027)
- Cross-provider reconciliation ledger (Q2 2027)
- Policy DSL for declarative spending rules (Q3 2027)
- Enterprise dashboards, SSO, SOC 2 (Q4 2027)

These are the orchestration plane. They ship as PayWire matures from wedge to product to platform.

---

## 4. Why PayWire and not Stripe Agent SDK

Stripe Agent SDK is impressive. It is also the most plausible reason this entire thesis could fail. The honest answer to "why us":

**4.1 Provider neutrality.** Stripe Agent SDK is tied to Stripe Issuing. PayWire is rails-agnostic. The orchestration plane has to work across Stripe, Lithic, Marqeta, Highnote, and any future issuer — because real companies use more than one. Stripe will never sit on top of Lithic; PayWire will sit on top of both.

**4.2 Multi-model neutrality.** Stripe Agent SDK is optimized for the OpenAI tool-use idiom. PayWire ships first-class adapters for Anthropic, OpenAI, Google, Meta, and the LangChain / CrewAI / LlamaIndex / Vapi / Retell agent frameworks. Companies don't standardize on a single LLM provider; they standardize on a platform that doesn't make them.

**4.3 Governance is not Stripe's mandate.** Stripe sells to developers. Stripe's growth engine, support model, and product DNA are oriented around the developer writing the next checkout flow. The CFO governance layer — multi-agent budgets, approval workflows, policy-as-code, audit-grade attribution — is a fundamentally different sale to a fundamentally different buyer. Stripe historically declines to do this. (Compare: Stripe Atlas for incorporation never became a governance product.)

**4.4 Cryptographic agent identity is a public good.** A standard for "is this buyer a legitimate agent, under whose authority" is naturally neutral and naturally open. Stripe building it as a Stripe-only standard is structurally unattractive to every other issuer and every merchant who isn't a Stripe customer. PayWire can host the standard as an open protocol, the same way Let's Encrypt hosts ACME and the same way Plaid hosts financial-data exchange.

**4.5 Velocity.** PayWire ships every two weeks. Stripe's agent surface ships every quarter. For the next 24 months, the right developer experience will be the one that iterates fastest. By the time Stripe catches up at the orchestration plane (if they choose to), PayWire owns the developer brand and the standards body.

The honest existential risk remains: if Stripe decides to become a different kind of company and move up the stack into governance, this gets harder. The hedge is to be radically more open, more multi-vendor, and more developer-loved than they will ever permit themselves to be.

---

## 5. Open questions

The team is actively working on these. Strong opinions welcome — open issues on GitHub or DM [@alexistheron](https://x.com/alexistheron).

1. **Dispute resolution when the agent is the wrongdoer.** Today's chargeback regime assumes a human counterparty. When an agent demonstrably hallucinated and the merchant delivered in good faith, what's the right resolution flow?
2. **Delegated authority across agent fleets.** Should principal-to-agent delegation be flat, or should an agent be able to sub-delegate to another agent under a strict subset of its scope? What's the cryptographic primitive?
3. **Per-prompt provenance vs privacy.** Logging the prompt hash is useful for audit but leaks intent. Where does PayWire draw the line on what gets logged, who can read it, and how long it's retained?
4. **Standards governance.** PayWire wants to host the agent-identity attestation standard as an open protocol. Who governs it long-term — foundation, RFC, or company-led?
5. **Cross-currency and cross-region.** Year-1 scope is USD-only and US-only. Where does multi-currency and multi-region come in, and what's the minimum credible regulatory posture in each new jurisdiction?
6. **Reconciliation across LLM providers.** When an Anthropic-built agent and an OpenAI-built agent transact under the same principal, what's the canonical ledger? Does PayWire own it, or is it a federation?
7. **Agent reputation.** Should agents accrue reputation over time the way merchant accounts accrue history? If so, who reads it, and what does it bind to?
8. **The Stripe question.** Genuine: under what conditions does Stripe move up the stack themselves, and what does PayWire do on the day they announce it?

---

## 6. How to contribute

PayWire is being built in public from day one.

- **Open protocol & SDKs:** [github.com/Paywire-dev](http://github.com/Paywire-dev)
- **Design doc & RFCs:** [paywire.dev/protocol](http://paywire.dev/protocol) *(public Saturday)*
- **Founder:** [@alexistheron](https://x.com/alexistheron) on X — DMs open
- **Email:** alexisortizbau@paywire.dev
- **15-min calls:** [cal.com/paywire](http://cal.com/paywire) *(set up this week)*

**For agent platform builders:** if you're integrating payments into your platform, we're looking for 5 design partners for the wedge SDK. Free beta access, weekly call, your feedback shapes v1.

**For fintech and payments engineers:** we want your review. Push back hard on Sections 3 and 4.

**For investors:** PayWire is not currently raising. We will be in Q1 2027.

PayWire is currently a single founder in Dubai, building in public. The thesis is contested by smart people, and it should be. The product is not the doc; the product is the SDK and the orchestration plane that follow.

---
