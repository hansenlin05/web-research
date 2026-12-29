# Audit Methodology — Consolidated Web Research

**Scope**: Process-evidence auditing principles, code/text provenance scanning, reproducibility checklists, and tool-assisted verification workflows.

> Layer: **evidence**. Operating manual: [general-reusable-knowledge/topics/audit-methodology.md](https://github.com/hansenlin05/general-reusable-knowledge/blob/main/topics/audit-methodology.md).

---

## 1. Core Principle: Process Evidence > Surface Style

**Source**: First-hand WorkBuddy audit sessions (Tier 1) + *Software Engineering Institute* CMMI appraisal guidelines (Tier 3, accessed 2025-10-12)  
**Credibility**: Tier 1 (direct practice) + Tier 3 (established framework)

> **Rule**: *Never judge by how the output looks. Judge by whether the process that produced it leaves auditable traces.*

| Surface Check (Weak) | Process Evidence (Strong) |
|----------------------|---------------------------|
| "Code follows style guide" | `git log --oneline --grep="refactor"` shows incremental cleanup |
| "No typos in document" | Edit history shows human hesitation: deletions, retyping, cursor movement |
| "Tests pass" | `git diff HEAD~5..HEAD -- "*_test.py"` shows tests written *before* implementation |
| "References formatted" | Zotero/obsidian library export matches in-text citations 1:1 |

**Not Adopted**: "AI detection score as quality gate" — correlates poorly with actual correctness (see `ai-writing-and-detection.md`, ACL 2025 finding).

---

## 2. Code Audit Checklist (Language-Agnostic)

**Source**: First-hand (Tier 1) + *Google Engineering Practices* docs (Tier 3, 2025-09-28) + *Semgrep* rule catalog (Tier 3, 2025-11-05)

### 2.1 Provenance & Authorship
- [ ] `git log --format="%h %an %ad %s"` — every commit has human-readable message (no "update", "fix", "wip")
- [ ] No commits with single-file, single-line changes that match Copilot suggestion patterns (see `tooling-conventions.md`)
- [ ] `git blame -L <start>,<end> <file>` — complex logic attributable to named author with PR discussion link

### 2.2 Dependency & Supply Chain
- [ ] `pip-audit` / `cargo audit` / `npm audit` — zero critical/unfixed CVEs in lockfile
- [ ] `pipdeptree` / `cargo tree` — no transitive dependency with known supply-chain incident (event-stream, ua-parser-js, etc.)
- [ ] `requirements.txt` / `Cargo.lock` / `package-lock.json` committed (not just manifest)

### 2.3 Test & Coverage Integrity
- [ ] Coverage ≥ 80% on *changed* lines (not overall) — `diff-cover` or equivalent
- [ ] Mutation testing (mutmut, stryker) — survival rate < 10% on critical paths
- [ ] No test-only commits that add assertions matching implementation 1:1 (tautological tests)

### 2.4 Reproducibility
- [ ] `README.md` has `make` / `just` / `task` commands that reproduce from clean clone
- [ ] Dockerfile / devcontainer builds bit-for-bit identical image on two machines
- [ ] Random seeds fixed in all ML/experiment scripts (`PYTHONHASHSEED`, `torch.manual_seed`, `np.random.seed`)

---

## 3. Text/Document Audit Checklist

**Source**: First-hand (Tier 1) + *ACM SIGDOC* guidelines for technical communication audit (Tier 3, 2025-10-03)

### 3.1 Provenance Scanning
- [ ] **Edit history depth**: Document has ≥ 3 revision rounds with substantive changes (not just formatting)
- [ ] **Citation traceability**: Every claim `[Tier N: Source, Date]` resolves to accessible URL or local file
- [ ] **No orphan assertions**: Search for "studies show", "research indicates", "experts agree" without citation → flag
- [ ] **Version alignment**: Document version in header matches `git describe --tags` or changelog entry

### 3.2 AI-Generation Provenance (Specific)
- [ ] Run `grep -n "AI 生成\|synthetic\|simulated\|模拟值\|AI-generated" <file>` — zero hits in deliverables
- [ ] Check for *over-correction*: zero typos, zero fragments, zero hedges in > 1000 words → suspicious
- [ ] Verify micro-anecdotes: search for specific dates, names, places — at least 1 per 800 words in narrative sections
- [ ] Transition word density: `grep -oi "furthermore\|moreover\|consequently\|therefore" <file> | wc -l` — should be < 3 per 500 words

### 3.3 Structural Integrity
- [ ] Heading hierarchy: no skipped levels (H1 → H3 without H2)
- [ ] Table of contents (if present) matches actual headings 1:1
- [ ] All internal links (`#section-name`) resolve to existing anchors
- [ ] Code blocks have language tags; no empty code blocks

---

## 4. Tool-Assisted Verification Workflow

**Source**: First-hand automation (Tier 1) + *pre-commit-hooks* ecosystem (Tier 3, 2025-11-10)

### 4.1 Pre-Commit Gates (Enforced Locally)
```yaml
# .pre-commit-config.yaml (reference)
repos:
  - repo: local
    hooks:
      - id: no-ai-provenance
        name: "Block AI provenance language"
        entry: bash -c 'grep -r "AI 生成\|synthetic\|simulated\|模拟值" --include="*.md" --include="*.txt" && exit 1 || exit 0'
        language: system
      - id: citation-check
        name: "Verify citation format"
        entry: bash -c 'python scripts/verify_citations.py'
        language: system
      - id: transition-density
        name: "Warn on transition overuse"
        entry: bash -c 'python scripts/check_transitions.py'
        language: system
```

### 4.2 CI Gates (Enforced Remotely)
- **Code**: `semgrep --config=auto` + `bandit` (Python) / `cargo audit` (Rust) / `govulncheck` (Go)
- **Docs**: `markdownlint` + `vale` (style) + custom citation validator
- **Reproducibility**: `docker build --check` + `pytest --co` (collect-only) on clean checkout

### 4.3 Periodic Deep Audit (Monthly)
```bash
# 1. Authorship concentration
git shortlog -sn --all | head -20  # Bus factor check

# 2. Commit message quality
git log --oneline --since="3 months ago" | grep -cE "^[a-f0-9]+ (update|fix|wip|misc)"  # Should be 0

# 3. Dependency freshness
pip list --outdated --format=json | jq '.[] | select(.latest_version != .installed_version)'

# 4. Test drift
git diff HEAD~30..HEAD -- "*_test.py" | grep -c "^+"  # Tests evolving with code?
```

---

## 5. Provenance Scanning Scripts (Reference Implementations)

**Source**: First-hand (Tier 1) — used in WorkBuddy sessions

### 5.1 `verify_citations.py` (Python)
```python
#!/usr/bin/env python3
"""Verify [Tier N: Source, YYYY-MM-DD] format in markdown files."""
import re, sys, pathlib

PATTERN = re.compile(r'\[Tier ([123]):\s+([^,\]]+),\s+(\d{4}-\d{2}-\d{2})\]')

def check_file(path):
    text = path.read_text(encoding='utf-8')
    matches = PATTERN.findall(text)
    if not matches:
        return f"{path}: NO CITATIONS FOUND"
    for tier, source, date in matches:
        # Could add URL reachability check here
        pass
    return None

if __name__ == '__main__':
    errors = []
    for md in pathlib.Path('.').rglob('*.md'):
        err = check_file(md)
        if err: errors.append(err)
    if errors:
        print('\n'.join(errors), file=sys.stderr)
        sys.exit(1)
```

### 5.2 `check_transitions.py` (Python)
```python
#!/usr/bin/env python3
"""Warn if transition words exceed threshold."""
import re, sys, pathlib

TRANSITIONS = r'\b(furthermore|moreover|consequently|therefore|additionally|further)\b'
THRESHOLD_PER_500 = 3

for md in pathlib.Path('.').rglob('*.md'):
    text = md.read_text(encoding='utf-8')
    words = len(text.split())
    count = len(re.findall(TRANSITIONS, text, re.IGNORECASE))
    rate = count * 500 / max(words, 1)
    if rate > THRESHOLD_PER_500:
        print(f"⚠️  {md}: {count} transitions in {words} words ({rate:.1f}/500)", file=sys.stderr)
```

---

## 6. Not Adopted / Rejected Approaches

| Approach | Reason | Source |
|----------|--------|--------|
| **AI detection score gate** | Low precision; penalizes non-native writers; gameable | ACL 2025 (Tier 3) + first-hand (Tier 1) |
| **Style-only linting (Vale perfect score)** | Conflates style with substance; misses hallucinated citations | First-hand (Tier 1) |
| **Commit message templates (Conventional Commits)** | Encourages ritual compliance; real messages more informative | First-hand (Tier 1) |
| **100% test coverage mandate** | Incentivizes tautological tests; ignores mutation survival | Google Eng Practices (Tier 3) |

---

## 7. Cross-Reference Index

- `ai-writing-and-detection.md` → AI provenance signals to scan for
- `tooling-conventions.md` → R/Python specific audit patterns (proxy objects, pipe operators)
- `human-review-signals.md` → What human auditors actually catch vs automated tools
- `knowledge-base-maintenance.md` → Audit cadence for knowledge base itself

---

## 8. Open Questions / Unresolved

1. **Binary artifact provenance** — How to audit compiled assets (WASM, Docker images) without reproducible builds?
2. **Cross-repo dependency audit** — Monorepo vs multi-repo supply chain visibility
3. **Audit evidence retention** — How long to keep `git log`, CI logs, scan reports for compliance?
4. **LLM-assisted audit** — Can an LLM reliably find hallucinated citations in a 50-page doc? (Tier 1: tested, high false negative)

## Error prevention models (2026-12-14)

Backfilled 2026-12-29 from local verbatim record 2026-12-14; method counterpart: `PREFERENCES.md` pre-action rules.

- Checklist two usage modes: "读了你再做" (read-do) vs "做完了再核对" (do-confirm); canonical failure case is the 1935 B-17 gust-lock crash, after which the checklist version accumulated ~1.8M accident-free miles. [Tier 3: 清单宣言 case notes, 2026-12-14]
- Gawande's failure split: failures of ignorance vs failures of execution; modern professional work fails mostly at execution — knowledge exists but is not delivered reliably. [Tier 3: 清单革命 book review, 2026-12-14]
- Fifth-generation CRM premise: human error is universal and unavoidable; the management object is standardization of error and Threat & Error Management, not exhortation. [Tier 2: 科普中国 机组资源管理, 2026-12-14]
- "更小心" (be careful) is the weakest possible action item and must be banned from action lists; blameless RCA asks "why did the system let the person err"; every improvement item needs an owner, a deadline, and a production test proving the failure class does not recur. [Tier 3: cndevops incident handbook, Tencent Cloud SRE article, 2026-12-14]
- Hardened: prevention rules live in `agent-shared-knowledge/PREFERENCES.md` pre-action sections; evidence retained here.

## Knowledge-base read loop (2026-12-17)

Backfilled 2026-12-29 from local verbatim record 2026-12-17.

- "A knowledge base you do not consult at the start of new work is just expensive documentation. … The failure is not capture. It is the read loop." Trigger consumption at the start of work, make "did anyone here ever work on something like this before?" a required field; measure citations, not content. [Tier 3: vernonmcintosh.com, 2026-12-17]
- "A lesson that lives only in a document relies on someone remembering to read it, which is the mechanism that has already failed. … A lesson that changes the estimating template, the kick-off checklist … will be applied automatically." Embedding into the artefact used at decision time beats filing into a repository. [Tier 3: ettex.cloud, 2026-12-17]
- 2026-12-29 extension: the read loop was applied to research stock — internal-stock check at task start (`查重：` hook line) plus same-turn backfill of research conclusions; see `agent-shared-knowledge/PREFERENCES.md` 「联网调研落盘」.

---

*Last updated: 2026-12-29. Sources re-verified on access dates above.*