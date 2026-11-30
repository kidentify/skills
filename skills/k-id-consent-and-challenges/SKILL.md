---
name: k-id-consent-and-challenges
description: "Implements the k-ID CDK parental-consent flow, the GUARDIAN-managed path where a trusted adult grants permissions for a child (COPPA verifiable parental consent, GDPR-Kids, UK AADC, and similar). Pattern A (default) builds a custom consent screen with QR + OTP + email + direct link, calls /challenge/send-email and /challenge/generate-otp, and polls /challenge/get-status at the top level of the app; Pattern B uses the end-to-end widget (/widget/generate-e2e-url). Covers CHALLENGE_PARENTAL_CONSENT and PASS_WITH_CHALLENGE from /age-gate/check, CHALLENGE_SESSION_UPGRADE from /session/upgrade, limited access while waiting (childLiteAccessEnabled), materializing the session on PASS, and \"the parent approved but the app never unlocked\". Not for age assurance challenges the user completes themselves (k-id-age-verification) or the age gate itself (k-id-age-gate)."
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Parental Consent and Challenges

When a user is too young to proceed without consent in their market
(COPPA in the US, GDPR-Kids in the EU, UK AADC, and similar), k-ID
returns a challenge that a **trusted adult** completes out of band.
Your app has to show the parent how to approve, detect the approval,
and continue with the right session.

This skill is the **guardian** path only. Challenges the user
completes themselves (`CHALLENGE_AGE_GATE_AGE_ASSURANCE`,
`CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`) belong to Adaptive Access
in [`k-id-age-verification`](../k-id-age-verification/SKILL.md). Never
show the parent screen for those.

## When to use

Use this skill when the user is:

- Building the screen shown to a child waiting on a parent.
- Handling `CHALLENGE_PARENTAL_CONSENT` or `PASS_WITH_CHALLENGE` from
  `/age-gate/check`, or `CHALLENGE_SESSION_UPGRADE` from
  `/session/upgrade`.
- Calling `/challenge/send-email`, `/challenge/generate-otp`,
  `/challenge/get`, or `/challenge/get-status`.
- Embedding the end-to-end widget so consent runs inside the flow.
- Debugging "the parent approved but the child's app never unlocked".

## Which challenges are guardian challenges

| `challenge.type` | Comes from | Who acts |
|---|---|---|
| `CHALLENGE_PARENTAL_CONSENT` | `/age-gate/check` (`CHALLENGE` or `PASS_WITH_CHALLENGE`) | Trusted adult |
| `CHALLENGE_SESSION_UPGRADE` | `/session/upgrade` for `GUARDIAN` permissions | Trusted adult |
| `CHALLENGE_AGE_GATE_AGE_ASSURANCE` | `/age-gate/check` | **The user** → `k-id-age-verification` |
| `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE` | `/session/upgrade` | **The user** → `k-id-age-verification` |

A `/session/upgrade` for permissions with a `verifiedAgeThreshold` goes
to the guardian when the user is below the Digital Consent Age or below
every requested threshold (the permissions are `managedBy: GUARDIAN`
there). At or above a threshold, it goes to age assurance instead.

## Two approaches: custom UX or widget

### Pattern A: custom consent screen + top-level polling (the default)

Build the QR + OTP + email + direct-link screen yourself, call the
challenge endpoints from your server, and poll at the top level of the
app. The consent flow matches the product and the custom age gate, and
works where iframes aren't practical.

### Pattern B: widget (fast-path fallback)

- [`POST /widget/generate-e2e-url`](https://docs.k-id.com/api/endpoints/generate-e-2-eurl):
  one flow for age gate, parental consent, data notices, permissions,
  and parental preferences. Consent starts automatically.

Guardian upgrades on an existing session (`CHALLENGE_SESSION_UPGRADE`)
use the same custom screen as Pattern A; the standalone permission
management widget is deprecated.

Listen for the widget's DOM events (`Widget.AgeGate.Result`,
`Widget.DataNotices.ConsentApproved`, `Widget.ExitReview`) or handle
`options.redirectUrl`, then have your server call `/session/get`.
Choose this when the integration must be small and fast to ship.

## Core steps (Pattern A)

### 1. Show all four lanes together

Parents approve in whichever lane is easiest. Offering one lane
measurably lowers approval rates.

- **QR code** encoding `challenge.url`, for the parent's phone.
- **OTP code** from `challenge.oneTimePassword`, entered at
  **asktoplay.com**. Copy says "Go to asktoplay.com and enter…", not
  `family.k-id.com`; it's shorter to read aloud.
- **Email**: "Send a link to my parent", calling
  `/challenge/send-email`.
- **Direct link**: "This device belongs to a parent", opening
  `challenge.url` in the same window or an in-page iframe, never a new
  tab.

### 2. Call the right endpoint for each lane

| Lane | Endpoint | Notes |
|---|---|---|
| QR / direct link | none | Use `challenge.url` from the response |
| OTP | `POST /challenge/generate-otp` | OTPs expire (`otpExpiresAt`); generate when you show it and refresh until the challenge is in progress |
| Email | `POST /challenge/send-email` | Body `{ "challengeId", "email", "locale"? }`; omit `email` to use the guardian on record |

The endpoint is `/challenge/send-email`. `send-consent-email` doesn't
exist. See [`send-email`](https://docs.k-id.com/api/endpoints/send-email)
and [`generate-otp`](https://docs.k-id.com/api/endpoints/generate-otp).

### 3. Poll at the top level of the app, not inside the modal

The consent modal closes for many reasons. Polling tied to it stops
with it, and the approval goes unnoticed. Mount the loop at the app's
top level, keyed on the pending `challengeId`:

```tsx
useEffect(() => {
  if (!pendingChallengeId) return;
  let cancelled = false;

  const tick = async () => {
    if (cancelled) return;
    // Your server calls GET /challenge/get-status?challengeId=...
    const res = await fetch(`/api/consent/status`);   // server looks up the challenge for this user
    const { status } = await res.json();               // PENDING | IN_PROGRESS | PASS | FAIL
    if (cancelled) return;
    if (status === 'PASS') await handleConsentPass();
    if (status === 'FAIL') await handleConsentFail();
  };

  const id = setInterval(tick, 10_000);
  const wake = () => void tick();
  document.addEventListener('visibilitychange', wake);
  window.addEventListener('focus', wake);
  void tick();

  return () => {
    cancelled = true;
    clearInterval(id);
    document.removeEventListener('visibilitychange', wake);
    window.removeEventListener('focus', wake);
  };
}, [pendingChallengeId]);
```

The field on the status response is `status`. With webhooks in place,
your server can answer from its `Challenge.StateChange` store instead
of calling k-ID every tick.

### 4. Materialize the session on `PASS`

`/challenge/get-status` and `Challenge.StateChange` carry `sessionId`
on `PASS`. On the server:

1. Store the `sessionId` against the app user and clear the
   `challengeId`.
2. Call `/session/get` and return the permissions to the client.
3. `/session/get` can return `404` for a second or two right after a
   pass. Retry up to 3 times, 1 second apart.

If a `PASS` ever arrives without a `sessionId`, call `/age-gate/check`
again with the age and jurisdiction you stored at the gate; the
approved consent produces the session.

For `CHALLENGE_SESSION_UPGRADE`, the session already exists: refresh
it with `/session/get` and unlock from each permission's `enabled`.

### 5. Let the child in while waiting, when allowed

- **`PASS_WITH_CHALLENGE`**: the child already has a session with its
  current permissions. Render the app from it and keep the consent
  prompt and polling running.
- **`challenge.childLiteAccessEnabled: true`**: the product allows
  limited access before consent. Render the app with a reduced,
  locked-down state and keep polling. Don't invent a `sessionId`;
  track the `challengeId` until a real session arrives.
- Otherwise the child waits on the consent screen.

## Gotchas

### Both patterns

- **Guardian challenges only.** Age assurance challenges go to the
  user and have no OTP; route them to `k-id-age-verification`.
- **Default to a custom screen.** Drop to the end-to-end widget when
  speed matters more than fit; the widget keeps consent copy and data
  notices in sync for you.

### Pattern A

- **`/challenge/send-email`, not `/challenge/send-consent-email`.**
- **Show all lanes in parallel.** Email-only, or QR-then-email, lowers
  approval rates.
- **Poll at the top level.** Modal-owned polling misses approvals that
  land after a dismissal.
- **The status field is `status`** (`PENDING`, `IN_PROGRESS`, `PASS`,
  `FAIL`).
- **Retry `/session/get` after a pass.** A single `404` right after
  `PASS` isn't a failure.
- **OTP copy says asktoplay.com.** Regenerate the OTP before it
  expires.
- **Direct link never opens a new tab.** Same window or in-page iframe.
- **Limited access is a valid end state.** Don't block the child with
  a spinner when `childLiteAccessEnabled` or `PASS_WITH_CHALLENGE`
  allows entry.
- **No synthesized session IDs.** Track the `challengeId` until the
  real `sessionId` arrives.
- **Challenge polling and session refresh are separate loops.** 10s
  for the open challenge, 30s for the session.
- **Store pending challenges server-side against the app user.** The
  client asks "what's my status"; it doesn't send a `challengeId` the
  server trusts blindly.

## Defaults

- Challenge poll: 10 seconds, plus `visibilitychange` / `focus`.
- Session refresh: 30 seconds.
- Post-pass `/session/get`: 3 retries, 1 second apart.
- Layout: 2×2 grid on desktop (QR, OTP, email, direct link), stacked on
  mobile.
- Email input: plain `<input type="email">`; let `/challenge/send-email`
  validate.

## Validation step

### Pattern A

Use a test parent account in test mode:

1. Approve via QR on the parent's phone; the child's app unlocks within
   15 seconds without any action.
2. Approve via OTP at asktoplay.com; same.
3. Approve via the emailed link; same.
4. Approve via the direct link on the child's device; the app unlocks
   when the flow returns.
5. Close the consent modal, then approve; the app still unlocks
   (top-level polling).
6. Reload mid-wait; the pending challenge rehydrates from the server
   and polling resumes.
7. A `/session/upgrade` for a `GUARDIAN` permission returns
   `CHALLENGE_SESSION_UPGRADE`, and approving it enables the permission
   after `/session/get`.

### Pattern B

1. The server generates the widget URL; it loads without CSP errors.
2. A child age in the widget starts consent with no extra calls.
3. After approval, the widget reports the `sessionId`, and the server's
   `/session/get` returns the granted permissions.

## Next steps

- Session returned → [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md).
- The user must prove their age → [`k-id-age-verification`](../k-id-age-verification/SKILL.md).
- `Challenge.StateChange` webhooks → [`k-id-webhooks`](../k-id-webhooks/SKILL.md).
- Server routes for challenge endpoints → [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).

Canonical references:
- [Verifiable parental consent](https://docs.k-id.com/concepts/access-features-consent/vpc)
- [Challenges](https://docs.k-id.com/concepts/access-features-consent/challenges)
- [CDK challenges](https://docs.k-id.com/cdk/challenges)
- [`POST /challenge/send-email`](https://docs.k-id.com/api/endpoints/send-email)
- [`POST /challenge/generate-otp`](https://docs.k-id.com/api/endpoints/generate-otp)
- [`GET /challenge/get`](https://docs.k-id.com/api/endpoints/get-challenge)
- [`GET /challenge/get-status`](https://docs.k-id.com/api/endpoints/get-challenge-status)
- [`Challenge.StateChange`](https://docs.k-id.com/events/webhooks/event-types/challenge-statechange)
- [Custom age gate quick start](https://docs.k-id.com/get-started/quickstart-guides/custom-age-gate)
