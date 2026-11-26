# Privacy policy 2.0 · inventory and open points (2026-11-26)

Internal, not published. Source of truth checked: app repo branch
`feat/redesign-onboarding-paywall-bau` at 0b00ea1e (was 2bc78ad9 on 2026-11-24), Supabase
functions and migrations read from git. Migrations are unchanged since 2bc78ad9.

## What leaves the device in 2.0 (and where the policy says it)

| Datum | Recipient | Trigger | Retention (enforced) | Policy |
|---|---|---|---|---|
| Usage events, coarse setup answers (incl. `scan_path`, `health_connected`, `pledged`, `acquisition_source`) | PostHog EU | analytics consent | PostHog plan default | §3.1 |
| `acquisition_source` (9 fixed values) on the step event and stamped on every later event | PostHog EU | analytics consent; answer stored in UserDefaults `ranked.onboarding.acquisitionSource` | PostHog; device answer removed by local data deletion | §3.1 |
| Purchase record, RevenueCat app user ID, Customer Center actions/survey | RevenueCat (US) | app start, purchase, restore, Customer Center | RevenueCat | §3.2 |
| `subscription_support_action` categories | PostHog | consent + purchase link; survey reason only with `RANKED_SUBSCRIPTION_FEEDBACK_ENABLED` (false) | PostHog | §3.2 |
| Feedback message, optional contact | Cloudflare Worker -> CloudKit | user sends | none enforced | §3.3 |
| YouTube player request | Google | tap on video tile (exercise pages) or on the drawing (setup strength questions) | Google | §3.4 |
| Barcode; product search words + `lc` | Open Food Facts | scan/type; "Search products" (max 10/min) | device cache 30 days / 500 products (Library/Caches) | §3.5 |
| Meal photo or description + locale | Supabase `food-scan` (Frankfurt) -> Anthropic | meal consent (`nutrition.photoConsentAnthropic`) | counters 30 d; anon user <= 91 d after last use | §3.6, §7 |
| Body check: front photo + optional back photo (1,200 px) + sex (`null` -> server sends "male") | Supabase `body-photo` (Frankfurt) -> Anthropic | setup page or in-app check; age >= 18; in-app consent once (`bodyScan.aiConsent` or an existing scan) | counters 30 d; anon user 90-91 d after creation; 5 checks/user/day, 300/day global | §3.7, §7 |

Stays on the device, new in 2.0: body check results (`BodyScanStore`, folder `PrivateBodyScans`:
estimate, range, band, strengths, focus, sex, had-back flag, photo IDs, training rank, Power
Level), complete file protection, excluded from backup; kept body check photos in
`ProgressPhotoStore` (same protection), only after "Keep photo"; a `BodyCheckInRecord` with source
`photoEstimate` in the SwiftData store (backed up). Pose/light check with Vision on the device.
Body check reminder `body-scan-due`: local, 28 days after the newest scan, only if notifications
are already allowed, text without body values. 24-hour offer reminder (`AbandonmentNudge`,
5 minutes after leaving the paywall): local, only if notifications are allowed; covered by the
generic "No push server" bullet in §4 (the policy does not list notifications one by one).

Not in the release build (flags off, so not in the policy): accounts / Sign in with Apple
(`FeatureFlags.accountEnabled`), referrals (DEBUG only), friends, `delete-account`,
`store-apple-token`, `referral-*` functions, AB-007, paywall placements. `food-photo` stays
deployed but the release app no longer calls it (only `food-photo-forget` on the wipe).

## Wording decisions taken without a lawyer

- Body fat estimate, strengths and focus areas treated as health data (GDPR Art. 9(2)(a),
  revDSG sensitive data with explicit consent). Conservative: holds even if it is not health data.
- Consent for the body check: in setup, taking or choosing the photos on the page; in the app,
  "Continue" on the consent sheet before the first check (stored in UserDefaults, skipped when a
  setup scan exists) plus taking or choosing the photos of each check. §8 says "decide on each
  body check" and names local data deletion as the way to remove the stored agreement, because
  there is no switch for it.
- Anthropic retention is not stated as a number ("governed by Anthropic's terms"), because the
  30-day figure was never read in the original. Kept on 2026-11-26 for consistency.
- The model version (`claude-sonnet-5-5`) is not named in the policy, only "Claude": a version
  name would go stale with every model change and is not a data-protection fact.
- The "male" default is disclosed in §3.7 because Claude does receive it.
- `acquisition_source` described as "sent only as part of events, not set on a profile", because
  the code deliberately does not use `$set`/`register`.
- Prompt caching in `food-scan` (fixed instruction only, no user data) is mentioned only in the
  log list of §3.6, as cached tokens.
- Untranslated app labels are quoted in English in the 32 other languages, with a short gloss
  where a file already glossed untranslated labels.
- Controller named instead of a pronoun in every language.

## Open before publishing

1. Both feature switches are still off at 0b00ea1e: `RANKED_BODY_PHOTO_ENABLED: false`,
   `RANKED_FOOD_PHOTO_ENABLED: false` (also gates the AI way of "Text"). Publish §3.6/§3.7 only
   with the build that turns them on, or the policy describes features the build does not have.
   §3.1 (`acquisition_source`) and §3.4 (YouTube in setup) are live regardless of the switches.
2. `body-photo` with back photo and regions (24.11.2026) and the food-scan cache logging
   (25.11.2026) are not deployed yet; the policy describes the code, not the live functions.
3. Legal basis for the US transfers (Anthropic, RevenueCat, Supabase Inc.): SCCs / DPF / Swiss-US
   DPF not stated anywhere in the policy. Not verified.
4. DPAs with Supabase and Anthropic confirmed? Not verified.
5. Is a body-fat percentage plus strengths/focus areas from a photo health data? Assumed yes.
6. revDSG citation: Art. 6(7)(a) is the explicit-consent rule; the definition of sensitive data is
   Art. 5(c). A lawyer may want both cited.
7. Consent for the in-app body check is stored once and has no withdrawal switch (only local data
   deletion). Art. 7(3) GDPR wants withdrawal as easy as giving. Lawyer / app decision: add a
   switch in Settings, or ask before every check.
8. Consent vs agreement: §5 counts "Continue" as part of the explicit consent, §3.7/§8 call it an
   agreement and treat taking the photos as the consent per check. Lawyer to confirm which act is
   the explicit consent.
9. The body check consent texts (`onb.bodyScan.consent.*`, `bodyScan.app.consent.*`) and every
   `bodyScan.*` label exist only in en and de. In the 32 other languages the app shows English, so
   users consent to health-data processing in the USA through an English sentence. Translate these
   strings before the body check ships, then re-quote them in the policies.
10. Name collision: the app's key "Body check-in" is "Körper-Check" in German (and similar in el,
    ru, hr, ro, hu …), the same name the new feature uses. The policies keep "body check-in" and
    "body check" apart; the app does not. App copy question.
11. The consent caption without sex ("Your photos go to …") does not mention that the server tells
    Claude "male". App copy question.
12. `food-scan` and `body-photo` deployments and their log fields not verified against the live
    project.
13. App Privacy label: Health & Fitness (body check estimate and regions), Photos, User Content
    (meal descriptions), Search History (product search), and now "Other Usage Data" / marketing
    attribution for `acquisition_source` — check in App Store Connect.
14. UI labels `nutrition.log.tile.photo`, `nutrition.log.tile.text`, `onb.health.connect` and the
    new `bodyScan.*` / `onb.source.*` labels have no translation in most languages; the policies
    quote them in English. Re-quote once translated.
15. ar/he embed English quotes inside RTL text; check the rendered pages for bidi order.
16. Old body-fat "I don't know" labels in §2 of some translations differ from the app string
    (da, ms, id, ja, ko, he, nl, no, sv, zh-Hans); cosmetic. Also pre-existing, unchanged: es/it
    translate the sent sex values while fr/pt quote "male"/"female"; a grammar slip in cs §3.1.
