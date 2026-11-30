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

## T-006 · Correct accessory product data (patch) and import metafields via Matrixify
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Top priority; Ernest approved the patch; Clara cleans the data.
Context: [[brain/catalogue/feed-state]]
Done when: Corrected metafields imported (Stage 1: Sam applies)

## T-007 · Product-page redesign with clearer specs, support info and gated resource
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying the layout; about four hours, after the data fix.
Context: [[brain/site/page-inventory]]
Done when: New layout live as a test

## T-008 · Click-to-reveal phone tracking tied to landing-page UTMs
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Agreed approach; no email at the click. Changes the 2026-11-20 plan (T-002); see escalations.
Context: [[brain/site/page-inventory]]
Done when: Click captured with UTMs

## T-009 · Send Ernest list of products needing accurate specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest will request supplier specification sheets.
Context: [[brain/catalogue/feed-state]]
Done when: Email drafted (Sam sends)

## T-010 · Speak with Ryan (Woopra) about four open attribution questions
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Attribution gaps from draft orders.
Context: [[brain/advertising/account-state]]
Done when: Answers recorded

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-011 · Ask supplier for specification sheets
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Accurate specifications for the product data fix.
Context: [[calls/2026-11-27-3c3l77]]
Done when: Sheets received

## T-012 · Export last month's live-chat conversations and compare chat counts and conversions
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Sam wants chat volume and conversion data.
Context: [[calls/2026-11-27-3c3l77]]
Done when: Export received

## T-013 · Send Sam copycat-website details (via Fiona), theme-upgrade email and Zoho quote figures
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Needed for site, theme and attribution work.
Context: [[calls/2026-11-27-3c3l77]]
Done when: Items received

## Done (last 30 days)

_None yet._

<!-- Task format:
## T-001 · Title
Owner: <agent> · Status: proposed · Agreed: call YYYY-MM-DD
Why: one line
Context: [[brain/...]]
Done when: observable outcome
-->
