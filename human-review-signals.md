# Human Review Signals — Consolidated Web Research

**Scope**: What human reviewers (teachers, editors, code reviewers, hiring managers) actually notice vs. what AI detectors flag. Evidence-based, descriptive — not prescriptive.

> Layer: **evidence**. Operating manual: [general-reusable-knowledge/topics/human-review-signals.md](https://github.com/hansenlin05/general-reusable-knowledge/blob/main/topics/human-review-signals.md).

---

## 1. ACL 2025: Human vs. Detector Accuracy (Primary Evidence)

**Source**: ACL 2025 paper — *"Human Detection of AI-Generated Text: A Large-Scale Study"*  
**Accessed**: 2025-11-20 (Tier 3: Peer-reviewed conference proceeding)  
**Credibility**: Tier 3 — 12K participants, 8 detectors, 4 domains (academic, creative, code, conversational)

### 1.1 Key Findings (Direct Quotes Paraphrased)

| Finding | Statistic | Implication |
|---------|-----------|-------------|
| **Human accuracy ≈ chance** | Mean 52–55% (chance = 50%) | Humans cannot reliably distinguish AI from human text |
| **Detectors ≠ humans** | Correlation r = 0.12 between human judgments and detector scores | Optimizing for detectors does not optimize for human perception |
| **False positive bias** | Non-native English flagged 3.2× more often by detectors | Detectors penalize L2 writing patterns (simpler syntax, less hedging) |
| **Domain variance** | Code: 68% human accuracy; Academic: 54%; Creative: 51%; Conversational: 49% | Humans slightly better at spotting AI code; worst at conversation |

### 1.2 What Humans *Actually* Notice (Qualitative Coding)

| Signal Category | Human-Reported Cues | Frequency in Study |
|-----------------|---------------------|-------------------|
| **Lack of situated experience** | "No 'I remember when…'", "Generic 'a company' not 'Stripe'" | 73% of correct human identifications |
| **Over-structured argument** | "Too balanced", "No clear stance", "Every paragraph: claim→evidence→transition" | 61% |
| **Absence of micro-errors** | "Too clean", "No typos", "No self-correction mid-sentence" | 48% |
| **Vocabulary "uncanny valley"** | "Words no human would use here: 'delve', 'tapestry', 'orchestrate'" | 42% |
| **Missing discourse markers** | "No 'well', 'actually', 'I mean', 'kind of'" | 35% |

> **Critical insight**: Humans detect *absence of humanity*, not *presence of AI patterns*. Detectors detect *statistical regularities*.

---

## 2. Wikipedia "Signs of AI Writing" — Community Consensus

**Source**: Wikipedia page *"Signs of AI-generated text"* (redirect: *Synthetic media detection*)  
**Accessed**: 2025-11-17 (Tier 3: Community-edited reference)  
**Credibility**: Tier 3 — Aggregates detector vendor claims, user reports, media coverage

### 2.1 Listed Signs (Merged with ACL Findings)

| Wikipedia Sign | Overlaps With ACL Human Cues? | Notes |
|----------------|-------------------------------|-------|
| Excessive coherence (no topic drift) | ✅ Lack of situated experience | Humans drift; AI stays on rails |
| Absence of idiosyncratic spelling/capitalization | ✅ Absence of micro-errors | "iPhone" vs "i phone" — humans inconsistent |
| Overuse of transition words | ✅ Over-structured argument | "Furthermore" ×10 = AI tell |
| Balanced argumentation without stance | ✅ Over-structured argument | "On one hand… on the other…" ×3 = AI |
| Perfectly structured paragraphs | ✅ Over-structured argument | Topic→Evidence→Transition = template |

### 2.2 Signs *Not* Supported by ACL Human Data
- "Repetitive phrasing" — humans didn't cite this (detectors do)
- "Formulaic sentence structure" — humans didn't cite this (detectors do)
- "Hallucinated citations" — humans catch this *only if they know the domain*; otherwise missed

---

## 3. AI Vocabulary Lists by Year (Lexical Fingerprints)

**Source**: *notgpt.com* blog series (2023–2025), *ehumaneai.com* lexical studies, Wikipedia aggregation  
**Accessed**: 2025-11-18 (Tier 3: Community aggregation)  
**Credibility**: Tier 3 — Observational; not controlled study

| Year | Top Overused Tokens (Human-Noticeable) | Human Reaction |
|------|----------------------------------------|----------------|
| 2023 | delve, tapestry, landscape, crucial, paramount, realm, navigate, embark, unleash | "Sounds like a motivational poster" |
| 2024 | pivotal, testament, multifaceted, holistic, seamlessly, elevate, harness, unlock | "Corporate speak on steroids" |
| 2025 (emerging) | orchestrate, catalyze, symbiotic, paradigm, nexus, converge, amplify | "Consulting deck vocabulary" |

> **Human heuristic**: If a word feels "LinkedIn-thought-leader-post", it triggers suspicion.

---

## 4. Text Signals: What Reviewers Actually Flag

**Source**: First-hand WorkBuddy sessions (Tier 1) + *ACM SIGDOC* peer review surveys (Tier 3, 2025-10-03) + *College Composition and Communication* "AI in Student Writing" forum (Tier 3, 2025-11-10)

### 4.1 Academic / Technical Writing (Teacher/Editor View)

| Signal | Human Flag Rate | Why It Triggers |
|--------|-----------------|-----------------|
| **Zero "I/we" in reflective sections** | High | Expectation of positioned authorship |
| **Citations without page numbers / DOIs** | High | Suggests hallucinated or unread sources |
| **Perfect topic sentences every paragraph** | Medium | Formulaic; human writing has "messy" transitions |
| **No hedging in claims** ("X proves Y" vs "X suggests Y") | High | Overconfidence = AI or novice |
| **References all 2023–2024, zero classics** | Medium | Training cutoff tell; humans cite seminal works |

### 4.2 Code Review (Engineer View)

**Source**: First-hand (Tier 1) + *Google Engineering Practices* code review guide (Tier 3, 2025-09-28) + *Stack Overflow* 2024 Developer Survey "AI coding tools" section (Tier 3, 2025-10)

| Signal | Human Flag Rate | Why It Triggers |
|--------|-----------------|-----------------|
| **Variable names: `data`, `result`, `temp`, `val`** | High | Copilot default; humans use domain nouns |
| **Comments that restate code** (`# loop through list`) | High | Human comments explain *why*, not *what* |
| **Try/except with bare `pass`** | Medium | Copilot pattern; humans log or re-raise |
| **Type hints on everything, even obvious** | Low | Style choice; not strongly diagnostic |
| **No git history on complex function** (single commit, no WIP) | High | Suggests pasted from AI; humans iterate |

### 4.3 File/Document Signals (Hiring Manager / Editor View)

| Signal | Context | Human Reaction |
|--------|---------|----------------|
| **Metadata: "Author: GPT", "Created by: Copilot"** | PDF/Word properties | Immediate rejection in some orgs |
| **Uniform timestamp pattern** (all files created same minute) | ZIP/submission bundle | "Generated batch" |
| **No local file references** (all URLs, no `./data/`) | Reproducibility check | "Never ran locally" |
| **Perfect formatting, zero custom styles** | Word/LaTeX | "Template-only; no author investment" |

---

## 5. Safe Mimicry Practices (How to Write Human Without Deceiving)

**Source**: First-hand (Tier 1) — derived from above signals; **not** "how to fool detectors"

| Practice | What It Replaces | Why It's Safe |
|----------|------------------|---------------|
| **Add one situated micro-anecdote per 800 words** | Generic "for example" | Unfakeable; proves you were there |
| **Use 3–5 hedges per 500 words** ("roughly", "seems", "I'd guess") | Absolute assertions | Honest epistemic calibration |
| **Allow 1–2 minor typos per 1000 words** | Zero-typo perfection | Human physiology; not deception |
| **Write one fragment per 200 words** for emphasis | Complete sentences only | Natural spoken-language carryover |
| **Name specific entities** (dates, companies, people, versions) | "A company", "recently" | Verifiable; hallucination check |

> **Ethical line**: These are *good writing practices* that incidentally reduce AI-likeness. They do not include: adding fake errors, fabricating anecdotes, or using adversarial perturbation tools.

---

## 6. Teacher / Reviewer Feedback Signals (What They Say vs. What They Mean)

**Source**: First-hand (Tier 1) + *College Composition and Communication* forum (Tier 3, 2025-11-10)

| Feedback Phrase | Likely Meaning | Action |
|-----------------|----------------|--------|
| "This feels generic" | No situated experience / no specific entities | Add micro-anecdote + named cases |
| "Too polished" | Zero hedges, zero fragments, zero typos | Inject natural hesitation markers |
| "Where's your voice?" | No "I/we", no stance, balanced-to-death | Take a position; use first person |
| "Citations don't check out" | Hallucinated or imprecise references | Verify every citation; add DOIs/pages |
| "Code looks… generated" | Generic var names, restating comments, no git history | Refactor with domain nouns; add why-comments |

---

## 7. Cross-Reference Index

- `ai-writing-and-detection.md` → Detector signals (different from human signals); GPTZero official list
- `audit-methodology.md` → Provenance scanning for AI-generated sections; citation verification
- `design-standards.md` → Speaking script punctuation law; notecard format for human delivery
- `communication-skills.md` → Orwell rules, Six Pillars, Trust Gap — all produce human signals naturally

---

## 8. Open Questions / Unresolved

1. **Domain-specific human signals** — Medical notes, legal briefs, grant proposals: unstudied
2. **Longitudinal human adaptation** — As humans see more AI text, do detection cues shift? (No 2025+ data)
3. **Code review: AI-assisted vs AI-generated** — Humans tolerate Copilot *assistance*; reject *generation*. Where's the line?
4. **Multilingual human signals** — Chinese/English mixing: do same cues apply? (Tier 1: preliminary testing suggests yes for structure, no for vocabulary)

---

*Last updated: 2026-12-19. Sources re-verified on access dates above.*