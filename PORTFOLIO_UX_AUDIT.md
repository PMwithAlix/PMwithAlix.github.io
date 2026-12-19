# Portfolio UX Audit & Resolution Log

**Repository:** `PMwithAlix/PMwithAlix.github.io`  
**Branch:** `feat/portfolio-ux-journey-iransans`  
**PR:** #7 — OPEN / DRAFT  
**Scope:** Complete single-page bilingual portfolio review: positioning, content hierarchy, visitor journeys, project cards, Persian typography, responsive behavior, accessibility, motion, metadata and interaction states.

## Audit findings and resolutions

| Priority | Finding | Resolution |
|---|---|---|
| P0 | A malformed quote in the Google Fonts stylesheet link could cause the browser to misparse the rest of the document head and prevent the English display fonts from loading. | Corrected the closing quote and verified the resulting link markup. |
| P1 | Persian hero text used an outlined display treatment and compressed Latin-oriented line heights. | Removed outlined Persian glyphs; set IranSans-specific type scale and line-height for hero, section headings, project titles, About and Contact headings. |
| P1 | Several Persian labels inherited the Latin monospace face from their parent elements. | Added explicit Persian font rules for section indices, project labels/statuses, timeline status, ticker, project links, footer and result count. |
| P1 | Persian copy was not consistently localized in the project metadata and proof details. | Localized section labels, project category/status labels, case metrics, ticker, project links and the experience timeline status. |
| P1 | Selected products Pahoush Bot and Bale Timework were duplicated in the technical-explorations section, and their cards displayed false arrow affordances. | Removed the duplicate cards; the section now contains only Semantic Search and AskDB prototypes, with explicit prototype status and no fake link affordance. |
| P1 | The final odd-numbered project card was left as a half-width orphan. | Made the last card full-width with a centered content measure on desktop and tablet. |
| P1 | Pahoush Bot and Bale Timework reused unrelated artwork from LegalTech and Smart Agile. | Added distinct conversation-flow and time-dial artwork for those products. |
| P1 | The LaborIQ card lacked the previously requested live-product link. | Restored the live LaborIQ URL on its project card. |
| P1 | Project filters updated visually but their result count was not announced to assistive technology. | Added a polite live status to the project count and dynamic accessible labels for navigation and filters in both languages. |
| P1 | Reveal animations could leave content hidden in browsers without IntersectionObserver. | Added a visible-content fallback when IntersectionObserver is unavailable. |
| P1 | Decorative canvas, ticker, cursor effects and project artwork added noise to screen-reader navigation. | Marked decorative elements as hidden from assistive technology. |
| P1 | Reduced-motion handling shortened animations but did not fully disable every continuous animation. | Disabled animations and transitions under `prefers-reduced-motion: reduce`; the canvas animation is also skipped. |
| P2 | Hero visual depended entirely on a third-party WebGL module loading. | Added a CSS orbital fallback so the hero retains a visual anchor when WebGL or the module CDN is unavailable. |
| P2 | The document lacked canonical and social-sharing metadata and did not prioritize the local Persian font files. | Added canonical, Open Graph, Twitter summary metadata and local regular/bold font preloads. |

## Current information architecture

1. Hero and proof points
2. Selected Work — seven detailed projects, each with an inline story
3. Product Capabilities
4. Technical Explorations — Semantic Search and AskDB prototypes only
5. Enterprise Product Domains
6. How I Work
7. About / experience
8. Contact

The site remains a single page. No separate case-study pages were added. Existing project facts and status boundaries remain intact; no unverified revenue or time-savings claims were introduced.

## Typography assets

- Local IranSans FaNum Regular (400), Medium (500) and Bold (700) files are stored under `assets/fonts/`.
- Source: the user's own `PMwithAlix/smart-agile-jira` repository, `docs/گزارش عملکرد شش ماهه نخست 1405/fonts/`.
- TTF assets are preloaded where appropriate and declared with `font-display: swap`.
- The source project did not include a separate license notice beside the font files. The source provenance is known, but public redistribution rights have not been independently confirmed. The assets have not been converted/subsetted to WOFF2.

## Validation performed

- JavaScript syntax compilation: PASS.
- Seven selected-work cards and seven native `details` stories: PASS.
- Seven sequential section indices: PASS.
- Duplicate HTML IDs: none.
- Broken internal anchor targets: none.
- Malformed quoted `href`, `src`, `rel`, `id`, `class` or `aria-*` attributes detected by static scan: none.
- CSS brace balance across all style blocks: PASS.
- All seven project-art containers are marked decorative for assistive technology: PASS.
- Experiment section contains only Semantic Search and AskDB; no duplicate Pahoush Bot or Bale Timework cards: PASS.
- LaborIQ live-product link present: PASS.
- IntersectionObserver fallback and reduced-motion handling: PASS.
- PR-specific CI/workflow runs: none reported for the current HEAD.
- Rendered browser screenshot review at desktop, tablet and mobile widths: **not completed**. Responsive rules were reviewed statically; pixel-level visual acceptance is not claimed.

## Remaining acceptance items

1. Review the rendered page in a real browser at desktop, tablet and narrow mobile widths, in both Persian and English.
2. Confirm the font's public redistribution terms before merging/deploying the self-hosted TTF assets.
3. Consider WOFF2 conversion/subsetting after the licensed asset question is resolved.

**Release state:** Draft only. No merge or deployment performed.

 
## 2026-12-19 — Approved UX overhaul implementation

**Base:** `main@f797f2f446e01fd4870a57ab2e9bb9f980a258e0`  
**Working branch:** `feat/portfolio-ux-overhaul`  
**Approval:** User approved the complete scope; preserve current visual identity; preserve all seven projects; provide a downloadable CV; do not activate an email CTA until an address is confirmed.

### Implemented in this branch
- Replaced the mobile-hidden secondary navigation item with an accessible collapsible mobile navigation.
- Consolidated Product Capabilities and How I Work into one Product Leadership section; all four capability cards and all four working principles are retained.
- Updated the hero and contact areas with a downloadable CV link.
- Added a branded SVG Open Graph / Twitter share image and corresponding metadata.
- Added a CSS orbital visual fallback behind the Three.js canvas.
- Added ticker pause-on-hover/focus behavior and reduced-motion handling for pointer decoration.
- Preserved the existing color palette, typography, bilingual content, one-page architecture, project order and all seven case studies.
- No email address was invented or added.

### Validation scope
- Static checks: seven project cards and seven case-study details; section IDs and internal links; duplicate IDs; script syntax; CSS brace balance; resume and social-image paths.
- Browser screenshot review and manual assistive-technology testing must be recorded separately; static checks do not claim those tests.
- IranSans redistribution licensing remains an outstanding release check.


## 2026-12-19 — Final approved CTA and asset verification

- Added the approved three-part hero journey: View Projects, Download CV, and Professional Contact.
- The Professional Contact CTA is intentionally rendered as a visibly inactive, non-link element with an accessible disabled state. It has no `mailto:` target and will remain inactive until the user supplies/ confirms an email address; no address was fabricated.
- Verified that `assets/documents/Ali-Hosseini-CV.pdf` is byte-identical at the Git object level to the approved source `PMwithAlix/resume` → `feat/resume-product-leadership-refresh/Ali_Hosseini-PM.pdf` (matching blob SHA and size: 1,285,210 bytes).
- Static verification on the implementation branch: seven project cards; seven inline `<details>` case studies; project order preserved; Product Leadership section contains all four capability areas and all four working principles; bilingual labels retained; PDF path referenced by both hero and contact sections.
- Existing visual identity, dark palette, typography, bilingual single-page structure and all seven projects remain intact.
- Browser screenshot review at desktop/tablet/mobile and keyboard/screen-reader manual testing remain outstanding; no visual acceptance is claimed from static inspection alone.
- Release remains Draft; no merge or deployment performed.
