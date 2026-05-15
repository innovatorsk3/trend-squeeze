---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8]
status: 'complete'
completedAt: '2026-05-15'
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/product-brief-squeeze.md"
  - "_bmad-output/planning-artifacts/product-brief-squeeze-distillate.md"
  - "_bmad-output/planning-artifacts/research/technical-trendsqueeze-stack-research-2026-05-14.md"
  - "_bmad-output/planning-artifacts/research/domain-trend-discovery-tools-research-2026-05-14.md"
  - "docs/reqs.md"
workflowType: 'architecture'
project_name: 'TrendSqueeze'
user_name: 'Duke'
date: '2026-05-15'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements (59 across 8 areas):**
- Data Collection (FR1–5): Multi-source scraping (HN, Reddit, Google News RSS), 500-post batches with 30-min timeout flush, per-source fault isolation
- Signal Filtering (FR6–10): Redis blacklist filter, Go hash deduplication, frequency threshold >5/hr, Redis TTL auto-purge, GDPR username stripping at Sanitizer boundary
- Trend Validation & Scoring (FR11–18): Google Autocomplete + Trends Breakout gate (>100% growth), composite scorer (5 weighted factors), LLM-gating via score threshold, Autocomplete-only degraded mode
- AI Analysis (FR19–24): Multi-provider LLM (Gemini/OpenAI/Claude), strict JSON contract, 3-retry validation, dual queue classification, SQLite persistence
- Opportunity Discovery (FR25–34): Dual queue (Content + Product), trajectory heat badges, slope-derived window estimate, ECharts trend chart per card, elimination filter, permalink, "In Review" state
- Backlog & Decision Tracking (FR35–42): Pin to backlog with trend-at-pin capture, freshness decay, note field, lifecycle states (6 states), user attribution on all actions, dismissed visibility, content outcome tagging
- Pipeline Monitoring (FR43–50): Persistent status dot, per-service health + last-seen timestamps, per-source freshness, funnel metrics, Brain retry rate, weekly volume vs target, manual run trigger, diagnostic empty states
- System Administration (FR51–59): Blacklist editor + impact preview, config audit log (pre-response write), LLM API key management, runtime provider switch, scorer threshold config, setup checklist, run progress panel

**Non-Functional Requirements (22 across 5 categories):**
- Performance: 1.5s chart render, 2s page load, 500ms card actions, 1s SSE connect, per-service RAM budgets (Scavenger ≤50MB, Sanitizer ≤30MB, Validator ≤30MB, Brain ≤50MB, Gateway ≤30MB), VictoriaMetrics ≤500MB, Redis ≤100MB, API Gateway <100ms p99
- Reliability: 48hr continuous on Raspberry Pi 4 (2GB RAM), stable goroutine count (±10% after 10min), per-source/service fault isolation, systemd auto-restart within 10s, 2-min full recovery, SQLite WAL mode
- Security: API keys in env files (chmod 600), username stripping enforced at Sanitizer, LAN-only binding, masked key display in UI, pprof on 127.0.0.1 only
- Data Integrity: Complete card schema (no null fields), immutable trend-at-pin, USB SSD + daily rsync, atomic SQLite card writes, audit log written before API response
- Integration Resilience: Per-source error isolation in Scavenger, exponential backoff for Google Trends (30s base, 4hr max), 2s minimum inter-LLM delay, daily LLM hard call limit, 30s HTTP timeout on all external calls

**Scale & Complexity:**
- Primary domain: Backend data pipeline + REST API + SPA dashboard
- Complexity level: Medium-high
- Architectural components: 10 (5 Go services + NATS + Redis + VictoriaMetrics + SQLite + Next.js SPA)
- Concurrent users: 3 (LAN-only, Phase 1 no authentication)
- Data volume: ~12,400 posts/scrape cycle → ~50 validated cards/week in steady state

### Technical Constraints & Dependencies

- **Hardware ceiling:** Raspberry Pi 4 (2GB RAM) — every service has a `MemoryMax=` systemd guard; total steady-state target 540–770MB leaving 1.2–1.5GB headroom
- **Go mandatory:** All 5 pipeline services in Go; `sync.Pool` required in text-parsing paths (Scavenger, Sanitizer) to stay within RAM budget
- **NATS Core (not JetStream):** At-most-once delivery; Sanitizer must subscribe before Scavenger publishes; dropped batches on crash accepted
- **Zero paid data sources in Phase 1:** HN Firebase API, Reddit public JSON, Google News RSS, Google Autocomplete, Google Trends unofficial scraping — all free, all require rate-limit management
- **Reddit litigation risk (High):** Active lawsuits Oct 2025; Reddit treated as supplemental source; Scavenger degrades to HN-only gracefully with zero code change required
- **LLM provider agnostic:** Gemini 2.5 Flash as default; thin Go interface supports runtime switch to OpenAI/Claude; provider change must not require service restart

### Cross-Cutting Concerns Identified

- **Memory management:** `sync.Pool` with mandatory `Reset()` on `Get()` in all text-parsing services; GOGC=100 on Pi
- **GDPR compliance boundary:** Username/user ID stripping enforced at Sanitizer stage — no PII may cross the `clean_topics` NATS subject or reach any downstream store
- **Rate limiting:** Three independent rate-limit domains — Reddit (≤30 req/min in Scavenger), Google Trends (30s/keyword in Validator), LLM API (2s inter-call delay + daily hard limit in Brain)
- **Observability:** Structured JSON logging (zerolog) in all 5 Go services; pprof endpoints on 127.0.0.1:PORT+1 per service; goroutine count stability as a monitored metric
- **Systemd startup ordering:** NATS must be healthy before Sanitizer subscribes, which must be before Scavenger publishes; `After=` and `Requires=` directives enforce this
- **SQLite contention:** Brain writes cards; API Gateway reads cards + backlog — WAL mode allows concurrent reads with single writer; no ORM, raw `database/sql`
- **Config audit trail:** All System Config mutations must write to audit log within the same SQLite transaction as the config change itself (NFR-D5)

## Starter Template & Foundation

### Primary Technology Domains

Two independent stacks in a single monorepo:
- **Backend:** Go 1.24+ multi-service monorepo (`cmd/` + `internal/` layout)
- **Frontend:** Next.js 16.2.6 SPA dashboard

### Go Backend Foundation

**Initialization:**
```bash
go mod init github.com/team/trendsqueeze
```

**Project Layout:**
```
cmd/
  scavenger/main.go
  sanitizer/main.go
  validator/main.go
  brain/main.go
  gateway/main.go
internal/
  nats/        # Shared NATS client wrapper
  redis/       # Shared Redis client wrapper
  config/      # Config loading (env files, YAML)
  models/      # Shared data models (OpportunityCard, Batch, etc.)
  llm/         # LLM provider interface + Gemini/OpenAI/Claude implementations
  store/       # SQLite access layer (cards, backlog, audit log)
```

**Key Go dependencies:**
- `github.com/nats-io/nats.go` — NATS messaging
- `github.com/redis/go-redis/v9` — Redis client
- `modernc.org/sqlite` — pure-Go SQLite (no CGO, Pi-friendly)
- `github.com/rs/zerolog` — structured JSON logging
- `github.com/google/generative-ai-go` — Gemini SDK

**Architectural decisions established:**
- Single Go module, multiple binaries — each `cmd/*/main.go` builds independently
- `internal/` enforces encapsulation — shared code cannot be imported from outside the module
- Pure-Go SQLite driver — avoids CGO cross-compilation issues on Pi ARM64

### React + Vite Dashboard Foundation

**Rationale for Vite over Next.js:** TrendSqueeze dashboard is an internal SPA consuming a Go REST API — no SSR, no SEO, no need for a full framework. Vite + React eliminates `use client` directives, hydration complexity, and framework overhead. All routing, data fetching, and rendering happens client-side.

**Initialization (Vite + React 19 + TypeScript):**
```bash
pnpm create vite@latest trendsqueeze-dashboard -- --template react-ts
cd trendsqueeze-dashboard && pnpm install
```

**Post-init setup:**
```bash
# Tailwind v4
pnpm add tailwindcss @tailwindcss/vite

# shadcn/ui (official Vite guide)
pnpm dlx shadcn@latest init
pnpm dlx shadcn@latest add card badge button sheet input textarea table tabs toast

# Data fetching + routing
pnpm add @tanstack/react-query @tanstack/react-query-devtools
pnpm add @tanstack/react-router @tanstack/router-devtools

# Charting + state
pnpm add echarts echarts-for-react zustand
```

**Architectural decisions established:**
- **Vite** — dev server + production build; HMR, fast cold start, no webpack
- **React 19** — concurrent features; React Compiler auto-memoization on card list + heatmap
- **Tailwind CSS v4 + shadcn/ui** — shadcn built on Tailwind, zero style conflict; components used: Card, Badge, Button, Sheet (card detail), Tabs (queue switcher), Toast (notifications), Table (backlog)
- **TanStack Router** — type-safe file-based routing; 5 routes; integrated devtools; same ecosystem as TanStack Query
- **TanStack Query v5** — `useQuery` for card lists/health/metrics, `useMutation` for pin/status/note; manual cache injection on SSE card arrival
- **Zustand** — UI-only state: active queue tab, elimination filter toggle, expanded card ID, session continuity
- **ECharts + echarts-for-react** — Canvas/WebGL auto-selection; dynamic import for code splitting

**Note:** Project initialization (Go module + Vite React app) should be the first two implementation stories.

## Core Architectural Decisions

### Decision Priority Analysis

**Critical Decisions (Block Implementation):**
- NATS Core (not JetStream) — at-most-once; Sanitizer subscribes before Scavenger publishes; crash-dropped batches accepted
- SQLite WAL mode — Brain writes atomically; API Gateway reads concurrently; no ORM, raw `database/sql`
- `modernc.org/sqlite` — pure-Go driver, no CGO, Pi ARM64 cross-compilation safe
- Chi router on `net/http` for API Gateway — zero-overhead, no framework lock-in, plain `http.HandlerFunc` for SSE
- Makefile cross-compile + rsync deploy — `GOARCH=arm64 GOOS=linux go build`, then rsync + systemd restart in one command

**Important Decisions (Shape Architecture):**
- React Compiler enabled in Next.js 16 — automatic memoization on card list and heatmap; reduces manual `useMemo`/`useCallback` in dashboard
- pprof via SSH tunnel Makefile targets — `make pprof-scavenger` opens tunnel to `127.0.0.1:PORT/debug/pprof/`; same security as local-only, better DX
- ECharts `ssr: false` on heatmap component — Canvas/WebGL auto-selection; required for 1.5s render target
- SWR for REST card fetching — stale-while-revalidate; automatic revalidation after SSE card arrival
- Zustand for UI state — active queue tab, elimination filter toggle, card lifecycle state, session continuity (last viewed card)

**Deferred Decisions (Post-MVP):**
- HTTP Basic Auth at API Gateway — Phase 2, when exposed beyond LAN
- Multi-user backlog — Phase 2
- Cloud deployment (Fly.io, Railway) — after 48-hour Pi acceptance test passes
- Slack webhook for "Discuss" flag notification — Phase 1.5

### Data Architecture

**Stores and their roles:**

| Store | Role | Binding |
|---|---|---|
| Redis | Stop-word blacklist (permanent set) + hot-keyword TTL cache (1-hour auto-evict) | 127.0.0.1:6379 |
| SQLite (WAL) | Opportunity cards, backlog, config, audit log | /opt/trendsqueeze/data/trendsqueeze.db |
| VictoriaMetrics | Keyword frequency time-series (6-month retention) | 127.0.0.1:8428 |

**SQLite schema boundaries:** Cards, backlog pins, config key-value store, and config audit log all in one database file. WAL mode enables concurrent reads (API Gateway) with single-writer (Brain). All Brain writes use `BEGIN IMMEDIATE` transactions — no partial card records.

**VictoriaMetrics query design:** 6-month range queries use `step=3600` (1-hour resolution) — reduces data points to ~4,380 per keyword, keeps `/api/v1/query_range` response under 50KB, achieves 1.5s render target from VM to screen.

**Redis key schema:**
- `blacklist` → Redis Set (permanent stop-words)
- `hot:{keyword}` → Redis String with TTL 1 hour (Validator writes; Sanitizer reads for frequency gating)
- `config:scorer_threshold` → Redis String (API Gateway caches scorer threshold)

### Authentication & Security

- **Phase 1:** No authentication. API Gateway binds to Pi LAN IP only — not `0.0.0.0`. No JWT, no sessions, no middleware auth layer.
- **API keys:** Stored in `/etc/trendsqueeze/brain.env` (chmod 600, owned by service user). Loaded via systemd `EnvironmentFile=`. Never written to logs or API responses.
- **GDPR boundary:** Sanitizer strips all usernames/user IDs/handles before publishing to `clean_topics`. Enforced at the NATS publish boundary — downstream services receive no PII.
- **Internal bindings:** NATS `:4222`, Redis `:6379`, VictoriaMetrics `:8428`, pprof endpoints all bind to `127.0.0.1` only.
- **LLM key display:** System Config page requests masked key from `/api/v1/config` — API never returns the full key to the browser.

### API & Communication Patterns

- **REST base:** `/api/v1/` versioned from day one. All 18 endpoints as specified in PRD.
- **Error format:** RFC 7807 Problem Details — `{"type":"uri","title":"string","status":400,"detail":"string"}` on all 4xx/5xx responses.
- **NATS subjects:** `raw_social_posts` (Scavenger → Sanitizer) and `clean_topics` (Sanitizer → Validator). Queue group `sanitizer-workers` on `raw_social_posts` for horizontal scaling in Phase 2.
- **SSE:** `/api/v1/opportunities/stream` — plain `text/event-stream`, one `data:` line per card JSON. Client reconnects automatically via `EventSource`. No WebSocket.
- **Health + metrics polling:** 30-second interval from dashboard — no SSE, no WebSocket. Simple `GET /api/v1/system/health` and `GET /api/v1/system/metrics`.
- **CORS:** Not configured — internal LAN tool, same-origin assumption. If scobru runs Next.js dev server on a different port, proxy via `next.config.js` rewrites to avoid CORS entirely.

### Frontend Architecture

- **Routing (TanStack Router — file-based):**
  - `/` → redirect to `/opportunities`
  - `/opportunities` → dual-queue card feed (default: Product tab)
  - `/backlog` → pinned cards with freshness decay
  - `/health` → System Health + Pipeline Metrics
  - `/config` → LLM keys, blacklist editor, scorer threshold
- **Persistent layout:** Root route (`__root.tsx`) renders the pipeline status dot — always visible on every route without navigation.
- **State (Zustand):** `useUIStore` — active queue tab, elimination filter toggle, expanded card ID, session continuity (restored on mount from `sessionStorage`).
- **Data fetching (TanStack Query v5):** `useQuery` for card lists, backlog, health, metrics — 30s `refetchInterval` for health/metrics. After SSE card event, `queryClient.setQueryData` injects new card into cache without full refetch.
- **Mutations (TanStack Query v5):** `useMutation` for pin, status update, note — on `onSuccess`, invalidate affected query keys.
- **ECharts heatmap:** `React.lazy` + `Suspense` for code splitting. Single `ReactECharts` per card detail. VM proxy: `/api/v1/metrics/trend?keyword=&start=&end=&step=3600`.
- **Setup Checklist:** Component rendered instead of queue tabs when `health.overall === 'setup'`. Disappears once all integrations confirm green.

### Infrastructure & Deployment

**Systemd service ordering:**
```
nats.service → redis.service → victoriametrics.service
  → trendsqueeze-sanitizer.service (subscribes to raw_social_posts)
  → trendsqueeze-scavenger.service (publishes to raw_social_posts)
  → trendsqueeze-validator.service (subscribes to clean_topics)
  → trendsqueeze-brain.service
  → trendsqueeze-gateway.service
```
Each service: `Restart=on-failure`, `RestartSec=5s`, `MemoryMax=` guard per PRD budgets.

**Build and deploy (Makefile targets):**
```makefile
deploy:
  GOARCH=arm64 GOOS=linux go build -o dist/ ./cmd/...
  rsync -avz dist/ pi@raspberrypi:/opt/trendsqueeze/bin/
  ssh pi "sudo systemctl restart trendsqueeze-*.service"

pprof-scavenger:
  ssh -L 6061:127.0.0.1:6061 pi@raspberrypi -N &
  go tool pprof http://localhost:6061/debug/pprof/goroutine
```

**Storage layout on Pi:**
```
/opt/trendsqueeze/
  bin/           # compiled Go binaries
  data/          # trendsqueeze.db (SQLite)
/mnt/ssd/        # USB SSD mount
  victoriametrics/   # VM data directory
  backups/           # daily rsync target
/etc/trendsqueeze/
  *.env          # API key files (chmod 600)
```

### Decision Impact Analysis

**Implementation sequence:**
1. Go module init + `internal/models` (data contracts first)
2. NATS + Redis + VictoriaMetrics docker-compose for local dev
3. Sanitizer (simplest service, validates NATS plumbing)
4. Scavenger (HN-only first, Reddit after Sanitizer passes)
5. Validator + Scorer (Google Autocomplete before Google Trends)
6. Brain (Gemini Flash, 3-retry, SQLite card write)
7. API Gateway (all 18 endpoints + SSE)
8. Vite React init + dual-queue card feed (Opportunities page)
9. Market Heatmap (ECharts + VM proxy)
10. Backlog page + lifecycle states
11. System Config + blacklist editor
12. Health + Pipeline Metrics pages
13. Setup Checklist + diagnostic empty states
14. systemd services + Makefile deploy + 48-hour acceptance test

**Cross-component dependencies:**
- Brain writes to SQLite → API Gateway reads from same file (WAL mode required before Brain is built)
- Validator writes to VictoriaMetrics → API Gateway proxies VM queries (VM proxy endpoint needed before heatmap)
- Sanitizer must subscribe to NATS before Scavenger starts (systemd ordering enforced)
- All Go services share `internal/config` — config package must be built before any service

- **CORS:** Not configured in production (LAN, same-origin). During development, Vite proxy in `vite.config.ts` forwards `/api` to Go Gateway port — no CORS headers needed.

## Project Structure & Boundaries

### Complete Project Directory Structure

#### Go Monorepo (Backend)

```
trendsqueeze/                          # go mod init github.com/team/trendsqueeze
├── Makefile                           # build, deploy, pprof tunnel targets
├── go.mod
├── go.sum
├── .gitignore
├── deploy/
│   └── systemd/
│       ├── trendsqueeze-scavenger.service
│       ├── trendsqueeze-sanitizer.service
│       ├── trendsqueeze-validator.service
│       ├── trendsqueeze-brain.service
│       └── trendsqueeze-gateway.service
├── cmd/
│   ├── scavenger/
│   │   └── main.go                    # FR1–5: wiring only
│   ├── sanitizer/
│   │   └── main.go                    # FR6–10: wiring only
│   ├── validator/
│   │   └── main.go                    # FR11–18: wiring only
│   ├── brain/
│   │   └── main.go                    # FR19–24: wiring only
│   └── gateway/
│       └── main.go                    # FR25–59: wiring only
├── internal/
│   ├── config/
│   │   └── config.go                  # shared: env loading, API key masking
│   ├── models/
│   │   ├── post.go                    # Post, Batch structs (NATS envelope)
│   │   ├── opportunity.go             # OpportunityCard struct + JSON tags
│   │   └── health.go                  # SystemHealth, ServiceStatus structs
│   ├── nats/
│   │   └── client.go                  # shared NATS connection + helpers
│   ├── redis/
│   │   └── client.go                  # shared Redis connection + helpers
│   ├── sources/                       # FR1–5: data collection
│   │   ├── hackernews.go              # HN Firebase API client
│   │   ├── reddit.go                  # Reddit public JSON client + rate limiter
│   │   ├── googlenews.go              # Google News RSS parser
│   │   └── scavenger.go               # batch coordinator (500 posts OR 30min)
│   ├── filter/                        # FR6–10: sanitizer logic
│   │   ├── blacklist.go               # Redis blacklist lookup
│   │   ├── dedup.go                   # Go hash deduplication + sync.Pool
│   │   ├── frequency.go               # >5/hr threshold + TTL auto-purge
│   │   └── sanitizer.go               # pipeline orchestrator + GDPR strip
│   ├── validator/                     # FR11–14: Google validation
│   │   ├── autocomplete.go            # Google Autocomplete client
│   │   ├── trends.go                  # Google Trends scraper + backoff
│   │   └── validator.go               # Breakout gate (>100% growth)
│   ├── scorer/                        # FR15–18: composite scoring
│   │   └── scorer.go                  # weighted formula + LLM gate threshold
│   ├── llm/                           # FR19–24: AI analysis
│   │   ├── provider.go                # LLMProvider interface
│   │   ├── gemini.go                  # Gemini 2.5 Flash implementation
│   │   ├── openai.go                  # OpenAI implementation
│   │   ├── claude.go                  # Claude implementation
│   │   └── brain.go                   # 3-retry orchestrator + JSON validator
│   ├── store/                         # SQLite access layer
│   │   ├── db.go                      # SQLite init, WAL mode, schema migration
│   │   ├── cards.go                   # FR24,35–42: card CRUD + lifecycle states
│   │   ├── backlog.go                 # FR35–37: pin, freshness-at-pin, decay
│   │   ├── config.go                  # FR55–57: config key-value store
│   │   └── audit.go                   # FR54: config audit log (pre-response write)
│   ├── metrics/
│   │   └── victoriametrics.go         # FR15: VM write client (push metrics)
│   └── gateway/                       # REST API + SSE
│       ├── server.go                  # chi router setup, middleware, pprof
│       ├── sse.go                     # FR43: SSE stream handler
│       └── routes/
│           ├── opportunities.go       # FR25–34: GET /opportunities, pin, status, note
│           ├── backlog.go             # FR35–42: GET /backlog
│           ├── keywords.go            # GET /keywords
│           ├── metrics_trend.go       # GET /metrics/trend (VM proxy)
│           ├── health.go              # FR43–50: GET /system/health, /metrics, POST /run
│           └── config.go             # FR51–59: GET/PUT /config, blacklist CRUD, /audit
└── dist/                              # compiled ARM64 binaries (gitignored)
```

#### Vite + React Dashboard (Frontend)

```
trendsqueeze-dashboard/
├── package.json
├── vite.config.ts                     # Tailwind v4 plugin + /api proxy to Gateway
├── tsconfig.json
├── tsconfig.app.json
├── index.html
├── .env                               # VITE_API_BASE=http://raspberrypi:8080
├── .env.example
├── .gitignore
├── components.json                    # shadcn/ui config
└── src/
    ├── main.tsx                       # QueryClientProvider + RouterProvider
    ├── routeTree.gen.ts               # TanStack Router auto-generated
    ├── routes/
    │   ├── __root.tsx                 # root layout: StatusDot + nav + Outlet
    │   ├── index.tsx                  # redirect → /opportunities
    │   ├── opportunities/
    │   │   ├── index.tsx              # FR25–34: dual queue + SSE subscription
    │   │   └── -components/
    │   │       ├── opportunity-card.tsx    # card display + lifecycle badge
    │   │       ├── heat-badge.tsx          # red/orange/yellow trajectory badge
    │   │       ├── trend-chart.tsx         # React.lazy ECharts wrapper
    │   │       ├── elimination-filter.tsx  # FR31–32: filter toggle
    │   │       └── window-indicator.tsx    # FR28: "~Xh remaining" display
    │   ├── backlog/
    │   │   ├── index.tsx              # FR35–42: pinned cards + freshness decay
    │   │   └── -components/
    │   │       ├── backlog-card.tsx        # card + pinned-at vs current score
    │   │       ├── lifecycle-selector.tsx  # Discuss/Building/Shipped/Dismissed
    │   │       └── note-editor.tsx         # inline note field
    │   ├── health/
    │   │   ├── index.tsx              # FR43–50: health + pipeline metrics
    │   │   └── -components/
    │   │       ├── service-row.tsx         # per-service status + last-seen
    │   │       ├── funnel-chart.tsx        # pipeline stage throughput
    │   │       └── brain-retry-gauge.tsx   # retry rate vs 10% threshold
    │   └── config/
    │       ├── index.tsx              # FR51–59: config hub
    │       └── -components/
    │           ├── api-key-form.tsx        # masked key input + provider switch
    │           ├── blacklist-editor.tsx    # term add/remove + impact preview
    │           ├── scorer-threshold.tsx    # threshold slider + preview
    │           ├── audit-log.tsx           # chronological config changes
    │           └── setup-checklist.tsx     # FR58: first-run checklist
    ├── components/
    │   ├── status-dot.tsx             # FR43: persistent green/yellow/red dot
    │   ├── card-skeleton.tsx          # loading placeholder
    │   ├── diagnostic-empty.tsx       # FR50: "no signal" vs "pipeline broken"
    │   └── run-progress-panel.tsx     # FR59: real-time pipeline run status
    ├── hooks/
    │   ├── useSSEStream.ts            # EventSource + queryClient.setQueryData
    │   └── useUIStore.ts              # Zustand store (queue, filter, expanded card)
    ├── lib/
    │   ├── api.ts                     # typed fetch wrappers for all 18 endpoints
    │   ├── queryClient.ts             # QueryClient instance + defaultOptions
    │   └── utils.ts                   # formatTimestamp, formatScore, formatWindow
    └── types/
        └── api.ts                     # OpportunityCard, SystemHealth interfaces
```

### Architectural Boundaries

**API Boundary (Go Gateway ↔ React):**
- Gateway binds to `PI_LAN_IP:8080` in production; `localhost:8080` in dev (Vite proxy)
- All 18 REST endpoints + 1 SSE endpoint at `/api/v1/`
- Response: direct resource body, `snake_case` JSON, Unix timestamps
- Errors: RFC 7807 — frontend reads `.detail` for user-facing messages

**Pipeline Boundaries (NATS subjects):**
- `raw_social_posts`: Scavenger → Sanitizer (batch envelope, post text + source + timestamp, no usernames)
- `clean_topics`: Sanitizer → Validator (deduplicated topics, frequency-filtered, all PII stripped)
- No other NATS subjects in Phase 1

**Data Boundaries:**
- Redis: Sanitizer writes frequency cache; Validator reads hot keywords; Gateway reads scorer threshold cache
- SQLite: Brain writes cards; Gateway reads/writes backlog, config, audit log — WAL mode, single file
- VictoriaMetrics: Validator writes keyword time-series; Gateway proxies VM range queries for trend charts
- No service reads another service's primary store directly

**Component Boundaries (React):**
- `__root.tsx` owns status dot and nav — child routes never re-render these
- Each route owns its own TanStack Query keys — no cross-route query sharing
- Zustand is UI-only — no API data in Zustand, only in TanStack Query cache
- ECharts isolated in `trend-chart.tsx` via `React.lazy` — never imported directly

### Requirements to Structure Mapping

| FR Category | Go Files | React Files |
|---|---|---|
| Data Collection (FR1–5) | `internal/sources/*.go` | — |
| Signal Filtering (FR6–10) | `internal/filter/*.go` | — |
| Trend Validation & Scoring (FR11–18) | `internal/validator/*.go`, `internal/scorer/scorer.go` | — |
| AI Analysis (FR19–24) | `internal/llm/*.go`, `internal/store/cards.go` | — |
| Opportunity Discovery (FR25–34) | `gateway/routes/opportunities.go`, `gateway/sse.go` | `routes/opportunities/` |
| Backlog & Decision Tracking (FR35–42) | `internal/store/backlog.go`, `gateway/routes/backlog.go` | `routes/backlog/` |
| Pipeline Monitoring (FR43–50) | `gateway/routes/health.go`, `gateway/sse.go` | `routes/health/`, `components/status-dot.tsx` |
| System Administration (FR51–59) | `internal/store/{config,audit}.go`, `gateway/routes/config.go` | `routes/config/` |

### Integration Points

**Internal communication:**
- Go services communicate exclusively via NATS subjects — no direct cross-service function calls
- Gateway communicates with Redis, SQLite, and VictoriaMetrics via `internal/` packages
- React communicates exclusively with Go Gateway via `/api/v1/` — never touches NATS, Redis, or VM directly

**External integrations:**
- HN Firebase API → `internal/sources/hackernews.go`
- Reddit public JSON → `internal/sources/reddit.go` (30 req/min rate limiter)
- Google News RSS → `internal/sources/googlenews.go`
- Google Autocomplete → `internal/validator/autocomplete.go`
- Google Trends → `internal/validator/trends.go` (30s/keyword, exponential backoff)
- LLM APIs → `internal/llm/{gemini,openai,claude}.go` (2s inter-call delay, daily hard limit)

**Data flow:**
```
[HN/Reddit/GNews] → sources/ → NATS:raw_social_posts
  → filter/ → NATS:clean_topics
  → validator/ + scorer/ → VictoriaMetrics + Redis
  → llm/brain.go → SQLite:cards
  → gateway/sse.go → EventSource → TanStack Query cache
  → routes/opportunities/ → OpportunityCard components
```

### Development Workflow

**Local dev:**
```bash
docker-compose up -d              # NATS + Redis + VictoriaMetrics
go run ./cmd/sanitizer &          # subscribe first
go run ./cmd/scavenger &
go run ./cmd/validator &
go run ./cmd/brain &
go run ./cmd/gateway &
cd trendsqueeze-dashboard && pnpm dev   # Vite proxy → :8080
```

**Production deploy:**
```bash
make deploy   # GOARCH=arm64 build + rsync + systemd restart on Pi
```

**Vite proxy (`vite.config.ts`):**
```typescript
server: { proxy: { '/api': { target: 'http://localhost:8080', changeOrigin: true } } }
```

## Architecture Validation Results

### Coherence Validation ✅

**Decision Compatibility:** All technology choices are mutually compatible and version-confirmed. Go 1.24 + NATS Core + Redis + VictoriaMetrics + SQLite WAL operate independently with no shared runtime conflicts. Vite + React 19 + TypeScript + Tailwind v4 + shadcn/ui + TanStack Router + TanStack Query are all confirmed compatible as of May 2026. `modernc.org/sqlite` eliminates CGO cross-compilation issues on Pi ARM64.

**Pattern Consistency:** `snake_case` flows unbroken from Go struct JSON tags → API response → TypeScript interfaces → SQLite column names. Context propagation, zerolog structured logging, and RFC 7807 error format are consistently applied across all 5 Go services. TanStack Query exclusively owns server state; Zustand exclusively owns UI state — no overlap.

**Structure Alignment:** NATS startup ordering (Sanitizer subscribes before Scavenger publishes) enforced by systemd `After=` + `Requires=`. SQLite WAL mode resolves Brain (writer) vs Gateway (reader) concurrency correctly. All 8 FR categories map to named files with no gaps.

### Requirements Coverage Validation ✅

**Functional Requirements (59/59 covered):**
- FR1–5 (Data Collection): `internal/sources/*.go` — HN, Reddit, Google News + 30min timeout flush
- FR6–10 (Signal Filtering): `internal/filter/*.go` — blacklist, dedup, frequency gate, GDPR strip
- FR11–18 (Validation & Scoring): `internal/validator/*.go` + `internal/scorer/scorer.go` — Breakout gate, composite score, LLM gate
- FR19–24 (AI Analysis): `internal/llm/*.go` + `internal/store/cards.go` — 3-retry, strict JSON, SQLite write
- FR25–34 (Discovery): `gateway/routes/opportunities.go` + `gateway/sse.go` + `routes/opportunities/`
- FR35–42 (Backlog): `internal/store/backlog.go` + `routes/backlog/`
- FR43–50 (Monitoring): `gateway/routes/health.go` + `components/status-dot.tsx`
- FR51–59 (Admin): `internal/store/{config,audit}.go` + `routes/config/`

**Non-Functional Requirements (22/22 covered):**
- Performance (P1–P7): VM `step=3600` for 1.5s chart; ECharts lazy load; TanStack mutations for 500ms actions; per-service RAM budgets via systemd `MemoryMax=`
- Reliability (R1–R6): `sync.Pool` + GOGC=100 for 48hr Pi run; systemd `Restart=on-failure RestartSec=5s`; SQLite WAL for crash safety
- Security (S1–S5): `EnvironmentFile=` API keys; GDPR strip at `filter/sanitizer.go`; LAN-only binding; masked key display; pprof on `127.0.0.1`
- Data Integrity (D1–D5): Complete card schema in `store/cards.go`; immutable trend-at-pin in `store/backlog.go`; `BEGIN IMMEDIATE` atomic Brain writes; audit log in same SQLite transaction
- Integration Resilience (I1–I5): Per-source error isolation; Google Trends exponential backoff (30s base, 4hr max); 2s inter-LLM delay; daily LLM hard limit; 30s HTTP timeouts on all external clients

### Implementation Readiness Validation ✅

**Decision Completeness:** All critical decisions documented with rationale and verified versions. Go HTTP router (chi), SQLite driver (modernc.org/sqlite), LLM default (Gemini 2.5 Flash), deploy workflow (Makefile cross-compile) all explicitly decided.

**Structure Completeness:** Complete directory trees for both Go monorepo and Vite React app. Every file named with FR responsibility annotated. Integration points, data flow, and development workflow documented.

**Pattern Completeness:** 7 conflict points identified and resolved. Naming, structure, format, communication, and process patterns all defined with concrete code examples and anti-patterns.

### Gap Analysis Results

**Critical Gaps:** None.

**Important Gaps (deferred to implementation stories):**
- SQLite schema (CREATE TABLE statements) — defined in `internal/store/db.go` implementation story
- `docker-compose.yml` for local dev — implementation story task

**Nice-to-Have:**
- React testing: Vitest (Vite-native) — add during dashboard init story
- Go test coverage: standard `go test -cover` — no additional dependency needed

### Architecture Completeness Checklist

**Requirements Analysis**
- [x] Project context thoroughly analyzed
- [x] Scale and complexity assessed (Medium-high: 10 components, 3-person team, Pi hardware)
- [x] Technical constraints identified (RAM budget, Reddit risk, rate limits, GDPR)
- [x] Cross-cutting concerns mapped (memory, GDPR, rate limiting, observability, startup ordering)

**Architectural Decisions**
- [x] Critical decisions documented with versions
- [x] Technology stack fully specified (all dependencies named)
- [x] Integration patterns defined (NATS subjects, REST endpoints, SSE, Vite proxy)
- [x] Performance considerations addressed (VM query design, ECharts lazy, systemd memory guards)

**Implementation Patterns**
- [x] Naming conventions established (snake_case JSON/SQL, kebab-case React, camelCase Go)
- [x] Structure patterns defined (cmd/internal Go layout, routes/-components React layout)
- [x] Communication patterns specified (NATS envelope, SSE format, TanStack cache injection)
- [x] Process patterns documented (LLM retry, rate limiting, error wrapping, loading states)

**Project Structure**
- [x] Complete directory structure defined (both repos, every file named)
- [x] Component boundaries established (NATS-only cross-service, Gateway-only SQL reader)
- [x] Integration points mapped (all external APIs → named files)
- [x] Requirements to structure mapping complete (all 8 FR categories → specific files)

### Architecture Readiness Assessment

**Overall Status:** READY FOR IMPLEMENTATION

**Confidence Level:** High — all 16 checklist items confirmed, zero critical gaps, all decisions version-verified.

**Key Strengths:**
- Complete FR-to-file traceability — every requirement has a named implementation home
- Hardware-aware design — RAM budgets, sync.Pool, systemd guards designed for Pi from the start
- Zero-auth simplicity — LAN-only Phase 1 eliminates an entire complexity tier
- Ecosystem coherence — TanStack Router + TanStack Query share devtools; shadcn/ui + Tailwind share styling system

**Areas for Future Enhancement (Phase 2+):**
- HTTP Basic Auth at Gateway when exposed beyond LAN
- NATS JetStream for durable message persistence
- Multi-user backlog with per-user attribution
- Vitest E2E tests for dashboard critical paths

### Implementation Handoff

**AI Agent Guidelines:**
- Follow all architectural decisions exactly as documented — no technology substitutions
- Use `snake_case` JSON field names — no camelCase in API contracts
- Every Go I/O function must take `context.Context` as first parameter
- Use `modernc.org/sqlite` — not `go-sqlite3` (CGO incompatible on Pi ARM64)
- Use TanStack Query `isLoading` for all loading states — no custom boolean state
- Use shadcn components for all interactive UI — no raw HTML `<button>` or `<input>`

**First Implementation Priorities:**
1. `go mod init github.com/team/trendsqueeze` + `internal/models/` (shared data contracts first)
2. `pnpm create vite@latest trendsqueeze-dashboard -- --template react-ts` + shadcn init
3. `docker-compose.yml` (NATS + Redis + VictoriaMetrics for local dev)
4. Sanitizer service (validates NATS plumbing before Scavenger exists)

## Implementation Patterns & Consistency Rules

### Critical Conflict Points (7 identified)

API contracts, data formats, naming conventions, and async patterns are the primary divergence risks across Duke's Go services and scobru's React dashboard.

### Naming Patterns

**SQLite column naming:** `snake_case` exclusively.
- ✅ `composite_score`, `created_at`, `status_by`
- ❌ `compositeScore`, `CreatedAt`

**JSON API field naming:** `snake_case` in all API responses and request bodies. Go struct tags enforce: `` `json:"composite_score"` ``
- ✅ `{"composite_score": 0.85, "created_at": 1715700000}`
- ❌ `{"compositeScore": 0.85}`

**TypeScript model naming:** Interfaces `PascalCase`; properties mirror API `snake_case` — no client-side transform layer.
```typescript
interface OpportunityCard {
  composite_score: number;
  created_at: number; // Unix epoch — no conversion until display
}
```

**Go functions:** `camelCase` exported identifiers. All I/O functions take `context.Context` as first parameter.
- ✅ `func PinCard(ctx context.Context, id string) error`
- ❌ `func PinCard(id string) error`

**NATS subjects:** `snake_case` — `raw_social_posts`, `clean_topics`. No new subjects without updating this document.

**File naming:**
- Go: `snake_case.go` (`rate_limiter.go`, `llm_provider.go`)
- React: `kebab-case.tsx` (`opportunity-card.tsx`, `market-heatmap.tsx`)
- TanStack Router routes: `kebab-case` directories (`opportunities/index.tsx`, `backlog/index.tsx`)

### Structure Patterns

**Go service structure:**
```
cmd/brain/main.go          # wiring only — flags, config, service.Start()
internal/
  store/cards.go           # all SQLite card operations
  store/backlog.go         # all SQLite backlog operations
  store/audit.go           # all SQLite audit log operations
  llm/provider.go          # interface definition
  llm/gemini.go            # Gemini implementation
  llm/openai.go            # OpenAI implementation
  llm/claude.go            # Claude implementation
```
`main.go` contains only wiring — no business logic.

**React component structure:**
```
src/
  routes/
    __root.tsx             # root layout — status dot always rendered here
    opportunities/
      index.tsx            # useQuery + dual queue tabs
      -components/
        opportunity-card.tsx
        heat-badge.tsx
        trend-chart.tsx
    backlog/index.tsx
    health/index.tsx
    config/index.tsx
  components/              # shared: status-dot.tsx, card-skeleton.tsx
  hooks/                   # useSSEStream.ts, useUIStore.ts
  lib/                     # api.ts (fetch wrappers), queryClient.ts
```

**Test file location:**
- Go: `_test.go` co-located (`internal/store/cards_test.go`)
- React: `*.test.tsx` co-located (`opportunity-card.test.tsx`)

### Format Patterns

**Timestamps:** Unix epoch `int64` everywhere — API responses, SQLite columns, NATS payloads. Frontend formats for display only:
```typescript
new Date(card.created_at * 1000).toLocaleString()
```

**NATS message envelope:**
```json
{
  "batch_id": "uuid",
  "source": "hackernews | reddit | googlenews",
  "collected_at": 1715700000,
  "posts": [{ "text": "string", "timestamp": 1715700000 }]
}
```
No author/username fields — never included.

**API success response:** Direct resource body — no wrapper object.
- ✅ `[{"id":"uuid","composite_score":0.85}]`
- ❌ `{"data":[...],"status":"ok"}`

**API error (RFC 7807):**
```json
{"type":"/errors/not-found","title":"Resource not found","status":404,"detail":"Card uuid not found"}
```

**Composite score:** `float64` rounded to 2 decimal places in storage and API.

### Communication Patterns

**Go error wrapping:** `fmt.Errorf("FunctionName: %w", err)` always.
- ✅ `fmt.Errorf("PinCard: %w", err)`
- ❌ `return err`

**Go logging (zerolog):** Structured fields only — no `Printf`.
```go
log.Error().Err(err).Str("keyword", kw).Msg("fetchTrends failed")
```

**SSE stream format:**
```
data: {"id":"uuid","keyword":"string","composite_score":0.85,...}\n\n
```
On SSE receive → inject into TanStack Query cache:
```typescript
queryClient.setQueryData(['opportunities', activeQueue], (old) =>
  old ? [newCard, ...old] : [newCard]
)
```

**TanStack Router navigation:** Use `useNavigate` and `Link` from `@tanstack/react-router` — never `window.location`.

**Zustand store actions:** Named as `set{State}` — `setActiveQueue`, `setExpandedCard`, `toggleEliminationFilter`.

### Process Patterns

**Go LLM retry (Brain):**
```go
for attempt := 1; attempt <= 3; attempt++ {
    result, err := callLLM(ctx, prompt, temperature(attempt))
    if err == nil && isValidJSON(result) { break }
    if attempt < 3 { time.Sleep(time.Duration(attempt) * 2 * time.Second) }
}
// temperatures: attempt 1 → 0.3, attempt 2 → 0.5, attempt 3 → 0.7
```

**Go rate limiting:** `time.Ticker` — not `time.Sleep`. Maintains consistent cadence regardless of call duration.

**TanStack Query data fetching:**
```typescript
const { data: cards = [], isLoading } = useQuery({
  queryKey: ['opportunities', activeQueue],
  queryFn: () => api.getOpportunities(activeQueue),
  refetchInterval: false, // SSE handles live card updates
})
```

**TanStack Query mutations:**
```typescript
const { mutate: pinCard } = useMutation({
  mutationFn: (id: string) => api.pinCard(id),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['opportunities'] }),
})
```

**Frontend loading states:** Always TanStack Query's `isLoading` — never custom boolean state.

**Frontend errors:** RFC 7807 `detail` field in shadcn Toast. Network failures: "Pipeline unreachable — check status dot."

### Enforcement Guidelines

**All Go services MUST:**
- `context.Context` as first param on all I/O functions
- `fmt.Errorf("Name: %w", err)` for error wrapping
- zerolog structured fields — no `fmt.Printf` in production paths
- `modernc.org/sqlite` — no CGO
- Never log API key values — log provider name only

**All React components MUST:**
- `snake_case` field names matching API — no camelCase transform
- TanStack Query `isLoading` for loading UI — no custom loading state
- Zustand actions for shared UI state mutations
- `React.lazy` + `Suspense` for ECharts heatmap import
- shadcn components for all UI primitives — no raw HTML for interactive elements

### Pattern Examples

✅ Correct Go store method:
```go
func (s *Store) PinCard(ctx context.Context, id string) error {
    _, err := s.db.ExecContext(ctx, `UPDATE cards SET status='pinned' WHERE id=?`, id)
    if err != nil { return fmt.Errorf("PinCard: %w", err) }
    return nil
}
```

✅ Correct React card fetch:
```typescript
const { data: cards = [], isLoading } = useQuery({
  queryKey: ['opportunities', 'product'],
  queryFn: () => api.getOpportunities('product'),
})
if (isLoading) return <CardSkeleton />
```

❌ Anti-pattern — camelCase API response:
```go
json.NewEncoder(w).Encode(map[string]any{"compositeScore": card.CompositeScore})
```

❌ Anti-pattern — missing context propagation:
```go
func callGemini(prompt string) (string, error) {} // blocks forever on network hang
```
