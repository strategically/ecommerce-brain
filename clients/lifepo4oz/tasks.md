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
Why: 63 anonymous calls and 56 call-button clicks lost attribution. Update (call 2026-11-27): agreed approach changed to click-to-reveal phone number tied to UTMs without an email at that step; see escalations.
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

## T-006 · Send Ernest the list of products needing accurate specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Catalogue has inconsistent specs, including conflicting cycle-life claims.
Context: [[brain/catalogue/enrichment-rules]]
Done when: List sent (draft only; Sam sends)

## T-007 · Import corrected product metafields via Matrixify
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: 500-metafield plan enabled; patch approved by Ernest.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Corrected metafields live; Matrixify subscription cancelled

## T-008 · Roll out proposed accessory product-page layout as a test
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying the layout.
Context: [[brain/site/page-inventory]]
Done when: Layout live with result read-out

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-009 · Request specification sheets from the supplier
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Needed for accurate specs.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Sheets received

## T-010 · Compare chat counts across weeks and check chat conversions
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Chat volume dropped sharply.
Context: [[brain/site/page-inventory]]
Done when: Figures sent to Sam

## T-011 · Send details of alleged copycat websites to Sam and Agora Data Driven
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Possible effect on traffic.
Context: [[brain/business/open-questions]]
Done when: Details received

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
