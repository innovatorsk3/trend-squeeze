# System Requirements Specification — TrendSqueeze

**Project:** TrendSqueeze — Self-Hosted Trend Intelligence Pipeline  
**Developer:** Duke (solo — full stack)  
**Version:** 2.1 — Updated 2026-05-15: Pi 8GB RAM, 64GB SD card, Cloudflare Pages frontend  
**Phase:** Phase 1 (MVP) — English global sources, internal tool

---

## 1. Project Overview

TrendSqueeze is a self-hosted intelligence pipeline that continuously monitors global English-language online communities for emerging user pain points, validates them against real search demand via Google APIs, scores them with a composite algorithm, and invokes an AI agent to generate structured business opportunity cards.

Output surfaces on a minimal React dashboard (deployed to Cloudflare Pages). The Go pipeline runs on Raspberry Pi 4 **8GB RAM / 64GB SD card** — zero cloud cost. The Pi also runs other projects, so TrendSqueeze is budgeted at ~2GB RAM total, leaving ~6GB headroom for the OS and other workloads.

**The strategic flywheel:** TrendSqueeze surfaces validated pain points → build micro-apps targeting those pains → micro-apps run paid ads → ad revenue funds a future flagship product.

---

## 2. Technology Stack

### Backend (Go Monorepo — `github.com/team/trendsqueeze`)

| Component | Technology | Notes |
|---|---|---|
| Language | Go 1.24+ | All 5 pipeline services |
| Message broker | NATS Core (NOT JetStream) | At-most-once delivery; 2 subjects |
| Caching & state | Redis | Stop-word blacklist + hot-keyword TTL cache |
| Time-series DB | VictoriaMetrics (ARM64) | Keyword history, 6-month retention |
| Relational DB | SQLite WAL — `modernc.org/sqlite` | Pure Go, no CGO, Pi-safe |
| HTTP router | `github.com/go-chi/chi/v5` | API Gateway only |
| Logging | `github.com/rs/zerolog` | Structured JSON, all services |
| LLM SDK | `github.com/google/generative-ai-go` | Gemini default |

**Critical Go rules:**
- ALWAYS use `modernc.org/sqlite` — NEVER `github.com/mattn/go-sqlite3` (CGO breaks Pi ARM64 cross-compilation)
- All I/O functions take `context.Context` as first parameter
- All errors wrapped as `fmt.Errorf("FunctionName: %w", err)`
- `sync.Pool` with mandatory `Reset()` before use in text-parsing paths (Scavenger, Sanitizer)
- `time.Ticker` for all rate limiting — never `time.Sleep`
- `http.Client{Timeout: 30 * time.Second}` on all external calls — never `http.DefaultClient`

### Frontend (`trendsqueeze-dashboard/`)

| Component | Technology | Notes |
|---|---|---|
| Build tool | Vite + React 19 + TypeScript strict | Internal SPA — no SSR needed |
| Styling | Tailwind CSS v4 + shadcn/ui | Vite installation, zero style conflict |
| Routing | TanStack Router v1 (file-based) | `src/routes/`, type-safe |
| Server state | TanStack Query v5 | All API data |
| UI state | Zustand | Active tab, filter toggle, expanded card ID |
| Charts | ECharts + echarts-for-react | Market Heatmap — must be lazy-loaded |

**Critical frontend rules:**
- TypeScript interfaces mirror API `snake_case` — no client-side camelCase transform
- `isLoading` from TanStack Query only — never `useState(loading)`
- ECharts: `React.lazy(() => import('./trend-chart'))` — never static import at route level
- All interactive elements use shadcn/ui components — never raw `<button>` or `<input>`
- `useNavigate` / `Link` from TanStack Router — never `window.location`
- Server data stays in TanStack Query cache — never put API responses in Zustand

---

## 3. Data Sources — Phase 1 (All Free, Zero API Keys Required)

| Source | Method | Rate Limit | Notes |
|---|---|---|---|
| Hacker News | Official Firebase API | Unlimited | Free, no auth — primary source |
| Reddit | Public JSON API | ≤30 req/min (internal limit) | **High litigation risk** — supplemental only; graceful degradation to HN-only |
| Google News RSS | `news.google.com/rss/search?q=...` | — | Free, no auth |
| Google Autocomplete | `suggestqueries.google.com/complete/search` | — | Free, no auth — Validator step 1 |
| Google Trends | Unofficial scraping | 30s per keyword | Free; rate-limited to avoid IP ban |

**Reddit risk:** Reddit is actively litigating against scrapers. Scavenger architecture ensures Reddit removal requires zero code change — HN is always primary.

**Phase 2 (deferred):** VOZ Forums, Viblo, Spiderum, Facebook Groups (Vietnamese market sources)

---

## 4. System Modules

### Module 1 — The Scavenger

**Role:** Go cronjob worker. Collects posts from all three Phase 1 sources and publishes to NATS.

**Behavior:**
- Fetches posts from HN Firebase API, Reddit public JSON API, Google News RSS
- Flushes a batch to NATS `raw_social_posts` when **500 posts accumulated OR 30 minutes elapsed** — whichever comes first
- Per-source fault isolation: failure in any source never halts collection from remaining sources
- Reddit: `≤30 req/min`; on HTTP 429 applies exponential backoff; pauses Reddit for 12 hours if blocked >2 hours continuously

**NATS message envelope (`raw_social_posts`):**
```json
{
  "batch_id": "uuid",
  "source": "hackernews | reddit | googlenews",
  "collected_at": 1715700000,
  "posts": [{ "text": "string", "timestamp": 1715700000 }]
}
```
`posts[].text` contains content ONLY — NO author, username, or user ID fields ever.

**RAM budget:** ≤50MB RSS at steady state. `sync.Pool` mandatory in text-parsing path.

---

### Module 2 — The Sanitizer

**Role:** NATS subscriber on `raw_social_posts`. Filters, deduplicates, enforces GDPR boundary, and publishes clean topics.

**Startup order:** Sanitizer MUST subscribe before Scavenger starts publishing (enforced by systemd `After=`).

**Processing pipeline:**
1. **GDPR strip (FIRST operation):** Strip all usernames, user IDs, account handles from post text — no PII may cross this boundary
2. **Blacklist filter:** Check against Redis Set `blacklist`; discard posts containing stop-words (case-insensitive)
3. **Hash deduplication:** Collapse near-duplicate posts into single record with `count` field
4. **Frequency threshold:** Discard clusters appearing <5 times/hour (configurable); sub-threshold keywords written to Redis with 1-hour TTL for auto-expiry
5. **Publish:** Push surviving topics to NATS `clean_topics`

**RAM budget:** ≤30MB RSS. `sync.Pool` mandatory in text-parsing path.

---

### Module 3 — The Validator

**Role:** NATS subscriber on `clean_topics`. Validates search intent and trend growth; writes time-series data.

**Processing pipeline:**
1. **Google Autocomplete:** Confirm keyword has real-world search intent
2. **Google Trends Breakout gate:** Minimum **>100% growth in 7–30 days** (configurable threshold); hard gate — no exceptions
3. **VictoriaMetrics write:** Record keyword frequency as time-series with `trendsqueeze_keyword_freq{keyword, source}` metric
4. **Redis hot-keyword cache:** Write `hot:{keyword}` with 1-hour TTL on Breakout pass

**Degraded mode:** If Google Trends is blocked for >4 hours, transition to Autocomplete-only mode — `gt_slope = 0.0`, GT weight redistributed to remaining Scorer factors.

**Rate limits:**
- Google Trends: 30-second minimum between queries per keyword (via `time.Ticker`)
- On HTTP 429: 30-minute backoff; 4-hour block → degraded mode

---

### Module 4 — The Pre-LLM Scorer

**Role:** Gates LLM invocation. Computes a composite opportunity score and only forwards high-scoring keywords to the Brain.

**Composite score formula:**
```
Score = (GT_slope × 0.30) + (freq_velocity × 0.25) + (cross_source × 0.20) + (novelty × 0.15) + (recency × 0.10)
```
- Declining trend slope: apply -20% penalty before rounding
- Score rounded to 2 decimal places
- Default gate threshold: 0.65 (configurable at runtime via System Config — stored in Redis `config:scorer_threshold`)
- Keywords below threshold are discarded; above threshold are forwarded to Brain with full payload (keyword + 20 source posts)
- Degraded mode: GT_slope weight (0.30) redistributed proportionally when Validator is in Autocomplete-only mode

---

### Module 5 — The Brain

**Role:** LLM-powered business intelligence. Generates structured opportunity cards from validated keyword clusters.

**Input:** 1 validated keyword cluster + 20 most recent source posts (sent as LLM context)

**LLM providers:** Gemini Flash (default), OpenAI, Claude — runtime-switchable, no service restart required

**System prompt must include:** `"Return ONLY raw JSON. NO markdown, NO code fences."`

**Retry policy:**
```
Temperatures: [0.3, 0.5, 0.7] across 3 attempts
Min 2s delay between LLM calls (time.Ticker)
Discard keyword if all 3 retries produce invalid JSON
```

**Daily hard limit:** Configurable max LLM calls per calendar day — stops at limit, resumes at midnight UTC

**Strict JSON output contract:**
```json
{
  "core_problem": "string",
  "target_audience": "string",
  "business_insight": "string",
  "saas_ideas": ["string"],
  "content_angles": ["string"]
}
```

**Queue classification:** Cards classified as `"content"` (high gt_slope + recency) or `"product"` (high novelty + cross_source) based on scoring factors

**Heat badge:** `"red"` (score ≥0.80) | `"orange"` (0.65–0.79) | `"yellow"` (<0.65)

**SQLite persistence:** Written with `BEGIN IMMEDIATE` (exclusive lock); atomic — either complete card or nothing (NFR-D4); WAL mode enables concurrent API Gateway reads

---

### Module 6 — The API Gateway

**Role:** Go HTTP server (chi router). The sole external surface exposed to the dashboard. Reads from SQLite, Redis, VictoriaMetrics. Binds to Pi LAN IP only — not `0.0.0.0`.

**Base path:** `/api/v1/` — all endpoints versioned from day one

**All 18 endpoints:**

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/opportunities` | List cards — `?queue=content\|product&limit=50&offset=0` |
| `GET` | `/opportunities/:id` | Single card detail |
| `POST` | `/opportunities/:id/pin` | Pin card; captures trend-at-pin metadata (immutable) |
| `PATCH` | `/opportunities/:id/status` | Update lifecycle state |
| `POST` | `/opportunities/:id/note` | Add/update note on a card |
| `GET` | `/backlog` | List backlog cards with freshness data |
| `GET` | `/keywords` | Active keywords with composite scores |
| `GET` | `/metrics/trend` | VictoriaMetrics proxy — `?keyword=&start=&end=&step=3600` |
| `GET` | `/system/health` | Per-service health + pipeline freshness timestamps |
| `GET` | `/system/metrics` | Pipeline funnel metrics (scrape counts, filter rates, Brain retry rate) |
| `POST` | `/system/run` | Trigger manual pipeline run |
| `GET` | `/config` | System config (LLM keys masked, scorer threshold) |
| `PUT` | `/config` | Update config |
| `GET` | `/config/blacklist` | List stop-word blacklist terms |
| `POST` | `/config/blacklist` | Add term — returns impact preview |
| `DELETE` | `/config/blacklist/:term` | Remove term |
| `GET` | `/config/audit` | Config change audit log |
| `GET` | `/opportunities/stream` | SSE — streams new cards as Brain generates them |

**Response formats:**
- Success: direct resource body — `[{"id": "uuid", ...}]` — no wrapper object
- Errors: RFC 7807 — `{"type": "/errors/not-found", "title": "...", "status": 404, "detail": "..."}`
- All timestamps: Unix epoch `int64` — never ISO 8601 strings
- All JSON fields: `snake_case` — enforced by Go struct tags

---

## 5. Dashboard — React SPA

**Routes (TanStack Router file-based, `src/routes/`):**

| Route | Page | Key Features |
|---|---|---|
| `/` | Redirect | → `/opportunities` |
| `/opportunities` | Opportunity Discovery | Dual queue (Product/Content tabs), heat badges, elimination filter, card detail sheet, ECharts trend chart, SSE real-time cards |
| `/backlog` | Backlog & Decisions | Pinned cards, freshness decay, lifecycle states, notes, attribution |
| `/health` | System Health | Status per service, per-source freshness, pipeline funnel metrics, manual run trigger, run progress panel |
| `/config` | System Config | LLM API keys (masked), active provider selector, scorer threshold, stop-word blacklist editor with impact preview, config audit log |

**Persistent across all routes (`__root.tsx`):** Pipeline status dot (green/yellow/red) + tooltip — always visible, never requires navigation.

**Opportunity card lifecycle states:** `new → in_review → pinned → discuss → building → shipped → dismissed`  
Dismissed cards remain visible (never deleted).

**Dual queue sort logic:**
- **Content queue:** sorted by `(created_at DESC, gt_slope DESC)` — most recent + highest slope
- **Product queue:** sorted by `(novelty DESC, cross_source DESC, composite_score DESC)` — most novel + multi-source + highest scoring

**Elimination filter (default-on):** Hides cards where `saas_ideas[]` require third-party integrations, regulatory compliance, or marketplace approval. Per-card override available.

**SSE real-time updates:** `EventSource` connection to `/api/v1/opportunities/stream`. New cards injected via `queryClient.setQueryData` without full refetch. Keep-alive comment lines prevent proxy timeouts.

**Market Heatmap:** ECharts (lazy-loaded via `React.lazy`). Queries VictoriaMetrics via `/api/v1/metrics/trend?step=3600` for 1-hour resolution over 6 months (keeps response <50KB). Must render in <1.5 seconds.

---

## 6. Data Architecture

### Stores and Bindings

| Store | Role | Network binding |
|---|---|---|
| Redis | Stop-word blacklist (permanent Set) + hot-keyword TTL cache (1hr) | `127.0.0.1:6379` |
| SQLite WAL | Cards, backlog, config key-value, config audit log | `/opt/trendsqueeze/data/trendsqueeze.db` |
| VictoriaMetrics | Keyword frequency time-series (6-month retention) | `127.0.0.1:8428` |

### Redis Key Schema

- `blacklist` → Set (permanent stop-words)
- `hot:{keyword}` → String, 1-hour TTL (Validator writes; Sanitizer reads for frequency gating)
- `config:scorer_threshold` → String (configurable gate value)
- `config:active_provider` → String (active LLM provider name)

### SQLite Transaction Types

- Brain card writes: `BEGIN IMMEDIATE` (exclusive write lock, atomic)
- API Gateway reads: standard `BEGIN` (concurrent read allowed with WAL)
- Config audit log: written in **same transaction** as config change — never separate (NFR-D5)

### Opportunity Card Schema (SQLite + API)

```json
{
  "id": "uuid",
  "keyword": "string",
  "queue": "content | product",
  "composite_score": 0.85,
  "gt_slope": 1.43,
  "heat": "red | orange | yellow",
  "window_remaining_hours": 6,
  "trend_at_pin": { "composite_score": 0.85, "gt_slope": 1.43 },
  "status": "new | in_review | pinned | discuss | building | shipped | dismissed",
  "status_by": "duke | scobru",
  "status_at": 1715700000,
  "note": "string | null",
  "note_by": "string | null",
  "published_url": "string | null",
  "content_outcome": "hit | miss | null",
  "card": {
    "core_problem": "string",
    "target_audience": "string",
    "business_insight": "string",
    "saas_ideas": ["string"],
    "content_angles": ["string"]
  },
  "sources": ["hackernews", "reddit", "googlenews"],
  "created_at": 1715700000,
  "permalink": "/opportunities/uuid"
}
```

---

## 7. Security Requirements

- **API keys:** Stored in `/etc/trendsqueeze/{service}.env` — `chmod 600`, systemd `EnvironmentFile=`; never in logs, error messages, API responses, or unit files
- **Masked display:** System Config UI shows masked key only (`"sk-...xxxx"`) — full key never transmitted to browser
- **Network binding:** API Gateway binds to Pi LAN IP only. NATS, Redis, VictoriaMetrics bind to `127.0.0.1` only. pprof endpoints on `127.0.0.1:PORT+1` only.
- **GDPR (non-negotiable):** All usernames, user IDs, handles stripped at Sanitizer BEFORE publishing to `clean_topics`. No PII in: NATS clean_topics, VictoriaMetrics, Redis, SQLite.
- **Phase 1 authentication:** None — LAN-only, 3 internal users. Phase 2: HTTP Basic Auth at gateway level if exposed beyond LAN.

---

## 8. Non-Functional Requirements

### Performance

| Requirement | Target |
|---|---|
| Market Heatmap chart render | <1.5 seconds (VictoriaMetrics query to screen) |
| Opportunities page initial load | <2 seconds |
| Card actions (pin, note, status update) | <500ms round-trip |
| SSE connection establishment | <1 second; new cards delivered within 5 seconds of Brain write |
| API Gateway p99 latency | <100ms under 3 concurrent users |

### RAM Budgets (per service, steady state)

Pi spec: **8GB RAM**. TrendSqueeze total allocation: **≤2GB** — leaves ~6GB for OS and other projects running on the same Pi.

| Service | Max RSS |
|---|---|
| Scavenger | 100MB |
| Sanitizer | 60MB |
| Validator | 60MB |
| Brain | 200MB |
| API Gateway | 60MB |
| NATS | 50MB |
| VictoriaMetrics | 800MB |
| Redis | 200MB |
| **Total target** | **≤1.53GB (well within the 2GB TrendSqueeze allocation)** |

Note: With 8GB RAM the original `sync.Pool` and tight memory discipline is still good practice (keeps GC pressure low and goroutine stacks small under load), but is no longer a survival requirement. The `MemoryMax=` systemd guards are set to 1.5× the targets above to allow headroom without hard-killing a service on legitimate spikes.

### Reliability

- 48-hour continuous run on Raspberry Pi 4 (8GB RAM) without crash, OOM kill, or memory growth; total TrendSqueeze RSS stays within 2GB allocation
- Goroutine count per service stable within ±10% after first 10 minutes
- Per-source/service fault isolation — no single failure cascades
- systemd auto-restart within 10 seconds (`Restart=on-failure RestartSec=5s`)
- Full pipeline recovery within 2 minutes after any single service restart
- SQLite WAL mode — data survives Pi power failure

### Data Integrity

- Every card must have all fields populated at write time — no null fields (NFR-D1)
- `trend_at_pin` is immutable — captured once at pin time, never overwritten (NFR-D2)
- VictoriaMetrics data stored at `/opt/trendsqueeze/victoriametrics/` on the 64GB SD card; daily rsync backup; USB SSD recommended but not required (NFR-D3)
- Brain writes cards atomically — no partial records ever (NFR-D4)
- Config audit log written in same SQLite transaction as config change (NFR-D5)

### Integration Resilience

- Per-source error isolation in Scavenger (NFR-I1)
- Google Trends backoff: 30s base, 4hr max before Autocomplete-only degraded mode (NFR-I2)
- Minimum 2-second delay between consecutive LLM API calls (NFR-I3)
- Configurable daily LLM call hard limit; resumes at midnight UTC (NFR-I4)
- 30-second explicit timeout on all external HTTP calls (NFR-I5)

---

## 9. Deployment Architecture

### Overview

| Component | Where it runs | Notes |
|---|---|---|
| Go pipeline (5 services) | Raspberry Pi 4 (8GB) | systemd, always-on |
| API Gateway | Raspberry Pi 4 | Binds to Pi LAN IP |
| React dashboard | Cloudflare Pages | Free tier, CDN-served static SPA |
| NATS, Redis, VictoriaMetrics | Raspberry Pi 4 | `127.0.0.1` only |

### Frontend — Cloudflare Pages

The React SPA is built as static files and deployed to Cloudflare Pages. This eliminates any storage, CPU, or RAM cost on the Pi for serving the frontend.

**Build and deploy:**
```bash
cd trendsqueeze-dashboard
VITE_API_URL=http://192.168.1.x:8080 pnpm run build   # replace with Pi LAN IP
npx wrangler pages deploy dist/ --project-name trendsqueeze
```

**`VITE_API_URL` environment variable** must be set at build time so the SPA knows where to reach the API Gateway. Set this in Cloudflare Pages environment variables for the production build, or in `.env.production` locally.

```typescript
// src/lib/api.ts
const API_BASE = import.meta.env.VITE_API_URL ?? 'http://localhost:8080'
```

**Vite dev proxy** (development only — not used in production builds):
```typescript
// vite.config.ts — proxy applies in `vite dev` only
server: { proxy: { '/api': { target: 'http://localhost:8080', changeOrigin: true } } }
```

**Access model:** Dashboard is accessible from any browser (Cloudflare CDN). API calls go to the Pi LAN IP — so the dashboard is fully functional only when the browser is on the same LAN as the Pi. This is acceptable for a solo internal tool. If remote access is needed, add Cloudflare Tunnel (see below).

**Optional — Cloudflare Tunnel for remote access:**
```bash
# On Pi — exposes API Gateway securely without port forwarding
cloudflared tunnel create trendsqueeze
cloudflared tunnel route dns trendsqueeze api.yourdomain.com
# Then set VITE_API_URL=https://api.yourdomain.com at Cloudflare Pages build time
```

### API Gateway — CORS Configuration

Since the frontend (Cloudflare Pages) and API (Pi LAN) are different origins, the API Gateway must serve CORS headers.

```go
// In gateway setup (chi middleware)
import "github.com/go-chi/cors"

r.Use(cors.Handler(cors.Options{
    AllowedOrigins: []string{
        "https://trendsqueeze.pages.dev",  // Cloudflare Pages URL
        "http://localhost:5173",           // local dev (Vite)
    },
    AllowedMethods: []string{"GET", "POST", "PATCH", "PUT", "DELETE", "OPTIONS"},
    AllowedHeaders: []string{"Content-Type"},
    MaxAge:         300,
}))
```

Set the allowed origin in config (not hardcoded) so it can be updated without a rebuild.

### Systemd Startup Order (mandatory — enforced by `After=` and `Requires=`)

```
NATS → Redis → VictoriaMetrics
  → trendsqueeze-sanitizer   (subscribes raw_social_posts FIRST)
  → trendsqueeze-scavenger   (publishes raw_social_posts)
  → trendsqueeze-validator
  → trendsqueeze-brain
  → trendsqueeze-gateway
```

Each service: `Restart=on-failure`, `RestartSec=5s`, `MemoryMax=` at 1.5× the RAM budget target (headroom without hard-killing), `EnvironmentFile=/etc/trendsqueeze/{service}.env`

### Cross-Compilation (from dev machine to Pi)

```bash
CGO_ENABLED=0 GOARCH=arm64 GOOS=linux go build -o dist/ ./cmd/...
rsync -avz dist/ pi@raspberrypi:/opt/trendsqueeze/bin/
ssh pi "sudo systemctl restart 'trendsqueeze-*.service'"
```

### Pi Storage Layout

```
/opt/trendsqueeze/bin/          # compiled Go binaries
/opt/trendsqueeze/data/         # trendsqueeze.db (SQLite WAL)
/opt/trendsqueeze/victoriametrics/  # VM data (on 64GB SD card — sufficient)
/opt/trendsqueeze/backups/      # daily rsync target (7-day retention)
/etc/trendsqueeze/*.env         # API key files (chmod 600)
```

**Storage note:** With a 64GB SD card, VictoriaMetrics data (~1–2GB for 6-month history) fits comfortably without a USB SSD. A USB SSD is no longer required but remains recommended for long-term production use — SD cards have limited write endurance under continuous VictoriaMetrics ingestion. If the Pi runs 24/7 for months, consider mounting VictoriaMetrics data on a USB drive to extend SD card lifespan.

---

## 10. Acceptance Criteria

| # | Criterion | Target |
|---|---|---|
| AC1 | Go pipeline runs continuously on Pi (8GB, ≤2GB TrendSqueeze budget) | 48 hours, zero OOM kills, zero crashes, no memory growth |
| AC2 | Per-service RAM budgets | All services within NFR budgets at 24h and 48h |
| AC3 | Goroutine count stability | Within ±10% after first hour, stable at 48h |
| AC4 | Auto-purge of low-signal keywords | Keywords <5/hour auto-expired via Redis TTL — no manual curation |
| AC5 | AI JSON validity rate | >90% valid JSON on first attempt; 3-retry mechanism handles remainder |
| AC6 | Dashboard chart render | Market Heatmap renders <1.5 seconds from VictoriaMetrics query to screen |
| AC7 | Cards generated per week | ≥5 validated opportunity cards delivered during 48-hour acceptance window |
| AC8 | Scorer gate effectiveness | LLM invoked on <20% of Breakout keywords (scorer is filtering effectively) |
| AC9 | Pipeline recovery | Any single service restart → full function restored within 2 minutes |
| AC10 | Audit trail integrity | Every System Config change appears in audit log before API returns 200 |

---

## 11. Implementation Epics Summary

Detailed stories in `_bmad-output/planning-artifacts/epics.md`.

| # | Epic | Stories | Owner |
|---|---|---|---|
| 1 | Project Foundation & Local Dev | 3 | Duke |
| 2 | Data Ingestion & Signal Filtering | 5 | Duke |
| 3 | Trend Validation & Composite Scoring | 4 | Duke |
| 4 | AI Brain & Card Generation | 3 | Duke |
| 5 | Opportunity Discovery Dashboard | 6 | Duke |
| 6 | Backlog & Decision Tracking | 5 | Duke |
| 7 | Pipeline Operations & System Admin | 8 | Duke |
| 8 | Production Deployment & 48-Hour Acceptance | 4 | Duke |
| **Total** | | **38 stories** | |

---

## 12. Out of Scope — Phase 1

- Twitter/X (no free API tier since 2023)
- Vietnamese market sources: VOZ, Viblo, Spiderum, Facebook Groups (Phase 2)
- IndieHackers scraping (Phase 2 evaluation)
- Multi-user access with per-user backlog (Phase 2)
- Cloud deployment (Pi validation first)
- Mobile interface
- NATS JetStream / durable message persistence (dropped batches on crash accepted)
- Slack webhook for "Discuss" flag notifications (Phase 1.5)
- HTTP authentication (Phase 2, if exposed beyond LAN)
