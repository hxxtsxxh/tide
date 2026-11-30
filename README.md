<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Tide: know what your decision rests on, and how well it holds up when the evidence or your trust in it changes" src=".github/readme/hero-light.svg" width="100%">
</picture>

**[Live showcase](https://tide-search.vercel.app)** · **[How it works](#how-it-works)** · **[Run it locally](#run-it-locally)** · **[Attribution](ATTRIBUTION.md)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/chips-dark.svg">
  <img alt="152 app tests passing; 26 trust lenses swept per verdict; 5 research modes with curated sources" src=".github/readme/chips-light.svg" width="100%">
</picture>

## Why it exists

Research-backed decisions run into two questions. **Is this still true?** Docs, data and reports change quietly, and your notes never say which conclusion a change just broke. **Does it hold up if I trust different evidence?** The same question can lean yes or no depending on whether you weight official sources, agreement or consistency over time.

Tide answers both on one board. Every answer links to the facts and pages it rests on, so a change rechecks only what it touches. You can then re-weigh the same evidence and see whether the verdict survives.

> [!NOTE]
> **The public deployment runs in showcase mode.** Live research is switched off there. The example questions open boards that were recorded from real live runs ([`public/showcase.json`](public/showcase.json)) and replayed in your browser, so a visitor's clicks make no Telem, Tavily or model calls. To run live research, use your own keys locally (see [Run it locally](#run-it-locally)).

<p align="center">
  <img src=".github/readme/demo.webp" alt="Showcase walkthrough: open the recorded yield-curve board, view its dependency map, then the Perspectives verdict and the Evidence tab" width="100%">
</p>

<sub>Recorded with Playwright on the public showcase: the "Yield curve → recession" example, then the dependency map, Perspectives and Evidence.</sub>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/architecture-dark.svg">
  <img alt="Tide pipeline: a question goes to Telem discovery and Tavily Extract, Claude proposes facts and answers, only literally quoted facts survive, and the source-fact-answer graph drives selective recompute and the Perspectives lens" src=".github/readme/architecture-light.svg" width="100%">
</picture>

- **Quote-verified facts.** The model proposes facts with a quote and a stance. A fact survives only if its quote occurs literally in the fetched page text, and excerpts are stored as literal windows around those quotes ([`src/lib/server/research.ts`](src/lib/server/research.ts)).
- **Selective recompute over a DAG.** Sources, facts and answers form a dependency graph ([`src/lib/search/dag.ts`](src/lib/search/dag.ts)). An edit to the requirements seeds only the answers that use it. A refresh compares content hashes and seeds only the answers whose facts changed. `affectedClosure` and `topoOrder` then recompute just that branch, and everything else is reused.
- **Failure is shown, never hidden.** If a page can't be read or re-extracted, its facts become **unknown** and its hash is not advanced, so the next refresh retries. A failed read never leaves an answer looking fresh.
- **Perspectives.** Evidence is re-ranked by Authority (host tier), Agreement (one vote per origin) and Time. The tool then gives a verdict: leans yes, leans no, contested, or insufficient. It also sweeps the 26 non-zero lenses on a {0, 50, 100}³ grid and names the single weight that would flip the verdict ([`src/lib/perspective/index.ts`](src/lib/perspective/index.ts)).
- **Guarded and local.** Server-signed snapshots, per-mode source allowlists, and SSRF and redirect guards protect the server. Boards live in the browser's IndexedDB with immutable revisions and JSON export ([`src/lib/client/storage.ts`](src/lib/client/storage.ts)).

<p align="center">
  <img src=".github/readme/perspectives.png" alt="Perspectives tab on the recorded yield-curve board: Authority and Agreement sliders, a Leans no verdict with 67% of weighted evidence opposing, holding under 20 of 26 lenses" width="100%">
</p>

### Modes

| Mode | Curated sources (examples) |
|---|---|
| General | the curated sources below, except developer docs |
| Finance & Economics | Federal Reserve, NY Fed, FRED, BLS, BEA, NBER, IMF, World Bank, OECD, BIS |
| Health & Science | WHO, CDC, NIH, PubMed, PMC, Nature, arXiv, Our World in Data |
| Work & Society | Pew, Gallup, Brookings, Stanford, NBER, BLS, OECD |
| Technical | MDN, Node.js, Next.js, React, Postgres, Redis and other developer docs |

Modes are plain data in [`src/lib/modes.ts`](src/lib/modes.ts). Boards are deliberately small: up to 5 sources, 10 facts and 6 answers ([`src/lib/contracts/board.ts`](src/lib/contracts/board.ts)).

## Run it locally

Requires Node 22.18 or newer.

```bash
git clone https://github.com/hxxtsxxh/tide.git && cd tide
npm ci
npm run dev        # http://localhost:3000
npm run check      # tsc --noEmit
npm test           # 152 app tests
npm run test:mcp   # 23 agent-kit tests
npm run build
```

Showcase mode is a constant (`SHOWCASE_MODE`) in [`src/lib/demo-policy.ts`](src/lib/demo-policy.ts). To run live research, set it to `false` and put these in `.env.local`:

| Variable | Purpose |
|---|---|
| `TELEM_API_KEY` | Telem discovery and page qualification |
| `TAVILY_API_KEY` | Tavily Extract page text |
| `APP_MODEL_PROVIDER`, `APP_MODEL`, `ANTHROPIC_API_KEY` | extraction model (`OPENAI_API_KEY` if the provider is `openai`) |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | shared, atomic usage quotas |
| `RIPPLE_STATE_SECRET` | signs board snapshots (32+ characters) |
| `RIPPLE_PUBLIC_BETA` | `true` to enable the public beta |
| `RIPPLE_SOURCE_HOSTS`, `TIDE_GENERAL_HOSTS`, `RIPPLE_*_RUNS_PER_*` | optional overrides for sources and quotas |

The `RIPPLE_` prefix is kept for compatibility with the original engine's contracts.

## Stack

| Layer | What |
|---|---|
| App | Next.js 16, React 19, TypeScript (strict), Zod contracts |
| Evidence | Telem (discovery), Tavily Extract (page text), Claude (structured extraction) |
| Safety | signed snapshots, source allowlists, SSRF guards, Upstash Redis quotas |
| Storage | IndexedDB with immutable revisions, JSON archives |
| Agents | local stdio MCP kit with 9 tools and 2 skills ([`packages/ripple-mcp`](packages/ripple-mcp)) |

## Built at SearchHack: team and credits

Tide was built in one day for the **SearchHack** hackathon by **Heet Shah** and **[Cedar (ShidaDuan)](https://github.com/ShidaDuan)**.

The event build covers the application integration, the dependency and selective-recompute engine, the browser workflow, persistence and the UI. Some material was supplied by the organizers' preparation package and is **not claimed as event work**. [ATTRIBUTION.md](ATTRIBUTION.md) gives the full account:

- The specification, API and security contracts, fixtures and independent evaluators came from the preparation package.
- The MCP agent kit in [`packages/ripple-mcp`](packages/ripple-mcp) was copied from a provided MIT-licensed reference, then integrated, packaged and tested.
- The shared quota and security primitives in [`src/lib/server/guards-core.mjs`](src/lib/server/guards-core.mjs), including the Redis quota, keep the prepared reference.
- The Tavily Extract adapter in [`src/lib/search/`](src/lib/search/) was adapted from a prepared reference.
- The `RippleGrid` and `BlurText` effects in [`src/components/bits`](src/components/bits) come from React Bits.

Retrieved text belongs to its publishers. A verified quote proves that a page said something, not that it is true. Stance and dependencies are proposed by the model and shown for review.
