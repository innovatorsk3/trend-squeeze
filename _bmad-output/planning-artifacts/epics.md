---
stepsCompleted: ["step-01-validate-prerequisites", "step-02-design-epics", "step-03-create-stories", "step-04-final-validation"]
inputDocuments:
  - "_bmad-output/planning-artifacts/prd.md"
  - "_bmad-output/planning-artifacts/architecture.md"
---

# TrendSqueeze - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for TrendSqueeze, decomposing the requirements from the PRD and Architecture into implementable stories.

## Requirements Inventory

### Functional Requirements

**Data Collection**
- FR1: System can collect posts from Hacker News via its official public API on a scheduled basis
- FR2: System can collect posts from Reddit via the public JSON API, with graceful degradation when Reddit is unavailable or rate-limited
- FR3: System can collect posts from Google News RSS feeds on a scheduled basis
- FR4: System can batch collected posts into groups before passing them downstream, flushing a batch after a configurable post count OR time limit, whichever comes first
- FR5: System can continue collecting from remaining sources when any individual source fails or is rate-limited, without halting the collection cycle

**Signal Filtering & Deduplication**
- FR6: System can filter posts against a configurable stop-word blacklist before processing
- FR7: System can collapse near-duplicate posts into a single record with an occurrence count field
- FR8: System can discard post clusters that appear fewer than a configurable number of times per hour
- FR9: System can automatically expire sub-threshold keyword data after a configurable time period without manual intervention
- FR10: System can strip all user identity metadata (usernames, user IDs, account handles) from posts before any downstream processing or storage

**Trend Validation & Scoring**
- FR11: System can validate keyword search intent by querying Google Autocomplete
- FR12: System can measure keyword trend growth by querying Google Trends, with exponential backoff when rate-limited
- FR13: System can reject keywords that do not meet a configurable minimum trend growth threshold within a configurable time window
- FR14: System can fall back to Autocomplete-only validation when Google Trends is unavailable, with reduced scoring weight for the trend slope factor
- FR15: System can record keyword frequency and trend data as time-series measurements with timestamp and source metadata
- FR16: System can compute a composite opportunity score per keyword from multiple weighted signals (trend slope, frequency velocity, cross-source presence, novelty, recency)
- FR17: System can penalize keywords with a declining trend slope in the composite score calculation
- FR18: System can gate AI invocation to keywords that exceed a configurable composite score threshold

**AI Opportunity Analysis**
- FR19: System can generate a structured business opportunity card from a validated keyword cluster and a sample of its source posts
- FR20: System can enforce a strict JSON output schema on all AI-generated cards (core_problem, target_audience, business_insight, saas_ideas[], content_angles[])
- FR21: System can retry AI generation up to 3 times with varying parameters when output schema validation fails, and discard the result if all retries fail
- FR22: System can route AI generation requests to any of multiple supported LLM providers based on runtime configuration
- FR23: System can classify each generated card into a Content queue or Product queue based on scoring factors
- FR24: System can persist opportunity cards with keyword, composite score, trend slope, source list, queue classification, and creation timestamp

**Opportunity Discovery**
- FR25: Team member can browse opportunity cards in a Content queue ordered by recency and trend slope peak
- FR26: Team member can browse opportunity cards in a Product queue ordered by novelty, cross-source signal strength, and monetization proximity
- FR27: Team member can view a visual urgency indicator per card that reflects the card's current trend trajectory (rising, peak, declining)
- FR28: Team member can view an estimated time remaining before a content opportunity window closes, derived from the current slope decline rate
- FR29: Team member can read the full structured content of an opportunity card including all output fields
- FR30: Team member can view a trend trajectory chart per card showing historical keyword frequency over a configurable time range
- FR31: Team member can filter the opportunity queue to hide cards whose SaaS ideas require third-party integrations, regulatory compliance, or marketplace approval
- FR32: Team member can toggle the elimination filter per-card to temporarily reveal filtered content
- FR33: Team member can share a direct permalink to any opportunity card
- FR34: System can mark an opportunity card as being actively reviewed when a team member opens it, and display that status to other team members

**Backlog & Decision Tracking**
- FR35: Team member can save an opportunity card to a shared team backlog
- FR36: System can record the trend score and slope at the moment a card is saved to the backlog
- FR37: Team member can view the current trend state of a backlog card compared to its state when it was saved
- FR38: Team member can add a text note to any opportunity card
- FR39: Team member can update the lifecycle status of a backlog card across defined states (Pinned, Discuss, Building, Shipped, Dismissed)
- FR40: System can record and display the user and timestamp for each card action (save, status change, note)
- FR41: Dismissed cards remain visible to all team members rather than being permanently deleted
- FR42: Team member can tag a published content piece to its source opportunity card and record the content outcome

**Pipeline Monitoring**
- FR43: System can display a persistent real-time indicator of overall pipeline health visible on the main dashboard without requiring navigation
- FR44: Team member can view the detailed health status of each pipeline service including last successful operation timestamp
- FR45: Team member can view the last successful data collection timestamp per source
- FR46: Team member can view the pipeline processing funnel showing throughput at each stage (collection → filtering → validation → scoring → AI generation)
- FR47: Team member can view the AI generation retry failure rate as a monitored metric
- FR48: Team member can view weekly opportunity card generation volume compared to the ≥5/week target
- FR49: Team member can trigger a manual pipeline run on demand
- FR50: System can display a diagnostic message in an empty opportunity queue that distinguishes between a successful pipeline run with no qualifying signals versus a pipeline error

**System Administration**
- FR51: Administrator can add terms to the stop-word blacklist, with the change taking effect in the next processing cycle
- FR52: System can display the estimated reduction in daily card volume before a stop-word term is committed
- FR53: Administrator can remove terms from the stop-word blacklist
- FR54: Administrator can view a chronological log of all configuration changes with timestamps and user attribution
- FR55: Administrator can configure and store API credentials for each supported LLM provider
- FR56: Administrator can switch the active LLM provider at runtime without service restart
- FR57: Administrator can configure the composite score threshold that determines when AI analysis is invoked
- FR58: System can display a first-run setup checklist until all required service integrations are confirmed active
- FR59: System can display real-time progress of a manual pipeline run with per-stage status

### NonFunctional Requirements

**Performance**
- NFR-P1: Market Heatmap trend chart renders within 1.5 seconds from VictoriaMetrics query to screen, at desktop resolution with 6 months of daily-resolution data
- NFR-P2: Opportunities page reaches interactive state within 2 seconds of navigation, including initial card list fetch
- NFR-P3: All card actions (pin, note, status update) complete within 500ms round-trip from user action to confirmed UI update
- NFR-P4: SSE stream establishes connection within 1 second of dashboard load; new cards delivered within 5 seconds of Brain writing to SQLite
- NFR-P5: Go pipeline services operate within RAM budgets at steady state: Scavenger ≤50MB, Sanitizer ≤30MB, Validator ≤30MB, Brain ≤50MB, API Gateway ≤30MB
- NFR-P6: VictoriaMetrics must not exceed 500MB RSS; Redis must not exceed 100MB RSS under TrendSqueeze workload
- NFR-P7: Go API Gateway serves dashboard requests at <100ms p99 latency under 3 concurrent users

**Reliability**
- NFR-R1: Full pipeline runs continuously for 48 hours on Raspberry Pi 4 (2GB RAM) without crash, OOM kill, or detectable memory growth trend
- NFR-R2: Goroutine count per Go service remains stable within ±10% after first 10 minutes of operation — no unbounded growth over 48 hours
- NFR-R3: Each pipeline stage handles upstream unavailability without crashing: Scavenger continues without Reddit; Validator continues without Google Trends (degraded scoring); Brain logs LLM failures without exiting
- NFR-R4: All Go services restart automatically within 10 seconds of a crash via systemd Restart=on-failure RestartSec=5s
- NFR-R5: Pipeline recovers full function within 2 minutes after any single service restart without manual intervention
- NFR-R6: SQLite-backed data survives Pi power failure without corruption — WAL mode enabled on all SQLite databases

**Security**
- NFR-S1: LLM API keys stored in environment files with chmod 600; keys never appear in logs, error messages, API responses, or opportunity card data
- NFR-S2: All user identity metadata (usernames, user IDs, handles) stripped at Sanitizer stage — none may be present in NATS clean_topics, VictoriaMetrics, Redis hot-keyword cache, or SQLite
- NFR-S3: Go API Gateway binds to Pi LAN interface only in Phase 1; NATS, Redis, and VictoriaMetrics bind exclusively to 127.0.0.1
- NFR-S4: System Config page displays LLM API keys in masked form only — keys never transmitted to browser in full
- NFR-S5: pprof debug endpoints bind to 127.0.0.1 only — not accessible from LAN

**Data Integrity**
- NFR-D1: Every opportunity card persisted to SQLite must include: keyword, composite score, trend slope, queue classification, source list, and creation timestamp — no field may be null
- NFR-D2: Trend-at-pin value captured at backlog save time is immutable — reflects state at pin time regardless of subsequent trend changes
- NFR-D3: VictoriaMetrics data stored on USB SSD (not Pi SD card); daily rsync backup configured before 48-hour acceptance test
- NFR-D4: Brain module writes opportunity cards atomically to SQLite — either the complete card is written or nothing (no partial records on retry failure)
- NFR-D5: All configuration changes are recorded in the Config Audit Log before the API returns a success response

**Integration Resilience**
- NFR-I1: Per-source error isolation in Scavenger — failure in any single source does not delay or block data collection from remaining sources in the same cycle
- NFR-I2: Validator implements exponential backoff for Google Trends rate limiting: 30-second base delay, 4-hour maximum before triggering Autocomplete-only degraded mode
- NFR-I3: Brain enforces minimum 2-second delay between consecutive LLM API calls regardless of queued keyword count
- NFR-I4: A configurable hard daily LLM call limit is enforced by Brain — when reached, LLM invocation stops for the calendar day and resumes at midnight
- NFR-I5: All external HTTP calls from pipeline services have an explicit 30-second timeout — no pipeline service may block indefinitely on an external call

### Additional Requirements

**From Architecture — Foundation & Setup:**
- Go monorepo initialized as `github.com/team/trendsqueeze` with single `go.mod` and `cmd/` + `internal/` layout
- Vite React 19 + TypeScript SPA initialized as `trendsqueeze-dashboard/` with Tailwind v4, shadcn/ui, TanStack Router, TanStack Query, Zustand, ECharts
- `internal/models` package defines shared data contracts (OpportunityCard, Batch, SystemHealth) before any service is built
- Docker-compose for local dev: NATS + Redis + VictoriaMetrics — all bind to 127.0.0.1 for parity with Pi deployment

**From Architecture — Go Patterns (all services):**
- `modernc.org/sqlite` (pure-Go, no CGO) — not `github.com/mattn/go-sqlite3`
- `github.com/go-chi/chi/v5` router for API Gateway
- `github.com/rs/zerolog` structured JSON logging in all 5 services
- `sync.Pool` with mandatory `Reset()` before use in Scavenger + Sanitizer text-parsing paths
- `time.Ticker` for all rate limiting (never `time.Sleep`)
- pprof endpoint on `127.0.0.1:PORT+1` per service, with Makefile SSH-tunnel targets
- All I/O functions take `context.Context` as first parameter
- Error wrapping: `fmt.Errorf("FuncName: %w", err)` pattern throughout

**From Architecture — Deployment:**
- Systemd services with `Restart=on-failure`, `RestartSec=5s`, `MemoryMax=` per service, `EnvironmentFile=` for API keys
- Systemd startup ordering enforced: NATS → Redis → VictoriaMetrics → sanitizer → scavenger → validator → brain → gateway
- Makefile deploy target: `GOARCH=arm64 GOOS=linux go build` + `rsync` to Pi + `systemctl restart`
- Pi storage layout: binaries at `/opt/trendsqueeze/bin/`, SQLite at `/opt/trendsqueeze/data/`, VictoriaMetrics on USB SSD at `/mnt/ssd/`
- 48-hour acceptance test as explicit delivery milestone before Phase 2

**From Architecture — Frontend Patterns:**
- TanStack Router file-based routing in `src/routes/` — 5 routes with type-safe navigation
- Route-colocated components in `-components/` subdirectories (e.g., `src/routes/opportunities/-components/`)
- ECharts heatmap must be lazy-loaded via `React.lazy` + `Suspense` (≈1MB, must not block initial render)
- SSE handled in `useSSEStream.ts` hook — injects new cards via `queryClient.setQueryData` without triggering full refetch
- Health + metrics polled at 30-second intervals via TanStack Query `refetchInterval`
- `useUIStore` (Zustand) manages: active queue tab, elimination filter toggle, expanded card ID — no server data in Zustand
- Vite dev proxy: `/api` → `localhost:8080` in `vite.config.ts` — no CORS headers needed

**From Architecture — Data:**
- SQLite WAL mode on all databases; Brain writes with `BEGIN IMMEDIATE`; Gateway reads with standard `BEGIN`
- Config audit log written in same transaction as config change (NFR-D5 implementation detail)
- VictoriaMetrics queries use `step=3600` for 6-month range — keeps response under 50KB, achieves 1.5s render target
- Redis key schema: `blacklist` (Set), `hot:{keyword}` (String, 1hr TTL), `config:scorer_threshold` (String)
- NATS message envelope: `{batch_id, source, collected_at, posts:[{text, timestamp}]}` — no author/username fields ever

### UX Design Requirements

No UX Design document exists for Phase 1. Dashboard design is derived directly from the 7 user journeys in the PRD.

### FR Coverage Map

- FR1: Epic 2 — Scavenger collects from Hacker News Firebase API
- FR2: Epic 2 — Scavenger collects from Reddit with graceful degradation
- FR3: Epic 2 — Scavenger collects from Google News RSS
- FR4: Epic 2 — Scavenger batches posts (500 OR 30-min flush)
- FR5: Epic 2 — Scavenger isolates per-source failures
- FR6: Epic 2 — Sanitizer filters against Redis stop-word blacklist
- FR7: Epic 2 — Sanitizer deduplicates near-duplicate posts with count field
- FR8: Epic 2 — Sanitizer discards post clusters below frequency threshold
- FR9: Epic 2 — Sanitizer auto-expires sub-threshold keywords via Redis TTL
- FR10: Epic 2 — Sanitizer strips all user identity metadata (GDPR boundary)
- FR11: Epic 3 — Validator queries Google Autocomplete for search intent
- FR12: Epic 3 — Validator measures trend growth via Google Trends with backoff
- FR13: Epic 3 — Validator rejects keywords below Breakout growth threshold
- FR14: Epic 3 — Validator degrades to Autocomplete-only when Trends blocked
- FR15: Epic 3 — Validator writes keyword time-series to VictoriaMetrics
- FR16: Epic 3 — Scorer computes composite score (5 weighted factors)
- FR17: Epic 3 — Scorer penalizes declining trend slope
- FR18: Epic 3 — Scorer gates LLM invocation by score threshold
- FR19: Epic 4 — Brain generates structured opportunity card from keyword + 20 posts
- FR20: Epic 4 — Brain enforces strict JSON output schema on all LLM calls
- FR21: Epic 4 — Brain retries up to 3 times with temperature escalation; discards on failure
- FR22: Epic 4 — Brain routes to any configured LLM provider at runtime
- FR23: Epic 4 — Brain classifies each card into Content or Product queue
- FR24: Epic 4 — Brain persists cards to SQLite with all required fields
- FR25: Epic 5 — Dashboard shows Content queue sorted by recency + slope peak
- FR26: Epic 5 — Dashboard shows Product queue sorted by novelty + cross-source + monetization
- FR27: Epic 5 — Cards display heat badge (red/orange/yellow) reflecting trend trajectory
- FR28: Epic 5 — Cards display slope-derived content window estimate (hours remaining)
- FR29: Epic 5 — Card detail view shows all structured fields (core_problem, saas_ideas[], etc.)
- FR30: Epic 5 — Card detail includes ECharts trend trajectory chart from VictoriaMetrics
- FR31: Epic 5 — Elimination filter hides cards requiring integrations/compliance/marketplace
- FR32: Epic 5 — Per-card toggle reveals filtered content temporarily
- FR33: Epic 5 — Every card has a shareable permalink
- FR34: Epic 5 — System marks card "In Review" when opened; shows to other team members
- FR35: Epic 6 — Team member pins card to shared backlog
- FR36: Epic 6 — System captures trend score and slope at pin time (immutable)
- FR37: Epic 6 — Backlog shows freshness decay (current vs. pinned-at score/badge)
- FR38: Epic 6 — Team member adds text note to any card
- FR39: Epic 6 — Team member updates lifecycle state (Pinned→Discuss→Building→Shipped→Dismissed)
- FR40: Epic 6 — System records user + timestamp for every card action
- FR41: Epic 6 — Dismissed cards remain visible (not deleted)
- FR42: Epic 6 — Team member tags published content to source card and records outcome
- FR43: Epic 7 — Persistent pipeline status dot on dashboard (green/yellow/red + tooltip)
- FR44: Epic 7 — System Health page shows per-service status + last-seen timestamps
- FR45: Epic 7 — System Health page shows last successful batch per source
- FR46: Epic 7 — Pipeline Metrics shows funnel throughput (collection→filtering→validation→scoring→AI)
- FR47: Epic 7 — Pipeline Metrics shows Brain retry failure rate (warning when >10%)
- FR48: Epic 7 — Pipeline Metrics shows weekly card volume vs. ≥5/week target
- FR49: Epic 7 — Manual pipeline run trigger on Health/Metrics page
- FR50: Epic 7 — Empty queue shows diagnostic message distinguishing no-signal vs. pipeline error
- FR51: Epic 7 — Blacklist editor adds terms (Redis write, next cycle effect)
- FR52: Epic 7 — Blacklist editor shows impact preview before commit
- FR53: Epic 7 — Blacklist editor removes terms
- FR54: Epic 7 — Config Audit Log shows chronological change history with attribution
- FR55: Epic 7 — System Config stores LLM API credentials per provider
- FR56: Epic 7 — System Config switches active LLM provider at runtime (no restart)
- FR57: Epic 7 — System Config sets composite score threshold
- FR58: Epic 7 — Setup Checklist shown on first run until all integrations confirmed green
- FR59: Epic 7 — Run Progress panel shows real-time per-stage pipeline status

## Epic List

### Epic 1: Project Foundation & Local Dev Environment
Team can run a local development environment with all infrastructure services and a working Go monorepo and React app scaffold — ready for feature development.
**FRs covered:** None (architecture requirements — foundation that enables all other epics)
**Key deliverables:** `go mod init`, `internal/models`, `internal/config`, shared NATS/Redis client wrappers, docker-compose (NATS + Redis + VictoriaMetrics), Vite React 19 + TypeScript init, Tailwind v4 + shadcn/ui, TanStack Router + Query, Zustand, ECharts, Vite proxy to localhost:8080

### Epic 2: Data Ingestion & Signal Filtering
The pipeline collects posts from three sources, filters noise, deduplicates, enforces frequency thresholds, strips PII, and publishes clean topics to NATS — end-to-end signal flow from internet to the Validator's inbox.
**FRs covered:** FR1, FR2, FR3, FR4, FR5, FR6, FR7, FR8, FR9, FR10

### Epic 3: Trend Validation & Composite Scoring
The pipeline validates surviving topics against real search demand, measures trend growth, computes a multi-factor composite score, writes time-series data to VictoriaMetrics, and gates LLM invocation to high-signal keywords only.
**FRs covered:** FR11, FR12, FR13, FR14, FR15, FR16, FR17, FR18

### Epic 4: AI Brain & Opportunity Card Generation
The Brain generates structured opportunity cards from validated keyword clusters using a multi-provider LLM, enforces strict JSON contract with retry logic, classifies cards into Content/Product queues, and persists complete cards to SQLite.
**FRs covered:** FR19, FR20, FR21, FR22, FR23, FR24

### Epic 5: Opportunity Discovery Dashboard
Team members can browse ranked opportunity cards in dual queues, view heat badges and window estimates, read full card details with trend charts, use the elimination filter, share permalinks, and see real-time card arrival via SSE.
**FRs covered:** FR25, FR26, FR27, FR28, FR29, FR30, FR31, FR32, FR33, FR34

### Epic 6: Backlog & Decision Tracking
Team members can pin cards to a shared backlog, track decisions through a full lifecycle (Pinned→Discuss→Building→Shipped→Dismissed), add notes, see freshness decay, attribute all actions, and tag content outcomes.
**FRs covered:** FR35, FR36, FR37, FR38, FR39, FR40, FR41, FR42

### Epic 7: Pipeline Operations & System Administration
Team members can monitor pipeline health via a persistent status dot and detailed Health page, view funnel metrics and Brain retry rates, trigger manual runs, configure the system (blacklist, LLM keys, scorer threshold), and review the config audit log.
**FRs covered:** FR43, FR44, FR45, FR46, FR47, FR48, FR49, FR50, FR51, FR52, FR53, FR54, FR55, FR56, FR57, FR58, FR59

### Epic 8: Production Deployment & 48-Hour Acceptance
The system runs reliably on Raspberry Pi 4 (2GB RAM) with systemd service management, Makefile cross-compile/deploy tooling, proper storage layout, pprof access, and passes the 48-hour continuous acceptance test with zero crashes or memory growth.
**FRs covered:** None (NFR delivery: NFR-R1 through NFR-R6, NFR-P5, NFR-P6, NFR-S3, NFR-S5, NFR-D3)

---

## Epic 8: Production Deployment & 48-Hour Acceptance

The system runs reliably on Raspberry Pi 4 (2GB RAM) with systemd service management, Makefile cross-compile/deploy tooling, proper storage layout, pprof access, and passes the 48-hour continuous acceptance test with zero crashes or memory growth.

### Story 8.1: Systemd Service Files for All Five Services

As the pipeline operator (Duke),
I want systemd unit files for all 5 services with correct startup ordering, memory guards, auto-restart, and secure API key loading,
So that the pipeline manages itself on the Pi without manual intervention after any crash or reboot.

**Acceptance Criteria:**

**Given** five systemd unit files in `deploy/systemd/` (`trendsqueeze-sanitizer.service`, `trendsqueeze-scavenger.service`, `trendsqueeze-validator.service`, `trendsqueeze-brain.service`, `trendsqueeze-gateway.service`)
**When** each file is examined
**Then** it contains: `Restart=on-failure`, `RestartSec=5s`, `EnvironmentFile=/etc/trendsqueeze/{service}.env`, and `MemoryMax=` matching PRD budgets (Scavenger: 50M, Sanitizer: 30M, Validator: 30M, Brain: 50M, Gateway: 30M)

**Given** the startup ordering requirements
**When** systemd resolves dependencies
**Then** `After=` and `Requires=` directives enforce: NATS → Redis → VictoriaMetrics → `trendsqueeze-sanitizer` → `trendsqueeze-scavenger` → `trendsqueeze-validator` → `trendsqueeze-brain` → `trendsqueeze-gateway` — Sanitizer is guaranteed to subscribe before Scavenger publishes

**Given** any service crashes (panic, OOM kill)
**When** systemd detects the exit
**Then** the service restarts within 10 seconds (NFR-R4); the pipeline recovers full function within 2 minutes without manual action (NFR-R5)

**Given** each `EnvironmentFile` path `/etc/trendsqueeze/{service}.env`
**When** created on the Pi
**Then** the file has `chmod 600` and is owned by the trendsqueeze service user — API keys never appear in unit files or `journalctl` output (NFR-S1)

**Given** the API Gateway unit file
**When** the `ExecStart` command is examined
**Then** it binds to the Pi LAN IP (from env var) — not `0.0.0.0` (NFR-S3)

**Given** all services are installed via `make install-systemd`
**When** `sudo systemctl daemon-reload && sudo systemctl enable trendsqueeze-*.service` runs
**Then** all 5 services start on next Pi boot in the correct order

---

### Story 8.2: Makefile Cross-Compile, Deploy, and pprof SSH Tunnel Targets

As the pipeline operator (Duke),
I want Makefile targets for cross-compiling Go binaries to ARM64, deploying them to the Pi, and opening pprof profiling tunnels per service,
So that the full build-deploy-debug cycle is a single repeatable command.

**Acceptance Criteria:**

**Given** `make build`
**When** run on a dev machine
**Then** `CGO_ENABLED=0 GOARCH=arm64 GOOS=linux go build -o dist/ ./cmd/...` compiles all 5 binaries without error; binaries are written to `dist/` with service names matching the systemd unit file `ExecStart` paths

**Given** `make deploy`
**When** run
**Then** it executes in sequence: `make build`, then `rsync -avz dist/ pi@raspberrypi:/opt/trendsqueeze/bin/`, then `ssh pi "sudo systemctl restart 'trendsqueeze-*.service'"` — all steps succeed or the target fails with a clear error

**Given** `make pprof-{service}` targets (e.g., `make pprof-brain`)
**When** run
**Then** it opens an SSH tunnel `ssh -L {local_port}:127.0.0.1:{PORT+1} pi@raspberrypi -N &` and launches `go tool pprof http://localhost:{local_port}/debug/pprof/goroutine`; ports: scavenger=6061, sanitizer=6062, validator=6063, brain=6064, gateway=6065

**Given** each service binary at startup
**When** it initializes
**Then** it registers pprof handlers and listens at `127.0.0.1:{PORT+1}` — never `0.0.0.0`, never accessible from LAN without the SSH tunnel (NFR-S5)

**Given** `make install-systemd`
**When** run on the Pi
**Then** it copies unit files from `deploy/systemd/` to `/etc/systemd/system/`, runs `systemctl daemon-reload`, and enables all 5 services

---

### Story 8.3: Pi Storage Layout, VictoriaMetrics USB SSD, and Daily Backup

As the pipeline operator (Duke),
I want VictoriaMetrics data on a USB SSD with automated daily backups and all services using the correct Pi directory layout,
So that time-series data survives Pi SD card failure and power interruptions.

**Acceptance Criteria:**

**Given** the Pi is set up
**When** directory layout is verified
**Then** the following paths exist with correct permissions:
- `/opt/trendsqueeze/bin/` — compiled Go binaries (owned by trendsqueeze user)
- `/opt/trendsqueeze/data/trendsqueeze.db` — SQLite database (WAL mode)
- `/mnt/ssd/victoriametrics/` — VM data directory on USB SSD
- `/mnt/ssd/backups/` — daily rsync target
- `/etc/trendsqueeze/*.env` — API key files (chmod 600, owned by trendsqueeze user)

**Given** the VictoriaMetrics systemd unit
**When** VictoriaMetrics starts
**Then** its data directory flag points to `/mnt/ssd/victoriametrics/` — not the Pi SD card (NFR-D3)
**And** it launches with `-maxIngestionRate=10000` and is guarded by `MemoryMax=500M` in the unit file

**Given** a systemd timer (`trendsqueeze-backup.timer`) configured for 01:00 UTC daily
**When** the timer fires
**Then** it runs `rsync -avz /mnt/ssd/victoriametrics/ /mnt/ssd/backups/vm-$(date +%Y%m%d)/` and prunes backups older than 7 days

**Given** the SQLite database with WAL mode enabled
**When** the Pi loses power during a Brain write
**Then** on next startup `PRAGMA integrity_check` returns `ok` — WAL replay recovers the last committed transaction (NFR-R6)

**Given** `make setup-pi`
**When** run on the Pi
**Then** it creates all required directories, sets permissions, copies env file templates, and prints a checklist of manual steps remaining (e.g., "Fill in API keys in /etc/trendsqueeze/brain.env")

---

### Story 8.4: 48-Hour Acceptance Test

As the pipeline operator (Duke),
I want to run the complete pipeline on the Pi for 48 continuous hours and verify all reliability and performance NFR targets are met,
So that Phase 1 is declared complete and the system can run unattended.

**Acceptance Criteria:**

**Given** all 5 services are deployed and running on the Pi
**When** monitored for 48 continuous hours
**Then** zero OOM kills occur (verified: `journalctl -u 'trendsqueeze-*' | grep -i "oom\|killed"` returns empty)
**And** any crash events are recovered within 10 seconds by systemd without manual intervention (NFR-R1, NFR-R4)

**Given** RAM sampled via `free -m` or `ps aux` every 30 minutes during the 48-hour run
**When** the results are reviewed
**Then** each service stays within its NFR-P5 budget — Scavenger ≤50MB, Sanitizer ≤30MB, Validator ≤30MB, Brain ≤50MB, Gateway ≤30MB — with no growth trend across the 48-hour window
**And** VictoriaMetrics ≤500MB RSS, Redis ≤100MB RSS (NFR-P6); total ≤770MB leaving ≥1.2GB headroom

**Given** pprof goroutine counts sampled at T+1h and T+48h
**When** compared
**Then** goroutine count per service is within ±10% — no unbounded goroutine growth (NFR-R2)

**Given** the pipeline runs during the 48-hour window
**When** card generation is counted
**Then** at least 5 opportunity cards are generated during the window — the ≥5/week PRD success target is met within 48 hours

**Given** the dashboard is accessed from a dev machine on the same LAN during the test
**When** the Market Heatmap chart loads
**Then** it renders within 1.5 seconds from VictoriaMetrics query to screen (NFR-P1)

**Given** the acceptance test completes
**When** results are documented
**Then** `docs/acceptance-test-results.md` is written containing: total run duration, crash events (if any) with recovery times, per-service max RSS at 24h and 48h, goroutine counts at T+1h and T+48h, total cards generated, chart render latency measured, and a `PASS` or `FAIL` verdict against each NFR

---

## Epic 7: Pipeline Operations & System Administration

Team members can monitor pipeline health via a persistent status dot and detailed Health page, view funnel metrics and Brain retry rates, trigger manual runs, configure the system (blacklist, LLM keys, scorer threshold), review the config audit log, and get guided through first-run setup.

### Story 7.1: API Gateway — Health, Metrics, Config, Blacklist, and Audit Endpoints

As a developer (Duke),
I want the API Gateway to expose all operations and administration endpoints,
So that the React Health and Config pages have a complete backend surface to build against.

**Acceptance Criteria:**

**Given** the API Gateway
**When** Epic 7 routes are registered
**Then** the following endpoints are available under `/api/v1/`:
- `GET /system/health` — returns `SystemHealth` JSON (overall status, per-service status, last-run timestamp, weekly card counts)
- `GET /system/metrics` — returns pipeline funnel counts per stage, Brain retry rate (%), weekly card volume vs. target
- `POST /system/run` — triggers a manual pipeline run; returns `{"run_id": "uuid", "started_at": unix_int64}`
- `GET /config` — returns system config with LLM keys masked (e.g., `"sk-...xxxx"`) — never full key (NFR-S4)
- `PUT /config` — updates config fields (scorer threshold, active LLM provider)
- `GET /config/blacklist` — returns array of stop-word strings
- `POST /config/blacklist` — adds a term; response includes `{"term": "chatgpt", "impact_preview": {"posts_last_7d": 847, "estimated_cards_reduction_per_day": 4}}`
- `DELETE /config/blacklist/:term` — removes a term

**Given** `GET /config/audit`
**When** the endpoint is called
**Then** it returns a chronological array of audit entries: `[{"action": "blacklist_add", "term": "chatgpt", "changed_by": "duke", "changed_at": unix_int64}]`

**Given** any config mutation (`PUT /config`, `POST /config/blacklist`, `DELETE /config/blacklist/:term`)
**When** the write executes
**Then** the audit log entry is written to SQLite in the **same transaction** as the config change — the API never returns 200 unless both the config change AND audit entry are committed (NFR-D5)

**Given** `POST /config/blacklist` impact preview
**When** the term is evaluated
**Then** the gateway queries the last 7 days of post frequency data from VictoriaMetrics to compute the `posts_last_7d` count before committing the term to Redis

**Given** `POST /system/run`
**When** a run is triggered
**Then** it signals the Scavenger to start a collection cycle; the endpoint returns immediately with a run ID — it does not block until the pipeline completes

---

### Story 7.2: Persistent Status Dot and System Health Page

As a team member,
I want a pipeline status indicator always visible on the dashboard and a detailed Health page showing each service's state,
So that I can detect pipeline degradation passively without having to check logs.

**Acceptance Criteria:**

**Given** the root layout (`src/routes/__root.tsx`)
**When** any route renders
**Then** a `<StatusDot />` component is always visible in the top bar — it is never inside a route-specific page (FR43)

**Given** the `StatusDot` component
**When** it mounts
**Then** it calls `useQuery({ queryKey: ['health'], queryFn: fetchHealth, refetchInterval: 30_000 })` — 30-second polling; `isLoading` shows a neutral grey dot

**Given** `health.overall = "green"`
**When** the dot renders
**Then** it is solid green; hovering shows tooltip: `"Pipeline healthy — last run {relative time}"`

**Given** `health.overall = "yellow"`
**When** the dot renders
**Then** it is amber; tooltip shows a one-line degraded summary (e.g., `"Reddit scraper in 429 backoff since Monday 11am"`)

**Given** `health.overall = "red"`
**When** the dot renders
**Then** it is red; tooltip shows which service is down and last-seen timestamp

**Given** the `/health` route
**When** the System Health page loads
**Then** it renders a table of services (NATS, Redis, VictoriaMetrics, Scavenger, Sanitizer, Validator, Brain, Gateway) using shadcn `Table`; each row shows: service name, status badge, last successful operation timestamp (FR44)

**Given** the System Health page
**When** per-source freshness data renders
**Then** it shows last successful batch timestamp for each source: HN, Reddit, Google News — `"Last batch: 47 min ago"` formatted from Unix timestamp (FR45)

**Given** Reddit is in backoff state
**When** the Health page renders the Reddit row
**Then** it shows `status = "backoff"` badge with `backoff_until` as a human-readable countdown

---

### Story 7.3: Pipeline Metrics Funnel, Brain Retry Rate, and Weekly Volume

As a team member (Duke),
I want to see the full pipeline processing funnel, Brain retry failure rate, and weekly card volume on the Health page,
So that I can identify bottlenecks and verify the system is meeting the ≥5 cards/week target.

**Acceptance Criteria:**

**Given** the `/health` route (Pipeline Metrics tab or section)
**When** `useQuery` fetches `GET /api/v1/system/metrics`
**Then** a funnel visualization renders with per-stage counts: `Posts scraped → Survived Sanitizer → Passed Validator → Passed Scorer → Cards generated` using ECharts funnel chart or a simple visual step component (FR46)

**Given** the Brain retry failure rate in the metrics response
**When** `brain_retry_rate_pct > 10`
**Then** a warning banner renders: `"Brain JSON failure rate: {N}% — above 10% target. Check LLM system prompt."` (FR47) using shadcn `Alert` with destructive variant

**Given** the weekly card generation metric
**When** `weekly_cards.generated < weekly_cards.target` (target = 5)
**Then** a warning is shown: `"{N} cards this week — below ≥5 target"` in amber; when on target or above, a green success indicator renders (FR48)

**Given** the Pipeline Metrics section
**When** the funnel data is displayed
**Then** each stage shows both the absolute count and the pass-through rate percentage (e.g., `"847 / 12,400 (6.8%) survived Sanitizer"`)

**Given** the Opportunities queue is empty
**When** the empty state renders
**Then** it checks `health.last_run_at`: if a run completed successfully in the last 2 hours → shows `"Pipeline ran — no qualifying signals yet"`; if no run in last 2 hours → shows `"Pipeline error — check System Health"` with a link to `/health` (FR50)

---

### Story 7.4: Manual Pipeline Run Trigger and Run Progress Panel

As a team member (Duke),
I want to trigger a pipeline run on demand and see per-stage progress in real time,
So that I can verify the pipeline works end-to-end after config changes without waiting for the next scheduled cycle.

**Acceptance Criteria:**

**Given** the System Health page
**When** the "Run Pipeline Now" button (shadcn `Button`) is clicked
**Then** `useMutation` calls `POST /api/v1/system/run`; the button disables and shows a loading spinner while the run is active (FR49)

**Given** a manual run is triggered
**When** the Run Progress panel renders
**Then** it shows per-stage progress updates: `"Scavenger… 487 posts"`, `"Sanitizer… 43 topics"`, `"Validator… 7 breakout keywords"`, `"Scorer… 4 passed gate"`, `"Brain… 3 cards generated"` (FR59)

**Given** the run progress panel needs real-time updates
**When** the implementation approach is chosen
**Then** it polls `GET /api/v1/system/health` every 3 seconds during an active run (run status detectable from `health.last_run_at` and per-stage counters) — no separate SSE stream required for run progress

**Given** the run completes successfully
**When** the progress panel updates
**Then** all stages show a green checkmark; the "Run Pipeline Now" button re-enables; `queryClient.invalidateQueries(['opportunities'])` triggers a card feed refresh

**Given** any run stage fails
**When** the failure is displayed
**Then** the failing stage shows a red indicator with the error message from the health response — not a generic "error" message

---

### Story 7.5: Blacklist Editor with Term Impact Preview

As an administrator (Duke),
I want to add and remove stop-word terms with an immediate preview of their impact before committing,
So that I can confidently tune the pipeline's noise filter without guessing how much signal will be removed.

**Acceptance Criteria:**

**Given** the `/config` route (System Config page)
**When** the Blacklist section renders
**Then** `useQuery` fetches `GET /api/v1/config/blacklist` and displays existing terms as removable chips/tags (shadcn `Badge` with an ✕ button each)

**Given** the "Add term" input (shadcn `Input`)
**When** a term is typed and the Preview button is clicked
**Then** `POST /api/v1/config/blacklist` is called with `{"preview_only": true}` and the response impact preview renders: `"This term appeared in 847 posts in the last 7 days — estimated 4 cards/day reduction"` (FR52)

**Given** the impact preview is shown
**When** the user clicks "Confirm & Save"
**Then** a second `POST /api/v1/config/blacklist` commits the term to Redis; the blacklist chip list updates via `queryClient.invalidateQueries(['blacklist'])`; a shadcn `Toast` confirms `"Written to Redis. Effect applies to next Sanitizer batch"` (FR51)

**Given** an existing term chip has its ✕ clicked
**When** the delete action fires
**Then** `useMutation` calls `DELETE /api/v1/config/blacklist/:term`; the chip removes from the list; a `Toast` confirms deletion (FR53)

**Given** the blacklist write to Redis on the backend
**When** the Sanitizer next processes a batch
**Then** the new term is active — no Sanitizer restart required (Redis is refreshed per-batch-cycle)

---

### Story 7.6: LLM API Key Management, Runtime Provider Switch, and Scorer Threshold

As an administrator (Duke),
I want to store LLM API keys, switch providers without restarting Brain, and tune the scorer threshold from the UI,
So that I can control AI costs and quality without touching config files on the Pi.

**Acceptance Criteria:**

**Given** the System Config page LLM section
**When** it renders
**Then** each supported provider (Gemini, OpenAI, Claude) shows: a masked key display (`"sk-...xxxx"`) and a "Update key" button — never the full key (NFR-S4)

**Given** "Update key" is clicked for a provider
**When** the key input form opens
**Then** a shadcn `Input` of type `password` accepts the new key; on save, `PUT /api/v1/config` is called with `{"provider": "gemini", "api_key": "..."}` — the full key is in transit only, never stored in browser state after submission

**Given** the active provider selector
**When** a different provider is selected and saved
**Then** `PUT /api/v1/config` is called with `{"active_provider": "openai"}`; Brain reads the new provider from Redis `config:active_provider` on its next LLM call — no Brain service restart required (FR56)

**Given** the scorer threshold control (shadcn `Slider` or `Input`)
**When** the threshold is adjusted and saved
**Then** `PUT /api/v1/config` writes the new value to Redis `config:scorer_threshold`; Scorer reads the updated value on its next scoring cycle — no Scorer restart required (FR57)

**Given** the current scorer threshold
**When** displayed
**Then** it shows the current value with a note: `"LLM is invoked when composite score ≥ {value}"`

---

### Story 7.7: Config Audit Log

As an administrator (Duke),
I want a chronological log of every system configuration change with user attribution,
So that I can trace exactly what was changed, when, and by whom — and reverse unintended changes.

**Acceptance Criteria:**

**Given** the System Config page
**When** the Audit Log section renders
**Then** `useQuery` fetches `GET /api/v1/config/audit` and renders entries in a shadcn `Table` with columns: Action, Term/Key, Changed By, Timestamp

**Given** any config mutation is performed (blacklist add/remove, provider switch, threshold update, key update)
**When** the audit log is queried immediately after
**Then** the new entry is present — the audit write is atomic with the config change (NFR-D5); a 200 response from the API guarantees the audit entry exists

**Given** the audit log entry for a blacklist addition
**When** displayed
**Then** it shows: `Action: "blacklist_add"`, `Term: "chatgpt"`, `Changed By: "duke"`, `Timestamp: "May 14 2026 14:03"`

**Given** the audit log has many entries
**When** rendered
**Then** entries are sorted descending by `changed_at` (most recent first); the table shows the 50 most recent entries with pagination if needed

**Given** a LLM key is updated
**When** the audit log entry is created
**Then** the entry records `action: "api_key_update"` and `provider: "gemini"` — never the key value itself (NFR-S1)

---

### Story 7.8: First-Run Setup Checklist

As a first-time user (Duke),
I want a setup checklist to guide me through confirming all integrations before the pipeline runs,
So that I know the system is fully configured before waiting for the first scheduled cycle.

**Acceptance Criteria:**

**Given** the dashboard loads for the first time (no cards, no completed runs)
**When** `health.overall === "setup"` in the health response
**Then** the Opportunities queue tabs are replaced by a `<SetupChecklist />` component (shadcn `Card`) — normal queue UI is hidden until setup completes (FR58)

**Given** the Setup Checklist renders
**When** the health data is shown
**Then** each integration shows a status icon: ✅ (green) for connected, ❌ (red) for missing/unreachable, ⚠️ (amber) for degraded — covering: Redis, NATS, VictoriaMetrics, active LLM API key, Google Trends access

**Given** the Gemini API key is missing
**When** the checklist shows `Gemini API Key ❌`
**Then** a "Configure in System Config →" link navigates to `/config` using `useNavigate` (TanStack Router) — never `window.location`

**Given** a required integration is fixed (e.g., API key added via System Config)
**When** the health polling runs (30-second interval)
**Then** the checklist item updates to ✅ without a page reload

**Given** all checklist items show ✅
**When** the `health.overall` transitions from `"setup"` to `"green"`
**Then** the Setup Checklist component unmounts and the normal dual-queue Opportunities view renders — the transition happens on the next 30-second health poll

**Given** the "Run Pipeline Now" button at the bottom of the checklist
**When** all required items are green
**Then** the button is enabled; clicking it triggers `POST /api/v1/system/run` and shows the Run Progress panel (Story 7.4) inline within the checklist view

---

## Epic 6: Backlog & Decision Tracking

Team members can pin cards to a shared backlog, track decisions through a full lifecycle (Pinned → Discuss → Building → Shipped → Dismissed), add notes, see freshness decay, attribute all actions, and tag content outcomes.

### Story 6.1: API Gateway — Backlog Endpoints

As a developer (Duke),
I want the API Gateway to expose pin, note, and backlog list endpoints,
So that the React Backlog page can read and write all backlog-related data.

**Acceptance Criteria:**

**Given** the API Gateway
**When** Epic 6 routes are registered
**Then** the following endpoints are available under `/api/v1/`:
- `POST /opportunities/:id/pin` — captures trend-at-pin snapshot and sets `status = "pinned"`
- `POST /opportunities/:id/note` — sets or updates the note field; body `{"note": "string", "note_by": "string"}`
- `GET /backlog` — returns all non-dismissed cards with status != "new" | "in_review", including both pinned-at and current score fields

**Given** `POST /opportunities/:id/pin` is called
**When** the write executes
**Then** a single SQLite transaction records `status = "pinned"`, `status_by`, `status_at` (Unix int64), and immutable `trend_at_pin = {"composite_score": 0.85, "gt_slope": 1.43}` — subsequent score changes never overwrite `trend_at_pin` (NFR-D2)

**Given** `GET /backlog`
**When** the response is constructed
**Then** each card includes all `OpportunityCard` fields plus `trend_at_pin` (object) so the frontend can compute freshness delta without a second request

**Given** any backlog mutation (pin, note, status)
**When** the operation completes
**Then** response is returned within 500ms (NFR-P3)

**Given** `POST /opportunities/:id/note`
**When** the note is written to SQLite
**Then** `note_by` and `note_at` (Unix int64) are stored alongside the note text — enabling user attribution display

---

### Story 6.2: Backlog Page with Pin Action and Freshness Decay

As a team member (scobru),
I want to pin cards from the feed and see how much a trend has shifted since pinning,
So that I can prioritize which backlog ideas are still worth pursuing before the window closes.

**Acceptance Criteria:**

**Given** a card detail sheet is open in the Opportunities feed
**When** "Pin to Backlog" (shadcn `Button`) is clicked
**Then** `useMutation` calls `POST /api/v1/opportunities/:id/pin`; on success `queryClient.invalidateQueries(['backlog'])` and the card's status badge in the feed updates to "Pinned" within 500ms (NFR-P3)

**Given** the Backlog page loads
**When** `useQuery` fetches `GET /api/v1/backlog`
**Then** cards render with two score displays side by side: "At pin: 0.85 🔴" and "Now: 0.62 🟡" — using `trend_at_pin.composite_score` vs current `composite_score`

**Given** a pinned card's current score has decayed from its pinned-at score
**When** the freshness delta is displayed
**Then** the delta renders as `"−0.23"` in amber/red if negative, `"+0.05"` in green if the trend has grown since pinning

**Given** a pinned card's `heat` badge has changed since pin time
**When** the Backlog card renders
**Then** both the pinned-at badge (muted/historical) and current badge (live) are shown — making trajectory immediately visible without opening the card

**Given** the Backlog page is loading
**When** `isLoading` is true
**Then** shadcn skeleton cards render — never a `useState(loading)` boolean

---

### Story 6.3: Card Notes and Full Lifecycle State Transitions

As a team member,
I want to write notes on cards and move them through a defined lifecycle,
So that the team can coordinate decisions and track each opportunity from evaluation to shipped or dismissed.

**Acceptance Criteria:**

**Given** a card is open (in Opportunities or Backlog)
**When** the note section renders
**Then** a shadcn `Textarea` is shown with the existing note (or empty); a "Save note" button calls `useMutation` → `POST /api/v1/opportunities/:id/note` on click

**Given** a note is saved
**When** the mutation succeeds
**Then** `queryClient.invalidateQueries` refreshes the card data and the note renders with "Note by {note_by}" attribution

**Given** a card in the Backlog has `status = "pinned"`
**When** the lifecycle control renders
**Then** available next states are: "Discuss", "Dismissed" — rendered as shadcn `Button` group or `Select`

**Given** a card has `status = "discuss"`
**When** the lifecycle control renders
**Then** available next states are: "Building", "Dismissed"

**Given** a card has `status = "building"`
**When** the lifecycle control renders
**Then** available next states are: "Shipped", "Dismissed"

**Given** a lifecycle transition is selected
**When** `PATCH /api/v1/opportunities/:id/status` is called
**Then** the new status persists in SQLite and the card's status badge updates in the Backlog within 500ms (NFR-P3)

**Given** a card is marked `status = "discuss"`
**When** the Backlog renders
**Then** the card shows a distinct "Discuss" visual indicator (e.g., shadcn `Badge` with amber styling) — differentiating it from plain "Pinned" cards

---

### Story 6.4: User Attribution and Dismissed Card Visibility

As a team member,
I want every card action attributed to the acting user and dismissed cards to remain visible in a collapsed section,
So that the team has full traceability and dismissed ideas are never silently lost.

**Acceptance Criteria:**

**Given** any card action is performed (pin, note, status change)
**When** the action is written to SQLite
**Then** `status_by` (username string) and `status_at` (Unix int64) are recorded for the most recent action on the card

**Given** a card in the Backlog
**When** attribution is displayed
**Then** the card renders `"Pinned by {status_by} — {formatted date}"` using `status_by` and `status_at` from the API response; `new Date(status_at * 1000).toLocaleDateString()` is used for formatting

**Given** a card is transitioned to any status (Discuss, Building, Shipped)
**When** the API responds
**Then** `status_by` is updated to the user who made the transition — the last actor is always attributable

**Given** a card is marked `status = "dismissed"`
**When** the Backlog page renders
**Then** dismissed cards appear in a collapsed "Dismissed (N)" accordion section at the bottom of the Backlog — never deleted, never missing (FR41)

**Given** a user expands the Dismissed section
**When** dismissed cards render
**Then** each shows its dismiss attribution: `"Dismissed by {status_by} — {date}"` and the option to restore to "Pinned" status

---

### Story 6.5: Content Outcome Tagging

As a team member (Duke),
I want to tag a published content piece to its source card and record whether it drove traffic,
So that the team builds evidence over time about which content angles actually work.

**Acceptance Criteria:**

**Given** a card with `queue = "content"` in the Backlog
**When** the card is in any status other than "dismissed"
**Then** a "Tag Content Outcome" action is visible on the card (shadcn `Button`, secondary variant)

**Given** "Tag Content Outcome" is clicked
**When** the form renders
**Then** it shows: a URL `Input` (shadcn) for the published piece and a `Select` with options "Hit" and "Miss"

**Given** the outcome form is submitted
**When** `PATCH /api/v1/opportunities/:id/status` is called with `{"status": "shipped", "published_url": "...", "content_outcome": "hit|miss"}`
**Then** the card stores `published_url` and `content_outcome` in SQLite; the Backlog card renders a `"Content Published — Hit"` (green badge) or `"Content Published — Miss"` (muted badge) permanently (FR42)

**Given** a content outcome is tagged
**When** the card renders in the Backlog
**Then** the published URL is a clickable `<a>` link opening in a new tab

**Given** the SQLite schema
**When** `published_url` and `content_outcome` columns are examined
**Then** both are nullable — only content cards that have been tagged have non-null values; product cards never show the outcome tagging UI

---

## Epic 5: Opportunity Discovery Dashboard

Team members can browse ranked opportunity cards in dual queues, view heat badges and window estimates, read full card details with trend charts, use the elimination filter, share permalinks, and see real-time card arrival via SSE.

### Story 5.1: API Gateway — Opportunity Endpoints, VictoriaMetrics Proxy, and SSE

As a developer (Duke),
I want the API Gateway to expose all opportunity-related endpoints including the VictoriaMetrics proxy and SSE stream,
So that the React dashboard has a complete, versioned API surface to build against.

**Acceptance Criteria:**

**Given** the API Gateway starts with chi router
**When** routes are registered
**Then** the following endpoints are available under `/api/v1/`:
- `GET /opportunities?queue=content|product&limit=50&offset=0` — returns array of `OpportunityCard` JSON, sorted per queue logic
- `GET /opportunities/:id` — returns single card or RFC 7807 404
- `PATCH /opportunities/:id/status` — accepts `{"status": "in_review|pinned|..."}`, updates SQLite, returns updated card
- `GET /metrics/trend?keyword=&start=&end=&step=` — proxies to VictoriaMetrics `/api/v1/query_range`, returns raw VM response
- `GET /opportunities/stream` — SSE endpoint, `Content-Type: text/event-stream`

**Given** `GET /opportunities`
**When** `queue=content` is requested
**Then** cards are sorted by `(created_at DESC, gt_slope DESC)` — most recent + highest slope first

**Given** `GET /opportunities`
**When** `queue=product` is requested
**Then** cards are sorted by `(novelty DESC, cross_source_count DESC, composite_score DESC)` — most novel + multi-source + highest scoring first

**Given** any API error occurs
**When** the response is returned
**Then** it uses RFC 7807 format: `{"type": "/errors/...", "title": "...", "status": 4xx, "detail": "..."}` — never bare string errors

**Given** the API Gateway binds at startup
**When** the bind address is configured
**Then** it binds to the Pi LAN IP (from config), not `0.0.0.0` (NFR-S3)

**Given** the gateway reads from SQLite
**When** a read query runs
**Then** it uses a standard `BEGIN` (read transaction), never `BEGIN IMMEDIATE` — allowing concurrent Brain writes

**Given** all gateway handler functions
**When** examined
**Then** each accepts `context.Context` via `r.Context()` and passes it to store layer calls; errors are wrapped with `fmt.Errorf("HandlerName: %w", err)`

---

### Story 5.2: Dual-Queue Card Feed with Heat Badges

As a team member (scobru),
I want to browse opportunity cards in separate Content and Product queues with visual heat indicators,
So that I can immediately see which opportunities are most urgent and act on them.

**Acceptance Criteria:**

**Given** the Opportunities page loads
**When** the initial render completes
**Then** two tabs are shown — "Product" (default) and "Content" — using shadcn `Tabs` component; active tab is persisted in Zustand `useUIStore`

**Given** the active queue tab
**When** `useQuery` fetches cards
**Then** it calls `GET /api/v1/opportunities?queue={activeTab}&limit=50` and renders cards within 2 seconds of navigation (NFR-P2); loading state renders shadcn skeleton cards via TanStack Query `isLoading` — never `useState(loading)`

**Given** each card in the list
**When** rendered
**Then** it displays: keyword, heat badge (shadcn `Badge` — red/orange/yellow matching card `heat` field), composite score (2dp), queue classification, and `created_at` formatted as relative time (`new Date(ts * 1000).toLocaleString()`)

**Given** a card has `heat = "red"`
**When** the badge renders
**Then** it uses Tailwind destructive/red styling; `heat = "orange"` uses warning/amber; `heat = "yellow"` uses secondary/muted

**Given** TypeScript interfaces in `src/types/api.ts`
**When** the `OpportunityCard` interface is examined
**Then** all fields use `snake_case` matching the API response exactly — no camelCase transformation at the client layer

**Given** the tab is switched between Product and Content
**When** TanStack Query fetches the new queue
**Then** the previous queue data is cached and the new queue renders without flickering — stale-while-revalidate behavior

---

### Story 5.3: Card Detail View with Window Estimate, Permalink, and In Review State

As a team member (scobru),
I want to open a card's full detail, see how long the opportunity window remains, copy a permalink, and have the card automatically marked as In Review,
So that I can act on time-sensitive opportunities and let teammates know I'm already looking.

**Acceptance Criteria:**

**Given** a card is clicked in the feed
**When** the detail view opens
**Then** a shadcn `Sheet` (side panel) renders with all structured card fields: `core_problem`, `target_audience`, `business_insight`, `saas_ideas[]` (bulleted list), `content_angles[]` (bulleted list)

**Given** a card detail opens
**When** the PATCH request fires
**Then** `PATCH /api/v1/opportunities/:id/status` is called with `{"status": "in_review", "status_by": "duke|scobru"}` within 500ms of the card opening; the card list updates to show "In Review" label on the card (NFR-P3)

**Given** a card has `queue = "content"` and `window_remaining_hours` is populated
**When** displayed in detail
**Then** a `WindowIndicator` component shows "~N hours remaining" derived from `window_remaining_hours` field; if `window_remaining_hours <= 0` it shows "Window closed"

**Given** a user clicks "Copy link" on a card
**When** the clipboard action fires
**Then** the URL `{origin}/opportunities/{card.id}` is copied; navigating to that URL opens the dashboard with that card's detail sheet pre-expanded (deep-link support via TanStack Router search params)

**Given** a card is already marked "In Review" by another user
**When** the card list renders
**Then** it shows `"In Review — {status_by}"` so teammates see who is looking

---

### Story 5.4: Elimination Filter with Per-Card Override

As a team member (scobru),
I want a default-on filter that hides impractical cards, with the ability to temporarily reveal any individual card,
So that my default view shows only actionable opportunities without permanently losing visibility of filtered ones.

**Acceptance Criteria:**

**Given** the Opportunities page renders
**When** the elimination filter is active (default on, stored in Zustand `useUIStore.eliminationFilter`)
**Then** cards where `saas_ideas[]` contain terms indicating third-party integrations, regulatory compliance, or marketplace approval are hidden from the list

**Given** the elimination filter toggle in the UI header
**When** toggled off globally
**Then** all cards including filtered ones appear; Zustand persists the toggle state across tab switches within the session

**Given** a specific card is hidden by the elimination filter
**When** the user clicks "Show anyway" on that card's collapsed indicator
**Then** that card's full detail is revealed without affecting the global filter state (FR32 per-card override)

**Given** the filter state is stored in Zustand
**When** the page reloads
**Then** the filter resets to default-on (session state only — not persisted to localStorage)

---

### Story 5.5: ECharts Trend Chart with VictoriaMetrics Proxy

As a team member (scobru),
I want a trend trajectory chart inside each card's detail view showing 6-month keyword history,
So that I can visually assess whether a trend is rising, peaked, or declining before deciding to act.

**Acceptance Criteria:**

**Given** a card detail sheet is opened
**When** the trend chart section mounts
**Then** `React.lazy(() => import('./trend-chart'))` is used — ECharts (~1MB) is never imported at the top level of any route file

**Given** the ECharts component is lazy-loaded
**When** it is loading
**Then** a `Suspense` fallback renders a skeleton placeholder — no layout shift occurs

**Given** the trend chart component mounts
**When** `useQuery` fetches trend data
**Then** it calls `GET /api/v1/metrics/trend?keyword={card.keyword}&start={now-6months}&end={now}&step=3600` and renders within 1.5 seconds of the chart mounting (NFR-P1)

**Given** the VictoriaMetrics proxy endpoint
**When** it receives a request
**Then** it forwards to `http://127.0.0.1:8428/api/v1/query_range` with the same query params and returns the raw VM response — no transformation, no caching layer

**Given** VictoriaMetrics returns no data for a keyword
**When** the chart renders
**Then** it shows an empty-state message "No trend data yet" — not a broken chart or console error

**Given** the chart renders successfully
**When** the data shows a clear slope direction
**Then** a rising slope renders in green, a declining slope in amber/red — using ECharts `lineStyle.color` based on slope sign

---

### Story 5.6: SSE Real-Time Card Arrival

As a team member (scobru),
I want new opportunity cards to appear in the dashboard automatically as the Brain generates them,
So that I see fresh opportunities without manually refreshing the page.

**Acceptance Criteria:**

**Given** `src/hooks/useSSEStream.ts` is implemented
**When** the hook mounts
**Then** it opens an `EventSource` connection to `GET /api/v1/opportunities/stream`; connection is established within 1 second of dashboard load (NFR-P4)

**Given** the Brain writes a new card to SQLite
**When** the SSE endpoint detects the new card (polled or triggered)
**Then** the card JSON is sent as a `data:` line within 5 seconds of the Brain write (NFR-P4)

**Given** a new card arrives via SSE
**When** the `useSSEStream` hook processes it
**Then** it calls `queryClient.setQueryData<OpportunityCard[]>(['opportunities', activeQueue], (old) => old ? [newCard, ...old] : [newCard])` — injecting the card without triggering a full refetch

**Given** the SSE connection drops (network interruption, server restart)
**When** `EventSource` detects the disconnect
**Then** it automatically reconnects using the browser's native `EventSource` retry — no manual reconnect logic needed

**Given** the SSE endpoint on the API Gateway
**When** a client connects
**Then** the handler uses plain `http.Flusher` — no WebSocket, no third-party SSE library; the connection is tracked and cleaned up when the client disconnects (no goroutine leak)

**Given** no new cards arrive for 30 seconds
**When** the SSE connection is examined
**Then** the server sends a keep-alive comment line (`: keep-alive`) to prevent proxy timeouts — the client ignores comment lines per SSE spec

---

## Epic 4: AI Brain & Opportunity Card Generation

The Brain generates structured opportunity cards from validated keyword clusters using a multi-provider LLM, enforces strict JSON contract with retry logic, classifies cards into Content/Product queues, and persists complete cards to SQLite atomically.

### Story 4.1: LLM Provider Interface and Gemini Flash Integration

As the pipeline operator (Duke),
I want a Go LLM provider interface with a working Gemini Flash implementation and runtime provider switching,
So that the Brain can generate cards immediately and swap providers without a service restart.

**Acceptance Criteria:**

**Given** the `internal/llm` package
**When** the provider interface is defined
**Then** it exports `type Provider interface { Generate(ctx context.Context, systemPrompt, userPrompt string, temperature float32) (string, error) }` — context-propagated, returns raw string output

**Given** the Gemini implementation
**When** invoked
**Then** it uses `github.com/google/generative-ai-go` SDK with model `gemini-2.0-flash` and respects the `temperature` parameter passed per call

**Given** the Brain reads its provider config
**When** `config.LLMProvider` is `"gemini"`, `"openai"`, or `"claude"`
**Then** the matching `Provider` implementation is instantiated at startup; a provider stub (returning `ErrNotConfigured`) is used for any provider without an API key

**Given** any LLM API call is made
**When** the call is logged
**Then** only `{"provider": "gemini"}` appears in zerolog output — the API key value never appears in any log line, error message, or stack trace (NFR-S1)

**Given** the Brain system prompt is constructed
**When** sent to any provider
**Then** it includes the literal instruction `"Return ONLY raw JSON. NO markdown, NO code fences."` — preventing Gemini/OpenAI markdown-fence wrapping after model updates

**Given** an LLM HTTP call is made
**When** the `http.Client` is configured
**Then** it has an explicit 30-second timeout — never `http.DefaultClient` (NFR-I5)

---

### Story 4.2: Brain — Card Generation with 3-Retry and Temperature Escalation

As the pipeline operator (Duke),
I want the Brain to invoke the LLM and recover from transient JSON failures using a 3-retry loop with increasing temperature,
So that the >90% valid JSON target is met while AI costs remain controlled.

**Acceptance Criteria:**

**Given** a scored keyword payload (keyword + composite score + 20 most recent source posts) arrives at the Brain
**When** the Brain invokes the LLM
**Then** it uses temperature sequence `[0.3, 0.5, 0.7]` for attempts 1, 2, 3 respectively

**Given** an LLM response is received
**When** JSON validation runs
**Then** the response must parse to a valid JSON object with all five fields present and non-empty: `core_problem` (string), `target_audience` (string), `business_insight` (string), `saas_ideas` (non-empty array of strings), `content_angles` (non-empty array of strings) — any missing or empty field fails validation

**Given** an LLM call returns invalid JSON or an API error
**When** a retry is queued
**Then** a minimum 2-second delay is enforced before the next LLM call using `time.NewTicker` — never `time.Sleep` (NFR-I3)

**Given** all 3 retry attempts fail
**When** the keyword result is discarded
**Then** zerolog emits `{"level":"error","keyword":kw,"attempts":3,"last_error":"...","discarded":true}` and the Brain moves to the next keyword without crashing

**Given** the Brain has reached its configured daily LLM call limit
**When** the limit is hit
**Then** all further LLM invocations are suspended for the calendar day; zerolog emits `{"level":"warn","event":"daily_limit_reached","limit":N,"resumes":"midnight_utc"}` and the Brain resumes at midnight UTC (NFR-I4)

**Given** the Brain processes keywords over a test run
**When** 10 keywords are processed with a mock LLM returning valid JSON
**Then** 10 cards are produced and the inter-call delay totals ≥20 seconds (2s × 10 calls confirmed via timing)

---

### Story 4.3: Brain — Queue Classification and Atomic SQLite Card Persistence

As the pipeline operator (Duke),
I want each generated card classified into the correct queue and written atomically to SQLite,
So that the API Gateway always reads complete, queryable cards and never encounters partial records.

**Acceptance Criteria:**

**Given** a valid JSON card is produced by the LLM
**When** the Brain classifies its queue
**Then** cards with high `gt_slope` + high `recency` score factors are assigned `queue = "content"`; cards with high `novelty` + high `cross_source` + high `monetization_proximity` are assigned `queue = "product"` — the classification uses the same input factors already computed by the Scorer

**Given** the Brain computes the `heat` badge
**When** `composite_score >= 0.80`
**Then** `heat = "red"`; when `0.65 <= score < 0.80` then `heat = "orange"`; when `score < 0.65` then `heat = "yellow"`

**Given** the Brain writes a card to SQLite
**When** the write transaction executes
**Then** it opens with `BEGIN IMMEDIATE` (exclusive write lock) and inserts all required fields: `id` (UUID v4), `keyword`, `composite_score` (float64, 2 decimal places), `gt_slope`, `heat`, `queue`, `sources` (JSON array), `card` (JSON blob of LLM output fields), `created_at` (Unix int64), `status = "new"`, `window_remaining_hours` (derived from slope decline rate)
**And** no field is null — any null field causes the transaction to roll back (NFR-D1)

**Given** a SQLite write fails (disk full, lock contention, constraint violation)
**When** the error occurs
**Then** the entire transaction is rolled back via `ROLLBACK`; zerolog emits `{"level":"error","event":"card_write_failed","keyword":kw}`; no partial card record exists in the database (NFR-D4)

**Given** the `internal/store` package `WriteCard` function
**When** its signature is examined
**Then** it is `func (s *Store) WriteCard(ctx context.Context, card models.OpportunityCard) error` with errors wrapped as `fmt.Errorf("WriteCard: %w", err)`

**Given** the SQLite database is opened by the Brain
**When** connection initialization runs
**Then** `PRAGMA journal_mode=WAL` is executed — concurrent API Gateway reads can proceed while Brain is mid-write

**Given** the Brain writes a card successfully
**When** the API Gateway immediately queries the same SQLite file
**Then** the new card is visible in the read result (WAL read isolation confirmed)

---

## Epic 3: Trend Validation & Composite Scoring

The pipeline validates surviving topics against real search demand, measures trend growth, computes a multi-factor composite score, writes time-series data to VictoriaMetrics, and gates LLM invocation to high-signal keywords only.

### Story 3.1: Validator — Google Autocomplete Search Intent Check

As the pipeline operator (Duke),
I want the Validator to confirm real-world search intent for each keyword via Google Autocomplete,
So that only topics people actively search for proceed to expensive trend analysis.

**Acceptance Criteria:**

**Given** the Validator subscribes to NATS `clean_topics`
**When** a keyword cluster arrives
**Then** the Validator queries `https://suggestqueries.google.com/complete/search?q={keyword}&client=firefox` with a 30-second `http.Client` timeout — never `http.DefaultClient`

**Given** an Autocomplete response is received
**When** the suggestions list is parsed
**Then** the keyword is considered to have search intent if it appears in the suggestions; keywords absent from suggestions are logged and discarded with `{"keyword": kw, "rejected": true, "reason": "no_autocomplete_signal"}`

**Given** the Autocomplete request fails (timeout, network error, non-200)
**When** the error occurs
**Then** the Validator logs `zerolog.Warn()` with structured fields and moves to the next keyword — the service does not crash and does not block NATS consumption

**Given** all context-propagation rules
**When** the Autocomplete call is made
**Then** the function signature is `func (v *Validator) checkAutocomplete(ctx context.Context, keyword string) (bool, error)` — `context.Context` is the first parameter

---

### Story 3.2: Validator — Google Trends Breakout Gate with Exponential Backoff

As the pipeline operator (Duke),
I want the Validator to reject keywords that don't show >100% Breakout growth, and degrade gracefully when Google Trends is rate-limited,
So that only genuinely rising demand reaches the AI stage.

**Acceptance Criteria:**

**Given** a keyword has passed the Autocomplete check
**When** Google Trends is queried
**Then** a minimum 30-second inter-query delay is enforced via `time.NewTicker` — never `time.Sleep`

**Given** Google Trends returns HTTP 429
**When** the first 429 is received
**Then** the Validator backs off for 30 minutes before retrying; each subsequent 429 doubles the backoff up to a 4-hour maximum

**Given** Google Trends has been blocked for more than 4 continuous hours
**When** the 4-hour threshold is crossed
**Then** the Validator transitions to Autocomplete-only degraded mode: all subsequent keywords skip the Trends check and proceed with `gt_slope = 0.0`, a zerolog `warn` event is emitted, and the Scorer redistributes the GT slope weight (0.30) proportionally across remaining factors (FR14)

**Given** a keyword passes the Trends query
**When** the growth rate over the configured 7–30 day window is evaluated
**Then** only keywords with >100% growth (configurable via `config.BreakoutThresholdPct`) pass to the Scorer; below-threshold keywords are logged with `{"keyword": kw, "growth_pct": N, "rejected": true, "reason": "below_breakout"}`

**Given** the Validator is in Autocomplete-only degraded mode
**When** Google Trends becomes available again (first successful response)
**Then** the Validator exits degraded mode and logs recovery with timestamp via zerolog

---

### Story 3.3: Validator — VictoriaMetrics Time-Series Write

As the pipeline operator (Duke),
I want every validated keyword's frequency and trend data written to VictoriaMetrics,
So that the dashboard can render 6-month trend charts for any keyword that has ever passed validation.

**Acceptance Criteria:**

**Given** a keyword passes the Breakout gate (or Autocomplete-only degraded gate)
**When** the Validator writes to VictoriaMetrics
**Then** it POSTs to `http://127.0.0.1:8428/api/v1/import/prometheus` with metric `trendsqueeze_keyword_freq{keyword="...", source="..."}` and current Unix timestamp

**Given** a VictoriaMetrics write fails (timeout, 5xx, network error)
**When** the error occurs
**Then** the Validator logs a zerolog `warn` and continues processing the next keyword — VictoriaMetrics write failure never blocks the scoring pipeline

**Given** metrics are written for a keyword across multiple sources over 6 months
**When** VictoriaMetrics is queried with `step=3600` (1-hour resolution) for the full 6-month range
**Then** the response payload is under 50KB and the round-trip query latency is under 500ms on the Pi

**Given** the `internal/metrics` package
**When** examined
**Then** it exports `WriteKeywordFreq(ctx context.Context, keyword, source string, value float64) error` — context-propagated, zerolog-logged on error

---

### Story 3.4: Scorer — Composite Score Algorithm and LLM Gate

As the pipeline operator (Duke),
I want the Scorer to compute a weighted composite score for each validated keyword and forward only high-scoring keywords to the Brain,
So that LLM API calls are reserved for the small set of genuinely high-value opportunities.

**Acceptance Criteria:**

**Given** a validated keyword from the Validator (including `gt_slope`, `freq_velocity`, `cross_source` count, `novelty`, `recency`)
**When** the Scorer computes its composite score
**Then** the formula `(GT_slope × 0.30) + (freq_velocity × 0.25) + (cross_source × 0.20) + (novelty × 0.15) + (recency × 0.10)` is applied, returning a `float64` rounded to 2 decimal places

**Given** a keyword has a declining trend slope
**When** the composite score is computed
**Then** a -20% penalty is applied to the raw score before rounding (FR17)

**Given** the composite score is computed
**When** compared to the configured score threshold (default: 0.65, stored in Redis `config:scorer_threshold`)
**Then** keywords with `composite_score >= threshold` are forwarded to the Brain with the full payload (keyword, score, gt_slope, source list, 20 most recent source posts); below-threshold keywords are discarded with a zerolog `info` log

**Given** the Validator is in degraded mode (`gt_slope = 0.0`)
**When** the Scorer runs
**Then** the GT slope weight (0.30) is redistributed proportionally to the remaining four factors before applying the formula (FR14 scoring side)

**Given** any keyword is scored
**When** the result is logged
**Then** zerolog emits `{"keyword": kw, "score": 0.XX, "gt_slope": N, "freq_velocity": N, "cross_source": N, "passed_gate": true/false}` — one structured event per keyword

**Given** the Scorer reads the threshold from Redis
**When** a new threshold is written to Redis `config:scorer_threshold` (via System Config)
**Then** the Scorer picks up the new value on the next scoring cycle without service restart

---

## Epic 2: Data Ingestion & Signal Filtering

The pipeline collects posts from three sources, filters noise, deduplicates, enforces frequency thresholds, strips PII, and publishes clean topics to NATS — end-to-end signal flow from internet to the Validator's inbox.

### Story 2.1: Hacker News Scraper with Batch Flush

As the pipeline operator (Duke),
I want the Scavenger to continuously fetch posts from Hacker News and publish batches to NATS,
So that the downstream pipeline receives a steady flow of HN content.

**Acceptance Criteria:**

**Given** the Scavenger service starts
**When** it connects to the HN Firebase API (`https://hacker-news.firebaseio.com/v0/`)
**Then** it fetches top story IDs and iterates item detail endpoints with a 30-second HTTP timeout on every request (never `http.DefaultClient`)

**Given** the Scavenger is collecting posts
**When** the accumulated count reaches 500 posts OR 30 minutes have elapsed since the last flush, whichever comes first
**Then** it publishes one batch to NATS subject `raw_social_posts` with envelope `{batch_id: uuid, source: "hackernews", collected_at: unix_int64, posts: [{text: string, timestamp: unix_int64}]}`
**And** the `posts[].text` field contains only post title/text — no author, username, or user ID fields ever included in the envelope

**Given** a batch is published
**When** NATS is unavailable
**Then** the Scavenger logs the error via zerolog with structured fields and retries the publish after a delay — it does not crash

**Given** the Scavenger scheduler uses `time.NewTicker` for collection cadence
**When** a collection cycle runs longer than the tick interval
**Then** the next tick fires at its scheduled time without drift (never `time.Sleep` compounding)

**Given** the Scavenger text-parsing path
**When** building batch payloads
**Then** a `sync.Pool` of `*bytes.Buffer` is used; each buffer is `Reset()` before use and returned to the pool via `defer pool.Put(buf)`

**Given** the Scavenger service runs for 1 hour
**When** heap usage is sampled via pprof at the start and end
**Then** heap growth is below 5MB (no buffer accumulation)

---

### Story 2.2: Reddit Scraper with Rate Limiting and Graceful Degradation

As the pipeline operator (Duke),
I want the Scavenger to fetch posts from Reddit with proper rate limiting and to continue operating without Reddit when it is unavailable,
So that Reddit access issues never halt the entire collection cycle.

**Acceptance Criteria:**

**Given** the Scavenger is fetching from Reddit
**When** making requests to the public JSON API (`reddit.com/r/{sub}.json`)
**Then** the rate is capped at ≤30 requests/minute using `time.NewTicker`; `http.Client` has a 30-second timeout

**Given** Reddit returns HTTP 429
**When** the first 429 is received
**Then** the Scavenger applies exponential backoff starting at 60 seconds, doubling on each subsequent 429, up to a maximum of 30-minute wait between retries

**Given** Reddit has been returning 429 for more than 2 continuous hours
**When** the 2-hour threshold is crossed
**Then** Reddit scraping is paused for 12 hours, a zerolog `warn` event is emitted with `{"event":"reddit_paused","duration_hours":12,"reason":"429_sustained"}`, and the Scavenger continues collecting from HN and Google News without interruption

**Given** any Reddit request returns a non-200, non-429 error (network failure, 5xx)
**When** the error occurs
**Then** the Reddit source logs the error and skips to the next subreddit — HN and Google News collection in the same cycle continue unaffected (NFR-I1 per-source isolation)

**Given** Reddit scraping is paused or failing
**When** the batch flush time arrives
**Then** a batch is published to NATS containing only HN and/or Google News posts — the batch is not withheld

**Given** the Scavenger resumes Reddit after a pause
**When** the first successful Reddit batch arrives
**Then** a zerolog `info` event is emitted confirming Reddit recovery with timestamp

---

### Story 2.3: Google News RSS Scraper

As the pipeline operator (Duke),
I want the Scavenger to fetch posts from Google News RSS feeds for configured search terms,
So that the pipeline captures news-signal content alongside community posts.

**Acceptance Criteria:**

**Given** a configured list of search terms in the Scavenger config
**When** the collection cycle runs
**Then** each term fetches `https://news.google.com/rss/search?q={term}&hl=en` with a 30-second HTTP timeout

**Given** a Google News RSS response
**When** parsed
**Then** article titles and snippets are extracted as `posts[].text`; all date fields are converted to Unix epoch `int64`; no author or source attribution fields are included in the batch envelope

**Given** a Google News RSS request times out or returns a non-200 response
**When** the error occurs
**Then** the Google News source logs the error via zerolog and the remaining sources in the same collection cycle continue without interruption

**Given** posts from all three sources are combined in the batch
**When** the batch is published to NATS
**Then** the `source` field in the envelope correctly identifies `"hackernews"`, `"reddit"`, or `"googlenews"` per post origin

---

### Story 2.4: Sanitizer — GDPR Stripping and Stop-Word Blacklist Filter

As the pipeline operator (Duke),
I want the Sanitizer to strip all user identity data from incoming posts and filter out stop-word matches before any downstream processing,
So that no PII crosses the `clean_topics` boundary and noise terms are removed at the earliest possible stage.

**Acceptance Criteria:**

**Given** the Sanitizer subscribes to NATS `raw_social_posts`
**When** the subscription is established
**Then** the Sanitizer is subscribed before the Scavenger begins publishing (enforced by systemd `After=` ordering; Sanitizer logs `"nats subscriber ready"` on startup)

**Given** a batch message is received from `raw_social_posts`
**When** processing begins
**Then** as the FIRST operation, all username patterns (`u/`, `@`, handle-like tokens) and numeric user ID fields are stripped from every `posts[].text` using regex — no user identity data is retained in any downstream representation

**Given** the Redis blacklist Set `blacklist` is loaded
**When** a post's text is checked against the blacklist
**Then** any post containing a blacklisted term (case-insensitive match) is discarded; the filter uses a `sync.Pool` of `*bytes.Buffer` for string operations

**Given** the Redis blacklist Set
**When** the Sanitizer starts
**Then** the full blacklist is loaded into memory at startup; it is refreshed from Redis before each batch processing cycle (picks up new terms added via System Config)

**Given** a batch of 500 posts is processed
**When** blacklist filtering completes
**Then** a zerolog `info` event logs `{"filtered_by_blacklist": N, "remaining": M}` with structured fields — no `fmt.Printf` in production paths

**Given** a network error occurs connecting to Redis
**When** the Sanitizer attempts to refresh the blacklist
**Then** it uses the last known in-memory blacklist and logs a zerolog `warn` — it does not crash or block NATS consumption

---

### Story 2.5: Sanitizer — Deduplication, Frequency Threshold, and TTL Purge

As the pipeline operator (Duke),
I want the Sanitizer to collapse duplicate posts, discard low-frequency signals, and auto-expire sub-threshold data,
So that only genuinely recurring signals reach the Validator.

**Acceptance Criteria:**

**Given** a set of posts from the current batch plus recent batches
**When** near-duplicate detection runs (Go hash comparison on normalized text)
**Then** posts with identical or near-identical content are collapsed into a single record with a `count` field reflecting how many duplicates were merged

**Given** a keyword cluster is tracked across batches
**When** its occurrence count is evaluated against the frequency threshold (default: 5 times/hour, configurable)
**Then** clusters appearing fewer than the threshold times/hour are excluded from the `clean_topics` output

**Given** a keyword cluster falls below the frequency threshold
**When** it is excluded
**Then** its Redis key `hot:{keyword}` is written with a 1-hour TTL — Redis auto-expires it without manual cleanup (FR9)

**Given** a keyword cluster meets the frequency threshold
**When** it is ready to publish
**Then** it is published to NATS `clean_topics` with envelope `{batch_id: uuid, source: string, collected_at: unix_int64, posts: [{text: string, timestamp: unix_int64}]}` — no username or user ID fields in any post record

**Given** the Sanitizer processes a batch
**When** all filtering, deduplication, and thresholding is complete
**Then** a zerolog `info` event logs the full funnel: `{"received": N, "after_blacklist": M, "after_dedup": K, "after_threshold": J, "published_to_clean_topics": J}`

**Given** the Sanitizer service runs for 2 hours under test load
**When** heap usage is sampled via pprof
**Then** RSS stays below 30MB (NFR-P5); goroutine count is stable within ±10% after first 10 minutes

---

## Epic 1: Project Foundation & Local Dev Environment

Team can run a local development environment with all infrastructure services and a working Go monorepo and React app scaffold — ready for feature development.

### Story 1.1: Go Monorepo Initialization with Shared Internal Packages

As a developer (Duke),
I want a properly initialized Go monorepo with shared internal packages for data models, configuration, NATS, and Redis clients,
So that all 5 pipeline services can be built on a consistent foundation without duplicate code.

**Acceptance Criteria:**

**Given** the project directory is empty
**When** `go mod init github.com/team/trendsqueeze` is run
**Then** a `go.mod` exists at the root with module `github.com/team/trendsqueeze` and Go 1.24+ version requirement

**Given** the Go module is initialized
**When** `internal/models` package is built
**Then** it exports `OpportunityCard`, `Batch`, `Post`, and `SystemHealth` structs with all fields matching the PRD data schemas, snake_case JSON struct tags, and Unix epoch `int64` for all timestamp fields

**Given** the Go module is initialized
**When** `internal/config` package is built
**Then** it exports a `Config` struct and `Load()` function that reads from environment variables, returning typed config values for NATS URL, Redis URL, VictoriaMetrics URL, port numbers, and LLM settings

**Given** the Go module is initialized
**When** `internal/nats` package is built
**Then** it exports a `Connect(ctx context.Context, cfg config.Config) (*nats.Conn, error)` function that logs connect/disconnect events via zerolog with structured fields

**Given** the Go module is initialized
**When** `internal/redis` package is built
**Then** it exports a `NewClient(cfg config.Config) *redis.Client` function returning a configured client

**Given** any shared package I/O function
**When** the function signature is examined
**Then** `context.Context` is the first parameter on every function that performs network or DB operations

**Given** any error returned from a shared package
**When** the error is wrapped
**Then** it uses `fmt.Errorf("FunctionName: %w", err)` format — never bare `return err`

**Given** all packages are built with `CGO_ENABLED=0 GOARCH=arm64 GOOS=linux go build ./...`
**When** the build completes
**Then** zero compilation errors and zero CGO dependencies (pure Go only — `modernc.org/sqlite` not `go-sqlite3`)

---

### Story 1.2: Local Development Infrastructure

As a developer,
I want a docker-compose setup for NATS, Redis, and VictoriaMetrics that mirrors Pi network bindings,
So that I can develop and test all pipeline services locally without installing system services.

**Acceptance Criteria:**

**Given** a `docker-compose.yml` at the project root
**When** `docker compose up -d` is run
**Then** NATS is reachable at `127.0.0.1:4222`, Redis at `127.0.0.1:6379`, and VictoriaMetrics at `127.0.0.1:8428`

**Given** all three services are running
**When** a Go service subscribes to NATS with `NATS_URL=nats://127.0.0.1:4222`
**Then** the subscription succeeds without error

**Given** VictoriaMetrics is running
**When** a Prometheus-format metric is POST'd to `http://127.0.0.1:8428/api/v1/import/prometheus`
**Then** the response is 204 No Content and the metric is queryable via `/api/v1/query`

**Given** the `docker-compose.yml`
**When** reviewed
**Then** no service binds to `0.0.0.0` — all bind to `127.0.0.1` for Pi network-binding parity

**Given** a `Makefile` at the project root
**When** `make dev-up` is run
**Then** docker compose starts all three services; `make dev-down` stops and removes them

---

### Story 1.3: Vite React Dashboard Scaffold

As a developer (scobru),
I want a fully configured Vite + React 19 + TypeScript project with all required libraries and a working API proxy,
So that dashboard pages can be built against the Go API without CORS issues or library conflicts.

**Acceptance Criteria:**

**Given** `trendsqueeze-dashboard/` is initialized via `pnpm create vite@latest -- --template react-ts`
**When** `pnpm run dev` is run
**Then** the Vite dev server starts at `localhost:5173` with zero errors

**Given** `vite.config.ts` is configured
**When** examined
**Then** it contains a server proxy rule routing `/api` → `http://localhost:8080` with `changeOrigin: true`

**Given** shadcn/ui is initialized via `pnpm dlx shadcn@latest init`
**When** `pnpm run build` is run
**Then** build completes with zero errors and zero style conflicts (Tailwind v4 via `@tailwindcss/vite` plugin — no `tailwind.config.js`)

**Given** `package.json`
**When** examined
**Then** it includes: `@tanstack/react-query@^5`, `@tanstack/react-router@^1`, `zustand`, `echarts`, `echarts-for-react`

**Given** TanStack Router file-based routing
**When** `src/routes/__root.tsx` is created
**Then** it renders a root layout wrapper with a placeholder `<StatusDot />` component always visible — not inside any route

**Given** TypeScript strict mode is enabled in `tsconfig.json`
**When** `pnpm run build` is run
**Then** zero TypeScript errors

**Given** a `src/types/api.ts` file
**When** created
**Then** it exports TypeScript interfaces mirroring the API response schemas with `snake_case` field names — no client-side camelCase transformation
