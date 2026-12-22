# Privacy policy release gate — Relift iOS v1

Tracks [relift#583](https://github.com/Mlara417/relift/issues/583), with [#578](https://github.com/Mlara417/relift/issues/578), [#582](https://github.com/Mlara417/relift/issues/582) and [#581](https://github.com/Mlara417/relift/issues/581). This is internal release evidence, not part of the Pages artifact (only `site/` is deployed).

**Do not merge or deploy site PR #3 until the policy is effective and its statements are verified.** The draft is for the proposed first public iOS release, not an assertion about existing TestFlight versions. The preferred conservative baseline is no public Firebase analytics/crash collection until the applicable provider, legal and device gates are met. If shipping that baseline, verify that the signed distribution build actually omits/deactivates the SDKs and revise the policy to describe only the data and services in that release, including any separately retained beta records where relevant. If collection is approved, replace the conditional sections with actual release facts. Do not remove the draft notice or noindex merely because the URL is needed. Noindex is not access control.

## Release facts to confirm

| Owner | Evidence required | Status |
| --- | --- | --- |
| Moses | Confirm legal sufficiency of operator/controller name and required contact details; launch jurisdictions and age scope; counsel review for data/fitness privacy obligations (including whether a separate consumer-health disclosure is required); effective date | Operator name specified by Moses: Relift; remainder pending |
| Moses | Signed iOS build version, build number, commit, EAS profile, channel, Firebase SDK/configuration and approved project; first launch before choice and cold restart network evidence | Pending |
| Moses | Exact approved explicit/automatic analytics event inventory including event parameters, coarse fitness events, SDK identifiers/device/location metadata and destinations; review against Apple and Google terms; App Store labels including Fitness if applicable | Pending |
| Moses | GA4 retention/reset, advertising signals/linking/personalization, granular location/device collection and optional account sharing | Owner-validated December 22; see configuration evidence below |
| Moses | GA4 deletion behavior, actual access roles, processor terms/restrictions and equivalent privacy protection | Pending |
| Moses | Firebase Core/Installations startup, IDs, IP/network metadata, recipients, retention and deletion; confirm supporting services even with analytics off | Pending |
| Moses | Crashlytics Crash Insights sharing and provider-managed crash-report retention | Owner-validated December 22; see configuration evidence below |
| Moses | Crashlytics release approval/configuration, diagnostic defaults/any independent choice, native cached reports, bounded JS/non-fatal categories and actual breadcrumbs/error fields, supporting installation data retention; separate Apple platform reporting and TestFlight; exact release-build symbolicated evidence | [App PR #617](https://github.com/Mlara417/relift/pull/617) merged; synthetic QA report marker absence and handled nonfatal delivery owner-confirmed; final native/privacy gates pending |
| Josh / Moses | Confirm monitored email receipt/reply, restricted mailbox/admin access, weekly manual cleanup targeting deletion from the active mailbox within two months of receipt, exceptions and request records, processor protection and request fulfillment | Moses approved manual cleanup for v1 on December 22; Josh's adoption, receipt/reply, cleanup rehearsal, access and exceptions verification pending |
| Moses | GitHub Pages hosting/logging and third-party protections; any additional website services; verify the production policy and App Store Connect answers/privacy manifests against exact build and provider settings | Pending |

## Configuration evidence — December 22, 2026

Moses reported validating all four console checks in [relift#583](https://github.com/Mlara417/relift/issues/583#issuecomment-7970728745) against the privacy-first checklist. The GA4 property is `568889475`, linked to Firebase project `relift-training`. Recorded as owner-confirmed configuration, not an independent console audit or screenshots.

- GA4: two-month detailed event/user data retention, reset on new activity off. Standard aggregated reports are unaffected; expired detailed data is removed on Google's deletion schedule.
- GA4: Google Signals and granular location/device data disabled; advertising personalization disabled where available. Optional account data-sharing settings disabled; no Google Ads or unnecessary product links reported. These controls do not eliminate all SDK, service-operation or network metadata.
- Crashlytics: Crash Insights contribution disabled. Firebase's published retention for crash traces and associated identifiers is 90 days before deletion begins; this is provider-managed, not a per-app retention slider. Separate supporting installation data and actual collection/pending reports still need verification.
- [App PR #614](https://github.com/Mlara417/relift/pull/614) is closed with zero remaining changed files; the privacy settings/link implementation was merged via #608. [#582 completion evidence](https://github.com/Mlara417/relift/issues/582#issuecomment-7966815751) records QA validation and the release gates carried to #563.

This does not approve public collection, confirm provider/legal obligations, prove native data flows, or authorize publication; access, exact candidate/SDK behavior and remaining review still require evidence.

## Analytics and diagnostics decision

- Keep the public collection gates closed until evidence and approval are recorded. Verify that a no-collection distribution profile can be built and that its metadata and actual native behavior agree; do not bypass the public approval checks in the app's build configuration.
- For an approved analytics release: document the actual event allowlist (including automatic SDK events), purposes and destinations. No raw training data, names, notes or free text. Pseudonymous coarse workout events may still reveal fitness activity; review each event with legal/provider requirements. Drop risky categories or leave collection off if approval cannot be established.
- GA4 retention is owner-confirmed at two months with activity-based reset disabled; distinguish detailed records from standard aggregate reports. Reconfirm the configuration before release. Test no-choice, opt-in, opt-out, native-disable failure/retry, relaunch, upgrade and queued/in-flight behavior. Test the real settings path: Profile → About section → Privacy & analytics.
- Treat Firebase Core/Installations as its own data flow, not synonymous with GA4 consent. Confirm initialization before app JS, technical metadata, identifiers and relevant processor retention. Do the same for any native crash data and optional diagnostics. Do not imply withdrawing analytics consent disables crash reporting.
- App PR #617 implements independently gated Crashlytics with bounded handled categories and native fatal-message sanitization; QA delivery and synthetic marker absence are owner-confirmed. Do not claim it has shipped publicly or that a diagnostic switch exists. If required consent/control is absent, keep public crash collection off. Verify reports/stack fields, cached uploads, relaunch and symbolication on an isolated candidate; review data minimization and no raw workout content.
- Record whether use/disclosure is allowed under provider terms and applicable law, actual App Store privacy labels, privacy manifests and required-reason APIs; do not infer approval from pseudonymity or technical checks. Confirm support/GitHub/Google/Apple protections before making an equal-protection statement in the policy.

## Support and user requests

Moses confirmed that Relift is the operator, Josh monitors `hello@relift.fit` through Zoho Mail, and one business day is an **initial response target**, not a resolution deadline. On December 22, Moses reported that a configurable email retention option was not available to him and approved manual mailbox cleanup for v1. The target is to delete routine support and privacy-request correspondence from the active mailbox within **two months of receipt**, not to guarantee destruction of all copies by that date. No plan upgrade or automated retention setting is assumed. Josh still needs to confirm and rehearse the process before publication; do not claim that the schedule is already enforced.

### Weekly mailbox cleanup

Owner: Josh (Moses as backup). Use a recurring weekly calendar/task reminder with enough lead time to meet the two-month-from-receipt target; review items around seven weeks old.

1. Review incoming support/privacy-request correspondence, related sent replies, archived messages and labeled folders in the support mailbox. Identify any older eligible messages and associated copies or attachments under Relift's control; do not reset the clock simply because a message was moved or archived.
2. Before deletion, check for live support/privacy requests, legal holds, required records and other documented preservation needs. Keep only necessary material, restrict access, record the justification and next review date, and revisit exceptions weekly after the underlying need ends. Seek appropriate review when the retention requirement is uncertain. Never delete evidence subject to a preservation obligation.
3. Delete eligible correspondence and associated controlled copies, then permanently remove the eligible items from Trash (not unrelated messages). Do not create untracked exports or local archives.
4. Log the date, owner, completion and exception counts in a restricted checklist; avoid storing message contents, sensitive data or unnecessary identifiers in the log. An overdue review is assigned to Moses for follow-up.
5. Verify using synthetic correspondence before launch: external send, receipt, reply, identify the eligible message, delete from the mailbox and Trash, and record the outcome. Confirm actual Zoho access/recovery/archive settings and any applicable eDiscovery holds. Do not delete real correspondence or override holds merely to test the procedure.

Zoho's [mail deletion and retention policy](https://www.zoho.com/mail/help/data-deletion-policy.html) describes a recovery window of 30 days after permanent deletion from Trash and backup removal after three months; configured eDiscovery archives may follow a separate schedule. Verify the applicable account/plan, any archive policy and the exact scope of provider retention before sign-off. The public wording distinguishes active mailbox cleanup from provider-managed recovery/backups and allows necessary retention exceptions. It does not promise deletion from all provider systems within two months.

Privacy-request operating procedure (confirm with Josh and legal review before publishing as a commitment):

1. Acknowledge and route privacy requests to Moses/Josh. Log only necessary details, request type, receipt date, applicable deadline, responsible owner and outcome in an access-restricted location.
2. Assess applicable rights and verify identity proportionately using necessary information only. Avoid asking for workout records, health data, account credentials or arbitrary identifying information.
3. Determine whether there are identifiable support messages, provider records or only pseudonymous IDs. Never assume an ID can be matched to a requester. Use authorized provider deletion/access mechanisms where records can be identified; explain limitations, retained records and lawful exceptions.
4. Explain local records, app deletion versus offload, and OS backups. No Relift account or cloud workout backup exists. Do not instruct a user to delete the app without warning of potential irreversible data loss.
5. Respond within applicable legal deadlines, not the initial reply target; record fulfillment or reasons for inability to fulfill, and retain only according to the approved schedule.

## Publication checklist

- [x] Record owner-confirmed GA4 and Crashlytics console settings (December 22); repeat or capture redacted evidence as needed for final sign-off.
- [x] Document owner-approved manual two-month active-mailbox cleanup and Zoho recovery/backup distinction.
- [ ] Confirm Josh's adoption, weekly reminder/backup owner, actual Zoho settings and access, synthetic email receipt/reply and deletion rehearsal, and necessary exceptions before publication.
- [ ] Record all remaining evidence above and counsel/operator approval. Replace draft and remaining unverified operator/retention details with factual disclosures; remove unshipped services from current-release claims, add accurate consent/withdrawal and third-party protections, effective date and any required additional disclosures.
- [x] Website PR #4 merged first. PR #3 is synchronized with main; recheck the privacy-only diff and verify integrated navigation before publication.
- [ ] On the actual integrated version, confirm 320/390/tablet/desktop, 200% text, keyboard and VoiceOver/iOS Safari; check home/support/policy links and visible focus.
- [ ] Remove draft notice and noindex only on approved effective policy; then merge/deploy. Verify logged-out HTTPS at `https://relift.fit/privacy.html` and website navigation.
- [ ] Verify real inbox receipt and reply, in-app policy link, App Store Connect privacy URL and accurate privacy labels, consent/delete instructions, and exact iOS release candidate. Keep #583 open until verified.

## Primary references

- [Apple App Review Guidelines — privacy](https://developer.apple.com/app-store/review/guidelines/#privacy)
- [App privacy details](https://developer.apple.com/app-store/app-privacy-details/)
- [Google Analytics data retention](https://support.google.com/analytics/answer/7667196)
- [Google Analytics terms](https://marketingplatform.google.com/about/analytics/terms/us/)
- [GA4 account sharing](https://support.google.com/analytics/answer/1011397)
- [GA4 granular location/device collection](https://support.google.com/analytics/answer/12002752)
- [Firebase Crash Insights and crash collection](https://firebase.google.com/docs/crashlytics/ios/customize-crash-reports)
- [Firebase privacy and security](https://firebase.google.com/support/privacy/)
- [Zoho privacy policy](https://www.zoho.com/privacy.html)
- [Zoho mail deletion and retention policy](https://www.zoho.com/mail/help/data-deletion-policy.html)
- [Zoho eDiscovery and retention configuration](https://www.zoho.com/mail/help/adminconsole/ediscovery-setup.html)
