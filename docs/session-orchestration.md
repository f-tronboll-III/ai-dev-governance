# Session Orchestration

> Several agent sessions working one roadmap at once are either one coordinated run or a crowd of strangers. One orchestrator session plans, sequences, relays and keeps the record; worker sessions build in isolated worktrees and talk only to it; and the Operator answers questions in one tab.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [The Two Roles](two-roles.md), [The Sanity Check](sanity-check.md) · **See also:** [Model Orchestration](model-orchestration.md), [The Super-Orchestrator](super-orchestrator.md)

---

## The wall

The Operator was already running many Executor sessions at once, one per repo or task. They were strangers:

- **Two sessions in one checkout share one git index.** One session's "add everything" swept another session's half-finished file into its own commit, and the second session's "nothing to commit" looked like its edit had failed.
- **"Independent" tasks weren't.** Two repos with different names shared one database. Two tasks each read "under the limit" for a capped resource, and each added one.
- **Every session asked its own questions in its own tab**, so the Operator went tab to tab, and nobody held the whole picture.

The off-the-shelf options didn't fit. An experimental in-harness "team" lived inside one session: it couldn't span repos or days, its members shared one checkout, and none of them could have its own permission mode. A popular open-source multi-agent orchestrator had the right shape (a coordinator, workers in worktrees, a durable work ledger, a merge queue), and three of its ideas were adopted. It also assumed every permission was pre-approved, had no guard against production, and was built for 10–30 agents against a host that builds one deploy at a time.

So the shop wrote its own protocol and revised it after every run: ten versions in eight runs over eight days.

## The rule

**One orchestrator owns the plan, the board, the questions and the shared ledgers, and it never touches client code.** Workers each take one task at a time in their own worktree, treat every assignment as a handoff (they run the Sanity Check on it), and report in a fixed shape. Authority travels only as the Operator's verbatim words, or as a standing delegation the Operator wrote once, with a reserved list that it never covers.

## How it works

### Roles

| Role | What it is | What it does | What it never does |
| :---- | :---- | :---- | :---- |
| **Operator** | The human | Approves the run plan, answers questions, answers permission prompts in worker tabs | Talk to workers directly during a run (prompts aside) |
| **Orchestrator** | One interactive session, Heavy tier, high effort | Plans, assigns, sequences, relays, keeps the board, writes every shared ledger | Read client code, run builds, edit client repos. It stays thin, and delegates its own gathering |
| **Lane worker** | A session the Operator opens | One assignment at a time, in its own worktree | Ask the Operator anything in its own tab |
| **Dispatched worker** | A background session the orchestrator starts | Same as a lane worker, with no tab | Wait without a wake pending (see Waking and silence) |
| **Background subagent** | A subagent the orchestrator launches | Gathering, or a bounded change that ends at a preview | Production writes, migrations, DNS, env vars, ledger writes |

How messages move during a run:

```mermaid
flowchart TB
    OP(["<b>Operator</b><br/>one tab"])
    subgraph OS["Orchestrator session: never touches client code"]
        direction LR
        SUB["Subagents<br/>gathering"]
        ORCH["Orchestrator<br/>plans · sequences · relays"]
        BOARD[("Board<br/>lanes · tasks · questions · rulings")]
        SUB <--> ORCH <--> BOARD
    end
    subgraph WK["Workers: one task each, in their own worktrees"]
        direction LR
        W1["Lane worker<br/>repo A"]
        W2["Dispatched worker<br/>repo B"]
    end
    LEDGER[("Shared ledgers<br/>one writer")]
    PROD[("Production")]
    OP <-->|"questions, decision first · answers relayed verbatim"| OS
    OS <-->|"assignments out · accept, delta, question, DONE back"| WK
    OS -->|"rows the workers send"| LEDGER
    WK -->|"merge carries the approval, verbatim"| PROD
    OS -.->|"independent check"| PROD
    OP -.->|"permission prompts only"| WK
```

### The board is the run's memory

One markdown file per run, outside git: the orchestrator rewrites it dozens of times, and committing each change into a shared governance repo invites the commit sweep. It holds the lanes (worker, state, current task, last message), the tasks, the open questions, the rulings, the ledger queue, the Operator actions and a log. **A fresh orchestrator must be able to resume from the board alone**, so every state change is written to the board before the orchestrator replies to anyone. A task row carries:

```text
| ID | Repo | Goal | Source (path §) | Touches | After | Gate | Status | Branch / SHA | Result |
```

**Touches** lists every repo and shared resource the task writes, or reads to decide something. **Gate** is `preview` (the Operator sees it first), `direct`, or either plus an Operator-only step.

### What may run at once

Two tasks run concurrently only when their Touches are disjoint.

- **One lane per repo**, even in separate worktrees: two branches collide at merge and double the builds.
- **A shared database is a shared lane** for anything that writes. Decide it from the environment markers beside each credential ([Environment Targeting](environment-targeting.md)), never from repo names.
- **Every shared resource is a touch:** a scheduler, a DNS zone, a mail or payment account, a shared secret pair, and a shared component whose release lands in every adopter.
- **When in doubt, sequence.** A wrong "independent" costs a production incident; a wrong "sequential" costs an hour.

### Assignment, and the worker's right to say no

The assignment has a fixed shape: repo, goal, source, Touches, After, Gate, milestones, and **acceptance written as checks that could come back red**. Each criterion names the command, probe or screenshot that fails before the work and passes after. "Looks right" can't fail, so it isn't a criterion. Neither is "nothing else on the page changes", which was one run's acceptance line.

- **A task that corrects a false claim covers every place the claim appears.** In one run the source named one line; the worker searched the surface and found the same false claim on four more public lines.
- **For visual work, the orchestrator looks at sample screenshots at each milestone, at the device sizes the client actually uses**, before the preview push, when a fix costs no build.

The worker reads its repo's context cascade, then **treats the assignment as a handoff**: it runs the Sanity Check and replies with either an accept and a one-line plan or a Sanity Delta. A worker's check has corrected the orchestrator in five of the first seven runs. In the first, the worker caught that a crawler disallow in the orchestrator's assignment would have stopped search engines from ever reading the new no-index header the task was adding.

### Questions go through one tab, and premises get checked first

- **A worker never asks the Operator in its own tab.** It sends the question, the options and its recommendation to the orchestrator, then keeps working on whatever isn't blocked.
- **The orchestrator checks the premise before it asks.** It reads production itself, read-only, through every consumer of the thing in question. A worker's statement is true of the task it ran, which can be narrower than the question. In one run a worker called two exported reports unused, which was true of the import it had run. The orchestrator asked the Operator to clear them, and found at execution that they were the two inputs of a standing money import. Nothing was lost, because the action marked them imported instead of deleting them. But the question had gone out on a false premise.
- **The answer is relayed verbatim**, tagged as the Operator's. Only a verbatim quote carries the Operator's authority, and only for that question.

### Standing delegation, with a reserved list

After four runs the Operator made a standing ruling: *"unless operator input is absolutely required, make the best decisions as they arise."* It is now the default for every run, and it can be withdrawn or narrowed in any run plan. Under it, the orchestrator rules on Sanity Deltas, design questions and preview approvals itself, and:

- quotes the delegation verbatim in the board header;
- logs every ruling with its premise and the evidence for that premise;
- never rules on the reserved list, whatever the delegation says: unbounded production writes, anything already sent or paid, registrar or billing, trading away a security control, or a deviation from a governance rule;
- **needs positive evidence for every consumer** before any ruling that reaches a shared resource or the whole fleet.

That last rule was bought in the first broad run. The orchestrator made about eleven rulings; one was a fleet-wide push resting on a gatherer's inventory that called three repos "unaffected" without reading their install step. Ten repos' secret scans went red, and the push was reverted within five minutes. **A negative in a gathering report names the command that showed it, or it isn't evidence.**

### Done means production, and the orchestrator checks independently

```text
[W DONE T3] <repo>: <one line>
Branch: <branch> @ <sha>, preview <url> READY      (or: main @ <sha>, production READY)
Verified: <what, and where it landed>
Prod migrations: <names, or none>
Dispositions: <fix / record / ceiling per defect, or none observed>
Operator actions: <list, or none>
Found outside the task: <repo, file:line on origin/main, why it matters — or none>
```

- **A task is done only at production READY for the merged commit.**
- **Report what you find outside your task; never fix it unassigned.** The orchestrator checks the premise itself, then assigns a task or files a ledger row. In one run, three of fourteen tasks came this way, one of them a silent loss of contact-form messages that had been live before the run began.
- **The orchestrator answers every DONE on the turn it reads it.** Marking the task done on the board never reaches the worker, whose no-reply clock keeps running.
- **Its acceptance names at least one check the orchestrator ran itself that repeats nothing the worker ran:** a different probe, the deployment state over the host's API, a screenshot at another device size, a query. The worker's evidence is true of what the worker ran; an independent check is what makes acceptance mean something.
- **The merge instruction is copied from a template, never composed**, and it carries the Operator's verbatim approval line. A worker that receives a merge without that line holds it and asks. In one run an orchestrator composed a merge from memory without the line, and the worker correctly held it.
- **Retire a worker when the next task is in a different family or it has just carried a heavy task.** A context full of one repo's facts is how the wrong database URL ends up used in the next repo.

### Git inside a run

- **Every task gets its own worktree and branch.** A branch alone doesn't stop the commit sweep: two sessions in one checkout share an index.
- **Link the repo's environment file into the worktree before running anything.** Environment guards find the nearest file walking up from the working directory; a worktree outside the repo would otherwise resolve to the wrong one.
- **Create the branch without tracking main**, so a bare push can't land on main.
- **A push is a build request.** Commit often; push when there is something to look at.
- **Merge one repo at a time:** rebase, then a fast-forward push. Never force.
- **Every multi-step commit-and-push stops at the first failure** (`set -euo pipefail`, or `&&` between steps). In one run a failed assertion still committed and pushed. In another, a deploy wait swallowed a syntax error and polled for 40 minutes while the build sat in an error state.
- **A timed proof runs on a pinned deployment URL**, not the production alias. Every production deploy restarts the cache clock, so an hour-long proof on the alias was voided by two merges inside the hour.
- **A preview is not a sandbox** where previews share the production database: a form submitted there writes real rows and sends real mail.

### Shared ledgers have one writer

During a run, workers don't commit to the governance repo or the shared limits files. They send the exact row to the orchestrator, which applies it with a path-scoped commit.

- **Limited resources are reserved through the orchestrator.** Two workers can each read "under the limit", so a worker asks to reserve one more and adds nothing until it has the answer.
- **Fleet screens run against a throwaway worktree of the remote's main, never a shared checkout.** In one run a stale local checkout reported two unguarded forms after the fix had already brought the count to one.

### Waking and silence

| Rule | What it cost to learn |
| :---- | :---- |
| An idle notice for a message already handled gets no tool call: one line, end the turn | 17 of 23 idle notices in one run were no-ops; they cost 39 API calls and about 11M cached tokens |
| A worker waiting on a build sets its own wake, a background loop on the deployment state | An idle notice tells the orchestrator the worker stopped; nothing tells the worker the build finished |
| A background worker keeps **exactly one** wake pending when it ends a turn | The host stops an unattended background session after about an hour. One lane stacked 25-minute wakes on top of a shell timer for 15 hours: 17 empty turns, about a quarter of its token spend |
| Busy with no message for 45 minutes: tell the Operator which tab to look at | It is usually a permission prompt that only the Operator can answer |
| A usage limit looks like a stall | Check before calling a lane stalled; the worktree and the board hold the work |
| A worker whose report goes unanswered for 45 minutes says so, and raises a desktop notification | Two DONE reports once sat unanswered for 5.5 and 7.6 hours, and the worker's 17 wakes noticed neither |
| The same failure twice: stop, and send both attempts to the orchestrator | A third identical try is missing a fact, not an attempt. Adopted from an outside review; no incident has paid for it yet |
| Heartbeat every 30–45 minutes | Seven heartbeats at about 26 minutes found nothing to act on |
| Every timestamp comes from the clock, via a logging script | An orchestrator that typed its own times corrected them 17 times in one run |
| **Host the orchestrator where it can't be paused** | An editor-hosted orchestrator ran nothing for nearly eight hours while the display slept, though the machine stayed awake. The background lane kept sending; three messages queued unread |

### Closing and recovery

- **Close:** every task is done or parked with a reason; every worktree and run branch is removed; the orchestrator applies the remaining ledger rows and runs [Governance Sync](governance-sync.md) once for the whole run; the board moves to an archive.
- **Release before stop.** The orchestrator sends the release, waits until the worker shows idle, and only then stops a background worker. A worker stopped first never hears that its last report was applied.
- **Recovery:** a new orchestrator resumes from the board and announces its new address to every worker. A stopped background worker is resumed by its session id, and the message becomes its next prompt.

### Messaging rules that are really security rules

- **Messages never carry permission.** A tool approval prompt in a worker's session is answered there. Never ask a peer to do what your own session was denied; that is permission laundering.
- **If the harness holds messages between sessions that skip prompts and sessions that ask, leave the hold in place.** It is the guard between them. Don't configure around it.
- **Session names aren't unique.** In the first pilot, two live sessions shared a name. Reply to the sender's address, and record it on the board.
- **A session's plain-text output is invisible to every other session.** Anything another session must know goes in a message.

## Worked example

The second run had one task and one background worker: correct a public page's claim about which model a client product runs. The shape of the exchange, abbreviated:

```text
[ORCH ASSIGN T1] <site>: correct the model named on the services page
  Acceptance: <the corrected claim checked in the page's HTML>
  Notes: the ledger row cites one line
  Gate: preview
[W SANITY-DELTA T1] The same false claim is on four more public lines, outside the one the
  ledger cited. Recommend widening the scope to all five.
[ORCH → Operator] Delta: widen to five lines? Recommendation: yes.     Operator: "yes"
[W QUESTION T1] <a wording choice: the options and the worker's recommendation>
[ORCH → Operator] <the question, decision first>                       Operator: <one word>
[W DONE T1] preview READY, share link, built HTML grep: 0 matches
[ORCH → Operator] Preview link.                                        Operator: "approve"
[ORCH MERGE T1] <sha> → main, fast-forward. Operator approval, verbatim: "approve"
[W DONE T1] main @ <sha>, production READY; production HTML grep: 0 matches
[ORCH ANSWER T1] accepted: deployment state READY over the host API; probe from outside: 0 matches
```

The Operator's whole contribution was two answers and one approval, and they never opened a tab. The worker's Sanity Check found the assignment too narrow, for the second run in a row.

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| Two sessions in one checkout on "different branches" | They share one index; one commit sweeps the other's files | A worktree per task |
| Deciding concurrency from repo names | Different names can share one database | Decide from the environment markers; a shared database is a shared lane |
| The orchestrator reading client code "to help" | Its context fills, and it gets compacted mid-triage (one did: 221 inline shell calls at a mean context of 271k tokens) | It stays thin; a subagent gathers and returns a table |
| Asking the Operator on a worker's premise | The worker's claim was true of a narrower task | Check the premise through every consumer first |
| Acting on an inventory's "unaffected" | The negative had no command behind it | Every negative names the command that showed it |
| Composing a merge instruction from memory | It drops the line that carries authority | Copy the template every time |
| Workers writing shared ledgers | Concurrent edits collide, and limit checks race | One writer; reservations through the orchestrator |
| Stacking wake-ups "to be safe" | Empty turns, cached-token burn | Exactly one pending wake |
| An unattended run hosted where display sleep pauses it | It goes dark overnight while its workers keep sending | Host it where it can't be paused, or keep the display awake |
| Running a fleet screen against a shared checkout | Stale results from a checkout behind the remote | A throwaway worktree of the remote's main |
| Answering a DONE only on the board | The worker never hears it | Reply on the turn you read it |

## Adapt it to your setup

- **Two sessions, no orchestrator.** Take the worktree-per-session rule and the one-writer rule for shared files. They prevent the commit sweep and the limit race on their own.
- **The smallest orchestrated version.** One orchestrator, one worker, one board file, and the fixed DONE shape. Add standing delegation only after a run or two shows which questions the Operator answers the same way every time.
- **Your harness has no cross-session messaging.** The board can be the channel: workers append to their own section, and the orchestrator polls on a heartbeat. You lose the instant wake, and everything else survives.
- **Version the protocol per run.** Every rule above came from a specific run. Keep a revision log in the protocol itself, so the next reader knows which rule was bought by what.

## Related

- [The Super-Orchestrator](super-orchestrator.md) — the layer above: requests arriving from outside become runs
- [Callable Actors](callable-actors.md) — the same move for the Strategist and recon agent: the Executor launches them
- [The Sanity Check](sanity-check.md) — what every worker runs on every assignment
- [Operator Clearances](operator-clearances.md) — standing delegation is a clearance with a reserved list
- [Model Orchestration](model-orchestration.md) — subagents and tiers inside each session
- [Verify by Destination](verify-by-destination.md) — "done" means production READY, checked from outside
- [Honest Checks](honest-checks.md) — acceptance criteria that can come back red
- [The Post-Build Red Team](post-build-red-team.md) — red-team passes as tasks inside a run
- Back to the [main playbook](../README.md)
