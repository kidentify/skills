---
name: k-id-integration
description: "Router for k-ID CDK integration work. Activates when the user is building, planning, or debugging a k-ID integration, or adding age-appropriate compliance (COPPA, GDPR-Kids, UK AADC, UK Online Safety Act, Brazil ECA Digital, Australia social-media minimum age, or similar) to an app, game, site, or platform. Also activates on \"age gate\", \"parental consent\", \"age assurance\", \"age verification\", \"Adaptive Access\", \"verifiedAgeThreshold\", \"widget\", and \"custom age gate\". Every integration is a CDK integration: age gate, session, permissions, parental consent, and Adaptive Access (product-level proof at the age gate, feature-level proof at /session/upgrade). Picks custom UX (default) or k-ID widgets, then loads the right sibling skills. Not for Compliance Studio configuration on its own or generic age ratings."
license: Apache-2.0
metadata:
  version: "2.0.0"
  vendor: k-ID
---

# k-ID Integration Router

This skill is the entry point for any k-ID integration task. Every
integration these skills build is a **CDK integration**: an age gate
creates a k-ID session, the session carries per-feature permissions,
and k-ID's compliance engine decides when a user needs parental
consent or has to prove their age. This skill picks the sibling skills
the task needs and tells the agent to load them.

## When to use

Use this skill when any of the following is true:

- The user says "integrate k-ID", "kidentify", "add an age gate",
  "parental consent", "age verification", "age assurance", "Adaptive
  Access", or "verified age threshold".
- The user mentions an age-appropriate compliance regime: COPPA,
  GDPR-Kids, UK AADC, **UK Online Safety Act**, **Brazil ECA
  Digital**, **Australia social media minimum age**, or similar. One
  CDK integration covers all of them. Market rules come from k-ID and
  the product's Compliance Studio settings, not from branching in the
  app.
- The user references `docs.k-id.com`, Compliance Studio
  (`portal.k-id.com`), Family Connect (`family.k-id.com`),
  `asktoplay.com`, the `game-api.k-id.com` or `game-api.test.k-id.com`
  hosts, or any `/age-gate/`, `/session/`, `/challenge/`, or `/widget/`
  endpoint.
- The user is building anything child-facing or age-restricted and
  asks about compliance without naming k-ID.

If the task is only Compliance Studio configuration (permissions,
market overrides, verification methods, trusted-adult preferences),
it's a dashboard task, not an integration task. Point the user to
[Compliance Studio](https://docs.k-id.com/compliance-studio/overview)
and don't write code.

## The CDK flow

**Age gate → (parental consent | product-level age assurance) →
session → permissions → (parental consent | feature-level age
assurance) per feature.**

1. Your server calls
   [`POST /age-gate/check`](https://docs.k-id.com/api/endpoints/check-age-gate)
   with the user's jurisdiction and claimed age.
2. k-ID answers `PASS` (session), `CHALLENGE` (parental consent or
   age assurance first), `PASS_WITH_CHALLENGE` (session plus a pending
   consent challenge), or `PROHIBITED`.
3. The app turns features on from each permission's `enabled` value.
4. When the user reaches a locked feature, your server calls
   [`POST /session/upgrade`](https://docs.k-id.com/api/endpoints/upgrade-session).
   k-ID enables it, asks a guardian, or asks the user to prove their
   age.

## Adaptive Access: how CDK runs age assurance

[Adaptive Access](https://docs.k-id.com/concepts/adaptive-access)
means **k-ID decides when a user must prove their age**, runs the
check, and saves the result on the session. The app never decides who
must verify and never interprets a verification result. It reads
permissions.

| | Product-level age assurance | Feature-level age assurance |
|---|---|---|
| When it runs | At the age gate, before the session exists | When the user reaches a protected feature |
| Who is asked | Every user who claims an age at or above the trigger age | Users old enough for a feature that needs a verified age in their market |
| Endpoint | `POST /age-gate/check` | `POST /session/upgrade` |
| Challenge type | `CHALLENGE_AGE_GATE_AGE_ASSURANCE` | `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE` |
| After a pass | k-ID creates the session | The permission is enabled on the existing session |
| Compliance Studio | **Product-level access** | **Feature-level access** |

Both are switched on in Compliance Studio under
**Engine & Overrides** > **Edit Global Rules**, per market if needed. A product can use
either, both, or neither, and the integration code doesn't change
when the settings do. See
[Configure Adaptive Access](https://docs.k-id.com/compliance-studio/adaptive-access).

Pick the entry point from the product, not from the regulation name:

- **The whole product needs proof of age** (an adults-only app, an
  18+ community): product-level. Users at or above the trigger age
  verify before they get a session.
- **Only some features need a verified age** (paid loot boxes or
  targeted ads in Brazil, an 18+ area inside a general product):
  feature-level. Users sign up normally and verify only when they
  reach the feature. Most products only need this one.

Both are covered by [`k-id-age-verification`](../k-id-age-verification/SKILL.md).

## Two UI approaches

Within the CDK there is a second choice: **custom UX** or **widgets**.
Both use the same compliance engine; the difference is how much UI
k-ID renders.

### Custom UX (the default)

Build the age gate, consent screen, and permission UI yourself and
call the APIs from your server:
[`/age-gate/get-requirements`](https://docs.k-id.com/api/endpoints/get-age-gate-requirements),
[`/age-gate/check`](https://docs.k-id.com/api/endpoints/check-age-gate),
[`/challenge/send-email`](https://docs.k-id.com/api/endpoints/send-email),
[`/challenge/generate-otp`](https://docs.k-id.com/api/endpoints/generate-otp),
[`/session/upgrade`](https://docs.k-id.com/api/endpoints/upgrade-session).
Custom UI renders inline, matches the product's look, and works on
every platform k-ID supports, including consoles, Unity, and native
desktop apps where iframes aren't practical. Age assurance itself
always runs on k-ID's hosted page (`challenge.url`); the custom part is
everything around it.

### Widgets (fast-path fallback)

k-ID's pre-built widgets render in an iframe or system browser and
carry their step's compliance logic:

- [`/widget/generate-age-gate-url`](https://docs.k-id.com/api/endpoints/generate-age-gate-url):
  the age gate, including product-level age assurance when it applies.
- [`/widget/generate-e2e-url`](https://docs.k-id.com/api/endpoints/generate-e-2-eurl):
  age gate, parental consent, data notices, permissions, and parental
  preferences in one flow.

The standalone data notices widget (`/widget/generate-direct-notices-url`)
and permission management widget
(`/widget/generate-manage-session-permissions-url`) are deprecated; don't
start new work on them. Permission upgrades use `/session/upgrade` and
its `challenge.url`.

Choose widgets when the integration must be small and fast to ship:
proofs of concept, internal tools, early-stage games. Custom and
widgets can coexist, for example the end-to-end widget at sign-up with
custom `/session/upgrade` handling for features later. See
[Choose integration](https://docs.k-id.com/get-started/choose-integration)
and [Embedded flow](https://docs.k-id.com/cdk/embedded-flow).

## Routing rules

Load every skill whose row matches. Feature skills compose.

| User intent | Load |
|---|---|
| Age gate UI, `/age-gate/get-requirements`, `/age-gate/check`, jurisdiction detection, age gate widget | `k-id-age-gate` |
| Parental consent screen, QR / OTP / email, `CHALLENGE_PARENTAL_CONSENT`, `CHALLENGE_SESSION_UPGRADE`, challenge polling | `k-id-consent-and-challenges` |
| Proof of age at entry: adults-only product, `CHALLENGE_AGE_GATE_AGE_ASSURANCE` | `k-id-age-verification` + `k-id-age-gate` |
| Proof of age at a feature: `verifiedAgeThreshold`, `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`, UK OSA 18+ features, Brazil ECA Digital loot boxes / targeted ads, Australia social media age | `k-id-age-verification` + `k-id-sessions-and-permissions` |
| Rendering and enforcing `session.permissions`, `/session/upgrade`, permission discovery, session refresh | `k-id-sessions-and-permissions` |
| Webhook receiver, signature verification, `Challenge.StateChange`, `Session.ChangePermissions`, `Session.Delete` | `k-id-webhooks` |

Two companion skills apply across feature work:

| Concern | Load |
|---|---|
| API key placement, the server routes the client calls, binding a k-ID session to the app's user, test vs live URL | `k-id-server-trust-boundary` |
| iOS / Android / Unity, platform age signals, system-browser surfaces, deep-link returns | `k-id-mobile-native` |

## Default order for a new integration

1. **`k-id-server-trust-boundary`**: key placement, server routes,
   session binding, and the test vs live URL, before anything else.
2. **`k-id-age-gate`**: the entry flow. Everything else assumes a
   session or a pending challenge.
3. Whichever of `k-id-consent-and-challenges`,
   `k-id-age-verification`, `k-id-sessions-and-permissions`, and
   `k-id-webhooks` the task needs. Production integrations need
   `k-id-webhooks`.
4. `k-id-mobile-native` only for iOS, Android, or Unity targets.

## Gotchas

- **The app never decides who must verify.** Don't hard-code
  thresholds, markets, or "users over 18 must verify" rules. Branch on
  the API's `status` and `challenge.type`, and read each permission's
  `enabled`, `managedBy`, and `verifiedAgeThreshold`. Thresholds change
  in Compliance Studio without a code change.
- **Parental consent and age assurance are different challenges.**
  `CHALLENGE_PARENTAL_CONSENT` and `CHALLENGE_SESSION_UPGRADE` go to a
  trusted adult. `CHALLENGE_AGE_GATE_AGE_ASSURANCE` and
  `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE` go to the user. Showing
  the parent screen for an age assurance challenge (or the reverse)
  strands the user.
- **A threshold permission can still be guardian-managed.** Between a
  permission's minimum age and its `verifiedAgeThreshold`, it's
  `managedBy: GUARDIAN` and a parent can consent. At or above the
  threshold it's `managedBy: PLAYER` and only age assurance unlocks it.
  Read `managedBy`; don't infer it from the threshold.
- **`ageAssuranceRequired` from `/age-gate/get-requirements` doesn't
  predict a challenge.** It's a reporting value. Branch on the
  `/age-gate/check` response.
- **Redirects and DOM messages aren't results.** Confirm every
  challenge outcome on the server with the `Challenge.StateChange`
  webhook or `GET /challenge/get-status`, then read the session.
- **Run permission discovery before writing gating code.** The real
  permission names come from the product's session, not from examples
  or starter packs.
- **Don't invent endpoint shapes.** Request and response bodies come
  from [`docs.k-id.com/api`](https://docs.k-id.com/api/overview). The
  feature skills link the exact endpoint pages.
- **Requests for a standalone, sessionless age check get Adaptive
  Access.** These skills build CDK integrations only. A product that
  needs one proof of age at entry uses product-level age assurance; it
  still gets a session, which is what lets features and markets change
  later without new code.
- **Default to custom UX.** Drop to a widget only when speed of
  integration matters more than visual fit.

## Doc-first contract

Feature skills encode patterns and invariants. API shapes come from
[`docs.k-id.com`](https://docs.k-id.com). Check field names against the
endpoint reference before sending a request.

## Validation step

Before declaring an integration done:

1. A fresh session from `/age-gate/check` returns the expected
   `ageCategory`, `jurisdiction`, and `permissions`.
2. Every response branch is handled: `PASS`, `PASS_WITH_CHALLENGE`,
   `PROHIBITED`, and `CHALLENGE` with each `challenge.type` the
   product can receive.
3. With product-level access on in test mode, a claimed age at or
   above the trigger age returns `CHALLENGE_AGE_GATE_AGE_ASSURANCE`
   with no session, and the session appears only after the server sees
   `PASS`.
4. With feature-level access on, a permission with a
   `verifiedAgeThreshold` stays locked until `/session/upgrade` and a
   passed check, and a second upgrade for it returns no challenge.
5. The server rejects privileged requests unless the k-ID session
   bound to the caller has the required permission enabled.

If any check fails, load `k-id-server-trust-boundary` and run its
pre-flight checklist.

## Next steps

- [`k-id-age-gate`](../k-id-age-gate/SKILL.md)
- [`k-id-consent-and-challenges`](../k-id-consent-and-challenges/SKILL.md)
- [`k-id-age-verification`](../k-id-age-verification/SKILL.md)
- [`k-id-sessions-and-permissions`](../k-id-sessions-and-permissions/SKILL.md)
- [`k-id-webhooks`](../k-id-webhooks/SKILL.md)
- [`k-id-server-trust-boundary`](../k-id-server-trust-boundary/SKILL.md)
- [`k-id-mobile-native`](../k-id-mobile-native/SKILL.md)

Canonical references:
- [CDK overview](https://docs.k-id.com/cdk/overview)
- [Adaptive Access](https://docs.k-id.com/concepts/adaptive-access)
- [Choose integration](https://docs.k-id.com/get-started/choose-integration)
- [Pre-launch checklist](https://docs.k-id.com/cdk/prelaunch-checklist)
