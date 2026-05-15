---
title: "Product Brief Distillate: TrendSqueeze"
type: llm-distillate
source: "product-brief-squeeze.md"
created: "2026-05-14"
purpose: "Token-efficient context for downstream PRD creation"
---

# TrendSqueeze — Detail Pack

## Product Intent (one-liner)
Self-hosted intelligence pipeline for a 3-person team: scrape global English-language communities → validate with Google APIs → AI generates structured business opportunity cards → dashboard for the team to act on. Zero paid data source dependencies in Phase 1.

---

## Team & Roles

- **Duke** — Backend & Data Pipeline (all 4 Go microservices: Scavenger, Sanitizer, Validator, Brain)
- **scobru** — Frontend & UI (Next.js dashboard, 3 pages)
- **3rd team member** — role not yet defined
- Internal tool first; no external users in Phase 1

---

## Architecture Decisions (with rationale)

- **Go for all workers** — mandatory, not optional. Reason: `sync.Pool` for memory management during text parsing is a hard requirement to hit the <2GB RAM target on Raspberry Pi.
- **NATS as message broker** — two named subjects: `raw_social_posts` (Scavenger output) and `clean_topics` (Sanitizer output). These are the two primary pipeline seams.
- **NATS JetStream: deferred** — Duke accepted that dropped batches on worker crash are acceptable for an internal tool at this scale. Not a Phase 1 concern.
- **Redis dual-purpose** — (1) Vietnamese/English stop-word blacklist store, (2) hot-keyword cache with TTL-based auto-eviction for low-signal keywords.
- **VictoriaMetrics** — time-series DB for keyword frequency history; powers the Market Heatmap chart. Must serve dashboard queries in <1.5 seconds.
- **LLM provider: multi, dynamic** — OpenAI / Gemini / Claude switchable at runtime via dynamic API key management. No hardcoded provider. Reason: avoid vendor lock-in, allow cost/quality switching.
- **Canvas/WebGL for heatmap** — not a standard chart library. Reason: 1.5-second render target on VictoriaMetrics data volume requires low-level rendering control.
- **Raspberry Pi baseline** — target hardware is <2GB RAM node. Cloud scale-up is a later phase decision, not an MVP concern.

---

## Data Sources — Phase 1 (all free, zero cost)

| Source | Method | Notes |
|---|---|---|
| Hacker News | Official Firebase API | Free, no auth, no rate limit — best source |
| Reddit | Public JSON API (`reddit.com/r/subreddit.json`) | Free, 60 req/min no auth; free dev account for 100 req/min |
| Google News RSS | `news.google.com/rss/search?q=...` | Free, no auth |
| Google Autocomplete | `suggestqueries.google.com/complete/search?q=...` | Free, no auth |
| Google Trends | Unofficial scraping with rate-limit backoff | Free, needs careful throttling to avoid IP ban |

---

## Rejected / Deferred Ideas (do not re-propose without flagging)

| Idea | Status | Rationale |
|---|---|---|
| Twitter/X as data source | **Rejected — Phase 1** | No free API tier since 2023. Removed from scope entirely. |
| IndieHackers scraping | **Deferred — Phase 2** | No official API; scraping is fragile. Not worth the instability for MVP. |
| Vietnamese market sources (VOZ, Viblo, Spiderum, Facebook Groups) | **Deferred — Phase 2** | Vietnamese market is harder to monetize for software; global English sources first to reduce team workload. |
| NATS JetStream (durable message persistence) | **Deferred** | Dropped batches on crash accepted as tolerable for internal use at Pi scale. |
| "Steady riser" secondary trend track (30–60% growth) | **Rejected** | Duke chose to keep the hard Breakout gate (>100% growth in 7–30 days) strict. No secondary track. |
| Multi-user / shared team access | **Deferred — Phase 2** | Internal single-team use only for Phase 1. |
| Cloud deployment | **Deferred** | Pi-first validates resource efficiency before incurring cloud costs. |
| Mobile interface | **Deferred** | Not in Phase 1 scope. |
| Facebook Groups scraping (Phase 2) | **Open risk** | No official API; requires unofficial API or headless browser. Implementation approach not finalized. |

---

## Module Specifications (from SRS)

### Module 1 — The Scavenger
- Go worker, cronjob-based
- Batch size: **500 posts** per NATS push to `raw_social_posts`
- Batching rationale: reduces network overhead vs. per-post publishing
- **Gap:** No timeout-based flush defined (if posts arrive slowly, batch may take hours to fill — recommend "500 posts OR 30 min, whichever first" for PRD)

### Module 2 — The Sanitizer
- Listens on `raw_social_posts`
- Step 1: Redis blacklist filter (stop-words)
- Step 2: Go hash deduplication — collapses near-duplicate complaints into 1 record with `count` field
- Step 3: Frequency threshold — only keep signals appearing **>5 times/hour**
- Sub-threshold data auto-purged via Redis TTL
- Output: pushes to `clean_topics`

### Module 3 — The Validator
- Listens on `clean_topics`
- Calls Google Autocomplete → gets real search intent
- Calls Google Trends → checks slope
- **Hard gate: Breakout only** — >100% growth in 7–30 days. No exceptions, no secondary track.
- On pass: writes time-series coordinates to VictoriaMetrics; writes keyword to Redis "Hot Keywords" list

### Module 4 — The Brain
- Input: 1 validated keyword cluster + **20 original source posts** (the 20-post sample size is a deliberate design decision — may need tuning)
- Calls LLM API with system prompt
- **Strict JSON output contract:**
```json
{
  "core_problem": "string",
  "target_audience": "string",
  "business_insight": "string",
  "saas_ideas": ["string"],
  "content_angles": ["string"]
}
```
- **Retry policy: 3 retries** on malformed/non-JSON LLM output before discarding
- LLM provider switchable at runtime (OpenAI / Gemini / Claude)

### Module 5 — Dashboard (Next.js + TypeScript)
- **Page 1 — Market Heatmap:** Canvas/WebGL chart, data from VictoriaMetrics, 6-month trend history
- **Page 2 — Opportunities:** AI insight cards (JSON rendered as cards), "Pin to Backlog" button per card
- **Page 3 — System Config:** API key management (LLM providers, proxy), stop-word blacklist editor

---

## Acceptance Criteria (from SRS — carry into PRD)

1. Go worker cluster runs **48 hours continuously on <2GB RAM** without crash or memory leak. Specific audit targets: all `os/exec` calls and `sync.Pool` usage.
2. Keywords with frequency <5/hour are **automatically purged** from Redis cache before reaching AI — no manual curation required.
3. AI module retries **at least 3 times** on malformed JSON before discarding the result.
4. Dashboard trend chart renders in **<1.5 seconds** from VictoriaMetrics query to screen.

---

## Strategic Context (for PRD framing)

- **Why this exists:** Duke's team lacks a systematic way to find what to build next. TrendSqueeze is the infrastructure layer that removes the "what do we build?" bottleneck.
- **The flywheel:** TrendSqueeze surfaces validated opportunities → team builds micro-apps targeting those trends → micro-apps run ads → ads funnel users to a future flagship product (not yet defined).
- **No flagship product yet.** Duke is building TrendSqueeze first to have the intelligence layer ready before the flagship product is decided.
- **`content_angles[]` is a second use case** beyond app-building: publish blog posts / social threads on trending topics to drive organic traffic while the app is being built. Don't treat it as a minor output field.
- **External product potential:** If TrendSqueeze proves valuable internally, Phase 3 opens it as a subscription product for Vietnamese indie developers and product studios — first direct monetization event.
- **Timing enabler:** LLM API costs dropped dramatically in 2024–2025 (GPT-4o mini, Gemini Flash). This class of always-on AI pipeline wasn't economically viable for a 3-person team two years ago.

---

## Open Questions (unresolved — surface in PRD phase)

1. **Role of 3rd team member** — not defined. Who owns what?
2. **Reddit rate limit strategy** — free public JSON API is 60 req/min without auth. Is a free Reddit developer account (100 req/min) acceptable, or must it be fully zero-registration?
3. **Batch timeout flush** — the SRS defines 500-post batches but no time-based flush. What happens when traffic is low and the batch never fills?
4. **Opportunity card ranking** — the dashboard shows "ranked by momentum" but the ranking algorithm is undefined. Is it trend slope? Frequency count? Recency?
5. **Backlog storage** — "Pin to Backlog" implies persistence. Where does the backlog live? PostgreSQL? SQLite? Redis?
6. **LLM cost budget** — no API budget defined. How many LLM calls per day is acceptable? Affects how aggressively the Breakout gate should filter before AI is invoked.
7. **Facebook Groups scraping (Phase 2)** — unofficial API vs. headless browser. Risk acknowledged but approach not decided.
