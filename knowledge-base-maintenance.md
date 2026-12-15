# Knowledge Base Maintenance — Consolidated Web Research

**Scope**: Cadence, classification principles, file naming, link discipline, effectiveness indicators, and growth protocols for reusable knowledge bases — extracted from WorkBuddy sessions and validated against personal knowledge management literature.

---

## 1. Maintenance Cadence (Evidence-Based)

**Source**: First-hand WorkBuddy sessions (Tier 1) + *Tiago Forte* "Building a Second Brain" (Tier 3) + *Andy Matuschak* "Evergreen Notes" (Tier 3) + *Obsidian* community practices (Tier 3, 2025-11)

### 1.1 Daily (10 Minutes) — Capture & Triage
| Action | Tool | Trigger |
|--------|------|---------|
| **Inbox zero** | Obsidian daily note / WorkBuddy workspace | End of work session |
| **Fleeting → Literature** | Move highlights with source to `literature/` | During reading |
| **Literature → Permanent** | Rewrite in own words; link to 2+ existing notes | When insight crystallizes |
| **Link check** | `git status` + broken link scan | Before commit |

### 1.2 Weekly (30 Minutes) — Consolidate
| Action | Tool | Output |
|--------|------|--------|
| **Duplicate merge** | `grep -r "key concept" --include="*.md"` | Single canonical entry |
| **Orphan hunt** | `find . -name "*.md" -exec grep -l "^#" {} \;` | All notes linked from index |
| **Source refresh** | Re-visit Tier 3 URLs; update access dates | Current citations |
| **Tag normalize** | YAML frontmatter `tags:` consistency | Queryable taxonomy |

### 1.3 Monthly (45 Minutes) — Structure & Prune
| Action | Tool | Decision Rule |
|--------|------|---------------|
| **Directory review** | `tree -L 2` | Split if >15 files; merge if <3 |
| **Supersession check** | Compare "Last updated" vs "Source date" | Archive if source >2 years old & no Tier 1 update |
| **Effectiveness audit** | Time-to-retrieve test (see §4) | Target: <3 min for any topic |
| **Growth plan** | Identify 3 gaps from recent sessions | New research tasks created |

### 1.4 Quarterly (90 Minutes) — Strategy
- Re-evaluate classification scheme (use-based vs source-based)
- Audit public vs private repo boundaries
- Update tooling (scripts, CI, templates)
- Share / publish high-value subsets

---

## 2. Classification: Use-Based, Source-Neutral

**Source**: User convention established 2026-11-24 (Tier 1) + *Matuschak* "Evergreen Notes" principle: "Notes should be organized by *what they're for*, not *where they came from*"

### 2.1 Core Principle
> **Classify by the problem it solves and the use an entry serves. Never by course code, document type, institution, or author.**

### 2.2 Directory Naming Convention
| Good (Use-Based) | Bad (Source-Based) |
|------------------|-------------------|
| `audience-and-psychology/` | `comm-220/week-1/` |
| `travel-planning/` | `personal/yellowknife-2026/` |
| `design-standards/posters/` | `templates/poster-36x48/` |
| `ai-writing-and-detection/` | `research/gptzero-signals/` |

### 2.3 Cross-Reference Over Hierarchy
- **Primary**: File lives in *one* use-based directory
- **Secondary**: `README.md` index lists relevant files across directories
- **Tertiary**: In-file `Cross-Reference Index` section links related topics

### 2.4 Public vs Private Separation
| Public Repo (`general-reusable-knowledge`, `web-research`) | Private Repo (`agent-shared-knowledge`) |
|-----------------------------------------------------------|-----------------------------------------|
| Generalizable methods, frameworks, checklists | User preferences, audit habits, pitfalls, process notes |
| No personal identifiers | Credentials, tokens, private URLs allowed |
| CC0 / public domain equivalent | Not shared; local + authorized remotes only |
| Source-neutral names | Can reference specific projects/courses internally |

---

## 3. File Naming & Link Discipline

**Source**: First-hand (Tier 1) + *Obsidian* community conventions (Tier 3, 2025-10)

### 3.1 File Naming (Keypad-Friendly)
| Pattern | Example | Rationale |
|---------|---------|-----------|
| `kebab-case.md` | `ai-writing-and-detection.md` | URL-safe, sortable, readable |
| `YYYY-MM-DD-topic.md` (daily) | `2026-12-19-travel-yellowknife.md` | Chronological sort |
| `Project_Content_Version` (attachments) | `Yellowknife_Invoice-0000512.pdf` | User convention 2026-11-28; English only |

### 3.2 Internal Links (Obsidian / Markdown)
```markdown
# Good: Relative, explicit
See [[audit-methodology#3-provenance-scanning]] for citation verification.

# Good: Section anchor
See [Design Standards > Posters](design-standards.md#3-academic-posters-36x48-inch-a0-portrait)

# Avoid: Absolute paths, external URLs for internal content
# Avoid: [[Note Title]] without checking target exists
```

### 3.3 External Links (Citation Standard)
```markdown
# In-text citation (Tier 3)
[Tier 3: IATA MCT Tables, 2025-10-25]

# Reference section entry
- **IATA Minimum Connecting Times** — `https://www.iata.org/en/publications/mct/` (accessed 2025-10-25) — Tier 3: Official industry standard
```

### 3.4 Link Rot Prevention
- **Monthly**: `linkchecker` or `lychee` scan on repo
- **On cite**: Archive via `web.archive.org` / `archive.today` for Tier 3 sources
- **In CI**: Fail build on broken internal links; warn on external

---

## 4. Effectiveness Indicators (Measurable)

**Source**: First-hand (Tier 1) + *Forte* "Second Brain" metrics (Tier 3)

| Indicator | Target | Measurement |
|-----------|--------|-------------|
| **Retrieval time** | < 3 minutes | Stopwatch: "Find X" → open relevant note |
| **Weekly reuse rate** | ≥ 1 note/session | `git log --since="1 week" --oneline -- "*.md" | grep -c "web-research\|general-reusable"` |
| **No repeated groping** | 0 | "I know I wrote this somewhere" → found in <3 min |
| **Cross-reference density** | ≥ 2 links/note | `grep -c "\[.*\](" *.md / wc -l *.md` |
| **Source currency** | ≤ 6 months for Tier 3 | `grep -r "2024-" --include="*.md" | wc -l` vs total citations |

### 4.1 Retrieval Time Test (Monthly)
```bash
# Pick 5 random topics from README index
# For each: start timer → search → open → stop
# Record in maintenance log
```

---

## 5. Growth Protocol (Adding New Knowledge)

**Source**: First-hand (Tier 1) + *Matuschak* "Evergreen Notes" workflow

### 5.1 From Session to Permanent Note
```
1. SESSION END → Extract insights (10 min)
   • What did I learn?
   • What sources did I use? (Tier + URL + date)
   • What did I decide NOT to adopt? Why?

2. DRAFT → Write in staging area (not repo yet)
   • Use template (see §6)
   • One concept per file
   • Cross-reference existing notes

3. REVIEW → Next session start (fresh eyes)
   • Duplicate check (grep key terms)
   • Classification check (use-based dir?)
   • Source completeness (all tiers cited?)

4. COMMIT → Atomic commit per concept
   • Message: "Add [topic]: [one-line summary]"
   • Push + remote SHA verify
```

### 5.2 Template for New Entries
```markdown
# [Topic Title] — Consolidated Web Research

**Scope**: [One sentence: what problem this solves, what use cases]
**Source**: [Primary sources with Tier + access date]

---

## 1. [Primary Finding Category]
**Source**: [Tier N: Source, YYYY-MM-DD]
**Credibility**: [Tier N — why]

| Key Point | Detail | Implication |
|-----------|--------|-------------|
| ... | ... | ... |

### Not Adopted
| Approach | Reason | Source |
|----------|--------|--------|
| ... | ... | ... |

---

## Cross-Reference Index
- `related-file.md#section` → [Why relevant]

---

## Open Questions / Unresolved
1. ...

---

*Last updated: YYYY-MM-DD. Sources re-verified on access dates above.*
```

---

## 6. Template Files (Reference)

### 6.1 `note.md` (Universal Skeleton)
```markdown
# [Title] — Consolidated Web Research

**Scope**: 
**Source**: 

---

## 1. [Category]
**Source**: [Tier N: Source, YYYY-MM-DD]
**Credibility**: [Tier N — justification]

| Key Point | Detail | Implication |
|-----------|--------|-------------|
|  |  |  |

### Not Adopted
| Approach | Reason | Source |
|----------|--------|--------|
|  |  |  |

---

## Cross-Reference Index
- 

---

## Open Questions / Unresolved
1. 

---

*Last updated: YYYY-MM-DD.*
```

### 6.2 `daily-log.md` (WorkBuddy Workspace Memory)
```markdown
# YYYY-MM-DD — Work Log

## Completed
- [Task] — [Outcome] — [Files changed]

## Insights Captured
- [Insight] → [Target file in web-research/general-reusable]

## Blockers / Open
- [Issue] — [Next step]

## Maintenance
- [Link check / duplicate merge / source refresh done?]
```

---

## 7. Tooling for Maintenance

**Source**: First-hand (Tier 1) — scripts in `tooling-conventions.md`

### 7.1 Link Checker (CI)
```yaml
# .github/workflows/links.yml
name: Link Check
on: [push, schedule: cron: '0 6 1 * *']  # Monthly
jobs:
  linkcheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: lycheeverse/lychee-action@v1
        with:
          args: '--verbose --exclude-mail --remap "https://github.com/hansenlin05/agent-shared-knowledge/blob/main/ -> https://raw.githubusercontent.com/hansenlin05/agent-shared-knowledge/main/"'
```

### 7.2 Duplicate Detector (Monthly)
```bash
#!/usr/bin/env bash
# scripts/find_duplicates.sh
# Finds similar headings across markdown files
grep -r "^## " --include="*.md" | sort | uniq -c | sort -rn | head -20
```

### 7.3 Source Currency Report (Monthly)
```bash
#!/usr/bin/env bash
# scripts/source_currency.sh
echo "=== Sources older than 6 months ==="
grep -r "2024-" --include="*.md" | grep -E "\(accessed 2024-" | while read line; do
  date=$(echo "$line" | grep -oE "2024-[0-9]{2}-[0-9]{2}")
  # Compare with today...
done
```

---

## 8. Cross-Reference Index

- `audit-methodology.md` → Provenance scanning applies to KB sources too
- `tooling-conventions.md` → Dev container for consistent editing; CLI scripts
- `design-standards.md` → Template vs reference style for KB templates
- `communication-skills.md` → Six Pillars + Orwell for KB writing quality

---

## 9. Open Questions / Unresolved

1. **Multi-repo vs monorepo for KB** — Currently split (public/private); consider unified with access control
2. **Graph visualization** — Obsidian graph view vs custom D3; no exportable standard
3. **LLM-assisted maintenance** — Can an LLM reliably find duplicates/orphans/outdated sources? (Tier 1: tested, high false positive)
4. **Collaborative editing** — Current: single-user git; future: multi-author with PR review?

---

*Last updated: 2026-12-01. Sources re-verified on access dates above.*