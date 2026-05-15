---
project_name: 'TrendSqueeze'
date: '2026-05-15'
updated: '2026-05-15'
sections_completed: ['technology_stack', 'go_rules', 'nats_rules', 'api_format', 'react_rules', 'security', 'llm_rules', 'structure', 'testing', 'deployment']
status: 'complete'
rule_count: 44
optimized_for_llm: true
pi_ram: '8GB'
pi_storage: '64GB SD card'
frontend_hosting: 'Cloudflare Pages'
---

# Project Context for AI Agents

Critical rules Claude Code must follow when implementing TrendSqueeze.
Focus on unobvious details — standard language patterns are assumed known.

---

## Technology Stack

**Backend (Go monorepo — `github.com/team/trendsqueeze`):**
- Go 1.24+, 5 services: scavenger, sanitizer, validator, brain, gateway
- NATS Core (NOT JetStream) — 2 subjects: `raw_social_posts`, `clean_topics`
- Redis — stop-word blacklist (permanent Set) + hot-keyword TTL cache (1hr)
- VictoriaMetrics — keyword time-series, ARM64 Pi build
- SQLite WAL — `modernc.org/sqlite` (pure Go, no CGO) — cards, backlog, config, audit
- `github.com/go-chi/chi/v5` — HTTP router for gateway
- `github.com/go-chi/cors` — CORS middleware (required: frontend on Cloudflare Pages)
- `github.com/rs/zerolog` — structured JSON logging, all services
- `github.com/google/generative-ai-go` — Gemini SDK (default LLM)

**Pi hardware:** 8GB RAM / 64GB SD card. TrendSqueeze total RSS budget: **≤2GB** (leaves ~6GB for OS + other projects).
**Service RAM targets:** Scavenger 100MB, Sanitizer 60MB, Validator 60MB, Brain 200MB, Gateway 60MB, VictoriaMetrics 800MB, Redis 200MB, NATS 50MB → total ~1.53GB.
**MemoryMax in systemd:** Set to 1.5× each target (headroom without hard-killing on spikes).

**Frontend (Vite + React 19 — `trendsqueeze-dashboard/`):**
- Vite + React 19 + TypeScript strict
- Tailwind CSS v4 + shadcn/ui (Vite installation)
- TanStack Router v1 (file-based, `src/routes/`)
- TanStack Query v5 — server state only
- Zustand — UI state only
- ECharts + echarts-for-react — market heatmap (lazy-loaded)

---

## Go — Critical Rules

**SQLite driver:**
- ALWAYS use `modernc.org/sqlite` — NEVER `github.com/mattn/go-sqlite3`
- Reason: go-sqlite3 requires CGO which breaks cross-compilation for Pi ARM64

**Context propagation — mandatory on ALL I/O functions:**
```go
// ✅ correct
func (s *Store) PinCard(ctx context.Context, id string) error

// ❌ will cause hangs on network/DB timeout
func (s *Store) PinCard(id string) error
```

**Error wrapping — always include function name:**
```go
// ✅ correct
return fmt.Errorf("PinCard: %w", err)

// ❌ loses call chain context
return err
```

**Logging — zerolog only, structured fields:**
```go
// ✅ correct
log.Error().Err(err).Str("keyword", kw).Msg("fetchTrends failed")

// ❌ never in production paths
fmt.Printf("error: %v\n", err)
```

**Memory — sync.Pool in text-parsing paths (Scavenger, Sanitizer):**
```go
pool := &sync.Pool{New: func() any { return new(bytes.Buffer) }}
buf := pool.Get().(*bytes.Buffer)
buf.Reset() // MUST reset before use — pool objects may be dirty
defer pool.Put(buf)
```

**Rate limiting — time.Ticker, not time.Sleep:**
```go
// ✅ consistent cadence regardless of handler duration
ticker := time.NewTicker(2 * time.Second)
for range ticker.C { ... }

// ❌ compounds with handler time, creates drift
time.Sleep(2 * time.Second)
```

**HTTP client timeouts — all external calls:**
```go
client := &http.Client{Timeout: 30 * time.Second}
// Never use http.DefaultClient (no timeout = hangs forever on Pi)
```

**SQLite transaction types:**
- Brain card writes: `BEGIN IMMEDIATE` (exclusive write lock, atomic)
- Gateway reads: standard `BEGIN` (concurrent read with WAL)
- Config audit log: written in same transaction as config change (NFR-D5)

---

## NATS — Critical Rules

**Startup order enforced by systemd — DO NOT change:**
```
Sanitizer subscribes to raw_social_posts BEFORE Scavenger starts publishing
```

**NATS message envelope — exact schema for both subjects:**
```json
{
  "batch_id": "uuid",
  "source": "hackernews | reddit | googlenews",
  "collected_at": 1715700000,
  "posts": [{ "text": "string", "timestamp": 1715700000 }]
}
```
- `posts[].text` contains content ONLY — NO author, username, or user ID fields ever
- GDPR: usernames stripped at Sanitizer before publishing to `clean_topics`

---

## API & Data Format — Critical Rules

**All JSON fields: `snake_case` — enforced by Go struct tags:**
```go
type OpportunityCard struct {
    CompositeScore float64 `json:"composite_score"` // ✅
    CreatedAt      int64   `json:"created_at"`       // ✅
}
```

**Timestamps: Unix epoch `int64` everywhere** — never ISO 8601 strings in API or DB.
Frontend formats for display only: `new Date(ts * 1000).toLocaleString()`

**API responses: direct resource body — no wrapper:**
```json
[{"id": "uuid", "composite_score": 0.85}]
```
Never: `{"data": [...], "status": "ok"}`

**Errors: RFC 7807 format:**
```json
{"type": "/errors/not-found", "title": "Resource not found", "status": 404, "detail": "Card uuid not found"}
```

**Composite score: `float64` rounded to 2 decimal places** in storage and responses.

**Base path: `/api/v1/`** — all 18 endpoints versioned from day one.

---

## React / Frontend — Critical Rules

**TypeScript interfaces: mirror API `snake_case` — no client-side transform:**
```typescript
// ✅ correct — matches API response directly
interface OpportunityCard {
  composite_score: number;
  created_at: number;
}
// ❌ never camelCase here — breaks API contract traceability
```

**Loading state: TanStack Query `isLoading` only:**
```typescript
const { data: cards = [], isLoading } = useQuery({ ... })
if (isLoading) return <CardSkeleton />
// ❌ never: const [loading, setLoading] = useState(false)
```

**State separation — strict:**
- TanStack Query: ALL server data (cards, health, config, metrics)
- Zustand `useUIStore`: ONLY UI state (active queue tab, expanded card ID, filter toggle)
- NEVER put API response data into Zustand

**ECharts: MUST be lazy-loaded:**
```typescript
// ✅ required — ECharts is ~1MB, must not block initial render
const TrendChart = React.lazy(() => import('./trend-chart'))
// ❌ never: import ReactECharts from 'echarts-for-react' at top-level
```

**shadcn/ui: use for ALL interactive elements:**
```tsx
import { Button } from '@/components/ui/button'
// ❌ never raw <button> or <input> for interactive UI
```

**SSE → TanStack Query cache injection:**
```typescript
// In useSSEStream.ts — inject new card without full refetch
queryClient.setQueryData<OpportunityCard[]>(
  ['opportunities', activeQueue],
  (old) => old ? [newCard, ...old] : [newCard]
)
```

**TanStack Router navigation:**
```typescript
import { useNavigate, Link } from '@tanstack/react-router'
// ❌ never window.location or window.history directly
```

---

## Security — Critical Rules

**API keys:**
- Stored in `/etc/trendsqueeze/{service}.env` — chmod 600, systemd `EnvironmentFile=`
- NEVER log key value — log provider name only: `log.Info().Str("provider", "gemini")`
- NEVER return full key in API response — System Config UI shows masked value only

**Network binding:**
- API Gateway: binds to Pi LAN IP — NOT `0.0.0.0`
- NATS, Redis, VictoriaMetrics: `127.0.0.1` only
- pprof: `127.0.0.1:PORT+1` only — never LAN-accessible

**GDPR — enforced at Sanitizer (non-negotiable):**
- Strip all usernames/user IDs/handles BEFORE publishing to `clean_topics`
- No PII in: NATS `clean_topics`, VictoriaMetrics, Redis hot-keyword cache, SQLite

---

## LLM / Brain — Critical Rules

**Retry with temperature escalation:**
```go
temps := []float32{0.3, 0.5, 0.7}
for attempt := 0; attempt < 3; attempt++ {
    result, err := callLLM(ctx, prompt, temps[attempt])
    if err == nil && isValidJSON(result) { break }
    if attempt < 2 { time.Sleep(time.Duration(attempt+1) * 2 * time.Second) }
}
```

**Inter-call delay: minimum 2 seconds** between LLM calls — use `time.Ticker`.

**Daily hard limit** in brain.go — stop calls when reached, resume at midnight.

**System prompt must include:** `"Return ONLY raw JSON. NO markdown, NO code fences."`
Gemini wraps output in ```json fences after model updates — this prevents it.

---

## Project Structure — Key Rules

**Go `main.go` contains wiring only — no business logic:**
```go
func main() {
    cfg := config.Load()
    svc := brain.NewService(cfg)
    svc.Run(context.Background())
}
```

**React: co-locate `-components/` inside route directory:**
```
src/routes/opportunities/
  index.tsx            ← data fetching + layout
  -components/
    opportunity-card.tsx
    heat-badge.tsx
```

**Shared React components** (across routes): `src/components/`
**Shared Go code** (across services): `internal/`

**File naming:**
- Go: `snake_case.go` (`rate_limiter.go`, `llm_provider.go`)
- React: `kebab-case.tsx` (`opportunity-card.tsx`, `trend-chart.tsx`)

---

## Testing

- Go: `_test.go` co-located with source (`internal/store/cards_test.go`)
- React: Vitest (NOT Jest) — `*.test.tsx` co-located with component
- SQLite in tests: use `file::memory:?cache=shared` — no mocking

---

## Deployment

**Cross-compile for Pi ARM64:**
```bash
CGO_ENABLED=0 GOARCH=arm64 GOOS=linux go build -o dist/ ./cmd/...
```

**Systemd startup order (mandatory):**
```
NATS → Redis → VictoriaMetrics → sanitizer → scavenger → validator → brain → gateway
```

**Frontend — Cloudflare Pages (NOT served from Pi):**
```bash
# Build with Pi LAN IP (or Cloudflare Tunnel URL if remote access needed)
VITE_API_URL=http://192.168.1.x:8080 pnpm run build
npx wrangler pages deploy dist/ --project-name trendsqueeze
```

**API Gateway CORS — mandatory (frontend is cross-origin on Cloudflare):**
```go
// Must be added before any route registration
r.Use(cors.Handler(cors.Options{
    AllowedOrigins: []string{cfg.FrontendOrigin, "http://localhost:5173"},
    AllowedMethods: []string{"GET", "POST", "PATCH", "PUT", "DELETE", "OPTIONS"},
    AllowedHeaders: []string{"Content-Type"},
    MaxAge:         300,
}))
```
`cfg.FrontendOrigin` comes from `EnvironmentFile` — never hardcoded.

**Vite dev proxy** (`vite.config.ts`) — development only, not used in production:
```typescript
server: { proxy: { '/api': { target: 'http://localhost:8080', changeOrigin: true } } }
```

**VictoriaMetrics storage:** `/opt/trendsqueeze/victoriametrics/` on SD card (64GB is sufficient for 6-month retention ~1-2GB). USB SSD optional but recommended for write endurance if running 24/7 long-term.

---

## Usage Guidelines

**For AI Agents:**
- Read this file before implementing any code in TrendSqueeze
- Follow ALL rules exactly — every rule exists because the default would break something (CGO on Pi, context hangs, PII leak, etc.)
- When in doubt, prefer the more restrictive option
- Update this file if new patterns emerge during implementation

**For Humans:**
- Keep this file lean and focused on agent needs — no obvious boilerplate
- Update when technology stack changes or new patterns are established
- The `sections_completed` frontmatter array tracks what's been captured

*Last Updated: 2026-05-15*
