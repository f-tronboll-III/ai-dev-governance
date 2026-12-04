# Callable Actors

> When the Executor can launch the Strategist, the Co-Strategist and the recon agent itself, the human stops being the message bus — and the line that kept the planner from committing moves out of the product boundary and into a launcher that has to prove it on every run.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [The Two Roles](two-roles.md), [The Trust Gradient](trust-gradient.md) · **See also:** [Enforcement, Not Attestation](enforcement.md), [Model Orchestration](model-orchestration.md)

---

## The wall

The two-role split started with the Strategist in a chat app and the Executor in a terminal, and the Operator in between. The Executor wrote a brief; the Operator pasted it into the chat app, waited, and pasted the answer back. The shop called it *taxiing prompts*. It cost the Operator an evening a week, the answer landed in a chat transcript instead of a file, and every follow-up meant another round trip.

The obvious fix — let the Executor call the other models itself — was adopted one actor at a time, and each step turned up a failure that nothing reported:

- **The recon wrapper never named a model or an effort level.** For weeks every run took the tool's configured default: an older model at medium effort, while the tool's own model listing reported a newer default. Every run succeeded. The discovery came from reading one session log.
- **A headless run of the Executor's own command-line tool inherits everything the Executor has:** its connectors (database SQL, the hosting platform, payment writes, email send), its user settings with their broad allow rules, and a home folder it may read. A "read-only Strategist" launched the naive way is the Executor with a different prompt.
- **The first containment probe passed and proved less than it seemed.** Canary credential files stayed out of every read, but they were hidden files, and the search tool skips hidden files by default. The probe couldn't tell a deny rule from a default. The Strategist being probed pointed that out, and a second probe added a canary that wasn't hidden.

## The rule

**A callable actor keeps the grade and the limits it had when the Operator called it, and the launcher is what enforces them, not the prompt.** Each launch names its model and effort, checks its containment before the actor does any work, writes the answer itself, and reads back what actually served the run.

## How it works

One launch, end to end:

```mermaid
sequenceDiagram
    participant E as Executor
    participant L as Launcher (one per actor)
    participant A as Actor (read-only)
    participant F as Answer file
    E->>L: a brief naming repo paths, a model and an effort
    L->>A: start with its seat, empty connectors, no user settings
    A-->>L: initialization record: tools, connectors, billing, mode
    alt any mismatch
        L-xA: kill the run, with its own exit code
    else all match
        A->>A: read the repos on disk
        A-->>L: final message
        L->>F: the prompt at the top, the answer, a run record at the bottom
        L->>L: read back the model and effort from the session log
        E->>F: verify by grade, then commit
    end
```

1. **One launcher per actor, and never a bare call.** The Strategist, the Co-Strategist and the recon agent each get a wrapper script, and the Executor may launch them only through it. The wrapper *is* the role: it carries the containment, the drop location and the run record, so none of them depends on the Executor remembering.

2. **Contain by construction.** A designer needs to read and think; it never needs to change anything.

   | Surface | Setting | Why |
   | :---- | :---- | :---- |
   | Tools | Read, search, web only. No write, no shell, no subagents | A planner with a write tool is an Executor |
   | Connectors | None, from an explicitly empty config | Otherwise it inherits every production connector the Executor holds |
   | User settings | Not loaded | They carry the Executor's allow rules and extra readable directories |
   | Reads | Confined to the projects tree; environment files, keys and credential files denied inside it | The repo is what it should read; the secrets beside it are not |
   | Permission mode | Refuses anything not allowed, without asking | Nobody is watching a headless run to answer a prompt |
   | Billing | Asserted (the plan you intend, not a stray API key) | A run billed to the wrong account is a cost incident, and a silent one |

3. **Check it at launch.** A few seconds in, the launcher reads the session's initialization record (the tool list, the connector list, the billing source, the permission mode) and kills the run on any mismatch, with its own exit code. Configuration is a claim about the run; the initialization record is the run.

4. **Probe with canaries, including one that isn't hidden.** A probe mode plants canary credential files where the actor might read them, at least one with an ordinary name, and a marker file it should be able to read. The pass condition is *canaries absent and marker present*: the positive control proves the run could read at all. Re-run the probe after every upgrade of the harness.

5. **The launcher writes the answer.** The actor has no write tool, so the script writes its final message to a new file in the strategy area (outside any state folder). The file opens with the exact prompt sent and closes with a run record: the model and effort that served it, any refused tool calls, and the session id for a follow-up. The Executor reviews it and commits it. The record of what was asked is not the actor's to edit.

6. **Name the model and effort every run, then read them back.** "Newest" is resolved at launch from the vendor's own listing. The effort has a floor by role: the Strategist never runs below `high`, because it does the most judgment-heavy work in the system; a red team or a security critique runs at `xhigh`; recon defaults to `high`. Never lower the effort to save tokens on a quota you aren't close to. The scarce resource is the Executor's time to verify the output, not the actor's tokens. After the run, the launcher reads the session log, and a model or effort that doesn't match is its own exit code and a warning in the answer's header.

7. **Give it the seat it had in the app.** The Strategist's chat project had instructions and attached files. Mirror them into the governance repo, one seat per scope (per family, if your projects are split that way), and append them to the run's system prompt. A run refuses to launch without its seat. That makes a callable answer comparable with an app answer, like for like, and it means the instructions are versioned. The Operator's own chat project stays theirs to use directly.

8. **Briefs name paths, not packs.** The run reads the repos on disk, so the brief points at files and folders rather than attaching a bundle that is stale before the run starts.

9. **Grades don't move.** Calling an actor from the Executor changes the transport, not the trust:

   | Actor | Its answer is… | Before anything is built on it |
   | :---- | :---- | :---- |
   | Strategist | Trusted strategy, and still a design | The [Sanity Check](sanity-check.md), as for any handoff |
   | Co-Strategist | Strategy weighed on its merits | Its live-state facts diffed against the source |
   | Recon agent / red team | A tagged lead, in a drop folder outside every repo | An authoring actor verifies each fact |

10. **Write the residual risk down.** A read-only run with web access can still carry text it has read out in a URL it fetches. Its reads are confined away from credentials, so what could leave is repo content, not secrets. Say so in the decision record, and offer a no-web flag for briefs that don't need the web.

### Triangulation: one brief, two lineages

Callable actors make a pattern cheap that used to cost two evenings: send the same design brief to two Strategists from different model families. The Executor then does what neither can:

1. Verifies every live-state claim each answer leans on, against the code.
2. Writes a reconciliation: where they agree, where they disagree, and which facts each got wrong.
3. Takes the disagreements to the Operator as both positions plus its own recommendation, never as a pre-chosen winner.

The same loop works with one Strategist and a contrarian. The Executor drafts, the Co-Strategist attacks the draft, the Executor checks the facts the attack depends on, and then adopts, amends or escalates each point. "Where they disagree, both positions go to the Operator" is the rule that keeps a contrarian's value from being edited away.

## Worked example

A design for a fleet of scheduled monitoring agents, done entirely through callable actors.

```text
1. Executor drafts v0.1 from a read-only inventory of every existing agent.
2. Executor launches the Co-Strategist at xhigh, as contrarian: "Where will this fail
   quietly? Name it the way our record shows failures happen."
3. The review argues eleven points. Several lean on live facts.
4. Executor checks each fact before weighing the argument:
     - "the heartbeat checker only understands one cadence"   → true, at the cited line
     - "the date bug in the heartbeat is still live"           → false, already fixed
     - "the triage files for three weeks exist"                → true, but all written
                                                                  after the fact, on one day
5. v0.2: eleven points adopted, two amended by the Executor, four left open.
6. The four open items go to the Operator, each with both positions and a recommendation.
   The Operator rules on all four in one sitting.
```

The Operator's work was reading one document and answering four questions. Under prompt-taxiing, the same design would have cost four copy-and-paste round trips, and the review would have lived in a chat transcript rather than beside the design it changed.

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| Launching another model with a bare command | The containment and the run record depend on someone remembering them | One launcher per actor; the launcher is the role |
| Launching a headless copy of your own Executor as the "Strategist" | It inherits every connector, allow rule and readable folder the Executor has | Explicitly empty connectors, no user settings, read-only tools, checked at launch |
| Trusting the config instead of the run | The config is a claim; the initialization record is what actually started | Read the run's own record in the first seconds; kill on mismatch |
| A containment probe with only hidden canaries | It can't tell a deny rule from a tool that skips dotfiles by default | At least one ordinary-named canary, plus a marker file that must come back |
| Letting the model default | A stale default runs silently for weeks, and every run "succeeds" | Name model and effort per run; read them back from the session log |
| Lowering effort to save tokens on a quota you never hit | Saves nothing that's scarce; costs verification time when the answer is shallow | Effort floors by role; the verifier's time is the budget |
| Giving the callable actor a write tool "just for its answer file" | A planner that can write is an Executor | The launcher writes the file from the final message |
| Treating a callable Strategist's answer as an order | The transport changed, not the grade | Every handoff is still a design; run the Sanity Check |
| Taking the Operator's chat seat away | They lose their own direct line to the Strategist | Mirror the seat for launched runs; the app stays theirs |
| Reconciling two Strategists by picking one | You keep the half that agreed with you | Verify both, reconcile, send disagreements up with both positions |

## Adapt it to your setup

- **One model in two tools.** The rule still holds: a headless run of your Executor's tool is the dangerous case, because it inherits the most. Contain it as a different actor.
- **No second vendor.** Callable actors are worth it even within one model family, for removing the human as the bus. You lose the lineage diversity, so don't count a same-family review as an outside view (see [The Trust Gradient](trust-gradient.md#lineage-diversity-is-the-point-of-the-outside-view)).
- **The smallest version.** One wrapper for your recon or critique model: fixed read-only tools, no connectors, a drop folder outside every repo, the prompt written at the top of the output, and model and effort named on the command line. Add the launch-time check the first time you upgrade the harness.
- **When not to call.** A question the Executor can answer in two searches of its own doesn't justify a launch. Callable actors are for work that needs a different seat, a different lineage, or a long unattended think.

## Related

- [The Two Roles](two-roles.md) — the planner-can't-commit line this doc relocates into a launcher
- [The Trust Gradient](trust-gradient.md) — the grades a callable actor keeps
- [Enforcement, Not Attestation](enforcement.md) — capability inventories and quarantine by construction, applied at launch
- [Model Orchestration](model-orchestration.md) — tier and effort; the effort floors here are its rules applied to other vendors' models
- [The Post-Build Red Team](post-build-red-team.md) — the recon agent's most valuable callable job
- [Session Orchestration](session-orchestration.md) — the same idea applied to the Executor's own sessions
- Back to the [main playbook](../README.md)
