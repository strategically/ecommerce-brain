# Tasks: LiFePO4 OZ

Only the call extractor adds tasks. Agents and Sam change status. Closed tasks older than 30 days move to `tasks-archive.md`.

Status: `proposed` -> `approved` -> `in-progress` -> `done` (or `waiting-on-client`, `dropped`)

## Active

## T-006 · Send Ernest the list of products needing accurate specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Catalogue has conflicting specs, including cycle life.
Context: [[brain/catalogue/enrichment-rules]]
Done when: List sent; supplier sheets requested

## T-007 · Apply the accessory product-data patch and test the new accessory page layout
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved both on the call. Live store change: Sam applies (Stage 1).
Context: [[brain/site/page-inventory]]
Done when: Patch applied and layout live for testing

## T-008 · Recheck supplier data and correct product specs
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Inconsistent cycle-life and other claims across the catalogue.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Specs consistent and sourced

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

## T-009 · Ask the supplier for specification sheets
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Source for correct specs.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Sheets received by Sam

## T-010 · Compare chat counts and conversions over earlier periods
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Live chat volume has fallen sharply.
Context: [[brain/site/page-inventory]]
Done when: Counts shared with Sam

## T-011 · Forward the theme upgrade email and Zoho quote figures
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Needed for the theme and sales analysis.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-012 · Contact Fiona about alleged copycat websites and send details
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Two sites allegedly copy the store.
Context: [[brain/business/open-questions]]
Done when: Details sent to Sam and Agora Data Driven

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
