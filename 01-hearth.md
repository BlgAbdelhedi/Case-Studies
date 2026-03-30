# Hearth — Agentic AI for Refugee Resettlement

**Domain:** Civic technology / humanitarian services
**System type:** Multi-step agentic reasoning over fragmented knowledge
**Status:** Concept system — architectural case study

---

## The Problem

A refugee family arrives in a new city. Their caseworker has 48 hours to determine what they are entitled to: housing support, school enrollment for three children, healthcare registration, employment authorization, food assistance, language services. Each entitlement lives in a different database, governed by different rules, administered by a different agency, and varies by municipality, family composition, legal status category, and date of arrival.

The caseworker is not a lawyer. They are usually a social worker carrying 40 active cases. They have a binder. The binder is six months out of date.

This is not a search problem. Search returns documents. What the caseworker needs is reasoning — someone who can take a specific family's profile and navigate a fragmented, rule-laden system to surface exactly what applies, in plain language, with a clear next action attached to every finding.

That is what Hearth is designed to be.

---

## The System

Hearth is an agentic AI assistant for resettlement caseworkers. A caseworker describes a family's situation — legal status, country of origin, family composition, date of arrival, current location — and Hearth reasons through applicable entitlements across housing, education, healthcare, employment, and food assistance, returning structured findings with source citations and prioritized next actions.

The system is designed around three constraints that shaped every architectural decision:

**Constraint 1 — Caseworkers are not technical users.** The interface must be conversational. No structured forms. No dropdown menus for legal status categories. A caseworker should be able to describe a situation the way they would to a colleague and receive a useful answer.

**Constraint 2 — The knowledge is fragmented and volatile.** Entitlement rules change. Municipal policies differ from federal policy. A system that embeds rules as static prompts will drift out of date and give wrong answers with false confidence. The architecture must treat knowledge as a live, queryable layer — not a baked-in assumption.

**Constraint 3 — Data about vulnerable people must not leave the device.** Attorney-client privilege does not apply to social workers, but the ethical obligation is the same. Family data — legal status, country of origin, household composition — is sensitive by definition. The system must be capable of running fully on-premise.

---

## Architecture

### Agent Design

Hearth uses an objective-driven agentic loop rather than a single-pass prompt. The distinction matters.

A single-pass approach sends the caseworker's description to a language model and returns an answer. This works for simple queries. It fails for entitlement reasoning because the answer depends on conditions the model must discover incrementally — the family's legal status category determines which housing programs are available, which in turn determines what documentation is required, which in turn determines the timeline.

The agent instead receives a normalized intake profile and pursues an objective: *determine all applicable entitlements for this family profile and return structured findings with citations*. It does this by calling tools in sequence, reasoning about what it has learned before deciding what to look up next.

```
Caseworker input
      │
      ▼
┌─────────────────────┐
│  Intake Parser      │  Extracts structured profile from
│                     │  natural language description
└──────────┬──────────┘
           │  Profile: { status, origin, composition,
           │             arrivalDate, municipality }
           ▼
┌─────────────────────┐
│  Agent Loop         │  Objective: find all entitlements
│                     │
│  1. Query tools     │──→ KnowledgeBase.query(topic, profile)
│  2. Reason          │      returns: rules, conditions, sources
│  3. Identify gaps   │
│  4. Query again     │──→ PolicyIndex.lookup(municipality, program)
│  5. Synthesize      │      returns: current policy, date, source
│                     │
│  Terminates when:   │
│  no open conditions │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Output Formatter   │  Structured findings per domain
│                     │  Source citation on every claim
│                     │  Prioritized next actions
└─────────────────────┘
           │
           ▼
     Caseworker view
```

The agent is explicitly constrained to evidence-referenced outputs only. It cannot state that a family is entitled to something without citing the specific rule or policy that supports that conclusion. This is a hard architectural constraint — not a prompt instruction, but a validation step that rejects any finding without a citation before it reaches the output formatter. Hallucinated entitlements in this domain have direct consequences for vulnerable people.

### Knowledge Layer

The knowledge layer is the system's most critical component and the one most often underspecified in agentic designs.

Hearth separates knowledge into two tiers:

**Tier 1 — Federal and statutory rules.** Relatively stable. Updated quarterly. Stored as structured documents in a local vector store. These cover foundational entitlements: refugee status categories under the Refugee Act, federal resettlement program timelines, employment authorization schedules.

**Tier 2 — Municipal and programmatic policy.** Volatile. Updated continuously. Stored in a policy index with source URLs, effective dates, and expiry signals. The agent queries this tier with explicit awareness that the answer may be stale — it surfaces the effective date of every policy finding alongside the finding itself.

This separation prevents a common failure mode: treating all knowledge as equally reliable. A caseworker seeing "housing assistance available — effective March 2024" can assess that finding differently than they would assess "housing assistance available" with no date attached.

### Privacy Architecture

On-premise deployment is a first-class design requirement, not an afterthought.

The system runs entirely within the organization's infrastructure. The language model is served locally via Ollama. No family data transits an external API. The vector store and policy index are self-hosted. The only external dependency is the policy index update mechanism — a scheduled fetch of public government sources — which operates on policy documents, not case data.

The provider adapter pattern allows the model layer to be swapped via configuration:

```typescript
type ModelProvider = 'ollama' | 'claude-api' | 'none'

interface ProviderConfig {
  provider: ModelProvider
  model: string
  endpoint?: string
}
```

Organizations with internet access and appropriate data agreements can route to Claude API for higher capability. Organizations with strict data residency requirements use Ollama. The agent logic is identical in both cases — only the model call changes.

### Deterministic Pipeline

Every agent step is logged with a deterministic identifier. Given the same intake profile and the same knowledge state, the system produces the same output. This is essential for two reasons:

First, caseworkers need to explain their decisions. If a supervisor asks why a family was directed toward Program A rather than Program B, the caseworker must be able to point to a specific rule and a specific reasoning step — not "the AI said so."

Second, the system must be auditable when entitlements are disputed. The chain-of-custody log records every tool call, every knowledge query, every reasoning step, and every output — timestamped and immutable. This is not a nice-to-have. It is the difference between a system that can be used in a professional context and one that cannot.

---

## Key Tradeoffs

**Agentic loop vs. single-pass prompt**

The agentic loop is slower and more expensive per query. A single-pass prompt returns in under two seconds. The agent loop takes 8–15 seconds depending on entitlement complexity. For a caseworker with 40 active cases this is acceptable — they are not looking for instant answers, they are looking for correct ones. The tradeoff is worth it.

The deeper reason for the agentic design is correctness under uncertainty. Single-pass prompts cannot ask follow-up questions of a knowledge base. When the answer to "is this family eligible for X" depends on conditions that require a second lookup, a single-pass system either hallucinates or hedges. The agent can say: *I do not yet have enough information to determine housing eligibility — let me check the municipal housing authority policy first.*

**Local model vs. API model**

Local models (Ollama + Llama 3 / Mistral) perform well on structured retrieval tasks with clear context. They underperform on complex multi-condition reasoning with ambiguous inputs. The provider adapter accepts this tradeoff explicitly — organizations that need maximum reasoning capability use the API; organizations that cannot send data externally accept reduced performance on edge cases in exchange for privacy guarantees.

**Citation requirement as constraint**

Requiring a source citation on every finding eliminates a class of outputs the agent might otherwise produce: reasonable-sounding but unsupported conclusions. This makes the system more conservative — it will sometimes say "I could not find a current policy for this municipality" rather than extrapolating from a nearby jurisdiction. For this domain, conservative and transparent is the right failure mode. A caseworker can follow up on an unanswered question. They cannot un-act on a wrong answer.

**What I would do differently**

The policy index update mechanism is the system's weakest point in the current design. Fetching public government sources on a schedule works but is fragile — government sites change structure, URLs break, document formats vary. A production version would invest heavily here: a dedicated policy ingestion pipeline with change detection, human review for high-stakes policy updates, and explicit staleness warnings when a policy document has not been refreshed within a defined window.

---

## Outcome

Hearth is designed to compress the time a caseworker spends navigating the entitlement system from hours to minutes — not by replacing their judgment, but by giving them accurate, cited, structured information to act on.

The system does not make decisions. It surfaces what applies, explains why, cites the source, and suggests the next action. The caseworker decides. The agent handles the lookup and reasoning that currently lives in a six-month-old binder and a network of informal knowledge held by more experienced colleagues.

For the families, the outcome is more consistent service. Entitlements that a caseworker knew about because they happened to have handled a similar case last month get surfaced for every family, every time. The quality of support stops depending on which caseworker you happen to be assigned to.

---

## Technical Appendix

**Stack**
- Runtime: Node.js
- Language model: Ollama (local) / Claude API (cloud)
- Vector store: ChromaDB (self-hosted)
- Policy index: PostgreSQL + scheduled fetch pipeline
- Frontend: React + TypeScript
- Deployment: Docker, fully on-premise capable

**Agent framework**
Custom objective-driven loop — no LangChain or AutoGen dependency. Tool calls are typed TypeScript functions. The agent receives a tool registry at initialization and selects tools by name. Adding a new knowledge domain means adding a new tool to the registry — no changes to the agent core.

**Audit log schema**
```typescript
type AuditEntry = {
  sessionId:   string    // unique per caseworker session
  stepId:      string    // deterministic step identifier
  stepType:    'intake' | 'tool_call' | 'reasoning' | 'output'
  timestamp:   Date
  input:       unknown   // sanitized — no PII in audit log
  output:      unknown
  toolName?:   string
  sourceUrl?:  string
  modelUsed:   string
}
```

PII is explicitly excluded from the audit log. The log records what the agent reasoned, not who it reasoned about.
