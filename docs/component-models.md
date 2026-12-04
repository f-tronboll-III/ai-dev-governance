# Component Models

> An agent asked to add a feature "like the one on the other site" copies it from the other site: the nearest example, with that client's names, its local edits and its bugs. A component model is a clean copy of a shared component kept in the governance repo and installed as ordinary source. It is never edited in place and is upgraded explicitly, so a fix found anywhere reaches every adopter in the same session.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [The Context Cascade](context-cascade.md) · **See also:** [The Post-Build Red Team](post-build-red-team.md), [The Delta Log](delta-log.md)

---

## The wall

The source shop runs one repo per client, and shares code by copying it, never by serving one codebase to many clients. That is the right trade for most code. For a component several sites need (a FAQ, an email sign-in, an inbound-mail forwarder), it had two costs nobody could see:

- **Porting from a live client repo carries the client with it.** One site's FAQ was ported from another client's repo. For weeks the port kept surfacing the other business's columns, behaviour and wording, and every purge found more.
- **A fix in one copy reaches no other copy.** The source site fixed its FAQ ordering. The site ported earlier never got the fix, and nothing could have told anyone that it hadn't.

Agents make both worse. Copying the nearest working example is exactly what an agent does when told "add a FAQ like the one on that site". It does it fast, and the output looks clean.

Then the red team showed the stakes. A [post-build red team](post-build-red-team.md) of one client's new portal found a timing difference in sign-in: an address that could sign in got its answer after a database write and a mail send, and a stranger's was refused at once. The page text was identical, but the wait told an outsider who had access. **It was in the core of the shared sign-in component, so it was in the code of all thirteen sites that installed it.** Because those sites installed the component instead of porting it, one fix could reach all of them.

## The rule

**Install shared components from a governed model; never port them out of a live repo.** The model's core is copied byte for byte and never edited in an adopter. A fix is upgraded into every adopter in the same session, and an adopter behind a fix is a finding.

## How it works

### Still a copy, not a dependency

A model is copied into each repo as ordinary source files: no package, no cross-repo import. A bad release reaches no site until someone upgrades that site on purpose. What changes is the "copied once and never re-synced" part. For a registered core, and only that, a repo is re-synced, explicitly, with the version recorded and the files checked by hash.

### The parts

| Part | Where it lives | In an adopter |
| :---- | :---- | :---- |
| **Core** | The governance repo | Copied byte for byte into the repo. **Never edited there.** |
| **Seams** | The governance repo, as templates | Copied once, then **owned by the repo**: the only site-specific files the core imports |
| **Migrations** | The governance repo | Copied into the repo's own migration folder; idempotent |
| **Registry** | The governance repo | Versions, per-file hashes, adopters, and each adopter's identity terms. Written by the tool, never by hand |
| **Changelog** | The governance repo | One section per release: **fix** or **feature**, and any adopter action |
| **Manifest** | Each adopter | Which models it carries, and at which version |

### The rules that matter most

1. **Core is never edited in an adopter.** A local edit is invisible to every other site. An improvement found in an adopter moves to the model first, then comes back by upgrade.
2. **Core names no client.** Each adopter registers identity terms at install: the client, the business, the place, the owner's surname. The registry's self-check fails if any of them, or any adopter's repo name, appears in a core file. That keeps the core client-free.
3. **Seams stay small:** values and wiring only. A seam that starts growing logic means the logic belongs in the core.
4. **Pin the seam lines that no type or test can see.** After the sign-in fix, each site's seam had to hand deferred work to the platform's "run after the response" hook. The form `(task) => task()` type-checks, passes every test the model has, and silently loses the email, because the work runs outside the platform's lifetime for the request. So the registry carries a pattern per seam that the correct line must match. The fleet check fails any adopter that breaks it, and the self-check fails a model whose own template does.
5. **Every release is a fix or a feature.** A fix is upgraded into every adopter **in the same session**, and an adopter that can't be reached gets a defect-ledger row. An adopter behind a fix is a finding; an adopter behind a feature is a note.
6. **A change to a source repo's watched files gets a decision.** The repo the model was extracted from is watched; when one of its source files changes, either bring the change into the model or record why not. An unreviewed change is a finding.
7. **Prove every core change before release** in the model's proving copy: type-check, lint, tests, and a production build from a clean cache.
8. **Migrations never assume the adopter's table matches.** They converge a table an older port created (`ADD COLUMN IF NOT EXISTS`). Code that stops reading a column deploys before the column is dropped; the reverse order empties any page whose reads degrade on error, and nothing reports it.
9. **New repos install; they don't port.**
10. **An add-on is extracted by the second repo that needs it.** Extracting for one user is guessing at an interface.
11. **A repo may install a closed subset of a core**: a pure helper, with no seam, table or runtime contract. The tool *parses* the subset's imports and refuses one that reaches outside it, so a later release that adds such an import fails before it reaches anyone.

### Enforcement

A fleet check with three exit codes (clean, findings, couldn't look) runs on every push in every repo, and weekly across the fleet:

- edited core files, by hash;
- missing seams, and seam lines that break their pinned pattern;
- adopters behind a fix;
- unreviewed changes in a source repo;
- copies carrying a model's fingerprint with no registration (resolved as install, register, or recorded as not a copy).

The weekly run checks the registry itself first, so an inconsistent registry never judges the fleet. The checker's own couldn't-look path is proven by a test.

### What it doesn't do

- **No automatic sync.** A release changes nothing until someone upgrades, so one bad publish can't reach every client at once. The fix-in-the-same-session rule covers that gap.
- **It sees files, not behaviour.** A seam can wire the core wrongly while every hash matches. Seam patterns and the model's page contract narrow that gap; they don't close it.
- **It sees only copies it recognizes.** A copy renamed past its fingerprint is invisible.

### A release is a red-team trigger

A model release lands in every adopter at once, so it gets a [post-build red team](post-build-red-team.md) on pinned checkouts of the model and its adopters. The follow-up releases of the sign-in fix each got one.

## Worked example

```text
Found       red team of one client's portals: sign-in timing reveals who has access
            → in the shared component's core → every adopter has it (13)
Fix (v3)    answer every address at once; hand everything address-dependent to deferred work
            tests: run against the old core, 6 of 7 fail; all pass on the new one
Measured    old: 127.7 ms admitted vs 113.5 ms stranger (with mail capped, so understated)
            new: 143.0 ms vs 144.5 ms
Adopters    seam change in each: hand deferred work to the platform's after-response hook
            the type checker names every seam missing it
Seam check  (task) => task() type-checks and passes every test, and loses the email
            → pinned pattern; fleet check fails any adopter with the wrong form
Rollout     rolled out to the fleet the same day; the fleet-wide ledger row closed
Red team    the release's own red team (a stand-in, when the usual vendor refused) found
            more gaps → v4; a pass on the model and all 13 pinned adopters → v5
```

Under copy-and-forget, the same fix would have been thirteen separate fixes, or one fix and twelve sites nobody remembered.

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| "Copy the FAQ from that site" | The port carries that client's names, edits and bugs | Install from the model |
| Editing the core in one adopter "just here" | Invisible to every other site; the check fails it anyway | Change the model, release, upgrade |
| Publishing the component as a package everyone imports | One bad publish reaches every client at once | Copy as source; upgrade explicitly |
| Fixing a shared bug in the site that reported it | The other adopters keep it | Fix in the model; upgrade every adopter the same session |
| Trusting types and tests for the seam | A seam line can type-check and still be wrong | Pin it with a pattern the check enforces |
| Extracting a model from one site's needs | You guess at an interface with one data point | Wait for the second repo that needs it |
| Dropping a column before the code that reads it ships | Pages that degrade on error go empty silently | Code first, column later |
| A subset install trusted by its file list | A later release adds an import from outside the subset | Parse the subset's imports; refuse an open one |

## Adapt it to your setup

- **Under three repos sharing a component.** You probably don't need this. Copy, and keep a line in each repo's context file naming where the copy came from and when.
- **Three or more.** Start with one model, the component most likely to carry a security fix (sign-in, a mail forwarder). The registry and hash check are an afternoon's work; the rule against porting from a live repo costs nothing.
- **A monorepo.** A shared package already gives you one copy. Keep two ideas from this doc: core names no client, and a fix is a release that every consumer takes in the same session.
- **Agents in the loop.** Put "new repos install; they don't port" in the context file the agent reads at startup, and make the install command the documented path. Agents copy whatever is nearest unless something nearer says otherwise.

## Related

- [The Post-Build Red Team](post-build-red-team.md) — a release is a trigger; a finding in a model is fixed once
- [The Delta Log](delta-log.md) — the same fix counted across repos is how a component becomes a model
- [The Context Cascade](context-cascade.md) — where "install, don't port" is written so the agent reads it
- [Honest Checks](honest-checks.md) — the fleet check's three exit codes
- [Defect Disposition](defect-disposition.md) — an adopter that can't be upgraded gets a ledger row
- Back to the [main playbook](../README.md)
