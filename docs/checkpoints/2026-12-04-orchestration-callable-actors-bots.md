# Checkpoint: Orchestration, callable actors, bot fleets, and auditing the rules

**Date:** 2026-12-04
**Status:** COMPLETE
**Session:** Executor, working directly from an Operator request (no Strategist handoff)

## Why this pass

The last pass (`1bf258d`, 2026-11-17) documented the "nothing errored" class. In the seventeen days since, the source shop changed *how messages move between actors* more than in the previous six months:

1. **The Executor now launches the other actors itself.** The co-strategist (from 2026-11-29) and the Strategist (from 2026-12-01) are launched through contained, read-only wrappers, ending the Operator's job of carrying prompts between apps. The recon agent became the fleet's post-build red team (2026-11-30).
2. **Many Executor sessions now run as one coordinated run** under an orchestrator session: ten protocol versions from eight runs between 2026-11-27 and 2026-12-04.
3. **A super-orchestrator was designed, ruled on and red-teamed** (2026-12-02) to take client email to shipped work. Its red team converted every instruction-shaped gate into code.
4. **The scheduled bots on another vendor's platform were redesigned** around one contract, signed instructions with the key pinned outside the repo, and a deployer bot (2026-12-02 and 2026-12-03).
5. **The shop audited its own rules** (2026-12-04): 49 of 64 global rules were prose only, a hook had never reached the agent, a rebuilt guard regressed, and a skill lost every blind vote.

The Operator asked for the public model to carry these changes, plus anything else adopted since the last update.

## Plan

1. [done] Read the primary sources for the five named changes (the protocols, designs, launcher headers, contract and cards, ruling rows) on the heavy tier
2. [done] Fan out one cheap-tier gatherer for *other* innovations since 2026-11-17; verify every number used from its report against the source before publishing it
3. [done] New dives: `callable-actors.md`, `session-orchestration.md`, `super-orchestrator.md`, `post-build-red-team.md`, `bot-fleet.md`, `rule-audits.md`, `component-models.md`
4. [done] Section updates across thirteen existing docs (table below)
5. [done] README, `architecture.md`, `getting-started.md`: cast, tables, counts, triggers
6. [done] Verification: links and anchors with a negative control, vendor and identifier scrub with a planted control, markdown lint
7. [done] Commit, push, confirm on the remote

## Deltas

### Δ1 — A public doc contradicted current practice, and was corrected

`external-sources.md` said "the operator types every password and every two-step code, never the agent." On 2026-12-03 the source shop moved passwords and emailed sign-in codes to the agent, under a boundary: no value enters the transcript, one attempt only, codes only from the site's own sender after the request, and device-bound factors stay with the human. The doc now states the new boundary and says plainly that an earlier version said otherwise.

### Δ2 — The super-orchestrator is documented as a design, with a status line

Nothing in it is built. It was ported anyway because its shape and its red team's verdict transfer, and the dive says so at the top. The worked example was checked against the design's own record. That record shows the first draft would also have held the example request, but through a gate the orchestrator could waive, and the dive says exactly that, not a stronger claim.

### Δ3 — Lesson count stays at eight

No new failure clears the founding-lesson bar (the same shape and severity as the originals, with production-affecting incidents behind it). The closest candidate was "the rules themselves need testing". Its evidence is strong, but it is about exposure, not incidents: the purchase tools were reachable without a prompt and were never used. It became a dive, not a lesson.

### Δ4 — No renumbering of the QA gate or the lifecycle

The post-build red team runs *after* the QA gate, so it is a note after the gate's ten steps rather than an eleventh step. Lifecycle step 7 gained one sentence instead of a new step, so "the eleven-step walkthrough" in the README stays true.

### Δ5 — The gatherer's report was treated as leads

The cheap-tier survey returned sixteen candidates with numbers. Every figure published here was re-read at its source before use: the prose-only rule count, the blind-test votes and scores, the guard suite sizes, the red-team regression count, the memory-lint first run, the access-sweep grant's hourly refresh, the outside agent's tool count and spend, and the withheld SQL client. One figure (a count of tools a deny list had never named) could not be found at its source and was dropped. Two of this session's own drafts were also corrected against sources before commit:

- an invented session count;
- illustrative red-team findings, replaced with five real rows from the verification document.

### Δ6 — Component models ported

This was the strongest held candidate from the last two passes. New evidence settled it: a sign-in timing defect lived in a shared component's core, so it was in all thirteen adopters, and it was fixed once and rolled out the same day. The dive keeps the transferable shape and drops the source shop's fork-and-tailor business doctrine beyond one sentence of context.

### Δ7 — Pre-existing lint in a touched file, fixed

`autonomous-loops.md` had two duplicate headings in its webhook section ("The five-second test", "Anti-patterns"), which predate this pass. Both were renamed with a "webhook" qualifier after confirming no link targeted their anchors. This is D1 under the playbook's own rule: a file this pass changed, and a mechanical fix.

### Δ8 — Commit identity

Committed as the clone's configured identity, with the role in the message trailer, per the 2026-11-17 precedent.

## What was NOT ported (deliberately)

- **One operator ruling about handling data a client already holds.** It is specific to the source shop's business, not a pattern for this playbook.
- **Backup snapshot checks, rendered UI review, the evidence-driven toolchain install.** These are real, but they are operations or UI practice. Only one sentence of the toolchain work was ported: don't install a tool your guards can't see.
- **Harness-specific mechanics.** Named tools, background-session commands, the experimental team flag, the messaging hold's exact permission modes, the vendor's agent-platform features. The docs describe what each mechanism does, so a reader can map it to their own harness.
- **Every identifier.** Client, person and repo names; account and endpoint ids; the signing public key; model and vendor names in new prose; internal role abbreviations; ledger and ruling row numbers.
- **Still held for a later pass:** inference-as-suggestion and the content-generation governance shape.

## Files modified this session

| Path | Change |
| :---- | :---- |
| `docs/callable-actors.md` | NEW. Three-incident wall; one launcher per actor; containment table; launch-time check; canary probe with a non-hidden canary; launcher writes the answer; model and effort named and read back; the seat; grades don't move; residual risk; triangulation. Ten anti-pattern rows. |
| `docs/session-orchestration.md` | NEW. Roles, the board, concurrency by Touches, falsifiable assignment, worker Sanity Check, premise checks, standing delegation and reserved list, DONE contract, git in a run, one ledger writer, a waking-and-silence table with costs, close and recovery, messaging rules that are security rules. Eleven anti-pattern rows. |
| `docs/super-orchestrator.md` | NEW. Design status line; reader/builder/courier; sender authentication where the proof lives; read-only board; always-the-Operator list; program-producible auto-ship; gates the orchestrator can't waive; revert as rollback; no prose in held jobs; silence pages; sending earned per message type; phases with exit tests. Ten anti-pattern rows. |
| `docs/post-build-red-team.md` | NEW. Trigger list, placement, code-only pinned run, stand-in when refused, verification with threat-model re-rating and the guard no-regression rule, dispositions, narrow passes for forgetting, attack lists that grow. Real worked example. Ten anti-pattern rows. |
| `docs/bot-fleet.md` | NEW. Fifteen contract rules; signed cards with a pinned key, path line and revision; the deployer's order checks and drills; code versus bots; one-file pickup and narrow auto-merge; grading sets trust; shrinking the platform's reach. Eleven anti-pattern rows. |
| `docs/rule-audits.md` | NEW. Classify by mechanism; permission-layer diff; guards as tested, red-teamed, non-regressing code; hooks proven by effect; sandbox negative controls; blind skill tests; drift audits and path-scoped loading. Ten anti-pattern rows. |
| `docs/component-models.md` | NEW. Copy-not-dependency; parts table; eleven rules including seam pins and parsed subsets; enforcement; limits; release as red-team trigger. Real worked example. Eight anti-pattern rows. |
| `docs/external-sources.md` | Credential boundary rewritten (Δ1). |
| `docs/secrets-and-rotation.md` | Rule 6: access register, revoke at the issuer, sweeps, expiry as a deliberate trade-off. Three anti-pattern rows. |
| `docs/two-roles.md` | New subsection: when the Executor can call the Strategist. Related +2. |
| `docs/trust-gradient.md` | Cast table: launched actors, scheduled bot row. New subsection: onboarding a paid outside agent. Three anti-pattern rows. Related +3. |
| `docs/model-orchestration.md` | New subsection: model and effort for actors you launch. Three anti-pattern rows. Related +2. |
| `docs/enforcement.md` | Two subsections: check containment at launch; don't install a tool your guards can't see. Four anti-pattern rows. Related +3. |
| `docs/honest-checks.md` | New subsection: acceptance criteria that can come back red, evidenced negatives, same-failure-twice. Three anti-pattern rows. Related +2. |
| `docs/autonomous-loops.md` | New section: where an agent loop runs. Two headings renamed (Δ7). Related +3. |
| `docs/operator-clearances.md` | Two subsections: standing delegation with a reserved list; earning autonomy, measured. Related +2. |
| `docs/qa-gate.md` | After-the-gate red-team note (Δ4). Related +1. |
| `docs/sanity-check.md` | Shared triggers with the red team; assignments are handoffs. Related +2. |
| `docs/durable-memory.md` | New subsection: lint the memory against the world. Related +1. |
| `docs/context-cascade.md` | Path-scoped loading paragraph. Related +2. |
| `docs/architecture.md` | "Who carries the messages" table; supporting disciplines sixteen → twenty-three; lifecycle step 7 (Δ4); three over-engineering rows; Related +7. |
| `README.md` | Adaptation prompt (+1 question, +1 surface); "the human stops being the message bus" section; seven dive rows; three over-engineering bullets. |
| `docs/getting-started.md` | Seven trigger rows. |
| `docs/checkpoints/2026-12-04-orchestration-callable-actors-bots.md` | NEW. This file. |

## Verification

- **Links and anchors:** an ephemeral checker over every markdown file in the repo (template excluded) found every relative link resolving, and every in-repo anchor resolving under GitHub's slug rules. **Negative control:** a fixture with one missing file and one missing anchor. Both were reported with exit 1, while a valid em-dash anchor and a valid numbered-heading anchor in the same fixture passed. The checker was not committed, per the 2026-06-12 precedent.
- **Vendor, identifier and jargon scrub** over every added line and new file: no vendor or model names apart from the repo host's name in one technical reference (its heading-slug rules), zero client, person or repo identifiers, zero account ids or key material, and no internal role abbreviations. The only hits were the generic word "vault". **Control:** a planted vendor name was caught before the clean result was trusted.
- **Markdown lint** on all 24 touched files with the repo's own style exceptions (long lines, inline HTML in the README header). Clean after Δ7. The first lint run reported "0 files linted" because the shell passed the file list as one argument. That was a check that couldn't look, so it was re-run properly rather than read as clean.

## Addendum: leak red team of this pass (same day)

After `779fe30` was pushed, the recon agent red-teamed the pass for leaks, comparing the public text with the private sources. The brief rested on one premise: the README's provenance names the source shop, so every detail here is attributable to it. "De-identified" therefore has to mean that no client or person can be picked out, and that nothing helps an attacker against the shop's current systems. Every finding was verified by the Executor before anything changed.

- **Thirteen findings and three factual contradictions.** Nine findings held in whole or in part and were fixed in the follow-up commit. One was refuted as a live exposure (the fix had landed the same day; the text now says so). One was already public from an earlier pass. One was declined: published timings of a defect fixed everywhere. One could not be re-run, and the evidence that its fix is installed is indirect.
- **What changed:** four passages described live operational details of the source shop and were rewritten as generic practice. Two worked examples could identify a client and were abstracted. The "not ported" list had itself disclosed more than it withheld, and was reworded. One small business figure was removed, and one vendor product name was replaced.
- **What a scrub can't catch:** the identifier scrub above was clean, and the red team still found leaks. A grep finds names. It can't find a combination of harmless-looking details that identifies a client, or a description of a live weakness written in generic words. A leak review against the private sources is now part of every pass.
- **History:** the earlier wording remains in the public history at `779fe30`. Rewriting a public repo's history is an Operator decision.

## Operator Action Block

None. Docs-only session; pushed.

## Next-session context

- The repo now has **34 dive documents** plus the architecture reference. `architecture.md` names **twenty-three** supporting disciplines.
- The lesson count is **eight**. A ninth means renumbering the five places listed in the 2026-11-17 checkpoint's Δ2.
- The QA gate is ten steps and the lifecycle eleven; the red team sits after the gate and inside step 7, by design (Δ4).
- `super-orchestrator.md` describes a design. When the source shop builds it, update the status line and replace design claims with measured ones (Phase 0 agreement rate, rollbacks).
- `session-orchestration.md` reflects the source protocol at v0.10, which is still revised after every run. The next pass should diff against its revision log from v0.10 on.
- Held: inference-as-suggestion; content-generation governance.
