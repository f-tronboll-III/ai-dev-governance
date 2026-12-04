# Auditing the Rules

> Your governance is code that nobody tests. A prose rule can be contradicted by the permission layer, a guard can regress, a hook can print into a log no agent reads, a skill can pass all of its own checks and lose every neutral vote, and a pointer copied into five files drifts five ways. Audit the rules the way you audit the code they govern.

**Part of:** [AI Dev Governance](../README.md) · **Prerequisite reading:** [Enforcement, Not Attestation](enforcement.md), [Honest Checks](honest-checks.md) · **See also:** [The Context Cascade](context-cascade.md), [The Post-Build Red Team](post-build-red-team.md)

---

## The wall

One orchestrated run in the source shop began as a reading assignment: check a handful of outside articles on agent harnesses against the shop's own practice. It turned into an audit of the shop's own rules, and very little survived contact.

- **49 of the 64 global rules were prose only.** Two were fully covered by a hook, three partly, and two by a permission rule. Eight had CI screens, and **none of those blocked a deploy**: six ran in parallel with the deploy, and two ran on a schedule. The only true pre-deploy gate anywhere was the agent's own push, at the moment it called the tool.
- **The permission layer contradicted the prose.** A rule reserved domain purchases to the Operator, while a wildcard allow on the hosting platform's connector let the agent's domain-purchase tool run with no prompt. Database project deletion was in the same position. Both were fenced by a deny or ask rule the same day.
- **A quality-gate hook had never reached the agent.** It printed its checklist on the session's stop event, and on that event standard output on success goes only to the debug log. The first audit called it unregistered, which was also wrong: it was wired in five repos. It was unregistered from each, then deleted.
- **A guard blocked harmless commands and missed dangerous ones.** The database guard matched its pattern against the whole command string, so it blocked `echo hello <migrate command>` and the orchestrator's own board update, which quoted a migrate command in a ledger row. Meanwhile a production build that migrates the schema passed in a production-marked repo.
- **A design skill lost every neutral vote.** In a blind test, the skill's pages lost all 18 votes from neutral judges, against both plain model output and the shop's protocol alone. Meanwhile it passed 100% of its objective checks and won four of four by its own rules.
- **Copies drifted.** Five vendor skills each restated an account-routing block that disagreed with the routing table it was copied from. Four claimed to follow a webhook policy that their own sample code violated.

## The rule

**Audit each rule's mechanism; don't assume it.** A prose rule is a wish until something enforces it. A guard is code, with a regression suite and a red team. A hook is proven by its observed effect on the agent. A skill is tested blind against no skill. And every fact lives in one place, with everything else pointing at it.

## How it works

### 1. Classify every rule by its mechanism, and count

Make one table: rule, the mechanism that enforces it, where that mechanism runs, and what failure the rule exists to stop.

| Class | Meaning |
| :---- | :---- |
| Hook, full | A guard stops every form of the violation |
| Hook, partial | A guard stops some forms; the gaps are named |
| Permission | A deny or ask rule in the harness |
| CI, parallel | A screen that runs alongside the deploy, so it detects but never prevents |
| CI, scheduled | A detective sweep that runs later |
| Prose only | The agent's memory of the sentence |

The count is the finding. Then mechanize by risk, not by count: silent and irreversible failures first ([Enforcement, Not Attestation](enforcement.md)). A prose-only rule whose failure is a slightly worse summary can stay prose.

### 2. Diff the permission layer against the prose

- **List every wildcard allow** (`connector__*`, `shell(*)`), then expand it to the actual tools it covers today. A connector that gains a tool next month gains it under your wildcard too.
- **Put every tool that does what a prose rule reserves on a deny list** (purchases, transfers, deletes, deploys), and anything destructive but sometimes needed on an ask list.
- **Know your harness's evaluation order.** In the source shop's harness it is deny, then ask, then allow. An ask rule is invisible to an unattended session (nobody is there to answer), so decide per tool whether the cost of an unanswered ask is acceptable.
- **Find where a gate can actually happen.** If every CI screen runs in parallel with the deploy, the only pre-deploy gate you have is a hook on the agent's push.

### 3. Guards are code: test them, red-team them, never let them regress

- **Match per command segment, not against the whole string.** A whole-string match blocks a harmless `echo` that quotes the dangerous command, and it trains people to disable the guard.
- **Keep a fixture testbed** of commands that must pass and commands that must block, and run it on every change. The four guards rebuilt in that run carry between about 400 and 2,000 fixture cases each, and all pass.
- **Red-team the guard** like any other built work ([The Post-Build Red Team](post-build-red-team.md)). Then re-rate each finding against the guard's real threat model: accidental commands from trusted sessions, not a determined attacker.
- **Never ship a guard that is weaker than the one it replaces.** Any input the new version lets through and the old one blocked is fixed before install, whatever its rating. Three of the eighteen red-team findings on the rebuilt guards were exactly that, among them a migrate command behind a shell builtin prefix that the old guard caught and the new one didn't.

### 4. Prove a hook by its effect on the agent

A hook that exists, is registered and exits zero has shown none of those things matter. Check where its output goes for the event it's bound to, and whether the agent's next turn shows it saw that output. Before deleting or changing one, **find every registration** (user, project, repo-local); the audit that missed the hook's five registrations would have left five repos pointing at a deleted script.

### 5. Give every unattended reviewer a negative control

An unattended model reviewer (a weekly memory-staleness reviewer, say) runs under a sandbox: no user settings, no shell, no network, no connectors, and writes only to its own output folder. **Prove that sandbox with a canary before trusting it.** The shop's negative control caught three settings traps on its first runs:

- a write-permission rule in a form the harness silently ignored;
- relative rule paths, which resolved against the working directory rather than the file, leaving the credential vault readable;
- writes under the harness's own config directory, refused regardless of the rules.

It also reports one gap it can't close: on one harness version, the search tool ignored read-deny rules. **Lead with a tool allowlist and keep the deny list as the second layer**, because a release can add tools a deny list has never heard of.

### 6. Test skills blind, against no skill

A skill that encodes your taste or process passes its own checklist by construction. To learn whether it helps:

1. **Write the decision rule before the run**, for example "if the skill doesn't beat the protocol alone on these briefs, demote its rules".
2. **Use three arms:** plain model, your protocol alone, and the full skill. Same model, same sandbox, the same fictional briefs modelled on your real work.
3. **Use neutral judges who see only the brief and the output, with order swapped**, so each pair is judged twice. Add one judge from a different model family, so it isn't your model preferring its own taste.
4. **Grade objective expectations separately** (facts, links, contrast, supplied brand), so you can tell broken from disliked.
5. **Report the cost and the caveats.**

The shop's run: 3 arms, 4 briefs, 14 builds, 26 blind judgments, 72 agents, 9.4M tokens.

| Arm | Neutral votes won | Mean score /35 | Objective checks passed |
| :---- | :---- | :---- | :---- |
| Plain model | all 8 against the skill | 31.2 | 95% |
| Protocol alone | all 8 against the skill | 30.4 | 100% |
| Full skill | 0 of 18 | 25.0 | 100% |

A judge from a different family preferred the plain page 7 of 8 times. The cause, checked against the screenshots: the skill's bans removed one set of stock layouts and the builder fell back on another. **Its aesthetic rules were demoted to a "never blocks" list the same day.** The stated caveats were that most judges came from the same family, judging was on still screenshots only, and there was one build per cell.

### 7. Audit the always-loaded surface for drift

- **One live home per fact.** A skill that restates a routing table drifts from it. Replace the copy with a pointer.
- **A sample that contradicts its own policy statement teaches the sample.** Audit code samples against the rules they claim.
- **Drop booster tags** ("MANDATORY", "IMPORTANT"). When everything is shouting, nothing is.
- **Test trigger descriptions with real runs.** When skill descriptions were rewritten by intent, 19 headless runs checked them: each skill loaded in three of three runs where it should, and in none of two where it shouldn't.
- **Move file-shaped rules to where the files are.** If your harness can load a rule when a matching file is read, move rules about webhooks, migrations or auth out of the always-loaded file. The shop's always-loaded file was 572 lines against a documented target of under 200. Prove each moved rule loads with a canary: it should not load on an unrelated file, and should load on a matching one.

## Worked example

The guard rebuild, end to end:

```text
Audit       database guard: whole-string regex
            blocks:  echo hello <migrate>          (harmless)
            blocks:  orchestrator board update quoting <migrate> in a ledger row
            passes:  <build that migrates> in a production-marked repo
Rebuild     per-segment matching; unknown command head → inspect the next segment
Testbed     fixture cases: must-pass and must-block; 0 failures
Red team    18 findings at maximum effort, code only
Re-rate     threat model = accidental commands from trusted sessions
            3 findings are regressions vs the live guard → fixed before install, any rating
            1 High mostly refuted: deny rules already cover it
            the low-risk rest recorded in one defect-ledger row, with reasons
Install     only once the new guard blocks every input the live one blocks
```

## Anti-patterns

| Anti-pattern | Why it bites | Do instead |
| :---- | :---- | :---- |
| Counting rules instead of mechanisms | A long rulebook reads as safety | Classify each rule by what enforces it |
| A wildcard allow on a connector | It covers tools added after you wrote it | Expand it, then deny what the prose reserves |
| Believing CI "gates" a deploy | Most screens run in parallel with it | Find the one place a gate can actually happen |
| A guard matched against the whole command | False positives get the guard disabled; real shapes slip through | Per-segment matching with a fixture testbed |
| Shipping a rewritten guard because its gaps are "Low" | A regression is a step backward whatever its rating | Never weaker than the version it replaces |
| A hook "verified" because it exits 0 | Its output may go somewhere the agent never reads | Prove it by the agent's observed behaviour |
| A sandbox trusted from its config file | Rule forms can be silently ignored, paths resolved somewhere else | A canary negative control before trust |
| Validating a skill by its own checklist | It passes by construction | A blind test against no skill, with a decision rule written first |
| Restating a fact in every skill that needs it | Each copy drifts on its own schedule | One home; pointers everywhere else |
| An always-loaded file that keeps growing | Adherence falls as length rises | Move file-shaped rules to path-scoped loading; prove each one loads |

## Adapt it to your setup

- **One agent, a short rules file.** Do step 1 once: classify every rule. If most are prose, pick the two whose failures are silent or irreversible and give them a hook or a deny rule.
- **No hooks in your harness.** The permission layer is your only mechanism, so step 2 is the whole audit. Do it each time you add a connector.
- **One skill you rely on.** Run a small blind test: two arms, three briefs, swapped order. It costs an afternoon and tells you whether the skill is helping or just being obeyed.
- **Cadence.** Audit after any harness upgrade, any new connector, and whenever a rule fails silently. A yearly sweep finds what the triggers missed.

## Related

- [Enforcement, Not Attestation](enforcement.md) — what to mechanize and how; this doc checks that the mechanisms work
- [Honest Checks](honest-checks.md) — negative controls, and a check that can say "couldn't look"
- [The Post-Build Red Team](post-build-red-team.md) — guards get one too
- [The Context Cascade](context-cascade.md) — the router, and keeping the always-loaded file small
- [Durable Memory](durable-memory.md) — the memory-staleness lint and its sandboxed reviewer
- Back to the [main playbook](../README.md)
