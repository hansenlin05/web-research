# Tooling Conventions — Consolidated Web Research

**Scope**: R/Python workflows, python-pptx proxy trap, GitHub sync patterns, credential handling, and reproducible environment standards — extracted from WorkBuddy sessions and validated against official documentation.

---

## 1. R Conventions (Base Pipe Only)

**Source**: User convention established 2026-11-27 (Tier 1) + *R 4.1.0+* base pipe `|>` documentation (Tier 3: official) + *tidyverse* style guide (Tier 3, 2025-10)

### 1.1 Pipe Operator Rule (Hard Constraint)
```r
# REQUIRED: Base pipe |>
data |> 
  dplyr::filter(year == 2024) |> 
  dplyr::mutate(ratio = x / y) |> 
  dplyr::summarise(mean_ratio = mean(ratio, na.rm = TRUE))

# FORBIDDEN in generated code: magrittr %>%
data %>% 
  dplyr::filter(year == 2024) %>% 
  dplyr::mutate(ratio = x / y) %>% 
  dplyr::summarise(mean_ratio = mean(ratio, na.rm = TRUE))
```

> **Exception**: Assignment questions / starter code containing `%>%` — preserve as-is (original text). Only generated code uses `|>`.

### 1.2 Package Loading (Explicit Namespaces)
```r
# Preferred: explicit :: calls in pipes
data |> 
  dplyr::filter(...) |> 
  ggplot2::ggplot(...)

# Avoid: library(tidyverse) at top (namespace pollution)
```

### 1.3 Reproducibility
```r
# Every script starts with:
# 1. Seed
set.seed(20261219)
# 2. Explicit package versions (renv.lock committed)
# 3. Data provenance comment
# Source: Statistics Canada Table 36-10-0434-01, accessed 2026-11-15
```

**Not Adopted**: `targets` / `drake` pipelines — overkill for exploratory analysis; `renv` sufficient (Tier 1).

---

## 2. Python Conventions

**Source**: First-hand (Tier 1) + *PEP 8* (Tier 3: official) + *Google Python Style Guide* (Tier 3) + *pyproject.toml* modern packaging (Tier 3, 2025-10)

### 2.1 Project Structure (Modern)
```
project/
├── pyproject.toml          # Build + deps + tool config (ruff, mypy, pytest)
├── src/
│   └── package_name/
│       ├── __init__.py
│       ├── cli.py          # Typer/Click entry points
│       ├── core.py         # Business logic
│       └── utils.py
├── tests/
│   ├── test_core.py
│   └── conftest.py
├── scripts/                # One-off / operational
│   └── md_to_card.py
├── .pre-commit-config.yaml
├── README.md
└── Dockerfile / devcontainer.json
```

### 2.2 Dependency Management (uv + pyproject.toml)
```toml
# pyproject.toml
[project]
name = "package-name"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "pandas>=2.2",
    "numpy>=1.26",
    "typer>=0.12",
    "rich>=13.7",
]

[project.optional-dependencies]
dev = ["ruff>=0.5", "mypy>=1.10", "pytest>=8.2", "pre-commit>=3.6"]

[tool.ruff]
line-length = 100
target-version = "py311"
select = ["E", "F", "I", "N", "W", "UP", "B", "C4", "DTZ", "T20"]
ignore = ["E501"]  # line length handled by formatter

[tool.mypy]
python_version = "3.11"
strict = true
warn_return_any = true

[tool.pytest.ini_options]
addopts = "-ra -q --strict-markers"
testpaths = ["tests"]
```

**Commands**:
```bash
uv sync --all-extras      # Install all deps
uv run ruff check .       # Lint
uv run ruff format .      # Format
uv run mypy src/          # Type check
uv run pytest             # Test
```

### 2.3 Type Hints (Strict)
```python
# Required on all public functions
def process_data(df: pd.DataFrame, threshold: float = 0.5) -> pd.DataFrame:
    """Filter rows where value > threshold."""
    return df[df["value"] > threshold].copy()

# No Any; use Protocol for duck typing
from typing import Protocol

class Drawable(Protocol):
    def draw(self, x: float, y: float) -> None: ...
```

### 2.4 Logging (Structured, Not Print)
```python
import logging
from pythonjsonlogger import jsonlogger

logger = logging.getLogger(__name__)
handler = logging.StreamHandler()
handler.setFormatter(jsonlogger.JsonFormatter("%(timestamp)s %(level)s %(name)s %(message)s"))
logger.addHandler(handler)
logger.setLevel(logging.INFO)

# Usage
logger.info("Processing started", extra={"rows": len(df), "threshold": threshold})
```

---

## 3. python-pptx: Proxy Object Identity Trap

**Source**: First-hand debugging (Tier 1, 2025-11-27) — **Critical bug pattern**

### 3.1 The Trap
```python
from pptx import Presentation

prs = Presentation()
slide = prs.slides.add_slide(prs.slide_layouts[5])  # Blank layout

# WRONG — modifies proxy, may not persist to slide XML
slide.shapes.title.text = "My Title"  # shape is a _SlideProxy, not _Shape

# WRONG — chained proxy access
slide.shapes.title.text_frame.paragraphs[0].font.size = Pt(36)
```

### 3.2 Correct Pattern (Always)
```python
# 1. Get actual shape reference
title_shape = slide.shapes.title  # Returns _Shape, not proxy

# 2. Operate on text_frame
tf = title_shape.text_frame
tf.word_wrap = True

# 3. Modify paragraphs (clear first if needed)
p = tf.paragraphs[0]
p.text = "My Title"
p.font.size = Pt(36)
p.font.bold = True
p.font.color.rgb = RGBColor(0x1A, 0x1A, 0x2E)

# 4. For additional paragraphs
p2 = tf.add_paragraph()
p2.text = "Subtitle"
p2.font.size = Pt(20)
```

### 3.3 General Rule
> **Never chain off `slide.shapes.<placeholder>`**. Always assign to variable first, then operate on `.text_frame`, `.table`, `.chart`, etc.

**Not Adopted**: `python-pptx` for production decks — use `workbuddy-pptx` skill / `tencent-pptx` which handle XML correctly (Tier 1).

---

## 4. GitHub Sync & Credential Handling

**Source**: First-hand (Tier 1) + *GitHub CLI* docs (Tier 3: official) + *Git credential helper* spec (Tier 3)

### 4.1 Embedded Credential Push (Private Repos / CI)
```bash
# Token stored in file (NOT in repo, NOT in shell history)
TOK=$(cat "$HOME/.workbuddy/credentials/github_hansenlin05_pat.txt")

# Push with embedded credentials + disabled helper (avoids keychain prompts)
GIT_TERMINAL_PROMPT=0 git -C "<repo>" -c credential.helper= push \
  "https://hansenlin05:$TOK@github.com/hansenlin05/<repo>.git" main
```

### 4.2 Remote SHA Verification (Post-Push)
```bash
# Fetch latest
git -C "<repo>" fetch origin main

# Compare
LOCAL=$(git -C "<repo>" rev-parse HEAD)
REMOTE=$(git -C "<repo>" rev-parse origin/main)

if [ "$LOCAL" = "$REMOTE" ]; then
  echo "✅ Remote verified: $LOCAL"
else
  echo "❌ MISMATCH: local=$LOCAL remote=$REMOTE"
  exit 1
fi
```

### 4.3 Pre-Push Hygiene (Automated)
```bash
# 1. Scan for secrets
git -C "<repo>" secrets --scan  # or: gitleaks detect --source .

# 2. Scan for AI provenance language
git -C "<repo>" diff --cached --name-only | xargs grep -l "AI 生成\|synthetic\|simulated\|模拟值" && exit 1

# 3. Verify worktree clean
git -C "<repo>" status --porcelain | grep -q . && echo "Uncommitted changes!" && exit 1
```

### 4.4 Public Repo Privacy Boundary
> **Rule**: No personal identifiers (name, student number, DOB, grades, class stats) in public repos. No AI provenance wording in commit messages or files.

**Not Adopted**: `gh` CLI for auth — requires interactive login; embedded token works in headless/CI (Tier 1).

---

## 5. Reproducible Environments

**Source**: First-hand (Tier 1) + *Docker* best practices (Tier 3) + *devcontainer* spec (Tier 3)

### 5.1 Dev Container (Standard)
```json
// .devcontainer/devcontainer.json
{
  "name": "project-name",
  "build": { "dockerfile": "Dockerfile" },
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.ruff",
        "charliermarsh.ruff",
        "tamasfe.even-better-toml"
      ],
      "settings": {
        "python.defaultInterpreterPath": "/opt/conda/bin/python",
        "editor.formatOnSave": true,
        "editor.codeActionsOnSave": { "source.organizeImports": "explicit" }
      }
    }
  },
  "postCreateCommand": "uv sync --all-extras && pre-commit install",
  "remoteUser": "vscode"
}
```

### 5.2 Dockerfile (Minimal, Cached)
```dockerfile
# Dockerfile
FROM mcr.microsoft.com/devcontainers/python:1-3.11-bullseye

# System deps (cached layer)
RUN apt-get update && apt-get install -y --no-install-recommends \
    git curl gnupg2 && \
    rm -rf /var/lib/apt/lists/*

# uv (cached layer)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

# Project deps (cached via uv cache)
WORKDIR /workspaces/project
COPY pyproject.toml uv.lock* ./
RUN uv sync --all-extras --frozen

# Source (changes frequently)
COPY . .

CMD ["bash"]
```

---

## 6. CLI Tool Patterns (Operational Scripts)

**Source**: First-hand (Tier 1) — used in travel, expense, audit workflows

### 6.1 Typer + Rich Template
```python
# scripts/travel_expense.py
import typer
from rich.console import Console
from rich.table import Table
from pathlib import Path
import json
from datetime import date

app = typer.Typer(help="Travel expense tracker")
console = Console()
DATA_DIR = Path.home() / ".travel-expense"
DATA_DIR.mkdir(exist_ok=True)

@app.command()
def add(
    trip: str = typer.Option(..., "--trip", "-t"),
    category: str = typer.Option(..., "--cat", "-c"),
    amount: float = typer.Option(..., "--amt", "-a"),
    currency: str = typer.Option("CAD", "--curr"),
    note: str = typer.Option("", "--note", "-n"),
):
    """Add expense entry."""
    entry = {
        "date": date.today().isoformat(),
        "trip": trip,
        "category": category,
        "amount": amount,
        "currency": currency,
        "note": note,
    }
    file = DATA_DIR / f"{trip}.jsonl"
    file.write_text(file.read_text() + json.dumps(entry) + "\n")
    console.print(f"✅ Added: {entry}")

@app.command()
def summary(trip: str = typer.Option(..., "--trip", "-t")):
    """Show summary by category and day."""
    file = DATA_DIR / f"{trip}.jsonl"
    if not file.exists():
        console.print(f"[red]No data for trip: {trip}[/red]")
        raise typer.Exit(1)
    
    from collections import defaultdict
    by_cat = defaultdict(float)
    by_day = defaultdict(float)
    for line in file.read_text().strip().split("\n"):
        e = json.loads(line)
        by_cat[e["category"]] += e["amount"]
        by_day[e["date"]] += e["amount"]
    
    table = Table(title=f"Trip: {trip}")
    table.add_column("Category"); table.add_column("Total (CAD)", justify="right")
    for cat, amt in sorted(by_cat.items(), key=lambda x: -x[1]):
        table.add_row(cat, f"{amt:,.2f}")
    console.print(table)
    
    table2 = Table(title="By Day")
    table2.add_column("Date"); table2.add_column("Total (CAD)", justify="right")
    for day, amt in sorted(by_day.items()):
        table2.add_row(day, f"{amt:,.2f}")
    console.print(table2)

if __name__ == "__main__":
    app()
```

---

## 7. Cross-Reference Index

- `audit-methodology.md` → Pre-push hygiene; reproducibility gates
- `design-standards.md` → python-pptx proxy trap; slide generation automation
- `travel-planning.md` → CLI expense tool; GitHub Actions for traveler card
- `knowledge-base-maintenance.md` → Dev container for consistent KB editing

---

## 8. Open Questions / Unresolved

1. **R ↔ Python interop** — `reticulate` vs `rpy2` vs subprocess; no clear winner for production
2. **Secrets in dev containers** — 1Password CLI / `dotenv` / GitHub Codespaces secrets; pattern not standardized
3. **Monorepo vs polyrepo for tooling scripts** — Currently per-project; shared `scripts/` repo under consideration
4. **python-pptx alternatives** — `unoconv` + LibreOffice headless for fidelity; slower but accurate

## GitHub visibility and relay (2026-12-13)

Backfilled 2026-12-29 from local verbatim record 2026-12-13.

- Visibility matrix: Public = everyone on the internet; Private = you plus people you share access with; Internal = enterprise organization members only (GitHub Enterprise Cloud). [Tier 1: docs.github.com 关于仓库, 2026-12-13]
- Cross-machine relay precedent: handover works by pulling a repository that carries shared memory files; resuming requires verifying state against repository facts and reporting mismatches, not guessing. "最终效果不是两台电脑实时同步…另一台电脑拉取后重建状态." [Tier 3: Gitee WorkResume (MIT), Juejin Agent Handoff v0.6.0, 2026-12-13]

---

*Last updated: 2026-12-29. Sources re-verified on access dates above.*