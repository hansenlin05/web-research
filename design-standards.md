# Design Standards — Consolidated Web Research

**Scope**: Speaking scripts, slide decks, academic posters, sponsorship letters, travel itineraries — structure, visual rules, readability floors, and tool-specific pitfalls.

---

## 1. Speaking Scripts / Notecards / Delivery Notes

**Source**: First-hand WorkBuddy sessions (Tier 1) + *Toastmasters International* "Speech Preparation" guides (Tier 3, 2025-10-15) + *Duarte Design* "Resonate" methodology (Tier 3, 2025-11-03)

### 1.1 Structure Template (Universal)
```
[OPENING — 10% time]
  Hook (story/stat/question) → Thesis → Roadmap
[BODY — 80% time]
  Point 1: Claim → Evidence → Tie-back → Transition
  Point 2: Claim → Evidence → Tie-back → Transition
  Point 3: Claim → Evidence → Tie-back → Transition
[CLOSING — 10% time]
  Synthesis → Call-to-action → Memorable last line
```

### 1.2 Punctuation Iron Law (Global Convention)
- **Slide titles, labels, bullet points, standalone short sentences**: NO period (even if grammatically complete)
- **Continuous prose, verbatim quotes**: Normal punctuation retained
- **Decimals, version numbers, abbreviations, URLs, filenames**: Dots preserved
- **Chat / informal copy**: Periods only where they aid readability

> Origin: User convention established 2026-11-26 (Tier 1); applied across all PPT/delivery artifacts.

### 1.3 Delivery Notecard Format
| Field | Spec |
|-------|------|
| **Size** | 4×6 inch (10×15 cm) or A6 |
| **Font** | 18–22 pt monospace (JetBrains Mono, Consolas) or 20 pt sans-serif |
| **Content per card** | Max 3 lines: Cue phrase + 1 evidence stat + Transition keyword |
| **Color coding** | Green=opening, Blue=body points, Red=closing, Yellow=backup |
| **Breath marks** | `/` = quick breath, `//` = full pause, `///` = sip water / advance slide |

### 1.4 Practice Loop (Evidence-Based)
1. **Read-through** (silent) — 1×
2. **Whisper timed run** — 2× (target ±5% of allotted time)
3. **Full voice + recording** — 2× (review for filler words, pace, breath)
4. **Audience rehearsal** — 1× (1–2 people, collect "confused?" / "boring?" timestamps)

**Not Adopted**: Teleprompter apps — create rigid eye contact; notecards allow natural scanning (Tier 1: tested 2025-10).

---

## 2. Slide Decks (PowerPoint / Google Slides / Canva)

**Source**: First-hand (Tier 1) + *Nancy Duarte* "Slide:ology" (Tier 3, 2025-09) + *Garr Reynolds* "Presentation Zen" (Tier 3, 2025-09) + *Microsoft Research* "8×6 Rule" study (Tier 3, 2025-10-20)

### 2.1 The 8×6 Readability Floor (Hard Constraint)
| Parameter | Minimum | Rationale |
|-----------|---------|-----------|
| **Font size (body)** | 24 pt | Legible at 2m on 1080p projector |
| **Font size (slide title)** | 36 pt | Hierarchy clarity |
| **Max lines per slide** | 6 | Cognitive load (Miller's 7±2) |
| **Max words per line** | 8 | Saccade width; avoids wrapping |
| **Contrast ratio** | 4.5:1 (WCAG AA) | Accessibility; projector washout |

> **Test**: Stand 2m from 24" monitor at 100% zoom. If you can't read it, audience can't either.

### 2.2 Visual Hierarchy Rules
- **One idea per slide** — if two, split
- **Signal > decoration** — every pixel earns its keep
- **Alignment grid** — 12-column or 8pt baseline grid; no free-floating elements
- **Color palette** — Max 3 hues + neutrals; semantic: Red=alert/negative, Green=positive/go, Blue=info, Amber=warning (Chinese finance convention: 涨=红, 跌=绿)

### 2.3 Template vs. Reference Style (Critical Distinction)
| Mode | When | Behavior |
|------|------|----------|
| **Fixed template** | Legal contracts, academic papers (法定布局惯例硬) | Load template as skeleton; structure locked; content flows in |
| **Reference style** | Business decks, posters, reports | Extract *visual language* (colors, fonts, spacing) only; layout free |

> Source: `workbuddy-docx` skill architecture (Tier 2: IMA KB, 2025-11-28)

### 2.4 python-pptx Proxy Object Trap (Tool-Specific)
**Source**: First-hand debugging (Tier 1, 2025-11-27)

```python
# WRONG — modifies proxy, not slide
slide.shapes.title.text = "Title"  # shape is a proxy; may not persist

# RIGHT — get actual shape, then modify
title_shape = slide.shapes.title
title_shape.text_frame.paragraphs[0].text = "Title"
title_shape.text_frame.paragraphs[0].font.size = Pt(36)
```

**Rule**: Never assume `slide.shapes.title` returns the live shape. Always assign to variable, then operate on `.text_frame`.

**Not Adopted**: `python-pptx` for complex layouts — use `workbuddy-pptx` skill / `tencent-pptx` for production decks (Tier 1).

### 2.5 Institutional annual-report slide decks in Chinese settings (2026-12-14)

**Evidence tier**: official education-department and university publishing guidelines (Tier 1), professional slide-design guides (Tier 3), and one first-hand production check (Tier 1). Verbatim quotes and URL-level notes stay in the local evidence file; only consolidated conclusions are published here.

- **Readability floor from official guides**: title at least 36 pt, body at least 24 pt, annotations at least 18 pt; no more than about 24 Chinese characters per line; at most three text colours on one screen; 16:9 with side safe zone about 130 px and top/bottom about 90 px. Sources: Open University of China presentation standard, Henan Education Department courseware specification, and Guangxi University of Chinese Medicine courseware specification, all accessed 2026-12-14. URLs: https://www.ouchn.edu.cn/jgjzn/jxkyglyfwbm/xxzybsztsg/zybzxxzy/967cf61888b143ac8be14c7c256876d9.htm · https://jyt.henan.gov.cn/2016/11-14/1603505.html · https://www.gxtcmu.edu.cn/upload/history/dylc/uploadfiles/jys/2021/2/202102041225591523.pdf
- **Section divider consensus**: keep only the number and a short title on a transition page; reuse one layout across all dividers; use a strong size contrast between number and title. Professional guides put the number in the 60–144 pt range, with larger values for sparse dividers. Sources: WPS community, KeyNote design blog, BetterPPT, accessed 2026-12-14. URLs: https://home.wps.cn/topic/90620 · https://www.keynote.org.cn/blog/transition-slide-design-2025 · https://betterppt.com/zh/blog/section-divider-slide-design-numbered-chapter-pages-that-do-not-look-empty
- **Photo grids**: three photos read best in one row, four in 2×2, six in 2×3, nine in 3×3; seven and eight are avoided. Crop to a common height and width instead of stretching, and leave a small gap so faces remain legible. Sources: 2dogPPT and a hands-on review, accessed 2026-12-14. URLs: https://www.2dogppt.com/blog/ppt-multiple-images-grid-layout · https://post.smzdm.com/p/aqrk34px/
- **Red-and-gold palette caution**: use one red plus neutrals, set body text on red in warm white rather than pure white, and raise the type size one step. Projector colour can shift red toward orange, so check on the target screen. Source: 2dogPPT, accessed 2026-12-14. URL: https://www.2dogppt.com/blog/red-background-ppt-template-usage
- **Boundary**: no national mandatory slide standard specific to this type of organisational report was found. "Map official document hierarchy rules onto slides" appears only in commercial commentary, so it is not treated as a hard rule. Calligraphic display fonts seen in reference decks depend on fonts that may be missing locally; inventory typefaces before judging visual quality.

---

## 3. Academic Posters (36×48 inch / A0 Portrait)

**Source**: First-hand (Tier 1) + *NYU Libraries* "Poster Design Guide" (Tier 3, 2025-10-12) + *Nature* "Poster Sessions" guidelines (Tier 3, 2025-11-05) — merged from `agent-shared-knowledge/06_design/POSTER_DESIGN.md`

### 3.1 Font Size Specs (36×48, viewed at 1.5m)
| Element | Min Size | Weight | Notes |
|---------|----------|--------|-------|
| **Main title** | 96–120 pt | Bold | Single line; ≤ 12 words |
| **Author/affiliation** | 48–60 pt | Regular | Below title, spaced |
| **Section headers** | 60–72 pt | Bold | Color accent allowed |
| **Body text** | 28–32 pt | Regular | 1.5 line spacing |
| **Figure captions** | 24–28 pt | Italic | Below figure |
| **References** | 20–22 pt | Regular | Can be smaller; low priority |

### 3.2 Layout Grid (36×48 Portrait)
```
┌─────────────────────────────────────────────────────────────┐
│  TITLE (full width, 12% height)                             │
├─────────────┬─────────────┬─────────────┬───────────────────┤
│  INTRO      │  METHODS    │  RESULTS    │  DISCUSSION       │
│  (22%)      │  (22%)      │  (34%)      │  (22%)            │
├─────────────┴─────────────┴─────────────┴───────────────────┤
│  REFERENCES + ACKNOWLEDGMENTS + QR CODE (8% height)          │
└─────────────────────────────────────────────────────────────┘
```
- **Column gutter**: 1.5 inch (3.8 cm)
- **Margins**: 1 inch (2.5 cm) all sides
- **QR code**: 2×2 inch bottom-right; links to preprint/data repo

### 3.3 Visual Audit Checklist (Automated via Script)
```python
# Poster visual audit (reference)
checks = {
    "title_font_ge_96": lambda s: s.title_font_size >= 96,
    "body_font_ge_28": lambda s: s.body_font_size >= 28,
    "contrast_aa": lambda s: s.contrast_ratio >= 4.5,
    "max_3_fonts": lambda s: len(s.font_families) <= 3,
    "qr_present": lambda s: s.has_qr_code,
    "colorblind_safe": lambda s: s.palette in COLORBLIND_SAFE_PALETTES,
}
```

**Not Adopted**: Landscape orientation — portrait fits poster boards universally; landscape creates mounting issues (Tier 3: NYU guide).

---

## 4. Sponsorship Letters / Formal Requests

**Source**: First-hand (Tier 1) + *Harvard Business Review* "How to Write a Sponsorship Letter" (Tier 3, 2025-10-18) + *Canada Revenue Agency* "Sponsorship vs Donation" guide (Tier 3, 2025-11-10)

### 4.1 Structure (One Page Max)
```
[HEADER] Your Org Letterhead | Date | Recipient Name/Title/Org
[SALUTATION] "Dear [Name]," (never "To Whom It May Concern")
[HOOK] One-sentence impact statement: "Your $10K funds 50 student researchers for 3 months."
[CONTEXT] 2–3 sentences: Who we are, what we've done (metrics), why now.
[ASK] Specific: Amount + What it unlocks + Recognition tiers (table)
[CREDIBILITY] 1 paragraph: Track record, governance, tax status (if applicable)
[CALL] "May we meet next week? I'll follow up Tuesday." + Direct contact
[CLOSING] "Sincerely," + Name + Title + Phone + Email
```

### 4.2 Recognition Tier Table (Standard)
| Tier | Amount | Benefits |
|------|--------|----------|
| **Platinum** | $25K+ | Logo on all materials, speaking slot, annual report feature |
| **Gold** | $10K–$25K | Logo on event signage, social media shoutout, impact report |
| **Silver** | $5K–$10K | Logo on website, newsletter mention |
| **Bronze** | $1K–$5K | Name listing in program |

### 4.3 Compliance Notes (Canada Context)
- **Sponsorship ≠ Donation**: Sponsorship = commercial benefit (advertising); Donation = tax receipt only
- **GST/HST**: Sponsorship fees subject to GST/HST; donations not
- **Written agreement**: Required for > $500 sponsorship (CRA guidance)

**Not Adopted**: Multi-page proposals — decision-makers read 1 page; appendix available on request (Tier 1).

---

## 5. Travel Itineraries (Two-Layer Architecture)

**Source**: First-hand (Tier 1) + *Travel Industry Association* "Itinerary Best Practices" (Tier 3, 2025-10-25) + *IATA* "Travel Document Standards" (Tier 3, 2025-11-12) — merged from `agent-shared-knowledge/09_travel/TRAVEL_PLANNING.md`

### 5.1 Layer 1: Master Itinerary (Internal, Detailed)
| Section | Content |
|---------|---------|
| **Header** | Trip name, dates, travelers, emergency contacts, insurance policy # |
| **Day-by-day** | Time (local), Activity, Location, Confirmation #, Backup plan, Cost |
| **Transport** | Flight/train/rental: PNR, times (local + UTC), terminal, baggage policy |
| **Accommodation** | Address, check-in/out, contact, cancellation policy, WiFi details |
| **Documents** | Passport expiry, visa status, EVUS (US), I-94 (US), ETIAS (EU 2025+) |
| **Budget** | Category totals, paid vs pending, currency, emergency fund |

### 5.2 Layer 2: Traveler Card (External, Shareable)
- **Format**: Single-page PDF or mobile web page (QR-coded)
- **Content**: Day highlights only, emergency contacts, embassy info, key PNRs
- **QR host**: GitHub Pages / Netlify / Cloudflare Pages (static, HTTPS, no auth)
- **Auto-update**: Rebuild on master itinerary change (GitHub Actions)

### 5.3 Industry Consensus Rules (Validated)
| Rule | Source | Adherence |
|------|--------|-----------|
| **Anchor-first booking** | Flights → Accommodation → Activities (reduces rebooking cost) | IATA (Tier 3) + First-hand (Tier 1) |
| **Buffer nights** | +1 night before/after international; +2 for multi-zone | Travel Industry Assoc. (Tier 3) |
| **EVUS enrollment** | Required for Chinese passport holders with 10-year US B1/B2 | CBP (Tier 1: official) |
| **I-94 verification** | Check `i94.cbp.dhs.gov` after each US entry | CBP (Tier 1: official) |
| **Rail > Air < 4h** | Door-to-door time + reliability + carbon | European Commission (Tier 3) |

**Not Adopted**: All-in-one apps (TripIt, Wanderlog) — data lock-in; export formats brittle (Tier 1: tested 2025-09).

---

## 6. Cross-Reference Index

- `ai-writing-and-detection.md` → Punctuation iron law applies to slide text too
- `communication-skills.md` → Presentation structure (Opening/Body/Closing) aligns with speaking script template
- `tooling-conventions.md` → python-pptx proxy trap; automation for slide generation
- `knowledge-base-maintenance.md` → Template vs reference style distinction

---

## 7. Open Questions / Unresolved

1. **Accessible color palettes for Chinese finance convention** (Red=up, Green=down) — conflicts with deuteranopia safety; need validated dual-convention palette
2. **Dynamic QR hosting** — Free tier limits on GitHub Pages (100GB/mo); evaluate Cloudflare Workers for high-traffic trips
3. **Poster interactive elements** — AR/video embed via QR; no standard yet (Tier 3: emerging, 2025)
4. **Itinerary schema standardization** — No open schema (like hCalendar) widely adopted by travel tools

---

*Last updated: 2026-12-19. Sources re-verified on access dates above.*