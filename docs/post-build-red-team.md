# The Post-Build Red Team

> A design review can't show what the code gets wrong. Before large work is called done, switched on, or called ready to a client, a reader from a different model family attacks the code as built, and the Executor verifies every finding before anything acts on it.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [The Trust Gradient](trust-gradient.md), [The Sanity Check](sanity-check.md) · **See also:** [Callable Actors](callable-actors.md), [The QA Gate](qa-gate.md)

---

## The wall

A set of client-facing portals was built from a design that a red team had already attacked. The Executor's own review and QA passed, and CI was green.

A recon agent from a different model family then attacked the built code at maximum effort and returned eleven findings. The Executor's verification found:

- **six real defects** that the build had not caught;
- three accurate descriptions of trade-offs the design had already named;
- one challenge to a design choice the Operator had already ruled on;
- one risk already bounded by an existing sweep.

One of the six was a timing difference that told a stranger whether an email address could sign in. It sat in the core of a shared sign-in component, so it was in the code of all thirteen sites that installed that component. Separately, one sub-claim was refuted and two severities were rated a step too high.

All six were fixed the same day, and nothing was exposed, because the portals had shipped switched off.

The lesson wasn't "red-team more". A design red team had happened. **A design can't show what the code gets wrong**, and the Executor's own review shares the blind spots of the model that wrote the code.

## The rule

**Large work gets a red team of the code as built, from a different model family, before it closes.** "Large" is a list of triggers, not a feeling. The red team reads code only, at a pinned commit. The Executor verifies every finding, and every finding that holds gets a disposition. Medium and above are fixed before the work is switched on.

## How it works

### The trigger is a list

Any one of these makes the red team mandatory:

1. **A blast-radius trigger from the [Sanity Check](sanity-check.md):** two or more families, a shared resource, auth (sign-in, sessions, roles), billing or money, a content engine, multi-tenancy, a database decision.
2. **A new surface outsiders can reach:** a portal or signed-in page for clients, guests or customers; a public page that shows data; a public route or server action; a token link; a webhook handler.
3. **A new path that sends email or text messages.**
4. **A new table or column holding personal data**, or a change to how personal data is forgotten, deleted, exported or restored.
5. **A shared-component release**, because it lands in every adopter.

**Not triggered:** copy and content, styling and layout, a new field on an existing notice, a fix contained in one module, docs. The Executor may run one below the line, and the Operator may ask for one on anything. The trigger is a list because "large", judged by feel, drifts.

**One run per piece of work, not per commit.** A handoff, a phase, or several phases built together get one pass when complete.

### Where it sits

```mermaid
flowchart TB
    SC["Sanity Check"] --> BLD["Build · review"] --> QA["QA gate<br/>CI green · pushed · READY<br/>shipped switched off"]
    QA --> RT["Red team<br/>other model family<br/>pinned commit · code only"]
    RT -.->|"vendor refuses"| SI["Same-family stand-in<br/>same brief, flagged"]
    RT --> VER["Executor verifies<br/>every finding"]
    SI --> VER
    VER --> DISP["Dispositions<br/>fix · ledger · Operator<br/>Medium and up fixed first"]
    DISP -->|"a fix hits a trigger"| RT
    DISP --> ON["Done · switched on<br/>· called ready"]
    ON --> GS["Governance sync"]
```

- **The push isn't held.** The deploy is still the review.
- **What waits for the red team:** calling the work done, switching it on in production, and telling a client it's ready.
- **Prefer shipping triggered work switched off**, behind a feature flag, and switching it on after the red team.

### How the red team runs

- **Launched through the recon agent's wrapper** ([Callable Actors](callable-actors.md)), at the highest effort it offers, with the newest model, in the background.
- **A pinned commit, read from a separate detached worktree.** The Executor keeps working, and the red team never reads a half-edited tree. A fresh worktree also holds no environment file.
- **Code only:** no environment files, no requests to production or preview, no database. The recon agent's claims about code hold up: in one large audit, 97 of 98 were confirmed. Its inferences about live state do not: in another, four of eleven High findings were refuted, all of them inferred from reading a local environment file. Live checks are the Executor's job.
- **The brief carries the context:** the design, the decisions already ruled on it, any earlier red team and its verification, the repo rules the work must keep, and every changed file plus the consumer list from the Sanity Check's blast-radius step, with "follow every import".
- **The report has a fixed shape:** findings most severe first, each marked OBSERVED (with file and line) or INFERRED; challenges to ruled decisions in their own section, so they keep their value without slowing triage; design requirements met or not; what was tried and held; what the pass didn't do.

### When the red team can't run

Some vendors refuse some security reviews: in one case the same sign-in follow-up was refused twice while a harmless prompt on the same code ran. "Run it next session" meets the same refusal.

- **A fresh subagent from the Executor's own family stands in.** It gets the same brief and the same pinned checkout, **never the Executor's own conclusions**, and runs read-only at the highest effort. Its report is tagged and verified exactly like the red team's.
- **Say what was lost.** The completion summary records that the red team was replaced and why. A stand-in is a second reader, not a different lineage, and the cross-family lens is gone for that pass.
- **If the stand-in can't run either:** record a ledger row, keep the work open, and keep it switched off. It is never skipped silently.

### Verification is the Executor's, at high effort

1. **Read the whole report file**, not the agent's chat summary.
2. **Check every OBSERVED claim** at the cited lines in the pinned commit; prove or refute every INFERRED one.
3. **Separate a defect from a trade-off** the design or a ruling already names.
4. **Check any exposure claim from outside:** production, signed out, with a forged session cookie, and with the framework's data-fetch header. Read production state read-only, counts and ids only.
5. **Re-rate every severity on the evidence, in both directions, against the code's real threat model.** The red team rates as an attacker would. A guard that catches accidental commands from trusted sessions isn't defending against a determined adversary, and its findings are re-rated accordingly, with the reason written down.
6. **One exception overrides any rating: a guard must never be weaker than the version it replaces.** Any input the new guard lets through and the old one blocked is fixed before install. In one review of four new guard hooks, three of eighteen findings were exactly that kind of regression.

The verification lives in its own document beside the design: what was tested, how, the verdict, and a table of every finding with the red team's claim and severity, the Executor's result and severity, and the evidence at file and line. **The red team's report stays tagged; the verification document is what may be relied on.**

### Dispositions

- **Every finding that holds gets one:** fixed, recorded in the defect ledger, or put to the Operator as a decision with a recommendation.
- **Medium and above are fixed before the work closes or is switched on**, unless the Operator rules otherwise.
- **A finding in a shared component is fixed in the component** and upgraded into every adopter ([Component Models](component-models.md)).
- **A named trade-off, a ruled decision, or a refuted claim** is recorded with its evidence and needs no action.
- **Fixes that themselves hit a trigger get one narrow re-run** covering the fixes and what they touch.
- **Fixes to how personal data is forgotten always get their own narrow pass.** Forgetting reaches across modules: the merge, the importers, every place a sealed copy lives. In one build, a fifth pass that read only the fixes from passes three and four found three Medium gaps in forgetting a person. One was older than the build itself: a forgotten person's name stayed in the titles of records they had appeared on.
- **The attack lists grow from the misses.** When verification confirms a defect that nothing in the brief's attack lists would have pointed at, add that item to the list for its class of work. The brief gains a new attack item every time it's outrun.

### What it costs, and what it doesn't

The recon agent's tokens aren't the constraint. The Executor's verification time is, and that is why the trigger is narrow. A run that can't finish in the session says "red team pending" with the report's path, and the work stays open.

## Worked example

The portal run from the wall, five of its eleven rows, abstracted:

```text
Work       a signed-in portal for a client's customers, plus a shareable link page
           triggers: a new surface outsiders can reach; personal data
Shipped    switched off in production; CI green; deploy READY
Red team   pinned commit, detached worktree, code only, highest effort

 #  Red team's claim                                     Its rating  Executor's result
 1  A customer's device keeps showing a value the         High        Holds. Medium: the page sends
    business has since changed                                        only a flag, so the device
                                                                      shows its cached copy
 4  The shareable link returns more than the design's     Medium      Not a defect: a ruled design
    shell page                                                        choice, its cost already named
 5  A record cancelled by an import still shows for up    Medium      Holds as described: a named
    to an hour                                                        trade-off. Low
 6  Sign-in is slower for an admitted address             Medium      Holds, fleet-wide. Medium: same
                                                                      body, different wait, so a
                                                                      stranger learns who can sign in
 7  Inviting another person sends mail that the           Medium      Holds in part. Medium: a
    portal's off-switch doesn't cover; no send cap                    customer could send mail to
                                                                      strangers' addresses

Result     6 real defects, 3 named trade-offs, 1 ruled choice, 1 risk already bounded
           all 6 fixed the same day; #6 fixed in the shared sign-in component and upgraded
           into all 13 adopters, with its own narrow re-run
Switch-on  after the verification document was committed
```

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| Treating a design red team as covering the build | A design can't show what the code gets wrong | Both, for triggered work |
| Red-teaming with your building model's own family | It shares the blind spots that wrote the bug | A different lineage; a same-family stand-in only when refused, and say so |
| Deciding "large" by feel | The bar drifts with mood and deadline | A trigger list |
| Letting the red team read env files or hit production | Its live-state inferences are where it is wrong | Code only, pinned commit; the Executor does live checks |
| Reading the agent's chat summary instead of its report | Findings and caveats get lost in the summary | Read the whole file |
| Accepting the red team's severities | They're rated for an attacker your code may not face | Re-rate against the real threat model, in both directions, with reasons |
| Shipping a guard rewrite with "only Low" regressions | A guard weaker than its predecessor is a step backward, whatever its rating | No regression against the version it replaces, ever |
| Skipping the pass because the vendor refused | The same refusal meets it next session | A fresh same-family stand-in with the same brief, flagged |
| Fixing forgetting code without a narrow pass | Forgetting reaches across modules | A narrow pass on any fix to how personal data is kept or forgotten |
| Switching on before verification | The findings arrive after the exposure | Ship switched off; switch on after |

## Adapt it to your setup

- **One model family available.** Run the pass with a fresh subagent given only the brief and the pinned code, never your conclusions. You lose the lineage lens; you keep a reader that didn't write the code.
- **Small codebase.** The trigger list still fits: most small apps have sign-in, a form, and an email path. The pass is short when the surface is.
- **No feature flags.** Ship triggered work to a preview, red-team the preview's commit, and merge after verification.
- **The smallest version.** Trigger list, pinned commit, code-only brief, a verification table. Add the attack lists the first time the red team finds something your brief didn't point at.

## Related

- [Callable Actors](callable-actors.md) — how the Executor launches the red team, contained and with its effort named
- [The Trust Gradient](trust-gradient.md) — the red team's findings stay tagged until verified; lineage diversity is the point
- [The Sanity Check](sanity-check.md) — the blast-radius triggers this list reuses, and the consumer list the brief needs
- [The QA Gate](qa-gate.md) — the red team runs after the gate, before "done"
- [Component Models](component-models.md) — a finding in a shared component is fixed once and upgraded everywhere
- [Enforcement, Not Attestation](enforcement.md) — guards get red-teamed too, and must never regress
- Back to the [main playbook](../README.md)
