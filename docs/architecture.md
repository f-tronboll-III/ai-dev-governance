# The Architecture

> The reference half of the playbook. The [main README](../README.md) tells the story (the eight lessons); this file is the working manual — the four foundations, the layered protocols that bolt onto them, and the end-to-end lifecycle of one phase.

**Part of:** [AI Dev Governance](../README.md) · **Read this when:** you've absorbed the eight lessons and want the operating spec.

---

## The four foundations

Everything else layers on top of these four.

| System | What it answers |
| :---- | :---- |
| **Repo schema + routing** | Which family does this work belong to? Which rules apply? |
| **Context-file cascade** | When rules conflict, which one wins? |
| **Two-role framework** | Who designs the work vs. who executes it? |
| **File-handling protocol** | How does work survive session timeouts and role handoffs? |

---

### Foundation 1 — Repo schema & routing

All work lives under one root, organized into **project families** plus **shared resources**. The three families below intentionally have *different shapes* — that difference matters in the roadmap system.

```text
/projects/
├── family-a/                ← centralized "rollup" family
│   (governance: family-a/command/AGENT.md)
│   one command/strategy repo + supporting services
│   (crm, content-engine, public-site, storefront)
│
├── family-b/                ← distributed "per-project" family
│   (governance: family-b/AGENT.md → <project>/AGENT.md)
│   many independent peer repos — one per client/product — no master
│
├── family-c/                ← umbrella "constellation" family
│   (governance: family-c/AGENT.md → family-c/<site>/AGENT.md)
│   a flagship repo + satellites under a shared umbrella
│
├── orchestrator/            ← shared: scheduler, health checks, deploy,
│                              metrics aggregation for ALL families
│
└── architecture-registry/   ← shared: knowledge graphs, onboarding docs,
                               reliability baseline for every repo
```

**Routing rule:** before touching any project, identify its family and read that family's context file first. If the work touches a shared resource (the orchestrator or the registry), read that resource's governance docs too.

---

### Foundation 2 — The context-file cascade

> Throughout, these per-directory instruction files are called `AGENT.md`. In practice this is whatever file your coding agent loads at startup — `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and so on. The pattern matters more than the filename.

Multiple `AGENT.md` files can apply to one task. Precedence runs top to bottom:

1. **Global** — routing rules, the repo schema, universal policies (commit-and-push discipline, env-var safety, etc.).
2. **Shared resource** — orchestrator / registry governance, when the work touches shared infrastructure.
3. **Family** — family-wide standards: tech stack, conventions, integration patterns.
4. **Project** — `<repo>/AGENT.md`, the most specific file, which overrides the rest for that project.

**Lower levels override higher levels** for project-specific detail; **higher levels** govern routing, shared resources, and cross-family behavior.

Each project's `AGENT.md` carries its own **changelog** — a ledger of every shipped phase and every deviation. This changelog is the load-bearing project memory; once it grows, it lives as one small file per entry, with the `AGENT.md` keeping only the most recent pointers, so the file every session loads stays small. The same pressure applies to the global file, which works best as a router of triggers and pointers rather than an encyclopedia. A family's `AGENT.md` gets edited only when a pattern proven in one project is **promoted** to a family-wide standard, with a pointer to the reference implementation.

→ Deep dive: [The Context Cascade](context-cascade.md).

---

### Foundation 3 — The two-role framework

| Role | Designs from | Can it commit? | Strengths |
| :---- | :---- | :---- | :---- |
| **Strategist** | *Outside* the codebase | No | Research, architecture, spec authoring |
| **Executor** | *Inside* the repo | Yes (only role that can) | Planning, code, tests, deploy, git |

The handoff between them is the whole game:

```mermaid
flowchart TB
    S["Strategist<br/>(designs from outside)"] -->|writes handoff spec| H[("Handoff spec<br/>in governance repo")]
    H --> E["Executor<br/>(runs inside the repo)"]
    E -->|reality-check vs production| C{Conflict?}
    C -->|yes| D["Emit delta →<br/>operator approves"]
    C -->|no| X["Execute → QA → push"]
    D --> X
    X -->|logs to changelog| H
```

A third human-shaped role threads through the diagram without appearing in it: the **Operator** — the person who owns the repo, approves deltas, and runs the manual steps in any Operator Action Block. The Strategist and Executor are AIs; the Operator is the human accountability layer that neither AI is allowed to bypass. See [The Two Roles](two-roles.md#the-operator-the-implicit-third-role) for the full definition, and [Operator Clearances](operator-clearances.md) for which of those manual steps should still *be* manual.

#### The cast beyond two

Two roles is the spine, not the ceiling. In practice the cast grows, and the additions sit on a second axis — not *who commits* but *whose output is believed*:

| Actor | Commits? | Output believed? | Typical job |
| :---- | :---- | :---- | :---- |
| **Strategist** | No | Yes | Research, architecture, spec authoring |
| **Co-Strategist / red team** | No | Strategy yes; live-state claims verified first | Adversarial critique, alternate architectures, doctrine review |
| **Executor** | **Yes** | Yes | Reality-check, implement, QA, ship — and orchestrate the tiers below it |
| **Recon agent** | No | No — tagged until verified | Fan-out search, live-web recon, divergent options, first drafts |
| **Offload model** | No | No — tagged until verified | Bulk compute, distillation, batch evaluation, the non-lineage outside view |
| **Operator** | Rarely | — | Sets the grades, approves deltas, owns what can't be undone |

Every added actor inherits the two-role discipline unchanged: only the Executor commits, and every design is checked against production before it runs. What the additions require is a grading rule — how a fact gets promoted from *lead* to *verified*, and why a read-only critic earns provisional rather than full trust. → Deep dive: [The Trust Gradient](trust-gradient.md).

#### Who carries the messages

A cast that grows long enough also changes how messages move. At first the Operator carries them: briefs pasted into a chat app, answers pasted back, questions answered tab by tab. The mature shape takes the human out of transport without taking them out of authority. It has four layers:

| Layer | What it does | Deep dive |
| :---- | :---- | :---- |
| **Callable actors** | The Executor launches the Strategist, co-strategist and recon agent itself, through launchers that enforce each one's limits at launch | [Callable Actors](callable-actors.md) |
| **Session orchestration** | One orchestrator session plans and relays for many Executor sessions; the Operator answers in one tab | [Session Orchestration](session-orchestration.md) |
| **The super-orchestrator** | Requests from outside become work orders, then runs; only program-producible changes ship unattended | [The Super-Orchestrator](super-orchestrator.md) |
| **Scheduled bots** | Agents on another vendor's platform follow signed instructions; a deployer bot alone creates and changes them | [Bot Fleets and the Deployer](bot-fleet.md) |

```mermaid
flowchart TB
    OP(["<b>Operator</b><br/>verbatim answers · standing delegation · the reserved list"])
    subgraph EX["Executor sessions: the only committers"]
        direction LR
        ORCH["Orchestrator<br/>plans · relays · keeps the board"]
        W1["Worker<br/>own worktree"]
        W2["Worker<br/>own worktree"]
        ORCH <--> W1
        ORCH <--> W2
    end
    subgraph CA["Callable actors: launched read-only"]
        direction LR
        ST["Strategist"]
        CS["Co-Strategist"]
        RT["Recon agent /<br/>red team"]
    end
    MAIL[/"Client requests<br/>(a design: read by a lane with no tools)"/]
    REPO[("Repos and<br/>governance files")]
    subgraph PF["Another vendor's platform"]
        BOTS["Scheduled bots"]
    end
    OP <-->|one tab| ORCH
    EX -->|"a launcher checks limits at launch"| CA
    CA -.->|"answer files: designs, tagged leads"| EX
    MAIL -.->|"work orders, data only"| ORCH
    W1 & W2 -->|commit · push| REPO
    REPO -->|"signed cards, read fresh each run"| BOTS
    BOTS -.->|"drops, graded at pickup"| REPO
```

Solid arrows carry authority or code. Dotted arrows carry output that is checked before anything acts on it.

The invariant across all four: authority travels only as the Operator's verbatim words or a standing delegation they wrote, and every gate that matters is code that refuses, not an instruction to the actor it gates.

#### Tier routing

Every task gets a **tier** that decides who handles it and how much protocol applies:

| Tier | Owner | Scope |
| :---- | :---- | :---- |
| **0 — Hotfix** | Executor | Broken build, critical bug — fix first, backfill protocol after |
| **1 — Quick fix** | Executor | Config change, copy edit, small bug — minimal protocol |
| **2 — Standard** | Executor | New feature, API route, schema change — full QA |
| **3 — Strategic** | Strategist → Executor | Architecture, cross-project, protocol changes — Strategist designs, Executor executes |

Default for most work is **Tier 2**.

**Tier negotiation.** Tier assignment is *provisional* until the Sanity Check passes. A task that looks Tier 2 but uncovers architectural ambiguity mid-design is escalated back to the Strategist as Tier 3; a Tier 3 task whose Sanity Check shows the design already fits cleanly may drop to Tier 2 with the Strategist's blessing. The Executor never silently promotes or demotes — escalations are explicit and logged in the checkpoint.

**Tier 0 backfill protocol.** Hotfixes ship without a pre-written handoff, but they don't ship without a paper trail. After a Tier 0 fix lands and the bleed has stopped, the Executor writes a **retroactive checkpoint** at `<repo>/docs/checkpoints/<DATE>-hotfix-<slug>.md` containing: the trigger (what was broken, how it was detected), the diff that shipped, why this couldn't wait for a Tier 2 handoff, and one line for the Strategist on whether anything here should become a family-wide rule. The hotfix isn't "done" until the backfill exists — and the next Strategist session reads it as if it were a delta.

#### Escalation routing — who handles what

Not every issue belongs at the Strategist level. The discipline that prevents the Strategist from becoming a bottleneck on work the Executor could ship faster:

| Issue shape | Correct handler | Why |
| :---- | :---- | :---- |
| Bug in a single repo with no cross-cutting implications (posting error, cron misfire, copy fix, UI glitch) | **Executor directly** | The Executor has production-state awareness the Strategist lacks. Strategist diagnosis is slower and often wrong. |
| Cross-repo coordination (protocol change, multi-repo migration, shared infrastructure change) | **Strategist** | Single source of design across repos prevents drift. |
| Architecture decision (data model, integration pattern, new family of work) | **Strategist** | Decisions encoded once, referenced by every repo that adopts them. |
| New project onboarding, family-wide standard, tooling decision | **Strategist** | Defines the structure the Executor will work inside. |
| Tier 0 hotfix on a single repo | **Executor directly** | Bleed first, paper trail via the [Tier 0 backfill protocol](#tier-routing). |
| "Something broke on <site>" with no cross-repo implication | **Executor directly** | If the Strategist diagnoses single-repo bugs, the loop slows to chat-paced; the Executor lives in the codebase. |

The principle: **route work to the officer closest to the battlefield.** The Strategist's leverage is in cross-repo design and protocol; spending it on single-repo bugs wastes both the round trip and the Strategist's context window. When an issue arrives, the routing question comes before the diagnosis question: *whose level is this?*

When routing is ambiguous (a bug that *might* be cross-cutting), the Executor begins triage and escalates only if the diagnosis reveals cross-repo shape. Escalation is explicit and goes in the checkpoint, the same as tier escalation.

#### What the Strategist must never do

1. Write or edit source files directly.
2. Edit env/config files.
3. Run database commands (push, migrate, seed).
4. Commit or push.

#### What the Strategist *should* do

Research; architect (diagrams, data models, tradeoffs); read the repo (read-only) to ground a spec in real file paths and signatures; write **handoff specs** (file paths, function signatures, env-var names, step-by-step plan, acceptance criteria, and an **Operator Action Block** of manual steps); write checkpoints; answer questions and review screenshots.

> **Read-only inspection is allowed and encouraged.** The Strategist may clone a repo *for reading*, grep it, open files, and quote line numbers in the handoff. What it may not do is edit, run, or commit. A spec grounded in real file paths is dramatically cheaper to execute than one written purely from memory of the schema. See [The Two Roles](two-roles.md#the-strategists-read-only-inspection-window) for the limits.

---

### Foundation 4 — The file-handling protocol

The core operating protocol — it exists because sessions time out, the agent's working filesystem is ephemeral, and two roles share work asynchronously.

**Rule 1 — Plant files on the persistent filesystem.** Write directly to the operator's filesystem, never to the agent's ephemeral container. Verify each write by reading it back. No "I'll save it all at the end."

**Rule 2 — Checkpoint every session, no exceptions.** Location: `<repo>/docs/checkpoints/<DATE>-<slug>.md`. Write one at the start of a multi-step task (plan with all steps unchecked), after each major step, when a timeout feels close, and at session end.

```text
# Checkpoint: <Task Name>
**Date:** YYYY-MM-DD
**Status:** IN PROGRESS | BLOCKED | COMPLETE

## Plan
1. [done] Step one — notes
2. [in progress] Step two — got through X
3. [ ] Step three

## Context for next session
- What was the active task when this ended?
- Which file was mid-edit?
- What decisions aren't obvious from the code?
- What should the next session do FIRST?

## Files modified this session
- path/to/file — what changed and why
```

**Rule 3 — Session-start protocol.** A session picking up existing work reads the latest checkpoint, then the full `AGENT.md` cascade, then the execution roadmap; skips completed work; and writes a fresh checkpoint noting where it resumed.

**Rule 4 — Decompose large tasks.** Atomic steps, each producing files on disk, each independently valuable. Prefer many small files over one giant file.

**Rule 5 — Audit your tool surface.** Before relying on a write tool, prove out *where it writes* with a throwaway probe file. The path argument doesn't constrain the destination — the tool does. A generic-sounding name (`create_file`, `save`, an "artifact" tool) can land your file in the agent's container even when the path looks correct. See the [File Handling deep dive](file-handling.md#rule-3--audit-your-tool-surface-before-you-trust-it) for the test and a list of common surprises.

**Rule 6 — Recover from crashes against the disk, not the plan.** When a session times out, the next session reads the checkpoint and *verifies every "done" step against the filesystem* before resuming. The plan is intent; the files are fact. They diverge whenever a timeout lands between an intent and a write. See [File Handling — Rule 5](file-handling.md#rule-5--error-recovery).

**Rule 7 — Anti-patterns.**

| Anti-pattern | Why it's bad | Do instead |
| :---- | :---- | :---- |
| Write to the agent's container | Files vanish on timeout | Write to the persistent filesystem |
| Save all files at the end | Timeout = total loss | Write each file as completed |
| Skip verification | A "success" response can lie | Always read the file back |
| Trust an un-audited write tool | Tool name doesn't tell you where it writes | Run a probe-file test once per new tool |
| Resume a crashed session from the plan | The plan is intent; the files are fact | Verify each "done" step against the disk first |
| Skip checkpoints on "small" tasks | Small tasks grow | Always checkpoint |
| Strategist writes code directly | No type-check, no conventions | Write a handoff spec for the Executor |
| Strategist edits env files | Wrong var names, missed trims | List the vars in a handoff spec |

→ Deep dives: [File Handling](file-handling.md) (the mechanics: which tool, which filesystem, verify, recover) · [Checkpoints & Handoffs](checkpoints-handoffs.md) (the artifacts that carry state across time and roles).

---

## Layered protocols

The four foundations are necessary but not sufficient. Four more protocols bolt on top to handle the cross-cutting concerns that span foundations.

### Layered protocol — the Sanity Check

Because the Strategist designs blind (even with read-only inspection, the live data is the Executor's to see) and the Executor sees production, **every handoff is a design, not a law.** Before implementing one, the Executor runs a **pre-edit pass**: a data-state check (query existing records — after confirming [which database](environment-targeting.md) the queries will hit), a conflict check (naming, unique constraints, FK relationships), a reversibility check (flag anything already sent, paid, or deployed), and, on cross-cutting or load-bearing work, a blast-radius check (find every consumer of what changes by searching the current code, and read each one).

If it finds a conflict, the Executor emits a **delta** — what the spec says vs. what production shows, the minimal correction with evidence, the risk of following the spec as written, and adjusted acceptance criteria — and the operator approves before execution.

**Bounded deviation:** the Executor may deviate only when *all three* hold — the evidence is file-anchored and reproducible, the deviation is minimal and risk-reducing, and scope doesn't expand materially. Every deviation is logged in the completion summary and accumulates in the project's changelog; recurring ones get promoted to family standards — or, when they recur across families, into the cross-family [Delta Log](delta-log.md).

→ Deep dives: [the Sanity Check, in isolation](sanity-check.md) · [how Bounded Deviation works](bounded-deviation.md) · [the Delta Log](delta-log.md)

---

### Layered protocol — Post-execution QA (Tier 2+)

After any Tier-2-or-up work, the Executor must, in order: run the type-checker to zero errors; audit the diff so only intended files changed; scan for hardcoded secrets, unauthenticated admin routes, and unguarded public endpoints; clean up stray debug logging and TODOs; give every observed defect a disposition — fix, record, or baseline; verify each acceptance criterion PASS/FAIL; emit a one-line QA report; announce each production-structural change; list any manual steps in an Operator Action Block; and push to main, then confirm the deployment for that commit is actually live (never mark complete with unpushed commits, and never treat a successful push as evidence of a deploy).

→ Deep dive: [The QA Gate](qa-gate.md).

---

### Layered protocol — Governance Sync

At session start, the Executor pulls the shared governance repo (fast-forward only) to get the latest Strategist state. At the end of any session that changed shared governance files (global/family context files, agent memory), it copies those changes back, commits, and pushes. This keeps Strategist and Executor in sync **through files**: the Strategist reads the governance repo to learn what shipped; the Executor reads it to learn what's been handed off. Per-repo `AGENT.md` files are read in place and not synced — only the un-tracked shared files need explicit syncing.

The hard part isn't the happy path — it's what happens when Strategist and Executor make overlapping edits in concurrent sessions, or a fast-forward isn't possible. The deep-dive covers the conflict-resolution path, the "Strategist wins on governance, Executor wins on execution state" rule, and the audit log that catches sync failures before they corrupt state.

→ Deep dive: [Governance Sync](governance-sync.md).

---

### Layered protocol — The roadmap system

A multi-layer ledger that lets a small cast and ~30 repos agree on "what's shipped, queued, deferred" without anyone holding the whole graph in their head.

**Two genres — never merged:**

| Genre | Lives in | Writer | Purpose |
| :---- | :---- | :---- | :---- |
| **Product roadmap** | The governance repo | Strategist | Tier/pricing decisions, version planning, deferred product questions |
| **Execution roadmap** | Each repo's `docs/roadmap.md` | Executor | What's left to build, handoff IDs, completion timestamps |

Conflation is the failure mode: when a handoff bundles product-shape items (decisions, renames) with execution-shape items (file paths, commit boundaries), the Executor splits them — product items to the governance repo, execution items to the repo's roadmap.

**One index, one entry point.** A single hand-maintained index file in the governance repo catalogs every product roadmap, every execution roadmap (with links), the complementary registries, and a staleness table. It's the first thing to read before sprint planning or cross-family moves — and the place drift gets caught on audit.

**Three dialects, by work-shape.** Each family evolved its own execution-tracking convention because each family is shaped differently. These are *not* normalized — forcing one convention across differently-shaped work is itself an anti-pattern.

- **Dialect A — centralized rollup.** Driven by handoff-ID prefixes (e.g., `H-042`). Three-file split: active / deferred / archive (timestamped), with a small script migrating completed items to the archive. Sub-repos keep no roadmap of their own; everything rolls up to the command repo's master. One service is the deliberate exception.
- **Dialect B — per-project.** Driven by phase IDs (`1A`, `2B`, `3a–3j`). One file per repo, changelog-style. The repo's `AGENT.md` changelog is the authoritative ledger; the roadmap is a pruned restatement. No deferred/archive split; every project owns its own roadmap; no master.
- **Dialect C — umbrella constellation.** Driven by numbered priority sections (Status / Spec / Problem / Fix). Dual-file: an umbrella-level execution roadmap for cross-site work (lives in the umbrella, not in any one repo) plus a per-repo **registry** — a site-status table and family changelog that is explicitly *not* an execution roadmap. No automation; completions accumulate in a session log.

**A third surface — the dashboard.** An internal dashboard app keeps a database-backed roadmap table rendered as a dashboard widget. It is a *third* surface that does **not** auto-sync with the markdown roadmaps — if an item belongs on the dashboard, it's added there explicitly. The dashboard exists because some audiences (a stakeholder, a client view, an at-a-glance status page) need a *rendered* roadmap, not a markdown one. Treating it as the source of truth would break the system; treating it as an opinionated read-only projection that's manually curated keeps it useful.

→ Deep dive: [The Roadmap System](roadmap-system.md).

---

### Layered protocol — the supporting disciplines

The four protocols above are the spine. As an enterprise grows, twenty-three more disciplines become load-bearing — each one a deep-dive in its own right.

Model Orchestration and the Trust Gradient are the meta-disciplines — together they govern *which tier* of reasoning each of the other disciplines runs on and *whose output* is believed when it comes back. They're listed first because they precede the others functionally: they decide how each one is run and what counts as a result, not just that it happened.

- **[Model Orchestration](model-orchestration.md).** The top-tier reasoning model is also the one tempted to do the grepping. Down-model the *gathering* — search, read, enumerate, bulk-extract — to a cheaper tier, and keep the *judging* — synthesis, prioritization, the Sanity Pass — on the heavy tier. Heavy is the default; you justify routing down, never staying up. Tier and reasoning effort are two independent axes: risk picks the tier, difficulty picks the effort.
- **[The Trust Gradient](trust-gradient.md).** Once a recon agent, a bulk-compute model, and a read-only critic are all producing text, they all produce the *same* text — fluent and confident. Grade the actor, not the prose: authoring actors are believed, a provisional co-strategist is believed on strategy but checked on live state, and non-trust surfaces produce tagged leads that expire. Verification flows one way — up.
- **[Callable Actors](callable-actors.md).** When the Executor launches the Strategist, co-strategist and recon agent itself, the planner-can't-commit line moves out of the product boundary and into a launcher. The launcher offers read-only tools and no connectors, checks the run's own initialization record and kills a mismatch, names the model and effort and reads them back, and writes the answer itself. Grades don't move with the transport.
- **[Session Orchestration](session-orchestration.md).** Many Executor sessions on one roadmap become one run. An orchestrator owns the board, the plan, the questions and every shared ledger, and never touches client code. Workers each take one task in their own worktree and run the Sanity Check on every assignment. Only the Operator's verbatim words, or a standing delegation with a reserved list, carry authority.
- **[The Super-Orchestrator](super-orchestrator.md).** Untrusted requests become shipped work only when no process holds untrusted input, credentials and a way out at once. Every gate is code that refuses, only program-producible changes ship unattended, and autonomy is earned per class and per message type through phases with exit tests.
- **[Operator Clearances](operator-clearances.md).** A gate either *prevents* something or merely *informs* the human. Gates that only inform become clearances: the agent acts, a durable reviewable artifact records it, and a one-line announcement preserves the awareness. Gates that genuinely prevent — custody, money, outward sends, unbounded destruction — never graduate.
- **[Enforcement, Not Attestation](enforcement.md).** A rule an agent can break by forgetting is a promise. Inventory what each actor can actually do, keep posture in a file the guards read, guard every door with one verdict, quarantine non-trust output by construction, and put the guidance in the refusal.
- **[Auditing the Rules](rule-audits.md).** Governance is code nobody tests. Classify every rule by the mechanism that enforces it, diff the permission layer against the prose, give guards fixture testbeds and red teams, prove each hook by its effect on the agent, and test skills blind against no skill.
- **[The Post-Build Red Team](post-build-red-team.md).** A design review can't show what the code gets wrong. Triggered work gets attacked as built, by a different model family, code-only at a pinned commit. The Executor verifies every finding and re-rates its severity against the real threat model, and Medium and above are fixed before switch-on.
- **[Verify by Destination](verify-by-destination.md).** A 200, a message id, and a successful push describe the request. Name where the work was supposed to land and look there, from outside the system that reported success.
- **[Honest Checks](honest-checks.md).** A check must be able to say *clean*, *found something*, and *couldn't look*. It reports its coverage, is proven able to go red before it's trusted green, and is never made green by removing the control it measures.
- **[Defect Disposition](defect-disposition.md).** Every warning, error, or failing check the agent observes gets a durable disposition — fix it, record it, or pin it under a ceiling that only goes down. A mention in a summary dies with the session.
- **[Reading the Outside World](external-sources.md).** A fetch that returns a JavaScript shell, a stale secondary reference, or a firewall block all look like success. Go to the primary source and escalate the *tool* — plain fetch, then a rendering browser, then optional cheap-tier distillation — rather than downgrading to whatever copy is easiest to read. Contract-critical facts get checked against the rendered primary.
- **[Durable Memory](durable-memory.md).** The agent forgets between sessions by default. A typed, indexed cross-session knowledge store — one fact per file, frontmatter declares the contract, index loads at session start — is what keeps yesterday's lesson binding tomorrow. Without it, the agent re-proposes approaches you've rejected and re-learns the same gotchas every session.
- **[Architecture Graphs](architecture-graphs.md).** A Strategist designs from outside the codebase, so a structure view is genuinely useful — built fresh, on demand, for the one repo about to be designed on. Structural questions are answered from the current code; a graph is a dated snapshot, and a standing refresh duty with no reader was retired on measurement.
- **[Infrastructure Limits](infrastructure-limits.md).** Every vendor in the stack has limits, quotas, and prices that AI training data is confidently wrong about. A dated, operator-verified, in-repo file is the source of truth; every session that touches infrastructure reads it before reasoning and updates it after changing anything. Gotchas are first-class — scar-tissue memory of every silent failure mode the team has learned.
- **[Autonomous Loops](autonomous-loops.md).** Anything that runs without a human in the room — crons, webhooks, long-running agents — needs a documented kill switch, a heartbeat that's actually watched, a named owner, and a dry-run first cycle. Loops carry tier discipline by blast radius.
- **[Bot Fleets and the Deployer](bot-fleet.md).** Scheduled agents on a platform you don't host read one contract fresh every run and follow only signed instructions, with the key pinned outside the repo. Messages between bots are data. A deployer bot acting on signed orders is the only way bots are created or changed, and every drop is graded.
- **[Component Models](component-models.md).** A component several repos need is installed from a clean, governed copy, never ported out of a live client repo. The core is never edited in place, seam lines no type can see are pinned, and a fix reaches every adopter in the same session.
- **[Secrets and Rotation](secrets-and-rotation.md).** Two AIs and a human share a codebase; none of them should ever see a production secret in plaintext. Names appear in handoffs; values live only in the operator's password manager and the hosting console. Every secret has a rehearsed rotation playbook and a leak protocol.
- **[Environment Targeting](environment-targeting.md).** Most local environment files point at production, and nothing says so. Every file that holds a database credential states its target in a machine-readable marker; no marker means production; a guard reads the marker before the irreversible commands run.
- **[Dependency Management](dependency-management.md).** The lockfile is the source of truth. The Strategist designs against the lockfile, not the manifest. Upgrade cadence is declared per release tier; majors are Tier 3. A monthly audit catches divergence, vulnerabilities, and abandonment.
- **[Cost Management](cost-management.md).** Every recurring spend has a named owner and a budget. Spend reviews happen on a fixed cadence; overruns trigger the same backfill discipline as a Tier 0 hotfix. Circuit breakers fail closed.

These layered disciplines connect into the spine the same way the others do: they ride on the four foundations, they accumulate evidence in changelogs, and they earn their place by surviving real failures. Adopt them when your shape demands them — not before.

---

## Lifecycle of one phase (end-to-end)

A typical Tier-2 phase:

1. **Strategist** writes a handoff spec to the governance repo (grounding it in read-only repo inspection where useful).
2. **Executor** starts a session: pulls the governance repo, reads the handoff, reads the `AGENT.md` cascade, reads the latest checkpoint.
3. **Executor** runs the pre-edit Sanity Check against production; emits any deltas; the **Operator** approves.
4. **Executor** writes an initial checkpoint with the plan, all steps unchecked.
5. **Executor** works step by step — writing files to the persistent filesystem, verifying each write, and updating the checkpoint as steps complete.
6. **Executor** runs post-execution QA (type-check, diff audit, security scan, hygiene, defect disposition).
7. **Executor** commits and pushes — the deploy is the review — then confirms the deployment for that commit is live. If the work hits a red-team trigger, the [post-build red team](post-build-red-team.md) runs now, and "done", switch-on, and "ready" to a client wait for the Executor's verification of it.
8. **Executor** updates the repo's `AGENT.md` changelog with the phase entry, any deltas, and any family-standard candidates. Recurring or cross-family deltas also land in the [Delta Log](delta-log.md).
9. **Executor** writes a final checkpoint, including an **announce block** naming every production-structural change it applied (schema columns, env vars set, data fixes) and an **Operator Action Block** holding only what genuinely can't be cleared — an outward-facing send, a registrar step, a billing change, a smoke test to walk by hand.
10. **Executor** runs Governance Sync.
11. **Operator** reads the announce block and runs whatever is left in the Action Block. If a routine infrastructure step is sitting in that block, the [clearance](operator-clearances.md) is what needs fixing — not the operator's evening.

The **next session** picks up from the checkpoint and the changelog entry. Nothing is lost.

---

## When you're over-engineering this

The model scales down. If you're hitting the patterns below, you've adopted more of it than your situation warrants:

| You've over-engineered if… | What to do instead |
| :---- | :---- |
| You have one repo and a four-level cascade | Use a single `AGENT.md`. Add levels only when two repos copy-paste a rule. |
| You're writing handoffs to yourself for a session you'll execute in 10 minutes | Write a one-line checkpoint instead. Handoffs are for crossing role boundaries; if there's no boundary, skip them. |
| You're maintaining a roadmap index with one roadmap in it | Drop the index until you have two surfaces to reconcile. |
| You're running the full QA gate on a Tier-0 hotfix | Run type-check + diff audit only; backfill the rest via the Tier-0 protocol. |
| The Delta Log has fewer than ~5 entries and nothing has been promoted | You don't need it yet; deltas can live in `AGENT.md` changelogs until a pattern emerges. |
| You're treating the Strategist/Executor split as different tools when one tool can do both | Keep the *discipline* of the split (a planning pass, then an execution pass) — but you don't need two products to enforce it. |
| You're running an orchestrator session for two tasks in two repos | Two sessions, two worktrees, one shared-files rule. Orchestrate when questions start arriving from more tabs than you can watch. |
| You're red-teaming styling and copy changes | Keep the trigger list; work below it gets your own review. |
| You're signing instructions for a bot that can't write anywhere that matters | Read its instructions from a protected branch; add signing when a bot can write to the repo it reads from. |

The transferable core is small: two roles, files as the only memory, reality-check before executing, declared precedence, accept drift and catch it on audit, and verify where things landed. Everything else earns its place by surviving a real failure first.

---

## Related

- [Getting Started](getting-started.md) · [The Two Roles](two-roles.md) · [The Trust Gradient](trust-gradient.md) · [Callable Actors](callable-actors.md) · [Session Orchestration](session-orchestration.md) · [The Super-Orchestrator](super-orchestrator.md) · [Bot Fleets and the Deployer](bot-fleet.md) · [The Context Cascade](context-cascade.md) · [File Handling](file-handling.md) · [Checkpoints & Handoffs](checkpoints-handoffs.md) · [The Sanity Check](sanity-check.md) · [Bounded Deviation](bounded-deviation.md) · [Operator Clearances](operator-clearances.md) · [Enforcement, Not Attestation](enforcement.md) · [Governance Sync](governance-sync.md) · [The Roadmap System](roadmap-system.md) · [The QA Gate](qa-gate.md) · [The Post-Build Red Team](post-build-red-team.md) · [Auditing the Rules](rule-audits.md) · [Component Models](component-models.md) · [Defect Disposition](defect-disposition.md) · [Honest Checks](honest-checks.md) · [Verify by Destination](verify-by-destination.md) · [The Delta Log](delta-log.md) · [Model Orchestration](model-orchestration.md) · [Durable Memory](durable-memory.md) · [Architecture Graphs](architecture-graphs.md) · [Reading the Outside World](external-sources.md) · [Autonomous Loops](autonomous-loops.md) · [Infrastructure Limits](infrastructure-limits.md) · [Secrets and Rotation](secrets-and-rotation.md) · [Environment Targeting](environment-targeting.md) · [Dependency Management](dependency-management.md) · [Cost Management](cost-management.md)
- Back to the [main playbook](../README.md)
