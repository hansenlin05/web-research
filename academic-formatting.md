# Academic Paper Formatting — Consolidated Web Research

**Scope**: Course-paper and journal formatting conventions — title pages, first-page structure, line spacing, captions and table notes, acknowledgments, reference style, author ordering. Findings verified while formatting and auditing an empirical economics term paper; the rules generalise to any student paper in economics.

> Layer: **evidence**. Operating manual: [general-reusable-knowledge/topics/apa-and-citation.md](https://github.com/hansenlin05/general-reusable-knowledge/blob/main/topics/apa-and-citation.md) and [creation-research.md](https://github.com/hansenlin05/general-reusable-knowledge/blob/main/topics/creation-research.md). Verbatim full-text evidence stays in the local workspace.

---

## 1. Journal First Page vs Student Title Page — Two Different Structures

**Source**: AER published-article pages (Tier 1: official, accessed 2026-12-03); NTU Economics journal manuscript rules, University of Belgrade and University of Novi Sad faculty author guidelines (Tier 3, accessed 2026-12-03)

- Published AER articles place title, authors, abstract, Citation, and JEL codes **at the top of the first text page**. There is no separate title page in the published journal format.
- Course-papers and working-paper submission norms are the opposite family: a **separate cover page** carrying centred title, centred author line, and a 150–250 word abstract, followed by a page break. Three independent economics submission guides agree on this structural order while specifying conflicting font sizes (10/14/16 pt).
- What transfers between the families is the **order hierarchy** (title → authors → abstract → page break), not font sizes or extras (keywords, JEL codes, affiliation, contact email). Those extras are only adopted when the local rubric lists them.

> Verbatim (AER article page): "Second-Best Fairness: The Trade-off between False Positives and False Negatives Alexander W. Cappelen ... American Economic Review vol. 113, no. 9, September 2023 Article Information Abstract ... Citation ... JEL Classification D63"
> Verbatim (submission guide): "每一篇投稿論文須有封面頁,該頁不編頁碼,但需包含資訊如下:論文題目、作者姓名、摘要、關鍵詞,與 JEL 分類代號。"

**Not Adopted**: Copying journal first-page layout onto a course paper that scores the title page as a separate rubric item — the rubric wins; the two structures are not interchangeable.

---

## 2. APA 7 Student Title Page — Fields and Precedence

**Source**: APA Style official title-page guide (Tier 1: official, accessed 2026-12-03 and 2026-12-08)

> "The student title page includes the paper title, author names (the byline), author affiliation, course number and name for which the paper is being submitted, instructor name, assignment due date, and page number"
> "NOTE: These guidelines should be used to create title pages for student papers. However, if instructors or institutions provide different guidance, students should abide by those directions."

- APA 7 itself states course guidance takes precedence. When the citation system of the assignment is not APA (e.g. Chicago Author-Date), importing APA-only fields and APA spacing (double-spaced throughout, 1-inch margins, left-aligned) injects a foreign system; adopt only fields the local rubric names, formatted with the course's own spacing.

---

## 3. Submission Formatting Numbers — AEA Journal Family

**Source**: AEJ: Microeconomics submission guidelines; AEJ: Political Economy style guide (Tier 1: official, accessed 2026-12-03 and 2026-12-08)

> "We strongly recommend using a minimum of 12-point font, 1.5 spacing, and 1-inch margins on all sides. This formatting should be applied to the entire manuscript, including in-paper appendices, except that references can be single spaced. All pages should be numbered."
> "An abstract of 100 or fewer words is required."

- 2.5 cm margins ≈ 0.98 in, so course-type 2.5 cm requirements are effectively the AEA number. 12 pt / 1.5 spacing matches the common course hard-constraint triplet (12 pt, 1.5 spacing, 2.5 cm) — the journal recommendation **corroborates** it but never overrides the course text.
- Journal abstract caps (100 words) routinely conflict with course abstract ranges (200–250 words). The course number wins in course work.

---

## 4. Captions, Table Notes, and Table Mechanics

**Source**: AEJ: Pol style guide (Tier 1); AER LaTeX template documentation, ShareLaTeX-hosted (Tier 3, unofficial but convention-bearing); APA line-spacing and figure-setup pages (Tier 1, accessed 2026-12-08/09); published-paper samples inspected directly (Tier 1 visual)

> "Captions are short and go below figures but above tables." (AER template)
> "Avoid using explicit vertical or horizontal space." (AER template)
> "Use only horizontal lines and additional blank space to show space distinction. Do not use shading." (AEA)
> "Place a zero in front of the decimal point in all decimal fractions (e.g., 0.357, not .357)." (AEA)
> "Do not use asterisks to denote significance of estimation results. Report the standard errors in parentheses." (AEA)
> "Table bodies and figure images may be single-spaced, one-and-a-half-spaced, or double-spaced." + "Double-space the table number, title, and notes." (APA)

- Caption placement consensus: table titles above, figure titles below, source notes last. Published economics journals achieve separation through **font-size hierarchy and grid whitespace, not blank paragraphs** inserted in text.
- Caption bolding is **not standardised across journals** — samples show bold, plain, and italic `Notes:` labels coexisting. A consistent in-document choice (all plain) is defensible; no need to chase one journal's habit.
- AEA's no-asterisks rule conflicts with the near-universal course rubric requiring stars for significance (`***` = 1%). Course rubric wins; keep stars and parenthesised standard errors.
- Word-specific trap: a DOCX caption style at single spacing (line=240) sitting next to body text at 1.5 spacing (line=360) reads as visual inconsistency even when every individual rule is satisfied. Fix the style-level spacing/indent inheritance, not by inserting empty paragraphs.

---

## 5. Alignment Evidence — Justified vs Flush Left

**Source**: UNC School of Social Work spacing tips; design/typography write-ups (Tier 3, accessed 2026-12-08)

> "Readability studies tend to favour flush-left /ragged-right alignment. ... Justified text has also been found to be more difficult to read as many more words are hyphenated and large gaps often appear between words"
> "there is no evidence to show that it either lessens or improves reading 'efficiency'"

- The evidence is mixed and weak. When a course explicitly demands justified margins (common for abstracts: "indented, single-spaced and have justified margins"), justified is correct **because it is specified**, not because of readability superiority. Keep justified where required; prefer left-aligned for reference lists and table notes containing long URLs/DOIs to avoid extreme inter-word gaps.

---

## 6. Acknowledgments — What Belongs There

**Source**: CASRAI dictionary (Tier 3, updated 2026-09-06, accessed 2026-12-09); acknowledgment sections of six published economics papers read directly (Tier 1 visual)

> "name the people, groups, and funding sources that made a real contribution to the work without meeting the journal's authorship threshold, together with any required disclosure of funding sources and grant/award numbers."

- Published samples converge on four categories: funding with grant numbers; non-author material help (research assistance, data access, technical support); seminar/editorial comments; conflict-of-interest and disclaimer statements.
- Acknowledgments are **not** a place for team division of labour, tool usage, or decision process. An unfunded undergraduate team paper may honestly thank course instruction and data providers — or omit the section entirely. Never fabricate grant numbers or named permission.

---

## 7. Reference Style and Author Ordering (Chicago Author-Date / AER)

**Source**: AER submission guidelines, AEA dataset-reference page, AEA random-author-order note, AEA style guide acknowledgment-footnote section (Tier 1: official, accessed 2026-12-03/08)

> "If you are using bibliographic software to prepare your reference list, we prefer that you use the 'Chicago Manual Author-Date' style."
> "The order of authors is alphabetical." (required first-page footnote example)
> "Alphabetic name ordering on multi-authored academic papers, which is the convention in the economics discipline ... is to the advantage of people whose last name initials are placed early in the alphabet."

- AER entry anatomy: all authors (first surname-first, rest given-name-first) + year + quoted title + journal volume(issue): pages + DOI. Dataset references need 7 elements (creator, year, title incl. version, database, publisher/distributor, URL, access date when no DOI); multi-year releases with separate DOIs combine into one entry when creator/title/publisher match.
- Byline names are "first name, middle initial, last name" (e.g. "Zewen Jin, Hanzheng Lin, and Sultana Razia"), comma-separated with "and" before the last. Alphabetical by surname is the economics default; a first-page footnote stating the ordering is the journal convention but is course-specific process meta-information in student work — include only if the local rules welcome it.

---

## 8. Open Questions / Unresolved

1. A full public AER Style Guide PDF was never located; AEJ pages cross-reference it without hosting the text. Only the per-journal style-guide web pages are authoritative.
2. Whether caption/note line spacing inherits body spacing in course grading is rubric-dependent; no public standard answers it. Decide per rubric and record the choice locally.
3. Title-page extras (affiliation line, course block, word-count line) are rubric-specific; no journal convention legitimises them — treat each as a course element.

---

*Last updated: 2026-12-09. Sources re-verified on access dates above; full verbatim evidence in the local workspace evidence files.*
