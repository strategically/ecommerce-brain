# Tasks: LiFePO4 OZ

Only the call extractor adds tasks. Agents and Sam change status. Closed tasks older than 30 days move to `tasks-archive.md`.

Status: `proposed` -> `approved` -> `in-progress` -> `done` (or `waiting-on-client`, `dropped`)

## Active

## T-006 · Recheck supplier data and fix inconsistent cycle-life specs in the catalogue
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Conflicting cycle-life claims across products.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Specs consistent per cell model

## T-007 · Test the proposed accessory product-page layout
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying it.
Context: [[brain/site/page-inventory]]
Done when: Layout live and compared with the old page

## T-008 · Fix stacked Black Friday discount issue and assess result
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Discount stacked to about 50%.
Context: [[brain/site/page-inventory]]
Done when: Cause fixed and confirmed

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

## Waiting on client

## T-009 · Provide Zoho quote figures and chat comparison
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Needed for attribution and chat analysis.
Context: [[brain/advertising/account-state]]
Done when: Figures received

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
