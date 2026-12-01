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

## T-006 · Recheck supplier data and correct conflicting product specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Conflicting cycle-life claims across the catalogue; Ernest says it varies by cell model.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Specs consistent per cell model and approved for import

## T-007 · Fix Black Friday stacked-discount issue and assess result
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Intended 25% was applied on top of an existing 25%, an effective 50% discount.
Context: [[brain/site/page-inventory]]
Done when: Cause fixed and order impact reported to Ernest

## T-008 · Test new accessory product-page layout
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying clearer specs and support information.
Context: [[brain/site/page-inventory]]
Done when: Layout live as a test with a read-out

## T-009 · Run product-data import via Matrixify (500 metafields plan)
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Plan selected; subscription to be cancelled afterwards.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Import complete and subscription cancelled

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-010 · Compare live-chat counts over prior weeks and chat conversions
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Chats fell from about 12 to one a week; need to know how many converted.
Context: [[brain/site/page-inventory]]
Done when: Counts sent to Sam

## T-011 · Provide Zoho quote figures; forward theme-upgrade email
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Quote figures feed attribution work; theme upgrade email for Sam to review.
Context: [[brain/advertising/account-state]]
Done when: Both received by Sam

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
