---
goal: Complete and safely launch the Flo & Glo IV Wellness Lounge website
version: 1.0
date_created: 2026-12-09
last_updated: 2026-12-09
owner: Flo & Glo project team
status: In progress
tags: [feature, website, accessibility, seo, deployment]
---

# Introduction

![Status: Planned](https://img.shields.io/badge/status-Planned-blue)

This plan takes the existing Astro landing page for Flo & Glo IV Wellness Lounge from its initial implementation through verified content, a complete set of customer-facing pages, quality checks, and a reviewed development deployment. The primary source reference is [flongloiv.com](https://flongloiv.com/). Business information, clinical statements, and launch decisions must be confirmed by the business owner before publication.

The current implementation is a single page in `src/pages/index.astro`. It already includes the logo, service and membership prices, contact information, a booking link, responsive CSS, a canonical URL, a sitemap integration, and a default `noindex, nofollow` rule. These are starting points, not proof that the content is current or approved.

**Pre-implementation baseline (checked 2026-12-09)**

- `npm run check` passed with 0 errors, 0 warnings, and 0 hints.
- `npm run build` passed and generated one static route at `/`, plus sitemap output.
- These results establish the starting state only. Repeat the checks after implementation; they do not close any content-approval or release gate.

**Post-redesign validation (checked 2026-12-09)**

- `npm run check` passed with 0 errors, 0 warnings, and 0 hints.
- `npm run build` passed and generated the single-page site and sitemap.
- A generated-HTML audit passed for in-page anchor targets, mobile disclosure navigation, canonical URL, default noindex metadata, booking URL, and contact email.
- Manual visual review at mobile and desktop widths remains outstanding.

## 1. Requirements & Constraints

- **REQ-001**: Use `https://flongloiv.com/` and owner-provided materials as the source references for business identity and published business information.
- **REQ-002**: Verify the service menu, prices, membership terms, address, hours, phone number, email address, booking destination, location availability, and brand colors with the owner before launch.
- **REQ-003**: Do not invent service details, eligibility rules, clinical benefits, outcomes, or medical advice. Obtain qualified business/clinical review for medical statements and use approved wording only.
- **REQ-004**: Keep booking links pointed at the confirmed booking destination. Keep phone and email links consistent with owner-confirmed contact information.
- **REQ-005**: Provide responsive layouts and keyboard-accessible navigation, controls, and content. Preserve visible focus indicators and meaningful alternative text.
- **REQ-006**: Use page titles, descriptions, canonical URLs, and sitemap entries that match the final public routes.
- **REQ-007**: Keep non-production builds out of search indexes. Enable indexing only in an explicitly approved production build.
- **CON-001**: Preserve the existing Astro application and Cloudflare Workers static-assets deployment model unless implementation reveals a documented blocker.
- **CON-002**: Use the existing package scripts: `npm run check`, `npm run build`, `npm run preview`, and `npm run deploy:dev`.
- **CON-003**: Cloudflare authentication and an owner-approved production release are external prerequisites; do not treat a successful local build or development deployment as production approval.
- **GUD-001**: Keep content and page rendering in Astro unless a user interaction requires client-side behavior. Do not add React or other dependencies without a concrete requirement.
- **GUD-002**: Keep each implementation task limited to its stated files and verify changes with the checks listed in Section 6.
- **PAT-001**: Follow the existing `SITE_URL` and `PUBLIC_ALLOW_INDEX` environment-variable behavior configured by `astro.config.mjs` and `src/pages/index.astro`.

## 2. Implementation Steps

### Implementation Phase 1 — Verify source content and launch requirements

- **GOAL-001**: Establish an owner-confirmed content baseline before changing public-facing business claims or prices. Tasks in this phase are independent; page implementation depends on this phase being complete.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-001 | Compare the content currently recorded in `src/pages/index.astro` with the current source website at `https://flongloiv.com/`. Create a checklist of every service, price, membership term, contact detail, operating hour, address, booking URL, and brand asset that appears on the page. | ✅ | 2026-12-09 |
| TASK-002 | For a public release, obtain owner confirmation for every checklist item in TASK-001 and record confirmed values and unavailable or location-dependent offerings in an owner-approved source. On 2026-12-09 the requester authorized using the values already present in the page for sandbox modernization; this is not owner approval for public release. | | |
| TASK-003 | Identify every clinical, wellness-benefit, safety, and eligibility statement proposed for publication. The requester selected factual service information only and no benefit claims on 2026-12-09. Obtain qualified review for any clinical wording that remains, including the existing disclaimer, or omit it. | | |
| TASK-004 | Confirm the intended public routes and launch scope with the owner: home, services, memberships, and visit/contact. Record any route that is out of scope before Phase 2 begins. | ✅ | 2026-12-09 |
| TASK-005 | Approve the final business name, logo usage, brand colors, image assets, and booking/contact calls to action. Confirm that supplied assets are licensed or owned for website use. The requester approved the existing logo and original colors on 2026-12-09, then requested a grayscale palette with gold accents; confirm any remaining business-name and asset-ownership/licensing details. | | |

**TASK-001 source comparison (checked 2026-12-09)**

| Topic | Current redesign | Public source comparison | Required follow-up |
|------|------------------|--------------------------|--------------------|
| Contact and location | Amite City address `204 N 1st St, Amite City, LA 70422`; phone `(985) 247-2071`; `info@flongloiv.com`; Tuesday–Friday 9am–4pm and Saturday 8am–12pm | The [source homepage](https://flongloiv.com/) shows the same address, phone, email, and hours, and warns that hours may change by location. | Owner must confirm the Amite City details and current hours before launch. |
| Booking | `https://booking.mangomint.com/794747` | The [IV infusions page](https://flongloiv.com/infusions/), [red light page](https://flongloiv.com/red-light-therapy/), [spray tanning page](https://flongloiv.com/spray-tans/), and [store locator](https://flongloiv.com/store-locator/) link to the same booking URL. | Owner must confirm that the destination is correct for this location and all planned calls to action. |
| IV infusion menu | Hydra-Flo $87; Athlete-Flo $95; Imm-u-Flo $170; Let’s-Flo $170; Skinny-Flo $170; Myers Plus $187; Stress-Flo $187; Hangover $187; Skin-Glo $197; Tox-Flo $197; Head-Flo $197; Fit-Flo $197. | The [source IV infusions page](https://flongloiv.com/infusions/) lists the same menu and prices. | Owner must confirm these prices and offerings apply to Amite City; the source notes that services and pricing vary by location. |
| IV memberships | Tri-Flo (3 months): $130/$235/$325 for 1/2/3 IVs per month; Hexa-Flo (6 months): $120/$220/$300; All-Flo (12 months): $105/$185/$250. | The [source membership page](https://flongloiv.com/membership/) lists the same terms and monthly prices and says prices may vary by location. | Owner must confirm local availability, exact terms, and any renewal, cancellation, or eligibility conditions before publishing. |
| Red light and halo salt | Up to 30 minutes $35; monthly membership $70; five sessions $99; ten sessions $180. | The [source red light page](https://flongloiv.com/red-light-therapy/) lists these amounts. | Owner must confirm local availability, package terms, and whether the local page should say “red light and salt” or use a more precise approved service name. |
| Spray tanning | Premium tan $35; three tans $90; five tans $125; ten tans $200; weekly membership $70/month. | The [source spray tanning page](https://flongloiv.com/spray-tans/) lists these amounts. | Owner must confirm local availability, package terms, and the exact membership inclusions. |
| Injections | The redesign states that individual injections are $30 each. | The [source injections page](https://flongloiv.com/injections/) returned no service or price details in the page content checked. | Treat the $30 price and injection availability as unverified until the owner confirms them. |
| Routes and service coverage | One landing page with sections for services, IV menu, memberships, extras, and visit details. | The public site links to separate service pages, memberships, about, promotions, contact, and a store locator. | TASK-004 must confirm which routes and services are in scope for this location; do not assume the multi-location pages all apply locally. |
| Brand assets and clinical wording | Uses `public/flo-glo-logo.png`, locally chosen colors, and a short medical-information disclaimer. | Text extraction does not establish approval or license for the local logo/colors, nor whether the local disclaimer is sufficient. The source pages include health-related descriptions that are not copied into this comparison. | Complete TASK-003 and TASK-005; use only owner-approved assets and qualified-review-approved clinical wording. |

**Requester decisions and remaining approval gates (recorded 2026-12-09)**

- **DEC-001**: Keep the redesign as one landing page. Separate service, membership, and visit/contact pages are out of scope unless the requester revises this decision.
- **DEC-002**: Use factual service information only; do not add clinical benefit, safety, or eligibility claims. The existing disclaimer has not been separately approved.
- **DEC-003**: The requester approved the existing logo and colors for the redesign. This does not independently verify ownership or licensing.
- **DEC-004**: Replace the green palette with black, white, and grayscale while retaining the existing gold accents, per the requester’s 2026-12-09 direction.
- **DEC-005**: Use a dark grayscale sticky navigation bar with light navigation text and a white booking button. Keep the mobile menu dropdown white with dark text for clear contrast.
- **GATE-001**: Amite City services, prices, terms, address, hours, phone, email, and booking destination remain unconfirmed by the business owner. The requester authorized using existing page values in this sandbox; this does not verify the values or authorize public release.
- **GATE-002**: Sandbox design and implementation may proceed with existing page values. Do not deploy publicly or enable indexing while TASK-002, TASK-003, or TASK-005 remains open.

**Phase 1 completion criteria**

- An owner-confirmed source exists for every business fact that will be published.
- Clinical wording is approved or excluded.
- The route scope and launch contact/booking destinations are recorded.
- Unresolved content is explicitly marked as blocked and is not presented as confirmed website content.

### Implementation Phase 2 — Organize the single-page site and verified content

- **GOAL-002**: Modernize the existing single-page site using its current sandbox content, with no new clinical claims. The requester selected a single landing page on 2026-12-09; separate services, memberships, and visit/contact routes are out of scope unless the route decision is revised. Reconfirm location-specific facts with the business owner before public release.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-006 | Update `src/pages/index.astro` metadata with a unique title and description, canonical URL, Open Graph tags, and the existing default `noindex, nofollow` behavior. | ✅ | 2026-12-09 |
| TASK-007 | Implement the single-page header and footer in `src/pages/index.astro`, including semantic landmarks, dark grayscale sticky header, high-contrast desktop navigation and booking button, a keyboard-operable native mobile disclosure menu, visible focus states, and a skip link. | ✅ | 2026-12-09 |
| TASK-008 | Redesign `src/pages/index.astro` as a modern responsive landing page with a hero, service overview, infusion menu, memberships, additional services, and visit/contact sections. Preserve current sandbox values and add no clinical benefit claims. | ✅ | 2026-12-09 |
| TASK-009 | Out of scope per the single-page decision recorded in TASK-004. Do not create `src/pages/services.astro` unless the route decision is revised. | N/A | 2026-12-09 |
| TASK-010 | Out of scope per the single-page decision recorded in TASK-004. Do not create `src/pages/memberships.astro` unless the route decision is revised. | N/A | 2026-12-09 |
| TASK-011 | Out of scope per the single-page decision recorded in TASK-004. Do not create `src/pages/visit.astro` unless the route decision is revised. | N/A | 2026-12-09 |
| TASK-012 | Verify that all in-page navigation and calls to action in `src/pages/index.astro` point to an existing section or the current booking/contact destination. | ✅ | 2026-12-09 |

**Phase 2 completion criteria**

- The single landing page has a unique, descriptive title and description.
- Business facts remain clearly in sandbox scope until TASK-002 is confirmed for public release.
- No navigation item or call to action points to an absent section, placeholder address, or unconfirmed destination.

### Implementation Phase 3 — Responsive design and accessibility

- **GOAL-003**: Make every in-scope route usable across viewport sizes and input methods without changing the approved brand or content.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-013 | Implement the modern visual system in `src/pages/index.astro` using black, white, grayscale, and existing gold accents, with responsive typography, spacing, buttons, cards, and page sections. | ✅ | 2026-12-09 |
| TASK-014 | Review every approved route at narrow mobile, tablet, and desktop viewport widths. Correct horizontal overflow, clipped content, unreadable type, cramped controls, and layout breakage in the relevant Astro page or shared styles. | | |
| TASK-015 | Check headings, landmarks, navigation labels, link text, image alternative text, form labels if forms are added, color contrast, keyboard order, and visible focus on all routes. Fix identified issues in the relevant component or page. | | |
| TASK-016 | Ensure decorative artwork is hidden from assistive technology and that meaningful images, including `public/flo-glo-logo.png`, have appropriate accessible names or alternative text. | ✅ | 2026-12-09 |

**Phase 3 completion criteria**

- Each in-scope page is usable at mobile, tablet, and desktop widths without horizontal scrolling caused by the design.
- All interactive elements can be reached and operated by keyboard, with a visible focus indicator.
- Content structure and image alternatives communicate the same essential information without relying on visual styling alone.

### Implementation Phase 4 — Search metadata and indexing controls

- **GOAL-004**: Provide correct metadata and indexing behavior for local, development, and approved production builds.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-017 | Set the landing page title, description, canonical, Open Graph, and robots metadata in `src/pages/index.astro`. Build canonical URLs from `Astro.site` rather than hard-coding development URLs. | ✅ | 2026-12-09 |
| TASK-018 | Confirm `astro.config.mjs` uses the canonical production origin for normal production builds and honors `SITE_URL` for an explicitly selected deployment URL. Verify generated sitemap URLs use the intended site origin. | | |
| TASK-019 | Ensure local and development builds remain `noindex, nofollow` by default. Allow `PUBLIC_ALLOW_INDEX=true` only for an owner-approved production build, and document the exact release-time environment setting in `README.md`. | | |
| TASK-020 | Review generated page metadata and sitemap output after `npm run build`. Confirm that all and only the final public routes appear and that no development hostname is emitted in a production build. | | |

**Phase 4 completion criteria**

- Every public route has a unique title, useful description, and correct canonical URL.
- Development output remains excluded from indexing unless explicitly overridden.
- The generated sitemap contains the intended routes and correct canonical host.

### Implementation Phase 5 — Quality assurance and development deployment

- **GOAL-005**: Validate the complete site locally, deploy only to the configured development Worker, and record any release blockers.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-021 | Run `npm run check` from the repository root and resolve Astro/TypeScript diagnostics introduced by this work. | ✅ | 2026-12-09 |
| TASK-022 | Run `npm run build` and inspect generated output in `dist/` for the expected HTML pages, static assets, sitemap, metadata, and robots directives. | ✅ | 2026-12-09 |
| TASK-023 | Run `npm run preview`, open every in-scope route, and manually verify navigation, booking/contact links, responsive layouts, keyboard operation, and absence of browser-console errors. | | |
| TASK-024 | When Cloudflare credentials are available, run `npm run deploy:dev` to deploy the configured `flowngloiv-dev` Worker. Set `SITE_URL` to the development deployment URL for that build, then verify the deployed pages, assets, links, canonical URLs, sitemap, and noindex behavior. | | |
| TASK-025 | Record test results, deployment URL, remaining issues, and owner approvals in the project release record. Do not enable production indexing or deploy to production until all launch gates below are satisfied. | | |

**Phase 5 completion criteria**

- `npm run check` and `npm run build` complete successfully.
- Preview and, when credentials are available, development deployment pass the checks in TASK-023 and TASK-024.
- Owner-approved content and clinical review are recorded; no unresolved launch-blocking defects remain.

**Production release gates**

1. Phases 1–5 completion criteria are met.
2. The owner approves the final rendered production content and design.
3. Clinical wording has qualified review approval or has been removed.
4. Production hostname, sitemap, canonical URLs, contact destinations, and booking link are verified.
5. Indexing is enabled only for the approved production build; development remains non-indexable.

## 3. Alternatives

- **ALT-001**: Split the information into several service pages. This is not selected because the requester chose a single-page sandbox experience; each service group remains reachable through in-page navigation.
- **ALT-002**: Build the static content as a React application. This is not selected because the existing site is Astro-rendered and the planned pages do not require client-side interaction.
- **ALT-003**: Treat current sandbox values as owner-verified public information. This is not selected; the requester authorized sandbox use only, and the values still require confirmation before public release.
- **ALT-004**: Enable indexing on the development Worker to test search visibility. This is not selected because development output must remain non-indexable; indexing is a production release decision.

## 4. Dependencies

- **DEP-001**: Owner-provided and owner-confirmed source content for business identity, services, prices, membership terms, hours, address, contact details, booking, and brand assets.
- **DEP-002**: Qualified reviewer availability for clinical or medical wording that the business wants to publish.
- **DEP-003**: Existing project dependencies in `package.json`, including Astro, the Astro React integration, the Astro sitemap integration, and Wrangler. Add no packages unless an approved requirement cannot be met with the existing stack.
- **DEP-004**: Cloudflare authentication and access to the configured `flowngloiv-dev` Worker for development deployment.
- **DEP-005**: Owner approval of the production hostname, final content, design, and indexing decision before release.

## 5. Files

- **FILE-001**: `src/pages/index.astro` — single-page sandbox redesign, content sections, responsive styles, accessibility, and page metadata.
- **FILE-002**: `src/pages/services.astro` — out of scope unless the requester revises the single-page route decision.
- **FILE-003**: `src/pages/memberships.astro` — out of scope unless the requester revises the single-page route decision.
- **FILE-004**: `src/pages/visit.astro` — out of scope unless the requester revises the single-page route decision.
- **FILE-005**: `astro.config.mjs` — existing canonical site origin and sitemap integration; adjust only as required for validated production/development URLs.
- **FILE-006**: `public/flo-glo-logo.png` — existing logo asset used in the sandbox redesign.
- **FILE-007**: `wrangler.jsonc` — existing Cloudflare development Worker configuration; change only if deployment verification identifies a concrete configuration issue.
- **FILE-008**: `README.md` — setup and deployment instructions, current contact reference, sandbox status, and indexing guidance.
- **FILE-009**: `package.json` — existing scripts and dependencies; change only when a required implementation or validation command is missing.

## 6. Testing

- **TEST-001**: Run `npm run check`; pass condition: Astro and TypeScript checks report no errors.
- **TEST-002**: Run `npm run build`; pass condition: Astro produces the complete static output in `dist/` without build errors.
- **TEST-003**: Inspect generated HTML for each in-scope route; pass condition: unique title and description, expected canonical URL, and expected robots directive are present.
- **TEST-004**: Inspect generated sitemap; pass condition: it contains all and only in-scope public routes with the intended canonical origin.
- **TEST-005**: Run `npm run preview`; pass condition: each in-scope page loads and its navigation, booking, telephone, email, and map links resolve to the approved targets.
- **TEST-006**: Manually review every in-scope page at mobile, tablet, and desktop sizes; pass condition: no design-caused horizontal overflow, hidden essential content, or unusable controls.
- **TEST-007**: Manually navigate every route using only the keyboard; pass condition: all links and controls are reachable in a logical order and have visible focus.
- **TEST-008**: When Cloudflare access is available, run `npm run deploy:dev`; pass condition: the development Worker serves expected routes/assets and remains non-indexable with correct development canonical/sitemap URLs.
- **TEST-009**: Verify the final content against the owner-confirmed source; pass condition: every published price, term, location detail, contact destination, and clinical statement matches its approved value or approved wording.

## 7. Risks & Assumptions

- **RISK-001**: Prices, membership terms, hours, service availability, or contact details in the existing page may be outdated. Mitigation: keep the current page in sandbox/noindex mode and confirm the values before public release.
- **RISK-002**: Unreviewed clinical claims could mislead visitors or create regulatory and reputational risk. Mitigation: publish only exact wording approved by a qualified reviewer; otherwise omit the claims.
- **RISK-003**: Indexing a development build could expose unfinished content to search engines. Mitigation: retain the default noindex behavior and test generated output before deployment.
- **RISK-004**: Cloudflare credentials or account permissions may be unavailable. Mitigation: complete local checks and record development deployment as blocked rather than claiming deployment success.
- **RISK-005**: A different public route scope or business approval process may be selected by the owner. Mitigation: record decisions in Phase 1 before implementing route-specific pages.
- **ASSUMPTION-001**: The repository’s existing Astro and Cloudflare Workers approach remains appropriate for the site’s current static-content requirements.
- **ASSUMPTION-002**: The requester approved the existing logo for this sandbox redesign; ownership/licensing must still be confirmed before public release. The green palette was replaced with grayscale and existing gold accents per DEC-004.
- **ASSUMPTION-003**: This plan covers a development deployment and release readiness; production deployment is gated on separate explicit approval.

## 8. Related Specifications / Further Reading

- [Current business reference](https://flongloiv.com/)
- [Astro documentation](https://docs.astro.build/)
- [Cloudflare Workers static assets documentation](https://developers.cloudflare.com/workers/static-assets/)
- [Project setup and deployment instructions](./README.md)
