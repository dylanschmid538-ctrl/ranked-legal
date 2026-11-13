---
title: Privacy Policy
permalink: /privacy/
---

> **Other languages:** [العربية](ar/) · [Català](ca/) · [Čeština](cs/) · [Dansk](da/) · [Deutsch](de/) · [Ελληνικά](el/) · [Español](es/) · [Suomi](fi/) · [Français](fr/) · [עברית](he/) · [Hrvatski](hr/) · [Magyar](hu/) · [Bahasa Indonesia](id/) · [Italiano](it/) · [日本語](ja/) · [한국어](ko/) · [Bahasa Melayu](ms/) · [Nederlands](nl/) · [Norsk](no/) · [Polski](pl/) · [Português](pt/) · [Română](ro/) · [Русский](ru/) · [Slovenčina](sk/) · [Slovenščina](sl/) · [Svenska](sv/) · [ไทย](th/) · [Türkçe](tr/) · [Tiếng Việt](vi/) · [中文（简体）](zh-Hans/) · [中文（繁體）](zh-Hant/) · [Lietuvių](lt/) · [Latviešu](lv/)

# Privacy Policy · Calisthenics Skills – Ranked

**Last updated: 2026-11-13**

This policy describes what Ranked collects, where it goes, and what you can do about it.

Ranked is operated by **Monica Dede Schmid, Fluhmattstrasse 40, 6004 Luzern, Switzerland**,
contact **dylan.schmid538@gmail.com**. She is the controller for the processing described here.

---

## 1. The short version

**Your age, sex, height and bodyweight never leave your device.** The rank formula uses them on
your phone. They are not sent to us, and they are not sent to the analytics service. The same
applies to your body check-ins, photos, nutrition entries and the sleep data Ranked can show
from Apple Health (§2).

Five kinds of data can leave your device:

1. **Usage statistics**, only if you choose to share them during setup or later in Settings.
   Sharing is off unless you choose it, and you can withdraw your choice at any time.
2. **Purchase data**, so the App Store subscription can be verified. Apple handles the payment;
   we never see your payment details.
3. **Feedback and support messages**, only when you choose to send one. You may also give an email address or phone number with consent for a reply.
4. **YouTube (§3.4)**
5. **A product barcode**, only when you scan or enter one and the product is not already saved
   on your device (§3.5).

Ranked does not track you across other apps or websites and shows no advertising. It reads your
sleep duration from Apple Health only if you turn this on, and it writes nothing to Health (§2.1).

---

## 2. What stays on your device

Stored in the app's own database on your phone and never transmitted:

- Every workout, set, repetition, hold and added weight you log
- Your training plan, schedule, reminders and preferences
- Your body measurements as you entered them (age, sex, height, bodyweight)
- Your goal, including the starting and target body-fat level and activity level you chose
- Your body check-ins: date, weight and body-fat level, plus where that level came from (picked
  by you, "I don't know", or estimated from a photo and confirmed by you). The body-fat level is a
  coarse band such as "Lean", never a measured percentage.
- Your nutrition: meals and foods you log, meal plans, foods you save or scan (a scan is looked up as in §3.5),
  and supplements you track. Calorie and protein targets are calculated on your phone from your profile and goal.
- Your training notes

The app does not exclude this database from your device backup. If you use iCloud Backup or a
computer backup, your training, body check-in and nutrition data are part of that backup and come
back when you restore it — on Apple's terms, not ours.

Your name, profile photo, start (before) photo and progress photos are kept apart from that database, only
on this device: with iOS's strongest file protection (readable only while the device is unlocked),
excluded from iCloud and computer backups, and never synced or uploaded. A progress photo is
re-encoded when saved, so location and other metadata of the original are not kept. Because they
are not in a backup, these photos do not come back when you restore or move to a new device.

Deleting the app deletes all of this from the device. We cannot recover it, because we never had
it.

### 2.1 Apple Health (sleep, read only)

If you turn on **Show sleep**, Ranked asks iOS for permission to read one type of Apple Health
data: sleep analysis. It reads the time asleep for the last seven nights and shows last night's
sleep and a seven-night average. These values are only shown: Ranked does not save them, and does
not send them to us, to the analytics service or to anyone else. Ranked writes nothing to Apple
Health. While the switch is off, nothing is read. You can withdraw access at any time in the Health
app (Profile ▸ Apps ▸ Ranked).

### 2.2 Photo analysis on your device

If available on your device, Ranked can suggest a body-fat level from a photo of your upper body,
and recognise the foods on a photo of a meal. Both use Apple's on-device model (Apple Intelligence
on a supported device). The photo is analysed in your phone's memory and is not saved by this step,
and it is not sent to us or to any third party. You see the suggestion and decide: only the
body-fat level you confirm is saved (noted as estimated from a photo), and only the food entries
you confirm are saved, with calories taken from the app's food list. Whether these features are
offered depends on your app version and device.

---

## 3. What leaves your device

### 3.1 Usage statistics (PostHog)

We use **PostHog**, hosted in the **European Union**, to understand how the app is used. The app
sends it a fixed list of events:

- which setup step you reached, completed or went back from, and how long each took;
- what the initial assessment produced: how many skill lines and stages you claimed, which skill
  you chose as your goal, your starting rank and the rank of each of your six body regions;
- when the purchase screen was shown or dismissed, and when a purchase was started, completed or
  restored — with the product and offer it concerned; when the app later observes an active trial
  or paid subscription period, whether access is active or expired, the renewal choice, and
  whether a cancellation or billing issue was detected, with the product and whether it is a
  sandbox purchase (this is not a record of every charge, and it is not sent while the app is closed);
- when your rank changed, and which skill triggered it;
- when you cleared a stage — which skill, which stage, and whether it came from a logged set, a
  back-filled workout or a manual claim;
- which screens you open, and when a live workout starts, ends or is abandoned. These workout
  events include elapsed seconds, the number of logged sets, the number of distinct skills used,
  and whether this was your first completed live workout. They do not include individual exercise
  names, repetitions, holds, added weights or notes.

The PostHog software inside the app also attaches standard technical information to each event —
such as your device model, iOS version, app version, language and time zone. Like any internet service, PostHog receives the IP
address of the request; it may derive an approximate location (country or city) from it.

**What is not in there:** no name, no contact details from the feedback form, no Apple Account
identifier, no age, sex, height or bodyweight, and no individual workout entries.

**How events are grouped:** After you choose to share usage data, PostHog generates a persistent
random identifier on your device and groups events under it. If you also agree to link usage
with your trial and subscription, Ranked sends PostHog a stable, hashed reference derived from
RevenueCat's random installation identifier. This lets us relate product use to subscription
outcomes without sending a name, email address, Apple Account, purchase receipt or workout notes.
The reference is pseudonymous, not anonymous: events associated with it can still concern the
same person. Contact details from feedback are not passed to PostHog.

**Your choice:** Analytics is off by default. During setup, and once for existing athletes who
have not yet chosen, you can accept or decline sharing app activity and linking it to subscription
outcomes. You can later change usage sharing and the subscription link independently in
Settings ▸ Data & privacy. Turning off usage sharing stops new events and closes the analytics
connection; turning off only the subscription link stops new linked events. The choices are stored
on your device and survive app updates. Withdrawal does not automatically erase events already sent.

The app may also report the subscription phase, current access, renewal status and whether a cancellation or billing issue was detected. These observations are not proof of a charge and are only sent while analytics is enabled.

With your consent, usage events also record when you select a training plan and when you open a workout session. Plan selection includes only the number of training days per week and exercises; session opening includes only whether it is resumed, the entry source and the number of prescribed exercises. Full plan contents, schedules, individual exercises and workout notes stay on your device.

### 3.2 Purchases (Apple and RevenueCat)

Subscriptions are sold and billed by **Apple** through the App Store. We never see your payment
details, your Apple Account or your name.

To check whether your subscription is active, the app uses **RevenueCat**. RevenueCat receives the
App Store purchase record for your subscription — the product bought, when it started and when it
expires — together with standard technical information such as your iOS version and the app
version. It identifies your installation by a random identifier it generates itself and stores on
your device. We do not give RevenueCat your name, your email address or any other identity, and
because Ranked has no accounts, there is none to give.

When you tap **Restore Purchases**, the app asks Apple for the purchases made with the Apple
Account signed in on the device and passes the result to RevenueCat in the same way.

### 3.3 Feedback and support (Cloudflare and CloudKit)

If you choose to send feedback or a support request, Ranked sends the message, its category and source to a Cloudflare Worker. The Worker stores them in Apple's CloudKit public database using a private server key. You do not need to sign in to iCloud to send a message. The Cloudflare Worker uses the request's network address for a technical abuse limit; neither the raw address nor a hash of it is stored in the CloudKit feedback record. You may separately agree to include an email address or phone number so we can reply outside the app. Messages and contact details are not sent to PostHog or RevenueCat and are not tied to an app account. We process the message to answer your request and optional contact details with your consent. No fixed automatic deletion period is currently enforced for messages or contact details. You can request access or deletion by emailing **dylan.schmid538@gmail.com**.

### 3.4 Tutorial videos (YouTube)

Exercise pages show a local preview image. Only when you tap **Watch video** does Ranked load the embedded YouTube player. That request gives Google/YouTube your network address and browser/player request data, the fixed video ID, and an app referer identifying Ranked. Ranked does not add your name, body measurements, workout log, training plan, PostHog identifier or RevenueCat identifier. You can use the exercise without loading the video. The separate **Watch on YouTube** link leaves Ranked. [Google's privacy policy](https://policies.google.com/privacy) describes its processing and retention; Ranked cannot erase data held by YouTube.

### 3.5 Barcode lookup (Open Food Facts)

When you scan a barcode on food packaging or type one in, Ranked first looks among the foods saved
on your device. Only if the product is not there does the app send one request to **Open Food
Facts** (world.openfoodfacts.org), an open food database. The request contains the barcode number,
the product fields the app needs (name, nutrition values, serving size and unit) and a generic app
label with the app version. Like any internet request, it also gives Open Food Facts your network
address. It contains no identifier, no body data and nothing from your logs. The camera image used
for scanning is not sent. A product that is found is saved on your device, so scanning it again
needs no request. Open Food Facts' own privacy policy applies to its servers.

---

## 4. What Ranked does not do

- **No app accounts.** You never sign in. If you opt in, PostHog holds a pseudonymous
  usage profile; Ranked does not hold an account with your name or contact details.
- **No writing to Apple Health.** Ranked only reads sleep duration, only after you turn it on, and
  keeps none of it (§2.1).
- **No tracking across apps or websites**, no advertising identifier, no advertising inside the
  app, no data sold or given to data brokers.
- **No push server.** The reminders Ranked can send are scheduled locally on your phone; nothing
  about them leaves the device. You are asked before the first one is scheduled, and you can turn
  them off in iOS Settings at any time.

---

## 5. Legal basis (GDPR and Swiss revDSG)

| What | Basis |
|---|---|
| Purchases and subscription verification (§3.2) | Performance of a contract |
| Usage statistics (§3.1) | Your consent, which you can withdraw at any time in Settings, see §8 |
| Barcode lookup (§3.5) | Performance of a contract: the lookup you ask for |

**Two laws apply here, not one.** Ranked is operated from Switzerland, so the revised Swiss
Federal Act on Data Protection (**revDSG**, in force since September 2023) governs this
processing. The **GDPR** applies in addition wherever the app is used from the European Union
or the United Kingdom. Where the two differ, we follow the stricter one. Swiss residents have
the same core rights listed in §8 under Article 25 ff. revDSG.

---

## 6. Where the data is processed

- **PostHog** processes the usage statistics in the European Union.
- **RevenueCat, Inc.** is based in the United States and processes the purchase data described in
  §3.2 there.
- **Open Food Facts** receives barcode lookups (§3.5) on its own servers.

---

## 7. How long we keep it

Usage statistics are kept for as long as PostHog's retention for our plan applies. We do not
promise a fixed number of months, because PostHog does not let us set one — and a number nobody
can keep is worse in a privacy policy than none.

Purchase records are kept by RevenueCat for as long as the subscription and its history exist,
which is what verifying a subscription requires.

Everything on your device stays there until you delete the app.

---

## 8. Your rights

You can, at any time:

- **Withdraw analytics consent** in Settings ▸ Data & privacy. This stops new analytics events immediately
  without requiring a reason. You can instead turn off only the usage-to-subscription link; that
  stops new linked events while usage sharing remains on. Neither action cancels your subscription
  or automatically erases events already sent.
- **Delete local training data** in Settings ▸ Data & privacy ▸ *Delete local training data*, or delete the
  app. This removes the app's local records, including body check-ins, nutrition entries and your
  photos; it does not cancel your App Store subscription.
- **Ask us about data already sent to PostHog.** Ranked has no in-app user account, but the
  optional stable purchase reference can connect events to the same subscription. An approximate
  date or device model alone may not let us identify
  your profile reliably. Contact us and we will explain what we can identify and process any
  verifiable access, correction or deletion request. Do not email your Apple Account credentials.
- **Request a copy** of the data a service holds under your identifier, ask us to **correct** it,
  or ask us to **restrict** its processing while a request is being looked at.
- **Complain to a supervisory authority** in your country — in Switzerland the Federal Data
  Protection and Information Commissioner (FDPIC).

Write to **dylan.schmid538@gmail.com** for any of these.

---

## 9. Children

Ranked is for people aged **16 and over**. The app asks for your age during setup because the rank
formula depends on it, and it is not directed at anyone younger. We do not knowingly collect data
from anyone under 16.

---

## 10. Changes

The version published at this address is the current one, and the date at the top tells you when
it last changed. Earlier versions remain visible in the public history of the repository these
pages are published from, so you can see what changed and when.

---
