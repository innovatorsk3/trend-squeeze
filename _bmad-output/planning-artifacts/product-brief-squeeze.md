---
title: "Product Brief: TrendSqueeze"
status: "complete"
created: "2026-05-14"
updated: "2026-05-14"
inputs: ["docs/reqs.md", "user-conversation"]
---

# Product Brief: TrendSqueeze

## Executive Summary

Every indie developer and small product team faces the same problem: they can build, but they don't know *what* to build. Market research is expensive, slow, and disconnected from the raw, real-time complaints of actual users. The result is a graveyard of products that solve the wrong problems — or miss trend windows by months.

TrendSqueeze is a self-hosted intelligence platform that continuously monitors global online communities for emerging user pain points, validates them against real search demand, and uses AI to convert raw signal into structured business opportunity cards — complete with SaaS ideas, content angles, and target audience profiles.

For a lean team that ships fast, TrendSqueeze is the unfair advantage: instead of guessing what to build next, the team wakes up each morning to a ranked feed of validated, high-momentum opportunities — ready to act on.

## The Problem

Small product teams are flying blind. Finding the next thing to build means:

- **Hours of manual browsing** — Reddit, Hacker News, Twitter/X — with no structured output and no way to track what you saw yesterday
- **Expensive enterprise tools** — Brandwatch and Mention cost $1,000+/month and output brand sentiment reports designed for marketing teams, not product builders
- **Stale trend reports** — by the time a "top trends" article is published, the opportunity window is closing

The signal exists. Users complain publicly, specifically, and repeatedly about what they need. But extracting actionable insight from that noise requires data infrastructure most small teams don't have time to build from scratch.

The cost of inaction: teams either overbuild (months on something nobody wants) or underbuild (miss the trend window entirely and watch a competitor ship the same thing six weeks later).

## The Solution

TrendSqueeze runs a continuous, automated 5-stage pipeline:

1. **Scavenge** — Go workers pull from free, no-auth data sources: Hacker News (official Firebase API — free, unlimited), Reddit (public JSON API — free, 60 req/min), and Google News RSS feeds. Posts containing complaint patterns, feature requests, and "why isn't there a tool for X" signals are batched (500/batch) before entering the pipeline to minimize overhead. Zero paid API dependencies.

2. **Sanitize** — Noise is stripped: stop-words filtered via Redis blacklist, near-duplicate complaints collapsed into single records with occurrence counts, and only signals appearing >5×/hour are kept. Everything below the threshold is auto-purged via Redis TTL.

3. **Validate** — Surviving topics are cross-referenced with Google Autocomplete (free, no auth) and Google Trends (unofficial scraping with rate-limit backoff — zero cost). Only keywords showing strong growth pass to the AI stage, ensuring the team sees real rising demand, not just online chatter.

4. **Analyze (The Brain)** — An AI agent bundles each validated trend cluster with its source posts and generates a structured business insight card via LLM API (OpenAI / Gemini / Claude, switchable at runtime). Output is enforced as strict JSON with retry logic.

5. **Dashboard** — A minimal Next.js interface surfaces insight cards ranked by momentum. Cards show core problem, target audience, SaaS opportunity ideas, and content angles. The team can pin ideas to a backlog, track trend trajectories over time via VictoriaMetrics charts, and configure the pipeline via a system config page.

The entire system runs on Raspberry Pi-class hardware (<2GB RAM) — no cloud bill until the team chooses to scale.

## What Makes This Different

**Built for builders, not marketers.** Existing social listening tools output brand mentions and sentiment scores. TrendSqueeze outputs SaaS ideas and content angles — directly actionable for a product team thinking about what to build next.

**Validated, not just discovered.** The Google Trends hard gate filters for genuinely rising demand. The team isn't just seeing what's being discussed — they're seeing what people are actively searching for and can't find.

**Self-hosted and lean.** Runs on a Raspberry Pi. No SaaS subscription, no data leaving the team's control. The architecture is designed to run 48+ hours continuously within a 2GB RAM envelope before considering cloud deployment.

**AI that structures, not just summarizes.** Every insight card enforces a strict output contract (`core_problem`, `target_audience`, `business_insight`, `saas_ideas[]`, `content_angles[]`) — parseable, storable, and comparable over time. No freeform summaries that can't be acted on.

**The timing is right.** LLM API costs dropped dramatically in 2024–2025 (GPT-4o mini, Gemini Flash) — making AI analysis of every validated trend affordable even on Raspberry Pi-class hardware. This class of tool wasn't economically viable for a 3-person team two years ago.

## Who This Serves

**Phase 1 — Internal team (primary):** Duke's 3-person product team. Developers who have the capability to ship fast but need clarity on *what* to ship. TrendSqueeze removes the "what do we build?" bottleneck and replaces it with a structured, validated opportunity queue. The team uses insight cards for two things: deciding what micro-app to build next, and identifying content angles to publish (blog posts, social threads) that drive organic traffic while the app is being built.

**Phase 2 — Vietnamese market:** Vietnamese indie developers and small product studios facing the same problem in their local market. Phase 2 adds Vietnamese data sources (VOZ Forums, Viblo, Spiderum, Facebook Groups) and Vietnamese-language AI analysis, extending the same pipeline to the home market.

**Phase 3 — Potential external product:** If the internal tool proves its value, TrendSqueeze becomes a subscription product for the broader indie developer ecosystem in Southeast Asia — a market research platform that levels the playing field between small teams and well-funded product studios.

## Success Criteria

| Signal | Target |
|---|---|
| Validated business insight cards per week | ≥ 5 |
| Micro-app ideas pursued per quarter (sourced from TrendSqueeze) | ≥ 1 |
| AI module valid JSON output rate | > 90% (≤10% retry rate) |
| Dashboard trend chart render time | < 1.5 seconds |
| Go worker uptime on <2GB RAM node | 48+ hours continuous, no memory leak |

## Scope — Phase 1 (MVP)

**In scope:**
- The Scavenger: Hacker News (Firebase API, free) + Reddit (public JSON API, free) + Google News RSS (free) — all zero-cost, no API keys required for data ingestion
- The Sanitizer: Redis blacklist, deduplication, frequency threshold (>5×/hour)
- The Validator: Google Autocomplete (free, no auth) + Google Trends (rate-limited scraping, free)
- The Brain: LLM integration (multi-provider: OpenAI / Gemini / Claude, dynamic key management), strict JSON output with 3-retry mechanism
- Dashboard: Market Heatmap (VictoriaMetrics), Opportunities feed with Pin to Backlog, System Config

**Explicitly out of Phase 1:**
- Twitter/X — no free API tier since 2023; removed from scope entirely
- IndieHackers scraping — no official API, fragile; deferred to Phase 2 evaluation
- Vietnamese market sources (VOZ, Facebook Groups, Viblo) — Phase 2
- Multi-user / shared team access — Phase 2
- Cloud deployment — Raspberry Pi baseline first; cloud is a scale-up decision, not an MVP concern
- Mobile interface

## Roadmap Thinking

**Phase 2 — Vietnamese market expansion:** Add Vietnamese data sources. Adapt The Sanitizer for Vietnamese stop-words and slang patterns. Gives the team a home-market intelligence layer alongside global signals.

**Phase 3 — External product:** Open TrendSqueeze to other Vietnamese indie developers and product studios as a subscription tool. First monetization event beyond the micro-apps it enables to be built.

**3-year vision:** TrendSqueeze becomes the intelligence layer for the Southeast Asian indie developer ecosystem — a market research platform that gives small teams the same validated opportunity discovery that well-resourced product studios get from expensive research firms.
