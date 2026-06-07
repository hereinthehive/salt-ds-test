# Salt Design System — Consumer Enablement Proposal

**Status:** Draft for discussion
**Date:** 2026-06-07
**Scope:** Tooling and capabilities to help teams *consume* Salt reliably and consistently

---

## 1. Summary

We propose a set of **pull-model** capabilities — adopted by consuming teams in
their own repos and tools — that make it reliable and consistent to use Salt
**components, patterns, and tokens**.

The centrepiece is a **grounded knowledge layer** (a single source of truth about
Salt) surfaced wherever people work — the IDE, Figma, and general chat assistants —
backed by a **token parity bridge** and a **deterministic lint pack**. Everything
else is sequenced behind those.

This is deliberately a fraction of what is technically possible. The scope was
narrowed by a pragmatic review and then pressure-tested through role-play with a
developer and a designer persona. Both exercises pointed at the same small set of
high-value, low-risk capabilities.

---

## 2. Goals and non-goals

### Goals

1. **Reliable authoring.** Grounded, version-matched answers about components,
   patterns, and tokens, so assistants and people stop guessing or hallucinating.
2. **Consistent usage.** The same correct result across developers, teams, and over
   time — via deterministic checks and shared, versioned config.
3. **One grounded source of truth**, reachable from the IDE, **Figma**, and
   **general chat** — substance and surface treated as equally important.
4. **Owned token parity.** A guaranteed, shared token vocabulary between Figma and
   code (same names, same values), with a clear owner.
5. **First-class designer support** — not a second-hand benefit of disciplining developers.
6. **Assistant portability.** Works across a mixed Claude and Copilot estate.
7. **Frictionless, pull-model adoption.** Version-matched, warn-first, ~one-command
   setup, easy escape hatches; valuable enough per-repo that teams *want* it.
8. **Ethical, access-free signal.** Learn what consumers can't find from knowledge-layer
   query logs, without scanning consuming apps.

### Non-goals

1. **Modifying upstream `salt-ds`.** We operate in the layer we own, not the library.
2. **Scanning, monitoring, or pushing into consuming apps.** No fleet scan, no
   fan-out migration — we assume no privileged app access.
3. **Guaranteeing design fidelity.** This proposal secures *validity* ("is this valid
   Salt?"), not *fidelity* ("does the build match the designed intent?"). Fidelity /
   handoff is a named **future** workstream (§7.5), not a v1 goal.
4. **Producer-side autonomous caretaker agents.** Deferred (§8).
5. **The Analyst / OKR-insight tier.** Deferred (§8).
6. **Replacing existing tooling** (Renovate, Chromatic, biome, changesets). We
   complement and orchestrate, not replace.
7. **Becoming a mandate or hard gate.** Enforcement is opt-in per team; we warn by default.
8. **Owning the Salt component roadmap or building net-new components.**
9. **Per-app or invasive usage telemetry.**

---

## 3. Where we sit

```
upstream salt-ds   →   our enablement layer   →   consuming apps
(we don't control)     (this proposal)            (we influence; limited access)
```

Two consequences shape everything below:

- **We operate in a layer we own**, between upstream Salt and the apps. We are not
  modifying salt-ds itself, so we inherit no OSS-maintainer adoption politics.
- **We cannot assume read/write access to consuming apps.** So we design for
  **publish-and-adopt** (teams pull capabilities in), not **push** (us operating
  on their repos). Anything requiring fleet-wide scanning or fan-out is explicitly
  out of scope for now.

---

## 4. The need

The core consumer need, stated plainly:

> Be able to **reliably and consistently** use Salt components, patterns, and tokens.

Breaking that down:

- **Reliably** = correct at the point of authoring (right component, real props,
  real tokens, accessible, current for *my* version).
- **Consistently** = the same result across developers, teams, and time.

These are served by different mechanisms — *reliably* leans on grounded knowledge
and judgment tooling; *consistently* leans on deterministic checks and shared,
versioned config.

---

## 5. What the role-play taught us

We tested the proposal as two personas. The findings re-centred the work.

### 5.1 We were optimising *validity*, not *fidelity*

All of the tooling answers **"is this valid Salt?"** Neither persona's core problem
is validity. A developer can now use 100% valid Salt and still ship something that
isn't what was designed — and the tooling will *bless* it. Closing the validity gap
can even **widen the fidelity gap**.

- **Validity** = real components/props/tokens, used correctly. (Mostly solved by this proposal.)
- **Fidelity** = the built thing matches the *designed intent*. (Named here as a distinct, currently-unsolved problem — see §7.5.)

### 5.2 The developer has a feedback loop; the designer does not

The developer gets compilers, lint, and red squiggles that catch a hallucinated
prop. The designer gets a plausible-but-wrong token name that flows straight into a
spec with nothing to catch it.

**Implication:** grounding matters *more* for the designer, yet every primitive we
first proposed pointed at the developer. The person with the least error-correction
had the least support.

### 5.3 An ungrounded chatbot is a drift *generator*

General assistants (Claude.ai, Copilot chat) confidently invent Salt specifics —
token names, variants, props. For the developer that's an annoyance the compiler
catches; for the designer it manufactures convincing "Salt-isms" upstream of code.
**Grounding flips chat from liability to asset.**

### 5.4 Surface matters as much as substance

The same knowledge has to arrive where each person works: the **IDE** for the
developer, **Figma (never a CLI)** for the designer, and **general chat** for both.

### 5.5 Tokens are the bridge — and nobody owns it

The one artifact where developer and designer genuinely meet is the token
vocabulary. The lint rule "use a token" only means something if **Figma tokens and
code tokens share names and values**. That parity is currently unowned and is the
highest-leverage, lowest-glamour gap we found.

### 5.6 Adoption truths from the floor

- Everything is judged by "does this help *this ticket*?"
- Trust is brittle — **one wrong answer and they're gone**.
- Friction kills adoption faster than missing features.
- Non-negotiables: **match my version**, **warn don't block**, **flag only what I
  touched**, **one-command setup**, **escape hatches**, **fast and not flaky**.

---

## 6. Design principles

1. **Grounding is non-negotiable.** Every factual answer traces to a source of
   truth, version/kit-matched. Accuracy is the product, not a feature.
2. **Deterministic where possible, LLM where there's judgment.** Convention,
   token, and deprecation checks are lint rules. LLMs are reserved for discovery,
   synthesis, codemods, and scaffolding.
3. **Publish-and-adopt, not push.** Capabilities are valuable enough per-repo that
   teams *want* to pull them in. No reliance on app-fleet access.
4. **Portable across assistants.** Consumers are on a mix of Claude and Copilot;
   the knowledge (MCP) and lint layers are tool-agnostic, instruction files are
   generated per-tool from one source.
5. **Meet people where they work.** IDE, Figma, and chat — each a first-class surface.
6. **Earn each tier.** Ship the smallest valuable slice; let evidence justify the next.

---

## 7. Proposed capabilities

Ordered by value and confidence. Items 7.1–7.3 are the v1 core.

### 7.1 Grounded knowledge layer (keystone)

A single source of truth about Salt — components, props, patterns, and tokens —
exposed via an interface assistants can query (e.g. an MCP server), so they stop
hallucinating and start answering correctly.

- **Version/kit-matched:** answers reflect the version the consumer is actually on.
- **Multi-surface:** reachable from the IDE, from **Figma**, and from **general chat**.
- **Covers all three nouns:** components (discovery + props), patterns (catalogue +
  composition), tokens (search: "what token for a primary-action background").
- **Its query log is a quiet product** — an ethical, access-free read on discovery
  gaps and unmet needs, with no app scanning required.

*Why first: it is the only capability both personas independently asked for, and it
is what makes grounded chat safe.*

### 7.2 Token parity bridge (owned)

A guaranteed correspondence between **Figma tokens and code tokens** — same names,
same values, across light/dark/density — with a named owner and a drift check.

*Why: it is the shared language between design and engineering, and it is what makes
the token lint rules and token search meaningful. Currently unowned.*

### 7.3 Salt lint pack (consistency backbone)

Deterministic ESLint + stylelint rules teams run in *their* CI:

- No hardcoded colours/spacing → use a token.
- Deprecated-prop warnings.
- Nudges away from hand-rolled primitives toward Salt equivalents.

Adoption requirements baked in:

- **Warn-first**, opt-in escalation to CI gate per team.
- **Flag only changed/new code**; grandfather existing violations.
- **Easy suppression** with a comment (escape hatch).
- **Fast**, no dependency on our uptime.

*Why: the strongest, most reliable lever for "consistently," especially for tokens —
the most-violated and most lint-able noun.*

### 7.4 Skills and codemods (judgment work)

Pull-model, invoked by the consumer:

- Scaffold-a-pattern, find-the-right-token, convert-hardcoded-to-tokens.
- **Versioned upgrade codemods** — when Salt changes, ship a runnable script, not a
  migration essay. (Pull-model migration, since we can't fan out PRs.)
- **Discoverability requirement:** surface skills at the moment of need (in lint
  messages, in the editor), not in a wiki.

### 7.5 Designer support (first-class, not spillover)

The role-play showed the designer is currently a second-hand beneficiary. Promote to
first-class:

- **Knowledge layer surfaced in Figma** (§7.1) so designers get grounded discovery
  and token answers where they work.
- **A Figma kit that mirrors shippable reality** and is kept in sync with releases —
  the designer's equivalent of the developer's "match my version."
- **Handoff that carries intent (fidelity):** specs that name the real components,
  props, and tokens, so what's built matches what's designed. *This is the
  fidelity problem named in §5.1 — flagged here as a distinct future workstream, not
  solved by the validity tooling.*

### 7.6 Generated instruction files (portability)

`CLAUDE.md` / `.github/copilot-instructions.md` / `AGENTS.md` generated from one
source, so each team's assistant defaults to "prefer Salt, use tokens." Same content,
per-tool delivery.

---

## 8. Out of scope (for now)

Deferred deliberately, to keep v1 honest:

- **App-fleet scanning and fan-out migration** — depend on access we may not have.
- **Producer-side caretaker fleet** (consistency/coverage/upgrade/lifecycle agents)
  — our internal infra; valuable but later, and largely deterministic where it matters.
- **The "Analyst" / OKR-insight tier** — the most speculative; depends on
  accumulated signal that doesn't exist yet. Revisit once the knowledge layer's
  query logs have run for several quarters.

These remain a credible long-term direction, not a v1 commitment.

---

## 9. Phased plan

**Phase 0 — Validate (1–2 weeks).**
Confirm the pain cheaply with whatever signal is available (issues, support themes,
any accessible usage proxies). Greenlight or kill the rest.

**Phase 1 — v1 core.**
7.1 Knowledge layer (IDE + chat first) · 7.2 Token parity bridge · 7.3 Lint pack
(warn-first, incremental). This is the coherent shippable product and depends on no
app access.

**Phase 2 — Reach and roles.**
7.1 surfaced in Figma · 7.4 skills + upgrade codemods · 7.5 designer support ·
7.6 generated instruction files.

**Phase 3 — Internal infra (if earned).**
Producer-side caretakers, then — much later, only if data and trust have accrued —
the Analyst/insight tier.

---

## 10. Open questions / decisions needed

1. **Delivery model:** pinned package (reproducible, offline CI) vs hosted service
   (always-current) vs hybrid? Leaning pinned for lint/tokens, hosted for knowledge —
   not yet decided.
2. **App access:** how much read/write do we actually have across consuming apps?
   This gates anything push-shaped.
3. **Token parity ownership:** who owns the Figma↔code bridge, and where does the
   drift check live?
4. **Designer surface:** which Figma integration path, and who owns Figma-kit currency?
5. **Fidelity:** how far do we take handoff-carries-intent, and when?

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| One wrong answer destroys trust | Grounding + version-matching as hard requirements; accuracy treated as the product |
| Lint noise → instant disable | Warn-first, flag-only-changed, easy suppression |
| Tool lags Salt releases | Knowledge/kit currency owned and automated; version-matching throughout |
| Designer remains an afterthought | Designer support promoted to first-class (§7.5) |
| Drift starts upstream of code | Token parity bridge + (later) handoff fidelity |
| Over-engineering / abandonment | Phased, evidence-gated; speculative tiers explicitly deferred |
| Mixed assistant estate | Portable layers (MCP, lint); per-tool instruction generation |

---

## 12. What success looks like

- Assistants stop inventing Salt props/tokens; consumers trust the answers.
- Hardcoded values and deprecated props decline in new code (lint signal).
- Designers get grounded answers and a current kit in Figma.
- Token vocabulary is shared and owned across design and engineering.
- Adoption grows because each capability demonstrably speeds up the next ticket.
