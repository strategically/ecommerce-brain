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

## T-006 · Recheck supplier data and correct inconsistent product specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Conflicting cycle-life claims across the catalogue; client confirms 10,000 cycles for MB56 and 314 cells and 8,000 for 280 cells.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Catalogue specs corrected and consistent with supplier data

## T-007 · Implement approved accessory product-page layout test
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying clearer specs and support information.
Context: [[brain/site/page-inventory]]
Done when: Layout live and test running

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-008 · Compare chat counts across date ranges and check conversions
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Chats fell from about 12 to one a week; need to know if AI chat is the cause.
Context: [[brain/business/open-questions]]
Done when: Counts and conversions sent to Sam

## T-009 · Provide Zoho quote figures when available
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Needed to link quotes to attribution.
Context: [[brain/business/open-questions]]
Done when: Figures received

## T-010 · Forward email about possible theme upgrade
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Sam to review the upgrade.
Context: [[brain/site/page-inventory]]
Done when: Email received

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
