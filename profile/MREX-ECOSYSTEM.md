# MR EX — Open-Source Ecosystem

Real, working repositories for the **MR EX** self-hosted AI platform, extracted
from the core project [`exclusivemoviess-ai-core`](./exclusivemoviess-ai-core).
Every repo here contains genuine, runnable code or data taken directly from the
platform — **no scaffolding, no placeholder mirrors.** Each repo exists only
where MR EX actually has the capability behind it.

## Repositories

| Repo | What it is | Category | Verified |
|---|---|---|---|
| [`mrex-code`](./mrex-code) | **Flagship** — TypeScript CLI + client (ask/review/test/health), strict TS, 12 tests, CI | CLI | ✅ tsc clean, tests pass, live `ask` works |
| [`mrex-sdk-python`](./mrex-sdk-python) | Python SDK — client for chat, math, image, TTS, health | SDK | ✅ runs |
| [`mrex-cookbooks`](./mrex-cookbooks) | 12 Python + 5 shell runnable examples (SDK-based) | Examples | ✅ tested |
| [`mrex-sdk-typescript`](./mrex-sdk-typescript) | TypeScript SDK — chat(+stream)/math/image/tts/wikipedia/health, typed errors | SDK | ✅ tsc + 18 tests + live |
| [`mrex-cli`](./mrex-cli) | `mrex` terminal CLI — 40+ commands (chat/math/tts/image/vision/ops) | CLI | ✅ `--help` runs |
| [`mrex-skills`](./mrex-skills) | Capabilities catalog — 12 real skills as JSON + list tool | Data | ✅ list script runs |
| [`mrex-plugins`](./mrex-plugins) | MCP connector plugins — Figma / GitHub / Slack (real API calls) | Data | ✅ JSON valid |
| [`mrex-deploy`](./mrex-deploy) | Docker / K8s / Helm / monitoring / scripts | Infra | ✅ YAML valid, scripts pass (⚠ untested on cluster) |
| [`mrex-docs`](./mrex-docs) | Architecture (Mermaid), OpenAPI 3.0, guides | Docs | ✅ OpenAPI valid |
| [`mrex-templates`](./mrex-templates) | Next.js 14 starter (streaming chat, RTL, dark) | Template | ✅ `next build` passes |

All are MIT-licensed, © EXCLUSIVE MOVIES LTD, homed under
`github.com/ExclusiveMoviesOfficial`.

## How they fit together

```
exclusivemoviess-ai-core   ← the platform (Next.js + Python model services)
        │
        ├── mrex-sdk-python ─────► used by ──► mrex-cookbooks
        ├── mrex-sdk-typescript ─► used by ──► mrex-code
        ├── mrex-cli         ──── talks to the same services (env-driven URLs)
        ├── mrex-skills      ──── documents what the platform can do
        └── mrex-plugins     ──── the MCP connectors the platform ships
```

- **SDKs + CLI + cookbooks** all reach the same MR EX services via env-driven
  URLs (`LOCAL_LLM_URL`, `UNICORN_ENGINE_URL`, `HABIBI_TTS_URL`, …) — local dev
  ports by default, internal DNS in production.
- **skills** and **plugins** are extracted straight from the app's real
  `lib/skillsCatalog.ts` and `server/mcp/connectors.ts`.

## Scope

This ecosystem contains **only what genuinely exists and runs** in the MR EX
platform. Repositories are created where there is real, extractable code or data
behind them — never as empty name-matched placeholders. Anything the platform
doesn't actually implement is deliberately not represented here.
