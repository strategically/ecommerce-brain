# Tasks: LiFePO4 OZ

Only the call extractor adds tasks. Agents and Sam change status. Closed tasks older than 30 days move to `tasks-archive.md`.

Status: `proposed` -> `approved` -> `in-progress` -> `done` (or `waiting-on-client`, `dropped`)

## Active

## T-006 · Recheck supplier data and correct product specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Conflicting cycle-life claims across the catalogue; cycle life varies by cell model.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Specs consistent with supplier data

## T-007 · Launch accessory product-page layout test
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved testing a layout with clearer specs and support information.
Context: [[brain/site/page-inventory]]
Done when: Test live with a result read-out

## T-008 · Run product-data import via Matrixify (500-metafield plan)
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Selected plan; to be cancelled when the work is done.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Import complete; subscription cancelled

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

## T-009 · Review chat records and conversion by week
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Chat volume fell from about 12 to 1 a week; need history and conversions.
Context: [[brain/advertising/account-state]]
Done when: Counts sent to Sam

## T-010 · Forward the theme-upgrade email
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Possible theme upgrade.
Context: [[brain/site/page-inventory]]
Done when: Email received

## T-011 · Provide Zoho quote figures if available
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Needed to match quotes to sales and attribution.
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
