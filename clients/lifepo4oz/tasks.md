# Tasks: LiFePO4 OZ

Only the call extractor adds tasks. Agents and Sam change status. Closed tasks older than 30 days move to `tasks-archive.md`.

Status: `proposed` -> `approved` -> `in-progress` -> `done` (or `waiting-on-client`, `dropped`)

## Active

## T-001 · Email proposed Google Ads plan to client
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: Agreed on the weekly call; client to review before the following week.
Context: [[brain/advertising/account-state]]
Done when: Plan emailed (draft only; Sam sends)

## T-002 · Implement click-to-call email capture with Woopra identify
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: 63 anonymous calls and 56 call-button clicks lost attribution.
Context: [[brain/site/page-inventory]]
Done when: Email gate live and firing Woopra identify

## T-003 · Build tracked shipping-status page for draft-order customers
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: Re-identify draft buyers via Zoho email links with wv_email.
Context: [[brain/site/page-inventory]]
Done when: Page live; submit triggers Woopra identify

## T-004 · Match anonymous calls to Zoho CRM and prepare offline conversion upload
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: Draft orders are 63% of revenue with 2% click-ID coverage.
Context: [[brain/advertising/account-state]]
Done when: Matched sales list ready; upload to Google Ads needs Sam approval (see escalations)

## T-006 · Apply accessory product-data patch and recheck supplier specs
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Incorrect accessory data and conflicting cycle-life claims.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Patch applied and product data rechecked

## T-007 · Build new accessory product-page layout for testing
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying the layout.
Context: [[brain/site/page-inventory]]
Done when: Layout live as a test with result tracked

## T-008 · Run metafield import with Matrixify 500-metafield plan, then cancel plan
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Selected plan covers the import.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Import done and subscription cancelled

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-009 · Ask supplier for specification sheets for generic products
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Bus bar and similar products have no verified manufacturer specs.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Spec sheets received by Sam

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
