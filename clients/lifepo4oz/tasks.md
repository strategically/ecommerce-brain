# Tasks: LiFePO4 OZ

Only the call extractor adds tasks. Agents and Sam change status. Closed tasks older than 30 days move to `tasks-archive.md`.

Status: `proposed` -> `approved` -> `in-progress` -> `done` (or `waiting-on-client`, `dropped`)

## Active

## T-001 · Email proposed Google Ads plan to client
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: Agreed on the weekly call; client to review before the following week.
Context: [[brain/advertising/account-state]]
Done when: Plan emailed (draft only; Sam sends)

## T-002 · Implement click-to-reveal phone number tracking (Woopra)
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: 63 anonymous calls and 56 call-button clicks lost attribution. Updated call 2026-11-27: approach is click-to-reveal phone number tied to landing-page UTMs, with no email at the click (replaces the email gate).
Context: [[brain/site/page-inventory]]
Done when: Click-to-reveal live and recording UTMs with the click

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

## T-006 · Correct accessory product data (patch and Matrixify import)
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Top priority; Ernest approved fixing now. Clara cleans the data, Sam handles the import. Conflicting cycle-life claims found.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Corrected metafields imported; guardrail check done (see escalations)

## T-007 · Send Ernest the list of products needing accurate specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest will ask the supplier for spec sheets.
Context: [[brain/catalogue/enrichment-rules]]
Done when: List sent

## T-008 · Redesign and implement product page, including gated resource idea
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying the layout; about 4 hours, next after data correction.
Context: [[brain/site/page-inventory]]
Done when: New layout live on a copied theme with backup

## T-009 · Talk to Ryan (Woopra) about four open attribution questions
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Planned for the week after the call.
Context: [[brain/advertising/account-state]]
Done when: Answers recorded

## T-010 · Fix the stacked Black Friday discount issue and assess result
Owner: Unassigned (not stated) · Status: proposed · Agreed: call 2026-11-27
Why: A 25% discount stacked on an existing 25% gave about 50% and several sales; assess before deciding on more traffic.
Context: [[brain/decisions]]
Done when: Cause fixed; orders and margin impact assessed

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-011 · Export last month's live-chat conversations; compare chat counts and conversions
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Chats fell from about 12 to 1 a week; none of 4 recent chats converted.
Context: [[brain/site/page-inventory]]
Done when: Export and comparison received

## T-012 · Ask supplier for specification sheets
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Needed to correct product specs.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Spec sheets received by Sam

## T-013 · Forward email about possible theme upgrade
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Sam to review.
Context: [[brain/site/page-inventory]]
Done when: Email received

## T-014 · Get copycat website details from Fiona and send to Sam and Agora Data Driven
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Two sites allegedly copied the site; unconfirmed.
Context: [[brain/business/open-questions]]
Done when: Details received

## T-015 · Provide Zoho quote figures when available
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Requested by Sam; Ernest said he might be able to.
Context: [[brain/advertising/account-state]]
Done when: Figures received

## T-016 · Cancel the larger Matrixify plan after the import
Owner: Ernest (client) · Status: proposed · Agreed: call 2026-11-27
Why: Plan with 500 metafields enabled only for the import.
Context: [[brain/catalogue/enrichment-rules]]
Done when: Subscription cancelled

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
