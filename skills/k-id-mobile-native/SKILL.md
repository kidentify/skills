---
name: k-id-mobile-native
description: "Companion skill for iOS, Android, and Unity k-ID CDK integrations. Reads platform age signals (Apple Age Range Service, Google Play Age Signals) and sends them as platformAgeSignal on /age-gate/get-requirements, /age-gate/check, and /session/upgrade, where a verified signal can skip the age gate or satisfy Adaptive Access without a check. Opens every k-ID hosted URL (age assurance challenge, parental consent, widgets) in a system browser: Android Custom Tabs or iOS ASWebAuthenticationSession (SFSafariViewController also OK), not WebView / WKWebView, which lack WebAuthn and so hide AgeKeys. Uses redirect URLs (options.playerAgeAssurance.redirectUrl on /age-gate/check, options.redirectUrl on /session/upgrade and widgets) as deep-link returns, then confirms results on the server. Use for native apps, App Store age-assurance laws, Google Play age signals, Unity, missing AgeKeys, or results that never return to the app. Not for browser-only web."
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Mobile and Native

Native apps (iOS, Android, Unity) differ from the web in three ways
that matter to k-ID: the OS and store can supply an age signal, hosted
k-ID pages must open in a system browser rather than an iframe, and
results come back through a deep link. This skill covers all three on
top of the CDK feature skills.

## When to use

Use this skill when the user is:

- Building a k-ID integration in a native iOS (Swift / SwiftUI),
  Android (Kotlin / Compose), or Unity app.
- Reading Apple or Google Play age signals before the age gate, or
  sending them to k-ID.
- Choosing how to open a k-ID URL on mobile (Custom Tabs, WebView,
  `ASWebAuthenticationSession`, `SFSafariViewController`, `WKWebView`).
- Diagnosing missing AgeKeys ("the AgeKey option never appears").
- Wiring a deep-link return from an age check, a parental consent flow,
  or a third-party verification app.

## Core steps

### 1. Read the platform age signal early

| Platform | Source | Shape you send |
|---|---|---|
| iOS | [Age Range Service](https://developer.apple.com/documentation/declaredagerange/agerangeservice) (Declared Age Range) | `ageLow` + `ageHigh` + `declarationType` |
| Android | [Play Age Signals API](https://developer.android.com/google/play/age-signals/use-age-signals-api) | `ageLow` + `ageHigh` + `declarationType` (from `ageRangeSource`) |
| Xbox | Platform account | `category` (`child`, `teen`, `adult`) |
| Meta Horizon | Platform account | `category` (`CH`, `TN`, `AD`) |

Read it at launch or the first protected screen, before rendering the
age gate. Don't cache it across sessions; users and parents can change
it.

Reference: [Platform age signals](https://docs.k-id.com/cdk/age-signals/overview),
[Platform signal details](https://docs.k-id.com/cdk/age-signals/platform-details).

### 2. Send the signal to your server, which sends it to k-ID

The app sends the raw signal to **your** server. Your server builds
`platformAgeSignal` and calls k-ID. Never put the API key in the
binary.

```json
{
  "name": "apple-ios",
  "ageLow": 18,
  "ageHigh": 25,
  "declarationType": "confirmed"
}
```

- `name`: `apple-ios`, `google-play`, `xbox`, `meta-horizon`, or `k-id`.
- Either `category` **or** `ageLow` + `ageHigh`, never both. Apple and
  Google take ranges only (a category returns `400`).
- `POST /age-gate/get-platform-age-range` is only for converting a
  **category** signal into a range. Apple and Google signals don't
  need it.

Where it goes:

1. **`GET /age-gate/get-requirements`** as query parameters
   (`platformName`, `platformAgeLow`, `platformAgeHigh`,
   `platformCategory`, `platformDeclarationType`). A verified adult
   signal can return `shouldDisplay: false`, so you skip the gate UI.
2. **`POST /age-gate/check`** as `platformAgeSignal`, always, even when
   the gate UI was skipped. A verified signal at or above a
   product-level trigger age skips the age assurance challenge and
   records `ageVerification` on the session.
3. **`POST /session/upgrade`** as `platformAgeSignal`. A verified signal
   at or above a permission's `verifiedAgeThreshold` unlocks it without
   a challenge.

### 3. Let k-ID decide whether a signal is verified

k-ID treats a signal as verified only for specific declaration types:

| Platform | Verified `declarationType` values |
|---|---|
| `apple-ios` | `confirmed` (and the older `paymentChecked`, `governmentIDChecked`, `guardianPaymentChecked`, `guardianGovernmentIDChecked`) |
| `google-play` | `TIER_C`, `TIER_D` (and the legacy `VERIFIED`, `SUPERVISED`) |
| `xbox`, `meta-horizon` | None; never verified for age assurance |

Pass the platform's value through unchanged. Never rewrite a
self-declared type (`selfDeclared`, `guardianDeclared`, `TIER_A`,
`TIER_B`) into a verified one. A signal never verifies above the age
the user declared; if you also send a lower `dateOfBirth` or `age`,
k-ID uses the lower one.

### 4. Open k-ID URLs in a system browser

Every hosted k-ID URL (`challenge.url` for age assurance or parental
consent, and every widget URL) opens in a surface with **WebAuthn**.
WebAuthn is what lets users create and use **AgeKeys**, k-ID's reusable
FIDO-based age credentials.

| Platform | Use | Also fine | Avoid |
|---|---|---|---|
| Android | **Custom Tabs** (`CustomTabsIntent`) | none | `WebView`; Trusted Web Activity (falls back to Custom Tabs anyway) |
| iOS | **`ASWebAuthenticationSession`** | `SFSafariViewController` | `WKWebView` |
| Unity | A plugin that opens Custom Tabs / `ASWebAuthenticationSession` | none | The embedded Unity WebView |
| Consoles / TV | A QR code of the URL for the user's phone | none | An on-device browser without camera access |

`WebView` and `WKWebView` don't support WebAuthn: users can't see or
create AgeKeys there. If an app truly must use one, document the gap,
listen for DOM messages as the fallback result signal, and, when the
product uses Privately for facial age estimation, allow cookies
(including third-party) and persistent storage so the scan's bot
check can run. See the
[Mobile apps quick start](https://docs.k-id.com/get-started/quickstart-guides/mobile-apps).

Also avoid handing the URL to the external browser
(`UIApplication.open`, a generic `ACTION_VIEW` intent). It leaves the
app and doesn't reliably return.

### 5. Pass the right redirect URL for each entry point

A system browser can't post DOM messages to the app, so results come
back through a deep link. The field differs by call:

| Call | Redirect field |
|---|---|
| `POST /age-gate/check` (product-level age assurance) | `options.playerAgeAssurance.redirectUrl` |
| `POST /session/upgrade` (feature-level age assurance) | `options.redirectUrl` |
| `POST /widget/generate-*-url` | `options.redirectUrl` |

Custom schemes (`myapp://kid/return`) and `https` universal / app links
both work; unsafe schemes are rejected and no redirect happens. For age
assurance challenges, k-ID appends `challengeId`, `productId`,
`sessionId` (on `PASS` only), `status`, and `type`, and keeps any query
parameters already on your URL.

Wire it up:

1. Register the deep link: an `apple-app-site-association` universal
   link or a `CFBundleURLTypes` scheme on iOS; an intent filter
   (`android:autoVerify="true"` for `https`) on Android; the plugin's
   handler on Unity.
2. Your server includes the redirect URL when it calls k-ID.
3. On return, the app asks your server for the result. The server
   confirms with the `Challenge.StateChange` webhook or
   `/challenge/get-status`, then reads `/session/get`.

The deep link is a hint to refresh, never proof. Don't unlock from
`status=PASS` in a URL.

### 6. Present the session correctly

- **iOS**: start `ASWebAuthenticationSession` with a
  `callbackURLScheme` that matches your redirect scheme, set a
  `presentationContextProvider`, and hold a strong reference until the
  callback fires. A deallocated session cancels silently ("nothing
  happens when I tap Verify").
- **Android**: launch `CustomTabsIntent` from the activity and let the
  intent filter bring the user back to it.
- Treat the deep link, a server poll, and app foreground as three
  signals; act on the first and ignore the rest (idempotency guard).

### 7. Refresh on foreground

On `scenePhase == .active` / `applicationDidBecomeActive` (iOS) or
`onResume` (Android), ask your server for the session. Users switch to
a banking or ID app mid-check, or to a parent's phone for consent.

## Gotchas

- **No `WebView` / `WKWebView` for k-ID URLs.** No WebAuthn means no
  AgeKeys, and third-party verification apps can't hand back to them.
- **"The AgeKey option never appears"** is almost always the surface.
  Switch to Custom Tabs or `ASWebAuthenticationSession` first.
- **The field is `platformAgeSignal`.** There's no `platformSignal`,
  `trustLevel`, or `HIGH` / `LOW` trust value; k-ID derives trust from
  `name` and `declarationType`.
- **Apple and Google send ranges, not categories.** A category for
  `apple-ios` or `google-play` returns `400`.
- **Never upgrade a declaration type.** Passing `selfDeclared` as
  `confirmed` misrepresents the user's age assurance.
- **Always call `/age-gate/check`**, even when `shouldDisplay` is
  `false`. It creates the session.
- **The redirect field differs by call.** Product-level age assurance
  uses `options.playerAgeAssurance.redirectUrl`; upgrades and widgets
  use `options.redirectUrl`.
- **Deep links are hints.** Confirm on the server before unlocking.
- **No API key in the binary.** Every k-ID call, including URL
  generation, goes through your server. See
  [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).
- **Hold `ASWebAuthenticationSession` strongly.** Otherwise the flow
  cancels without a callback.
- **App store age laws.** Where a law requires apps to use the store's
  age signal (several US states have passed App Store age-assurance
  laws), collect and send it whenever the platform provides one; confirm
  your obligations with counsel.

## Defaults

- iOS: `ASWebAuthenticationSession` for every k-ID URL;
  `SFSafariViewController` when a Safari-like UI is preferred.
- Android: Custom Tabs for every k-ID URL.
- Unity: a plugin bridging to Custom Tabs / `ASWebAuthenticationSession`,
  with server polling as backup.
- Results: redirect deep link → your server → `Challenge.StateChange`
  or `/challenge/get-status` → `/session/get`.
- Platform signal: read at launch; sent on `get-requirements`, `check`,
  and `upgrade`.
- Foreground: always refresh through your server.

## Validation step

1. On a device with an age signal (an Apple account with an age range;
   a Play account with age signals), the signal is read before the gate,
   and a verified adult signal skips the gate UI.
2. The age check or consent flow opens in `ASWebAuthenticationSession`
   (iOS) or Custom Tabs (Android), not a WebView.
3. On a passkey-capable device, AgeKeys appear as an option inside the
   check.
4. Finishing returns to the app through the deep link with `challengeId`
   and `status`, and the app shows the unlocked state only after the
   server confirms.
5. Backgrounding mid-check and returning refreshes state on foreground.
6. The compiled binary contains no k-ID API key.

## Next steps

- Age gate and `platformAgeSignal` → [`k-id-age-gate`](../k-id-age-gate/SKILL.md).
- Adaptive Access checks → [`k-id-age-verification`](../k-id-age-verification/SKILL.md).
- Parental consent → [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md).
- Server routes and key placement → [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).
- Webhook-confirmed results → [`k-id-webhooks`](../k-id-webhooks/SKILL.md).

Canonical references:
- [Mobile apps quick start](https://docs.k-id.com/get-started/quickstart-guides/mobile-apps)
- [Platform age signals](https://docs.k-id.com/cdk/age-signals/overview)
- [Platform signal details](https://docs.k-id.com/cdk/age-signals/platform-details)
- [`POST /age-gate/check`](https://docs.k-id.com/api/endpoints/check-age-gate)
- [`POST /session/upgrade`](https://docs.k-id.com/api/endpoints/upgrade-session)
