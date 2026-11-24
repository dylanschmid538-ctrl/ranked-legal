# Privacy policy 2.0 · inventory and open points (2026-11-24)

Internal, not published. Source of truth checked: app repo branch
`feat/redesign-onboarding-paywall-bau` at 2bc78ad9, Supabase functions read from git.

## What leaves the device in 2.0 (and where the policy says it)

| Datum | Recipient | Trigger | Retention (enforced) | Policy |
|---|---|---|---|---|
| Usage events, coarse setup answers (incl. `scan_path`, `health_connected`, `pledged`) | PostHog EU | analytics consent | PostHog plan default | §3.1 |
| Purchase record, RevenueCat app user ID, Customer Center actions/survey | RevenueCat (US) | app start, purchase, restore, Customer Center | RevenueCat | §3.2 |
| `subscription_support_action` categories | PostHog | consent + purchase link; survey reason only with `RANKED_SUBSCRIPTION_FEEDBACK_ENABLED` (false) | PostHog | §3.2 |
| Feedback message, optional contact | Cloudflare Worker -> CloudKit | user sends | none enforced | §3.3 |
| YouTube player request | Google | tap on video | Google | §3.4 |
| Barcode; product search words + `lc` | Open Food Facts | scan/type; "Search products" (max 10/min) | device cache 30 days / 500 products (Library/Caches) | §3.5 |
| Meal photo or description + locale | Supabase `food-scan` (Frankfurt) -> Anthropic | meal consent (`nutrition.photoConsentAnthropic`) | counters 30 d; anon user <= 91 d after last use | §3.6, §7 |
| Body photo + sex (`null` -> server sends "male") | Supabase `body-photo` (Frankfurt) -> Anthropic | per photo on consent page, age >= 18 | counters 30 d; anon user 90-91 d after creation | §3.7, §7 |

Not in the release build (flags off, so not in the policy): accounts / Sign in with Apple
(`FeatureFlags.accountEnabled`), referrals (DEBUG only), friends, `delete-account`,
`store-apple-token`, `referral-*` functions, AB-007, paywall placements. `food-photo` stays
deployed but the release app no longer calls it (only `food-photo-forget` on the wipe).

## Wording decisions taken without a lawyer

- Body fat estimate treated as health data (GDPR Art. 9(2)(a), revDSG sensitive data with
  explicit consent). Conservative: holds even if it is not health data.
- Consent for the body photo is the act of taking/choosing the photo on the consent page; there
  is no stored consent, so §8 says "decide on each body photo" instead of a withdrawal switch.
- Anthropic retention is not stated as a number ("governed by Anthropic's terms"), because the
  30-day figure in the 20.11 draft was never read in the original.
- The "male" default is disclosed in §3.7 because Claude does receive it.
- Controller named instead of a pronoun in every language.

## Open before publishing

1. Both feature switches are off at 2bc78ad9: `RANKED_BODY_PHOTO_ENABLED: false`,
   `RANKED_FOOD_PHOTO_ENABLED: false` (also gates the AI way of "Text"). Publish §3.6/§3.7 only
   with the build that turns them on, or the policy describes features the build does not have.
2. Legal basis for the US transfers (Anthropic, RevenueCat, Supabase Inc.): SCCs / DPF / Swiss-US
   DPF not stated anywhere in the policy. Not verified.
3. DPAs with Supabase and Anthropic confirmed? Not verified.
4. Is a body-fat percentage from a photo health data? Assumed yes (see above).
5. revDSG citation: Art. 6(7)(a) is the explicit-consent rule; the definition of sensitive data is
   Art. 5(c). A lawyer may want both cited.
6. The consent caption without sex ("Your photo goes to …") does not mention that the server tells
   Claude "male". App copy question.
7. `food-scan` deployment and its log fields not verified against the live project.
8. App Privacy label: Health & Fitness (body photo/estimate), Photos, User Content (meal
   descriptions), Search History (product search) to check in App Store Connect.
9. UI labels `nutrition.log.tile.photo`, `nutrition.log.tile.text`, `onb.health.connect` have no
   translation in any language; the policies quote them in English. Re-quote once translated.
10. Old body-fat "I don't know" labels in §2 of some translations differ from the app string
    (da, ms, id, ja, ko, he, nl, no, sv, zh-Hans); cosmetic.
