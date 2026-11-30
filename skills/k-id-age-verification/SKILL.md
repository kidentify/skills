---
name: k-id-age-verification
description: "Implements age assurance in a k-ID CDK integration with Adaptive Access: k-ID decides when a user must prove their age, runs the check, and saves the result on the session. Covers product-level age assurance (/age-gate/check returns CHALLENGE_AGE_GATE_AGE_ASSURANCE, k-ID creates the session after a pass) and feature-level age assurance (permissions with verifiedAgeThreshold, /session/upgrade returns CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE). Presenting challenge.url (iframe with camera/payment/WebAuthn allow, system browser, QR), redirect URLs, confirming results server-side with Challenge.StateChange or /challenge/get-status, reusing ageVerification, and recovery for users stuck below a minimum age. Use for UK OSA 18+, Brazil ECA Digital loot boxes and targeted ads, Australia social media age, adults-only products, or \"user verified but the feature never unlocked\". Not for the initial gate or parental consent."
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Age Assurance with Adaptive Access

[Adaptive Access](https://docs.k-id.com/concepts/adaptive-access) is how
the CDK runs age assurance. k-ID decides when a user must prove their
age (at the age gate, at a protected feature, or not at all), runs the
check on its hosted page, and saves the result on the user's session.
Your app does three things: present the challenge, confirm the outcome
on the server, and read the session's permissions.

Your app **never decides who must verify** and **never interprets a
verification result**. Methods, facial age estimation margins, and
market thresholds all live at k-ID and in Compliance Studio.

## When to use

Use this skill when the user is:

- Handling `CHALLENGE_AGE_GATE_AGE_ASSURANCE` from `/age-gate/check`
  (product-level: proof before entry, for example an adults-only app).
- Unlocking a permission that carries a `verifiedAgeThreshold`, or
  handling `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE` from
  `/session/upgrade` (feature-level: Brazil ECA Digital loot boxes and
  targeted ads, UK Online Safety Act 18+ features, Australia social
  media minimum age).
- Presenting a k-ID age assurance URL in an iframe, a mobile system
  browser, or a QR handoff, and detecting completion.
- Meeting "highly effective age assurance" or similar requirements.
  These are configured in Compliance Studio, not in client code.
- Diagnosing "the user verified but the feature never unlocked".

Load [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md)
for the feature-level path and
[`k-id-age-gate`](../k-id-age-gate/SKILL.md) for the product-level
path.

## Core steps

### 1. Turn on the entry point in Compliance Studio

Both settings live under **Engine & Overrides** > **Edit Global
Rules**, and each market can override them. See
[Configure Adaptive Access](https://docs.k-id.com/compliance-studio/adaptive-access).

- **Product-level access** (default **No**). Set **Yes** and choose the
  trigger age; every user who claims that age or older verifies before
  k-ID creates their session. The trigger age defaults to the market's
  Civil Age and is never below its Digital Consent Age.
- **Feature-level access** (default **Yes** for new products; existing
  products show **No** until changed). With it on, the CDK's market
  rules give permissions a `verifiedAgeThreshold` where a market needs
  a verified age. With it off for a market, no permission in that
  market gets a threshold.

Product-level checks verify everyone at or above the trigger age at
sign-up, including users who never reach a restricted feature. When
only some features need a verified age, use feature-level instead.

### 2a. Product-level: handle `CHALLENGE_AGE_GATE_AGE_ASSURANCE`

`/age-gate/check` runs in this order: `PROHIBITED` (market or minimum
age) → age assurance (product-level on, claimed age at or above the
trigger age, no trustworthy platform signal already proving it) →
`PASS` → parental consent. Product-level age assurance never changes
the parental consent path.

```json
{
  "status": "CHALLENGE",
  "challenge": {
    "challengeId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "type": "CHALLENGE_AGE_GATE_AGE_ASSURANCE",
    "url": "https://family.k-id.com/age-gate/verify?token=..."
  }
}
```

- **No session yet.** k-ID creates it only after the user passes. Store
  `challengeId` on your server against the app user.
- **No `oneTimePassword`.** The URL is a page where the user verifies
  themselves; don't show the trusted-adult screen.
- **Redirect URL** for checks that open outside an iframe goes on the
  age gate request as `options.playerAgeAssurance.redirectUrl`:

```json
POST /api/v1/age-gate/check
{
  "jurisdiction": "US-CA",
  "dateOfBirth": "2001-04-15",
  "options": {
    "playerAgeAssurance": { "redirectUrl": "https://mygame.com/age-gate/return" }
  }
}
```

- **On `PASS`**, `Challenge.StateChange` and `/challenge/get-status`
  carry the new `sessionId`. k-ID sends **no** `Session.Created`
  webhook for these sessions.
- **The session reflects the verified age**, not the claimed one. A
  user who claims 35 and passes facial age estimation at 19 gets a
  session for a 19-year-old. Permissions with a threshold at or below
  the proven age are already enabled.
- **On `FAIL`**, no session exists. Don't let the user in.

The age gate and end-to-end widgets run this check inside the flow;
`Widget.AgeGate.Result` fires once the flow completes, with the
`sessionId` on `PASS`.

Reference: [Product-level age assurance](https://docs.k-id.com/cdk/adaptive-access/product-level).

### 2b. Feature-level: unlock a `verifiedAgeThreshold` permission

A permission that needs a verified age carries a threshold:

```json
{
  "name": "loot-boxes-paid-gameplay-impacting",
  "enabled": false,
  "managedBy": "PLAYER",
  "verifiedAgeThreshold": 18
}
```

Its state depends on the session's age:

| Session age | `managedBy` | `enabled` |
|---|---|---|
| Below the permission's minimum age | `PROHIBITED` | `false`; nothing can unlock it |
| At or above the minimum age, below the threshold | `GUARDIAN` | `true` only after a guardian consents |
| At or above the threshold, not verified | `PLAYER` | `false`, unless a guardian enabled it before the user reached the threshold |
| At or above the threshold, verified (age assurance or a verified platform signal) | `PLAYER` | `true` |

When the minimum age equals the threshold, the permission is never
`GUARDIAN`; below the threshold it's `PROHIBITED`.

When the user chooses the feature, call `/session/upgrade` from your
server with that permission:

```json
POST /api/v1/session/upgrade
{
  "sessionId": "608616da-4fd2-4742-82bf-ec1d4ffd8187",
  "requestedPermissions": [{ "name": "loot-boxes-paid-gameplay-impacting" }],
  "options": { "redirectUrl": "https://mygame.com/upgrade/return" }
}
```

Branch on the response:

```ts
const result = await upgrade.json();
if (!result.challenge) {
  // A verified platform signal or the session's existing ageVerification
  // already covered it, or nothing requested can unlock at this age.
  return applySession(result.session);
}
switch (result.challenge.type) {
  case 'CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE':
    await saveChallenge(result.challenge.challengeId, appUserId);
    return showAgeCheck(result.challenge.url);      // the user, not a parent
  case 'CHALLENGE_SESSION_UPGRADE':
    await saveChallenge(result.challenge.challengeId, appUserId);
    return showParentApproval(result.challenge);    // k-id-consent-and-challenges
}
```

Rules for the request:

- **Don't mix.** Requested permissions must all have a
  `verifiedAgeThreshold` or all lack one. A mixed request returns
  `400`.
- **No legal-document options on this path.** `materialChange` and
  legal-document options return `400` on the age assurance path; they
  work on the guardian path.
- **Below the Digital Consent Age, or below every requested
  threshold**, the request goes to the guardian
  (`CHALLENGE_SESSION_UPGRADE`).
- **At or above at least one requested threshold**, it goes to age
  assurance. Permissions the user is still below the threshold for are
  left out; request them in a separate call to ask a guardian.
- **Several thresholds in one call** (for example 16+ and 18+): the
  user verifies once. The check is judged at the highest requested age,
  so either every requested permission unlocks or none does; to let a
  lower-age feature unlock on its own, request it in a separate call.
  Read each permission's `enabled` afterward, not the challenge status.
- **Facial age estimation options** go in
  `options.facialAgeEstimation.passIfOver` and `failIfUnder`. Leave
  them unset to use k-ID's margins. Neither moves past the age being
  checked, and product-level checks always use k-ID's margins.

An upgrade only enables permissions you requested. It never enables
another one and never disables one.

Reference: [Feature-level age assurance](https://docs.k-id.com/cdk/adaptive-access/feature-level).

### 3. Present `challenge.url`

Fetch the challenge only when the user acts (taps "Verify to unlock",
submits the age gate). Then present the URL in the surface that fits
the platform:

- **Web**: an iframe in a modal. The `allow` attribute is required for
  camera (facial age estimation, ID scan), payment, and AgeKey
  (WebAuthn) methods:

```html
<iframe
  src="CHALLENGE_URL"
  allow="camera;payment;publickey-credentials-get;publickey-credentials-create"
  style="width:100%;height:100%;border:none">
</iframe>
```

- **Mobile**: a system browser (Android Custom Tabs, iOS
  `ASWebAuthenticationSession` or `SFSafariViewController`) with the
  redirect URL from step 2. See
  [`k-id-mobile-native`](../k-id-mobile-native/SKILL.md).
- **Consoles and TVs**: render the URL as a QR code for the user's
  phone, and poll from the server.

Never `window.open(url, '_blank')` on the web. iOS Safari blocks the
popup, and completion detection becomes unreliable.

The modal is a thin frame: a toolbar with a title and a close button,
then the iframe filling the rest, with no padding or extra copy. The
k-ID page is the UI.

### 4. Confirm the result on the server

The redirect, the query parameters on it, and DOM messages are UX
hints. Only two sources are authoritative:

- The [`Challenge.StateChange`](https://docs.k-id.com/events/webhooks/event-types/challenge-statechange)
  webhook (recommended). See [`k-id-webhooks`](../k-id-webhooks/SKILL.md).
- [`GET /challenge/get-status?challengeId=...`](https://docs.k-id.com/api/endpoints/get-challenge-status)
  from your server: `PENDING`, `IN_PROGRESS`, `PASS`, or `FAIL`.

DOM messages the hosted page posts to the parent window:

| Entry point | Message | Use |
|---|---|---|
| Product-level (`CHALLENGE_AGE_GATE_AGE_ASSURANCE`) | `Verification.Result` | Close the iframe |
| Feature-level (`CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`) | `Challenge.StateChange` | Close the iframe |

Check `event.origin` ends with `.k-id.com` before reading a message.
After closing, ask your server for the result; don't grant anything
from the message.

Redirects append `challengeId`, `productId`, `sessionId` (on `PASS`
only), `status`, and `type` to your URL. Use them to route the user
back to the right screen and to know which challenge to check.

`FAIL` can carry a `failureReason`. Accept values you don't recognize;
k-ID adds new ones without notice.

### 5. Read the session and unlock

After a server-confirmed `PASS`, call
[`GET /session/get`](https://docs.k-id.com/api/endpoints/get-session)
once and adopt the result in a single step. Turn features on only from
each permission's `enabled` value.

The session now carries `ageVerification` (`verifiedAge`,
`platformName`, `declarationType`, `verificationId`, `verifiedAt`, and
`verifiedDob` when the method read a date of birth). A later
`/session/upgrade` for a permission at the same or a lower threshold
is granted without another challenge, so the user proves their age
once. You don't need to read `ageVerification` to decide access.

On feature-level `FAIL`, the permission stays locked and the user can
try again later through another `/session/upgrade`.

### 6. Completion detection in the client

The server owns the result; the client only needs to know when to ask
for it. Run these together and let the first one win:

1. **Server poll**: the client asks your server every 3–5 seconds while
   the check is open; your server reads its webhook store or calls
   `/challenge/get-status`.
2. **Visibility wake**: poll immediately on `visibilitychange` and
   `focus`, for users who backgrounded the tab or switched to their
   phone.
3. **Close signal**: the DOM message (iframe) or the redirect to your
   return page (system browser). When the return page opens in another
   tab, it can notify the app with a `BroadcastChannel` message.

```ts
const handleDone = useCallback(async () => {
  if (resolvedRef.current) return;   // three signals can fire together
  resolvedRef.current = true;
  setModalOpen(false);               // close before reading state
  await refreshSessionFromServer();  // one call, one state update
}, [refreshSessionFromServer]);
```

## Recovery: a user stuck below a minimum age

A user who entered an age below a permission's minimum age has a
`PROHIBITED` permission, and `/session/upgrade` can't fix it. For
player-managed sessions, and guardian-managed sessions with no
approver linked yet:

1. Start an age appeal with
   [`POST /age-verification/perform-age-appeal`](https://docs.k-id.com/api/endpoints/perform-age-appeal)
   and present its URL. Keep the existing session until the appeal
   passes.
2. Read the result from the webhook or
   [`GET /age-verification/get-status`](https://docs.k-id.com/api/endpoints/get-age-verification-status).
   A pass returns a `verificationId`.
3. Delete the old session with
   [`POST /session/delete`](https://docs.k-id.com/api/endpoints/delete-session).
4. Call `/age-gate/check` with only a `k-id` platform signal, without
   the earlier age or date of birth (a platform signal never verifies
   above a declared age, so the old, lower age would win):

```json
{
  "jurisdiction": "BR",
  "platformAgeSignal": { "name": "k-id", "verificationId": "<from the appeal>" }
}
```

For guardian-managed sessions with an approver linked, use the
standard guardian flow instead. See
[the recovery flow](https://docs.k-id.com/cdk/adaptive-access/feature-level#recovery-flow-for-a-player-who-entered-an-age-below-the-threshold).

## Gotchas

- **Branch on `challenge.type`, every time.** Age assurance challenges
  go to the user. `CHALLENGE_PARENTAL_CONSENT` and
  `CHALLENGE_SESSION_UPGRADE` go to a trusted adult.
- **Don't predict the challenge.** `ageAssuranceRequired` from
  `/age-gate/get-requirements` is a reporting value; it doesn't say
  whether `/age-gate/check` will return age assurance.
- **Don't hard-code thresholds or markets.** Read
  `verifiedAgeThreshold` from the session, or from the `permissions`
  list in `/age-gate/get-requirements`. They change in Compliance
  Studio.
- **Read `managedBy`, don't infer it.** A threshold permission is
  `GUARDIAN` between its minimum age and its threshold, `PLAYER` at or
  above the threshold, `PROHIBITED` below the minimum age.
- **Unlock from `enabled`, not from `status: PASS`.** A pass can leave
  some requested permissions locked; the permission is the answer.
- **Product-level sessions arrive on the challenge, not as
  `Session.Created`.** Store the `sessionId` from `Challenge.StateChange`
  or `/challenge/get-status`.
- **Method selection is k-ID's.** Don't filter methods, hard-code
  "show facial age estimation", or pass method hints from the client.
  The URL reflects the product's methods and market rules.
- **A trustworthy platform signal can skip the check.** Send the
  platform's signal as `platformAgeSignal` on `/age-gate/check` or
  `/session/upgrade`; a verified signal at or above the age being
  checked unlocks without a challenge. `xbox` and `meta-horizon`
  signals never count.
- **The `allow` attribute is not optional.** Without
  `camera;payment;publickey-credentials-get;publickey-credentials-create`
  the iframe can't run facial age estimation, ID scans, or AgeKeys.
- **Abandoned upgrade checks stay `PENDING`.** They have no deadline
  and polling doesn't settle them. Stop polling when the user closes
  the flow or the session is deleted.
- **Challenge URLs expire.** In live mode, 2 weeks by default (shorter
  in some markets); in test mode, 7 minutes. Create a new challenge
  rather than reusing a stale URL.
- **Create the challenge on the user's action, never on page load.**
  Pre-generated checks expire unused and distort usage.
- **One post-verify path.** Guard it with an idempotency ref, close the
  modal first, and adopt the session from a single `/session/get`.
- **Keep the challenge ID in reactive state (`useState`), not only a
  `useRef`.** Effects that poll depend on it and don't re-run on ref
  changes.

## Defaults

- Web surface: modal, 480px wide, `min(720px, calc(100vh - 48px))`
  tall, iframe with the full `allow` list and no padding.
- Mobile surface: Custom Tabs / `ASWebAuthenticationSession` with a
  deep-link `redirectUrl`.
- Client poll while open: every 3–5 seconds, plus `visibilitychange`
  and `focus` wakes.
- Result source: `Challenge.StateChange` webhook, with
  `/challenge/get-status` as the fallback.

## Validation step

Test in test mode (test challenge URLs expire after 7 minutes).

**Product-level**

1. `/age-gate/check` with an age at or above the trigger age returns
   `CHALLENGE_AGE_GATE_AGE_ASSURANCE` and no session.
2. After passing the check, the webhook receives `Challenge.StateChange`
   with `status: PASS` and a `sessionId`, and `/session/get` returns
   the session with `ageVerification`.
3. An age below the trigger age isn't asked to verify.

**Feature-level**

1. The protected permission has `verifiedAgeThreshold` and
   `enabled: false`.
2. `/session/upgrade` returns `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`;
   after a pass, `/session/get` shows the permission `enabled: true`
   and the session has `ageVerification`.
3. A second `/session/upgrade` for the same permission returns no
   challenge.
4. A session below the threshold but at or above the minimum age gets
   `CHALLENGE_SESSION_UPGRADE` (guardian), not age assurance.

**Both**

1. Closing the modal before finishing, then finishing on another
   device, still unlocks on focus.
2. Double-tapping "Verify" opens one modal and creates one challenge.
3. The API key never appears in browser traffic.

## Next steps

- Rendering and enforcing permissions → [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md).
- Product-level challenge at the gate → [`k-id-age-gate`](../k-id-age-gate/SKILL.md).
- Receiving `Challenge.StateChange` → [`k-id-webhooks`](../k-id-webhooks/SKILL.md).
- Mobile surfaces and deep links → [`k-id-mobile-native`](../k-id-mobile-native/SKILL.md).
- Server routes and key placement → [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).

Canonical references:
- [Adaptive Access](https://docs.k-id.com/concepts/adaptive-access)
- [Adaptive Access overview](https://docs.k-id.com/cdk/adaptive-access/overview)
- [Product-level age assurance](https://docs.k-id.com/cdk/adaptive-access/product-level)
- [Feature-level age assurance](https://docs.k-id.com/cdk/adaptive-access/feature-level)
- [How verification works](https://docs.k-id.com/cdk/adaptive-access/verification)
- [Quick start: Age assurance at entry](https://docs.k-id.com/get-started/quickstart-guides/age-assurance-at-entry)
- [Quick start: Age assurance at features](https://docs.k-id.com/get-started/quickstart-guides/age-assurance-at-features)
- [Configure Adaptive Access](https://docs.k-id.com/compliance-studio/adaptive-access)
