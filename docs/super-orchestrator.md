# The Super-Orchestrator

> One layer above session orchestration: requests arriving from outside (a client's email) become work orders, work orders become runs, and some runs ship with nobody watching. Its design starts from the threat model, because an agent that reads untrusted text, holds credentials and can deploy is the textbook setup for prompt injection.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [Session Orchestration](session-orchestration.md), [Enforcement, Not Attestation](enforcement.md) · **See also:** [Operator Clearances](operator-clearances.md), [The Post-Build Red Team](post-build-red-team.md)

> **Status, stated plainly:** this is a design. It has been ruled on by the Operator and red-teamed, and nothing in it is built yet. It is here because its shape transfers, and so does what the red team did to it: **every gate the first draft wrote as an instruction to a model became code that refuses.**

---

## The wall

The goal was simple to say: *client email in, work shipped.* Most client requests are small (change this text, swap this photo, fix this link), and each one costs the Operator a context switch out of whatever they were doing.

Three walls stood in the way, and the first draft walked into two of them.

1. **The lethal combination.** The agent would read untrusted email, hold the fleet's credentials, and deploy to production. Private data, untrusted input and a way to act outward, in one agent, is the setup every prompt-injection writeup warns about.
2. **The orchestrator can waive its own gates.** Session orchestration gives the orchestrator standing delegation to approve and merge. So a gate written as an instruction to the orchestrator ("hold anything touching sign-in") is a gate it can decide doesn't apply.
3. **A small request is not a small change.** A client asked to make one existing field on an order page editable. The build needed a production migration, a new uniqueness rule in the database, and a change to a value the invoice reads. That's why "does this need the Operator?" can't be a model's judgment call: the request gives no hint of what the change will touch.

## The rule

**Split the three dangerous capabilities across processes, so that no process holds all three. Make every gate code that refuses. Let only what a program can do ship unattended. Earn autonomy per class of change and per type of message, through phases with exit tests.**

## How it works

The path a request takes under the ruled design, at Phase 2. In Phase 0 it stops at the work order and writes down what it would have done.

```mermaid
flowchart TB
    MAIL[/"Client email: untrusted"/]
    subgraph C1["Code, no model"]
        AUTH["Authenticate the original<br/>aligned DMARC or DKIM · exact mailbox on the board"]
        STRIP["Strip quoted replies and forwards"]
    end
    subgraph RL["Reader lane: sees mail · holds nothing · can't act"]
        READER["Reader<br/>no tools, no vault, no settings"]
    end
    WO[("Work order<br/>class · target · old and new as data")]
    PICK["Code picks the repo<br/>only if exactly one registered site"]
    subgraph BL["Builder lane: holds one repo · never sees mail"]
        BUILD["Orchestrator and workers<br/>worktree, the repo's own checks"]
        GATE{"Diff gate<br/>refuses the push"}
    end
    AUTO["Auto-ship<br/>a program-made diff"]
    PREV["Preview<br/>one-word approval"]
    HOLD["Held for the Operator<br/>fixed template, no client words"]
    CHECK["Production body check from outside<br/>revert the commit on failure"]
    subgraph CL["Courier lane: one message out"]
        COUR["Reply to the authenticated sender"]
    end
    MAIL --> AUTH --> STRIP --> READER --> WO --> PICK --> BUILD --> GATE
    AUTH -->|"fails or missing"| HOLD
    PICK -->|"ambiguous"| HOLD
    GATE -->|"allowlisted class"| AUTO --> CHECK
    GATE -->|"everything else"| PREV --> CHECK
    GATE -->|"denylist, or the<br/>Always-the-Operator list"| HOLD
    CHECK --> COUR
```

### Three lanes, one capability each

| Lane | Sees untrusted mail | Holds credentials or private data | Can act outward |
| :---- | :---- | :---- | :---- |
| **Reader** (one per message) | Yes | No: no vault, no repo writes, no shell, no connectors | No: its only output is a work order in a fixed schema |
| **Builder** (an orchestrator and its workers) | **No**: only the work order's fields | Yes: the client's one repo and its deploy | Yes, through the gates below |
| **Courier** | No: only structured fields and the builder's result | No | One message, to the thread's own authenticated sender |

- **The reader is a process with no tools at all**, and it doesn't load the Operator's settings.
- **Code, not a model, strips quoted replies and forward headers** before the reader starts. Anything it can't strip goes to the Operator unread by any model.
- **The work order has no field that can carry an instruction.** A request becomes a class, a target, and old and new content as quoted data. The builder places that content as text and never reads it as direction.
- **Code picks the repo**, and only when the message names exactly one of that sender's registered sites. Otherwise the request goes to the Operator. The reader never guesses.

### Authenticate the sender where the proof lives

The client board lists the people at each client who may ask for work. A message counts only when its authentication proves that sender. The first draft got this wrong in an instructive way:

- **A forwarded copy authenticates the forwarder.** When client mail reaches you through an inbound forwarder, the authentication results on the copy describe the forwarder, not the client. The display name is copied from the original, so it says whatever the original said.
- **So the check reads the original**, from the inbound provider's raw message. It takes only the provider's own authentication block (forged copies of that header sit below it and are ignored), requires an **aligned** DMARC or DKIM pass, then **exact mailbox equality** with one board row.
- **What doesn't count:** an SPF-only pass, a whole-domain trust list, and a display name.
- **A missing raw message or header is held, never guessed.** The reader never sees a From line. It gets a sender id the code has already accepted.
- **A shared mailbox authenticates the mailbox, not the person.** It may open jobs and never auto-ships.

### The board is co-approved, and the engine can't write it

The board lives in a database, because it holds client contact addresses (never in git). The agent proposes a row; the Operator activates it. **The orchestrator holds a read-only role on it**, so no email, however crafted, can add a sender or widen what a client's requests may do.

### Always the Operator, whatever the board says

- anything that hits a [post-build red team](post-build-red-team.md) trigger or a blast-radius trigger;
- sign-in, payments, a public form or route, a new email or text path, personal data;
- DNS, env vars or secrets, a migration, deleting content;
- legal and mandated text, prices, contracts, scope, billing;
- a complaint or an upset tone, a request unlike that client's history, a requester not on the board;
- anything that contradicts the repo's own rulings;
- **the first three jobs for every client.**

### What ships unattended is what a program can do

The first draft let a model build "content changes and small features" and auto-ship them unless a diff gate fired. The red team's answer was that a model's sense that a change is safe is never the test. Now:

- **An auto-ship diff is produced by a program, not a model**, and it may do exactly two things: replace a string inside an allowlisted content record, or set a colour token through a theme path that already enforces contrast.
- **A denylist holds the whole job** if any file matches: anything that declares a server action, every schema and migration file, middleware and request proxies at any depth, shared-component copies, framework config, the package manifest (scripts as well as dependencies), CI config, env files.
- **The denylist is re-derived by scanning each repo at build time**, never kept by hand.
- **The semantic rules become tests:** the auth check is still called; price, stock and publish fields are not newly assigned; the contrast function still runs.
- Everything else, including "make an existing field editable" and stylesheet colour changes, is a **one-word preview approval**.

### Gates the orchestrator can't waive

- **The diff gate is a check on the push to main that refuses the push.** It isn't an instruction to the orchestrator, which has standing delegation and so could waive one.
- **The commit author is asserted equal to the identity the host deploys for** before the push.
- **The wait for READY treats every other state, and any error, as failure.**

### Ship, check, and roll back by revert

1. Worktree and branch; the repo's own checks, from an allowlist of commands that open no database connection.
2. The diff gate, then a screenshot of the changed page on the preview.
3. A fast-forward merge, and a wait for production READY.
4. **Check production by response body, from outside:** the new text is on the page, and the key pages answer 200 and land where they should.
5. **If the check fails, revert the commit** and push the revert. Then confirm that commit reaches READY and re-check the page body. Promoting the previous deployment is only a stopgap while the revert builds.

**A change that a revert can't undo is a hold:** a database write through a CMS, a theme-table write, a migration, a seed. That is why auto-ship content is a data file deployed with the code, never a CMS action.

### Held jobs carry no prose

A held job reaches the Operator by two routes: an email from the system, and the next agent session opened in that repo. Both are **fixed templates**: client, job id, which gate held it, and a link to the admin page. Neither quotes a word the client wrote, because a held job's text is still untrusted input, and the next session would otherwise read it at start-up. The session-start hook refuses to start the session if it can't read its file.

### Silence is a page

- **Intake doesn't run in an editor window.** An editor-hosted session takes no turns while the display sleeps. Intake is an operating-system scheduled job that starts a fresh headless session each hour, lists new board-sender mail cheaply first, and runs a model only when there is mail. An empty hour costs almost nothing, and a fresh session never drifts or compacts.
- **The cursor is the last message id listed successfully**, so a wake after a sleep reads everything since.
- **The heartbeat is written only after a successful list**, with an outcome field. An authentication failure pages on that run, and two missed hours in the window page too.
- **The kill switch lives where the builder's credentials can't write**, and it is checked before each merge and each send. An unreadable switch means stop.
- **The message id is stored before any model runs**, unique in the queue, so a retry never builds twice. The reader has its own call caps, per sender and per day, and they fail closed when the counter store is down.

### Sending is earned, per message type

The shop's draft tool had twice turned a "draft" into a sent client email. So:

- **In the early phases no model calls a mail-write tool.** Code creates each draft, then asserts that the message's label set is exactly the draft label.
- **A hook blocks every send tool in every session except the courier's.**
- **A scorecard records each draft's fate** (sent unchanged, edited, discarded), by comparing what was sent with what was drafted, so the Operator does nothing extra.
- **A message type becomes eligible for auto-send, for one client, after 20 drafts in a row are sent unchanged.** One edit resets the count, and eligibility still needs the Operator's ruling.
- **Never auto-sent:** a price, a date, scope, a commitment, legal language.
- **When code does send, it sends a fixed template plus a link**, to the stored authenticated address.

### Phases with exit tests

| Phase | What runs | Exit test |
| :---- | :---- | :---- |
| **0 Shadow** (about two weeks) | Intake, sender checks, reader and builder split, heartbeat, kill switch, send-blocking hook. It classes each request and writes "here's what I would do", and **builds nothing** | 15+ real requests; classes match the Operator's at least 90% of the time, with **zero** cases where it would have auto-shipped something the Operator would have stopped |
| **1 Builds to preview** | Every job builds to a preview; the Operator approves each merge in one word; reply drafts and the scorecard start | 20 jobs shipped, no more than one reworked |
| **2 Auto-ship** | The program-producible classes merge on their own, per client, with the body check and revert | Four weeks with no rollback the Operator wouldn't have made |
| **3 Auto-send** | Message types that earned it | Standing |

**Red teams:** the design, before Phase 0 (done: ten findings, all held); the code as built, before Phase 2 switches on unattended merges; again before Phase 3.

**Caps:** two jobs at once across the whole fleet, and three unattended ships a day per repo. Past ten requests a day for one repo, requests wait for the Operator.

## Worked example

The editable-field request from the wall, under the ruled design:

```text
Intake    raw original fetched; aligned DKIM pass; mailbox equals one board row → sender id 41
Reader    class: "small feature: make an existing field editable"; target: order form
          (no repo guess needed: the sender has one registered site)
Gate      "make an existing field editable" is a one-word preview approval, never unattended
Builder   builds on a branch; the change touches a migration folder → denylist match
Diff gate HOLD: migration. Also flagged: a new uniqueness rule (stock semantics)
Operator  fixed-template email: client, job id, gate "migration", admin link
          next session in that repo prints: <repo> job 41 held: migration
```

The request was small and the change was not. The first draft would also have held it at the migration folder, but through a gate written as an instruction to an orchestrator that held standing delegation. Under the ruled design, the hold is a file path matched by a check that refuses the push, and the orchestrator has nothing to waive.

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| One agent that reads the inbox, holds credentials and deploys | Untrusted text steers an actor that can act outward | Reader, builder, courier: one capability each |
| Gates written as instructions to the orchestrator | Standing delegation lets it waive them | A check on the push that refuses |
| Checking sender authentication on a forwarded copy | The results describe your forwarder | Read the original's raw authentication block |
| Trusting the display name | It is whatever the original From said | Exact mailbox equality with an authenticated sender |
| Letting the model decide what's "small enough" to ship | A small request can need a migration | Only what a program can do ships unattended |
| A hand-kept denylist of sensitive files | It drifts as repos grow | Re-derive it by scanning at build time |
| Rollback by "promote the previous deploy" | It can't undo a database write | Revert the commit; anything a revert can't undo is a hold |
| Putting the client's words in the Operator's alert or the session-start banner | Untrusted text reaches a model that can act | Fixed template: client, job id, gate, link |
| An intake loop in an editor session | It pauses when the display sleeps | A scheduled job starting a fresh headless session |
| Flipping on auto-send globally | One bad template reaches every client | Earn it per client, per message type, by a run of unchanged drafts |

## Adapt it to your setup

- **The smallest useful version is Phase 0.** Classify your incoming requests for two weeks and write down what you *would* have done, then compare it with what you actually did. If agreement is under 90%, or there's even one case where auto-shipping would have shipped something you'd have stopped, you've learned that cheaply.
- **No email intake.** The same split applies to any untrusted queue: issue trackers, support forms, chat channels. Wherever someone outside can type, the reader gets no tools.
- **One client.** Skip the board database, but keep the read-only rule: the engine can't edit its own allowlist.
- **What you can adopt today without building anything:** a hook that blocks send tools everywhere except one path, and a push-time check that refuses a diff touching your sensitive paths.

## Related

- [Session Orchestration](session-orchestration.md) — each job runs as one orchestrated run
- [Enforcement, Not Attestation](enforcement.md) — the red team's verdict was this doc's principle applied to every gate
- [The Post-Build Red Team](post-build-red-team.md) — required before unattended merges switch on
- [Operator Clearances](operator-clearances.md) — earning autonomy per class and per message type is graduation, measured
- [Verify by Destination](verify-by-destination.md) — the production body check before "done"
- [Autonomous Loops](autonomous-loops.md) — heartbeats, kill switches, and owners for code that runs unwatched
- Back to the [main playbook](../README.md)
