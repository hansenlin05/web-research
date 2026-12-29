# Agent Memory & Workflow — Consolidated Web Research

**Layer**: Evidence (web-research). Method counterpart: `agent-shared-knowledge` (task-relay contract, AGENT_PRECISION, KB_RITUAL rule metabolism). Backfilled 2026-12-29 from local verbatim records 2026-12-13 / 12-16 / 12-17 / 12-18 / 12-27.

**Scope**: Cross-session memory and handoff structures, local cache bloat, subagent cost and parallelism, vendor skill practices, rule metabolism for self-evolving agents.

## Cross-session memory and relay (2026-12-13, 2026-12-27)

- Cache bloat drivers: session snapshots (tens to hundreds of MB per conversation), debug request/response dumps, duplicated fragment memories (same fact written five or six times), dead one-shot skills, automatic config backups. [Tier 3: hanguang.top, 2026-12-13]
- Two-tier cache design (L1 hot in-memory, L2 cold disk/SQLite), TTL plus capacity eviction (~200 MB cap, LRU), raw tool output written to disk logs but not re-fed into inference. [Tier 3: CSDN ×2, Juejin, 2026-12-13]
- Git-only relay: pull the repository to resume where the last session stopped; re-onboarding must verify state against repository facts and report mismatches instead of guessing. [Tier 3: Gitee WorkResume (MIT), Juejin Agent Handoff v0.6.0, 2026-12-13]
- Three-layer cross-machine files: a short daily-read index (3–5 active projects, 5–6 lines each: stopping point + next step), private repo mandatory; a stale stopping point is worse than no memory ("confidently wrong" beats honest ignorance as a failure mode). [Tier 3: bobochen.dev, 2026-12-27]
- Shared-memory write gate: memory is fact, not authorization — a stored "user usually approves direct commits" never derives into permission to deploy or delete; auto-capture hooks had maintenance cost above benefit and were removed by the author. [Tier 3: 16bh.github.io, 2026-12-27]
- Superseded merge: the 2026-12-13 storage-and-handoff record and the 2026-12-27 cross-session-memory record covered the same problem space; consolidated into this section 2026-12-29. Not adopted: per-machine live sync (the adopted design is git relay + read-on-start).
- Hardened into `agent-shared-knowledge` (task-relay ACTIVE.md index + six-section handoff, 2026-12-27).

## Subagent cost and parallelism (2026-12-16)

- Multi-agent systems consume roughly 15× the tokens of a single chat (single agent ~4×); token usage explains ~80% of performance variance on browsing-type tasks. [Tier 2: Anthropic engineering retrospective, 2026-12-16]
- Opus lead + Sonnet subagents scored +90.2% over Opus alone on an internal research eval; 3–5 parallel subagents cut research time by up to 90%. Vendor-run data, directional only. [Tier 2: Anthropic, 2026-12-16]
- Read operations parallelize safely; writes stay single-threaded — "multi-read, single-write" reconciles Cognition's "Don't Build Multi-Agents" with Anthropic's own research system. [Tier 2: LangChain analysis of Cognition position, 2026-12-16]
- Split threshold: tools <~10 and a single task domain → stay single agent; heavily overlapping toolsets or clearly separable domains → consider splitting. Every subagent needs turn/token caps and an explicit done condition; return ~1–2k token conclusions, never raw output. [Tier 1–2: OpenAI "A Practical Guide to Building Agents", Anthropic "Building Effective Agents", 2026-12-16]
- Hardened into `agent-shared-knowledge/AGENT_PRECISION.md` "Subagents" (2026-12-16).

## Vendor repos and skill practice (2026-12-17)

- The highest signal-to-noise content in skill files is a Gotchas section accumulated from common failure points — same shape as the PITFALLS symptom index. [Tier 2: libukai/awesome-agent-skills, shanraisshan/claude-code-best-practice, 2026-12-17]
- Skill usage metering via PreToolUse hooks surfaces skills whose trigger rate is below expectation; the local system had no metering until evals landed. [Tier 2: Tosn/claude-code-best-practice-zh, 2026-12-17]
- Progressive disclosure: a skill is a folder, not a file; details split into `references/`. [Tier 2, 2026-12-17]
- Instruction file ≤200 lines; fixing the same mistake twice → retrospective → update the rule file (Anthropic and Codex official guidance agree). [Tier 1: developers.openai.com/codex/learn/best-practices, 2026-12-17]

## Self-evolution and rule metabolism (2026-12-18)

- Rule lifecycle as four falsifiable operations — ADD (verified net-new constraint), NARROW (restrict an overly broad rule), REPLACE (atomically supersede), RETIRE (conditions no longer apply): "Every authoritative-rule candidate is treated as a falsifiable hypothesis rather than an unquestioned permanent decree." [Tier 1: openai/codex RFC #40575, 2026-12-18]
- Memory tooling landscape: Anthropic memory tool (multi-session mode, expiry), OpenAI server-side compaction guide, session-memory cookbook (trimming vs summarization trade-offs). [Tier 1: platform.claude.com, developers.openai.com ×3, 2026-12-18]
- Practitioner budget patterns: 200-line rule files with monthly cleanup lists; a 28 KiB AGENTS.md budget enforced by a check script — same shape as the 25,600-byte ritual budget. [Tier 2: claude-code-playbook, gf-labs/claude-toolbox context-hygiene, kid941005/dsh-config-manager, 2026-12-18]
- Sources 11–15 of the local record lost their URLs to context compaction; conclusions retained there marked unverified (出处未复核). [Tier 2, uncertain]
- Hardened into KB_RITUAL rule-metabolism section and byte-budget check (2026-12-18, extended 2026-12-28).
