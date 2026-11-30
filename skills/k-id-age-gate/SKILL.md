---
name: k-id-age-gate
description: "Implements the k-ID age gate, the entry point of every CDK integration, for every regime (COPPA, GDPR-Kids, UK AADC, UK OSA, Brazil ECA Digital, Australia Online Safety). Pattern A (default) builds a custom UI and calls /age-gate/get-requirements then /age-gate/check from the server; Pattern B uses the k-ID age gate or end-to-end widget. Covers server-side jurisdiction detection, platform age signals (platformAgeSignal), a null-initial age input, sending exactly one of dateOfBirth / age / kuid, and every /age-gate/check outcome: PASS, PASS_WITH_CHALLENGE, PROHIBITED with prohibitedReason, CHALLENGE_PARENTAL_CONSENT, and CHALLENGE_AGE_GATE_AGE_ASSURANCE from product-level Adaptive Access. Use when adding or debugging the gate, EVEN IF the user says COPPA, OSA, or \"age verification\" but means the first age check. Not for feature-level age assurance (k-id-age-verification) or the consent screen (k-id-consent-and-challenges)."
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Age Gate

The age gate is the entry point of every k-ID CDK integration. It turns
an unidentified visitor into a session, a pending challenge, or a
refusal by calling `/age-gate/check`. Get it wrong and the product is
non-compliant before any other feature work matters.

One age gate covers every jurisdiction k-ID supports. Jurisdictional
behavior, including whether a user must prove their age at entry, comes
from Compliance Studio, not from branching in client code.

## When to use

Use this skill when the user is:

- Building or fixing the age gate UI and its submit action.
- Calling `/age-gate/get-requirements` or `/age-gate/check`.
- Embedding the k-ID age gate or end-to-end widget.
- Passing platform age signals (iOS, Google Play, Xbox, Meta Horizon,
  k-ID) before or with the gate.
- Detecting jurisdiction for the gate.
- Handling each `/age-gate/check` outcome, including the product-level
  age assurance challenge.

After the gate:

- `CHALLENGE_PARENTAL_CONSENT` or `PASS_WITH_CHALLENGE` →
  [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md).
- `CHALLENGE_AGE_GATE_AGE_ASSURANCE` →
  [`k-id-age-verification`](../k-id-age-verification/SKILL.md).
- `PASS` → [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md).

## Two approaches: custom UX or widget

### Pattern A: custom age gate (the default)

Build the UI yourself and call
[`GET /age-gate/get-requirements`](https://docs.k-id.com/api/endpoints/get-age-gate-requirements)
and
[`POST /age-gate/check`](https://docs.k-id.com/api/endpoints/check-age-gate)
from your server. The product owns the input, copy, and branching, so
the gate matches the rest of the product and works where iframes
aren't practical (Unity, consoles, native desktop). This is the default
for production integrations.

### Pattern B: k-ID widget (fast-path fallback)

Call
[`POST /widget/generate-age-gate-url`](https://docs.k-id.com/api/endpoints/generate-age-gate-url)
from your server and embed the URL. The widget collects age with the
market's approved methods, starts parental consent when needed, runs
product-level age assurance when it applies, and reports
`Widget.AgeGate.Result`. For age gate, consent, data notices,
permissions, and parental preferences in one flow, use
[`POST /widget/generate-e2e-url`](https://docs.k-id.com/api/endpoints/generate-e-2-eurl).

Choose the widget when the integration must be small and fast to ship:
proofs of concept, internal tools, early-stage games.

## Custom core steps (Pattern A)

Steps 1–5 are prescriptive. Step 6 is UI you can adapt.

### 1. Resolve jurisdiction on the server

- **Primary**: IP-based detection on your server (Cloudflare headers,
  MaxMind, or equivalent), to an ISO 3166-1 country or ISO 3166-2
  subdivision code such as `US-CA`.
- **Fallback**: `Intl.DateTimeFormat().resolvedOptions().timeZone`
  mapped to a country. Timezone alone is easy to spoof and can't
  resolve subdivisions.
- Persist the jurisdiction with the user; every later call needs it.

Reference: [Jurisdictions](https://docs.k-id.com/concepts/jurisdictions).

### 2. Ask what to show: `/age-gate/get-requirements`

```http
GET /api/v1/age-gate/get-requirements?jurisdiction=US-CA
Authorization: Bearer <server-only API key>
```

| Field | Use |
|---|---|
| `shouldDisplay` | `false` means skip the gate (for example, a verified adult platform signal) |
| `approvedAgeCollectionMethods` | Which age inputs the market allows |
| `minimumAge`, `digitalConsentAge`, `civilAge` | Copy and UI bounds only; k-ID still decides |
| `permissions` | Permissions with a `verifiedAgeThreshold` in this market |
| `ageAssuranceRequired` | Reporting value only; it does **not** predict an age assurance challenge |

If the app has a platform age signal, send it here too as query
parameters (`platformName`, `platformAgeLow`, `platformAgeHigh`,
`platformCategory`, `platformDeclarationType`,
`platformVerificationId`) so a verified adult signal can turn
`shouldDisplay` off.

Even when `shouldDisplay` is `false`, call `/age-gate/check` to create
the session. With no platform signal to send, docs recommend `age: 1`
as the conservative fallback.

### 3. Render the age input: null-initial

The most important rule of a k-ID integration:

```tsx
const [age, setAge] = useState<number | null>(null);
const [hasInteracted, setHasInteracted] = useState(false);

const displayAge = age === null ? '—' : age >= 35 ? '35+' : String(age);

<button disabled={age === null || !hasInteracted} onClick={onSubmit}>
  Continue
</button>
```

The age starts as `null`, never `0`, `18`, or any other number. The
user must actively set a value before submit enables. A pre-filled
adult age turns the gate into a formality. Use an input the market's
`approvedAgeCollectionMethods` allows; a slider or a date-of-birth
picker are both fine.

### 4. Call `/age-gate/check` with exactly one age input

Build the body on the server. Send **exactly one** of `dateOfBirth`
(`YYYY`, `YYYY-MM`, or `YYYY-MM-DD`), `age`, or `kuid`. None, or more
than one, is a `400`. A `platformAgeSignal` can go alone or alongside
one of them.

```http
POST /api/v1/age-gate/check
Authorization: Bearer <server-only API key>
Content-Type: application/json

{
  "jurisdiction": "US-CA",
  "dateOfBirth": "2012-06-15",
  "platformAgeSignal": { "name": "apple-ios", "ageLow": 13, "ageHigh": 15, "declarationType": "confirmed" },
  "options": {
    "playerAgeAssurance": { "redirectUrl": "https://mygame.com/age-gate/return" }
  }
}
```

- `platformAgeSignal` takes either `category` or both `ageLow` and
  `ageHigh`, never both. See
  [Platform age signals](https://docs.k-id.com/cdk/age-signals/overview)
  and [`k-id-mobile-native`](../k-id-mobile-native/SKILL.md).
- A platform signal younger than the claimed age can return `400`
  `AGE_CONFLICT` when the product has conflict checks on.
- `options.playerAgeAssurance.redirectUrl` is only used when the
  response is a product-level age assurance challenge that opens
  outside an iframe (mobile system browser, top-level redirect).

### 5. Handle every outcome

Branch on `status`, then on `challenge.type`:

| Response | Meaning | Next action |
|---|---|---|
| `PASS` + `session` | The user may enter | Store `session.sessionId` server-side against the app user; render from `session.permissions` |
| `PASS_WITH_CHALLENGE` + `session` + `challenge` | The user may enter with the session's current permissions; a parental consent challenge is open | Store both; render the app and the consent prompt (`k-id-consent-and-challenges`) |
| `CHALLENGE` + `CHALLENGE_PARENTAL_CONSENT` | A trusted adult must consent first; no session | Store `challengeId`; show the consent screen (`k-id-consent-and-challenges`) |
| `CHALLENGE` + `CHALLENGE_AGE_GATE_AGE_ASSURANCE` | Product-level Adaptive Access: the user must prove their age; no session, no OTP | Store `challengeId`; present `challenge.url` to the user (`k-id-age-verification`) |
| `PROHIBITED` | The user may not enter | Block; `prohibitedReason` says why (`BELOW_MINIMUM_AGE` with `minimumAge`, `JURISDICTION_UNAVAILABLE`, `PROHIBITED_IN_JURISDICTION`) |

**Never synthesize a session ID.** With no `session.sessionId`, the
state is "pending challenge". A fake ID like `local-${Date.now()}`
propagates to privileged endpoints and fails everywhere.

When an age assurance challenge passes, the session comes from the
challenge (`Challenge.StateChange` or `/challenge/get-status`), and it
reflects the **verified** age, not the claimed one.

### 6. Persist the entered age with the pending state

Keep the user's entered age (or date of birth) and jurisdiction
server-side alongside any pending `challengeId`. Recovery paths need
them: an expired consent challenge, or a consent pass that arrives
without a `sessionId`, means calling `/age-gate/check` again with the
same input.

## Widget core steps (Pattern B)

### 1. Generate the URL on the server

```http
POST /api/v1/widget/generate-age-gate-url
Authorization: Bearer <server-only API key>
Content-Type: application/json

{
  "jurisdiction": "US-CA",
  "options": { "redirectUrl": "https://yourapp.example/agegate/callback" }
}
```

`kuid` (an existing k-ID user) and `platformAgeSignal` are optional.
Without `redirectUrl` the widget runs inside the iframe and reports
through DOM events. Generate a fresh URL each time the user reaches the
gate.

### 2. Embed it

```html
<iframe
  src="AGE_GATE_URL"
  allow="camera;payment;publickey-credentials-get;publickey-credentials-create">
</iframe>
```

The `allow` list matters: the widget can run product-level age
assurance (facial age estimation, ID scan, AgeKeys) inside the flow.
On mobile, open the URL in a system browser instead; see
[`k-id-mobile-native`](../k-id-mobile-native/SKILL.md).

### 3. Listen for events, then confirm on the server

| Event | Meaning | Next action |
|---|---|---|
| `Widget.AgeGate.Result` with `sessionId` | The flow finished with a session, including after a product-level age check | Send the `sessionId` to your server; it calls `/session/get` before trusting it |
| `Widget.AgeGate.Result` with a `challengeId` | Parental consent is open | Poll from the top level of the app (`k-id-consent-and-challenges`), or use the end-to-end widget to keep consent inline |
| `Widget.AgeGate.Challenge` | A challenge is pending mid-flow | Keep the iframe open; wait for `Result` |

Check `event.origin` ends with `.k-id.com` before reading an event.
See [DOM events](https://docs.k-id.com/events/dom-events/overview).

## Gotchas

### Both patterns

- **Default to custom UI.** Pick the widget only when speed of
  integration outweighs visual fit.
- **Don't render both.** A widget plus a fallback slider collect age
  differently and produce mismatched sessions.
- **Never call k-ID from the browser.** The API key is server-only.
  See [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).
- **Don't decide in code who must verify.** Product-level age
  assurance is a Compliance Studio setting with a trigger age per
  market. The response tells you; branch on `challenge.type`.
- **`ageAssuranceRequired` isn't a prediction.** It doesn't tell you
  whether `/age-gate/check` will return `CHALLENGE_AGE_GATE_AGE_ASSURANCE`.

### Custom only

- **`useState<number | null>(null)`, never `useState(18)`.** A default
  adult age defeats the gate.
- **Exactly one of `dateOfBirth`, `age`, `kuid`.** More than one, or
  none, is a `400`.
- **The field is `platformAgeSignal`**, with `name` (`apple-ios`,
  `google-play`, `xbox`, `meta-horizon`, `k-id`) and either `category`
  or `ageLow` + `ageHigh`. Apple and Google take ranges only; Xbox,
  Meta Horizon, and k-ID take categories.
- **Show the right screen for the challenge type.** The trusted-adult
  screen (QR, OTP, email) is for `CHALLENGE_PARENTAL_CONSENT` only.
  `CHALLENGE_AGE_GATE_AGE_ASSURANCE` has no OTP; the user verifies at
  `challenge.url`.
- **Product-level sessions don't announce themselves.** No
  `Session.Created` webhook fires; the `sessionId` arrives on
  `Challenge.StateChange` or `/challenge/get-status`.
- **Read `prohibitedReason` for copy.** "Not available in your region"
  and "You're too young" are different messages.
- **Jurisdiction is detected server-side**, IP first, timezone as
  fallback. Default to `US` only when both fail.
- **Cap the displayed age at "35+".** Showing exact adult ages adds
  nothing.

## Defaults

When the user asks for a "standard k-ID age gate", build Pattern A:

- Call `/age-gate/get-requirements` first; respect `shouldDisplay`.
- Slider 1–99, step 1, or a date-of-birth picker, per
  `approvedAgeCollectionMethods`.
- Display `'—'` before interaction; `'35+'` above 35.
- Submit disabled until `age !== null && hasInteracted`.
- Age to date of birth: send the year only (`YYYY`) or `age`, rather
  than inventing a month and day.

## Validation step

### Pattern A: custom

1. Submit is disabled with no age entered; no request fires.
2. An adult age returns `PASS` with a session; `/session/get` shows
   `ageCategory`, `jurisdiction`, and `permissions`.
3. A child age in a consent market returns `CHALLENGE_PARENTAL_CONSENT`
   (or `PASS_WITH_CHALLENGE`) and the consent screen appears.
4. An age below the minimum returns `PROHIBITED` with
   `prohibitedReason`, and the user is blocked.
5. With product-level access on in test mode, an age at or above the
   trigger age returns `CHALLENGE_AGE_GATE_AGE_ASSURANCE` with no
   session, and the user sees the age check, not the parent screen.
6. Sending both `age` and `dateOfBirth` is rejected before it reaches
   k-ID (or returns `400`).

### Pattern B: widget

1. The server generates the URL; it loads without CSP errors.
2. An adult age emits `Widget.AgeGate.Result` with a `sessionId`, and
   the server's `/session/get` confirms it.
3. A child age starts consent inside the widget without extra calls.
4. The API key never reaches the browser.

## Next steps

- Parental consent → [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md).
- Product-level age assurance → [`k-id-age-verification`](../k-id-age-verification/SKILL.md).
- Rendering permissions → [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md).
- Server routes and session binding → [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).
- Platform age signals on mobile → [`k-id-mobile-native`](../k-id-mobile-native/SKILL.md).

Canonical references:
- [Age gate concept](https://docs.k-id.com/concepts/access-features-consent/age-gate)
- [CDK age gate](https://docs.k-id.com/cdk/age-gate)
- [`GET /age-gate/get-requirements`](https://docs.k-id.com/api/endpoints/get-age-gate-requirements)
- [`POST /age-gate/check`](https://docs.k-id.com/api/endpoints/check-age-gate)
- [`POST /widget/generate-age-gate-url`](https://docs.k-id.com/api/endpoints/generate-age-gate-url)
- [`POST /widget/generate-e2e-url`](https://docs.k-id.com/api/endpoints/generate-e-2-eurl)
- [Custom age gate quick start](https://docs.k-id.com/get-started/quickstart-guides/custom-age-gate)
- [Age assurance at entry quick start](https://docs.k-id.com/get-started/quickstart-guides/age-assurance-at-entry)
