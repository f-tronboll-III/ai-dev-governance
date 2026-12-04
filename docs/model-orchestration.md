# Model Orchestration

> Your top-tier reasoning model is also the one doing the grepping. Down-model the *gathering* and keep the *judging* on the heavy tier, and the same agentic loop goes from waste-prone to disciplined — without losing an ounce of quality on the decisions that matter.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [The Two Roles](two-roles.md) · **See also:** [Cost Management](cost-management.md), [The Sanity Check](sanity-check.md), [Bounded Deviation](bounded-deviation.md)

---

## The wall

You point your best model at a task — "figure out how auth works in this repo and tell me whether the new SSO flow fits." It's the right model for the *whether*: that's judgment, and judgment is what you pay top-tier rates for. But before it can judge, it spends twenty tool calls finding files. It greps for `auth`. It lists the routes directory. It reads six middleware files to find the two that matter. It enumerates env vars. Every one of those calls runs on the heavy model, at heavy-model cost, and — worse than the cost — every file it reads to *locate* the answer is now sitting in the context window, crowding out the room it needs to actually reason about the SSO question when it finally gets there.

So you've paid the premium tier twice over: once in tokens to do mechanical work a far cheaper model does just as well, and once in quality, because the model arrives at the actual judgment with its context half-full of grep output. The synthesis — the part that needed the good model — happens on a tired, cluttered context. The expensive model did the cheap work *and* did the expensive work worse for having done it.

The fix isn't a smarter model or a bigger context window. It's a division of labor. The heavy model should never have been the one finding filenames.

**The five-second test, before any task:**

> *Am I about to run the top-tier model to find filenames, or am I about to run it to make a judgment? If it's filenames, that's the cheapest model's job — and I'm paying heavy rates for the privilege of cluttering the context window.*

## The rule

Six rules, one principle. The principle: **optimize for waste elimination, not spend minimization.** Cost isn't the enemy — the heavy tier is worth every token when the task is judgment. Unjustified token burn on mechanical work, and quality drift from a cluttered context, are the enemy.

0. **Tier and effort are two axes, chosen by two different tests.** *Risk* picks the tier (who thinks); *difficulty* picks the effort (how hard they think). Rules 1–5 govern the tier axis only — see [Two axes, not one](#two-axes-not-one) before applying any of them to reasoning depth.
1. **Heavy is the default; you justify routing DOWN, never staying Heavy.** The burden of proof runs one direction only. The absence of a reason to down-model *is* the instruction to stay on the heavy tier. This makes the safe choice the lazy choice and removes any need for a "keep this on the good model" flag.
2. **Down-model the gathering; keep the judging on Heavy.** Search, grep, read, enumerate, bulk-extract, reformat — that's the cheap tier's job. Decide, prioritize, weigh tradeoffs, synthesize — that stays on the heavy tier. (Sometimes the gathering belongs to a *different vendor* entirely — see [Non-trust tools](two-roles.md#non-trust-tools--instruments-not-actors).)
3. **The Sanity Pass is non-down-modelable, full stop.** There is no deadline, token budget, or time pressure that licenses running the [pre-edit Sanity Check](sanity-check.md), a delta judgment, or a [bounded-deviation](bounded-deviation.md) decision on a cheaper tier. It is judgment on production reality; it stays Heavy by construction of Rule 1.
4. **One gather contract, parameterized — not a template library.** There is exactly one set of instructions that turns a model into a gatherer. You vary the *task* (what to collect, under what headings), never the contract. Per-task-type variants are a drift surface; resist them.
5. **Fan out for breadth without cross-dependency; never for work that needs shared context between agents.** Parallel cheap-tier agents are for independent targets each can answer blind. The moment two agents need to see each other's findings, it's one agent's job — or a workflow with a barrier — not a fan-out.

## How it works

### Two axes, not one

Newer models expose a second dial alongside model choice: a **reasoning-effort** setting, typically something like `low → medium → high → xhigh → max`, that controls how much thinking the model does per turn. It is orthogonal to the tier ladder, and conflating the two is the newest way to burn tokens while feeling disciplined.

| Axis | The question it answers | Chosen by |
| :---- | :---- | :---- |
| **Tier** | *Who* does the thinking (Heavy / Mid / Light) | **Risk** |
| **Effort** | *How hard* they think | **Difficulty** |

The two tests are genuinely independent, and the combinations are all real:

- A one-line fix to a production database is **high risk, low difficulty** → Heavy tier, moderate effort.
- A gnarly but fully reversible local refactor is **low risk, high difficulty** → high effort is justified, and it can run down-tier.
- A grep sweep is low on both → Light tier, low effort.
- Cross-family architecture is high on both → Heavy tier, deep effort.

**Do not transplant "Heavy is the default" onto the effort axis.** Rule 1's burden-of-proof is about *who* thinks, and reading it as "always maximum effort" produces exactly the unjustified token burn this discipline exists to eliminate. The default effort for routine work is your session default; you escalate on *demonstrated* difficulty — a cross-repo migration design, contradictory production state, a problem that already defeated one pass — not pre-emptively on anything that sounds scary.

**One floor is binding: judgment never runs shallow.** The [pre-edit Sanity Check](sanity-check.md), a delta judgment, and a [bounded-deviation](bounded-deviation.md) decision have an effort floor as well as a tier floor. Staying on the heavy model while thinking shallowly is not staying Heavy — it defeats Rule 3 through the back door. Every stay-Heavy trigger in the list below carries the effort floor with it.

**Watch for settings that aren't rungs.** Harnesses sometimes list orchestration modes (a "spawn many subagents by default" toggle, say) inside the same menu as effort levels. Those are a different axis again — fan-out breadth, not reasoning depth — and they belong to the human to enable, not the agent to self-select. If a setting can multiply your agent count by ten, it is not a notch above "maximum effort."

### When to route DOWN (and how far)

Route a subagent or stage to the **Light** tier (the cheapest) when **all three** hold:

- The task is read-only, or its output is non-authoritative (the heavy model verifies before using it).
- Success is mechanical and pattern-matchable — *find X, list Y, extract Z* — with no architectural judgment.
- A wrong result is cheap to catch when the heavy model reviews the return.

Route to the **Mid** tier when the work needs real reasoning but not top-tier judgment: a bounded-diff code review, drafting copy or docs to a clear spec, moderate summarization, self-contained per-item transforms in a pipeline.

Keep it on **Heavy** — no delegation, or delegate only sub-parts — when **any** of these holds:

- The output mutates production, or gets acted on without a downstream verifier.
- It's a Sanity Check step (Rule 3 — never down-modeled).
- It's architecture, cross-project design, or a decision that changes a shared registry.
- It requires holding large cross-file context and reasoning over contradictions.
- It's ambiguity resolution that, if wrong, expands scope or risk.

**The rule of thumb that subsumes the rest:** down-model the *gathering*, keep the *judging* on Heavy. Search and read with the cheap tier; reason and decide with the good one.

### The gather contract, in full

There is one contract, reproduced here verbatim. Every down-modeled gather — a subagent, a workflow stage, or an [external non-trust tool](two-roles.md#non-trust-tools--instruments-not-actors) — is dispatched with this prepended, and only the task parameterized:

> You are in GATHERING MODE ONLY. You collect, extract, and report raw material. You MUST NOT reason about significance, recommend, prioritize, rank, judge tradeoffs, propose architecture, or draw conclusions. Report facts and direct quotes with locations. If asked for an opinion, return the relevant raw material instead and state you are in gather mode. Your output is unverified input to a verifier — never a decision.

Don't reword it to "improve" it. The wording is the function: every clause closes a specific way a cheap-tier gatherer leaks judgment into what should be raw material. When you dispatch a gatherer, prepend this and specify only *what to collect, under what headings* — never write a second variant for a second task type.

### Judgment-leakage watch-words — a smell, not a gate

A gatherer will sometimes editorialize despite the contract. Treat these words in a cheap-tier agent's output as a **smell** that judgment leaked in — when you see them, use the surrounding text as raw material only, and re-derive the judgment yourself on the heavy tier:

> *recommend · should · prioritize · best · optimal · I suggest · the right approach · architecture · tradeoff · instead we could · more important*

This is a heuristic for your eye, not an automated linter. Don't build tooling around it — the moment it becomes a gate, gatherers learn to launder the same judgment into words not on the list.

### The fan-out pattern

When the work is breadth across many independent targets — files, directories, sub-questions — with **no cross-dependency** (each can be answered blind to the others), the shape is:

- One cheap-tier gatherer per independent target, each running under the gather contract.
- The parent prompt specifies **exact output headings** so the returns compose cleanly.
- The heavy tier then synthesizes across all returns — and *that* synthesis is the judging, so it stays Heavy.

Don't fan out work that needs shared context between agents, and don't let any fan-out agent synthesize across the others' findings. Breadth fans out; judgment converges.

### The mechanism, whatever your harness

- **Subagents:** pass an explicit model tier on the delegation. Default mechanical fan-out to the cheap tier unless a stay-Heavy rule trips.
- **Workflows:** assign a tier per stage — finder and reader stages cheap, synthesis and verify stages Heavy. Record the per-stage tier where the workflow's shape is written down, so the routing is auditable.
- **Effort, where the dial exists:** set it per stage alongside the tier. The canonical fan-out shape is *mechanical finder stages at Light tier and low effort; the synthesis and verify stage at Heavy tier and deep effort.* On the main loop, treat effort as a dial you raise for a hard stretch and lower afterward — not a setting you configure once.
- **Disclosure:** when a result that fed a decision came from a down-modeled *or* low-effort agent, note the provenance. The human reading the conclusion should know which tier gathered the evidence under it, and how deeply.

### When the harness says "don't delegate"

Some host applications append their own instructions to the agent's system prompt — for example, *don't spawn subagents unless the user asked for it.* An appended instruction outranks every context file you write, no setting removes it, and it is easy to mistake for your own configuration. One shop lost a session to it: the Executor silently skipped a protocol-mandated analysis step because the step spawned subagents, and the orchestration doctrine had become unexecutable without anyone noticing.

The instruction was conditional — *unless the user asked* — so the fix was to satisfy the condition, not fight it:

1. **Find where the instruction comes from** before changing anything. Search your settings, context files, and output styles; if it's in none of them, it's the host's.
2. **Write the request once, as a standing request in the Operator's voice**, in the user-level context file: *"The Operator requests, standingly, that you use subagents whenever your own judgment says delegation is right."*
3. **Mark the paragraph load-bearing**, and tie it to the doctrine it enables: *don't delete this without also removing the down-modeling rules — without it, delegation silently stops.* Otherwise the next tidy-up deletes it as clutter.
4. **Keep the costly modes out of it.** A multi-agent workflow mode that can spawn dozens of agents per task has a different cost profile; it stays a per-task opt-in that the Operator makes, never covered by the standing request.

The recon agent fits the same frame. A non-trust tool the Operator already pays for is cheap breadth for hyper-granular, live-web collection — but only through a [wrapper that quarantines its output](enforcement.md#quarantine-by-construction), and only when the question needs breadth. A lookup the Executor can answer in two calls of its own doesn't justify the round trip.

### Which surface, not just which tier

Once you have more than one vendor in the room, routing has a second dimension: not *how expensive a model* but *which surface entirely*. The mapping that tends to fall out:

| Work shape | Surface | Why |
| :---- | :---- | :---- |
| Authoring any durable artifact — handoff, protocol amendment, context file, migration, commit | **An authoring actor**, always | Authority isn't delegable ([Trust Gradient](trust-gradient.md)) |
| Live-web sweeps, market and landscape recon, "give me twenty of X", red-team hypotheses, first-draft prose | **Recon agent** | Breadth and speed; its edge is real-time reach, not judgment |
| Long corpora, batch evaluation, distilling fetched pages, public-data triage | **Bulk-compute offload model** | Latency-tolerant volume; also your only non-lineage outside view |
| Anything touching personal data | **Authoring actors only** | The non-trust boundary is the data boundary, no exceptions |
| Anything acted on without a downstream verifier | **Heavy tier, in-trust** | The stay-Heavy rules below |

Two guardrails keep this from becoming a free-for-all. **Don't over-route:** if the verifying actor can answer cleanly in one or two of its own searches, a round trip through a recon agent costs more attention than it saves. Its keep is earned on breadth (twenty vendors, ten angles, a full-web sweep) and on speed of first-draft prose — not on questions the verifier already half-knows. And **cheap tokens never buy trust:** if a surface is effectively free, use it aggressively for gathering and change nothing about its grade.

### Model and effort for actors you launch

Once the Executor launches other vendors' models itself ([Callable Actors](callable-actors.md)), the two axes need two more rules:

- **Name both on every run, and never let either default.** One shop's recon wrapper passed neither. For weeks every run took the tool's configured default, an older model at medium effort, while the tool's own listing reported a newer default. Resolve "newest" from the vendor's listing at launch, then read the session log afterwards to confirm what actually served the run.
- **Give each role an effort floor.** A Strategist never runs below `high`: it does the most judgment-heavy work in the system. A red team, a security critique, or a hunt where a miss costs more than a wait runs at `xhigh`. Recon and drafting default to `high`. Go lower only for pure mechanical collection where speed matters.
- **Don't lower effort to save tokens on a quota you never reach.** When another vendor's allowance isn't the constraint, the scarce resource is the Executor's time to verify the answer, and a shallow answer costs more of that.

An **ecosystem-level ban** — "we don't use vendor X at all" — is a legitimate governance decision, but it belongs in a written decision record with a stated unban path, not in an agent's in-session judgment. Otherwise it re-litigates itself every time someone new joins the orchestration plan.

## Worked example

A feasibility scan across two unrelated projects: *"can each of these two codebases support a new third-party integration, and what would it cost in refactoring?"* Two projects, no overlap between them — a textbook fan-out.

```text
Heavy (orchestrator) dispatches two independent gatherers:

  Gatherer A  →  Project 1, gather contract, fixed headings:
                   [Integration points] [Auth model] [Blocking constraints] [Relevant env vars]
  Gatherer B  →  Project 2, gather contract, same fixed headings
                 (Light tier · read-only · blind to each other · no cross-talk)

         ↓ both return raw material under identical headings ↓

Heavy synthesizes: compares the two returns, weighs refactor cost,
                   makes the feasibility call. THIS is the judging — Heavy.
```

The shape is the whole lesson: two cheap gatherers + one heavy synthesizer + zero cross-talk between the gatherers. Each gatherer reads its own project and reports facts under fixed headings; neither is asked whether the integration is *a good idea* — that question never leaves the heavy tier. The scan costs a fraction of running the heavy model over both repos, and the synthesis lands on a clean context holding exactly the comparable material it needs.

The anti-pattern version: one heavy agent reads both repos end to end, arrives at the feasibility question with both codebases jammed into its context, and bills the premium tier for forty file-reads it never needed to do itself.

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| A cheap-tier agent *recommends* an approach | Recommendation is judgment; the cheap tier wasn't given the context to make it well, and its confidence reads the same as the heavy tier's | Gatherer returns raw material; heavy tier recommends |
| A cheap-tier agent *ranks* options | Ranking is prioritization — judgment wearing a list's clothing | Gather the options with their attributes; rank on Heavy |
| Down-modeling the synthesis step | The synthesis is the one step that needed the good model; down-modeling it is down-modeling the whole point | Synthesis is always Heavy, no exceptions |
| Using a gatherer's embedded opinion as a conclusion | The contract forbids opinions for a reason; a leaked one is unverified and wrong-shaped | Treat any opinion in gather output as a smell; re-derive on Heavy |
| Building a template library of gather prompts | Every variant is a drift surface; they fall out of sync and encode subtly different rules | One contract, parameterize the task only |
| Fanning out work with cross-dependency | Agents blind to each other produce incoherent partial answers that don't compose | One agent, or a workflow with a barrier |
| Down-modeling the Sanity Pass under deadline pressure | The pass is judgment on production reality; a cheap-tier miss here is a production incident | Sanity Pass is Heavy by construction — Rule 3 |
| Running maximum effort on everything because "Heavy is the default" | Conflates the two axes; produces the exact token burn the discipline exists to kill | Risk picks the tier, difficulty picks the effort |
| Staying on the heavy model at shallow effort for a Sanity Pass | Defeats Rule 3 through the back door — the tier was never the point, the thinking was | Stay-Heavy triggers carry the effort floor too |
| An agent self-enabling a fan-out mode that multiplies its own agent count | Orchestration breadth is a spend decision the human owns, not a depth setting | Human opts in; the agent never selects it for itself |
| A project file that *weakens* the floor instead of tightening it | A lower-scope file that permits a down-model the floor forbids quietly reopens the failure mode everywhere it applies | Lower scopes may only add *stricter* rules, never loosen |
| Fighting a host-appended "don't delegate" line with a context-file override | The appended instruction outranks your files | Satisfy its condition: a standing request in the Operator's voice |
| Pruning the standing-request paragraph as clutter | Delegation silently stops, and the doctrine becomes unexecutable | Mark it load-bearing, tied to the doctrine it enables |
| Letting a launched model take its tool's default model and effort | A stale default runs for weeks while every run "succeeds" | Name both per run; read them back from the session log |
| Lowering a red team's effort to save another vendor's tokens | The verifier's time is the scarce resource, and shallow findings spend more of it | Effort floors by role; `xhigh` for red teams |
| An orchestrator session doing its own gathering inline | Its context fills and it is compacted mid-run | A subagent gathers and returns a table; the orchestrator re-checks two rows ([Session Orchestration](session-orchestration.md)) |

## Adapt it to your setup

- **Solo, one repo:** the rule lives in your one `AGENT.md` as a sentence or two — *"mechanical fan-out (search, read, enumerate) goes to the cheap tier; judgment, synthesis, and the Sanity Pass stay on the heavy tier."* You don't need a tier ladder document; you need the habit of asking the five-second test before you spend the good model on grep.
- **A team:** put the orchestration rule in the enterprise-level (global) context file as a **floor**. Per-project files may add *stricter* constraints for their context — a project handling personal data forbids passing that data to any down-model gatherer at all — but no project file may *weaken* the floor to permit a down-model the floor forbids. Lower scopes tighten; they never loosen.
- **Enterprise scale:** the floor is global, the stricter rules are per-family, and the discipline extends past your own model family — gathering can be handed to an [external non-trust tool](two-roles.md#non-trust-tools--instruments-not-actors) under the same gather contract and the same "output is unverified input, never a deliverable" posture. Revisit the routing rules on a rhythm you already keep (a quarterly review you already run), rather than standing up a separate timer to remember to.

The smallest version that still works is one sentence in one file: *down-model the gathering, keep the judging on the heavy tier.* Everything above is that sentence, with the failure modes that justify each clause.

## Related

- [The Trust Gradient](trust-gradient.md) — the orthogonal question: which tier does the work vs. whose output is believed
- [Non-trust tools](two-roles.md#non-trust-tools--instruments-not-actors) — extending "down-model the gathering" outside your own model family; the gather contract and the unverified-input posture apply unchanged
- [Reading the Outside World](external-sources.md) — the fetch-then-distill ladder, which is this rule applied to a retrieved corpus
- [The Sanity Check](sanity-check.md) — the pre-edit pass that is non-down-modelable by rule
- [Bounded Deviation](bounded-deviation.md) — judgment about whether to deviate is never delegated to a cheaper tier
- [Cost Management](cost-management.md) — the right framing is waste elimination, not spend minimization; model orchestration is the lever
- [The Delta Log](delta-log.md) — a recurring delta about model choice on a class of task is the signal to revise these routing rules
- [Callable Actors](callable-actors.md) — the same two axes applied to other vendors' models the Executor launches
- [Session Orchestration](session-orchestration.md) — tiers across sessions: a thin Heavy orchestrator, workers, and subagents for its gathering
- Back to the [main playbook](../README.md)
