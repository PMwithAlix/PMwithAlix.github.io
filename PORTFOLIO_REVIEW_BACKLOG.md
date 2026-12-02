# Portfolio Review & Improvement Backlog

**Repository:** PMwithAlix/PMwithAlix.github.io  
**Base:** main @ 2ac996e9a2b1c8b4fff7f53a6289378dbd0f6276  
**Working branch:** feat/portfolio-recruiter-product-leadership  
**Audience:** HR / recruiters, hiring managers, Technical Product leaders, engineering and data leaders  
**Mission:** Make the portfolio credible, quickly scannable and evidence-led without inventing outcomes, metrics, responsibilities or technical depth.

## Definition of done

A visitor should understand within 30–60 seconds:
1. What role and product problems Ali is strongest at.
2. What scale and complexity of systems he has worked on.
3. Which parts represent personal product contribution versus product/system capability.
4. What evidence supports the claims, and how to contact him.

No fabricated KPIs, team sizes, budgets, customer counts, ownership claims, or shipped-status claims. Unknowns remain explicit and are not converted into marketing claims.

## Ordered checklist

### P0 — Content accuracy and positioning
- [x] Remove Customs Assessment System from featured work; set the count to 10 and renumber remaining cards.
- [x] Define a concise, differentiated positioning statement for Technical Product Management across Data, AI and enterprise platforms.
- [x] Make the first screen answer role, domain strengths, experience context and next action without relying on decorative animation.
- [ ] Distinguish professional/production work, independent initiatives, experiments and work in development.
- [ ] Audit every statement for unsupported metrics, ambiguous ownership, inflated status or claims that cannot be defended in an interview.

### P1 — Recruiter and hiring-manager information architecture
- [x] Add a concise professional snapshot: role, domains, experience timeline and MBA context.
- [x] Add a scannable capability map grouped by Product Leadership, Data & AI, Technical Fluency and Delivery/Analytics.
- [x] Make career history and scope easier to scan; clarify Dapa Group / Kavosh context and date range.
- [x] Avoid a dead resume/CV CTA; the repository contains no maintained resume file or verified download destination.
- [x] Improve contact hierarchy and remove duplicate LinkedIn actions.

### P2 — Project portfolio as evidence
- [ ] Keep the six core projects first and preserve their relative order.
- [ ] Keep exactly 10 featured projects after removing Customs Assessment System.
- [x] Give every project clearer, more accurate context labels and product-specific technology tags; do not imply unverified role ownership.
- [x] Rewrite project descriptions to communicate system context and product approach more precisely; keep unverified outcomes out.
- [ ] Add case-study detail only where evidence exists; do not imply quantified outcomes without a source.
- [x] Refine EPL artwork into a restrained single-window/trade-facilitation visual using a custom identity treatment, not a copied official mark.
- [x] Refine Customs Logistics artwork to show freight trucks, a customs-control canopy, inspection lane and barrier.
- [x] Ensure Smart Seal tags represent IoT, RFID readers at checkpoints, asset tracking and traceability.

### P3 — Visual hierarchy and interaction
- [ ] Rebalance hero text/art so the role and value proposition dominate the first viewport.
- [ ] Make project cards more scannable; normalize card density, metadata and visual proportions.
- [ ] Review section order and reduce oversized whitespace where it delays useful information.
- [x] Improve mobile navigation visibility, responsive experience/capability grids and first-screen density.
- [ ] Respect reduced-motion preferences and provide useful fallbacks for WebGL/CDN failure.
- [x] Add skip navigation, visible keyboard focus, semantic filter pressed states and a fallback for reveal animation.

### P4 — Trust, discoverability and technical quality
- [x] Review page title, description, canonical/social metadata and language semantics.
- [x] Remove the insecure IP:port LaborIQ demo link; keep the official EPL and MonEasy destinations. LinkedIn/GitHub/EPL endpoints are not fully verifiable through the available page fetcher.
- [x] Keep content visible without JavaScript and retain the existing WebGL fallback.
- [x] Run static structure checks: 10 cards, stable first-six order, unique IDs, resolved internal anchors, balanced SVG/CSS, sequential section labels and JavaScript syntax.
- [ ] Browser-based viewport and screenshot review (not completed: no browser runner or local GitHub clone was available; source-level responsive rules were inspected).
- [x] Confirmed this is a single-file static site with no package.json/build/test scripts; ran source-level checks instead.
- [ ] Final rendered visual review from recruiter and technical product perspectives (pending browser screenshot validation).

## Pull request\n\n- Draft PR: https://github.com/PMwithAlix/PMwithAlix.github.io/pull/4\n- Branch: `feat/portfolio-recruiter-product-leadership`\n- Merge/deploy: intentionally not performed; browser visual QA remains pending.\n\n## Execution log

| Step | Scope | Status | Evidence |
|---|---|---|---|
| 0 | Baseline source audit | Complete | main commit 2ac996e; index.html inspected |
| 1 | Remove excluded project and correct portfolio count | Complete | Commit cdec44439d1f2307a6c9279df64c3b06e24dc5b4; 11 → 10 cards |
| 2 | Positioning, professional snapshot and capability map | Complete | Commit 9ef6c9a58bd20d2af1f92ab71811e95025e27c85 |\n| 3 | Project context, descriptions, tags and bespoke customs artwork | Complete | Commits d42aa24c01cf0bf06067a2e38f8bb06f998b17a3 and 04970d1ceaae8952a311e60ddf4d01859b9fcf98 |\n| 4 | Experience timeline, contact hierarchy, metadata and accessibility basics | Complete | Commits db11aca31d4e9a7ccb6ee046a08209d9570d3fbb and ab745db74af54f661d4b6cc8a57f9c2924111acd |\n| 5 | Source-level QA and trust cleanup | Complete | Commit 77113ae372a50472328ff5a4f3a7a1e076257fca; final static checks passed on blob cfce8bb86e1c3b386f3b10c7d3f260dcb9d3d8f7 |\n| 6 | Reviewable draft PR | Complete | PR #4 opened; visual browser QA is explicitly pending |

## Guardrails
- Preserve the existing visual identity unless a change materially improves clarity or credibility.
- Do not change the first six projects' relative order.
- Do not add invented customer names, financial figures, impact metrics, team sizes or product claims.
- Do not merge or deploy as part of this mission; prepare a reviewable branch and pull request.
