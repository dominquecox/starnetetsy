# Etsy Swarm — Product & Technical Spec (v0.2 draft)

> Codename: **Hivecraft** (placeholder). The real name comes out of the research phase (§3.3).
> Status: draft for a new private repo. Nothing here depends on the StarNet fork.
> Date: 2026-12-04 (v0.3)

### Decisions log
| # | Decision | Date |
|---|---|---|
| D1 | **TypeScript** for core, UI and Etsy client | 2026-12-04 |
| D2 | **Canva** (via its MCP server) is the primary design and mockup engine | 2026-12-04 |
| D3 | **Google Gemini** is a first-class model provider (default for bulk agent work); provider layer stays model-agnostic | 2026-12-04 |
| D4 | **ElevenLabs** is in scope for audio: marketing videos and audio digital products (§4.4) | 2026-12-04 |
| D5 | **Trial with digital products; architect for print-on-demand (POD)** from day one | 2026-12-04 |
| D6 | **Product/brand name is chosen from research output**, behind a trademark gate | 2026-12-04 |
| D7 | Owner has **Canva Pro** (connector verified: brand kits and brand templates readable) and **ElevenLabs Pro** | 2026-12-04 |
| D8 | POD provider shortlist: **Printful or Printify**, decided in M6 | 2026-12-04 |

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
│ Core (Node 22 + TypeScript, strict mode)                                                │
│  ├─ Orchestrator      plans work, assigns to roles, enforces handoff graph              │
│  ├─ Agent loop        messages → model → tool calls → results (stateless per run)       │
│  ├─ Providers         gemini · anthropic · openai · openrouter · ollama (one interface) │
│  ├─ MCP client        Canva MCP (designs/mockups) + any other MCP connector             │
│  ├─ Capability gate   role → tool allowlist; deny-by-default                            │
│  ├─ Tools             web search, canva.*, elevenlabs.*, file I/O, etsy.*, pod.*, TM    │
│  ├─ Approval broker   queues risky actions; blocks until human approves/declines        │
│  ├─ Budget + ledger   per-run / per-day USD caps; every model + API cost recorded        │
│  ├─ Scheduler         cron for trend scans, stats pulls, order checks                   │
│  └─ Stores            SQLite (state) + filesystem (artifacts: images, files, drafts)    │
└──────────────────────────────────────┬──────────────────────────────────────────────────┘
                    ┌──────────────────┼──────────────────┬───────────────────┐
                    ▼                  ▼                  ▼                   ▼
             Etsy Open API v3    Canva (MCP, OAuth)   ElevenLabs API   POD API (Printify /
             (OAuth 2.0 PKCE)                                           Printful) — phase 2
```

### 2.0 Stack (D1)
| Layer | Choice |
|---|---|
| Runtime | Node 22 LTS, TypeScript (strict), ESM |
| Monorepo | pnpm workspaces: `packages/core`, `packages/etsy`, `packages/pod`, `packages/ui`, `packs/etsy-crew` |
| HTTP/SSE | Fastify |
| DB | SQLite via `better-sqlite3` + Drizzle ORM (migrations checked in) |
| Validation | Zod for every tool input/output and every external API response |
| MCP | `@modelcontextprotocol/sdk` (client) |
| UI | React + Vite dashboard served by the core on localhost |
| Tests | Vitest; recorded HTTP fixtures for Etsy, Canva, ElevenLabs and POD (no live calls in CI) |
| Secrets | OS keychain via `keytar` (or equivalent) |
| Desktop (later) | Tauri wrapper around the same core |

### 2.0.1 Who runs the agents (D3)
- **Model providers are pluggable**; each agent picks its model in its config.
- **Default routing (cost-aware):** Gemini Flash-class models for bulk work (Trend Scout,
  Listing Writer drafts, Shop Ops triage). A stronger model (Gemini Pro-class or Claude) for
  Strategist, IP Guard second pass and final copy review.
- **Google can also host it later:** the core is a stateless Node service plus SQLite, so it
  can move to Cloud Run plus Cloud SQL/Firestore when we go hosted. Google ADK is optional
  inspiration (Apache-2.0); we keep our own orchestrator so we are not locked to one vendor.
- Gemini's image models are a fallback image source if Canva is unavailable.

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
| 3 | **Designer** | Create the design asset (printable, SVG, pattern, template, POD print file) | `canva.generate-image`, `canva.create-design`, `canva.edit-design`, `canva.export-design`, Gemini image fallback | Design files (PNG, PDF, SVG; POD print-ready PNG at the provider's DPI/size) |
| 4 | **Mockup Artist** | Produce listing photos (up to 10 images, first is the hero) and the listing video | Canva brand templates + autofill, `canva.export-design`; POD provider mockup API (phase 2) | Mockup set, 5–15 s listing video |
| 5 | **IP Guard** | Screen titles, tags and designs for trademarks, characters and brand names | trademark lookup, blocklist, LLM review | Pass / fail + reasons |
| 6 | **Listing Writer (SEO)** | Title (≤140 chars), 13 tags (≤20 chars each), description, attributes, category | `etsy.getSellerTaxonomyNodes`, keyword data | Listing draft JSON |
| 7 | **Pricing Analyst** | Price against competitors, fees and margin targets | fee calculator | Price + margin breakdown |
| 8 | **Publisher** | Create the draft, upload images and files, activate after approval | `etsy.createDraftListing`, `uploadListingImage`, `uploadListingFile`, `updateListing` | Live listing ID |
| 9 | **Shop Ops** | Watch orders and messages, draft replies, flag issues | `etsy.getShopReceipts`, transactions | Order digest, reply drafts |
| 10 | **Analyst** | Weekly stats: views, favorites, sales by listing; recommend changes | `etsy` stats endpoints, ledger | Weekly report + tasks |
| 11 | **Brand Strategist** | Turn research into shop name, tagline, voice and Canva brand kit (§3.3) | research artifacts, USPTO/TM search, Canva brand kits, domain check | Name shortlist + brand kit |
| 12 | **Audio Producer** | Voiceover and music for social promo videos; audio digital products | `elevenlabs.tts`, `elevenlabs.music`/`sfx`, Canva video | Audio files, promo videos |
| 13 | **POD Fulfillment** *(phase 2)* | Map designs to blank products, set variants and print areas, check margin after base cost and shipping | `pod.catalog`, `pod.createProduct`, `pod.publishToEtsy`, `pod.orders` | POD product IDs, variant/price matrix |

### 3.1 Handoff graph (v1)
```
Trend Scout → Product Strategist → Designer → Mockup Artist ─┐
                                                             ├→ IP Guard → [GATE A] → Publisher → [GATE B: activate]
                          Listing Writer ← Pricing Analyst ←─┘
Shop Ops ⇄ [GATE C: send reply]          Analyst → Trend Scout / Listing Writer (feedback loop)
```

### 3.1.1 Product-type abstraction (D5)
Every product carries a `fulfillment` type so the pipeline stays the same and only the tail
changes:
| `fulfillment` | Tail of pipeline | Status |
|---|---|---|
| `digital` | Designer → files uploaded with `uploadListingFile` → Publisher | **v1 trial** |
| `pod` | Designer → POD Fulfillment (provider creates the product and syncs it to Etsy, or we create the Etsy listing and link the provider) → Publisher | Phase 2; schema, interfaces and gates built in v1 |
| `physical_manual` | Reserved | Not planned |

The POD provider sits behind one interface (`PodProvider`), so Printify, Printful or Gelato can
be swapped. Pick the provider in phase 2 after comparing base costs on the niches research
picks.

### 3.2 Gates (human approval required)
| Gate | Trigger | Why |
|---|---|---|
| A | Before creating a draft on Etsy | Review design, copy and IP result |
| B | Before activating a listing | Activation charges the listing fee (USD 0.20 each, at last check) |
| C | Before sending any buyer message | Customer-facing |
| D | Any spend above the per-run cap | Budget safety |
| E | Choosing the shop/product name | Brand is hard to change; trademark risk |
| F | *(POD)* Before creating a product at the POD provider | Base costs and variant pricing are real money per order |

### 3.3 Naming from research (D6)
1. Trend Scout and Strategist finish the first niche reports (M3a).
2. Brand Strategist proposes 10–20 names from the niche language, keywords and positioning.
3. Automatic filters: Etsy shop-name rules (4–20 characters, letters and numbers only, no
   spaces), shop-name availability (checked by hand, since the API does not offer it),
   USPTO trademark search on each candidate, `.com` domain availability, social handle check.
4. Shortlist of 3–5 with reasoning goes to **Gate E**; you pick.
5. The chosen name generates the Canva brand kit (logo, colors, fonts) used by every later
   design.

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

### 4.2 Canva (D2)
- **How:** the core's MCP client connects to Canva's hosted MCP server with your Canva
  account (OAuth). Tools used: `generate-image`, `create-design`, `edit-design`,
  `create-design-from-brand-template`, `autofill-design`, `list-brand-kits`, `export-design`,
  `upload-asset-from-url`, `create-video`.
- **Plan check (D7):** owner is on Canva Pro. Verified 2026-12-04 through the Canva connector:
  brand kits can be listed and brand templates found. Each new shop gets its own brand kit
  (Gate E). Still to verify in M1: whether `autofill-design` works on Pro (in the public API
  it has been Enterprise-only). If it doesn't, the Mockup Artist uses `create-design` plus
  `edit-design` on a duplicated template instead of autofill.
- **Fallback:** the Canva Connect REST API (needs its own app registration), or Gemini image
  generation plus our own compositing for mockups.
- **License guard (important):** Canva's content license does not allow reselling Canva
  stock elements or templates as-is, or in some cases on merch. The Designer must build
  sellable files from our own or AI-generated original art, use Canva mainly for layout and
  mockups, and record which elements were used in the artifact metadata. Check Canva's
  current license terms before the first sale.

### 4.3 Google Gemini (D3)
- Gemini API (AI Studio key to start; Vertex AI later for hosted). Key in the keychain.
- Use: default text model for bulk agents, structured output (JSON mode) for listings, image
  fallback.
- Add Gemini cost per token to the ledger price table.

### 4.4 ElevenLabs (D4)
- **What it's good for here:** voiceovers and music for **social promo videos** (TikTok,
  Pinterest, Reels) built in Canva; **audio digital products** (guided meditations,
  affirmations, kids' stories, sleep sounds) sold as downloads; optional voice for the
  dashboard.
- **What it doesn't do:** Etsy plays listing videos **without sound** (at last check), so
  audio adds nothing to the listing video itself.
- **License (D7):** owner is on ElevenLabs Pro, a paid tier that includes commercial use of
  generated audio. Record the plan tier and voice ID in each sold audio product's provenance.
  Use only stock or owned voices; never clone a real person's voice without written consent.
- **Budget:** Pro has a monthly character/credit allowance. The ledger tracks usage, and the
  Audio Producer stops at 80% of the month's allowance unless approved (Gate D).
- API key in the keychain; character usage goes to the ledger.

### 4.5 POD provider (phase 2, D5)
- `PodProvider` interface: `listBlanks()`, `getPrintSpec(blankId)`, `createProduct()`,
  `generateMockups()`, `publishToEtsy()`, `getOrders()`, `getCosts()`.
- **Shortlist (D8): Printful or Printify.** Both have REST APIs, mockup generation and Etsy
  integration. Rough trade-off to confirm with real quotes in M6:
  | | Printful | Printify |
  |---|---|---|
  | Model | Own print facilities | Marketplace of print partners |
  | Base cost | Usually higher | Usually lower; varies by partner |
  | Quality/consistency | More consistent | Varies by partner |
  | Branding extras | Custom labels, pack-ins | Fewer |
  The M6 comparison runs the chosen niche's top 5 products through both providers' cost APIs
  and picks on margin after shipping, plus sample-order quality.
- Margin rule: Pricing Analyst must clear a target margin **after** base cost, shipping, Etsy
  transaction and processing fees, and the listing fee; otherwise the product is dropped.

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
7. **POD production partners**: Etsy requires sellers to list production partners for items
   made by someone else. The Publisher attaches the POD provider as a production partner on
   every `pod` listing.
8. **Asset provenance**: every artifact records its source (own art, AI model and version,
   Canva element IDs, ElevenLabs plan) so any sold item can be traced and its license checked.

---

## 6. Data model (SQLite, v1)

```
agents(id, name, role, model, system_prompt, tool_allowlist JSON, budget_usd_run, created_at)
crews(id, name, pack, handoff_graph JSON)
tasks(id, crew_id, agent_id, parent_task_id, type, status, input JSON, output JSON,
      gate, created_at, updated_at)
artifacts(id, task_id, kind, path, sha256, provenance JSON, meta JSON, created_at)
approvals(id, task_id, gate, status[pending|approved|declined], decided_by, decided_at, note)
ledger(id, task_id, agent_id, kind[model|image|etsy_fee|api], units, usd, meta JSON, at)
listings(id, etsy_listing_id, shop_id, state, title, tags JSON, price, artifacts JSON,
         ip_check JSON, fulfillment[digital|pod], created_at, published_at)
pod_products(id, listing_id, provider, provider_product_id, blank_id, variants JSON,
             base_cost JSON, print_files JSON, production_partner_id, synced_at)
brand(id, name, status[candidate|shortlisted|chosen|rejected], tm_check JSON,
      domain_check JSON, canva_brand_kit_id, rationale, created_at)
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
| M0 | pnpm monorepo, TS strict, license notices, CI, SQLite schema, Gemini + one other provider | `pnpm test` green; one Gemini call recorded in the ledger |
| M1 | Agent loop, capability gate, approval broker, budget caps, MCP client | A test agent is blocked by the gate and resumes after approval; Canva MCP lists brand kits |
| M2 | Etsy client (OAuth PKCE, limiter, taxonomy, draft, images, files) + Canva design/export tools | A Canva-made digital product appears as a draft in a test shop |
| M3a | **Research run**: Trend Scout + Strategist on 5–10 niche candidates | Niche reports ranked; top 1–2 niches chosen |
| M3b | **Naming**: Brand Strategist + Gate E | Shop name chosen; Canva brand kit created |
| M3c | Full digital crew: Designer → Mockup → IP Guard → Writer → Pricing → Publisher | One niche produces 5 drafts end-to-end through Gates A and B |
| M4 | Dashboard: approval queue, crew board, ledger, brand page | All gates usable from the UI |
| M5 | Shop Ops + Analyst + scheduler; Audio Producer for promo videos | Daily order digest, weekly report, one promo video with voiceover |
| M6 | **POD phase 2**: provider comparison, `PodProvider` adapter, POD Fulfillment agent, Gate F | One POD product synced to Etsy with production partner set and margin verified |
| M7 | Packaging: Tauri desktop wrapper, onboarding | A new user goes from install to first draft in under 30 minutes |

**Trial:** digital downloads first (printables, planners, SVGs, audio products). They need no
inventory or shipping profile, and fees and risk are lowest. POD interfaces, schema and gates
exist from M0 so phase 2 adds an adapter, not a redesign.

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
| Google ADK (adk-python / adk-go) | Apache-2.0 | Agent and evaluation patterns (ideas; we stay on our own TS orchestrator) |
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

Resolved: language (D1), design engine (D2), model provider (D3), audio (D4), digital vs POD
(D5), naming process (D6).

Resolved since v0.2: Canva and ElevenLabs plans (D7), POD shortlist (D8).

Still open:
1. **Canva autofill on Pro**: verify in M1; a fallback is defined in §4.2.
2. **Printful vs Printify**: decided in M6 from real cost quotes and sample orders.
3. **Desktop wrapper** in M7, or stay web-on-localhost.
4. **Selling the harness itself** (§10): pricing and channel.
5. **New repo name**: a working name until research picks the brand.
