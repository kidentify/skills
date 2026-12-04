---
name: k-id-sessions-and-permissions
description: >
  Enforces k-ID CDK permissions on client and server. Renders one permission-gated control per `session.permissions` entry (not a hardcoded subset), picks the lock state from `enabled`, `managedBy` (PLAYER, GUARDIAN, PROHIBITED), and `verifiedAgeThreshold`, calls `/session/upgrade` with the exact body shape, and routes its response by `challenge.type`: `CHALLENGE_SESSION_UPGRADE` to a guardian, `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE` to feature-level Adaptive Access. Covers permission discovery for the product's real permission names, session refresh (Family Connect changes, birthdays, verification results), and server-side enforcement against the session bound to the logged-in user. Use when building the post-gate app screen, gating features, adding upgrade flows, or enforcing permissions on server routes. Not for the initial age gate (k-id-age-gate) and not for the consent or age assurance UX itself (k-id-consent-and-challenges, k-id-age-verification).
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Sessions and Permissions

A k-ID session carries a jurisdiction-specific `permissions` array. The
app renders a gated control for **every** permission in it, with the
right state, and lets the user ask for upgrades. The server enforces
those permissions on every privileged call. Cutting corners on either
side ships compliance violations.

## When to use

Use this skill when the user is:

- Building the screen that lists features after the age gate.
- Writing the app's permission-gated wrapper (often called
  `GatedFeature` or similar; it's an app component, not a k-ID one).
- Calling `/session/upgrade` and handling what it returns.
- Running discovery for the product's real permission names.
- Keeping the session fresh as parents, birthdays, and age checks
  change it.
- Enforcing permissions on server routes (pair with
  [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md)).

## Core steps

### 1. Discover the real permission names

Permission names are product-specific; names from examples or another
product won't match. To discover them:

1. Create a session in test mode with `/age-gate/check` for an adult
   in each target market, and read `session.permissions`.
2. Optionally read
   [`/age-gate/get-default-permissions`](https://docs.k-id.com/api/endpoints/get-default-permissions)
   and the `permissions` list from
   [`/age-gate/get-requirements`](https://docs.k-id.com/api/endpoints/get-age-gate-requirements),
   which lists every permission with a `verifiedAgeThreshold` in that
   market.
3. Use those `name` strings everywhere. A name that isn't in the
   product's sessions isn't configured and never enables.

Reference: [Permissions](https://docs.k-id.com/concepts/access-features-consent/permissions).

### 2. Render one gated control per permission

Iterate `session.permissions`. A hard-coded subset drifts as Compliance
Studio adds, renames, or reconfigures permissions.

### 3. Choose the state from the permission alone

```text
if enabled                                         → render the feature
if managedBy === "PROHIBITED"                      → "Not available"     → no action
if managedBy === "PLAYER" && verifiedAgeThreshold  → "Verify your age"   → /session/upgrade → age check (k-id-age-verification)
if managedBy === "GUARDIAN" && consent pending     → "Waiting for parent"→ show the open consent challenge
if managedBy === "GUARDIAN"                        → "Ask a parent"      → /session/upgrade → guardian challenge (k-id-consent-and-challenges)
if managedBy === "PLAYER"                          → "Turn on"           → /session/upgrade
```

`enabled: true` always wins. Don't add extra guards (an age check, an
`ageVerification` check) on top of it; the permission already reflects
every rule k-ID applied.

A permission with a `verifiedAgeThreshold` can be in any of these
states:

| Session age | `managedBy` | What unlocks it |
|---|---|---|
| Below the minimum age | `PROHIBITED` | Nothing |
| Minimum age up to the threshold | `GUARDIAN` | Guardian consent |
| At or above the threshold | `PLAYER` | Age assurance or a verified platform signal |

So "threshold" doesn't mean "age assurance only". Read `managedBy`.

### 4. Call `/session/upgrade` with the exact body

The field is `requestedPermissions`, and each item is `{ name }`.

```http
POST /api/v1/session/upgrade
Authorization: Bearer <server-only API key>
Content-Type: application/json

{
  "sessionId": "608616da-4fd2-4742-82bf-ec1d4ffd8187",
  "requestedPermissions": [{ "name": "voice-chat" }],
  "options": { "redirectUrl": "https://mygame.com/upgrade/return" }
}
```

- The response has `session` (always) and `challenge` (sometimes).
  Read `response.session.permissions`, not `response.permissions`.
- Requested permissions must all have a `verifiedAgeThreshold` or all
  lack one. Mixing returns `400`.
- `platformAgeSignal` on the request can satisfy threshold permissions
  immediately when the signal is verified.
- The server takes `sessionId` from its own store for the logged-in
  user, never from the request the client sent. See
  [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).

Reference: [`POST /session/upgrade`](https://docs.k-id.com/api/endpoints/upgrade-session).

### 5. Route the upgrade response

| Response | Meaning | UI |
|---|---|---|
| No `challenge`; requested permission `enabled: true` | Unlocked now (player-managed, verified signal, or earlier `ageVerification`) | Apply the returned session; show the feature |
| No `challenge`; still `enabled: false` | Nothing can unlock it at this age (for example `PROHIBITED`) | Show "Not available"; don't retry in a loop |
| `challenge.type: CHALLENGE_SESSION_UPGRADE` | A guardian must approve | Show the guardian prompt (`k-id-consent-and-challenges`) |
| `challenge.type: CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE` | The user must prove their age (feature-level Adaptive Access) | Present `challenge.url` to the user (`k-id-age-verification`); never the parent screen |

After any challenge, confirm the result on the server
(`Challenge.StateChange` or `/challenge/get-status`), then call
`/session/get` and unlock from `enabled`. Never unlock from the
challenge status alone.

For guardian upgrades, present the returned challenge the same way as
the sign-up consent screen (QR of `challenge.url`, the OTP, email via
`/challenge/send-email`). The standalone permission management widget
is deprecated; don't build on it.

### 6. Treat empty permissions as a configuration problem

An empty `session.permissions` for an adult usually means the product
has no permissions configured or the wrong product's key is in use.
Show a recovery state and log it, instead of a fully locked screen.

### 7. Keep the session fresh

Permissions change outside your app:

- A parent changes them in Family Connect → `Session.ChangePermissions`
  webhook.
- An age check passes → `Challenge.StateChange` (and
  `Session.ChangePermissions` when permissions changed).
- A birthday moves the user into a new age band → **no webhook**; only
  `/session/get` shows it.
- The session ends → `Session.Delete`.

So: refresh on webhook (server push or invalidate a cache), and also
poll `/session/get` through your server every ~30 seconds at the top
level of the signed-in app (not inside a modal), plus on
`visibilitychange` and `focus`.

If a refresh function lives in a closure (`useCallback`), read any
state it compares against from a ref synced each render, or a refresh
right after an age check reads stale values.

### 8. Enforce permissions on the server

Client gating is UX. Every privileged route handler on the server:

1. Identifies the caller from the app's own auth (cookie, token).
2. Loads the k-ID `sessionId` your server stored for that user.
3. Reads the session (`/session/get`, or a short cache invalidated by
   webhooks).
4. Allows only if
   `session.permissions.find(p => p.name === required)?.enabled === true`.
   Missing means `false`.
5. Rejects otherwise with `403`.

Full sample in
[`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).

## Gotchas

- **`requestedPermissions: [{ name }]`**, not `permissions` and not bare
  strings.
- **Read `response.session.permissions`.** `response.permissions` is
  `undefined` and looks like "upgrade did nothing".
- **Don't mix threshold and non-threshold permissions** in one
  upgrade; it's a `400`.
- **Route by `challenge.type`.** A guardian challenge and an age
  assurance challenge need different screens and different people.
- **A threshold permission between its minimum age and its threshold
  is `GUARDIAN`.** A parent can consent there. Above the threshold, a
  parent can't stand in for a verified age (though a permission a
  guardian enabled earlier stays enabled).
- **`enabled` is the answer.** Don't layer `ageVerification` or age
  math on top of it.
- **Iterate the array.** Hard-coded subsets drift.
- **`PROHIBITED` has no action.** Grey it out; don't open a modal.
- **Birthdays don't send webhooks.** The periodic `/session/get` is
  what picks them up.
- **Never trust a client-supplied `sessionId` on the server.** Look it
  up from the logged-in user.
- **Missing permission means denied.** Never default-allow a name
  that isn't in the array.

## Defaults

- Gated control tap targets: at least 44px tall.
- Session refresh: 30 seconds plus `visibilitychange` / `focus`, at the
  app's top level, through your server.
- Upgrade challenge poll (client → your server): 5 seconds while open.
- Server check: `find(...)?.enabled === true`; missing is `false`.

## Validation step

1. In dev, dump `session.permissions`; every entry has a rendered
   control in the right state.
2. Toggle a permission for a test child in Family Connect; the UI
   reflects it within 30 seconds.
3. Tap "Ask a parent": the upgrade body has
   `requestedPermissions: [{ name }]`, and the response is read from
   `response.session.permissions`.
4. Tap "Verify your age" on a `PLAYER` threshold permission: the
   response is `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`, and the
   user sees the age check, not the parent screen.
5. Server: a privileged route returns 401 without app auth, 403 when
   the caller's own session lacks the permission, 403 when the client
   sends **another** user's valid `sessionId`, and 200 only when the
   caller's own session has it enabled.

## Next steps

- Guardian challenge → [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md).
- Age assurance challenge or `verifiedAgeThreshold` → [`k-id-age-verification`](../k-id-age-verification/SKILL.md).
- Server enforcement and session binding → [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).
- Webhook-driven refresh → [`k-id-webhooks`](../k-id-webhooks/SKILL.md).

Canonical references:
- [Sessions](https://docs.k-id.com/concepts/access-features-consent/sessions)
- [Permissions](https://docs.k-id.com/concepts/access-features-consent/permissions)
- [CDK sessions and permissions](https://docs.k-id.com/cdk/sessions-permissions)
- [`GET /session/get`](https://docs.k-id.com/api/endpoints/get-session)
- [`POST /session/upgrade`](https://docs.k-id.com/api/endpoints/upgrade-session)
- [`Session.ChangePermissions`](https://docs.k-id.com/events/webhooks/event-types/session-changepermissions)
- [Managing sessions and permissions quick start](https://docs.k-id.com/get-started/quickstart-guides/managing-sessions-permissions)
