# Etsy Swarm — Product & Technical Spec (v0.1 draft)

> Codename: **Hivecraft** (placeholder; rename freely).
> Status: draft for a new private repo. Nothing here depends on the StarNet fork.
> Date: 2026-12-03

---

## 1. What we are building

A local-first multi-agent harness ("the hive") plus its first packaged swarm: an **Etsy shop
crew** that researches, designs, lists, prices, and operates an Etsy store with a human
approving anything that costs money or goes public.

Two sellable layers:

1. **The harness**: a general swarm engine (agents, roles, handoffs, tools, budgets, ledger).
2. **Swarm packs**: preconfigured crews. The Etsy pack ships first. Later packs could cover
   Shopify, KDP, print-on-demand and freelance work.

### Goals
- G1: A user connects their Etsy shop and gets publish-ready listings in under 30 minutes.
- G2: Every agent action is logged, costed and reviewable; nothing goes public without approval.
- G3: The harness is model-agnostic (Anthropic, OpenAI, OpenRouter, local models).
- G4: All code is either written by us or taken from permissively licensed (MIT or Apache-2.0)
  sources, with license notices kept (see §9).

### Non-goals (v1)
- No fully unattended publishing. A human always approves listings and any spend.
- No scraping of Etsy pages. Use the official Open API v3 only (scraping breaks Etsy's terms).
- No multi-tenant SaaS in v1. It is a single-user local app or CLI; hosted comes later.

---

## 2. Architecture

```
┌──────────────────────────── UI (web dashboard, later desktop) ─────────────────────────┐
│  Crew board · Approval queue · Listing editor · Spend ledger · Run transcripts          │
└──────────────────────────────────────┬──────────────────────────────────────────────────┘
                                       │ HTTP + SSE
┌──────────────────────────────────────▼──────────────────────────────────────────────────┐
│ Core (Node/TypeScript or Python — see §11 Q1)                                           │
│  ├─ Orchestrator      plans work, assigns to roles, enforces handoff graph              │
│  ├─ Agent loop        messages → model → tool calls → results (stateless per run)       │
│  ├─ Providers         anthropic · openai · openrouter · ollama (one interface)          │
│  ├─ Capability gate   role → tool allowlist; deny-by-default                            │
│  ├─ Tools             web search, image gen, file I/O, etsy.*, trademark check          │
│  ├─ Approval broker   queues risky actions; blocks until human approves/declines        │
│  ├─ Budget + ledger   per-run / per-day USD caps; every model + API cost recorded        │
│  ├─ Scheduler         cron for trend scans, stats pulls, order checks                   │
│  └─ Stores            SQLite (state) + filesystem (artifacts: images, files, drafts)    │
└──────────────────────────────────────┬──────────────────────────────────────────────────┘
                                       │ OAuth 2.0 (PKCE)
                               Etsy Open API v3
```

### 2.1 Core concepts
| Concept | Definition |
|---|---|
| **Agent** | A role prompt, a model choice, a tool allowlist, a budget and memory |
| **Crew** | A set of agents and a **handoff graph** (who may pass work to whom) |
| **Task** | A unit of work with inputs, owner agent, status and output artifacts |
| **Artifact** | Durable output: design file, mockup image, listing draft, report |
| **Gate** | A checkpoint requiring human approval before the next step |
| **Ledger entry** | Cost record: model tokens and USD, Etsy fees and image-gen spend |

### 2.2 Agent loop contract
- Input: system prompt (role), task brief, allowed tools, memory snippets, budget remaining.
- Loop: call model → if tool calls, check each against the capability gate → run them or
  queue them for approval → append results → repeat until done, out of budget or at the
  step limit (default 25).
- Output: final message, artifacts written, ledger entries, status (`done`, `blocked`,
  `needs_approval`, `failed`).
- Stateless between runs; all state lives in the stores.

### 2.3 Orchestration pattern
A **pipeline with a supervisor** (crewAI and LangGraph style; we write it ourselves or adapt
the MIT/Apache code):
- The supervisor turns a goal ("launch 10 listings in niche X") into tasks.
- Tasks flow along the handoff graph; each edge can carry a gate.
- Parallel fan-out is allowed where tasks are independent (e.g. 10 listings built in parallel).
- Failures retry once, then go to the human queue with the error attached.

---

## 3. The Etsy crew

| # | Agent | Job | Tools | Output |
|---|---|---|---|---|
| 1 | **Trend Scout** | Find niches with demand and room to compete | web search, `etsy.searchListings` (public), trends notes | Niche report: keywords, price bands, competitor counts |
| 2 | **Product Strategist** | Pick products for a niche (digital vs physical/POD), positioning | read reports, pricing calc | Product briefs |
| 3 | **Designer** | Create the design asset (printable, SVG, pattern, template) | image gen, vector/PDF tools, file I/O | Design files (PNG, PDF, SVG) |
| 4 | **Mockup Artist** | Produce listing photos (up to 10 images, first is the hero) | image gen/compositing | Mockup set |
| 5 | **IP Guard** | Screen titles, tags and designs for trademarks, characters and brand names | trademark lookup, blocklist, LLM review | Pass / fail + reasons |
| 6 | **Listing Writer (SEO)** | Title (≤140 chars), 13 tags (≤20 chars each), description, attributes, category | `etsy.getSellerTaxonomyNodes`, keyword data | Listing draft JSON |
| 7 | **Pricing Analyst** | Price against competitors, fees and margin targets | fee calculator | Price + margin breakdown |
| 8 | **Publisher** | Create the draft, upload images and files, activate after approval | `etsy.createDraftListing`, `uploadListingImage`, `uploadListingFile`, `updateListing` | Live listing ID |
| 9 | **Shop Ops** | Watch orders and messages, draft replies, flag issues | `etsy.getShopReceipts`, transactions | Order digest, reply drafts |
| 10 | **Analyst** | Weekly stats: views, favorites, sales by listing; recommend changes | `etsy` stats endpoints, ledger | Weekly report + tasks |

### 3.1 Handoff graph (v1)
```
Trend Scout → Product Strategist → Designer → Mockup Artist ─┐
                                                             ├→ IP Guard → [GATE A] → Publisher → [GATE B: activate]
                          Listing Writer ← Pricing Analyst ←─┘
Shop Ops ⇄ [GATE C: send reply]          Analyst → Trend Scout / Listing Writer (feedback loop)
```

### 3.2 Gates (human approval required)
| Gate | Trigger | Why |
|---|---|---|
| A | Before creating a draft on Etsy | Review design, copy and IP result |
| B | Before activating a listing | Activation charges the listing fee (USD 0.20 each, at last check) |
| C | Before sending any buyer message | Customer-facing |
| D | Any spend above the per-run cap | Budget safety |

---

## 4. Etsy integration (Open API v3)

> Verify all of this against developers.etsy.com before building; Etsy changes it.

- **App registration**: create an app at the Etsy developer portal to get a keystring
  (`x-api-key`). The app name must not contain "Etsy".
- **Auth**: OAuth 2.0 Authorization Code with **PKCE**. Access tokens are short-lived (about
  1 hour); refresh tokens last about 90 days. Store tokens in the OS keychain, never in plain
  files or the frontend.
- **Scopes needed (v1)**: `shops_r`, `shops_w`, `listings_r`, `listings_w`, `listings_d`,
  `transactions_r`, `profile_r`. Add `email_r` only if Shop Ops needs it.
- **Key endpoints**
  | Purpose | Endpoint (v3 `application/…`) |
  |---|---|
  | Who am I / shop | `GET users/me`, `GET users/{user_id}/shops` |
  | Categories | `GET seller-taxonomy/nodes`, `…/nodes/{id}/properties` |
  | Shipping profiles | `GET shops/{shop_id}/shipping-profiles` (physical items) |
  | Create draft | `POST shops/{shop_id}/listings` |
  | Images | `POST shops/{shop_id}/listings/{listing_id}/images` |
  | Digital files | `POST shops/{shop_id}/listings/{listing_id}/files` |
  | Activate/edit | `PATCH shops/{shop_id}/listings/{listing_id}` (`state: active`) |
  | Market search | `GET listings/active?keywords=…` (public listing search) |
  | Orders | `GET shops/{shop_id}/receipts`, `…/transactions` |
- **Rate limits**: plan for about 10 requests/second and 10k/day per app (check your app's
  actual limits). Build a token-bucket limiter plus retry with backoff on 429.
- **Etsy wrapper module** (`etsy/`): typed client, limiter, token refresh, and a request log
  in the ledger. Unit-test it against recorded fixtures; never hit the live API in CI.

---

## 5. Compliance & safety rules (enforced in code, not just prompts)

1. **IP Guard is mandatory** before Gate A. Block known brands, characters, celebrities,
   sports teams and franchise terms. Keep a maintained blocklist and an LLM second pass.
2. **AI disclosure**: follow Etsy's current Creativity Standards. Mark how each item was made
   and add disclosure text to descriptions when AI tools were used. Make this a template
   field that cannot be removed, not an optional one.
3. **No fake reviews, fake scarcity or misleading claims.** The Listing Writer's output
   passes a claims linter.
4. **Budget caps**: per run, per day and per agent, with hard stops. Defaults are $2/run and
   $15/day, editable.
5. **Audit log**: every tool call, approval, decline and cost, kept for at least 1 year.
6. **Secrets**: keychain only; redacted from transcripts and logs.

---

## 6. Data model (SQLite, v1)

```
agents(id, name, role, model, system_prompt, tool_allowlist JSON, budget_usd_run, created_at)
crews(id, name, pack, handoff_graph JSON)
tasks(id, crew_id, agent_id, parent_task_id, type, status, input JSON, output JSON,
      gate, created_at, updated_at)
artifacts(id, task_id, kind, path, sha256, meta JSON, created_at)
approvals(id, task_id, gate, status[pending|approved|declined], decided_by, decided_at, note)
ledger(id, task_id, agent_id, kind[model|image|etsy_fee|api], units, usd, meta JSON, at)
listings(id, etsy_listing_id, shop_id, state, title, tags JSON, price, artifacts JSON,
         ip_check JSON, created_at, published_at)
niches(id, keyword, price_band JSON, competition, demand_score, report_artifact_id, at)
etsy_tokens → OS keychain (not in DB)
```

---

## 7. UI (v1: web dashboard on localhost)

- **Crew board**: each agent's status (idle, working, blocked, waiting on approval), current
  task and spend so far.
- **Approval queue**: one card per gate, with preview (images, title, tags, price, IP result),
  Approve, Edit-then-approve and Decline with a reason.
- **Listing studio**: edit a draft before Gate A; shows the 140/13/20 character counters.
- **Ledger**: spend by day, agent and kind; budget bars.
- **Runs**: transcripts with tool calls expanded.
- Optional later: a visual "station" or map view of the crew (our own art and design).

---

## 8. MVP milestones

| M | Scope | Done when |
|---|---|---|
| M0 | Repo, license notices, CI, SQLite schema, provider interface | `npm test` green; one model call recorded in the ledger |
| M1 | Agent loop, capability gate, approval broker, budget caps | A test agent is blocked by the gate and resumes after approval |
| M2 | Etsy client: OAuth PKCE, limiter, taxonomy, draft, images, files | A draft digital listing appears in a test shop |
| M3 | Crew: Scout → Strategist → Designer → Mockup → IP Guard → Writer → Pricing → Publisher | One niche produces 5 drafts end-to-end with Gates A and B |
| M4 | Dashboard: approval queue, crew board, ledger | All gates usable from the UI |
| M5 | Shop Ops + Analyst + scheduler | Daily order digest and weekly report generated |
| M6 | Packaging: installer or desktop wrapper, onboarding | A new user goes from install to first draft in under 30 minutes |

**First niche for dogfooding:** digital downloads (printables, planners, SVGs). They need no
inventory or shipping profile, and fees and risk are lowest.

---

## 9. Code sourcing policy

**May copy or adapt directly** (keep each project's LICENSE/NOTICE in `THIRD_PARTY_NOTICES.md`):

| Source | License | Use for |
|---|---|---|
| crewAI | MIT | Role and crew patterns, task delegation |
| LangGraph | MIT | Graph-based handoffs and checkpointing |
| OpenAI Agents SDK | MIT | Handoff and guardrail primitives |
| agency-swarm | MIT | Agency or communication-flow patterns |
| MetaGPT | MIT | SOP-driven role pipelines |
| ruflo | MIT | Swarm coordination ideas and code |
| ChatDev, agno, Eigent, Google ADK, CAMEL | Apache-2.0 | Patterns and code (Apache requires keeping the NOTICE file and marking changed files) |
| nexscope-ai/eCommerce-Skills | MIT | Product-research and marketing skills |
| xjli360/sealeap-ecommerce-skills | MIT | Etsy, Shopify and marketplace skills |
| StarNet (androoAGI) | MIT | Harness ideas and code, if wanted; no StarNet name or logo |

**Rebuild from behavior only (no code copied):** AutoGPT platform (restrictive license), any
repo with no license (e.g. `28AXE/etsy-store-full-auto`), anything AGPL unless we accept
open-sourcing the whole product.

**Process:** every copied file gets a header naming its source and license. A CI check fails
if a file is marked third-party without a matching notice entry.

---

## 10. Business model options (decide later)

1. **Run shops with it**: our revenue is Etsy sales.
2. **Sell the harness plus Etsy pack** as a one-time desktop license (Gumroad or our site) or
   as a template on Etsy itself (digital product).
3. **Open core**: open-source the harness and sell the hosted version and premium packs (the
   crewAI and agency-swarm model).

---

## 11. Open questions

1. **Language**: TypeScript (closest to the StarNet stack, one language for UI and core) or
   Python (closest to the crewAI, LangGraph and agency-swarm ecosystem)? *Recommendation:
   TypeScript core; Python skill packs callable as tools.*
2. **Image generation provider**: OpenAI images, Flux via Replicate or fal, or local Stable
   Diffusion? This affects cost per listing.
3. **Physical POD in v1?** It needs a Printify or Printful integration and shipping profiles.
   *Recommendation: no; digital first.*
4. **Product name and brand.**
5. **Desktop wrapper** (Tauri or Electron) in v1, or web-only on localhost?
6. **Pricing** for selling the harness (§10).
