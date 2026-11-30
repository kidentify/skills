---
name: k-id-webhooks
description: >
  Implements a k-ID CDK webhook receiver: HMAC-SHA256 signature verification over the timestamp plus the RAW request body, a timestamp freshness check, idempotent handling for at-least-once delivery, fast 200s, and per-event handlers for Challenge.StateChange (parental consent and Adaptive Access age assurance, including the sessionId k-ID creates after a product-level check), Session.ChangePermissions, Session.Delete, Session.Unlink, Verification.Revoke, and Test. Use when building or debugging a k-ID webhook endpoint, when the Test webhook returns 401, when events arrive but nothing changes in the app, or when sessions drift from Family Connect changes. Not for client-side DOM messages (k-id-age-verification) or in-app polling (k-id-consent-and-challenges, k-id-sessions-and-permissions).
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Webhooks

Webhooks are how k-ID tells your server that something changed: a
parent approved consent on another device, a user passed an age check,
a parent changed permissions in Family Connect, a session ended. They
are the authoritative result source for every challenge. If the
receiver is wrong, sessions drift and features don't reflect what
parents approved or users proved.

## When to use

Use this skill when the user is:

- Building a webhook endpoint for k-ID events.
- Debugging signature verification (`401`s, or the Test event
  rejected).
- Adding handlers for consent, age assurance, or session events.
- Making the receiver idempotent and fast.
- Pushing webhook state into the app.

## Core steps

### 1. Configure the URL and secret in Compliance Studio

Each product has its own webhook URL (HTTPS) and secret under
**Developer Settings** in Compliance Studio. The secret is not the API
key. Store it server-side only. Several products can share one
endpoint; use the event's `productId` to pick the right API key for
follow-up calls.

Reference: [Webhooks overview](https://docs.k-id.com/events/webhooks/overview).

### 2. Verify the signature against the RAW body

Every request carries:

- `X-Signature-Timestamp`: UNIX epoch seconds.
- `X-Signature-Hmac-Sha256`: HMAC-SHA256 of `timestamp + rawBody`,
  keyed with the webhook secret, lowercase hex.

```ts
import crypto from 'node:crypto';

export async function POST(req: Request) {
  const ts = req.headers.get('x-signature-timestamp') ?? '';
  const sig = req.headers.get('x-signature-hmac-sha256') ?? '';
  const raw = await req.text();                          // RAW body; parse after verifying

  const expected = crypto
    .createHmac('sha256', process.env.KID_WEBHOOK_SECRET!)
    .update(ts + raw)
    .digest('hex');

  const a = Buffer.from(sig, 'hex');
  const b = Buffer.from(expected, 'hex');
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    return new Response('invalid signature', { status: 401 });
  }
  if (!/^\d+$/.test(ts) || Math.abs(Date.now() / 1000 - Number(ts)) > 300) {
    return new Response('stale', { status: 401 });        // replay protection
  }

  const event = JSON.parse(raw) as { eventType: string; data: any };
  await enqueue(event);                                  // do the work after responding
  return new Response('ok', { status: 200 });
}
```

Re-serializing parsed JSON changes the bytes, so the HMAC must run over
the raw body. Check lengths before `timingSafeEqual`, which throws on a
length mismatch.

### 3. Deduplicate: delivery is at least once

k-ID retries on `5xx`, `429`, a timeout (10 seconds), or a failed
connection: up to 3 retries (immediately, then 5s, then 10s). Other
non-2xx codes (`400`, `404`) aren't retried. The same event can arrive
more than once. Payloads have no envelope-level event ID; `data.id` is
the challenge, session, or verification the event is about, and one
challenge sends several events as its state changes.

- Key processed events by `eventType` + `data.id` + the state that
  matters (for `Challenge.StateChange`, `data.status`), and skip ones
  you've already applied.
- Keep the keys at least 24 hours, in Redis (`SET NX` with a TTL) or
  your database. In-memory sets lose state across restarts and
  serverless instances.
- Better still, make handlers idempotent by design: "set this
  challenge to `PASS`" applied twice is harmless.

### 4. Handle each event

Keep handlers thin: update your store, invalidate caches, notify
clients.

| Event | What it means | Action |
|---|---|---|
| `Test` | Sent from Compliance Studio | Return `200` |
| `Challenge.StateChange` | A challenge moved to `IN_PROGRESS`, `PASS`, or `FAIL`. Covers parental consent (`CHALLENGE_PARENTAL_CONSENT`, `CHALLENGE_SESSION_UPGRADE`) and Adaptive Access (`CHALLENGE_AGE_GATE_AGE_ASSURANCE`, `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`) | Find the app user by the stored `challengeId` (`data.id`). On `PASS`, store `data.sessionId` and refresh the session. On `FAIL`, clear the pending state |
| `Session.ChangePermissions` | A parent changed permissions in Family Connect, or a passed check changed them | Invalidate and re-read the session (`data.id` is the session ID) |
| `Session.Delete` | The session ended; read who and why from its fields | Clear the stored `sessionId`; treat the user as having no session |
| `Session.Unlink` | A verified parent link ended | Re-read the session; consent-dependent features may change |
| `Session.ApproverEmailUpdate` | A parent changed their email | Update any copy you keep; no permission change |
| `Verification.Revoke` | Earlier verifications were revoked (fraud, provider error) | For each `data.verifications[].id`, re-read sessions whose `ageVerification.verificationId` matches |
| Anything else | A new or unused event type | Log and return `200` |

Notes for `Challenge.StateChange`:

- **Product-level age assurance creates the session.** On `PASS` for
  `CHALLENGE_AGE_GATE_AGE_ASSURANCE`, `data.sessionId` is the new
  session. k-ID sends **no** `Session.Created` for it; this event is
  how you learn the session exists.
- **Unlock from the session, not the status.** After `PASS`, call
  `/session/get` and read each permission's `enabled`.
- **`FAIL` can carry `failureReason`.** Accept values you don't know.

```json
{
  "eventType": "Challenge.StateChange",
  "data": {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "productId": 42,
    "type": "CHALLENGE_AGE_GATE_AGE_ASSURANCE",
    "status": "PASS",
    "sessionId": "608616da-4fd2-4742-82bf-ec1d4ffd8187"
  }
}
```

Birthdays that move a user into a new age band don't send
`Session.ChangePermissions`. Periodic `/session/get` picks those up
(see [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md)).

### 5. Get state to the app

Webhooks land on the server; the app has to learn about them:

- **Poll through your server (default).** The app asks your server for
  its session every ~30 seconds and on focus; the webhook has already
  updated your store.
- **Server push (WebSocket / SSE).** Broadcast "session changed" when a
  webhook lands so the app refreshes immediately. Use it if you already
  have push.

### 6. Return 200 fast, and recover missed events

Respond within a few hundred milliseconds and do heavy work
asynchronously; slow handlers time out and get retried. If your server
was down, recover from the IDs you stored when each flow started:
`GET /challenge/get-status?challengeId=...` for every pending challenge.

## Gotchas

- **HMAC over the raw body**, not re-stringified JSON. Most frameworks
  consume the body once, so read it as text first.
- **Lowercase hex, compared as bytes.** Decode both sides with
  `Buffer.from(x, 'hex')`, check lengths, then `timingSafeEqual`.
- **Check timestamp freshness.** Without it a captured request can be
  replayed.
- **`data.id` alone isn't a unique event key.** One challenge sends
  `IN_PROGRESS` then `PASS` with the same `data.id`. Deduplicate on
  `eventType`, `data.id`, and the state, or make handlers idempotent.
- **Webhook secret ≠ API key.**
- **Return 200 for unknown events.** k-ID adds event types and fields
  without notice; a `4xx` there breaks nothing for k-ID but hides the
  event from you.
- **The Test event is the diagnostic.** If Test returns `401`, the
  secret or HMAC is wrong, and no real event will be accepted.
- **Product-level sessions arrive on `Challenge.StateChange`.** Waiting
  for `Session.Created` after an age check means waiting forever.
- **`Session.Delete` is terminal.** Don't refresh the deleted session;
  clear it.
- **`AgeAssurance.Result` is deprecated.** A CDK integration reads age
  assurance outcomes from `Challenge.StateChange`.
- **Per-product keys.** When one endpoint serves several products, use
  `data.productId` to choose the API key for follow-up calls.

## Defaults

- Signature: HMAC-SHA256 over `timestamp + rawBody`, lowercase hex,
  byte comparison with `timingSafeEqual`.
- Timestamp tolerance: 5 minutes.
- Dedup TTL: 24 hours, in a persistent store.
- Invalid signature: `401`. Unknown event: `200`.
- Synchronous path: under 100 ms; everything else queued.

## Validation step

1. Send **Test** from Compliance Studio → `200`.
2. Tamper with the signature → `401`.
3. Replay the same `Challenge.StateChange` twice → applied once.
4. Pass a product-level age check in test mode → the receiver stores
   `data.sessionId`, and `/session/get` returns the session.
5. Pass a feature-level check → the permission shows `enabled: true`
   in the app within 30 seconds.
6. Change a test child's permission in Family Connect →
   `Session.ChangePermissions` arrives and the app reflects it.
7. Delete a test session → `Session.Delete` arrives and the stored
   `sessionId` is cleared.

## Next steps

- Refreshing permissions in the app → [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md).
- Adaptive Access challenges → [`k-id-age-verification`](../k-id-age-verification/SKILL.md).
- Parental consent → [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md).
- Server store and key placement → [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md).

Canonical references:
- [Webhooks](https://docs.k-id.com/webhooks)
- [Webhooks overview](https://docs.k-id.com/events/webhooks/overview)
- [`Challenge.StateChange`](https://docs.k-id.com/events/webhooks/event-types/challenge-statechange)
- [`Session.ChangePermissions`](https://docs.k-id.com/events/webhooks/event-types/session-changepermissions)
- [`Session.Delete`](https://docs.k-id.com/events/webhooks/event-types/session-delete)
- [`Session.Unlink`](https://docs.k-id.com/events/webhooks/event-types/session-unlink)
- [`Verification.Revoke`](https://docs.k-id.com/events/webhooks/event-types/verification-revoke)
- [`Test`](https://docs.k-id.com/events/webhooks/event-types/test)
