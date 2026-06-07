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

## 2. Where we sit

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

## 3. The need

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

## 4. What the role-play taught us

We tested the proposal as two personas. The findings re-centred the work.

### 4.1 We were optimising *validity*, not *fidelity*

All of the tooling answers **"is this valid Salt?"** Neither persona's core problem
is validity. A developer can now use 100% valid Salt and still ship something that
isn't what was designed — and the tooling will *bless* it. Closing the validity gap
can even **widen the fidelity gap**.

- **Validity** = real components/props/tokens, used correctly. (Mostly solved by this proposal.)
- **Fidelity** = the built thing matches the *designed intent*. (Named here as a distinct, currently-unsolved problem — see §6.5.)

### 4.2 The developer has a feedback loop; the designer does not

The developer gets compilers, lint, and red squiggles that catch a hallucinated
prop. The designer gets a plausible-but-wrong token name that flows straight into a
spec with nothing to catch it.

**Implication:** grounding matters *more* for the designer, yet every primitive we
first proposed pointed at the developer. The person with the least error-correction
had the least support.

### 4.3 An ungrounded chatbot is a drift *generator*

General assistants (Claude.ai, Copilot chat) confidently invent Salt specifics —
token names, variants, props. For the developer that's an annoyance the compiler
catches; for the designer it manufactures convincing "Salt-isms" upstream of code.
**Grounding flips chat from liability to asset.**

### 4.4 Surface matters as much as substance

The same knowledge has to arrive where each person works: the **IDE** for the
developer, **Figma (never a CLI)** for the designer, and **general chat** for both.

### 4.5 Tokens are the bridge — and nobody owns it

The one artifact where developer and designer genuinely meet is the token
vocabulary. The lint rule "use a token" only means something if **Figma tokens and
code tokens share names and values**. That parity is currently unowned and is the
highest-leverage, lowest-glamour gap we found.

### 4.6 Adoption truths from the floor

- Everything is judged by "does this help *this ticket*?"
- Trust is brittle — **one wrong answer and they're gone**.
- Friction kills adoption faster than missing features.
- Non-negotiables: **match my version**, **warn don't block**, **flag only what I
  touched**, **one-command setup**, **escape hatches**, **fast and not flaky**.

---

## 5. Design principles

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

## 6. Proposed capabilities

Ordered by value and confidence. Items 6.1–6.3 are the v1 core.

### 6.1 Grounded knowledge layer (keystone)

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

### 6.2 Token parity bridge (owned)

A guaranteed correspondence between **Figma tokens and code tokens** — same names,
same values, across light/dark/density — with a named owner and a drift check.

*Why: it is the shared language between design and engineering, and it is what makes
the token lint rules and token search meaningful. Currently unowned.*

### 6.3 Salt lint pack (consistency backbone)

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

### 6.4 Skills and codemods (judgment work)

Pull-model, invoked by the consumer:

- Scaffold-a-pattern, find-the-right-token, convert-hardcoded-to-tokens.
- **Versioned upgrade codemods** — when Salt changes, ship a runnable script, not a
  migration essay. (Pull-model migration, since we can't fan out PRs.)
- **Discoverability requirement:** surface skills at the moment of need (in lint
  messages, in the editor), not in a wiki.

### 6.5 Designer support (first-class, not spillover)

The role-play showed the designer is currently a second-hand beneficiary. Promote to
first-class:

- **Knowledge layer surfaced in Figma** (§6.1) so designers get grounded discovery
  and token answers where they work.
- **A Figma kit that mirrors shippable reality** and is kept in sync with releases —
  the designer's equivalent of the developer's "match my version."
- **Handoff that carries intent (fidelity):** specs that name the real components,
  props, and tokens, so what's built matches what's designed. *This is the
  fidelity problem named in §4.1 — flagged here as a distinct future workstream, not
  solved by the validity tooling.*

### 6.6 Generated instruction files (portability)

`CLAUDE.md` / `.github/copilot-instructions.md` / `AGENTS.md` generated from one
source, so each team's assistant defaults to "prefer Salt, use tokens." Same content,
per-tool delivery.

---

## 7. Out of scope (for now)

Deferred deliberately, to keep v1 honest:

- **App-fleet scanning and fan-out migration** — depend on access we may not have.
- **Producer-side caretaker fleet** (consistency/coverage/upgrade/lifecycle agents)
  — our internal infra; valuable but later, and largely deterministic where it matters.
- **The "Analyst" / OKR-insight tier** — the most speculative; depends on
  accumulated signal that doesn't exist yet. Revisit once the knowledge layer's
  query logs have run for several quarters.

These remain a credible long-term direction, not a v1 commitment.

---

## 8. Phased plan

**Phase 0 — Validate (1–2 weeks).**
Confirm the pain cheaply with whatever signal is available (issues, support themes,
any accessible usage proxies). Greenlight or kill the rest.

**Phase 1 — v1 core.**
6.1 Knowledge layer (IDE + chat first) · 6.2 Token parity bridge · 6.3 Lint pack
(warn-first, incremental). This is the coherent shippable product and depends on no
app access.

**Phase 2 — Reach and roles.**
6.1 surfaced in Figma · 6.4 skills + upgrade codemods · 6.5 designer support ·
6.6 generated instruction files.

**Phase 3 — Internal infra (if earned).**
Producer-side caretakers, then — much later, only if data and trust have accrued —
the Analyst/insight tier.

---

## 9. Open questions / decisions needed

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

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| One wrong answer destroys trust | Grounding + version-matching as hard requirements; accuracy treated as the product |
| Lint noise → instant disable | Warn-first, flag-only-changed, easy suppression |
| Tool lags Salt releases | Knowledge/kit currency owned and automated; version-matching throughout |
| Designer remains an afterthought | Designer support promoted to first-class (§6.5) |
| Drift starts upstream of code | Token parity bridge + (later) handoff fidelity |
| Over-engineering / abandonment | Phased, evidence-gated; speculative tiers explicitly deferred |
| Mixed assistant estate | Portable layers (MCP, lint); per-tool instruction generation |

---

## 11. What success looks like

- Assistants stop inventing Salt props/tokens; consumers trust the answers.
- Hardcoded values and deprecated props decline in new code (lint signal).
- Designers get grounded answers and a current kit in Figma.
- Token vocabulary is shared and owned across design and engineering.
- Adoption grows because each capability demonstrably speeds up the next ticket.
