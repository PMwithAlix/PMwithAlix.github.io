# Portfolio UX Audit & Implementation Log

**Repository:** `PMwithAlix/PMwithAlix.github.io`  
**Working branch:** `feat/portfolio-ux-overhaul`  
**Pull request:** [#8 — Portfolio UX overhaul](https://github.com/PMwithAlix/PMwithAlix.github.io/pull/8) — OPEN / DRAFT  
**Base:** `main@f797f2f446e01fd4870a57ab2e9bb9f980a258e0`  
**Current implementation HEAD at this audit:** `91d353d21dae42cd511848c52869b0b989f1c73b`

## Approved scope and release constraints

- Preserve the existing dark visual identity, palette, typography and bilingual English/Persian single-page experience.
- Preserve all seven existing projects and their case-study details.
- Consolidate Product Capabilities and How I Work into Product Leadership without dropping the four capability areas or four working principles.
- Add a downloadable copy of the approved CV.
- Do not invent or activate an email address / `mailto:` destination.
- Work only on this feature branch. Do not modify `main`, merge the PR or deploy.

## Current information architecture

1. Hero
2. Selected Work — seven projects and seven inline case studies
3. Product Leadership — four capability areas and four working principles
4. Technical Explorations — Semantic Search and AskDB
5. Enterprise Product Domains
6. About / experience
7. Contact

The site remains a single page. All seven projects remain in their original order: Kavosh, MonEasy, Pahoush Bot, Bale Timework, LaborIQ, Smart Agile and LegalTech Platform.

## Implemented changes

- Added a collapsible mobile navigation with `aria-controls`, `aria-expanded`, Escape-to-close and close-on-navigation behavior.
- Refined Hero actions for selected work and CV download; retained LinkedIn and GitHub destinations.
- Kept the Professional Contact CTA visibly disabled and non-interactive until the user supplies an email address. No `mailto:` link or invented address exists.
- Consolidated Product Capabilities and How I Work into Product Leadership. The four capability areas and all four working principles remain present.
- Preserved all seven project cards and seven inline case-study details.
- Added the approved CV at `assets/documents/Ali-Hosseini-CV.pdf`; the previous verification recorded the same Git blob SHA and 1,285,210-byte size as the selected source PDF in `PMwithAlix/resume`.
- Added a branded social preview asset and Open Graph / Twitter metadata.
- Added a CSS orbital fallback behind the Three.js canvas.
- Added ticker pause behavior for hover/focus and reduced-motion handling.
- Preserved the existing color palette, typography, bilingual content and single-page structure.

## Static verification on the current branch

| Check | Result |
|---|---|
| Project cards | PASS — 7 |
| Inline case-study details | PASS — 7 |
| Project order | PASS — unchanged |
| Duplicate HTML IDs | PASS — none |
| CV references | PASS — 2 |
| Email / mailto fabrication | PASS — none |
| Mobile navigation controls | PASS — present |
| Project-count live region | PASS — present |
| Skip link | PASS — present |
| Reduced-motion rules | PASS — present |
| CSS orbital fallback | PASS — present |
| Language-switch logic | PASS — present |
| Pull-request workflow runs | None reported for the implementation HEAD |

## Acceptance items still open

1. **Real-browser visual QA is not complete.** Desktop, tablet and mobile rendering must be inspected in both English and Persian. Static CSS/source review is not a substitute for screenshots or pixel-level acceptance.
2. **Manual keyboard and assistive-technology QA is not complete.** Verify Tab / Shift+Tab order, Enter / Space activation, menu state announcements, filter operation and screen-reader output.
3. **Social preview format differs from the approved file specification.** The current branch contains `assets/images/og-portfolio.svg`, while the approved change list specified `assets/images/og-portfolio-1200x630.png`. Treat this as an outstanding spec discrepancy; do not claim the PNG deliverable is complete.
4. **IranSans redistribution rights remain unverified.** Source provenance is known, but the available source repository did not include a separate license notice. Do not merge/deploy self-hosted font assets until public redistribution rights are confirmed.

## Release state

OPEN / DRAFT. No merge or deployment performed. Do not mark the overhaul visually accepted until the browser and manual accessibility checks are completed and the social-preview format discrepancy and font-license question are resolved.
