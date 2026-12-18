# Privacy policy release gate — Relift iOS v1

Tracks [relift#583](https://github.com/Mlara417/relift/issues/583), with [#578](https://github.com/Mlara417/relift/issues/578), [#582](https://github.com/Mlara417/relift/issues/582) and [#581](https://github.com/Mlara417/relift/issues/581). This is internal release evidence, not part of the Pages artifact (only `site/` is deployed).

**Do not merge or deploy site PR #3 until the policy is effective and its statements are verified.** The draft is for the proposed first public iOS release, not an assertion about existing TestFlight versions. The preferred conservative baseline is no public Firebase analytics/crash collection until the applicable provider, legal and device gates are met. If shipping that baseline, verify that the signed distribution build actually omits/deactivates the SDKs and revise the policy to describe only the data and services in that release, including any separately retained beta records where relevant. If collection is approved, replace the conditional sections with actual release facts. Do not remove the draft notice or noindex merely because the URL is needed. Noindex is not access control.

## Release facts to confirm

| Owner | Evidence required | Status |
| --- | --- | --- |
| Moses | Confirm legal sufficiency of operator/controller name and required contact details; launch jurisdictions and age scope; counsel review for data/fitness privacy obligations (including whether a separate consumer-health disclosure is required); effective date | Operator name specified by Moses: Relift; remainder pending |
| Moses | Signed iOS build version, build number, commit, EAS profile, channel, Firebase SDK/configuration and approved project; first launch before choice and cold restart network evidence | Pending |
| Moses | Exact approved explicit/automatic analytics event inventory including event parameters, coarse fitness events, SDK identifiers/device/location metadata and destinations; review against Apple and Google terms; App Store labels including Fitness if applicable | Pending |
| Moses | GA4 production retention setting and reset on new activity, deletion behavior, advertising signals/linking/personalization, access roles, data-sharing and processing restrictions; equivalent privacy protection for vendor handling | Pending |
| Moses | Firebase Core/Installations startup, IDs, IP/network metadata, recipients, retention and deletion; confirm supporting services even with analytics off | Pending |
| Moses | Crashlytics release approval/configuration, diagnostic defaults/any independent choice, native cached reports, bounded JS/non-fatal categories and actual breadcrumbs/error fields, retention of reports and associated installation data; separate Apple platform reporting and TestFlight; actual symbolicated device evidence | Pending ([app PR #617](https://github.com/Mlara417/relift/pull/617) is draft) |
| Josh / Moses | Confirm monitored email receipt/reply, Zoho Mail mailbox/admin access and enforcement of the selected two-month retention from receipt (including backups, deletion, lawful exceptions and request records), processor protection and request verification/fulfillment procedure | Moses confirmed Zoho Mail, two months from receipt, monitored inbox and one-business-day initial reply target; implementation and remaining verification pending |
| Moses | GitHub Pages hosting/logging and third-party protections; any additional website services; verify the production policy and App Store Connect answers/privacy manifests against exact build and provider settings | Pending |

## Analytics and diagnostics decision

- Keep the public collection gates closed until evidence and approval are recorded. Verify that a no-collection distribution profile can be built and that its metadata and actual native behavior agree; do not bypass the public approval checks in the app's build configuration.
- For an approved analytics release: document the actual event allowlist (including automatic SDK events), purposes and destinations. No raw training data, names, notes or free text. Pseudonymous coarse workout events may still reveal fitness activity; review each event with legal/provider requirements. Drop risky categories or leave collection off if approval cannot be established.
- Recommended GA4 starting retention is two months with activity-based reset disabled (a proposal, **not** a confirmed production setting); confirm and record actual settings and distinguish aggregate reports. Test no-choice, opt-in, opt-out, native-disable failure/retry, relaunch, upgrade and queued/in-flight behavior. Test the real settings path: Profile → About section → Privacy & analytics.
- Treat Firebase Core/Installations as its own data flow, not synonymous with GA4 consent. Confirm initialization before app JS, technical metadata, identifiers and relevant processor retention. Do the same for any native crash data and optional diagnostics. Do not imply withdrawing analytics consent disables crash reporting.
- App PR #617 proposes independently gated Crashlytics with bounded handled categories, not raw JS exception capture. Do not claim it has shipped or that a diagnostic switch exists. If required consent/control is absent, keep public crash collection off. Verify reports/stack fields, cached uploads, relaunch and symbolication on an isolated candidate; review data minimization and no raw workout content.
- Record whether use/disclosure is allowed under provider terms and applicable law, actual App Store privacy labels, privacy manifests and required-reason APIs; do not infer approval from pseudonymity or technical checks. Confirm support/GitHub/Google/Apple protections before making an equal-protection statement in the policy.

## Support and user requests

Moses confirmed that Relift is the operator, Josh monitors `hello@relift.fit` through Zoho Mail, and support/privacy-request emails are to be retained for **two months from receipt**. One business day is an **initial response target**, not a resolution deadline. Verify Zoho configuration or an approved manual deletion procedure, administrative access, backup behavior and lawful exceptions; do not claim the retention rule is already enforced. Counsel/owners should reconcile active requests and any required request records with the selected mailbox retention period and applicable deadlines.

Proposed operating procedure (confirm with Josh and legal review before publishing as a commitment):

1. Acknowledge and route privacy requests to Moses/Josh. Log only necessary details, request type, receipt date, applicable deadline, responsible owner and outcome in an access-restricted location.
2. Assess applicable rights and verify identity proportionately using necessary information only. Avoid asking for workout records, health data, account credentials or arbitrary identifying information.
3. Determine whether there are identifiable support messages, provider records or only pseudonymous IDs. Never assume an ID can be matched to a requester. Use authorized provider deletion/access mechanisms where records can be identified; explain limitations, retained records and lawful exceptions.
4. Explain local records, app deletion versus offload, and OS backups. No Relift account or cloud workout backup exists. Do not instruct a user to delete the app without warning of potential irreversible data loss.
5. Respond within applicable legal deadlines, not the initial reply target; record fulfillment or reasons for inability to fulfill, and retain only according to the approved schedule.

## Publication checklist

- [ ] Record all evidence above and counsel/operator approval. Replace draft and remaining unverified operator/retention details with factual disclosures; remove unshipped services from current-release claims, add accurate consent/withdrawal and third-party protections, effective date and any required additional disclosures.
- [ ] Merge site PR #4 first. PR #3 is stacked on its branch to preserve shared navigation, styling and support links; after #4 merges, retarget #3 to main and re-check the diff (if #4 was squash-merged, reconcile its history/content without losing either feature).
- [ ] On the actual integrated version, confirm 320/390/tablet/desktop, 200% text, keyboard and VoiceOver/iOS Safari; check home/support/policy links and visible focus.
- [ ] Remove draft notice and noindex only on approved effective policy; then merge/deploy. Verify logged-out HTTPS at `https://relift.fit/privacy.html` and website navigation.
- [ ] Verify real inbox receipt and reply, in-app policy link, App Store Connect privacy URL and accurate privacy labels, consent/delete instructions, and exact iOS release candidate. Keep #583 open until verified.

## Primary references

- [Apple App Review Guidelines — privacy](https://developer.apple.com/app-store/review/guidelines/#privacy)
- [App privacy details](https://developer.apple.com/app-store/app-privacy-details/)
- [Google Analytics data retention](https://support.google.com/analytics/answer/7667196)
- [Google Analytics terms](https://marketingplatform.google.com/about/analytics/terms/us/)
- [Firebase privacy and security](https://firebase.google.com/support/privacy/)
- [Zoho privacy policy](https://www.zoho.com/privacy.html)
