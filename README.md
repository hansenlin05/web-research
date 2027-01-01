# Web Research Knowledge Base

A public repository of categorized web research findings, extracted from WorkBuddy workspace sessions. Each entry preserves source citations, access dates, credibility ratings, and "not adopted" items with reasons for direct reuse in similar task sessions.

## Where this repository fits

This repository holds the **evidence layer** of a three-layer split: findings with sources, access dates, and credibility tiers. The full contract between layers — methods in [`general-reusable-knowledge`](https://github.com/hansenlin05/general-reusable-knowledge), agent conventions in [`agent-shared-knowledge`](https://github.com/hansenlin05/agent-shared-knowledge), and the hardening path from evidence to method — is defined once in [LAYERING.md](https://github.com/hansenlin05/general-reusable-knowledge/blob/main/LAYERING.md).

## Repository Purpose

- **Source-neutral**: Research organized by *problem it solves* and *use case*, not by originating course, project, or session
- **Reusable granularity**: Each file covers one topic area with self-contained findings
- **Evidence trail**: Every claim tagged with source type, URL, access date, and credibility tier
- **Decision transparency**: Items considered but not adopted are documented with rationale

## Credibility Tiers

| Tier | Label | Criteria |
|------|-------|----------|
| 1 | **First-hand / Verified** | Directly tested, official docs, primary source |
| 2 | **IMA Knowledge Base** | Curated internal knowledge, peer-reviewed within workspace |
| 3 | **Web Research** | Public sources with URL + access date; subdivided by authority (official > reputable > community > anecdotal) |
| — | **Not Adopted** | Evaluated but rejected; reason recorded |

## Topic Directory

```
web-research/
├── README.md                          # This file
├── agent-memory-and-workflow.md       # Cross-session memory, handoff, subagents, rule metabolism
├── ai-writing-and-detection.md        # AI writing signals, detection methods, de-AI techniques
├── audit-methodology.md               # Process-evidence auditing, provenance scanning, checklists
├── academic-formatting.md             # Course-paper and journal formatting: title pages, spacing, captions, acknowledgments, Chicago/AER references
├── design-standards.md                # Speaking scripts, slides, posters, letters, itineraries
├── human-review-signals.md            # Human vs detector accuracy, text/code/file signals
├── travel-planning.md                 # Industry consensus, document production, workflows
├── identity-and-residency-planning.md # HK/mainland residency paths, nationality, official fees
├── mobile-roaming-and-gms.md          # China-Mobile roaming, Google services abroad, GMS attestation, US bands
├── communication-skills.md            # Audience, listening, writing, presenting, persuasion
├── tooling-conventions.md             # R/Python, python-pptx, GitHub sync, credentials
└── knowledge-base-maintenance.md      # Cadence, classification, naming, link discipline
```

## Usage

1. **Browse by topic** — Open the relevant `.md` file for consolidated findings
2. **Trace evidence** — Each bullet cites `[Tier N: Source, YYYY-MM-DD]` for verification
3. **Adapt freely** — Public domain / CC0 equivalent; no attribution required
4. **Contribute back** — PRs welcome for new research or corrections

## Maintenance

- **Same-turn backfill (2026-12-29)**: research conclusions, sources, and credibility tiers enter the matching topic file in the same session as the research (merge into an existing file, compress superseded entries to a pointer line, register a new topic file here). Verbatim evidence stays in the local workspace record.
- **Weekly**: Scan for broken links, update access dates on cited sources
- **Monthly**: Consolidate duplicate findings across files; prune superseded items
- **Quarterly**: Review credibility tiers against new official guidance

---

*Extracted and organised from work sessions. Last full extraction: 2026-12-01.*