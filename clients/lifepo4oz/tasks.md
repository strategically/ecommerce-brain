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
Update (proposed, call 2026-11-27): approach changed to click-to-reveal phone number tracking, tying the click to landing-page UTMs without requiring an email at the click.
Update (proposed, call 2026-12-04): collecting a phone number before the call-button event was raised again to identify anonymous profiles; to be assessed.

## T-003 · Build tracked shipping-status page for draft-order customers
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: Re-identify draft buyers via Zoho email links with wv_email.
Context: [[brain/site/page-inventory]]
Done when: Page live; submit triggers Woopra identify
Update (proposed, call 2026-12-04): order-status page raised again as a way to identify anonymous profiles; Sam called it critical.

## T-004 · Match anonymous calls to Zoho CRM and prepare offline conversion upload
Owner: Sam · Status: proposed · Agreed: call 2026-11-20
Why: Draft orders are 63% of revenue with 2% click-ID coverage.
Context: [[brain/advertising/account-state]]
Done when: Matched sales list ready; upload to Google Ads needs Sam approval (see escalations)

## T-006 · Correct accessory and product metafield data, then import with Matrixify
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Top priority; incorrect accessory data found after the patch discussion.
Context: [[brain/catalogue/feed-state]]
Done when: Corrected metafields imported and checked on the site

## T-007 · Redesign and implement the product page with clearer specs and support information
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest approved trying the layout; about four hours; add gated resource idea.
Context: [[brain/site/page-inventory]]
Done when: New layout live

## T-008 · Send Ernest a list of products needing accurate specifications
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Ernest will request supplier spec sheets.
Context: [[brain/catalogue/feed-state]]
Done when: List sent

## T-009 · Speak with Ryan at Woopra about four open attribution questions
Owner: Sam · Status: proposed · Agreed: call 2026-11-27
Why: Needed for the attribution build.
Context: [[brain/site/page-inventory]]
Done when: Answers recorded

## T-014 · Build historical revenue and ad spend data set to test the PMax lag theory
Owner: Sam · Status: proposed · Agreed: call 2026-12-04
Why: The theory that cutting PMax reduced revenue about three months later is unproven.
Context: [[brain/business/open-questions]]
Done when: Data set assembled and compared
Update (proposed, call 2026-12-04 weekly): extend the data set back to 1 January 2025, include PMax spend, and send it to the client as a document.

## T-015 · Track weekly share of revenue with no attribution
Owner: TBC · Status: proposed · Agreed: call 2026-12-04
Why: Baseline to see whether tracking changes shrink the gap over about a month.
Context: [[brain/business/open-questions]]
Done when: Weekly figure being recorded

## T-016 · Define a metric for Meta audience size and warm versus cold reach
Owner: TBC · Status: proposed · Agreed: call 2026-12-04
Why: Needed to see whether Meta spend is going to cold audiences.
Context: [[brain/advertising/account-state]]
Done when: Metric chosen and measurable
Update (proposed, call 2026-12-04 weekly): Sam proposed the Meta team record the audience size estimate weekly; Meta gives only a range and no history.

## T-017 · Write up the marketing mix and budget reallocation proposal and share it
Owner: Sam · Status: proposed · Agreed: call 2026-12-04
Why: The client and Meta team are to agree or disagree before the split is set.
Context: [[brain/advertising/account-state]]
Done when: Document shared and a split agreed or rejected

## T-018 · Move budget into PMax and review paused campaigns to turn back on
Owner: Sam · Status: proposed · Agreed: call 2026-12-04
Why: Test of the theory that PMax builds the audience; needs the split decided first.
Context: [[brain/advertising/account-state]]
Done when: Sam has applied the chosen PMax and Search changes

## T-019 · Report week-by-week cost per lead, warm audience separately
Owner: Meta team (Ian) · Status: proposed · Agreed: call 2026-12-04
Why: A rising warm cost per lead would support the shrinking-audience theory.
Context: [[brain/advertising/account-state]]
Done when: Report received

## T-020 · Review warm-audience ad frequency and window settings
Owner: Meta team (Ian) · Status: proposed · Agreed: call 2026-12-04
Why: Sam thinks warm audiences see ads too rarely; the Meta team disagrees.
Context: [[brain/advertising/account-state]]
Done when: Frequency target and windows agreed

## Waiting on client

## T-005 · Woopra to resend tracking instructions, tag link and call-event report
Owner: Ryan (Woopra) · Status: proposed · Agreed: call 2026-11-20
Why: Needed for the tracking build.
Context: [[brain/site/page-inventory]]
Done when: Items received by Sam

## T-010 · Ask supplier for specification sheets
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Needs Sam's product list.
Context: [[brain/catalogue/feed-state]]
Done when: Sheets received

## T-011 · Export last month of live-chat conversations and compare chat counts and conversions
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Chat volume fell sharply.
Context: [[brain/business/open-questions]]
Done when: Export and counts received

## T-012 · Forward the theme upgrade email
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Possible theme upgrade.
Context: [[brain/site/page-inventory]]
Done when: Email received

## T-013 · Pass details of alleged copycat websites to Sam and Agora Data Driven
Owner: Ernest (client) · Status: waiting-on-client · Agreed: call 2026-11-27
Why: Raised on the call.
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
