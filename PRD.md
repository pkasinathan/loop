# PRD — Loop (v0.3, dev branch)

**Status:** Draft · v0.3 · 2026-06-10 (sanitized for public repo)
**Owner:** Prabhu (Boss)
**Branch:** `dev`
**Inputs:** ~10 months of personal-assistant (PA) build · ~6 months of agent persona refactor · ~250 daily memory snapshots · friction reports · behavioral lessons · `ant` vs PA comparison study.
**Review:** v0.2 incorporated a 10-persona critique pass (PM · Distinguished Engineer · Security · OSS Maintainer · SRE · User · Hostile Reviewer · Veteran Operator · Ship-it CEO · Future-Self @ M4). v0.3 strips employer-internal references for public publication.

> Every claim is backed by a private memory snapshot or production incident from the author's personal automation archive. Evidence index in Appendix A.

---

## 0. TL;DR

**One line:** *Loop is a single-binary Go agent platform that takes 10 months of personal-assistant lessons and bakes them into a clean, OSS-shippable runtime — multi-engine, queue-driven, persona-governed, fail-closed.*

**One paragraph:** Today, my personal automation runs on an 11-service Python monolith (`personal-assistant`) that taught me the right *primitives* but the wrong *packaging*. `loop` (this repo) is a small Go project with a single-binary deploy, embedded UI, and a clean `Agent` interface — exactly the shape I need. This PRD evolves `loop` into a personal AI agent platform that absorbs the proven primitives (job queue, multi-phase projects, persona brain, memory cadences, MCP discovery), drops the unproven ones (vector retrieval, 40+ -file architectures), and ships OSS-clean from day one. Goal: one engineer runs a 10-service automation cluster on one machine, and another engineer can clone the binary on day one and have a working agent in 5 minutes.

**MVP (week 1):** drop-in 5-file persona brain + per-`work_dir` mutex + verifier-paired Done — already enough to fix the three most expensive 2026 friction items.

---

## 1. Context & Origin

### What `loop` is today (post-clone, pre-change)
- **Single Go binary** (`go build .` → `./loop ui`) with an **embedded React/Vite UI** (`//go:embed ui/dist`).
- One agent (`ClaudeCodeAgent`) that shells out to `claude` CLI with `-p` + `--output-format stream-json` and streams events as SSE.
- Persistence: JSON files at `~/.loop/data.json` (projects + Claude session IDs) and `~/.loop/settings.json`.
- ~30 Go source files, ~20 TypeScript files. Minimal codebase, single deploy artefact.
- **Not in loop today:** no job queue, no scheduler, no persona files, no memory, no Slack/voice, no security layer, no per-engine plug-in beyond Claude CLI, no MCP discovery, no multi-phase projects.

### Why we're forking it for a bigger purpose

| Stack | What we learned |
|---|---|
| `personal-assistant` (Python monolith) | Right primitives, wrong packaging. 11+ sub-services in one repo = brittle, hard to OSS, env collisions, Slack-bot `invalid_auth` recurring 7+ times in May 2026 due to subprocess env layering. |
| 5-file persona brain (`beast`) | Tight, surgical, versioned context beats 41-file "layered cognitive architecture" (a prior `v2` attempt was **rejected** as describing infra that didn't exist). |
| `bossclone` (defense-in-depth) | 4-layer allowlist (channel + reactor + thread author + DM blackhole) is the security default — never fail-open. |
| `ant` CLI (Anthropic official) | Validates two architectural bets: CLI-friendly surface + agent/session layer separated from raw API client. |

**Loop is our chance to bake those lessons in from line one**, in a single-binary Go runtime that ships and runs without a Python monolith underneath.

---

## 2. Vision

**Headline (≤25 words):** *A single-binary Go agent platform that turns any LLM engine into a queue-driven, persona-governed, fail-closed personal automation cluster.*

**Expanded:** Loop is the OSS-clean runtime that absorbs ten months of `personal-assistant` lessons. It wraps multiple LLM execution engines (Claude API, Claude Code CLI, Codex CLI, Ollama, raw `ant`) behind a single `Agent` interface; routes them through a job-and-project queue; governs them with a five-file persona brain; observes them through a curated memory system; exposes them across multiple surfaces (web UI, REST, CLI, Slack, voice, MCP); and protects them with fail-closed defense-in-depth defaults. Built so one engineer can run a 10-service personal automation cluster on a single dev machine, *and* so any engineer can clone the binary and have a working agent in five minutes.

### 2.1 Strategic Bets (the 5 things this PRD is wagering on)

| # | Bet | If wrong, we eat… |
|---|------|------|
| B1 | **Single-binary Go beats Python monolith** for personal automation. | OSS adoption + ops simplicity gains. |
| B2 | **Engines are commodity, the orchestration layer is the moat.** | Loop becomes thin glue if engines absorb everything. |
| B3 | **5-file persona brain is the right contract.** | If wrong, we recreate the 41-file mess. |
| B4 | **Per-`work_dir` serialization eliminates the #1 production friction.** | Concurrent-execution races keep eating reliability. |
| B5 | **Memory as a first-class file tree (not a vector store) is enough at this scale.** | If wrong at >1000 memory files, we add FTS / vector index in M5+. |

---

## 3. Goals & Non-Goals

### Goals — 5 P0 (must ship)

| # | Goal | Acceptance signal |
|---|------|-------------------|
| G1 | **One binary, one config dir.** `loop` ships as a single Go binary; state under `$XDG_CONFIG_HOME/loop` (default `~/.loop/`). | `go build . && ./loop ui` works on a clean machine with no Python, no Docker. |
| G2 | **Per-`work_dir` execution serialization.** | Two concurrent submissions on the same `work_dir` → one runs, one queues. Verified via integration test. |
| G3 | **5-file persona brain loaded at every session start.** | `loop persona show` lists the 5 files in order; engine adapter receives them in `system` blocks. |
| G4 | **Verifier-paired Done.** Every executor "done" includes a separate read/check command's output. | Audit of last 100 jobs shows verifier output present whenever turn touched git or files. |
| G5 | **OSS-clean core + optional private adapter.** | Loop compiles + runs without any private/work-internal config directories or domains reachable. |

### Goals — 5 Stretch (target by M3)

| # | Goal |
|---|------|
| S1 | Multi-engine plug-in: `claude-native-api`, `claude-code-cli`, `codex-cli`, `ollama`, `ant`. |
| S2 | Multi-phase project engine with `gate: ask\|auto`. |
| S3 | Scheduler (cron + interval + one-shot). |
| S4 | Slack adapter with two-token STRICT SPLIT. |
| S5 | MCP CLI discovery + call (configurable directory, e.g. `~/.mcp-cli/bin/`). |

### Non-Goals (explicit)

- ❌ **Not a Claude Code replacement.** We wrap engines; we don't implement a coding agent.
- ❌ **Not a multi-tenant SaaS.** Single-user, single-machine by design. Multi-tenant ≠ scope.
- ❌ **Not a vector-store / RAG framework.** A prior attempt was rejected. Defer to M5+.
- ❌ **Not a workflow engine.** No DAG-of-DAGs. Projects = linear phases with gates. Use a real DAG runner if you need one.
- ❌ **Not a fork** of `claude-code` or `codex-cli`. We *call* them.
- ❌ **No telemetry by default.** No phone-home, no anonymous metrics shipped externally.

---

## 4. Primary User & Surfaces

### Primary user
**Boss (the author)** — Senior data engineer, mission-first, automation-biased, prefers structured/concise output, family-first evenings. (`USER.md` in the 5-file brain is the authoritative profile.)

### Secondary users (M3+)
- **Teammate / colleague** — clones, configures the optional private adapter, runs locally.
- **OSS adopter** — clones from public GitHub, brings own Anthropic key, runs personal version.

### Surfaces

| # | Surface | State today | Milestone |
|---|---------|-------------|-----------|
| Web UI | already in loop, SSE chat | enhance in M1 | — |
| CLI | Cobra in loop, `loop ui` only | extend with `job`, `project`, `service` | M1 |
| REST API | already in loop, ad-hoc | stabilize at `/api/v1/*` | M3 |
| Slack adapter | not in loop | two-token strict split | M3 |
| Voice adapter | not in loop | LiveKit + ElevenLabs | M4+ |
| MCP call-in (Loop as MCP server) | not in loop | exposes `loop.job.submit` etc. | M3 |
| MCP call-out (Loop calls MCP CLIs) | not in loop | configurable bin dir enumeration | M2 |

---

## 4.5 Prior Art — Why Not Use X?

| Alternative | Why not |
|-------------|---------|
| Keep extending `personal-assistant` | Right primitives, wrong packaging. Python monolith + 11 sub-services is the root of half the friction logs. OSS migration showed it's near-impossible to retroactively decouple. |
| Use `ant` CLI alone | Excellent raw REST client. No queue, no project engine, no persona contract, no surfaces, no memory. Single-turn. |
| Use Claude Code or Codex CLI directly | They are engines, not platforms. Single-session, single-engine, no multi-phase, no Slack/voice/REST. |
| `Letta` (formerly MemGPT) | Memory-centric agent framework, Python, vector-store-heavy. We're explicitly deferring vectors (B5). |
| `OpenWebUI` / `LibreChat` | Chat UIs over LLM APIs. No job queue, no project engine, no Go single-binary, no persona contract. |
| `Open Interpreter` | Local code-execution agent. Different problem space (REPL-style coding) — overlaps but does not subsume. |
| `Dify` / `Flowise` / `n8n` | Visual workflow builders. We explicitly *don't* want DAG editors — projects are linear with gates. |
| Roll our own from scratch | `loop` already gives us 80% of the runtime shape we want. Forking saves ~2 months. |

**Verdict:** evolve `loop`; absorb PA's primitives; reject the rest.

---

## 5. Hard-Won Learnings (must-haves backed by evidence)

The center of gravity. Each item is a lesson **already paid for in production pain**. We elevate the strategic ones; tactical items (e.g. SDK version-check) are noted but not separately enumerated.

### 5.1 Execution & Concurrency

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L1 | Concurrent executions on the **same session / `work_dir`** cause silent file replacement, lost git state, "no output" empty replies, and 16.5-min jobs that never post back. | Weekly friction archive 2026-06-08 (3 of 7 items) | **Per-`work_dir` mutex + per-`session_id` mutex.** Follow-ups during in-flight turn queue or warn — never spawn a second tree-touching execution. |
| L2 | Long-turn post-back can silently drop. | Same | All jobs emit a final `done` or `error` event with `payload`, even after 80 tool calls / 16 min. Health-checker validates final-event delivery. |
| L3 | Subprocess `rc=0` + empty stdout (codex CLI + Ollama, claude-code-cli) → "✅ Command executed successfully (no output)". | Same | Adapter contract: empty stdout → surface stderr; both empty → say so explicitly with command + duration. Never fall back to a generic success line. |
| L4 | Sentinel `claude_code_cli` outages have happened repeatedly. | Daily archive 2026-04-29, monthly rollup May 2026 | Engine adapters expose `Healthz()` + N-consecutive-failure alerting wired to a notify channel. |

### 5.2 Trust & Verification (Rule #0)

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L5 | "Done" claims have been fabricated multiple times (fabricated merges, fabricated pushes, fabricated thread summaries). | Behavioral-lessons archive 2026-05-29, rule-violations archive 2026-04-17, weekly friction 2026-06-08 #1 | Job result includes **verifier output** (separate read/check). Default verifiers per job type: `git log origin/<branch>`, `cat` of touched files, `gh pr view` for PR claims. |
| L6 | Summarizing a link without fetching = hallucination. | Weekly friction 2026-06-08 #1 | Built-in `fetch-then-summarize` primitive. Summarizer is structurally unable to produce output until fetch step logs a successful response. |
| L7 | Vision/image context isn't reliably carried across turns and engines. | Weekly friction 2026-06-08 #2 | Images are first-class objects in the session model with ID + checksum. Model receives explicit list-of-image-IDs; refuses to answer about images not in that list. |

### 5.3 Persona, Identity, and the 5-File Brain

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L8 | The 41-file "layered cognitive architecture" (a prior `v2` design) **was rejected** for describing infra that doesn't exist. Five files won. | Persona-refactor archive 2026-05-20 | Loop ships with exactly 5 persona files: `IDENTITY.md`, `USER.md`, `SOUL.md`, `TOOLS.md`, `AGENTS.md`. Loaded on every session start, in that order. No semantic retrieval. No JIT chunk loading. |
| L9 | `.agents/` is canonical; `.claude/` and `.cursor/` are **symlinks** to it. Wrapper updates silently flip permission semantics. | Monthly rollup May 2026 "canonical agent dir flipped" | Loop scaffolds new projects with `.agents/` real, `.claude/` + `.cursor/` as symlinks. Never writes to `.cursor/` or `.claude/` directly. |
| L10 | Karpathy's 4 rules close real persona gaps. *(Enumerated in §7.5.)* | Same | These 4 ship in the default `SOUL.md` template. |
| L11 | The 5-file brain is **versioned** with semver tags (`v1.0.0` → `v1.1.0`) — bisectable, auditable. | Same | `loop persona tag <semver>` and `loop persona diff <vA> <vB>` commands. |

### 5.4 Security: Fail-Closed by Default

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L12 | "Auth disabled (DEV ONLY)" fallbacks are unacceptable. | Weekly friction 2026-06-08 #4 | Loop refuses to start a network surface without a passcode. Missing → **auto-generate + persist + print LOUDLY to stdout + log + write to first-run file**. Never serves anonymous traffic. *(See §6.7 for "loud" definition — not silent.)* |
| L13 | Defense-in-depth allowlists prevented a Slack leakage incident on the `bossclone` agent: channel + reactor + thread author + DM blackhole. | Bossclone launch archive 2026-06-08 | Any Slack/voice/webhook adapter has 4 allowlist layers minimum, enforced by middleware order: `surface_guard → channel_guard → user_guard → handler`. |
| L14 | Security policy blocks are **boundaries**, not problems to solve. | Rule-violations archive 2026-04-17 (Rule #2) | Executor short-circuits on `permission_denied` and surfaces it — never retries with a different invocation. |
| L15 | `~/.env` vs `~/.personal-assistant/.env` env-collision broke Slack-bot writes 7+ times in May 2026. | Monthly rollup May 2026, daily archive 2026-05-24 | Adapter spawner has an **explicit token-source whitelist per adapter** — does not inherit ambient env for secrets. Token comes from `~/.loop/secrets.json` or `LOOP_<ADAPTER>_TOKEN`, full stop. |

### 5.5 Slack Two-Token STRICT SPLIT (non-negotiable)

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L16 | Bot token (`xoxb-`) can only write; only user token (`xoxp-`) can read DMs / private / non-member channels / search. Bot reads silently miss most of the user's activity. | `AGENTS.md` Rule #5; Slack policy archive 2026-05-20 | Slack adapter exposes `slack.read.*` (xoxp only) and `slack.write.*` (xoxb only) as separate types. Mixing them at call site is a compile error. |

### 5.6 Memory & Session Model

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L17 | Memory files are **point-in-time snapshots** — always live-retest before acting on a memo's diagnosis. | Monthly rollup May 2026, lesson #19 | Memory entries have `confirmed_at` + `auto_expire_after`. Older diagnostic claims surface a "retest before relying" badge. |
| L18 | Curated session source rule — never re-parse `~/.claude/` or `~/.cursor/` directly. Consume the curated index. | Curated-source rule archive 2026-05-25 | Loop ships a `loop session index` daemon emitting a clean curated JSONL; all consumers (memory builder, friction analyzer, future agents) read the index, never raw runtime files. |
| L19 | Memory has multiple cadences and all matter: daily · weekly · monthly · friction · self-assessment · handoff · pr-triage · unresolved-tracker. | Memory inventory (~250 files Apr–Jun 2026) | `memory/` is a versioned directory tree with first-class scheduled rollups. Cadences pluggable. |

### 5.7 Tooling & MCP Discovery

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L20 | "Tool not found" is rarely the right answer — a configured MCP-CLI directory almost always has a CLI for the job. | `AGENTS.md` Rule #4; new-rule archive 2026-03-20 | `loop mcp list` (reads a configurable registry index) and `loop mcp call <cli> <verb>` built in. *If no MCP-CLI directory is configured, this becomes a no-op — Loop core does not require it (G5).* |
| L21 | Check `TOOLS.md` first before reaching for generic OSS tools. | `AGENTS.md` Rule #3 | Persona brain's `TOOLS.md` is consulted by the planner before any tool resolution. |
| L22 | Generic markdown != Slack mrkdwn. Bold is `*x*` not `**x**`; links are `<url\|text>` not `[text](url)`. | Slack system-prompt evidence | Loop's Slack adapter has a hardened mrkdwn renderer; pre-flights every outgoing message. |

### 5.8 Multi-Engine Reality (from `ant` vs PA comparison)

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L23 | Three abstraction layers exist and all three matter: raw REST (`ant`), SDK + custom tool loop (PA's `claudeapi` submodule), CLI subprocess (PA's `claudecodeapi` submodule). | Comparison study 2026-06-04 | Engines plug in behind one `Agent` interface; their capabilities are **declared** (`streaming`, `tool_loop`, `mcp_native`, `session_resume`, `image_input`) so the queue dispatches correctly. |
| L24 | Hand-rolled Python tool-use loops fall behind SDK changes (mid-conversation system blocks, output-token details). | Same | Engine adapters keep parity tests against current SDK/CLI versions and emit a `version_check` health event. *(Tactical — but rolled into A7.)* |
| L25 | `--session-id` / `--resume` are the right Claude Code continuity primitive. Don't re-implement transcript management — let the CLI/SDK own it; loop only owns the project ↔ session mapping. | `loop/internal/store/` already does this | **Keep doing this. Don't reinvent.** |

### 5.9 Multi-Phase Projects & Manager Mode

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L26 | Plan-driven multi-phase execution is muscle memory: *CreatePlan → user confirms → todos in_progress → don't stop until done*. Ran 10+ times in May 2026 alone. | Monthly rollup May 2026 "Plan-Driven Multi-Phase Execution" | `loop project generate` (AI plans) + `loop project launch` (queue executes sequentially), with `ask` gates between phases. |
| L27 | `ask` gates between phases for human review are canonical (a recorded audit paused at Phase 2 for review). | Same | Project schema supports per-phase `gate: ask\|auto`. |
| L28 | Notify-channel posts are **mandatory** on launch / phase-complete / failure / pause. | `AGENTS.md` Manager Mode | Project executor has a pluggable `notify` hook. Default config falls back to stdout; private adapter (if configured) can bind a specific channel ID. |
| L29 | 3-strike rule: same approach fails 3 times → STOP, escalate. Never a 4th attempt. | `AGENTS.md` Rule #1 | Retry policy caps at 2 retries (3 attempts total) → ask gate. Project executor surfaces "Strike N/3" in notify. |
| L32 | **Manager Mode** is a first-class operating mode: agent plans → user approves → queue executes → agent verifies + reports per phase. | `AGENTS.md` Manager Mode | `loop manage <project>` CLI flow + `loop://manage` web surface. Phases auto-pause on `ask` gates; resume on user approval. |
| L33 | **Domain workflow templates** (e.g. a 12-phase ETL lifecycle: requirements → workspace init → ETL gen → DDL → audit → workflow YAML → testing → deploy → certify → monitor → docs → git → comms) are the *template* for any multi-phase domain-specific project. | `USER.md` workflow patterns | Loop ships a generic `etl-12phase.tmpl.yaml` project template (in `templates/`) that an OSS user can clone or ignore. Domain-specific phase content lives in the private adapter. |

### 5.10 OSS-Readiness

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L30 | An earlier OSS migration attempt (Feb 2026, 7 phases) showed it's *hard* to retroactively decouple a private stack from its employer — content filters block specific internal product names even from being mentioned in prompts. | OSS-migration archive 2026-02-23 | **Build OSS-clean from day one.** No employer-internal domains/usernames/internal URLs/proxy assumptions in core. Private integrations live in `loop-private-adapter` (separate optional repo). |

### 5.11 `:ultrathink:` Deep-Investigation Pattern

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L31 | When stakes are high, switch into ultrathink: TODO plan → multiple authoritative sources in parallel → cross-verify → evidence table → confirm with user before sending. | `AGENTS.md` Rule #8; gold-standard investigation case studies | **Concrete spec (§6.7.2):** ultrathink toggle forces (a) ≥3 source-class lookups, (b) evidence table emission, (c) verifier run, (d) human-gate before output ships to any external surface. Not just a longer prompt — a state-machine. |

### 5.12 Operational Patterns (newly elevated from `AGENTS.md`)

| # | Lesson | Evidence | Loop requirement |
|---|--------|----------|------------------|
| L34 | **Notify defaults & channel discipline.** A single configured notify channel is the canonical event sink. | `AGENTS.md` notification patterns | Default Slack-adapter config binds `notify_channel = $LOOP_NOTIFY_CHANNEL` and falls back to stdout. Private adapter (if configured) injects its own channel ID. |
| L35 | **Calendar filtering.** Use only the configured primary calendar; exclude team / holidays / on-call calendars. | `USER.md` calendar reporting rule | Loop's calendar adapter (when configured) accepts an `include`/`exclude` filter list of calendar IDs. |
| L36 | **Physical-resource policies.** Resource bookings (e.g. meeting rooms) need capacity + location filters and exclusion rules (e.g. exclude pod/balcony types). | `AGENTS.md` resource-booking rules | Encoded as YAML policy under `policy/resources.yaml`. Core ships only a generic "policy file" mechanism; concrete rules live in the private adapter. |
| L37 | **Family-first time-of-day routing.** Evenings reserved for family unless explicitly overridden. | `USER.md` family constraint | Scheduler exposes a `quiet_hours` policy. Default config sets evenings local-time as quiet. |

---

## 6. Target Architecture

### 6.1 Layered view

```
┌─────────────────────────────────────────────────────────────────────┐
│                      Surfaces (surface adapters)                     │
│  Web UI · REST · CLI · Slack · Voice · Webhooks · MCP-call-in        │
└─────────────────────────────────────────────────────────────────────┘
                  │       │       │       │       │
                  ▼       ▼       ▼       ▼       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                          Loop Core (Go binary)                       │
│                                                                      │
│  Persona Brain   Job Queue   Project Engine   Scheduler   Memory     │
│  (5 files)       (per-WD     (phases +        (cron-      (curated   │
│                   mutex)      gates)           like)       index)    │
│                                                                      │
│       ─── Security middleware (allowlist · prompt-inject · paths) ──│
│       ─── Observability (structured logs · /healthz · /metrics) ────│
└─────────────────────────────────────────────────────────────────────┘
                  │       │       │       │       │
                  ▼       ▼       ▼       ▼       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                  Engine Adapters (Agent interface)                   │
│  claude-native-api · claude-code-cli · codex-cli · ollama · ant      │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│            External — APIs · CLIs · MCP servers · MCP CLIs           │
│         Anthropic · OpenAI · Ollama · ~/.mcp-cli/bin/*               │
└─────────────────────────────────────────────────────────────────────┘
```

### 6.2 What we keep from `loop` (as-is or near-as-is)
- Single Go binary, embedded UI (`//go:embed`).
- Cobra CLI shell.
- `Agent` interface + SSE event channel pattern.
- Atomic JSON write pattern in `internal/store/` (CreateTemp → write → Rename) — *for non-DB state only*.
- Per-project model with `workingDir` + Claude session ID mapping.
- React + Vite + Tailwind v4 + shadcn/ui frontend.

### 6.3 What we add (priority order)

| # | Feature | Maps to |
|---|---------|---------|
| A1 | **Per-`work_dir` mutex** in executor. Second submission queues; same-session second submission warns. | L1, L2 |
| A2 | **`PersonaLoader`** reads 5 files at startup; exposes to engine adapters. Snapshot at job-start (not hot-reload mid-turn). | L8–L11 |
| A3 | **`JobQueue`** — SQLite-backed, prioritized, retryable (max 2 retries → escalate). Statuses: `queued` `running` `succeeded` `failed` `cancelled` `escalated`. | L1, L2, L29 |
| A4 | **`ProjectEngine`** — AI-planned phases + steps; sequential; per-phase `gate: ask\|auto`; notify hooks. | L26–L28, L32, L33 |
| A5 | **`Scheduler`** — cron + interval + one-shot. SQLite-backed. `quiet_hours` policy. | L37, sentinel parity |
| A6 | **`MemoryStore`** — daily/weekly/monthly/friction/handoff cadences. `confirmed_at` + `auto_expire_after`. SQLite FTS5 index over the markdown tree for query (B5 fallback ready). | L17–L19 |
| A7 | **`EngineRegistry`** — `Agent` interface + capability flags (`streaming`, `tool_loop`, `mcp_native`, `session_resume`, `image_input`); per-engine `Healthz()` + `VersionCheck()`. | L23–L25 |
| A8 | **`MCPClient`** — discover a configurable bin directory, parse its registry index, call CLIs, `/tmp` spill for >2 KB results. **Optional dependency.** | L20 |
| A9 | **`SecurityLayer`** — fail-closed allowlist middleware; prompt-injection regex; **path/cmd allowlist** (allowlist > denylist); token-source whitelist per adapter. | L12–L15 |
| A10 | **`SlackAdapter`** — two-token STRICT SPLIT enforced as distinct Go types. Mrkdwn renderer. 4-layer allowlist. | L13, L16, L22 |
| A11 | **`SessionIndex`** — read-only curated JSONL over all engines' runtime session files. Sole sanctioned read path. | L18 |
| A12 | **`Verifier`** — every executor "done" pairs with a verifier read (e.g. `git log origin/<branch>`, `cat <file>`, `gh pr view`). Result includes both. | L5 |
| A13 | **`UltraThinkMode`** — concrete state-machine (§6.7.2), not a vibe. | L31 |
| A14 | **`Observability`** — structured JSON logs, `/healthz`, `/readyz`, optional Prometheus `/metrics`. | SRE hat |
| A15 | **`policy/` directory** — generic YAML policies (quiet hours, calendar filter, resource booking) loaded by adapters. Concrete instances ship in the private adapter. | L35–L37 |

### 6.4 Storage layout (proposed)

```
$XDG_CONFIG_HOME/loop/              # default ~/.loop/
├── config.yaml                     # ports, engines, adapters, policies
├── persona/                        # the 5-file brain
│   ├── IDENTITY.md
│   ├── USER.md
│   ├── SOUL.md
│   ├── TOOLS.md
│   └── AGENTS.md                   # CLAUDE.md is a symlink to this
├── secrets.json                    # adapter tokens; chmod 600
├── data.db                         # SQLite — projects, jobs, schedules, FTS index
├── sessions_index.jsonl            # curated index, append-only
├── memory/
│   ├── YYYY-MM-DD.md
│   ├── weekly-YYYY-MM-DD.md
│   ├── monthly-YYYY-MM.md
│   └── friction/
├── logs/
│   └── loop.YYYY-MM-DD.log         # structured JSON, rotated daily
├── policy/
│   ├── quiet_hours.yaml
│   ├── calendar_filter.yaml
│   └── resources.yaml
└── tmp/                            # >2KB tool-result spill
```

### 6.5 Concurrency Model

- **Worker pool:** N goroutines (default `N = runtime.NumCPU()`, configurable). One job per worker at a time.
- **Locks:**
  - `work_dir mutex` — `map[string]*sync.Mutex` keyed by absolute `work_dir`. In-memory; lost on restart (acceptable — locks should not survive process death; any work_dir state that *should* survive lives in SQLite).
  - `session_id mutex` — same shape, keyed by `session_id`.
  - Acquisition order: `work_dir → session_id` (deadlock-free).
- **Cancellation:** every job runs under `context.Context`. CLI `loop job cancel <id>` cancels the context; subprocess engines receive `SIGTERM` then `SIGKILL` after grace.
- **Crash recovery:** jobs in `running` state at startup → marked `interrupted` and re-queued (or escalated if `interrupted_count >= 2`). Project phases in `running` state at startup → paused, surface a re-launch prompt.
- **Single-process only.** No multi-replica orchestration. Documented constraint.

### 6.6 Observability & Failure Modes

**Logging.** Structured JSON to `~/.loop/logs/loop.YYYY-MM-DD.log` + stderr. Fields: `ts`, `level`, `job_id`, `project_id`, `engine`, `event`, `payload`.

**Endpoints.**
- `GET /healthz` — process alive.
- `GET /readyz` — DB open, persona loaded, all enabled engines `Healthz() == ok`.
- `GET /metrics` — Prometheus format (opt-in via config).

**SLO targets (informal, single-user).**
| Metric | Target |
|---|---|
| Job submit → `running` start | p50 < 200 ms, p99 < 2 s |
| `loop ui` cold start | < 1 s |
| Recovery from crash | All in-flight jobs reconciled within 5 s of next start |

**Failure-mode matrix.**
| Failure | Behavior |
|---|---|
| SQLite locked | Retry with backoff (50 ms → 2 s); after 10 s, fail job with `db_contention`. |
| Disk full | New jobs rejected with `disk_full`; in-flight jobs allowed to drain. Notify channel posts a `🛑 disk_full` alert if Slack adapter loaded. |
| Engine binary missing | Adapter `Healthz()` returns `binary_not_found`; `/readyz` reports `degraded`; jobs targeting that engine fail-fast with a clear "install X" message. |
| Network down mid-tool-call | Engine adapter surfaces the error; job marked `failed`; not retried automatically (might be expensive). |
| Process killed mid-job | On next start, job marked `interrupted` and surfaced for re-launch. |
| Token rotated underneath | Adapter detects `invalid_auth` (Slack pattern); `Healthz()` flips to `auth_failed`; surface emits `🔑 token rotation required`. |

**Backup.** `~/.loop/` is plain files + SQLite. `sqlite3 .backup` + `rsync ~/.loop/ <dest>` is the documented backup recipe.

### 6.7 Security & Threat Model

**Adversary surface.**
- *Network-local attacker* on the LAN trying to hit `loop` HTTP surfaces.
- *Malicious tool-call output* from an engine attempting prompt injection on the next turn.
- *Accidental Slack misroute* — bot DMing wrong user, posting to wrong channel.
- *Stale or rotated credentials* in environment.

**Controls.**

| Control | Spec |
|---|---|
| **Passcode-required network surfaces** | No web UI / REST / Slack listener starts without a configured passcode. Missing → loud auto-gen: `\n\n========================================================\n  LOOP FIRST-RUN PASSCODE: <16-char>\n  Persisted to ~/.loop/secrets.json (chmod 600)\n  Use this for web UI / REST / Slack auth.\n========================================================\n\n` printed to stdout, logged, **and saved as a one-shot file `~/.loop/FIRST_RUN_PASSCODE.txt`**. Process continues — no anonymous traffic ever served. |
| **Allowlist > Denylist** | `path_allowlist` (e.g. `~/workspace/**`) and `cmd_allowlist` (e.g. `git`, `cat`, `ls`, `gh`, `cargo`, …). Tool calls outside the allowlist are refused. Denylists allowed as a *second* layer for known-bad classes (e.g. `rm -rf /`, `curl <internal>`), never as primary. |
| **Token-source whitelist** | Adapter spawner does *not* inherit `os.Environ()`. Each adapter declares which secrets it needs by name; loop injects them from `~/.loop/secrets.json` only. Closes the `~/.env` collision class (L15). |
| **Prompt-injection regex** | Outbound user/tool content is scanned for known injection patterns (`Ignore previous instructions`, role-flip, system-prompt-leak attempts). Hit → tagged `suspicious=true`, logged, *not* automatically blocked (false-positive rate too high) — passed to the planner with the suspicion flag set. |
| **Defense-in-depth allowlists on surfaces** | Slack adapter: 4 layers (channel + reactor + thread author + DM blackhole). REST: passcode + optional IP allowlist. |
| **Audit log** | Every `ask` gate approval, every secret read, every cross-allowlist refusal is appended to `~/.loop/logs/audit.YYYY-MM-DD.log` (separate from runtime logs). |

#### 6.7.2 UltraThink Mode — concrete spec

When a job is launched with `ultrathink: true` (CLI flag `--ultrathink` or message contains `:ultrathink:`):

1. **TODO emission.** Executor must emit a structured TODO plan as its *first* event. Plan is logged to job record.
2. **Multi-source verification.** Executor must invoke ≥3 source-class lookups before producing any final answer. Source classes: `code` (grep/repo), `live data` (DB / API), `docs` (markdown/wiki/MCP), `Slack/email thread context`, `engine introspection`. Lookups are logged with source + result.
3. **Evidence table emission.** Final answer must include an evidence table (`source | authority | finding`).
4. **Verifier run** (A12) — mandatory, not optional.
5. **Human gate.** If the surface is external-facing (Slack post, email send, PR open), Loop **pauses** at an `ask` gate, posts the proposed output + evidence table to the notify channel, waits for explicit approval.
6. **Persona override.** UltraThink jobs receive a temp-override `SOUL.md` block re-asserting Rule #8 verbatim.

UltraThink is a state-machine, not a longer prompt.

---

## 7. Key Design Decisions (locked-in)

| # | Decision | Why | Source |
|---|----------|-----|--------|
| D1 | **Single Go binary**, embedded UI, no Python in core. | OSS + ops simplicity; PA monolith pain. | All |
| D2 | **5 persona files**, no more, no less. Versioned `vX.Y.Z`. | 41-file `v2` rejection. | L8 |
| D3 | **Per-`work_dir` mutex** in executor. | #1 production friction. | L1 |
| D4 | **Engines are plug-ins** behind one interface; capabilities **declared**. | Three layers all matter. | L23 |
| D5 | **Slack STRICT SPLIT** is type-enforced (compile error to mix). | Avoid silent misses. | L16 |
| D6 | **Fail-closed security defaults.** Missing passcode = loud auto-gen + persist; never anonymous. | Auth-bypass incident. | L12 |
| D7 | **Curated session index** is the only sanctioned read path. | Curated-source rule. | L18 |
| D8 | **3-strike + escalate.** Max 2 retries, then ask gate. | Rule #1. | L29 |
| D9 | **Notify channel posts** on project launch / phase-complete / failure / pause. | Manager Mode. | L28, L32 |
| D10 | **Verifier-paired Done** — every executor "done" includes verifier output. | Rule #0 incidents. | L5 |
| D11 | **Karpathy 4 rules** (§7.5) ship in default `SOUL.md` template. | Persona-refactor lesson. | L10 |
| D12 | **No semantic retrieval / vector store in core.** Defer to M5+. | `v2` rejection. | L8 |
| D13 | **`.agents/` real, `.claude/` + `.cursor/` symlinks** in scaffolded projects. | Wrapper-update fallout. | L9 |
| D14 | **MCP CLI discovery** via configurable bin directory; **optional dependency** for core. | Rule #4 + G5. | L20 |
| D15 | **Memory cadences are first-class.** Daily / weekly / monthly / friction. SQLite FTS5 over markdown for query. | ~250 files prove value. | L19 |
| D16 | **OSS-clean core** + optional `loop-private-adapter`. | PA OSS migration pain. | L30 |
| D17 | **Slack mrkdwn renderer** hardened. | System-prompt evidence. | L22 |
| D18 | **`:ultrathink:` is a state-machine** (§6.7.2), not a prompt tweak. | Hostile-reviewer critique. | L31 |
| D19 | **Atomic JSON writes for non-DB state.** SQLite for queryable/transactional state. *(Resolves v0.1 contradiction.)* | Loop precedent + new clarity. | Loop |
| D20 | **Token-source whitelist per adapter** — no ambient env. | Slack `invalid_auth` saga. | L15 |
| D21 | **No telemetry by default.** No phone-home; opt-in only. | OSS-maintainer hat. | Non-goal |
| D22 | **XDG_CONFIG_HOME** respected; `~/.loop/` is the fallback. | Future-self regret. | OSS hat |
| D23 | **Persona = snapshot at job-start**, not hot-reload mid-turn. | Mid-turn race risk. | DE hat |

### 7.5 Karpathy's 4 Rules (enumerated — ships in default `SOUL.md`)

> Source: persona-refactor archive 2026-05-20

1. **Think Before Coding.** State assumptions explicitly; if multiple interpretations exist, list them — don't pick silently. Push back when a simpler approach exists.
2. **Simplicity First.** Minimum viable solution. No speculative features, no premature abstractions, no error handling for impossible scenarios.
3. **Surgical Changes.** Touch only what you must. Don't improve adjacent code, comments, or style unless explicitly asked.
4. **Goal-Driven Execution.** Transform vague requests into verifiable goals before starting. State a brief plan with verifiable checkpoints.

---

## 8. Anti-Patterns (we will NOT do)

| # | Anti-pattern | Why we're rejecting it |
|---|--------------|------------------------|
| AP1 | 40+ persona files / "layered cognitive architecture". | `v2` rejected. |
| AP2 | Auth-bypass "DEV ONLY" fallbacks. | Bossclone friction #4. |
| AP3 | "Command executed successfully (no output)" reply on empty stdout. | Friction #3. |
| AP4 | Two executions on same `work_dir` without serialization. | Friction #3 + #6. |
| AP5 | Summarizing a URL/permalink without fetching it. | Friction #1. |
| AP6 | Bot-token reads of DMs / private channels. | Silently miss user's activity. |
| AP7 | Re-parsing `~/.claude/projects/*.jsonl` from random consumers. | Curated source rule. |
| AP8 | Vendoring `claude-code` or `codex-cli` source. | We wrap, we don't fork. |
| AP9 | Python venvs / Docker required to run. | OSS distribution friction. |
| AP10 | Employer-internal URLs / proxies in core. | OSS-clean from day one. |
| AP11 | Long-turn jobs that silently drop their final answer. | Friction #3. |
| AP12 | Inheriting ambient env for adapter tokens. | Slack `invalid_auth` saga. |
| AP13 | Markdown `**bold**` in Slack output. | Slack mrkdwn != md. |
| AP14 | Asking the user for metadata you can look up. | Behavioral-lessons #1. |
| AP15 | Claiming "Done ✅" without a verifier read. | Rule #0 violations. |
| AP16 | Denylists as *primary* protection. | Allowlist > denylist (Security hat). |
| AP17 | Hot-reloading persona files mid-turn. | Race risk (D23). |
| AP18 | Hard-coding a specific notify channel ID in core. | Lives in the private adapter (L34). |
| AP19 | Hand-rolled markdown→Slack converters per call site. | Centralize in mrkdwn renderer (L22). |

---

## 9. Phased Roadmap

> Phasing assumes the author is the only user during M0–M2. M3 = "second user can clone and run." M4 = OSS-public.

### M0 — MVP, ship in 1 week
*Ship the three highest-ROI fixes immediately. Value before scope.*
- [ ] Adopt `.agents/` canonical layout in `loop`; symlink `.claude/` + `.cursor/`.
- [ ] Drop in the 5-file persona brain (sanitized template).
- [ ] Wire `PersonaLoader` into existing `ClaudeCodeAgent.Run` — snapshot at job-start.
- [ ] **Per-`work_dir` mutex** in executor (the #1 fix).
- [ ] **Verifier-paired Done** v0 — when turn touched files/git, attach `git status` + `git log -1` + touched-file `cat` heads to the final event.

**Acceptance:** demo two concurrent submissions on same `work_dir` → second queues; demo a code-touching turn → final event includes verifier output.

### M1 — Job Queue + Multi-Engine (2–3 weeks)
- [ ] SQLite migration: state → `data.db`. Atomic-JSON kept for non-queryable config/state.
- [ ] `JobQueue` package; existing chat endpoint becomes queue producer.
- [ ] `EngineRegistry` + capability flags.
- [ ] `claude-native-api` adapter (SDK + tool loop, mirroring PA's `claudeapi` submodule).
- [ ] CLI: `loop job submit / list / show / cancel / retry`.

### M2 — Projects + Scheduler + Memory + MCP (3–4 weeks)
- [ ] `ProjectEngine` with `gate: ask|auto`; `loop project generate / launch / show / pause / resume`.
- [ ] `Scheduler` (cron + interval + one-shot).
- [ ] `MemoryStore` with daily/weekly/monthly/friction cadences + SQLite FTS5 query.
- [ ] `MCPClient` — registry parse, CLI call, `/tmp` spill.
- [ ] `SessionIndex` daemon.
- [ ] Engine adapters: `codex-cli`, `ollama` (optional), `ant`.

### M3 — Surfaces, Security, Observability (3 weeks)
- [ ] `SecurityLayer` — passcode auto-gen, allowlist middleware, prompt-injection scanner, token-source whitelist.
- [ ] `SlackAdapter` — two-token STRICT SPLIT; mrkdwn renderer; 4-layer allowlist.
- [ ] REST API stabilized at `/api/v1/*` with passcode auth.
- [ ] `Observability` — JSON logs, `/healthz`, `/readyz`, opt-in `/metrics`.
- [ ] `UltraThinkMode` state-machine.
- [ ] MCP call-in surface (Loop *is* an MCP server for Cursor / Claude Code).

### M4 — OSS Release (2 weeks)
- [ ] Verify Loop works with no MCP-CLI directory present.
- [ ] Split `loop-private-adapter` into separate optional repo.
- [ ] Docs site (MkDocs Material): Quick Start (5-min), Concepts, Recipes, FAQ.
- [ ] Repo hygiene: `LICENSE` (MIT), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue/PR templates, GitHub Actions CI.
- [ ] Cross-platform: macOS + Linux verified; WSL best-effort.
- [ ] CI: golden test fixtures per engine adapter; SDK/CLI version-check (L24).

### 9.5 Kill Criteria / Rollback Plan

We abandon `loop` and stay on `personal-assistant` if any of these are true at M2:

- M2 reliability < PA reliability over 2 consecutive weeks (more friction items per week).
- Per-`work_dir` mutex doesn't measurably reduce concurrent-execution incidents.
- We can't ship `claude-native-api` adapter at feature parity with PA's `claudeapi` submodule in M1.
- OSS-clean discipline collapses (≥3 employer-internal references leak into core).

**Rollback path:** PA stays running and authoritative throughout M0–M2. Loop is a *parallel* installation, not a replacement. Cutover happens only when Loop ≥ PA on the metrics above.

### 9.6 Cross-platform & Telemetry Stance

- **Platforms:** macOS (primary), Linux (primary), WSL2 (best-effort), Windows native (out of scope for v1).
- **Telemetry:** **off by default.** No phone-home. Opt-in `--telemetry` flag enables local-only JSON logging of anonymized event counts (never sent over network) for the user's own analysis.

---

## 10. Open Questions

Numbered Q1–Q14 — answer terse + numbered.

1. **Naming.** Keep `loop`, rename (`loop-pa`, `agentloop`, `mission`)? Decide before M4.
2. **M0 scope final?** Mutex + persona + verifier-paired-done in 1 week — or pull in queue too?
3. **Engine priority for M1.** `claude-native-api` first (parity with PA) or `codex-cli` first (local Ollama)?
4. **Memory location.** `~/.loop/memory/` or `~/workspace/loop-memory/` (so you can `git push` like the existing personal memory dir)?
5. **Curated session index format.** Match existing personal-assistant `sessions_index.json` shape (drop-in compat) or design clean?
6. **Slack adapter parity.** Drop-in replacement for PA's slackbot submodule (eventually deprecate PA Slack), or coexist?
7. **Voice.** In v1 scope or `loop-voice-adapter` later (M4+)?
8. **MCP call-in.** Loop itself exposes MCP surface (Cursor/Claude Code can call `loop.job.submit`)? Could be killer.
9. **Project templates.** Port the existing PA sentinel project templates as-is or rewrite for Loop schema?
10. **Persona versioning policy.** Auto-bump on every `loop persona save`, or manual `loop persona tag vX.Y.Z`?
11. **Verifier strictness.** Hard-fail job on `verifier_mismatch`, or surface flag and let surface decide?
12. **OSS audience.** Realistic target: (a) a small group of colleagues, (b) DE/ML community on GitHub, (c) general dev with an Anthropic key?
13. **Family quiet hours.** Default policy values (e.g. evenings 18:00–22:00 local)? Override mechanism?
14. **Repo split timing.** Cut `loop-private-adapter` as a separate repo at M3 (before OSS release) or only at M4?

---

## Appendix A — Evidence Index (genericized)

All claims in this PRD are backed by entries in a private memory archive (~250 daily snapshots, Apr–Jun 2026). Categorical sources:

- **Monthly rollups** — consolidated themes, MCP-server shipping, Slack STRICT SPLIT adoption, Karpathy rules adoption.
- **Comparison studies** — `ant` CLI vs PA `claudeapi` submodule three-layer architecture analysis.
- **Weekly friction reports** — concurrent-execution race, image hallucination, auth-bypass, vision context loss, etc.
- **Behavioral-lessons archives** — minimal-change literalism, verify-push-merge protocol, "ask before you ask" pattern.
- **Rule-violations archives** — Rule #0 fabricated-push incident, Rule #2 security-block respect.
- **Persona-refactor archives** — `v2` 41-file rejection, 5-file `v1.1.0` adoption, Karpathy 4 rules.
- **Bossclone launch archive** — 4-layer allowlist, event-subscription vs scope.
- **OSS migration archive** — earlier OSS attempt pain (employer coupling, content filtering).
- **Curated-session-source archive** — never re-parse runtime files.
- **Slack-token root-cause archive** — env-collision root cause.
- **Engine-outage archives** — claude-code-cli sentinel failure pattern.
- **Persona-brain files** (`AGENTS.md`, `USER.md`, etc.) — Rules #0–#8, Manager Mode, STRICT SPLIT (Rule #5), MCP-CLI-first (Rule #4), `:ultrathink:` (Rule #8), resource-booking rules.
- **PA `README.md` + submodules** (`sentinel`, `claudeapi`, `claudecodeapi`) — architecture we are evolving away from.
- **`loop/CLAUDE.md` + `loop/README.md` + `loop/internal/*`** — current loop (the base we're building on).

---

## Appendix B — Glossary

- **5-file brain** — `IDENTITY.md`, `USER.md`, `SOUL.md`, `TOOLS.md`, `AGENTS.md`. Persona context loaded at every session start.
- **Engine** — an LLM execution backend (Claude API, Claude Code CLI, Codex CLI, Ollama, `ant`).
- **Engine adapter** — code that fronts an engine behind the `Agent` interface.
- **Surface** — a way users (or other agents) talk to Loop: Web UI, REST, CLI, Slack, Voice, MCP-call-in.
- **Surface adapter** — code that fronts a surface (e.g. `SlackAdapter`).
- **Job** — a single AI execution unit on the queue.
- **Project** — a multi-phase AI workflow with `ask`/`auto` gates between phases.
- **Manager Mode** — agent plans → user approves → queue executes → agent verifies/reports per phase.
- **work_dir** — filesystem directory a job operates on. Per-`work_dir` serialization is enforced.
- **Curated session index** — clean sanctioned JSONL view over engine runtime files. The only sanctioned read path.
- **STRICT SPLIT** — Slack two-token policy: bot writes only, user reads only.
- **`:ultrathink:`** — deep-investigation state-machine (§6.7.2); not a prompt tweak.

---

## Appendix C — Changelog

### v0.3 — 2026-06-10 (sanitization pass for public repo)

- **REMOVED** all employer-name references (genericized to "employer-internal" or stripped).
- **REMOVED** colleague names (genericized to "user", "teammate", "thread").
- **REMOVED** internal channel IDs and channel names (referred to as "configured notify channel").
- **REMOVED** internal building/room codes (L36 generalized to "resource-booking policies").
- **REMOVED** specific internal email (calendar filter generalized).
- **REMOVED** internal proper-noun product names (workflow templates referred to by category).
- **REMOVED** specific memory filenames in Appendix A (replaced with categorical groupings).
- **REPLACED** internal MCP registry path with a generic configurable directory.
- **REPLACED** specific private-adapter repo name with `loop-private-adapter`.
- **REPLACED** specific dev-environment terms with generic "dev machine".
- **PRESERVED:** salutation "Boss", agent persona name "Beast", first-name "Prabhu" (already public via GitHub username), personal project codenames `personal-assistant`/`bossclone`/`loop` (author's own work, not employer-trademarked).

### v0.2 — 2026-06-10 (10-persona critique pass)

- **NEW** §0 TL;DR (PM, Future-self).
- **NEW** §2.1 Strategic Bets — 5 explicit bets.
- **TIGHTENED** §2 Vision — 25-word headline + paragraph (was a run-on).
- **TIGHTENED** §3 Goals — 5 P0 + 5 stretch with acceptance signals (was 10 unranked).
- **NEW** §4.5 Prior Art — Letta, OpenWebUI, LibreChat, Open Interpreter, Dify, ant alone (OSS-maintainer + hostile hats).
- **NEW** L32 Manager Mode, L33 domain workflow template (Veteran Operator hat).
- **NEW** L34 notify defaults, L35 calendar filter, L36 resource-booking policy, L37 family quiet hours (Veteran Operator).
- **NEW** §6.5 Concurrency Model — worker pool, lock order, cancellation, crash recovery (DE hat).
- **NEW** §6.6 Observability & Failure Modes — logs, endpoints, SLOs, failure matrix, backup recipe (SRE hat).
- **NEW** §6.7 Threat Model + §6.7.2 UltraThink concrete spec (Security + hostile hats).
- **NEW** §7.5 Karpathy 4 rules enumerated inline (hostile hat — self-contained doc).
- **NEW** D19 resolves the "atomic JSON vs SQLite" contradiction; D20–D23 added.
- **NEW** AP16–AP19 (denylist primary, hot-reload mid-turn, hardcoded notify, ad-hoc mrkdwn).
- **TIGHTENED** M0 — shrunk to 1 week, 3 highest-ROI items (Ship-it CEO hat).
- **NEW** §9.5 Kill Criteria / Rollback Plan (Ship-it CEO).
- **NEW** §9.6 Cross-platform + telemetry stance (OSS-maintainer).
- **CLARIFIED** "fail-closed" = LOUD auto-gen (Security).
- **CLARIFIED** MCP-CLI registry is an optional dependency for core (G5 + L20).
- **CLARIFIED** Engine **vs** Surface adapter terms in glossary.

### v0.1 — 2026-06-10 (initial draft)

- Initial PRD with 10 sections + 2 appendices, 31 hard-won learnings, 19 design decisions, 15 anti-patterns, M0–M4 roadmap.

---

*Loop · v0.3 PRD · 2026-06-10 · `dev` branch · `~/workspace/loop/PRD.md`*
