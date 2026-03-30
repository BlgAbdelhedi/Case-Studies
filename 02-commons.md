# Commons — Agentic AI for Smallholder Farmers

**Domain:** Agricultural technology / rural development
**System type:** Multi-step agentic reasoning over distributed expert knowledge
**Status:** Concept system — architectural case study

---

## The Problem

There are 500 million smallholder farms in the world. They produce roughly a third of the global food supply. The people who run them — families farming two to five hectares, often in remote areas, often without reliable internet — make decisions every season that determine whether the harvest covers costs, whether the soil remains viable for another decade, whether the family eats.

Those decisions require knowledge that large agricultural operations access routinely: current commodity prices, subsidy program eligibility, optimal planting windows for specific soil and climate conditions, pest and disease identification, input cost comparisons, market linkages. Agribusiness has agronomists on staff. Smallholders have neighbors, experience, and increasingly, a phone.

The phone is where Commons begins.

Access to expert agricultural knowledge has historically been a function of wealth and scale. A cooperative that can afford a consultant gets answers tailored to its situation. A family farm in a remote valley gets a government pamphlet printed three years ago. Commons is designed to close that gap — not by replacing the agronomist, but by making agronomic reasoning accessible through a conversational interface that works on a low-end Android device, in the farmer's language, at the moment of decision.

---

## The System

Commons is an agentic AI assistant for smallholder farmers and the cooperative managers who support them. A farmer describes a situation — a yellowing crop, an upcoming planting decision, a question about whether a government subsidy applies to their holding — and Commons reasons through available knowledge to surface a practical, specific, cited response.

The system operates across five knowledge domains: agronomy (soil, crop, pest, disease), market intelligence (commodity prices, seasonal trends), subsidy and program eligibility, input sourcing (fertilizer, seed, equipment), and weather and climate context.

Three constraints shaped the architecture throughout:

**Constraint 1 — The user is not an agricultural expert.** A farmer describing a crop problem will say "the leaves are turning yellow from the edges." They will not say "interveinal chlorosis suggesting magnesium deficiency." The intake layer must bridge this gap without requiring the user to learn new vocabulary.

**Constraint 2 — Knowledge freshness matters asymmetrically.** Agronomy changes slowly. Commodity prices change daily. Subsidy program rules change seasonally. A single knowledge architecture that treats all of these identically will either be dangerously stale on fast-moving information or unnecessarily expensive to refresh on stable information.

**Constraint 3 — The system must work in low-connectivity environments.** Smallholder farms are often in areas with intermittent connectivity. The system must cache intelligently, degrade gracefully, and return useful partial answers when full knowledge retrieval is not possible.

---

## Architecture

### Why an Agent, Not a Search Interface

The first design decision was whether Commons should be a search tool or an agent. Search returns documents. An agent pursues an objective.

For most agricultural queries, search is insufficient. A farmer asking "should I plant maize now" is not asking for documents about maize planting. They are asking a question whose answer depends on: their location and current weather pattern, their soil type, the current commodity price for maize relative to alternative crops, whether they have already applied for the relevant input subsidy this season, and what pest pressure exists in their region right now. A search engine cannot synthesize across these dimensions. An agent can.

Commons uses an objective-driven agentic loop. The farmer's natural language input is parsed into a structured query profile. The agent then pursues a response objective — *produce a specific, actionable recommendation with citations for this farmer's situation* — by calling tools in sequence, building context with each step before deciding what to look up next.

```
Farmer input (natural language, local language)
      │
      ▼
┌─────────────────────────┐
│  Intake Parser          │  Natural language → structured profile
│                         │  { crop, symptom, location, season,
│                         │    holdingSize, query_type }
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Agent Loop             │  Objective: actionable recommendation
│                         │  with citations
│  Tools available:       │
│  ├─ AgronomyBase.query  │  → crop/pest/disease/soil knowledge
│  ├─ MarketFeed.current  │  → live commodity prices + trends
│  ├─ SubsidyIndex.check  │  → eligibility by region + holding
│  ├─ WeatherContext.get  │  → current + forecast by coordinates
│  └─ InputMarket.query   │  → input costs + availability nearby
│                         │
│  Loop terminates when:  │
│  recommendation is      │
│  fully evidenced        │
└──────────┬──────────────┘
           │
           ▼
┌─────────────────────────┐
│  Response Formatter     │  Plain language output
│                         │  Source on every factual claim
│                         │  Prioritized actions (do this first)
│                         │  Offline-safe fallback if tools fail
└─────────────────────────┘
           │
           ▼
     Farmer view (mobile, low-bandwidth optimised)
```

### Knowledge Architecture

The asymmetric freshness problem shaped the knowledge layer into three tiers, each with a different refresh strategy and reliability contract:

**Tier 1 — Agronomic knowledge base.** Stable, deep, curated. Crop physiology, pest and disease identification, soil management, planting calendars by climate zone. Updated quarterly through a structured review process. Stored in a local vector database, queryable by the agent via semantic search. When the agent receives a symptom description it queries this tier first — the answer to "yellowing leaves from the edge in maize" is agronomic before it is anything else.

**Tier 2 — Market and price intelligence.** Volatile, shallow, high-stakes. Commodity prices for staple crops, seasonal price trend patterns, market linkage information for nearby collection points. Pulled from public agricultural market feeds and cached with a 24-hour TTL. The agent surfaces the freshness timestamp alongside any market-derived recommendation — a farmer making a sell-or-store decision needs to know whether the price they are acting on is from this morning or yesterday.

**Tier 3 — Program and subsidy index.** Seasonally volatile, structurally complex. Government subsidy programs, eligibility criteria, application windows, regional variations. Updated by a dedicated ingestion pipeline that monitors official agricultural ministry sources. The agent treats this tier with explicit uncertainty — every subsidy finding includes the policy effective date and a confidence signal indicating whether the policy has been verified in the current season.

This tiered approach prevents a failure mode common in knowledge-grounded AI systems: treating all retrieved information as equally reliable. A farmer receiving advice that blends a well-established agronomic principle with a subsidy rule that may have changed last month deserves to know which is which.

### Language and Accessibility

Commons is designed for multilingual deployment from the ground up, not as an afterthought.

The intake parser operates in the farmer's language. The agent reasoning layer operates in a normalized internal representation. The response formatter localizes output back to the farmer's language. This separation means the agent's reasoning quality does not degrade with language — the same tool calls and the same reasoning logic apply regardless of whether the farmer asked in Swahili, Amharic, or Moroccan Darija.

The mobile interface is optimized for low-bandwidth conditions. Responses are streamed progressively — the most critical finding appears first, additional context loads as connectivity permits. If the connection drops mid-response, the farmer has at minimum the primary recommendation. The system caches the last 30 days of queries locally, allowing farmers to review past advice without connectivity.

### The Cooperative Layer

Individual farmers use Commons through a mobile interface. Cooperative managers — who may be supporting dozens of member farms — have access to an aggregated view.

The aggregated view does not contain individual farm data. It surfaces patterns: what questions are being asked most frequently in the current week, what pest pressures are being reported across member farms, what subsidy applications are approaching deadlines. This is a population-level signal layer, not surveillance. It allows cooperative managers to proactively surface advice before individual farmers encounter a problem, based on what the system is already seeing across the membership.

This design choice — separating individual and aggregate access levels with explicit privacy boundaries — reflects a principle that runs through the entire system: the people the system serves should not be the product.

### Offline Resilience

Full agentic reasoning requires connectivity. When connectivity is unavailable or intermittent, Commons degrades to a cached knowledge mode.

In cached mode, the agent can still query the agronomic knowledge base (cached locally), the farmer's own query history, and any market or subsidy data cached in the last 24 hours. It cannot access live market feeds or the current weather context. The response formatter surfaces this limitation explicitly — the farmer sees which parts of the response are from live data and which are from cache — and adjusts the confidence framing accordingly.

This is a deliberate design choice: transparent degradation over silent degradation. A farmer acting on advice should know whether that advice reflects conditions from this morning or conditions from two days ago.

---

## Key Tradeoffs

**Agentic loop vs. retrieval-augmented generation**

A simpler architecture would use retrieval-augmented generation: embed the farmer's query, retrieve the most relevant agronomic documents, and ask a language model to synthesize a response. This is faster and cheaper per query. It is the right architecture for a knowledge lookup tool.

Commons is not a knowledge lookup tool. It is a reasoning tool. The difference: a farmer asking whether to plant maize now needs the system to consider price, weather, soil, and subsidy information simultaneously and produce a recommendation that weighs these factors against each other. RAG retrieves documents. The agentic loop integrates evidence from multiple domains and reasons to a conclusion. For agricultural decision support the integration is the value.

**Generic model vs. fine-tuned model**

A fine-tuned agricultural model would outperform a general model on agronomic terminology and local crop knowledge. Fine-tuning also increases deployment complexity, requires ongoing maintenance as crops and practices evolve, and raises the barrier for regional adaptation.

Commons uses a general model with a rich tool layer and a structured agronomic knowledge base. The knowledge is in the tools, not the weights. This means the system can be adapted to a new region by updating the knowledge base and subsidy index without retraining — a practical advantage for an organization deploying across multiple countries with different crops, languages, and policy environments.

**Individual recommendations vs. population-level learning**

The system collects query patterns at the cooperative level for the aggregated manager view. It does not use individual farm data to improve model outputs — there is no feedback loop that trains on what individual farmers asked or how they responded to advice. This is a deliberate privacy boundary. The cost is that the system does not personalize over time based on a specific farm's history. The benefit is that farmers are not contributing training data to a system they did not consent to participate in.

**What would change in production**

The subsidy index is the highest-risk component. Government agricultural programs vary enormously in how they publish policy information — some maintain machine-readable APIs, most do not. A production deployment would require a dedicated policy operations function: people who monitor official sources, verify policy changes before they enter the index, and maintain the effective date and confidence metadata that the agent relies on. This is not a technical problem. It is an organisational one, and it is the component most likely to determine whether the system remains trustworthy at scale.

---

## Outcome

Commons is designed to give a smallholder farmer in a remote valley the same quality of agricultural reasoning that a large cooperative can afford to pay an agronomist for — not as a replacement for human expertise, but as a first-response layer that turns a vague question into a specific, evidenced recommendation with a clear next action.

The system's value is not in any individual answer. It is in consistency. Every farmer who asks about yellowing maize leaves gets the same quality of agronomic reasoning. Every farmer approaching a planting decision gets the same quality of market and weather context. The quality of support stops being a function of which cooperative you belong to, whether your extension officer is available this week, or whether you happened to grow up near someone who knows.

For the cooperatives, the aggregate view surfaces problems before they become crises — a pest pressure showing up across multiple farms in the same week is visible to a manager before individual farmers have had time to report it. Early visibility translates to earlier intervention, which in farming often means the difference between a contained problem and a lost season.

The broader claim is modest but serious: access to expert reasoning should not be a luxury good. Commons is one system in one domain making one argument for what it looks like when it is not.

---

## Technical Appendix

**Stack**
- Runtime: Node.js
- Language model: Ollama (local / offline-capable) / Claude API (cloud)
- Vector store: ChromaDB — agronomic knowledge base
- Market feed: scheduled ingestion from public agricultural price APIs
- Subsidy index: PostgreSQL + policy ingestion pipeline
- Mobile frontend: React Native (Android-first, low-bandwidth optimised)
- Cooperative dashboard: React + TypeScript
- Deployment: Docker, regional server or on-premise cooperative hardware

**Multilingual pipeline**
```
Farmer input (Swahili / Amharic / Darija / ...)
      │
      ▼ detect language, normalize to internal representation
Agent reasoning (language-agnostic tool calls)
      │
      ▼ localize response to detected language
Farmer output (Swahili / Amharic / Darija / ...)
```

**Offline cache schema**
```typescript
type CachedKnowledge = {
  tier:        'agronomy' | 'market' | 'subsidy'
  key:         string
  value:       unknown
  cachedAt:    Date
  ttlHours:    number          // 720 agronomy / 24 market / 168 subsidy
  confidence:  'live' | 'cached' | 'stale'
}
```

**Audit and traceability**
Every agent step is logged with a session identifier, tool name, input parameters (sanitized — no PII), output summary, and source reference. The log is append-only. Individual farmer data is not stored beyond the session unless the farmer explicitly saves a query to their history.
