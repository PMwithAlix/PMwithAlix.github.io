# Portfolio UX Review — Visitor Journeys & Persian Typography

**Repository:** `PMwithAlix/PMwithAlix.github.io`  
**Base:** `main`  
**Branch:** `feat/portfolio-ux-journey-iransans`  
**Scope:** Single-page bilingual portfolio; recruiter, hiring-manager, product/technology-leader and collaborator journeys.

## Review objective

A visitor should be able to answer, without hunting:
1. Who is Ali and what kind of product problems does he lead?
2. Which projects prove that experience?
3. What did he personally own, decide and deliver?
4. What is live, in use, internal, experimental or still in development?
5. What is the next useful action for this visitor?

## Findings and changes

| Priority | Finding | Change |
|---|---|---|
| P0 | The page asked visitors to read broad capability claims before seeing concrete work. | Moved Selected Work directly after the hero/proof area; capabilities now follow project evidence. |
| P0 | Visitor types had no explicit route through the page. | Added three in-page paths: Hiring teams → project evidence; Product & tech leaders → working approach; Collaborators → contact. |
| P0 | A public revenue-multiple claim was present without an approved, verifiable source. | Removed the 24× revenue claim in both languages. |
| P1 | The section numbering duplicated 04 and did not reflect the final page sequence. | Renumbered the seven sections sequentially. |
| P1 | Exploratory cards linked directly to source repositories despite the portfolio's no-repository-links constraint. | Removed those repository links while preserving project names and technical descriptions. |
| P1 | Keyboard users had no skip link or visible focus treatment, and the page lacked a main landmark. | Added a skip link, `main` landmark and visible focus states. |
| P1 | Project filters communicated selection visually but not through pressed-state semantics. | Added and dynamically updates `aria-pressed`. |
| P1 | Reveal animation could hide content when JavaScript did not initialize. | Added a no-JavaScript visible-content fallback. |
| P1 | Navigation disappeared into the page during long scrolls. | Made the header sticky with a translucent background and adjusted anchor offsets. |
| P2 | Persian typography still depended on Vazirmatn. | Replaced the Persian font stack with IRANSans / IRANSansX first, with Tahoma fallback; applied it to body copy, headings, controls and cards. |

## Visitor journeys

### 1. Recruiter / hiring manager
Hero positioning → Selected Work → open a project story → review role, decisions, scope and evidence → About / experience → Contact.

### 2. Product / engineering / data leader
Hero positioning → How I Work → relevant project story (Kavosh, Smart Agile, LaborIQ or enterprise systems) → inspect architecture/product decisions → Contact.

### 3. Potential collaborator
Hero positioning → collaborator path → Contact → LinkedIn / GitHub profile.

The page remains a single-page experience. Project stories expand inline; no separate case-study pages are introduced.

## Typography delivery

- Added three self-hosted IranSans FaNum font weights to `assets/fonts/`: Regular (400), Medium (500), and Bold (700).
- Source files were copied from the user's own `PMwithAlix/smart-agile-jira` repository, under `docs/گزارش عملکرد شش ماهه نخست 1405/fonts/`.
- Added local `@font-face` rules with `font-display: swap`; Persian UI typography now resolves to these local assets before the Tahoma fallback.
- The files are TTF rather than WOFF2. This is a working local-font integration; a later optimization may subset/convert them to WOFF2 if a trusted conversion workflow is available.
- The source repository did not include a separate font license file next to these assets. Their provenance is the user's own project, but the original font redistribution terms have not been independently established. Keep the files within the user's own portfolio repository and verify the source project's font license before public distribution.

## Content and trust guardrails retained

- No unverified LaborIQ IP:port demo link.
- No repository links in exploratory project cards.
- No quantified revenue result without approved evidence.
- Planned LegalTech and future Smart Agile capabilities remain clearly distinguished from current use.
- LaborIQ's data-source boundary remains JobVision only.
- Existing project scope and user-provided usage figures were not expanded.

## Validation

- Static source checks: section order and numbering, project-card count, internal anchor targets, duplicate IDs, filter state attributes, no repository links in the exploration cards, removed 24× statement, and script structure.
- Browser screenshot review at desktop/tablet/mobile: **not completed** in this pass. Responsive CSS was inspected, but visual acceptance must not be claimed without rendered browser evidence.
- IranSans universal rendering: **pending licensed WOFF2 asset and license metadata**.
