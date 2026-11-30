---
name: k-id-server-trust-boundary
description: >
  Companion skill for every k-ID CDK integration. Keeps the API key and webhook secret on the server, exposes k-ID to the client only through purpose-built server routes or a strict allowlisted proxy (method, path, and query handled explicitly), binds each k-ID sessionId and challengeId to the app's own logged-in user in a server-side store so privileged routes never trust an ID from the request, enforces `permissions[name].enabled === true` against that bound session, and runs pre-flight checks that catch test-vs-live key and URL mismatches. Use at the start of any k-ID integration, whenever the user asks where the API key goes or how the client should reach k-ID, when writing a server route that checks a k-ID permission, or when diagnosing 401s. Pair with k-id-age-gate, k-id-consent-and-challenges, k-id-age-verification, k-id-sessions-and-permissions, or k-id-webhooks.
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Server Trust Boundary

Every k-ID integration has one trust boundary: **your server**. The API
key and webhook secret live there and never reach a browser or a mobile
binary. The server decides which k-ID calls a client may cause, fills
in the k-ID `sessionId` and `challengeId` from its own records for the
logged-in user, and enforces permissions on privileged routes.

Two failures this skill exists to prevent:

1. **An open proxy stamped with your secret key.** A route that
   forwards any client-chosen path to k-ID with `KID_API_KEY` attached
   lets anyone call any endpoint as your product.
2. **Trusting a `sessionId` from the request.** Looking up whatever
   session ID the client sent proves only that *that* k-ID session has
   a permission, not that it belongs to the caller. Any user who learns
   another user's session ID gets their permissions.

## When to use

Use this skill when the user is:

- Starting a new k-ID integration (load it first).
- Placing the API key, webhook secret, or base URL.
- Deciding how the client reaches k-ID (routes or a proxy).
- Writing a server route that checks a k-ID permission.
- Diagnosing 401s that look like code bugs but are test-vs-live
  mismatches.
- Writing the pre-flight checklist.

## Core steps

### 1. Environment variables: server-only

```bash
KID_API_KEY=<from Compliance Studio Developer Settings, per product>
KID_API_BASE_URL=https://game-api.test.k-id.com/api/v1   # test mode
# KID_API_BASE_URL=https://game-api.k-id.com/api/v1      # live
KID_WEBHOOK_SECRET=<from Compliance Studio Developer Settings, per product>
```

- Never prefix with `NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, or any
  other client-exposed prefix.
- Test and live keys aren't interchangeable. A test key against the
  live host (or the reverse) returns `401`.
- Keys are per product. With several products, keep one key per
  product and pick it by product, including when handling webhooks.

Reference: [Authentication](https://docs.k-id.com/api/authentication).

### 2. Bind k-ID state to the app's own user

The server keeps a record per app user:

```ts
type KidState = {
  sessionId?: string;        // set on PASS, PASS_WITH_CHALLENGE, or a challenge PASS
  challengeId?: string;      // the open challenge, if any
  jurisdiction: string;      // detected on the server
  enteredAge?: number;       // or enteredDob, for re-checks after a challenge
};
// getKidState(userId) / saveKidState(userId, state), in your DB or a server-side session store
```

- **Apps with their own login** key this by the authenticated user ID.
- **Apps without a login** create a server-side app session at the age
  gate (a random ID in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie)
  and key the record by that.
- Write `sessionId` / `challengeId` only from k-ID responses your server
  received: `/age-gate/check`, `/session/upgrade`, `Challenge.StateChange`
  webhooks (matched to the user by the stored `challengeId`), or
  `/challenge/get-status`.
- The client may display IDs, but the server never reads them from a
  request to decide anything.

### 3. Server routes: purpose-built, not a passthrough

Prefer one small route per thing the client does. Each route
authenticates the caller, loads that caller's `KidState`, calls k-ID
with the stored IDs, and returns only what the UI needs.

```ts
// lib/kid.ts — server-only
import 'server-only';

const BASE = process.env.KID_API_BASE_URL!;   // includes /api/v1
const KEY = process.env.KID_API_KEY!;

export async function kidApi<T>(
  method: 'GET' | 'POST',
  path: string,                                    // e.g. 'session/get'
  { query, body }: { query?: Record<string, string>; body?: unknown } = {},
): Promise<{ status: number; data: T }> {
  const url = new URL(`${BASE}/${path}`);
  for (const [k, v] of Object.entries(query ?? {})) url.searchParams.set(k, v);
  const res = await fetch(url, {
    method,
    headers: {
      Authorization: `Bearer ${KEY}`,
      ...(body ? { 'Content-Type': 'application/json' } : {}),
    },
    body: body ? JSON.stringify(body) : undefined,
    cache: 'no-store',
  });
  const text = await res.text();
  let data: unknown = null;
  try { data = text ? JSON.parse(text) : null; } catch { /* non-JSON error body */ }
  return { status: res.status, data: data as T };
}
```

```ts
// app/api/kid/age-gate/route.ts
import { kidApi } from '@/lib/kid';

export async function POST(req: Request) {
  const user = await requireAppUser(req);                 // your auth or app-session cookie; 401 if absent
  const { age } = await req.json();
  if (!Number.isInteger(age) || age < 0 || age > 150) return new Response('bad age', { status: 400 });

  const jurisdiction = await detectJurisdiction(req);     // server-side; never from the body
  const { status, data } = await kidApi<any>('POST', 'age-gate/check', {
    body: { jurisdiction, age },
  });
  if (status !== 200) return new Response('age gate unavailable', { status: 502 });

  await saveKidState(user.id, {
    jurisdiction,
    enteredAge: age,
    sessionId: data.session?.sessionId,
    challengeId: data.challenge?.challengeId,
  });

  return Response.json({
    status: data.status,                                  // PASS | PASS_WITH_CHALLENGE | CHALLENGE | PROHIBITED
    prohibitedReason: data.prohibitedReason,
    challenge: data.challenge && {
      type: data.challenge.type,
      url: data.challenge.url,
      oneTimePassword: data.challenge.oneTimePassword,
    },
    permissions: data.session?.permissions ?? [],
  });
}
```

```ts
// app/api/kid/upgrade/route.ts
export async function POST(req: Request) {
  const user = await requireAppUser(req);
  const state = await getKidState(user.id);
  if (!state?.sessionId) return new Response('no session', { status: 409 });

  const { permission } = await req.json();
  const current = await kidApi<any>('GET', 'session/get', { query: { sessionId: state.sessionId } });
  if (!current.data?.permissions?.some((p: any) => p.name === permission)) {
    return new Response('unknown permission', { status: 400 });
  }

  const { data } = await kidApi<any>('POST', 'session/upgrade', {
    body: {
      sessionId: state.sessionId,                         // from the server store, not the request
      requestedPermissions: [{ name: permission }],
      options: { redirectUrl: `${process.env.APP_URL}/kid/return` },
    },
  });
  if (data.challenge) await saveKidState(user.id, { ...state, challengeId: data.challenge.challengeId });
  return Response.json({ challenge: data.challenge ?? null, permissions: data.session?.permissions ?? [] });
}
```

The same shape covers the rest: `GET /api/kid/session` (reads the bound
session), `GET /api/kid/challenge-status` (reads the bound
`challengeId`), `POST /api/kid/consent-email` (sends for the bound
challenge).

### 4. If you need a generic proxy, make it an allowlist

Some apps want one catch-all route. Then the allowlist, the methods,
the query handling, caller auth, and ID injection all live **in the
route**, not in surrounding prose:

```ts
// app/api/kid/[...path]/route.ts
import { kidApi } from '@/lib/kid';

type Rule = {
  method: 'GET' | 'POST';
  inject?: 'sessionId' | 'challengeId';   // filled from the server store, overriding the client
  query?: readonly string[];              // GET params the client may pass through
  body?: readonly string[];               // POST fields the client may pass through
};

const ALLOW: Record<string, Rule> = {
  'session/get':             { method: 'GET',  inject: 'sessionId' },
  'challenge/get-status':    { method: 'GET',  inject: 'challengeId' },
  'challenge/generate-otp':  { method: 'POST', inject: 'challengeId' },
  'challenge/send-email':    { method: 'POST', inject: 'challengeId', body: ['email', 'locale'] },
};
// /age-gate/check and /session/upgrade get purpose-built routes (step 3):
// the server must set jurisdiction, validate input, and store the result.

async function handle(req: Request, segments: string[], method: 'GET' | 'POST') {
  const path = segments.join('/');
  const rule = ALLOW[path];
  if (!rule || rule.method !== method) return new Response('not found', { status: 404 });

  const user = await requireAppUser(req);                 // 401 if absent
  const state = await getKidState(user.id);

  const injected: Record<string, string> = {};
  if (rule.inject) {
    const id = state?.[rule.inject];
    if (!id) return new Response(`no ${rule.inject}`, { status: 409 });
    injected[rule.inject] = id;
  }

  if (method === 'GET') {
    const incoming = new URL(req.url).searchParams;
    const query: Record<string, string> = {};
    for (const k of rule.query ?? []) { const v = incoming.get(k); if (v !== null) query[k] = v; }
    const { status, data } = await kidApi('GET', path, { query: { ...query, ...injected } });
    return Response.json(data, { status });
  }

  const raw = await req.json().catch(() => ({}));
  const body: Record<string, unknown> = {};
  for (const k of rule.body ?? []) if (k in raw) body[k] = raw[k];
  const { status, data } = await kidApi('POST', path, { body: { ...body, ...injected } });
  return Response.json(data, { status });
}

type Ctx = { params: Promise<{ path: string[] }> };
export async function GET(req: Request, ctx: Ctx)  { return handle(req, (await ctx.params).path, 'GET'); }
export async function POST(req: Request, ctx: Ctx) { return handle(req, (await ctx.params).path, 'POST'); }
```

Anything not in `ALLOW` is a `404`. Client-supplied `sessionId` and
`challengeId` are dropped and replaced from the store. Add entries only
for endpoints the app actually uses.

### 5. Enforce permissions against the bound session

```ts
export async function POST(req: Request) {
  const user = await requireAppUser(req);                 // who is calling, from your auth
  if (!user) return new Response('unauthenticated', { status: 401 });

  const state = await getKidState(user.id);               // their k-ID session, from your store
  if (!state?.sessionId) return new Response('forbidden', { status: 403 });

  const session = await getKidSessionCached(state.sessionId);
  const allowed =
    session?.permissions?.find((p: { name: string }) => p.name === 'voice-chat')?.enabled === true;
  if (!allowed) return new Response('forbidden', { status: 403 });

  // ... privileged work ...
}
```

- `sessionId` comes from the caller's record, never from `req.json()`,
  a header, or a query string.
- A missing permission is `false`. Never default-allow a name that
  isn't in the array.
- Treat a `404` from `/session/get` (or a `Session.Delete` webhook) as
  no session: clear the stored `sessionId` and deny.

### 6. Cache session reads carefully

`/session/get` on every request adds latency and rate-limit exposure. A
short (about 30 seconds) server-side cache keyed by `sessionId` is
usually safe. Invalidate on:

- Any webhook for that session (`Session.ChangePermissions`,
  `Session.Delete`, a `Challenge.StateChange` that names it).
- A `/session/upgrade` that returned enabled permissions.
- Any `401` or `404` from k-ID.

Serverless instances don't share memory; use Redis or similar for a
cross-instance cache.

### 7. Pre-flight checklist: run before wiring features

```bash
# 1. Is the env loaded? (prints booleans, never the key)
node -e "console.log({ key: !!process.env.KID_API_KEY, url: process.env.KID_API_BASE_URL })"

# 2. Do the key and host match?
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer $KID_API_KEY" \
  "$KID_API_BASE_URL/session/get?sessionId=00000000-0000-0000-0000-000000000000"
# 400 or 404: key and host match; look elsewhere.
# 401: test/live mismatch or wrong product key. Fix before continuing.
```

3. Send a **Test** webhook from Compliance Studio; your receiver
   returns `200` (see [`k-id-webhooks`](../k-id-webhooks/SKILL.md)).
4. Run permission discovery against a fresh test session and diff the
   names your code references.
5. Search the client bundle for `KID_API_KEY` and the key's value; no
   matches.

Reference: [Testing](https://docs.k-id.com/concepts/testing).

## Gotchas

- **The allowlist lives in the code.** A wildcard proxy with an
  "allowlist this in production" comment ships as a wildcard.
- **Forward methods and query strings deliberately.** k-ID reads such
  as `/session/get` and `/challenge/get-status` are `GET` with query
  parameters. A POST-only proxy that forwards the body breaks them.
- **Never trust IDs from the client.** `sessionId` and `challengeId`
  come from the server store for the authenticated caller.
- **Jurisdiction is the server's call.** Detect it on the server; don't
  accept it from the request body.
- **The API key is per product and per mode.** A `401` is almost
  always a mismatch, not a transient error. Don't retry it.
- **Webhook secret ≠ API key.** Different values, different jobs.
- **Don't log the key**, even partially; error reports and support
  tickets leak it.
- **Mobile binaries are clients.** The app talks to your server, never
  to k-ID. See [`k-id-mobile-native`](../k-id-mobile-native/SKILL.md).
- **Build URLs from the base plus path.** `new URL('/session/get', base)`
  drops the `/api/v1` prefix; concatenate `${BASE}/${path}` instead.
- **Rate limits are per key.** Don't load-test with the live key.

## Defaults

- Base URL: `https://game-api.test.k-id.com/api/v1` (test),
  `https://game-api.k-id.com/api/v1` (live).
- Auth header: `Authorization: Bearer ${KID_API_KEY}`.
- Client access: purpose-built routes; an allowlisted proxy only when
  needed, with per-path method, query, and body rules.
- k-ID IDs: stored server-side per app user; injected, never accepted.
- Session cache: about 30 seconds, invalidated by webhooks.
- `401` from k-ID: no retry; check key, host, and product.

## Validation step

1. The client bundle contains no `KID_API_KEY` or key value.
2. The pre-flight `curl` returns `400` or `404`, never `401`.
3. A request to a path not in the allowlist returns `404`, and a `GET`
   path called with `POST` (or the reverse) is rejected.
4. A privileged route returns `401` with no app auth, and `403` when
   the caller's own session lacks the permission.
5. **A request from user A that carries user B's valid `sessionId`
   (in the body, query, or a header) does not authorize as user B.**
   The route uses A's stored session and answers for A.
6. A Compliance Studio **Test** webhook returns `200`.

## Next steps

- [`k-id-age-gate`](../k-id-age-gate/SKILL.md)
- [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md)
- [`k-id-age-verification`](../k-id-age-verification/SKILL.md)
- [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md)
- [`k-id-webhooks`](../k-id-webhooks/SKILL.md)

Canonical references:
- [Authentication](https://docs.k-id.com/api/authentication)
- [Error handling](https://docs.k-id.com/api/error-handling)
- [Testing](https://docs.k-id.com/concepts/testing)
- [API overview](https://docs.k-id.com/api/overview)
