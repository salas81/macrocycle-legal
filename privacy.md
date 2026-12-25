---
title: MacroCycle Privacy Policy
---

# MacroCycle Privacy Policy

**Effective date:** December 25, 2026

MacroCycle is a calorie and macro tracker for iPhone, made by Lorenzo Decaria, an independent developer ("I", "me"). This policy explains what the app does with your information. The short version:

- **What you eat, your body measurements, your goals and your Apple Health data stay on your iPhone.** MacroCycle has no account and no server of its own, and I can't see any of it.
- The app sends **anonymous usage statistics** (which screens and features are used, never what you eat) unless you turn them off.
- Subscriptions are handled by **Apple** and **RevenueCat** under an anonymous ID.
- If you post on the **feature requests** board, what you write is public, under an anonymous iCloud ID.
- No ads. No tracking across apps or websites. Your data is never sold.

## 1. Data that stays on your device

Everything you enter or log in MacroCycle is stored only in the app's storage on your iPhone:

- your food log, meals, saved meals and custom foods;
- your profile: sex, birthday, height, weight, target weight, goal, activity and training week;
- your calorie and macro targets and day types;
- foods the app has learned from your corrections.

None of this is uploaded to me or to anyone else. It is not synced to iCloud by MacroCycle. If you use iCloud Backup or a computer backup, Apple includes the app's data in your device backup like any other app.

**Meal photos, typed and spoken descriptions.** "Describe" and meal photo recognition run entirely on your iPhone using Apple's on-device models. Dictation uses Apple's on-device speech recognition. Photos, text and voice are processed in memory and never leave the device. Photos are not saved.

**Deleting your data.** Deleting the app deletes all of its data from your iPhone. You can also remove what the app has learned from your corrections in Settings › Forget learned foods.

## 2. Apple Health

With your permission, MacroCycle:

- **reads** your weight, height, biological sex and date of birth, to prefill your profile, keep your targets current and show your weight trend;
- **writes** the calories, protein, carbohydrates, fat and fiber you log, so they appear in the Health app.

Health access is optional; the app works without it. You can change it any time in the Health app or in iPhone Settings › Health › Data Access & Devices. Data read from Apple Health stays on your iPhone. It is never sent to me or to any third party, never used for advertising or analytics, and never sold.

## 3. Barcode lookups (Open Food Facts)

When you scan a barcode that isn't already saved on your iPhone, the app sends **only that barcode number** to [Open Food Facts](https://world.openfoodfacts.org), a free, open food database, to get the product's nutrition. Nothing else about you or your log is sent. Like any website, Open Food Facts receives your IP address with the request; see its [privacy policy](https://world.openfoodfacts.org/privacy).

## 4. Anonymous usage statistics (PostHog)

To learn which features are used and where the app is confusing, MacroCycle sends anonymous usage events to [PostHog](https://posthog.com), an analytics service, hosted in the United States.

**What is sent:** events such as "screen viewed", "food added (from search)", "paywall viewed" or "setting changed", with coarse categories only. Every event also carries the app version, the iOS major version, your plan (free, trial or Pro), whether Apple Intelligence is available, and whether the app was installed from the App Store or as a TestFlight beta. A random ID created on your iPhone groups events from the same install; it is not linked to your name, Apple ID, email or device identifiers.

**What is never sent:** food names, amounts, calories or macros, targets, weight, height, age, sex, goals, day types, anything you type or say, search queries, barcodes, Apple Health data, meal times, dates of logging, location or device name.

**Crash and error reports:** if the app crashes or hits an unexpected error, a report is sent the next time it opens, through the same service and under the same random ID. It contains the type of error, its message and where in MacroCycle's code it happened (a stack trace), with the app and iOS versions. It never contains your food log, profile or anything you typed. Reports are only sent while usage statistics are on.

The app does not record your screen, IP addresses are discarded by PostHog and not stored, and there are no user profiles.

**Turning it off:** Settings › Privacy › Share anonymous usage stats. When it's off, nothing is sent.

### Food-match sharing (optional, off by default)

If you turn on **Settings › Privacy › Also share food matches**, then each time you replace a suggestion in Describe and log the meal, the app sends which catalog food was suggested and which one you chose instead (for example "Orange juice, 100%" → "Orange, raw"). Your own custom or scanned foods are never named, and nothing you typed, no amounts and no other details are included. Each of these events has its own random ID, so they can't be linked to each other, to your install or to your usage statistics. I use them only to improve food matching in future versions. You can turn it off at any time.

## 5. Subscriptions (Apple and RevenueCat)

MacroCycle Pro is sold through Apple's App Store. Apple processes your payment; I never see your name, email, Apple ID or payment details.

To check whether your subscription is active, the app uses [RevenueCat](https://www.revenuecat.com), a subscription service. RevenueCat receives your App Store purchase records (which plan, when it started, renews or ended, and whether a free trial was used) under a random anonymous ID created by the app, along with technical details such as the app version, device model, iOS version, country/storefront and IP address, as needed to validate purchases. See RevenueCat's [privacy policy](https://www.revenuecat.com/privacy).

While anonymous usage statistics are on (section 4), the app also gives RevenueCat the random ID used for those statistics, and RevenueCat sends subscription events (trial started, converted, renewed, cancelled or refunded, with the plan and price) to PostHog under that ID. This lets me see, for example, how many people keep Pro after the trial, still without knowing who they are. When you turn usage statistics off, the app removes that ID from RevenueCat.

You can manage or cancel your subscription in iPhone Settings › your name › Subscriptions.

## 6. MacroCycle waitlist

If you choose to join the MacroCycle waitlist on the website, I collect your email address, your consent to receive launch updates, and the signup source (for example, the MacroCycle landing page). I use this information only to send MacroCycle launch and early-access updates. I do not add your app data, Apple Health data, food log, or other health information to the waitlist.

The website is hosted by Vercel, which processes the form submission, and the waitlist is stored in Notion. These providers process the information needed to operate the form on my behalf. I keep waitlist information until you unsubscribe, ask me to delete it, or it is no longer needed for launch communication. To unsubscribe or request deletion, contact me at [hi@lorenzodecaria.com](mailto:hi@lorenzodecaria.com).

## 7. Feature requests board

Settings › Help & feedback › Feature requests is a public board where you can suggest features, vote and comment. It's stored in the public database of MacroCycle's iCloud container (Apple CloudKit).

**What's public:** the requests and comments you post, when you posted them, and vote counts. Everyone using MacroCycle can read them. Don't include your name, contact details or health information.

**What identifies you:** posting, voting, commenting and reporting use your iCloud account, but the app and I only see a random ID that Apple creates for MacroCycle. It doesn't reveal your Apple ID, name or email. The same ID is attached to everything you post on the board, so posts by the same person can be recognized as such (that's how "Hide posts from this person" works). Reading the board doesn't need an account and sends nothing about you.

**Reports and hidden content:** if you report a post, the report (which post and the reason you chose) is visible only to you and me. Posts you report or people you hide are remembered on your iPhone only.

**Keeping and deleting:** posts stay until you delete them (your own requests and comments have a Delete option) or I remove them, for example after a report. Votes are removed when you take them back. To have everything you posted removed, email me.

Board content isn't linked to your usage statistics, purchases or anything else in this policy.

## 8. Contacting me and "Report wrong result"

If you email me, including through "Report wrong result", I receive what you choose to send: your email address and the message. "Report wrong result" prepares a draft in your own Mail app that you can read, edit or delete before sending; nothing is sent automatically. I use emails only to reply and to improve the app, and delete them when no longer needed.

## 9. Legal bases, retention and your rights

Where data protection laws such as the GDPR apply: data on your device is processed to provide the app you asked for; anonymous usage statistics and food-match sharing rely on my legitimate interest in improving the app, or on your consent for food-match sharing, and you can switch both off at any time; subscription data is needed to provide the subscription you bought.

- PostHog usage data is kept for up to 2 years, then deleted.
- RevenueCat keeps purchase records as long as needed to provide the subscription and meet legal and tax obligations.
- Emails are kept as long as needed to handle your message.
- Feature board posts are kept until deleted by you or me (section 7).

Depending on where you live, you may have the right to access, correct, delete or object to the processing of personal data, and to complain to a data protection authority. Because usage statistics are anonymous and not linked to you, I usually can't single out your events; turning statistics off stops any further collection. For anything else, contact me at the address below.

MacroCycle does not sell or share personal data for advertising, and does not use it to make automated decisions about you.

### California residents

Under the California Consumer Privacy Act, as amended by the CPRA, you have the right to know what personal information is collected about you, to request its deletion or correction, to opt out of its sale or sharing, to limit the use of sensitive personal information, and not to be discriminated against for using these rights.

- **Categories collected** in the last 12 months: internet or other electronic activity (anonymous usage events and crash and error reports, as described in section 4); commercial information (subscription status and purchase records, through RevenueCat, section 5); identifiers (random app-generated IDs and IP addresses received by service providers in the course of a request; PostHog discards IP addresses); content you post on the feature requests board (section 7); and, only if you turn on food-match sharing, which catalog foods you chose instead of a suggestion (section 4), which may be considered health-related information.
- **Sources:** the app on your iPhone.
- **Purposes:** providing the app and your subscription, and improving the app.
- **Disclosures:** only to the service providers named in this policy (PostHog, RevenueCat, Open Food Facts for barcode lookups, and Apple, including iCloud for the feature requests board), to provide those services.
- **Sale or sharing:** MacroCycle does not sell personal information or share it for cross-context behavioral advertising, and has not done so in the last 12 months. It does not knowingly sell or share the personal information of consumers under 16.
- **Sensitive personal information:** your health and body data stay on your iPhone and are not collected. The optional food-match events are used only to improve food matching.

To make a request, email [hi@lorenzodecaria.com](mailto:hi@lorenzodecaria.com). You may use an authorized agent. I'll reply within 45 days. Usage statistics aren't linked to names or accounts, so I usually can't find the events from a particular person; turning statistics off in the app stops any further collection.

## 10. Children

MacroCycle is not intended for children under 13 (or the minimum age in your country), and I don't knowingly collect data from them.

## 11. Changes

If this policy changes, I'll update it here and change the effective date. Significant changes will also be noted in the app's release notes.

## 12. Contact

Lorenzo Decaria
Email: [hi@lorenzodecaria.com](mailto:hi@lorenzodecaria.com)
