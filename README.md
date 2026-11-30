# k-ID Agent Skills

Agent Skills for integrating k-ID — age-appropriate compliance as a service —
into your app, game, or platform. These skills cover the full range of
jurisdictional regimes a k-ID integration can be configured for:

- **COPPA** (US)
- **GDPR-Kids** (EU)
- **UK AADC** and the **UK Online Safety Act** (highly effective age assurance for 18+ features)
- **Brazil ECA Digital** (loot-boxes and targeted ads at 18, direct marketing at 12)
- **Australia Online Safety Act** (social media minimum age)
- Other regional regimes configured in k-ID Compliance Studio

They follow the open [Agent Skills specification](https://agentskills.io/specification)
and work with 35+ AI coding agents including Claude Code, Cursor, OpenAI
Codex, GitHub Copilot, Gemini CLI, and others.

Canonical reference for API shapes and endpoints remains
[`docs.k-id.com`](https://docs.k-id.com). These skills encode integration
patterns, compliance invariants, and known pitfalls — not API documentation.

## One integration: the k-ID CDK

Every k-ID integration these skills build is a **CDK integration**: an
age gate creates a k-ID session, the session carries per-feature
permissions, and k-ID's compliance engine decides when a user needs
parental consent or has to prove their age.

**Age gate → (parental consent | product-level age assurance) →
session → permissions → (parental consent | feature-level age
assurance) per feature.**

### Age assurance with Adaptive Access

[Adaptive Access](https://docs.k-id.com/concepts/adaptive-access) is how
the CDK runs age assurance. k-ID decides when a user must prove their
age, runs the check, and saves the result on the session. The app reads
permissions; it never decides who must verify.

- **Product-level age assurance** asks at the age gate: `/age-gate/check`
  returns `CHALLENGE_AGE_GATE_AGE_ASSURANCE`, and k-ID creates the
  session after the user passes. For products where the whole product
  needs proof of age.
- **Feature-level age assurance** asks when the user reaches a protected
  feature: the permission carries a `verifiedAgeThreshold`, and
  `/session/upgrade` returns `CHALLENGE_SESSION_UPGRADE_BY_AGE_ASSURANCE`.
  For products where only some features need a verified age (Brazil
  loot boxes and targeted ads, UK OSA 18+ features).

Both are turned on per market in Compliance Studio, and the integration
code stays the same when the settings change.

### Two UI approaches

- **Custom UX** (the default). Build the age gate, consent screen, and
  permission UI yourself and call `/age-gate/check`,
  `/challenge/send-email`, `/session/upgrade`, and the rest from your
  server. Renders inline, matches the product, and works on every
  platform k-ID supports, including Unity, consoles, and native desktop
  apps where iframes aren't practical.
- **Widgets** (fast-path fallback). k-ID's drop-in widgets for the age
  gate and the end-to-end flow (age gate + parental consent + data
  notices + permissions + preferences). Choose them when the integration must be small and fast to
  ship.

The router picks the right pattern from the user's intent. See
[Choose integration](https://docs.k-id.com/get-started/choose-integration)
for the canonical comparison.

## What's in here

Eight k-ID integration skills, designed to work together:

| Skill | Purpose |
|---|---|
| `k-id-integration` | Router. Picks custom UX or widgets and the right sibling skills, and chooses product-level or feature-level Adaptive Access. |
| `k-id-age-gate` | Entry point: `/age-gate/get-requirements`, `/age-gate/check`, jurisdiction detection, platform age signals, and every outcome, including the product-level age assurance challenge. |
| `k-id-consent-and-challenges` | Parental consent for minors (QR + OTP + email + direct link), guardian upgrade challenges, and top-level challenge polling. |
| `k-id-age-verification` | Age assurance with Adaptive Access: product-level checks at the age gate and feature-level checks for `verifiedAgeThreshold` permissions (UK OSA 18+, Brazil ECA Digital, Australia social media age), plus result handling and recovery. |
| `k-id-sessions-and-permissions` | Rendering and enforcing `session.permissions`, `/session/upgrade` routing by challenge type, permission discovery, and session refresh. |
| `k-id-webhooks` | Webhook signature verification, at-least-once handling, and `Challenge.StateChange` / `Session.*` event handlers. |
| `k-id-server-trust-boundary` | Companion: API key placement, purpose-built server routes or an allowlisted proxy, k-ID sessions bound to the app's user, pre-flight checks. |
| `k-id-mobile-native` | Companion: iOS / Android / Unity platform age signals, system-browser surfaces for AgeKeys, and deep-link returns. |

### Neimo MCP skills (prefix `neimo-`)

A separate family of skills that **orchestrate the [Neimo MCP](https://neimo.k-id.com)** rather than the k-ID API. Use these when the agent needs to research children's-digital-safety regulation across multiple markets (COPPA, GDPR Art. 8, UK OSA, Brazil ECA Digital, AU social-media min-age, etc.) before or after touching k-ID itself.

| Skill | Purpose |
|---|---|
| `neimo-compliance-audit` | Multi-market compliance audit. Orchestrates Neimo's `lookup_regulation`, `compare_regulations`, `lookup_state_laws`, `search_kb_semantic`, `search_primary_sources`, `lookup_market_insights` to produce a structured findings document with citations and a tiered must / should / consider obligations table. |
| `regulatory-watch` | Detect regulatory drift in an existing compliance artefact (control register, DPIA, jurisdiction pack). Parses xlsx/csv/docx/md, queries neimo. MCP, web-confirms named instruments, emits NEW / AMENDED / NOW-STALE / DEPRECATED findings with citations. |
| `pp-tunas-risk-assessment` | Indonesia PP Tunas (PP No. 17/2025 + Permen 9/2026) child-safety risk-level self-assessment per Kepmen 142/2026. Screens Appendix I scope, scores 58 coded Assessment Parameters across seven statutory aspects, computes HIGH-RISK / LOW-RISK determination, and produces the fileable worksheet plus a supplementary k-ID enforcement layer. |
| `regulation-tutor` | Personalized tutor for online-safety and children's-privacy regulation. Runs intake, then teaches turn by turn from live neimo. MCP results — as an interactive explorer, guided conversation, presentation, quiz, or cheat-sheet — always citing sources. Use when the user wants to learn or be trained on youth-safety / kids-privacy rules. |

**Prerequisite:** a Neimo MCP connection. Get a free trial key at [neimo.k-id.com/connect](https://neimo.k-id.com/connect). Without it the agent will report `"Neimo MCP not configured"` and stop.

### Neimo design skills

A separate family of skills that **produce Neimo-styled HTML deliverables** rather than calling the k-ID API or the Neimo MCP. Use these when the agent is asked to build a visual asset (client blueprint, data story, presentation deck, blog diagram, or marketing mock).

| Skill | Purpose |
|---|---|
| `neimo-design-system` | Neimo's visual design system for HTML deliverables. Defines the shared design DNA (grain, typography, color semantics, components) and five asset modes (Client Blueprint, Data Story, Presentation Deck, Blog Diagram, Marketing Mock) with their tokens, layouts, and component libraries. Activates on "data story", "client blueprint", "Neimo look", and similar visual-asset requests. |

## Install

### Claude Code (plugin marketplace — fastest)

```bash
/plugin marketplace add https://github.com/kidentify/skills
/plugin install k-id-skills@kidentify
```

For just the neimo. MCP and design skills (skip the k-ID integration bundle), swap the install line for:

```bash
/plugin install neimo-skills@kidentify
```

### Cursor, Codex, Copilot, Gemini CLI, and most other agents

Clone into your project's `.agents/skills/` directory:

```bash
mkdir -p .agents/skills
git clone --depth 1 https://github.com/kidentify/skills.git .agents/k-id-skills-tmp
cp -r .agents/k-id-skills-tmp/skills/* .agents/skills/
rm -rf .agents/k-id-skills-tmp
```

For tool-specific GUI install paths, slash commands, and verification
steps, see the full install matrix on
[docs.k-id.com/get-started/agent-skills](https://docs.k-id.com/get-started/agent-skills).

### Airgapped or no-git environments

Download the repo as a ZIP via the green "Code" button on GitHub, extract,
and copy the `skills/` contents into your tool's skills directory.

## How it works

The `k-id-integration` router is the first skill that activates on any k-ID
integration request. Based on the user's question, it points the agent at
the right feature skill (age gate, consent, verification, etc.), which in
turn may pull in companion skills (trust boundary, mobile native).

Each skill is self-contained: a `SKILL.md` with invariants and gotchas
inline, plus focused reference material in `references/` when the agent
needs more detail on demand.

## Design principles

- **Doc-first.** API request/response shapes come from
  [`docs.k-id.com`](https://docs.k-id.com). Skills encode patterns and
  pitfalls, not endpoints.
- **Invariants inline, reference on demand.** The highest-value content —
  the rules that prevent real, shipped bugs — lives directly in each
  `SKILL.md`. Detailed reference material is loaded only when needed.
- **Calibrated prescriptiveness.** Exact commands for fragile operations
  (API bodies, signature verification). Higher freedom for UI adaptation.
- **Defaults, not menus.** One recommended path per choice point; escape
  hatches noted where they matter.
- **Validate your work.** Every skill ends with a verification step so
  the agent confirms the integration is actually working.

## Contributing

This repository is closed to external contributions. To report a bug or
request a correction, open an issue on GitHub or email
`developers@k-id.com`.

## License and acceptable use

Licensed under the **Apache License 2.0** — see [`LICENSE`](./LICENSE).

Additional acceptable-use terms apply: these skills may not be used or
modified to circumvent age verification, parental consent, or other
child-protection controls, and your use of the k-ID API and hosted services
remains governed by your MSA. See [`NOTICE`](./NOTICE) for the full
acceptable-use policy and additional terms.

## Related

- [k-ID Developer Hub](https://docs.k-id.com) — canonical API reference
- [Agent Skills specification](https://agentskills.io/specification) — format these skills follow
- [Agent Skills client showcase](https://agentskills.io/clients) — compatible AI tools
