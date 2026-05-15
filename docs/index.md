# TrendSqueeze — Developer Onboarding Guide

Welcome to TrendSqueeze. This guide walks you through understanding the project and the workflow to follow before writing a single line of code.

---

## What is TrendSqueeze?

A self-hosted AI intelligence pipeline. It continuously scrapes global online communities (Hacker News, Reddit, Google News), filters signal from noise, validates real search demand via Google APIs, scores opportunities with a composite algorithm, and invokes an LLM (Gemini Flash) to generate structured business opportunity cards — surfaced on a React dashboard.

Go pipeline runs on **Raspberry Pi 4 (8GB RAM / 64GB SD card)** — budgeted at ≤2GB so other projects share the Pi. React dashboard deploys to **Cloudflare Pages** (free CDN, zero Pi storage/CPU cost).

**Solo developer:** Duke builds everything — all 5 Go services + React dashboard.

---

## Step 1 — Read the Project Documents (in this order)

All planning artifacts live in `_bmad-output/`. Read them in this sequence to build the full mental model:

### 1.1 — Start with the Requirements (`docs/reqs.md`)

```
docs/reqs.md
```

This is the system specification written for developers. Read the whole thing once — it covers:
- The 6 system modules (Scavenger → Sanitizer → Validator → Scorer → Brain → API Gateway)
- The complete tech stack with the critical rules for each technology
- All data sources, data schemas, Redis key schema, SQLite transaction types
- All 18 API endpoints
- Security requirements (GDPR boundary, API key handling, network binding)
- All Non-Functional Requirements with specific targets (RAM budgets, latency, uptime)
- The 48-hour acceptance criteria

**Time:** 20–30 minutes. Don't skim — the critical rules in Section 2 (technology stack) prevent common mistakes.

---

### 1.2 — Read the PRD (`_bmad-output/planning-artifacts/prd.md`)

```
_bmad-output/planning-artifacts/prd.md
```

The Product Requirements Document. After reading `reqs.md` you'll understand the *what*; the PRD explains the *why*. Focus on:

- **User Journeys (Section: User Journeys)** — 7 concrete scenarios showing how the system is used day-to-day. These are the test cases for "does the product work?"
- **Innovation & Novel Patterns** — explains the pre-LLM composite scorer, dual-queue temporal separation, and why the system is designed the way it is
- **Phase 1 vs Phase 2 scope** — what is explicitly out of scope so you don't build things we don't need yet

**Time:** 30–40 minutes.

---

### 1.3 — Read the Architecture (`_bmad-output/planning-artifacts/architecture.md`)

```
_bmad-output/planning-artifacts/architecture.md
```

The Architecture Decision Document. Every technical decision is recorded here with rationale. Key sections:

- **Starter Template & Foundation** — the exact `go mod init` and `pnpm create vite` commands to bootstrap both codebases
- **Core Architectural Decisions** — why `modernc.org/sqlite` not `go-sqlite3`, why chi not Gin/Echo, why Vite not Next.js, why shadcn/ui not Ant Design
- **Implementation Patterns** — 7 specific conflict points with correct/incorrect code examples (sync.Pool usage, TanStack Query patterns, SSE injection, etc.)
- **Complete Project Structure** — the full directory tree for both the Go monorepo and the React app, with FR→file mapping
- **Implementation Sequence** — the order to build things and why (Sanitizer before Scavenger, models before services, etc.)

**Time:** 45–60 minutes. The implementation patterns section is the most valuable — read it carefully.

---

### 1.4 — Load the Project Context Rules (`_bmad-output/project-context.md`)

```
_bmad-output/project-context.md
```

This is the condensed "rules of the road" file — 42 critical implementation rules that Claude Code reads at the start of every implementation session. It is NOT for reading in full like the other documents.

**How to use it:** When you're about to implement a specific thing (e.g., "I'm about to write the Sanitizer blacklist filter"), scan this file for relevant rules. It will save you from common mistakes that aren't obvious from the code.

Examples of rules in here:
- Why `sync.Pool` requires `Reset()` before use (not after)
- The exact NATS message envelope schema
- The GDPR stripping rule — username strip must be the FIRST operation in Sanitizer, before anything else
- The LLM retry temperature sequence: `[0.3, 0.5, 0.7]`
- The SQLite transaction types per service

**Time:** 10 minutes to scan. Return to it when implementing specific components.

---

### 1.5 — Read the Epics and Stories (`_bmad-output/planning-artifacts/epics.md`)

```
_bmad-output/planning-artifacts/epics.md
```

This is the implementation backlog — 38 stories across 8 epics. **This is what you will actually code.**

Structure:
```
Epic 1: Foundation (3 stories)   — Duke
Epic 2: Data Ingestion (5)       — Duke
Epic 3: Validation & Scoring (4) — Duke
Epic 4: AI Brain (3)             — Duke
Epic 5: Discovery Dashboard (6)  — Duke (Go API endpoints + React UI)
Epic 6: Backlog & Decisions (5)  — Duke (Go API endpoints + React UI)
Epic 7: Ops & Admin (8)          — Duke (Go API endpoints + React UI)
Epic 8: Pi Deployment (4)        — Duke
```

**How to read it:** Find your assigned epic. Read the epic goal, then read each story in order. Each story has:
- A user story (`As a / I want / So that`)
- Acceptance Criteria in `Given / When / Then` format — these are the tests you are coding to

You do NOT need to read the entire file upfront. Focus on the epic you are about to implement.

---

## Step 2 — Before Coding Any Story

Follow this sequence every time you are about to implement a story. Do not skip steps.

### 2.1 — Run the Implementation Readiness Check (once, before first code)

On your first time contributing code to TrendSqueeze, run:

```
/bmad-check
```

This skill (`bmad-check-implementation-readiness`) verifies that PRD + Architecture + Epics are aligned and you have everything you need before writing code. It will flag any gaps or inconsistencies.

Run this once before the first implementation session. You don't need to run it before every story.

---

### 2.2 — Load a Story Before Coding It

Before writing code for any story, run:

```
/bmad-dev-story
```

This skill (`bmad-dev-story`) loads the specific story you are about to implement into a focused implementation context. It will:

1. Show you the exact story with acceptance criteria
2. Confirm which files you need to create or modify
3. Remind you of relevant rules from `project-context.md` for this specific story
4. Walk you through implementation step-by-step

**Usage:** When prompted, tell it which story you're working on (e.g., `"Story 2.4 — Sanitizer GDPR stripping and blacklist filter"`).

Always run `/bmad-dev-story` at the start of a new story — never jump straight to coding without it.

---

### 2.3 — Implement the Story

Write the code. The acceptance criteria in the story are your definition of done.

Rules to remember while coding:
- Implement **only** what the story requires — nothing extra
- Create database tables/columns **only** when the story needs them — not upfront
- The story's acceptance criteria are the tests — if all `Given/When/Then` pass, the story is done

---

### 2.4 — Verify Before Marking Complete

Before marking a story done:

- [ ] All `Given/When/Then` acceptance criteria are satisfied
- [ ] `CGO_ENABLED=0 go build ./...` succeeds (for Go stories) — confirms no CGO crept in
- [ ] `pnpm run build` succeeds with zero TypeScript errors (for frontend stories)
- [ ] No `fmt.Printf` or raw `log.Print` in production code paths — zerolog only
- [ ] No `http.DefaultClient` used anywhere in the story — explicit timeout required

---

## Step 3 — Useful Skills During Development

These skills are available as slash commands in Claude Code:

| Command | Skill | When to use |
|---|---|---|
| `/bmad-dev-story` | `bmad-dev-story` | Start of every story — loads story context for implementation |
| `/bmad-check` | `bmad-check-implementation-readiness` | Once before first story; re-run if architecture changes |
| `/bmad-help` | `bmad-help` | Lost? This tells you where you are and what to do next |
| `/bmad-code-review` | `bmad-code-review` | After implementing a story — review your own code before committing |
| `/bmad-correct-course` | `bmad-correct-course` | If implementation is going wrong and you need to reset direction |
| `/bmad-create-story` | `bmad-create-story` | If you discover a missing story that needs to be added to the backlog |
| `/bmad-sprint-planning` | `bmad-sprint-planning` | Before starting a new sprint — pick stories and assign them |

---

## Step 4 — Implementation Order

Follow the epic sequence. Do not skip ahead.

```
Epic 1  →  Epic 2  →  Epic 3  →  Epic 4
                                    ↓
Epic 8  ←  Epic 7  ←  Epic 6  ←  Epic 5
```

**Why this order matters:**
- Epic 1 (Foundation) creates the shared packages every other epic imports
- Epics 2–4 build the backend pipeline — must be complete before frontend stories (you need real data to build against)
- Within Epics 5, 6, 7: build the Go API Gateway story first, then the React UI stories — the UI depends on working endpoints
- Epic 8 (Pi deployment) is the acceptance gate — not done until the 48-hour test passes

**Parallelism within an epic:**
- Epics 2, 5, 6, 7: Story X.1 must complete first; remaining stories in the epic can be built in parallel
- Epics 3, 4, 8: fully sequential — each story feeds the next

---

## Quick Reference — File Locations

```
docs/
  index.md                    ← this file (start here)
  reqs.md                     ← system requirements (always up to date)

_bmad-output/
  project-context.md          ← 42 critical implementation rules (Claude Code reads this)
  planning-artifacts/
    prd.md                    ← product requirements + user journeys
    architecture.md           ← all technical decisions + complete directory structure
    epics.md                  ← 38 implementation stories (what you code)
    product-brief-squeeze.md  ← original product brief (context only)
    research/                 ← technical + domain research conducted during planning
  implementation-artifacts/   ← generated during coding (stories, test plans, etc.)
```

---

## Quick Reference — Critical Rules (Top 10)

These are the most commonly violated rules. Memorize these before writing any code.

1. **SQLite driver:** `modernc.org/sqlite` only — never `github.com/mattn/go-sqlite3` (breaks Pi ARM64)
2. **GDPR boundary:** Username strip is the **first** operation in Sanitizer — before blacklist, before dedup, before anything
3. **Context:** Every I/O function: `func Foo(ctx context.Context, ...)` — first parameter, always
4. **Error wrapping:** `fmt.Errorf("FunctionName: %w", err)` — never bare `return err`
5. **Logging:** `zerolog` only — never `fmt.Printf`, `log.Print`, or `fmt.Println` in production paths
6. **Rate limiting:** `time.NewTicker` — never `time.Sleep` (sleep drifts; ticker doesn't)
7. **HTTP clients:** `&http.Client{Timeout: 30 * time.Second}` — never `http.DefaultClient`
8. **sync.Pool:** Call `buf.Reset()` **before** use, not after — pool objects may be dirty on `Get()`
9. **ECharts:** `React.lazy(() => import('./trend-chart'))` — never static import at route level (~1MB)
10. **NATS startup:** Sanitizer subscribes **before** Scavenger publishes — enforced by systemd `After=`

Full rules with context and code examples: `_bmad-output/project-context.md`

---

## Questions?

- **Where are we in the project?** Run `/bmad-help` — it tells you which phase and what's next
- **Something missing from the epics?** Run `/bmad-create-story` to add it to the backlog
- **Unsure if your implementation is correct?** Run `/bmad-code-review` for a structured review
- **Architecture decision needs revisiting?** Discuss it before changing — architecture changes affect all 5 services
