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
- [ ] Make career history and scope easier to scan; clarify Dapa Group / Kavosh context and date range.
- [ ] Add a clear resume/CV destination only if a real, maintained file/link exists; otherwise do not show a dead CTA.
- [ ] Improve contact hierarchy and remove duplicate LinkedIn actions.

### P2 — Project portfolio as evidence
- [ ] Keep the six core projects first and preserve their relative order.
- [ ] Keep exactly 10 featured projects after removing Customs Assessment System.
- [ ] Give every project consistent, accurate metadata: domain, lifecycle/status, role/contribution only where known, and technology/product tags.
- [ ] Rewrite descriptions to communicate problem, users/context, product/system approach and verified scope—not generic product summaries.
- [ ] Add case-study detail only where evidence exists; do not imply quantified outcomes without a source.
- [ ] Refine EPL artwork to a recognizable, restrained single-window/trade-facilitation visual without misusing official marks.
- [ ] Refine Customs Logistics artwork to clearly show trucks/trailers passing through a customs checkpoint/inspection gate.
- [ ] Ensure Smart Seal tags accurately represent RFID, IoT, tracking and traceability capabilities.

### P3 — Visual hierarchy and interaction
- [ ] Rebalance hero text/art so the role and value proposition dominate the first viewport.
- [ ] Make project cards more scannable; normalize card density, metadata and visual proportions.
- [ ] Review section order and reduce oversized whitespace where it delays useful information.
- [ ] Improve responsive behavior for mobile and tablet, including navigation, filters and card metadata.
- [ ] Respect reduced-motion preferences and provide useful fallbacks for WebGL/CDN failure.
- [ ] Ensure keyboard focus, semantic headings, button states, link labels and contrast are accessible.

### P4 — Trust, discoverability and technical quality
- [ ] Review page title, description, canonical/social metadata and language semantics.
- [ ] Verify all external links and remove duplicate or dead destinations.
- [ ] Check that the page remains useful with JavaScript/WebGL unavailable.
- [ ] Validate HTML structure, CSS breakpoints, JavaScript behavior and console/network errors.
- [ ] Test at desktop, tablet and mobile viewport sizes; inspect actual rendered screenshots.
- [ ] Run available automated checks; document any checks that cannot be run.
- [ ] Final content and visual review from both recruiter and technical product perspectives.

## Execution log

| Step | Scope | Status | Evidence |
|---|---|---|---|
| 0 | Baseline source audit | Complete | main commit 2ac996e; index.html inspected |
| 1 | Remove excluded project and correct portfolio count | Complete | Commit cdec44439d1f2307a6c9279df64c3b06e24dc5b4; 11 → 10 cards |
| 2 | Positioning, professional snapshot and capability map | Complete | Commit 9ef6c9a58bd20d2af1f92ab71811e95025e27c85 |

## Guardrails
- Preserve the existing visual identity unless a change materially improves clarity or credibility.
- Do not change the first six projects' relative order.
- Do not add invented customer names, financial figures, impact metrics, team sizes or product claims.
- Do not merge or deploy as part of this mission; prepare a reviewable branch and pull request.
