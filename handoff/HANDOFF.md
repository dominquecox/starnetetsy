# Hivecraft: Handoff (for a new Claude session or account)

> Written 2026-12-06 by Claude Code (Ploonu CTO seat). Read this first, then `BRD.md`,
> `PRD.md` and `SPEC.md` in this folder.

## Where everything lives

| What | Where |
|---|---|
| Code | GitHub `dominquecox/hivecraft` (private). Branches: `main` (initial commit), `development`, `feat/m0-skeleton` |
| Open PR | [hivecraft#1](https://github.com/dominquecox/hivecraft/pull/1): M0 into `development`, head `a1b7fcf` |
| Business case | `docs/BRD.md` |
| Product requirements and next steps | `docs/PRD.md` |
| Technical spec (architecture, agents, Etsy API facts, data model, milestones) | `docs/SPEC.md` v0.3 |
| Ploonu operating rules | `dominquecox/localbrain`: `BRAIN/OWNER_COMMANDS.md`, `BRAIN/START.md` |
| Live board for this project | `localbrain` branch `track/hivecraft`: `tracks/hivecraft/BOARD.md` (NOW block), `LOG.md` (decisions), `STATE.md` |
| Security board | `localbrain` branch `track/security-hivecraft` |
| LANES row | [localbrain#1061](https://github.com/dominquecox/localbrain/pull/1061) (waiting on Ploonu Security, then the CoS merges) |
| Origin notes | `dominquecox/starnetetsy` (fork of the MIT StarNet project, reference only; spec drafts on PR #1 there) |

## Accounts and tools Dom has

- Etsy shop **Ploonu** (new); Etsy Seller App **Ploonu** being registered.
- Canva Pro (connector works), ElevenLabs Pro, Gemini (key not yet created).
- claude.ai connector **Etsy** → `https://mcp.api.etsycloud.com/mcp` (Etsy's Dev MCP server: API
  docs only, no sign-in, no shop actions). Add it on the new account too.

## How to resume

1. Connect GitHub and attach `dominquecox/hivecraft` and `dominquecox/localbrain`.
2. In `localbrain`, follow the "read your brain" rule (`BRAIN/OWNER_COMMANDS.md` rule 1).
3. Read `tracks/hivecraft/BOARD.md` on `track/hivecraft`. Its `NEXT` line is the next task.
4. Check hivecraft#1: if it merged, start M1 on a `feat/m1-core` branch off `development`.
5. Prove every PR locally: `pnpm install && pnpm typecheck && pnpm test && pnpm build`, with
   exit codes and the head SHA in the PR body. No GitHub Actions.

## Things a new session must know

- **Etsy app limits:** new apps are Seller Apps (own shop only, no commercial use). Clients
  can't be told to make their own key, and a key mustn't be used by unapproved parties.
  Phase 2 waits on asking developer@etsy.com (BRD §7).
- **Stack:** M0 runs locally on Node + SQLite; M1 moves hosted parts (OAuth callback, phone
  approvals) to Cloudflare Workers + Hono + D1.
- **Prices in `packages/core/src/ledger/pricing.ts`** are from memory (`verifiedOn: null`);
  verify them against Google's pricing page.
- **Secrets:** never in chat or git. `.env` is git-ignored; later, keychain or Worker secrets.
- **Reports to Dom:** one short message, each line led by the bold project name; order
  Status, Proof, Blockers, Security, Owner action; one step at a time.
