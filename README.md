<div align="center">

# 🔍 TrendSqueeze

**Self-hosted AI pipeline that turns community noise into business opportunity cards**

[![Go](https://img.shields.io/badge/Go-1.24+-00ADD8?style=for-the-badge&logo=go&logoColor=white)](https://golang.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://pages.cloudflare.com)
[![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi_4-8GB-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com)

</div>

---

## The problem

Every day, thousands of people complain about the same problems, ask the same questions, and share the same frustrations across Hacker News, Reddit, and the broader web. Hidden inside that noise are real business opportunities — validated by search demand, reinforced across multiple communities, emerging fast enough to still be early.

The problem is you'd need to read everything, all the time, to find them. Nobody does that.

---

## Built with love from Vietnam 🇻🇳

We are Vietnamese developers. We built this first for the global English-speaking internet — because that's where the signal is densest and the validation data (Google Trends) is richest.

But the real goal is closer to home.

Phase 2 brings TrendSqueeze to Vietnamese communities: VnExpress, Dân Trí, Cafebiz, Vietnamese tech forums, and local social signals. The same pipeline, tuned for Vietnamese language and context — so entrepreneurs, indie hackers, and content creators in Vietnam can spot opportunities in their own market, in their own language, before anyone else does.

**Phase 1** — Global English sources (Hacker News, Reddit, Google News) ← *we are here*  
**Phase 2** — Vietnamese sources + bilingual opportunity cards

---

## What TrendSqueeze does

TrendSqueeze runs on a Raspberry Pi in the background, 24/7. It scrapes Hacker News, Reddit, and Google News continuously, strips the noise, and runs every candidate keyword through the Google Trends Breakout API — only topics with >100% search growth in the last 7 days survive. The ones that pass get scored by a composite algorithm that weighs trend slope, frequency velocity, cross-source overlap, novelty, and recency. The top opportunities get sent to Gemini Flash, which returns a structured card:

```json
{
  "core_problem":     "Developers can't reliably structure LLM outputs for production use",
  "target_audience":  "Backend engineers building AI-powered features",
  "business_insight": "The gap between 'it works in the demo' and 'it works in prod' is a real pain point",
  "saas_ideas":       ["Schema validation layer for LLM APIs", "Output contract testing tool"],
  "content_angles":   ["Why JSON mode isn't enough", "The hidden cost of prompt fragility"]
}
```

You open a dashboard, see what's trending, and decide what to build or write about — before the window closes.

---

## How it works

```
┌──────────────┐   NATS   ┌──────────────┐   NATS   ┌──────────────┐
│   Scavenger  │ ───────▶ │  Sanitizer   │ ───────▶ │  Validator   │
│              │          │              │          │              │
│  HN · Reddit │          │  GDPR strip  │          │ Google Trends│
│  Google News │          │  Blacklist   │          │ Breakout gate│
└──────────────┘          │  Dedup       │          └──────┬───────┘
                          └──────────────┘                 │
                                                           ▼
┌──────────────┐  SQLite  ┌──────────────┐        ┌──────────────┐
│  Dashboard   │ ◀─────── │  API Gateway │ ◀───── │    Brain     │
│              │          │              │        │              │
│  Cloudflare  │          │  chi · 18    │        │ Scorer + LLM │
│  Pages       │          │  endpoints   │        │ Gemini Flash │
└──────────────┘          └──────────────┘        └──────────────┘

              Everything left of the dashboard runs on a Raspberry Pi 4.
```

---

## Run it locally

**You'll need:** Go 1.24+, Node 20+ with pnpm, `nats-server`, `redis-server`

```bash
# 1 — infrastructure
nats-server &
redis-server &

# 2 — pipeline (this order matters)
go run ./cmd/sanitizer &   # must subscribe before scavenger publishes
go run ./cmd/scavenger &
go run ./cmd/validator &
go run ./cmd/brain &
go run ./cmd/gateway

# 3 — dashboard
cd trendsqueeze-dashboard && pnpm install && pnpm dev
```

Open `http://localhost:5173`.

---

## Build for Raspberry Pi

```bash
CGO_ENABLED=0 GOARCH=arm64 GOOS=linux go build -o dist/ ./cmd/...
```

Copy `dist/` to the Pi and manage with systemd. See [`docs/reqs.md`](docs/reqs.md) for unit file setup and startup order.

---

## Deploy the dashboard

```bash
cd trendsqueeze-dashboard
VITE_API_URL=http://192.168.1.x:8080 pnpm run build
npx wrangler pages deploy dist/ --project-name trendsqueeze
```

The dashboard lives on Cloudflare Pages — free CDN, zero Pi resources consumed.

---

## Docs

| | |
|---|---|
| [`docs/index.md`](docs/index.md) | Start here — reading order + workflow before coding |
| [`docs/reqs.md`](docs/reqs.md) | System requirements, API endpoints, acceptance criteria |
| [`_bmad-output/planning-artifacts/architecture.md`](_bmad-output/planning-artifacts/architecture.md) | Every technical decision with rationale |
| [`_bmad-output/planning-artifacts/epics.md`](_bmad-output/planning-artifacts/epics.md) | 38 implementation stories |
