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

## T-006 · Recheck supplier data and fix inconsistent product specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Conflicting cycle-life and other specs found across the catalogue.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Specs corrected against supplier data and Ernest's cell ratings

## T-007 · Build accessory product-page layout test
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying the layout.
Context: [[brain/site/page-inventory]]
Done when: Layout live on a test set of accessory pages

## T-008 · Fix the website discount issue found on the call
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest reported a stacked discount; fix then assess before a traffic decision.
Context: [[brain/site/page-inventory]]
Done when: Issue fixed and checked; Ernest informed

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-009 · Review chat records and conversion
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Chats fell from about 12 to 1 a week.
Context: [[brain/site/page-inventory]]
Done when: Chat counts and conversions reported to Sam

## T-010 · Provide Zoho quote figures
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Needed for the attribution and offline work.
Context: [[brain/advertising/account-state]]
Done when: Figures received

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
