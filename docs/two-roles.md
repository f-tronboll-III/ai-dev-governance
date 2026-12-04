# The Two Roles

> One AI that both plans and executes is its own reviewer — which means it isn't reviewed at all. Split it into a Strategist that designs and an Executor that ships, and let nothing cross the line between them except a written handoff.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** none — start here

---

## The wall

Hand a single AI the whole job and you get one of two failures.

Give your chat assistant filesystem access and it edits production blind — no type-check, no conventions, guessing at data it has never seen. Or let your terminal agent freelance the architecture and it commits hard to a half-formed plan, three files deep, before anyone weighed the design. A single agent that both plans and executes has no independent check on its own reasoning. That's fine until the day it's confidently wrong.

## The rule

**Two roles, one hard line.**

- The **Strategist** designs from outside the codebase and **never commits.**
- The **Executor** works inside the repo and is the **only** role that commits.
- The only thing that crosses the line is a **handoff** — a written spec the Executor implements under real tooling. Not a verbal "go ahead," not a snippet the Strategist wrote and the operator paraded in.

## How it works

The **Strategist** is your researcher and architect — strong at long-context reading, weighing tradeoffs, and writing detailed specs. It has four hard *nevers*: no editing source, no editing env/config, no database commands, no commits.

The **Executor** lives in the repo. It reads the [`AGENT.md` cascade](context-cascade.md) at startup, runs the build, tests, and DB queries, and pushes. Because it's the only role that can change the world, it's also the role that runs the [Sanity Check](sanity-check.md) — the check belongs with the eyes that can actually see production. It is also the role that *orchestrates* — dispatching cheaper subagents for mechanical work and keeping the judgment for itself (see [Model Orchestration](model-orchestration.md)).

### When the cast grows past two

Two roles is the spine, not the ceiling. Most setups that run this for a year end up with more producers than two — a recon agent that sweeps twenty repos faster than either role, a cheap bulk model for token-heavy grinding, a second chat model with read-only repo access whose criticism is good precisely because it *doesn't* share your primary model's blind spots.

None of that breaks the split. The Strategist/Executor line is about **who commits**; the additions sit on a second axis entirely — **who is believed.**

| | Strategist | Co-Strategist | Executor | Recon / offload tools | Operator |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Commits? | No | No | **Yes** | No | Yes (rarely) |
| Output believed? | Yes | Strategy yes, live-state claims verified | Yes | No — tagged until verified | — |

The full grading rules — how a tag comes off, why a read-only critic gets provisional trust rather than full or none, and why the outside view has to come from a different model lineage — are in [The Trust Gradient](trust-gradient.md). The rest of this doc is the two-role spine and the human line around it, which every added actor inherits unchanged.

### When the Executor can call the Strategist

The split began with the Strategist in a chat app and the Operator carrying briefs and answers between the two. It doesn't have to stay that way. The Executor can launch the Strategist, a Co-Strategist and the recon agent itself, and the Operator stops being the message bus.

What must not move is the line. A Strategist the Executor launches still can't write, commit, or reach production, and a prompt can't guarantee that. The launcher has to: read-only tools, no connectors, no inherited settings, all checked when the run starts, and the launcher, not the Strategist, writes the answer file. Every answer is still a design that the Executor reality-checks before building on it. → [Callable Actors](callable-actors.md)

### The Operator: the implicit third role

Strategist and Executor are the AIs. The **Operator** is the human — the person whose repos, secrets, and reputation are on the line. They are not a fourth AI; they are the accountability layer the two AIs route around but never replace.

The Operator:

- **Approves deltas** when the Sanity Check finds a conflict. The AIs propose; the Operator decides.
- **Executes the Operator Action Block** — secrets, manual migrations, anything explicitly marked human-only in a handoff.
- **Resolves cross-role conflicts** — when Strategist and Executor disagree about scope or tier, the Operator is the tie-breaker.
- **Owns the trust dial.** Tightening or loosening Gate 3 of [Bounded Deviation](bounded-deviation.md), promoting a recurring delta into family standard — these are Operator decisions, not agent decisions.

In solo use, the Operator is *you* and the role is often invisible — you just approve as you go. In a team setting, the Operator is whoever owns the repo. Either way, naming the role explicitly is what stops the two AIs from quietly inheriting human accountability they were never built to hold.

### The Strategist's read-only inspection window

The four *nevers* above are about *writing.* They are not a prohibition on *reading.* The Strategist is encouraged to clone a repo for inspection — grep it, open files, quote real line numbers in the spec, sanity-check its own assumptions against the schema and routes before writing a handoff. A spec grounded in real file paths is dramatically cheaper for the Executor to execute than one written purely from the schema in the Strategist's head.

The limits are sharp:

- **Read only.** No `git add`, no `git commit`, no edits, no `npm install`, no `*.env` reads or writes, no DB queries.
- **No execution.** No running the test suite, no migrations, no scripts — reading is allowed because it can't change state; running can.
- **Don't substitute for the Sanity Check.** The Strategist sees the *code*; the Executor sees the *live data.* Read-only inspection improves the spec; it doesn't replace the Executor's pre-edit pass against production.

If the Strategist's inspection turns up something that would change the design — a function signature that's already different, an env var with a name collision — fold it into the handoff *before* writing it, rather than letting the Executor discover it as a delta.

**Tier routing** decides who owns a task:

| Tier | Owner |
| :---- | :---- |
| 0 Hotfix · 1 Quick fix · 2 Standard | Executor |
| 3 Strategic (architecture, cross-repo, protocol) | Strategist designs → Executor executes |

The handoff is the interface between them: file paths, signatures, env-var names, an ordered plan, acceptance criteria, and an Operator Action Block of manual steps. See [Checkpoints & Handoffs](checkpoints-handoffs.md).

**Tier is provisional.** Assignment is a starting hypothesis, not a contract. If a Tier-2 task uncovers architectural ambiguity mid-design — a new pattern, a cross-repo implication — the Executor escalates it back as Tier 3 before continuing. Going the other way, a Tier-3 spec whose Sanity Check shows the design fits cleanly can drop to Tier 2 with the Strategist's blessing. **The Executor never silently re-tiers**; every escalation or demotion is logged in the checkpoint with a one-line reason.

**Tier 0 ships first, files paper second.** A hotfix doesn't wait for a handoff — by definition there's no time. But the protocol isn't skipped, it's *backfilled*. After the fix lands and the bleed stops, the Executor writes a retroactive checkpoint at `<repo>/docs/checkpoints/<DATE>-hotfix-<slug>.md`: what was broken, how it was detected, the diff that shipped, why it couldn't wait, and a one-liner for the Strategist on whether anything here belongs in a family-wide rule. The hotfix isn't done until the backfill exists. The next Strategist session reads it the same way it reads any delta.

## Worked example

A Tier-3 task: *"add multi-tenant support."*

- The **Strategist** researches approaches, then writes a spec: the data-model changes, the migration order, the env vars required, explicit acceptance criteria, and an Operator Action Block (*"run the migration — you, not the agent"*).
- The **Executor** picks it up, sanity-checks against the live schema, implements step by step, runs the [QA gate](qa-gate.md), and pushes.

Contrast the anti-pattern: mid-chat, the Strategist says *"this is easy, I'll just edit the schema file"* and writes a migration against a data model it has never queried. That's Lesson 1 in one sentence, and it's exactly the line this split exists to hold.

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| One agent plans *and* executes | No independent check on the plan | Separate the roles — even two sessions of the same tool |
| Strategist has commit access | Blind edits reach production | Strategist writes specs only; Executor commits |
| Executor invents architecture mid-task | Commits to an unreviewed design | Escalate to Tier 3; let the Strategist design first |
| "Just this once" line-crossing | The exception quietly becomes the norm | Hold the line; write the one-line spec |

## Adapt it to your setup

- **Solo:** you're the Operator. The two AI roles can be two tabs or two terminals — a planning session and an execution session. The discipline is keeping them separate, not owning two products.
- **One tool that can do both** (a terminal agent that also plans well): keep the *discipline* of the split anyway — a distinct planning pass that produces a written spec, then a distinct execution pass against it. The artifact is the point.
- **Same-modality pairings.** Two chat-based AIs (a Perplexity Strategist and a ChatGPT review pass, say) or two terminal-based ones (Claude Code planning vs. Codex or Grok Build executing) both work fine. The split is about *who has commit access*, not about chat-vs-terminal. As long as the planning agent has no write access and the executing agent does, the discipline holds.
- **Multiple Strategists.** Nothing in the model says you can only have one. Different long-context strengths and different blind spots are worth having in the room at once; the handoff to the single Executor is the convergence point. The shop this playbook came from runs a primary Strategist in a chat app, a maverick co-strategist with read-only repo access whose job is to argue, and one Executor that ships.
- **Adding a critic on purpose.** The most valuable second strategist is one you've explicitly instructed to be contrarian — a reviewer that agrees with your protocol is a mirror, not a review. Give it read access, weigh its arguments on their merits, and check its factual claims about live state, which will be stale. See [The Trust Gradient](trust-gradient.md).
- **Choosing tools:** Strategist = strong research / long-context / architecture, no repo access needed. Executor = repo-native, runs your build, commits. See the [actor table](../README.md#-works-with-any-strategist--executor).

## The Operator's hard line: what even the Executor doesn't do

The Executor is the role with commit access. That is not the same as authorization for *every* mutation. There is a narrower band of actions — irreversible, outward-facing, or destructive of something the agent didn't create — that the Executor stops at and hands to the human, even though it has the technical ability to proceed.

This is the counterpart to the role split itself. The Strategist's boundary is *no writes at all.* The Executor's boundary is *no writes that the Operator alone can undo, audit, or be held accountable for.* Naming the line explicitly is what stops the Executor from quietly inheriting human accountability the same way an unsplit agent inherits reviewer accountability.

The scar tissue is concrete. A CLI command to set environment variables on a hosting platform looks identical to a dashboard click — except the CLI silently creates separate per-environment entries while the dashboard offers an "All Environments" option that the CLI doesn't expose. A year of config drift starts there. A handoff that renamed a billing record looked safe — except the record had already-sent invoices attached, and the rename landed under the wrong customer name on already-paid receipts. Both were within the Executor's technical authorization. Both should have stopped at the line.

### Where the line actually falls

The line is drawn by **who undoes the damage**, not by how technical the action looks. That distinction matters, because the intuitive version of this rule — *"infrastructure is scary, so the human does infrastructure"* — is wrong in both directions, and gets more wrong over time.

Four categories genuinely stop at the human:

1. **Custody, identity, and money.** Registrar transfers, domain purchases, nameserver cutovers, account creation, billing and plan changes. Irreversible, out of band, and they change who *owns* the thing rather than what it does.

2. **Outward-facing sends.** Email blasts, social posts, transactional notifications to real recipients — anything that reaches an inbox or a public feed and can't be unsent. The Executor may *prepare* the send: render the template, queue the payload, dry-run against a sample. Then it stops. The unit of approval is *the send,* not the code that performs it. And "prepared" has to stay true: a create-draft call that returns an id is not proof of a draft — one client reply went out to two recipients while the agent reported it drafted. Read every staged item back and report the state the system shows, at the moment you report it. See [Verify by Destination](verify-by-destination.md#read-back-the-irreversible-ones).

3. **Overwrites of data the agent didn't create.** Renaming a record that already has dependents. Replacing a file whose history you can't reconstruct. Modifying rows entered by a human or another system. *If you didn't write it, you don't overwrite it without an explicit hand-off.* The [Sanity Check](sanity-check.md) surfaces these collisions; this rule is what it escalates to.

4. **Unbounded destructive operations, and guest actions on systems you don't own.** Mass deletes without a tight predicate, truncations, drops. Vendor APIs that bill per call, deletion endpoints on third-party stores. The vendor's view of intent is binary; the Operator is the disambiguator.

   *Tight* is not the test, though; *matching what you created* is. An Executor cleaning up after a verification probe deleted by the probe's email address — a narrow predicate by any reading — and removed three rows: its own, plus two records of the Operator's real past sign-ins. A second cleanup selected by the status its row happened to be in and took a deliberately unpublished draft with it; its "rows deleted equals rows selected" assertion passed, because that comparison can't fail. A third, scoped by "newer than the baseline timestamp," would have matched a real row because the database stored finer timestamp precision than the script read back. The discipline: capture the primary key the probe creates, delete by that key, assert the count against what the probe *created*, and bracket the probe with a total `count(*)` before and after — the only number no predicate can fool. If it goes wrong anyway, restore from a point-in-time snapshot and diff the whole table; never restore from a seed file, whose defaults may differ from what was live.

Notice what is *not* on that list: routine environment-variable writes and production schema migrations. Both were on it originally, and both earned their way off — not by the rule loosening, but by the underlying capability problem getting solved. The env-var gate existed because a platform CLI silently created per-environment entries where the dashboard offered an "All Environments" option; the honest fix turned out to be *use the API call that sets every environment explicitly*, not *make the human paste forever*. The migration gate existed to keep the Operator aware of structural change; that awareness is preserved better by a committed, idempotent migration file plus a one-line announcement than by an 11pm copy-paste that leaves no artifact at all.

That maturation — from **gate** to **clearance** — has its own deep dive: [Operator Clearances](operator-clearances.md). The short version is that a gate does two jobs, *preventing* and *informing*, and only the first is worth a human's evening.

### How the Executor signals it

The handoff format already has the slot: an **Operator Action Block** at the end of every handoff, listing the steps the human will execute. When an Executor hits one of the four categories *mid-execution* — not anticipated in the Action Block — it does what the Sanity Check does for design conflicts: stops, writes a delta, and waits. The delta names the action, the category, and the specific risk; the Operator approves or rewrites.

The inverse is a bug worth catching: **when a routine, already-cleared step appears in an Action Block, the clearance is broken, not the operator.** An Action Block padded with pastes teaches everyone to skim it, and the one genuinely irreversible item in there inherits that skim.

The five-second test: *if this action goes wrong, who's the one undoing it?* If the answer is *the Operator, not the agent,* hand it off before you take it.

### Line anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| Sending an email blast on the Operator's behalf because the template is ready | The render is the easy part; the *unsend* doesn't exist | Render and stage; Operator hits send |
| Renaming a record because the schema makes it look orphaned | "Looks orphaned" and *is* orphaned are different; the dependents may live in a table the agent didn't query | Sanity Check first; if dependents exist, hand to the Operator |
| Treating Executor authorization as universal because no individual mutation looks dangerous | The aggregate is the danger; one call doesn't fragment config, but the *pattern* does over a year | Categorical rule, not per-call judgement |
| Keeping a gate because it's always been there | Nobody can say what it prevents, so nobody can say when it's safe to drop | Name the job — prevent or inform — and retire the informers into clearances |
| Retiring a gate without an announce step | You removed the friction *and* the awareness; the human loses the plot on their own infrastructure | Clearance = safe capability path + durable artifact + one-line announcement |
| Reporting "drafted" because the tool returned an id | The message may already have been sent | Read it back; report its state at that moment |
| Cleaning up a probe by a business predicate | A "tight" WHERE still matches real rows, and reports success | Delete by the primary key the probe created; bracket with total counts |

### Why this isn't "just trust"

It would be cleaner if the four categories were enforced mechanically — CI rules, platform IAM, a tool blocklist. Where you can do that, do. Most setups can't enforce all four at the platform layer, and discipline fills the gap. But once the categories are named, mechanical enforcement gets easier to add incrementally: a pre-commit hook, a CI step requiring manual approval, an email integration scoped to drafts-only. Each one hardens a line that already existed.

The role split establishes *the Strategist doesn't write.* This section establishes *the Executor doesn't write past the Operator's accountability.* Same shape at two scales — the agent's authority is always bounded by who undoes the damage.

## Non-trust tools — instruments, not actors

The Strategist / Executor / Operator triple is usually joined by a category that *looks* like an actor but isn't: a recon agent, a bulk-compute wrapper, a divergent-brainstorm tool, a cheap-tier gatherer fanned out across a codebase. These produce text that reads exactly like a Strategist's analysis or an Executor's finding — and that resemblance is the trap. Naming the category is what stops the Executor (or, worse, the Strategist) from treating a wrapper's output as a deliverable rather than as raw material.

A non-trust tool is bound by four clauses:

- **Tools, not actors.** Output is unverified input to a verifying Strategist or Executor step — *never* a deliverable on its own.
- **Never mutate production.** It reads, generates text, and returns a response. It does not commit, deploy, send, charge, or write to a database.
- **Never author durable governance or executable artifacts.** It may *propose* a handoff, a config, or a draft; an authoring actor writes the final version that anything downstream depends on.
- **Ingest no personal data.** Customer, donor, patient, or employee data never crosses the wrapper boundary. Reasoning over personal data stays with the in-trust actors.

**Why this matters.** The temptation is to act on a wrapper's fast, cheap, plausible-sounding output *because* it's fast and cheap. The failure has the same shape as acting on a stale memory entry without re-checking it: the wrapper sounded right, and right-sounding quietly became done. The fix is a literal tag on every fact a non-trust tool surfaces — `[TOOL-NAME-UNVERIFIED]`, or any marker you like — that doesn't come off until an in-trust actor confirms it. Until then it's a lead, not a fact.

**The genuine-outside-view bonus.** There's a second, quieter reason to keep one around. When your Strategist is an instance of one model family, its self-review can't catch that family's blind spots — it shares them. A tool drawn from a *different* lineage is the only path to real red-teaming: a second opinion that doesn't inherit the first one's assumptions. Sameness of lineage is exactly what you don't want in the outside view.

**Between "trusted" and "non-trust" there is a third grade** — a co-strategist with read-only repo access, whose *strategy* you believe and whose *claims about live state* you check, because it reads a snapshot and goes stale in hours. The full grading rules, the tag lifecycle, and the file-anchored receipt standard live in [The Trust Gradient](trust-gradient.md). [Model Orchestration](model-orchestration.md) covers the orthogonal question of which *tier* does which kind of work.

## Related

- [The Trust Gradient](trust-gradient.md) — the cast beyond two roles, graded by whose output is believed
- [Callable Actors](callable-actors.md) — the Executor launching the Strategist, with the line enforced by the launcher
- [Session Orchestration](session-orchestration.md) — many Executor sessions, one orchestrator, one tab for the Operator
- [Operator Clearances](operator-clearances.md) — how a human gate matures into an agent clearance without losing the awareness it provided
- [Checkpoints & Handoffs](checkpoints-handoffs.md) — the artifact that crosses the line
- [File Handling](file-handling.md) — the "tempted to just fix it quick" pattern and the escape valve
- [The Sanity Check](sanity-check.md) — why the Executor, not the Strategist, validates against production
- [Bounded Deviation](bounded-deviation.md) — what the Executor may do without asking
- [Governance Sync](governance-sync.md) — how Strategist and Executor stay aligned across sessions
- [Model Orchestration](model-orchestration.md) — which tier does which kind of work; non-trust tools as the cross-family case of "down-model the gathering"
- [The Context Cascade](context-cascade.md) — the rules the Executor reads at startup
- [Architecture reference](architecture.md) — where this role split sits in the larger model
- Back to the [main playbook](../README.md)
