# Hivecraft: Business Requirements Document (BRD)

> Working name **Hivecraft**; the real product name comes out of niche research (PRD §6).
> Owner: Ploonu LLC (Dom). Version 1.0, 2026-12-06.
> Companion docs: [`PRD.md`](PRD.md) (what we build), [`SPEC.md`](SPEC.md) (technical spec),
> [`HANDOFF.md`](HANDOFF.md) (how to pick up the work).

---

## 1. Summary

Hivecraft is a crew of AI agents that researches, designs, lists, prices and runs an Etsy shop.
A human approves anything that goes public or costs money. Ploonu uses it first on its own
Etsy shop (**Ploonu**), then sells it as a done-for-you service to business associates who
want their own shop without doing the work.

## 2. Problem

- People want an online store income stream, but running an Etsy shop is constant work:
  niche research, design, mockups, SEO titles and tags, pricing, customer messages and reports.
- Dom's business associates are strong salespeople with degrees but only entry-level AI
  skills. They want results and are willing to pay, but they want to be hands-off.
- Existing open-source "agent swarm" tools are developer frameworks, not a product a
  non-technical owner can run.

## 3. Goals

| # | Goal | Measure |
|---|---|---|
| B1 | Prove the system on Ploonu's own shop at near-zero cost | Full pipeline run; 5 drafts; 1–3 live listings; total test spend ≤ $1 plus existing subscriptions |
| B2 | Land the first client (ex-Army associate) as a done-for-you shop | His shop live with listings; approvals by phone; testimonial and case study |
| B3 | Package a repeatable offer | Written package, price list, onboarding checklist, agreement template |
| B4 | Keep cost and risk low | Spend caps enforced in code; nothing public without approval; no Etsy or IP policy strikes |

**Non-goals (now):** fully unattended publishing; scraping Etsy; a public self-serve SaaS;
physical inventory.

## 4. Stakeholders and roles

| Who | Role |
|---|---|
| Dom (Ploonu LLC) | Owner, engineer and operator. Builds and runs the system, holds accounts and keys |
| Claude (Ploonu CTO seat) | Builds the software, keeps the spec and brain board current |
| Associate #1 (ex-Army, real estate sales) | First client: done-for-you and hands-off. His only job is approving on his phone |
| Associates #2–3 (sports marketing; finance MBA running a machinery company) | Future clients or referral partners. Not involved yet |

Associates are **not** Ploonu employees. Ploonu gives and gets business with them.

## 5. Phases

| Phase | What | Who | Exit criteria |
|---|---|---|---|
| **1. Prove it** | Run research → name → Canva designs → 5 drafts → publish 1–3 on the **Ploonu** shop | Dom and Claude only | Pipeline works end to end; costs known |
| **2. First client** | Associate #1's shop, done-for-you, approvals by phone | Dom operates; associate approves | Shop live, client happy, case study written |
| **3. Repeat** | Offer the package to people already asking Dom | Dom plus partners | 3+ paying shops |
| **4. Scale (optional)** | Sell Hivecraft itself to many sellers | Needs Etsy Commercial Access (§7) | Decided later |

## 6. Commercial model

### 6.1 Client terms (decided by Dom, 2026-12-06)
- **Setup:** on the house for the first client. If he insists on paying, accept about **$500
  one-time** (up to $1,000) as a "founding client setup".
- **Running costs:** the client pays these directly, in **accounts in his own name**: Etsy
  fees, AI usage (Gemini/Claude API, about $10–50 a month), Canva Pro (about $15 a month,
  check current price), ElevenLabs optional, print-on-demand base costs later. Expect about
  **$30–100 a month** before print-on-demand.
- **Free period:** about **90 days**, then a founding monthly rate of **$150–250 a month** for
  running and maintaining the system.
- **Ownership:** the client owns his shop, brand, designs, listings and customers. Ploonu
  owns the software; the client gets to use it. If he leaves, he keeps everything he made.
- **Paperwork:** a short written agreement even though it's free: scope, length, ownership,
  who pays which costs, what happens after the free period, testimonial and case-study
  permission. Per Ploonu rule 10, pricing goes to Finance, then Security.

### 6.2 Packages for later clients (rough market ranges, not quotes)
| Package | Setup | Monthly | Includes |
|---|---|---|---|
| Starter | $500–1,000 | $150–300 | Shop connected, brand kit, 10–20 listings, weekly report |
| Growth | $1,500–2,500 | $400–800 | Plus new listings each month, SEO updates, order/message drafts |
| Full operator | $3,000+ | $1,000+ or % of sales | Plus print-on-demand and promo videos |

### 6.3 Other revenue options
1. Revenue from Ploonu's own shop sales.
2. Done-with-you coaching for associates who want to learn to run it.
3. Later: sell the software or a hosted version (needs Etsy Commercial Access).

## 7. Etsy platform constraints (verified 2026-12-06 from Etsy's developer guides)

| Constraint | Business impact |
|---|---|
| New developer apps are **Seller Apps**: own shop only, **commercial use not permitted**, approved in minutes | Fine for Phase 1 on the Ploonu shop |
| **Commercial Access** (other sellers' shops, commercial use) can only be requested from an **existing, approved Personal App**; new Personal Apps can't be created | Ploonu's app **cannot** connect to a client's shop. Selling to many sellers needs an old Personal App |
| The app form says it is against Etsy's API terms to **instruct users to generate their own API key**, and keys must not be **used by unapproved parties** | Having a client register a key at Ploonu's instruction, or Dom registering one on a client's account and using it, is **not allowed** as written |
| Commercial review requires the disclaimer: "The term 'Etsy' is a trademark of Etsy, Inc. This application uses the Etsy API but is not endorsed or certified by Etsy, Inc." and no "Etsy" in the app name | Needed only if we pursue Commercial Access |

**Phase 2 route (open decision, BRD §10 D1):** before taking money for a client's shop, email
**developer@etsy.com** describing the done-for-you service and ask which route is allowed.
Also check whether any old Etsy account of Dom's has an approved Personal App, which is the only
route to Commercial Access.

## 8. Costs to Ploonu

| Item | Cost |
|---|---|
| Canva Pro, ElevenLabs Pro | Already paid by Dom |
| Gemini | Free tier for testing (note: free-tier prompts may be used by Google for training; don't put client data through it) |
| Etsy | Drafts free; publishing charges a listing fee (amount unverified, last known about $0.20) |
| Hosting (later) | Cloudflare Workers/D1, within the existing Ploonu stack |

## 9. Risks

| Risk | Mitigation |
|---|---|
| Etsy terms block client shops (§7) | Ask Etsy first; don't charge until the route is confirmed |
| Trademark or IP strike on a listing | IP Guard agent plus a human approval point before anything goes public |
| Canva content-license misuse (reselling stock elements) | Sellable art must be original or AI-generated; Canva for layout and mockups; record provenance |
| AI cost runaway | Per-run, per-day and per-agent caps in code |
| Client expects "free forever" | Written 90-day term and monthly rate up front |
| Associates' interest is hard to gauge | Staged path; invest teaching time only in whoever does the reps |

## 10. Open decisions (Dom only)

| # | Decision |
|---|---|
| D1 | Phase 2 route for client shops after asking developer@etsy.com |
| D2 | Final product/brand name (comes from research) |
| D3 | Printful vs Printify (Phase 2+, from real quotes) |
| D4 | Final client agreement wording and prices (Finance, then Security) |
| D5 | Whether to pursue selling the software itself (needs Commercial Access) |

## 11. Decisions already made

| Date | Decision |
|---|---|
| 2026-12-04 | TypeScript; Canva via MCP for design; Gemini default model; ElevenLabs for audio; digital first, plan for print-on-demand; name from research |
| 2026-12-04 | Dom has Canva Pro and ElevenLabs Pro; print-on-demand later via Printful or Printify |
| 2026-12-04 | Code sourcing: copy only MIT/Apache code with notices; rebuild anything else from behavior |
| 2026-12-06 | Phase 1 runs on Ploonu's own shop first; associates not involved until it works |
| 2026-12-06 | First client is the ex-Army associate, done-for-you; terms in §6.1 |
| 2026-12-06 | Etsy shop **Ploonu** registered; Etsy developer app named **Ploonu** (Seller App) |
