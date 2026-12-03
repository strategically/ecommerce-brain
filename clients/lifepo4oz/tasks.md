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
Why: Conflicting specs across the catalogue; Ernest approved the patch.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Patch applied via Matrixify and specs rechecked

## T-007 · Test new accessory product-page layout
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Accessory conversion about 1.25%; target about 2%.
Context: [[brain/site/page-inventory]]
Done when: Layout live on a test set with read-out

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-008 · Compare chat counts with earlier weeks and check converted chats
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Chat volume fell sharply.
Context: [[brain/advertising/account-state]]
Done when: Figures received

## T-009 · Provide Zoho quote figures
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Needed for attribution and sales analysis.
Context: [[brain/site/page-inventory]]
Done when: Figures received

## T-010 · Check whether the off-grid e-book can be a Meta lead resource
Owner: Agora Data Driven · Status: proposed · Agreed: call 2026-11-27
Why: Lead-generation offer idea.
Context: [[brain/advertising/account-state]]
Done when: Answer received

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
