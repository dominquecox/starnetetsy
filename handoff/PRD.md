# Hivecraft: Product Requirements Document (PRD)

> Version 1.0, 2026-12-06. Business case: [`BRD.md`](BRD.md). Technical detail:
> [`SPEC.md`](SPEC.md). Status and next steps: §9–10 here and [`HANDOFF.md`](HANDOFF.md).

---

## 1. Product in one paragraph

A local-first harness that runs a crew of AI agents for an Etsy shop. It finds a niche,
proposes a brand, makes designs and mockups in Canva, writes SEO listings, prices them,
creates drafts on Etsy, and after a human approves, publishes them. Then it watches orders and
sends a weekly report. Every action is logged with its cost, and nothing goes public or
spends money without approval.

## 2. Users

| Persona | Needs | Main screen |
|---|---|---|
| **Operator** (Dom) | Run and debug the crew, see costs, fix failures | Dashboard: crew board, ledger, run transcripts |
| **Shop owner, hands-off** (Associate #1) | Approve or reject quickly from his phone; see results | Phone approval message (text or email) with Approve / Change buttons |
| **Shop owner, learning** (future) | Guided setup in plain language, safe defaults, help button | Guided setup plus approval queue as home screen |

## 3. User journeys

**J1. First run on a shop (Phase 1).** Operator connects the Etsy shop → research runs on 5–10
niche candidates → ranked report → operator picks a niche → brand names shortlisted → operator
picks one → Canva brand kit created → 5 products designed → mockups → listings written and
priced → IP check → **approval A** → drafts created on Etsy → **approval B** → 1–3 published.

**J2. Weekly operation.** The scheduler pulls orders and stats → Shop Ops drafts buyer replies →
**approval C** before sending → Analyst writes the weekly report and proposes new listings.

**J3. Hands-off client approval.** The client gets "3 listings ready: Approve / Change" on his
phone → taps Approve → the system creates or publishes → the client gets a confirmation.
Change opens a short form ("what should be different?") that goes back to the crew.

## 4. The agent crew

| # | Agent | Output |
|---|---|---|
| 1 | Trend Scout | Niche report: keywords, price bands, competition |
| 2 | Product Strategist | Product briefs (digital vs print-on-demand) |
| 3 | Designer | Design files via Canva (PNG/PDF/SVG) |
| 4 | Mockup Artist | Up to 10 listing images and a 5–15 s listing video |
| 5 | IP Guard | Trademark and IP pass/fail with reasons |
| 6 | Listing Writer | Title ≤ 140 chars, 13 tags ≤ 20 chars, description, attributes, category |
| 7 | Pricing Analyst | Price and margin after all fees |
| 8 | Publisher | Etsy draft, images, digital file, activation |
| 9 | Shop Ops | Order digest, reply drafts |
| 10 | Analyst | Weekly report and recommendations |
| 11 | Brand Strategist | Name shortlist and Canva brand kit |
| 12 | Audio Producer | ElevenLabs voiceover and music for promo videos; audio products |
| 13 | POD Fulfillment (phase 2) | Printful/Printify products, variants, margin check |

## 5. Functional requirements

Priority: **P0** = needed for Phase 1, **P1** = Phase 2, **P2** = later.

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-1 | Model providers behind one interface; Gemini first | P0 | One call returns text and token usage; built (M0) |
| FR-2 | Cost ledger for every model, image, audio and Etsy charge | P0 | Every call writes a row; unknown prices recorded as null, never guessed; built (M0) |
| FR-3 | Agent loop with step limit and per-run budget | P0 | Stops at budget or 25 steps; status done/blocked/needs_approval/failed |
| FR-4 | Per-agent tool permissions (deny by default) | P0 | An agent calling a tool outside its list is blocked and logged |
| FR-5 | Approval queue with points A–F (SPEC §3.2) | P0 | Blocked tasks resume only after approval; declines carry a reason |
| FR-6 | Etsy sign-in (OAuth with PKCE), token refresh, encrypted token storage | P0 | Connects the Ploonu shop; refreshes before the 1-hour expiry |
| FR-7 | Etsy drafts: create, upload images, attach digital file, publish after approval B | P0 | A Canva-made digital product appears as a draft, then live after approval |
| FR-8 | Canva via MCP: generate, edit, brand kits, export | P0 | Designer exports a print-ready file into artifacts with provenance |
| FR-9 | Niche research and naming flow with trademark filter | P0 | Ranked niche report; 3–5 name shortlist with trademark and domain checks |
| FR-10 | IP Guard before approval A | P0 | Blocklist plus model review; failing items can't reach approval A |
| FR-11 | Listing rules enforced in code | P0 | 140-char title, 13 tags, 20-char tags, required fields; built (M0 schema) |
| FR-12 | Spend caps per run, day and agent | P0 | Defaults $2/run, $15/day; hard stop; approval D to exceed |
| FR-13 | Dashboard: crew board, approval queue, ledger, transcripts | P1 | All approval points usable from the UI |
| FR-14 | Phone approvals (text/email with Approve/Change) | P1 | Client approves without logging in |
| FR-15 | Orders digest and buyer reply drafts | P1 | Daily digest; replies need approval C |
| FR-16 | Weekly analyst report | P1 | Views, favorites, sales by listing, recommended actions |
| FR-17 | Per-shop app credentials and data isolation | P1 | Each shop's keys and tokens are separate; no cross-shop reads |
| FR-18 | ElevenLabs promo audio | P2 | Voiceover video exported; usage in ledger |
| FR-19 | Print-on-demand adapter (Printful or Printify) with approval F | P2 | One product synced to Etsy with production partner and verified margin |
| FR-20 | Guided setup for learning owners | P2 | A new owner reaches first draft in < 30 minutes without help |

## 6. Naming flow (product/brand name comes from research)

1. Trend Scout and Strategist rank niches.
2. Brand Strategist proposes 10–20 names from niche language.
3. Filters: Etsy shop-name rules (4–20 chars, letters and numbers, no spaces), trademark
   search, `.com` availability, social handles.
4. Shortlist of 3–5 goes to approval E; the owner picks.
5. The chosen name generates the Canva brand kit.

## 7. Non-functional requirements

| Area | Requirement |
|---|---|
| Safety | Nothing public or paid without approval; spend caps enforced in code, not prompts |
| Truthfulness | UI and reports never claim a result the logs can't prove; unknown cost shows as unknown |
| Security | Keys in OS keychain or Worker secrets, never in git or chat; tokens encrypted; per-shop isolation |
| Compliance | Etsy API terms (no scraping, OAuth for private data); AI-use disclosure per Etsy's rules; production partners listed for print-on-demand; asset provenance on every file |
| Rate limits | Respect Etsy per-app per-second and per-day limits; back off on 429 using `retry-after` |
| Testing | No live API calls in tests; recorded fixtures; typecheck, test and build proof on every PR |
| Stack | TypeScript strict; hosted parts on Cloudflare Workers + Hono + D1 (Ploonu standard) |
| Ploonu rules | No GitHub Actions; `feat/*` → `development` → release PR → `main`; Security pass before merge |

## 8. Integrations

| System | Use | Status |
|---|---|---|
| Etsy Open API v3 | Shop, listings, files, images, orders | Seller App "Ploonu" being registered by Dom |
| Etsy Dev MCP server | API docs while coding (no sign-in, no shop actions) | Connected as a claude.ai connector |
| Canva (MCP) | Designs, brand kits, mockups, export | Connector verified on Dom's Canva Pro |
| Google Gemini | Default model | Needs Dom's AI Studio key |
| ElevenLabs | Promo audio, audio products | Dom has Pro; not built yet |
| Printful / Printify | Print-on-demand (phase 2) | Not chosen |

## 9. Status (2026-12-06)

| Milestone | Scope | Status |
|---|---|---|
| Spec | SPEC v0.3, decisions D1–D8 | Done |
| **M0** | Monorepo, Gemini provider, SQLite schema, cost ledger, Etsy/POD contracts | **Built**; [hivecraft#1](https://github.com/dominquecox/hivecraft/pull/1) open into `development`, head `a1b7fcf`; typecheck 0, tests 10/10, build 0; waiting on Security pass |
| M1 | Agent loop, tool permissions, approval queue, budget caps, MCP client; move hosted parts to Workers/Hono/D1 | Not started |
| M2 | Etsy client: OAuth PKCE, limiter, taxonomy, drafts, images, files | Not started; needs Dom's Seller App |
| M3a/b/c | Research run, naming, full digital crew | Not started |
| M4 | Dashboard | Not started |
| M5 | Shop Ops, Analyst, scheduler, Audio Producer | Not started |
| M6 | Print-on-demand | Not started |
| M7 | Packaging | Not started |

## 10. Next steps, in order

1. **Dom:** submit the Etsy Seller App named **Ploonu** (callback
   `http://localhost:3003/oauth/redirect`); keep the keystring and shared secret out of chat.
2. **Dom:** get a Gemini key at aistudio.google.com; run `pnpm ping:gemini` locally (the last
   M0 check).
3. **Security (Hivecraft):** pass hivecraft#1 → merge into `development`.
4. **Build M1** (HC-002).
5. **Build M2** (HC-003), using the Etsy Dev MCP connector for exact endpoint details.
6. **Phase 1 run** on the Ploonu shop: research → name → 5 drafts → publish 1–3.
7. **Dom:** email developer@etsy.com about the done-for-you route before Phase 2 (BRD §7).
