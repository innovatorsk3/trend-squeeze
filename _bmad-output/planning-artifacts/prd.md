---
stepsCompleted: ["step-01-init", "step-02-discovery", "step-02b-vision", "step-02c-executive-summary", "step-03-success", "step-04-journeys", "step-05-domain", "step-06-innovation", "step-07-project-type", "step-08-scoping", "step-09-functional", "step-10-nonfunctional", "step-11-polish"]
releaseMode: phased
inputDocuments:
  - "_bmad-output/planning-artifacts/product-brief-squeeze.md"
  - "_bmad-output/planning-artifacts/product-brief-squeeze-distillate.md"
workflowType: 'prd'
classification:
  projectType: web_app+api_backend
  domain: general
  complexity: medium
  projectContext: greenfield
---

# Product Requirements Document - TrendSqueeze

**Author:** Duke
**Date:** 2026-05-14

## Executive Summary

TrendSqueeze is a self-hosted, zero-data-cost intelligence pipeline that converts public online discussion into validated business opportunity cards. The system continuously scrapes global English-language communities (Hacker News, Reddit, Google News RSS), filters signal from noise, cross-validates against real search demand via Google APIs, and invokes an LLM to generate structured opportunity cards — each containing a core problem statement, target audience, monetization rationale, SaaS ideas, and content angles. Output surfaces on a minimal Next.js dashboard for a 3-person internal team.

The bottleneck: a lean team that can build has no systematic way to decide *what* to build. Manual community research takes hours per session with no structured output. Enterprise social listening tools (Brandwatch, Mention) cost $1,000+/month and produce marketing-oriented brand reports, not product opportunity signals. Published trend reports are 6–12 months stale by the time they're actionable. TrendSqueeze replaces ad-hoc research with an always-on, automated pipeline that delivers ranked, validated opportunities each week.

The strategic flywheel: TrendSqueeze surfaces validated pain points → team builds micro-apps targeting those pains → micro-apps run paid ads → ads funnel users to a future flagship product. TrendSqueeze is the infrastructure layer that feeds this flywheel before the flagship product is defined.

### What Makes This Special

TrendSqueeze is the only tool that closes the full research loop in a single pipeline: discovery (social scraping) → validation (Google Trends Breakout gate, >100% growth in 7–30 days) → structuring (LLM strict-JSON output contract). Existing tools address one of these three stages; none chain them. The hard Breakout gate prevents the team from acting on viral noise rather than genuine rising demand. The strict JSON contract (`core_problem`, `target_audience`, `business_insight`, `saas_ideas[]`, `content_angles[]`) makes every insight card immediately usable — parseable, storable, and comparable over time.

All data ingestion sources are free and require no API keys (HN Firebase API, Reddit public JSON, Google News RSS, Google Autocomplete, Google Trends unofficial scraping). The system runs on Raspberry Pi-class hardware (<2GB RAM), eliminating cloud infrastructure costs until the team chooses to scale. The LLM provider is runtime-switchable (OpenAI / Gemini / Claude) to avoid vendor lock-in and allow cost/quality optimization.

The timing enabler: LLM API costs dropped dramatically in 2024–2025 (GPT-4o mini, Gemini Flash), making AI analysis of every validated trend affordable on constrained hardware. This architecture was not economically viable for a 3-person team two years ago.

## Success Criteria

### User Success

- Team receives ≥5 validated opportunity cards per week across both queues
- **Content queue** cards surface during trend spike window — team can publish blog post or social thread within 72 hours of card generation
- **Product queue** cards surface early-signal opportunities before peak — team has lead time to evaluate and decide before the window closes
- At least 1 micro-app idea per quarter is pursued directly from a TrendSqueeze Product queue card
- "Aha moment": team opens dashboard and immediately sees ranked cards with heat badges — no manual triage required before acting

### Business Success

- **3-month target:** Pipeline running 24/7 on Raspberry Pi with zero manual intervention; team acting on ≥1 opportunity/month (content or product)
- **12-month target:** ≥1 micro-app shipped and live, sourced from a TrendSqueeze insight card; micro-app running paid ads
- Flywheel activated: TrendSqueeze insights → micro-apps → ad revenue → future flagship product funding

### Technical Success

- Go worker cluster runs 48+ hours continuously on <2GB RAM node without crash or memory growth; mandatory audit of all `os/exec` calls and `sync.Pool` usage
- Dashboard trend chart renders in <1.5 seconds from VictoriaMetrics query to screen
- AI Brain module produces valid JSON on >90% of calls (≤10% retry rate); 3-retry mechanism catches remainder
- Pre-LLM scoring algorithm gates all LLM calls — LLM invoked only when composite score exceeds threshold, not on every Breakout keyword
- Keywords with frequency <5/hour auto-purged from Redis via TTL before reaching scoring stage
- Elimination filter (default-on) hides cards where `saas_ideas[]` require third-party integrations, compliance, or marketplace approval

### Measurable Outcomes

| Metric | Target |
|---|---|
| Validated cards delivered per week | ≥ 5 (split: content + product queues) |
| AI JSON validity rate | > 90% |
| Dashboard chart render time | < 1.5 seconds |
| Go worker uptime on <2GB RAM | 48+ hours continuous |
| Micro-app ideas acted on per quarter | ≥ 1 |
| LLM calls per day | Gated by scorer threshold — not fixed, cost-controlled |

## Product Scope

### MVP — Minimum Viable Product

- **The Scavenger:** Hacker News (Firebase API) + Reddit (public JSON API) + Google News RSS — all free, zero API keys required; cronjob-based, batch 500 posts → NATS `raw_social_posts`; timeout flush: 500 posts OR 30 minutes whichever comes first
- **The Sanitizer:** Redis stop-word blacklist, Go hash deduplication (collapses near-duplicates with `count` field), frequency threshold >5×/hour; sub-threshold auto-purged via Redis TTL → NATS `clean_topics`
- **The Validator:** Google Autocomplete + Google Trends (rate-limited scraping); hard Breakout gate >100% growth in 7–30 days; passes to Scorer only
- **Pre-LLM Scorer:** Composite algorithm — `(GT_slope × 0.30) + (freq_velocity × 0.25) + (cross_source × 0.20) + (novelty × 0.15) + (recency × 0.10)`; penalizes declining slope (-20%); LLM called only when score exceeds configured threshold
- **The Brain:** LLM API (OpenAI / Gemini / Claude, runtime-switchable); 20 source posts per call; strict JSON output contract with 3-retry; writes to opportunity store
- **Dashboard:**
  - Two separate queues: Content cards (sorted by recency + slope peak) and Product cards (sorted by novelty + cross-source + monetization proximity)
  - Heat badge (red/orange/yellow) + composite score per card
  - Elimination filter (default-on): hides cards requiring integrations, compliance, or marketplace approval
  - Pin to Backlog (SQLite persistence)
  - Market Heatmap (VictoriaMetrics, Canvas/WebGL, 6-month history)
  - System Config: LLM API keys, scorer threshold, stop-word blacklist editor

### Growth Features (Post-MVP)

- Vietnamese market sources: VOZ Forums (F17, F33, Box CNTT), Viblo, Spiderum, Facebook Groups (Phase 2)
- IndieHackers scraping — evaluate stability before committing (Phase 2)
- Push/email notification when a card exceeds a high-score threshold
- Monetization proximity scoring enhancement: audience purchase-intent signal from Google Autocomplete commercial modifiers
- Multi-user access for team of 3 with per-user backlog

### Vision (Future)

- Open TrendSqueeze as a subscription product for Vietnamese and SEA indie developers — Phase 3
- Seasonal pattern analysis from VictoriaMetrics historical data
- Cloud deployment option with auto-scaling once Pi-validation passes
- Automated content drafting: Content queue cards → AI drafts first version of blog post or Twitter thread

## User Journeys

### Journey 1 — Opportunity Reviewer: "Monday Morning Signal" (Primary — Happy Path)

**Persona:** scobru, frontend developer. Can ship fast but needs validated signal on what to build next.

**Opening Scene:** scobru opens the TrendSqueeze dashboard at 9am Monday. A persistent green status dot in the top bar confirms all pipeline services are healthy and the last run was 47 minutes ago. Three new cards sit in the Product queue with red heat badges — all scored above 0.85.

**Rising Action:** He clicks the top card: "Developers can't get structured data out of LLMs without hours of prompt engineering." The card is marked "In Review" automatically the moment he opens it — teammates will see he's already looking at this one. He reads `saas_ideas[]` and `content_angles[]`, opens two ideas in new tabs. His phone buzzes; he closes the laptop. Two hours later he returns — the dashboard remembers where he was, card still expanded and marked "In Review — scobru." The trend chart shows +140% Google Trends slope, rising steadily for 3 weeks.

**Climax:** He clicks "Pin to Backlog." The system captures the trend state at pin time: "Pinned at +140% slope." He copies a card permalink and drops it in team Slack — the link renders the card preview inline, no manual copy-pasting.

**Resolution:** Thursday the team has a 30-minute scoping call using the pinned card as the source of truth. scobru marks the card "Shipped" in the backlog after the landing page goes live Friday. The flywheel has turned once.

**Capabilities revealed:** Dual queue UI with trajectory-based heat badges, persistent pipeline status dot (green/yellow/red, always visible), card detail view, "In Review" user-attributed state, session continuity (last viewed position restored), trend chart per card, Pin to Backlog with trend-at-pin capture, card permalink share, Backlog "Shipped" lifecycle state.

---

### Journey 2 — Opportunity Reviewer: "Content Window Closing" (Primary — Time-Pressure Edge Case)

**Persona:** Duke, between backend tasks on a Tuesday afternoon.

**Opening Scene:** Duke checks the Content queue. A card appeared 18 hours ago — yellow badge, score 0.71. Below the card title: **"~6 hours remaining in window"** — calculated from the slope decline rate. The trend is real but fading.

**Rising Action:** He reads `content_angles[]` — three strong thread hooks. The trend chart confirms the slope peaked Tuesday 3am and is now declining. Duke knows from the window indicator he has until tonight.

**Climax:** He drafts a blog post from one of the content angles and publishes by 6pm. He tags the card "Content Published" with the post URL.

**Resolution:** 72 hours later the post drove solid organic traffic. He marks the card outcome "Hit." Over time, hit/miss tags reveal which content angle patterns actually resonate.

**Capabilities revealed:** Content queue sorted by recency + slope peak, slope-derived "estimated window remaining" indicator, heat badge reflecting current trajectory (yellow = fading), card timestamps, content outcome tagging (Published + URL → Hit/Miss).

---

### Journey 3 — Pipeline Operator: "Stop-Word Pollution" (Admin — Configuration)

**Persona:** Duke, one week after deployment. Eight of twelve new cards are about "ChatGPT prompting tips."

**Opening Scene:** Duke opens System Config → Stop-Word Blacklist editor.

**Rising Action:** He types "chatgpt" and "prompt engineering," saves. The editor confirms: "Written to Redis. Effect applies to next Sanitizer batch." Impact preview shows: "These terms appeared in **847 posts** in the last 7 days — estimated **4 cards/day** reduction at current pipeline volume."

**Climax:** Duke checks the Config Audit Log: "chatgpt added by Duke — 2026-05-14 14:03." Next morning — 4 new cards, all relevant. VictoriaMetrics pipeline metrics confirm "filtered by blacklist: 847 posts" in the 24-hour window.

**Resolution:** Over the first month, Duke refines ~20 stop-words. The pipeline gets progressively more relevant. Every change is logged and reversible.

**Capabilities revealed:** Blacklist editor with immediate Redis write + confirmation, term impact preview, Config Audit Log (every change timestamped + user-attributed), scorer threshold control with historical impact preview, LLM API key management.

---

### Journey 4 — Pipeline Operator: "Silent Degradation" (Ops — Reactive Monitoring)

**Persona:** Duke, a Wednesday afternoon three weeks into production.

**Opening Scene:** Duke opens the dashboard. The persistent status dot is **yellow**. Tooltip: "Reddit scraper in 429 backoff since Monday 11am. Last successful batch: 2 days ago. HN and Google News running normally."

**Rising Action:** He clicks the dot to reach the full System Health page. NATS, Redis, VictoriaMetrics, Brain — all healthy. Reddit backoff timer is stuck: `{"event":"backoff","duration_s":86400,"attempt":15}`. A bug in the exponential backoff calculation — it's compounding without resetting on success.

**Climax:** Duke patches the Scavenger logic, restarts the service. Yellow dot returns to green within 5 minutes.

**Resolution:** Duke had not noticed the Reddit issue for 2 days. The dashboard status dot surfaced it passively — he would otherwise only have found it by proactively SSHing to the Pi.

**Capabilities revealed:** Persistent pipeline status dot on dashboard (not a separate page), tooltip with one-line degraded-state summary, full System Health page with per-service status and last-seen timestamps, structured JSON logging in all Go services, per-source "last successful batch" timestamp.

---

### Journey 5 — Pipeline Operator: "First Run Dead End" (Onboarding — Critical Setup)

**Persona:** Duke, first 30 minutes after deploying TrendSqueeze to the Pi.

**Opening Scene:** Duke opens the dashboard for the first time. Instead of blank queues, a **Setup Checklist** is displayed: Redis ✅, NATS ✅, VictoriaMetrics ✅, Gemini API Key ❌, Google Trends ⚠️ (untested). A "Run Pipeline Now" button sits at the bottom.

**Rising Action:** Duke adds the Gemini API key in System Config — checklist updates live. He clicks "Run Pipeline Now." A status panel tracks real-time progress: "Scavenger… 487 posts. Sanitizer… 43 topics. Validator… 7 breakout keywords. Brain… 3 cards generated."

**Climax:** Both queues populate. Setup Checklist disappears; normal dashboard view takes over.

**Resolution:** Duke knows the pipeline works end-to-end before the first cron cycle fires. Any failure would have appeared in the status panel with a specific service name and log excerpt — not a silent empty dashboard.

**Capabilities revealed:** Setup Checklist component (visible until all integrations confirmed green), manual "Run Pipeline Now" trigger, real-time pipeline run status panel (per-stage progress), first-run empty state distinct from steady-state empty, diagnostic messages distinguishing "working, no signal" from "pipeline error in [service]."

---

### Journey 6 — Team: "The Micro-App Commit" (Product Decision — Flywheel Activation)

**Persona:** scobru (pins card Monday), Duke (reviews Wednesday), both (go/no-go Thursday).

**Opening Scene:** Three Product queue cards are pinned in the Backlog — all attributed to scobru with pinned-at scores. One card's score has decayed from 0.85 to 0.51; its badge has gone yellow.

**Rising Action:** Duke adds a note: "Trend fading — lower priority." He marks the top card "Discuss" — a flag that notifies the team in Slack with a card permalink. Thursday scoping call: the team reviews together. Duke toggles the Elimination filter off temporarily to see all `saas_ideas[]` including the marketplace-gated ones. They pick one idea. Duke marks the card "Building."

**Resolution:** The Backlog records: "Building — Micro-App #1 — started 2026-05-14." Three months later, the team can trace exactly which TrendSqueeze card triggered which micro-app.

**Capabilities revealed:** Backlog page with user attribution on all actions, freshness decay on pinned cards (current vs. pinned-at score/badge), per-card note field (user-attributed), "Discuss" flag → Slack notification, Elimination filter per-card toggle, card lifecycle states (In Review → Pinned → Discuss → Building → Shipped → Dismissed), "Dismissed" state visible to team (not silently deleted).

---

### Journey 7 — Pipeline Operator: "Weekly Throughput Audit" (Success Metric Monitoring)

**Persona:** Duke, Friday afternoon. Target: ≥5 validated cards/week.

**Opening Scene:** Duke opens System Health → Pipeline Metrics. This week: 3 cards generated (target: 5). Funnel view: 12,400 posts scraped → 847 survived Sanitizer → 38 passed Validator → 12 passed Scorer → 3 survived Brain (9 failed JSON validation and hit retry limit). Brain retry failure rate this week: 75% — far above the >90% success target.

**Rising Action:** Duke checks Brain error logs. Gemini Flash is now wrapping JSON in markdown fences (` ```json `) after a model update. He updates the system prompt: "NO markdown, raw JSON only."

**Climax:** Manual run triggered. Brain success rate returns to 95%. Three more cards appear within the hour.

**Resolution:** Duke logs the audit: "Brain prompt updated — Gemini output format regression." The funnel view made the bottleneck unambiguous: without it, Duke would have guessed the Validator or Scorer was at fault.

**Capabilities revealed:** Pipeline Metrics tab with full funnel view (per-stage counts and rates), Brain retry failure rate as monitored metric (warning when >10%), weekly card volume vs. ≥5/week target, manual run trigger available from Health page.

---

### Journey Requirements Summary

| Journey | Key Capabilities |
|---|---|
| Monday Morning Signal | Dual queues, trajectory heat badges, "In Review" state, session continuity, permalink share, Backlog lifecycle states |
| Content Window Closing | Content sort logic, slope-derived window estimate, outcome tagging (Hit/Miss) |
| Stop-Word Pollution | Blacklist editor + impact preview, Config Audit Log, scorer threshold preview |
| Silent Degradation | Persistent status dot, Health page, structured logging, pipeline freshness per source |
| First Run Dead End | Setup Checklist, manual run trigger, run status panel, diagnostic empty states |
| The Micro-App Commit | Backlog attribution, freshness decay on pins, note field, Discuss flag, card lifecycle states, per-card filter toggle |
| Weekly Throughput Audit | Pipeline funnel metrics, Brain retry rate, weekly volume vs. target |

**Cross-cutting requirements revealed:**
- Persistent pipeline status dot on dashboard (not a navigable page — always visible)
- Diagnostic empty states — system always distinguishes silence-as-signal from silence-as-failure
- User attribution on all card actions (pinned by, flagged by, dismissed by, notes by)
- Card lifecycle states: In Review → Pinned → Discuss → Building → Shipped → Dismissed
- Config Audit Log — every System Config change timestamped and user-attributed
- Brain retry failure rate as a first-class monitored metric (>10% = visible warning)

## Domain-Specific Requirements

### Compliance & Regulatory

**GDPR — Public Data Scraping**
TrendSqueeze processes public posts from Reddit, Hacker News, and Google News. Under GDPR Article 6(1)(f) (legitimate interest), processing publicly available data is permissible provided personal identifiers are not retained beyond initial processing.

- All usernames, user IDs, account handles, and author metadata must be stripped at the Sanitizer stage — before writing to NATS `clean_topics`. Only post text, source name, and timestamp pass downstream.
- No raw post data containing usernames may be written to VictoriaMetrics, SQLite, or Redis.
- Phase 1 is an internal tool with no external users and no personal data in opportunity cards — GDPR exposure is minimal.

**CFAA — Authorized Access Only**
All Phase 1 data sources are explicitly authorized for programmatic access:

| Source | Authorization basis |
|---|---|
| Hacker News | Official Firebase API — documented, free, unlimited |
| Reddit | Public JSON API — explicitly documented for developer use |
| Google News RSS | Public RSS feed — no auth required |
| Google Autocomplete | Public API — no ToS restriction on read access |
| Google Trends | Unofficial scraping — gray zone; rate-limited access is the mitigation |

- No authenticated scraping of platforms where free-tier access is not explicitly granted (no Twitter/X, no Facebook Groups in Phase 1).
- Scavenger must not bypass rate limits, CAPTCHAs, or access controls on any source.

### Technical Constraints

**Reddit ToS / Civil Litigation Risk (High)**
Reddit is actively litigating against data scrapers (Oct 2025: SerpApi, Oxylabs, Perplexity; June 2025: Anthropic). Reddit's ToS prohibit automated bulk scraping without a data licensing agreement.

- Reddit must be treated as a *supplemental* source. Scavenger must degrade gracefully to HN-only if Reddit access is denied.
- Reddit request rate must not exceed 30 requests/minute.
- Implement exponential backoff with hard cap: if Reddit returns 429 for >2 hours, pause Reddit scraping for 12 hours and log the event.
- Risk accepted for Phase 1. If Reddit sends a cease-and-desist, the source is removed from Scavenger with no architectural changes required.

**Google Trends Rate Limiting**
- Minimum 30-second delay between Google Trends queries per keyword.
- On HTTP 429: back off 30 minutes, then retry. If blocked >4 hours, disable Trends check and pass through Scorer with `GT_slope` weight set to 0.0 (redistributed to remaining factors).
- Log all Google Trends block events with timestamp and keyword.

**LLM Provider Terms**
- Source post content sent to LLM APIs must have usernames stripped (enforced upstream by Sanitizer).
- LLM API keys must never appear in logs, error messages, or opportunity card JSON.

### Risk Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| Reddit source blocked or litigated | High | HN is primary source; Reddit removal requires zero code change |
| Google Trends IP block | Medium | Exponential backoff + degraded Validator mode (Autocomplete-only) |
| LLM API key leaked in logs | Low | `EnvironmentFile=` in systemd; masked display in System Config UI |
| GDPR violation via username retention | Low | Enforced at Sanitizer — usernames never reach downstream storage |
| Google News RSS discontinued | Low | Stable 15+ year track record; low Phase 1 risk |

## Innovation & Novel Patterns

### Detected Innovation Areas

**1. The Closed-Loop Research Pipeline — A Category That Doesn't Exist**

Existing tools address exactly one stage of the research process: Exploding Topics/Glimpse do discovery only; Google Trends does validation only; ChatGPT/Claude do structuring only (requiring a human to bring the topic); Brandwatch/Mention do discovery + sentiment (marketing-oriented, no AI structuring). TrendSqueeze is the only system that closes the full loop automatically: **discovery (social scraping) → validation (Google Trends Breakout gate) → structuring (LLM strict-JSON output contract)**. The innovation is in the pipeline connecting all three without human handoffs.

**2. Pre-LLM Composite Scoring — Algorithmic Intelligence Before AI**

A novel gate pattern that runs *before* expensive AI invocation, filtering signal from noise using weighted quantitative factors:

```
Composite = (GT_slope × 0.30) + (freq_velocity × 0.25) + (cross_source × 0.20) + (novelty × 0.15) + (recency × 0.10)
```

Most LLM-powered tools invoke AI on every input. TrendSqueeze inverts this: the algorithm filters, and LLM is reserved for the small set of validated opportunities that warrant structured analysis. This produces a cost floor and improves output quality simultaneously.

**3. Dual-Queue Temporal Separation**

Content opportunities (72-hour action window) and product opportunities (weeks of evaluation lead time) are encoded as separate queues with different sort semantics:
- **Content queue**: sorted by recency + slope peak (maximize time-sensitive reach)
- **Product queue**: sorted by novelty + cross-source signal + monetization proximity (maximize evaluation lead time)

The same underlying opportunity card surfaces differently depending on the intended action type — making the product immediately actionable without manual triage.

**4. Self-Hosted LLM Multi-Provider Orchestration on Constrained Hardware**

Always-on, multi-provider LLM pipeline (OpenAI/Gemini/Claude, runtime-switchable) on Raspberry Pi-class hardware (<2GB RAM) with a scoring gate controlling invocation frequency. The timing is the innovation: LLM cost collapse (Gemini Flash: $0.15/1M tokens) + Pi hardware maturity + NATS Core as zero-overhead message broker = an always-on AI intelligence pipeline with zero cloud infrastructure cost. This was not economically viable two years ago.

**5. Strict JSON Output Contract with Machine-Comparable Cards**

The opportunity card schema is a typed contract (not freeform AI summary) enforced by 3-retry validation. Every card conforms to the same schema, making cards parseable, storable, and comparable over time. Most AI tools produce freeform summaries that can't be queried or ranked programmatically. TrendSqueeze's strict contract makes the intelligence layer interoperable with future tooling.

### Market Context & Competitive Landscape

Closest competitor: **PainBase** — monitors Reddit/X/ProductHunt 24/7 with AI for indie founders. PainBase does discovery + some AI structuring but relies on expensive data source subscriptions, does not perform Google Trends Breakout validation, and does not enforce a machine-readable output contract. It is a paid SaaS; TrendSqueeze is self-hosted with zero data cost. The competitive moat: free data sources + Breakout gate + scoring gate + strict contract + self-hosted = a system a 3-person team can run indefinitely at near-zero cost.

### Validation Approach

| Innovation | Validation Method | Success Signal |
|---|---|---|
| Closed-loop pipeline | 3-month continuous run | Team acts on ≥1 card/month (content or product) |
| Pre-LLM Scorer gate | LLM call rate monitoring | LLM invoked on <20% of Breakout keywords; >90% JSON validity |
| Dual-queue separation | Team feedback at 4 weeks | Content cards acted on within 72h; Product cards evaluated over 1+ weeks |
| Pi self-hosted pipeline | 48-hour acceptance test | Zero OOM kills, zero crashes, unattended operation |
| Strict JSON contract | AI module retry rate as KPI | Retry rate ≤10% over first month |

### Innovation Risk Mitigation

| Risk | Mitigation |
|---|---|
| Scorer weights miscalibrated | Configurable threshold; team adjusts after first 2 weeks based on queue volume |
| Dual-queue sort semantics don't match team workflow | Sort logic configurable in System Config |
| Breakout gate too strict (no cards generated) | Threshold configurable; can lower from >100% to >50% growth |
| LLM strict JSON contract fails >10% | Explicit JSON-only system prompt; temperature variation across retries |
| Pi hardware insufficient for sustained Brain load | `MemoryMax=` systemd guard; graceful degradation to batch-once-per-hour mode |

## Web Application & API Requirements

### Architecture Overview

Next.js App Router SPA, backed by a Go REST API gateway — the sole external surface exposed to the dashboard. NATS, Redis, and VictoriaMetrics bind exclusively to `127.0.0.1`; no backend service is directly reachable from the browser.

### API Endpoint Specification

**Base path:** `/api/v1/` — versioned from day one.

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/opportunities` | List cards — `?queue=content\|product&limit=50&offset=0` |
| `GET` | `/api/v1/opportunities/:id` | Single card detail |
| `POST` | `/api/v1/opportunities/:id/pin` | Pin card; captures trend-at-pin metadata |
| `PATCH` | `/api/v1/opportunities/:id/status` | Update lifecycle state |
| `POST` | `/api/v1/opportunities/:id/note` | Add/update note on a card |
| `GET` | `/api/v1/backlog` | List backlog cards with freshness data |
| `GET` | `/api/v1/keywords` | Active keywords with composite scores |
| `GET` | `/api/v1/metrics/trend` | VictoriaMetrics range query proxy — `?keyword=&start=&end=&step=` |
| `GET` | `/api/v1/system/health` | Per-service health + pipeline freshness timestamps |
| `GET` | `/api/v1/system/metrics` | Pipeline funnel metrics (scrape counts, filter rates, Brain retry rate, weekly volume) |
| `POST` | `/api/v1/system/run` | Trigger manual pipeline run |
| `GET` | `/api/v1/config` | System config (LLM keys masked, scorer threshold) |
| `PUT` | `/api/v1/config` | Update config |
| `GET` | `/api/v1/config/blacklist` | List stop-word blacklist terms |
| `POST` | `/api/v1/config/blacklist` | Add term — returns impact preview |
| `DELETE` | `/api/v1/config/blacklist/:term` | Remove term |
| `GET` | `/api/v1/config/audit` | Config change audit log |
| `GET` | `/api/v1/opportunities/stream` | SSE — streams new cards as Brain generates them |

### Authentication Model

**Phase 1: No authentication.** Internal tool, LAN-only access. Go API gateway binds to the Pi's LAN address — not public internet. No JWT, no sessions.

**Phase 2 consideration:** HTTP Basic Auth at the API gateway level if exposed beyond LAN — single shared secret in `config.yaml`, no user management system required.

### Data Schemas

**OpportunityCard:**
```json
{
  "id": "uuid",
  "keyword": "string",
  "queue": "content | product",
  "composite_score": 0.85,
  "gt_slope": 1.43,
  "heat": "red | orange | yellow",
  "window_remaining_hours": 6,
  "trend_at_pin": 1.40,
  "status": "new | in_review | pinned | discuss | building | shipped | dismissed",
  "status_by": "duke | scobru",
  "status_at": 1715700000,
  "note": "string | null",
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

**SystemHealth:**
```json
{
  "overall": "green | yellow | red",
  "last_run_at": 1715700000,
  "services": {
    "nats": {"status": "ok", "latency_ms": 2},
    "redis": {"status": "ok"},
    "victoriametrics": {"status": "ok"},
    "reddit": {"status": "backoff", "backoff_until": 1715710000},
    "brain": {"status": "ok", "retry_rate_pct": 4.2}
  },
  "weekly_cards": {"generated": 3, "target": 5}
}
```

### Error Codes

RFC 7807 Problem Details format: `{"type":"string","title":"string","status":400,"detail":"string"}`

| Status | Meaning |
|---|---|
| 400 | Malformed request |
| 404 | Resource not found |
| 409 | State transition conflict |
| 503 | Upstream service unavailable |

### Rate Limits

No rate limits on the dashboard API (internal, 3 users max). External API rate limits are enforced by pipeline services per Domain Requirements.

### Browser Support

Chrome and Firefox latest 2 major versions + Safari 17+. No legacy browser support. SSE (`EventSource`) and ECharts Canvas are natively supported in all targets.

### Responsive Design

Desktop-first (1280px+), readable on tablet (768px+). No mobile-first requirement — team reviews opportunities on desktop.

### Performance Targets

| Interaction | Target |
|---|---|
| Opportunities page initial load | < 2 seconds |
| Market Heatmap chart render | < 1.5 seconds (VictoriaMetrics → screen) |
| Card status update (pin, note, lifecycle) | < 500ms round-trip |
| SSE connection establishment | < 1 second |
| Config save (blacklist update) | < 1 second |

### Real-Time Architecture

SSE for new card stream (server-to-client only). Health and metrics panels use 30-second polling — acceptable latency for operational monitoring.

## Project Scoping & Phased Development

### MVP Strategy & Philosophy

**MVP Approach:** Problem-solving MVP — ship the minimum pipeline that delivers ≥5 validated opportunity cards per week and lets the team act on them. Every feature serves the core loop: discover → validate → act.

**Resource requirements:** Duke (backend, full pipeline) + scobru (frontend, dashboard). 3rd team member role TBD — not a dependency for Phase 1.

**MVP acceptance gate:** 48-hour continuous run on Pi with zero crashes and ≥5 cards generated. Dashboard polish is secondary to pipeline reliability.

### Phase 1 — MVP Feature Set

**Core user journeys supported:** All 7 journeys defined in the User Journeys section above.

**Must-Have Capabilities:** As specified in Product Scope → MVP, assigned by owner:

| Owner | Responsibility |
|---|---|
| Duke (backend) | Scavenger, Sanitizer, Validator, Pre-LLM Scorer, Brain, Go API Gateway (18 endpoints + SSE), systemd Pi deployment |
| scobru (frontend) | Dual-queue dashboard, card detail view, Market Heatmap (ECharts), Backlog page, System Config (keys + blacklist + scorer threshold), Setup Checklist, Health page, Pipeline Metrics page |

**Nice-to-Have Capabilities (Phase 1.5 — sprint after MVP validation):**

| Feature | Why deferred | Risk |
|---|---|---|
| Full card lifecycle states (Discuss / Building / Shipped) | Pin + note is sufficient for 3-person coordination | Low |
| User attribution on card actions | Internal tool — team knows who acted | Low |
| Config Audit Log | Manual review is fallback | Low |
| "Discuss" flag → Slack notification | Manual card permalink sharing works for MVP | Low |
| Session continuity (last viewed position) | Minor UX friction, not a blocker | Low |
| Content outcome tagging (Hit/Miss) | Valuable feedback loop but manual tracking acceptable initially | Medium |

### Phase 2 — Growth (Post-MVP Validation)

*Activated after:* ≥1 micro-app shipped or ≥3 months continuous operation.

- Vietnamese market sources: VOZ Forums, Viblo, Spiderum
- Facebook Groups scraping (evaluate unofficial API stability first)
- IndieHackers scraping (evaluate stability before committing)
- Push/email notifications on high-score cards
- Monetization proximity scoring enhancement
- Multi-user access (per-user backlog, shared feed)

### Phase 3 — Vision (External Product)

- Open TrendSqueeze as subscription product for Vietnamese and SEA indie developers
- Seasonal pattern analysis from VictoriaMetrics historical data
- Cloud deployment with auto-scaling
- Automated content drafting (Content queue → AI drafts blog post/thread)

### Risk Mitigation Strategy

**Technical risks:**
- Brain LLM retry storms on Pi → `MemoryMax=` systemd guard + 2-second minimum inter-call delay
- Reddit litigation / access revocation → HN-primary architecture; Reddit removal = zero code change
- VictoriaMetrics OOM on Pi → `-maxIngestionRate=10000` + `MemoryMax=500M` systemd guard

**Market risks:**
- Team doesn't act on cards → 4-week review checkpoint; tune scorer threshold and Elimination filter if <1 card acted on
- Card quality too low → Elimination filter (default-on) blocks impractical saas_ideas

**Resource risks:**
- Duke unavailable mid-build → pipeline modules are independent; each can be delivered and tested separately
- Pi hardware failure → USB SSD for VictoriaMetrics; daily `rsync` backup

## Functional Requirements

### Data Collection

- **FR1:** System can collect posts from Hacker News via its official public API on a scheduled basis
- **FR2:** System can collect posts from Reddit via the public JSON API, with graceful degradation when Reddit is unavailable or rate-limited
- **FR3:** System can collect posts from Google News RSS feeds on a scheduled basis
- **FR4:** System can batch collected posts into groups before passing them downstream, flushing a batch after a configurable post count or time limit, whichever comes first
- **FR5:** System can continue collecting from remaining sources when any individual source fails or is rate-limited, without halting the collection cycle

### Signal Filtering & Deduplication

- **FR6:** System can filter posts against a configurable stop-word blacklist before processing
- **FR7:** System can collapse near-duplicate posts into a single record with an occurrence count field
- **FR8:** System can discard post clusters that appear fewer than a configurable number of times per hour
- **FR9:** System can automatically expire sub-threshold keyword data after a configurable time period without manual intervention
- **FR10:** System can strip all user identity metadata (usernames, user IDs, account handles) from posts before any downstream processing or storage

### Trend Validation & Scoring

- **FR11:** System can validate keyword search intent by querying Google Autocomplete
- **FR12:** System can measure keyword trend growth by querying Google Trends, with exponential backoff when rate-limited
- **FR13:** System can reject keywords that do not meet a configurable minimum trend growth threshold within a configurable time window
- **FR14:** System can fall back to Autocomplete-only validation when Google Trends is unavailable, with reduced scoring weight for the trend slope factor
- **FR15:** System can record keyword frequency and trend data as time-series measurements with timestamp and source metadata
- **FR16:** System can compute a composite opportunity score per keyword from multiple weighted signals (trend slope, frequency velocity, cross-source presence, novelty, recency)
- **FR17:** System can penalize keywords with a declining trend slope in the composite score calculation
- **FR18:** System can gate AI invocation to keywords that exceed a configurable composite score threshold

### AI Opportunity Analysis

- **FR19:** System can generate a structured business opportunity card from a validated keyword cluster and a sample of its source posts
- **FR20:** System can enforce a strict JSON output schema on all AI-generated cards (core problem, target audience, business insight, SaaS ideas, content angles)
- **FR21:** System can retry AI generation up to 3 times with varying parameters when output schema validation fails, and discard the result if all retries fail
- **FR22:** System can route AI generation requests to any of multiple supported LLM providers based on runtime configuration
- **FR23:** System can classify each generated card into a Content queue or Product queue based on scoring factors
- **FR24:** System can persist opportunity cards with keyword, composite score, trend slope, source list, queue classification, and creation timestamp

### Opportunity Discovery

- **FR25:** Team member can browse opportunity cards in a Content queue ordered by recency and trend slope peak
- **FR26:** Team member can browse opportunity cards in a Product queue ordered by novelty, cross-source signal strength, and monetization proximity
- **FR27:** Team member can view a visual urgency indicator per card that reflects the card's current trend trajectory (rising, peak, declining)
- **FR28:** Team member can view an estimated time remaining before a content opportunity window closes, derived from the current slope decline rate
- **FR29:** Team member can read the full structured content of an opportunity card including all output fields
- **FR30:** Team member can view a trend trajectory chart per card showing historical keyword frequency over a configurable time range
- **FR31:** Team member can filter the opportunity queue to hide cards whose SaaS ideas require third-party integrations, regulatory compliance, or marketplace approval
- **FR32:** Team member can toggle the elimination filter per-card to temporarily reveal filtered content
- **FR33:** Team member can share a direct permalink to any opportunity card
- **FR34:** System can mark an opportunity card as being actively reviewed when a team member opens it, and display that status to other team members

### Backlog & Decision Tracking

- **FR35:** Team member can save an opportunity card to a shared team backlog
- **FR36:** System can record the trend score and slope at the moment a card is saved to the backlog
- **FR37:** Team member can view the current trend state of a backlog card compared to its state when it was saved
- **FR38:** Team member can add a text note to any opportunity card
- **FR39:** Team member can update the lifecycle status of a backlog card across defined states (Pinned, Discuss, Building, Shipped, Dismissed)
- **FR40:** System can record and display the user and timestamp for each card action (save, status change, note)
- **FR41:** Dismissed cards remain visible to all team members rather than being permanently deleted
- **FR42:** Team member can tag a published content piece to its source opportunity card and record the content outcome

### Pipeline Monitoring

- **FR43:** System can display a persistent real-time indicator of overall pipeline health visible on the main dashboard without requiring navigation
- **FR44:** Team member can view the detailed health status of each pipeline service including last successful operation timestamp
- **FR45:** Team member can view the last successful data collection timestamp per source
- **FR46:** Team member can view the pipeline processing funnel showing throughput at each stage (collection → filtering → validation → scoring → AI generation)
- **FR47:** Team member can view the AI generation retry failure rate as a monitored metric
- **FR48:** Team member can view weekly opportunity card generation volume compared to the ≥5/week target
- **FR49:** Team member can trigger a manual pipeline run on demand
- **FR50:** System can display a diagnostic message in an empty opportunity queue that distinguishes between a successful pipeline run with no qualifying signals versus a pipeline error

### System Administration

- **FR51:** Administrator can add terms to the stop-word blacklist, with the change taking effect in the next processing cycle
- **FR52:** System can display the estimated reduction in daily card volume before a stop-word term is committed
- **FR53:** Administrator can remove terms from the stop-word blacklist
- **FR54:** Administrator can view a chronological log of all configuration changes with timestamps and user attribution
- **FR55:** Administrator can configure and store API credentials for each supported LLM provider
- **FR56:** Administrator can switch the active LLM provider at runtime without service restart
- **FR57:** Administrator can configure the composite score threshold that determines when AI analysis is invoked
- **FR58:** System can display a first-run setup checklist until all required service integrations are confirmed active
- **FR59:** System can display real-time progress of a manual pipeline run with per-stage status

## Non-Functional Requirements

### Performance

- **NFR-P1:** Market Heatmap trend chart renders within **1.5 seconds** from VictoriaMetrics query to screen, at desktop resolution with 6 months of daily-resolution data
- **NFR-P2:** Opportunities page reaches interactive state within **2 seconds** of navigation, including initial card list fetch
- **NFR-P3:** All card actions (pin, note, status update) complete within **500ms** round-trip from user action to confirmed UI update
- **NFR-P4:** SSE stream establishes connection within **1 second** of dashboard load; new cards delivered within **5 seconds** of Brain writing to SQLite
- **NFR-P5:** Go pipeline services operate within RAM budgets at steady state: Scavenger ≤50MB, Sanitizer ≤30MB, Validator ≤30MB, Brain ≤50MB, API Gateway ≤30MB
- **NFR-P6:** VictoriaMetrics must not exceed **500MB RSS**; Redis must not exceed **100MB RSS** under TrendSqueeze workload
- **NFR-P7:** Go API Gateway serves dashboard requests at **<100ms p99 latency** under 3 concurrent users

### Reliability

- **NFR-R1:** Full pipeline runs continuously for **48 hours on Raspberry Pi 4 (2GB RAM)** without crash, OOM kill, or detectable memory growth trend
- **NFR-R2:** Goroutine count per Go service remains stable within ±10% after first 10 minutes of operation — no unbounded growth over 48 hours
- **NFR-R3:** Each pipeline stage handles upstream unavailability without crashing: Scavenger continues without Reddit; Validator continues without Google Trends (degraded scoring); Brain logs LLM failures without exiting
- **NFR-R4:** All Go services restart automatically within **10 seconds** of a crash via systemd `Restart=on-failure RestartSec=5s`
- **NFR-R5:** Pipeline recovers full function within **2 minutes** after any single service restart without manual intervention
- **NFR-R6:** SQLite-backed data survives Pi power failure without corruption — WAL mode enabled on all SQLite databases

### Security

- **NFR-S1:** LLM API keys stored in environment files with `chmod 600`; keys never appear in logs, error messages, API responses, or opportunity card data
- **NFR-S2:** All user identity metadata (usernames, user IDs, handles) stripped at Sanitizer stage — none may be present in NATS `clean_topics`, VictoriaMetrics, Redis hot-keyword cache, or SQLite
- **NFR-S3:** Go API Gateway binds to Pi LAN interface only in Phase 1. NATS, Redis, and VictoriaMetrics bind exclusively to `127.0.0.1`
- **NFR-S4:** System Config page displays LLM API keys in masked form only — keys never transmitted to browser in full
- **NFR-S5:** pprof debug endpoints bind to `127.0.0.1` only — not accessible from LAN

### Data Integrity

- **NFR-D1:** Every opportunity card persisted to SQLite must include: keyword, composite score, trend slope, queue classification, source list, and creation timestamp — no field may be null
- **NFR-D2:** Trend-at-pin value captured at backlog save time is immutable — reflects state at pin time regardless of subsequent trend changes
- **NFR-D3:** VictoriaMetrics data stored on USB SSD (not Pi SD card); daily `rsync` backup configured before 48-hour acceptance test
- **NFR-D4:** Brain module writes opportunity cards atomically to SQLite — either the complete card is written or nothing (no partial records on retry failure)
- **NFR-D5:** All configuration changes are recorded in the Config Audit Log before the API returns a success response

### Integration Resilience

- **NFR-I1:** Per-source error isolation in Scavenger — failure in any single source does not delay or block data collection from remaining sources in the same cycle
- **NFR-I2:** Validator implements exponential backoff for Google Trends rate limiting: 30-second base delay, 4-hour maximum before triggering Autocomplete-only degraded mode
- **NFR-I3:** Brain enforces minimum **2-second delay** between consecutive LLM API calls regardless of queued keyword count
- **NFR-I4:** A configurable hard daily LLM call limit is enforced by Brain — when reached, LLM invocation stops for the calendar day and resumes at midnight
- **NFR-I5:** All external HTTP calls from pipeline services have an explicit **30-second timeout** — no pipeline service may block indefinitely on an external call
