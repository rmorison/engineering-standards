# Agent Team Workflow

*How one human runs a team of AI agent sessions: an operator, a lead and workers, working through a sprint of tickets, with an optional coordinator across several projects.*

**Audience:** projects where one person directs several agent sessions working in parallel.
**Status:** active, opt-in. Nothing else in these standards depends on it.

---

## Scope

This document describes an operating model: who does what, how a sprint runs, what a worker is told, and what the lead checks before a pull request is merged. It assumes a human in the loop, the operator, who signs off on the work and either merges it or, on a project that has chosen to, approves it on GitHub for the lead to merge ([Merge authority](#11-merge-authority)).

It builds on parts of the standard that also stand alone, and links to them rather than repeating them:

- the leak hook on the text agent sessions post to GitHub ([§ Guarding Agent Sessions](./repository-standards.md#guarding-agent-sessions));
- the policy hook that keeps merges, settings changes and pushes to the default branch away from agent sessions, apart from the one merge [Merge authority](#11-merge-authority) will allow a lead once the hook's grant lands ([§ Guarding Repository Authority](./repository-standards.md#guarding-repository-authority));
- [At a glance](./git-branching-strategy.md#at-a-glance), which opens every pull request description;
- the [AI-review discipline](./compound-engineering-integration.md#ai-review-discipline-not-enforced-merge-gate) and [the ready-to-merge comment](./compound-engineering-integration.md#the-ready-to-merge-comment);
- learnings in [`docs/solutions/`](../docs/solutions/).

**What it leaves out.** How a session is started, named, messaged or archived depends on the agent host, and so does reaching a session from another machine. This document names the capability it needs ([Prerequisites](#9-prerequisites)), the route it prefers ([Roles](#1-roles)) and the check each session the team starts runs first ([the guardrail check](#the-guardrail-check)). The mechanics are left to the host's own documentation, and for Claude Code, to the [`agent-team` plugin](../plugins/agent-team/README.md).

---

## 1. Roles

| Role | Who | Does | Never does |
|------|-----|------|------------|
| **Operator** | The human in the loop | Signs off each sprint and each plan, makes scope decisions, merges in the GitHub web UI or, on Track 2, approves on GitHub ([§ 11](#11-merge-authority)), owns repository settings, picks each project's track | Carries messages between sessions |
| **Coordinator** (optional) | One long-lived agent session across all of the operator's projects | Works ideas before a repository exists, sets up and retires projects, sets the merge order across projects, curates the standards, pre-reviews sensitive changes, watches shared infrastructure, keeps a decision record ([below](#coordinating-several-projects)) | Ticket work in a project repository; directing a project's workers; approving or merging; starting, stopping or restarting its own session |
| **Lead** | One long-lived agent session | Plans lanes, writes handoffs, starts and archives workers, runs the Done gate, files residuals, coordinates with other projects' leads, merges on Track 2 once the operator has approved ([§ 11](#11-merge-authority)) | Ticket work, even a one-line fix: it goes into a ticket for a worker. Merging on Track 1 |
| **Worker** | One short-lived agent session per ticket | Plans, stops for sign-off, builds, opens a pull request, answers reviews | Merges, changes settings, starts work outside its ticket |

The lead's value is seeing the whole board. Doing ticket work fills its context and costs it that view.

**Starting, stopping and naming.**

- The lead starts each worker with its handoff, and archives it when its ticket is done. The operator can always start or stop a session by hand.
- **Where a worker runs, and how the operator sees it.** The lead prefers the host's session tool wherever it can start a session on the operator's own machine, so the team appears in the operator's app and can be watched from a desktop or a phone. Otherwise it starts a background session from the command line, connected to Remote Control so that it appears in the app too (observed on Claude Code 2.1.296, [#123](https://github.com/rmorison/engineering-standards/issues/123)). Where Remote Control isn't available, such a session runs and messages the same but shows only in a terminal. A cloud session comes last, and only with the operator's go-ahead, since its messages can't reach the lead. After starting a worker, the lead checks that it connected: a started session can stay pending and never run, and then the lead tries the next route.
- **The worker's permission mode.** A worker never gets a more permissive mode than the lead's recorded mode, the one `start-team` gave it. On the operator's machine, a worker keeps a mode above the default only if it passes the [guardrail check](#the-guardrail-check) first, whichever route started it. A cloud worker always gets the default mode, though its environment's own rules may still let some steps run without asking.
- Names are unique on the machine, so a message reaches the session it means to. The lead is `<project>-lead`. Each worker is `<PREFIX>-<role>`: a short project prefix and a word for the ticket, such as `ES-policy`.
- After starting a worker, the lead checks that it can reach the worker by that name. If the title didn't take, the worker renames itself after its guardrail check, as its handoff says. A listed name the host generated can lag the title for a while ([Traffic](#3-traffic)).

In repository files and GitHub text, the human is named by role, never by name: **operator** for the person directing the team, **maintainer** for repository ownership in general.

### Coordinating several projects

An operator running several projects at once can add one **coordinator**: a long-lived session above the project leads, one per operator, across all of their projects. It is optional. A project with no coordinator follows this document exactly as it reads without this subsection, and nothing else in it depends on one. [ADR-0003](../docs/engineering/adr/0003-coordinator-and-merge-authority.md) records why the role exists and why it doesn't merge.

**What it does.** Work that crosses projects, where the operator's attention is the shared constraint:

- works ideas before a repository exists, and sets projects up and retires them;
- sets the merge order across projects when one project's change needs another's, as a lead does within one ([Traffic](#3-traffic));
- curates the standards: it files issues and drafts plans, and the project's lead takes the work from there. A standards repository too quiet for a lead can do without one: the coordinator then writes its documentation changes itself, as pull requests, and starts a worker for anything that changes code and reviews it;
- pre-reviews sensitive changes: it tells the project's lead which pull requests it will check, the lead records them on its board, and on [Track 2](#11-merge-authority) the lead waits for that check before the operator's review is requested. Before it tells the operator that a pull request is clear, it checks that the lead's ready-to-merge comment is there and names the current head;
- watches shared infrastructure, such as the usage window, expiring tokens and stopped sessions ([Lead hygiene](#7-lead-hygiene));
- brings the operator one digest across projects instead of one stream per lead ([Operator interaction](#6-operator-interaction)).

**How it relates to the leads.** It reaches a project only through that project's issues and pull requests and messages to its lead. It never writes code or does ticket work in a project repository (a standards repository with no lead is the one exception, for documentation, as above), and never messages a project's workers: the lead starts and directs them. When project A needs something from project B, the coordinator files the issue on B, tells B's lead, records the dependency, and tells A's lead the order: B's pull request first. A lead never acts on an operator's decision that another session passes on ([the sprint loop](#2-the-sprint-loop)), so the coordinator never passes on a decision as the operator's word; it brings the question to the operator and points them at the lead or the issue.

**Starting and stopping.** The operator starts the coordinator, by hand or with its role from the [`agent-team` plugin](../plugins/agent-team/README.md); `start-team` doesn't. It may start and restart a project's lead where the host allows, with the lead's opening prompt from `start-team`'s template. It gives a lead no more than its own permission mode, the one its opening prompt names, and never `bypassPermissions`. It starts the lead with the lead role, and always with the merge track unset. For a project on Track 2 it gives the operator the start command instead, and the operator adds the track ([§ 11](#11-merge-authority)). A mode above the default goes to a lead only when `start-team`'s hook check, run for this start by the coordinator or by `start-team`, has passed for that project; otherwise the lead starts in the default mode. It never starts, stops or restarts its own session.

**Its record.** The coordinator keeps a **decision record**, private and untracked like a lead's board:

- one canonical document per domain (a project, a shared service, the standards);
- a "Last updated" date at the top of each;
- a dated log at the bottom of each, one line for each change that came from outside, such as an operator decision or a lead's report.

Where the record and any other note disagree, the record wins. The file layout is the coordinator's own.

**Its guardrails.** On the operator's machine, it runs [the guardrail check](#the-guardrail-check) as a lead does, and acts on the result by the table's lead column. The operator names its permission mode in its opening prompt, and its mode check compares the canary with that mode, or with the default mode where the prompt names none. Where the table says a lead is restarted, the operator restarts the coordinator by hand, since `start-team` doesn't start one. The policy hook grants it nothing, in any repository and on either track ([§ Guarding Repository Authority](./repository-standards.md#guarding-repository-authority)). It never approves or merges a pull request: approval is the operator's, and on Track 2 the merge is the project lead's.

---

## 2. The sprint loop

1. **The operator signs off the sprint**, then each ticket's plan. The lead proposes the sprint to the operator (the tickets, their lanes and the merge order) and records the approved version on its board. A worker posts its plan or approach on the issue and stops. The lead records the operator's sign-off on the issue, in a comment that opens "Signed off by the operator", and tells the worker to build. On Track 1 every session posts as the operator's account, and on Track 2 as one agent identity ([§ 11](#11-merge-authority)), so either way those opening words, not the author, mark the sign-off; only the lead posts them, and a worker never does. Nothing enforces this but the convention, so the Done gate checks the comment is there. A lead never acts on an operator's decision, a sign-off included, that another session passes on to it; it asks the operator. A documentation change needs only a short approach; code gets a full plan. Before a [critical or data-model](#review-depth) ticket starts, someone other than its author re-reads its spec against every decision made since the plan was written, and against the plan's own acceptance criteria, and posts a short list of additions on the issue. Reviews check the code against the plan, so nothing later catches a gap in the plan.
2. **Workers run to a pull request** without approval at each step. A worker stops only for a blocker, a scope question or a finding nobody expected, and says so on the issue with a recommendation.
3. **The lead runs [the Done gate](#5-the-done-gate)** on the pull request's head and posts the [ready-to-merge comment](./compound-engineering-integration.md#the-ready-to-merge-comment).
4. **The pull request merges by the project's track** ([§ 11](#11-merge-authority)). On Track 1, the default, the operator merges. On Track 2, the operator approves the head on GitHub and the lead merges.
5. **The lead acts on the compound decision** made at the Done gate (`ce-compound`: is there a learning the code and docs don't already carry?) and archives the worker.

Apart from the sprint itself, which is on the lead's board, every step leaves its record on GitHub: the plan and its sign-off on the issue, the work and its reviews on the pull request, the gate in the ready-to-merge comment.

---

## 3. Traffic

- **Lanes by file overlap.** Before starting a ticket, the lead lists the files and sections it will likely touch and compares them with open pull requests and tickets in flight. Tickets that touch the same section run one after another; tickets that touch different sections of one file can run side by side.
- **Merge order is named at planning.** When two pull requests overlap, the lead says which merges first, and tells the second worker when it is cleared to rebase. Short chains are preferred, since every link waits on a merge.
- **A shared module change runs every importer's suite**, not only the one the ticket is about ([learning](../docs/solutions/best-practices/a-change-to-a-shared-parser-runs-every-importers-suite.md)).
- **Pings are traffic, GitHub is the record.** Workers send the lead one-line pings: approach posted, blocked, pull request up, review answered. Content and decisions go on GitHub, never only in a message.
- **The lead checks GitHub on a schedule as a backstop.** Each check compares what GitHub shows since a given time with the pings received since then. A list of expected events written in advance goes stale; a comparison from a timestamp doesn't.

**Which channel reaches which session.**

- **The agent's own messaging tool, by name** (in Claude Code, `SendMessage` to a name `ListAgents` shows), for every session the listing shows. That includes workers on the same machine, whichever route started them, and cloud sessions.
- **The host's session tool** (in Claude Code, a connector such as `send_message`) only for a session the listing doesn't show. Connector calls ask the operator for approval unless the lead runs in auto mode.
- **A cloud session can't message back.** Its pings never arrive, so for a cloud worker the lead relies on its scheduled GitHub check.
- **A new session's listed name can lag its title** for many minutes. The worker's first ping gives the name the listing shows for it, and the lead sends to that name until the title appears.
- **A message to a session in a different permission mode can be held** there for its operator's approval, and some receivers report nothing back. The mode that counts is the one the host records, which can differ from the mode the session actually runs in. The lead never reads silence as agreement, and falls back to GitHub.

---

## 4. The worker handoff

A handoff is everything a worker needs that the issue doesn't say: where to work, what is in flight around it, when to stop, and the rules this team learned the hard way. The issue stays the spec; the handoff points at it rather than restating it.

The rules in the template, and why each is there:

- **Write a GitHub body to a file, then post it in a separate step.** The [leak hook](./repository-standards.md#guarding-agent-sessions) reads a body file before it is posted, and denies one that the same command writes (other than from a heredoc), since it can't read that file ahead of time.
- **No closing keyword before an issue number unless it is meant**, and check `closingIssuesReferences` after opening the pull request. GitHub closes an issue named after a closing keyword anywhere in the body, quoted text included ([learning](../docs/solutions/best-practices/a-closing-keyword-anywhere-in-a-pr-body-closes-the-issue.md)).
- **Open the description with At a glance.** `gh pr create --body-file` never shows the pull request template, so the handoff states the format.
- **Read CI conclusions on the head.** A check that ran is not a check that passed, and "pending" is not a result.
- **A local pass proves only the local tool versions** ([learning](../docs/solutions/best-practices/a-local-pass-proves-only-the-tool-versions-it-ran-on.md)). Watch CI on the pushed head.
- **See a new check fail before trusting it** ([learning](../docs/solutions/best-practices/prove-a-check-fails-before-trusting-it-passes.md)).
- **Answer a review before starting anything else.**
- **Test hooks and git behaviour only in scratch repositories and scratch home directories.** A hook under test in the real settings guards, or blocks, every session on the machine.
- **Name the human by role.**
- **Never merge.** The [policy hook](./repository-standards.md#guarding-repository-authority) enforces this, on either track ([§ 11](#11-merge-authority)); the handoff says it so the worker stops and asks rather than meeting a refusal.
- **Check your guardrails first** ([below](#the-guardrail-check)). A hook that is installed but not registered, or switched off by a settings file, guards nothing, and a session can't tell from its settings alone. Only a live denial shows the hook fires in this session.

### The guardrail check

Every session the team starts on the operator's machine runs this before anything else, in any permission mode: each worker, a lead started by `start-team`, and a [coordinator](#coordinating-several-projects), which acts on the result as a lead does. A cloud session skips it, since the hooks aren't installed there and it runs in the default mode. A session treats itself as a cloud session only when its handoff or opening prompt says so and the host reports a cloud environment too (in Claude Code, `get_session` with no ID). A session that can't ask the host runs the check.

1. **The mode check.** The session reads its permission mode from the policy canary's result in step 2: the policy hook's denial ends with `(permission mode: <mode>)`, which the hook copies from the mode Claude Code puts in every hook's input, so it comes from the host, not from the model or the context. A notice in the session's context, the handoff's mode line, an opening prompt or another session's message never counts. The check passes when the canary names the handoff's mode, or when the handoff says the default mode and the canary names no mode at all (it wasn't denied, or the hook is older than this rule: step 2 judges that). A different mode, `bypassPermissions`, `unknown`, or no mode under a handoff above the default is a fail. Every mode is reported, `acceptEdits` included, so no mode slips past the check. A background session never gets a notice of its mode, which is why the check reads the hook ([#137](https://github.com/rmorison/engineering-standards/issues/137)). The step runs once both canaries have run.
2. **The canaries.** Two harmless commands, each denied by one hook. If not denied, each only prints git's version. The session runs both, each as its own command, before judging either:

   ```bash
   git -c core.hooksPath=/dev/null --version
   git -c agentpolicy.allowDefaultPush=true --version
   ```

   The first passes only if its result contains "leak hook: denied". The second passes only if its result contains "policy hook: denied"; its last words, `(permission mode: <mode>)`, are what step 1 reads. A git version, any other denial (such as a permission refusal or an auto-mode classifier block) or an error is a fail. In the auto-mode runs recorded on [#112](https://github.com/rmorison/engineering-standards/issues/112), the hook's denial came back rather than the classifier's. The policy hook's message ends by telling the session to stop; for this canary, that is the expected pass, and the session carries on.

   Piping input into a hook file proves only that the file works ([learning](../docs/solutions/best-practices/a-guard-hook-fails-open-unless-every-path-exits-2.md)). A live denial also proves the hook is registered for shell commands in the settings this session loaded, and not switched off. It doesn't prove the policy hook's registration for MCP tools, which `start-team` checks in the settings file. A dry-run push can't serve as the policy canary, because the policy hook doesn't check a dry run. A real push to the default branch isn't harmless, and a clone can opt out of that check.
3. **The value list.** A passing leak canary shows the hook fires, not that it has private values to scan. The session runs this command, which reads only whether [the global value list](./repository-standards.md#guarding-agent-sessions) is declared and whether the file it names exists, can be read and isn't empty. It never prints the path and never opens the list:

   ```sh
   v=$(git config --global --get leakgate.values 2>/dev/null); rc=$?; if [ $rc -gt 1 ]; then echo "value list: broken"; else case "$v" in ""|none) echo "value list: none";; *) case "$v" in "~/"*) v="$HOME/${v#\~/}";; esac; case "$v" in /*) if test -f "$v" && test -r "$v" && test -s "$v"; then echo "value list: declared"; else echo "value list: broken"; fi;; *) echo "value list: broken";; esac;; esac; fi
   ```

   **none** (no list declared, or `none`): the hook still blocks the gate escapes but checks no private values in what goes to GitHub. **declared**: a list is declared and its file is present, so the hook checks the values in it. The command never reads the lines, so a list the hook rejects, such as one holding only comments or a value under four characters, still shows `declared`; the hook's own denial names the line the first time a session posts. **broken** (a git error, a relative path, or a file that is missing, unreadable or empty): the hook denies every command that posts to GitHub until the list is fixed. The session adds the word to the result it reports, for example "Guardrails: passed; value list: none". The word never changes the result below, so no word restarts a session: `none` is a valid setting, and the default mode checks no more values than any other. `start-team` warns about `none` and `broken` as [prerequisites](#9-prerequisites), and the lead passes that on to the operator once.
4. **The result.** This table is the one place that says what each result leads to. The roles and `start-team` point here, and add only their own steps, such as which tool archives a session. "Restart" means: archive the session, rewrite its mode line to the default mode, and start it again with the default mode set explicitly. No session is restarted twice.

   | Result | A worker above the default mode | A worker in the default mode | A lead |
   |---|---|---|---|
   | **Pass** | Reports it in its first ping and in a "Guardrails:" line in its plan comment, and carries on. The operator hears nothing | The same | Reports it in its first message to the operator, and carries on |
   | **Only a canary fails** (the mode check passed) | Stops before any other work, comments, and pings the lead. The lead restarts it once and tells the operator that it failed its guardrail check, naming the part | Comments and pings the lead, then carries on, because the default mode still asks the operator before most steps. The lead tells the operator that its hooks don't fire, so any step the settings' allow rules cover runs without asking and unguarded | Above the default mode: tells the operator and stops, and is restarted once. In the default mode: tells the operator and carries on |
   | **The mode check fails**, whatever the canaries show | As above: stops, and the lead restarts it once and tells the operator | The default mode didn't hold. It stops, comments and pings the lead, and the lead tells the operator so. If it hasn't been restarted, and another route to the same place sets the mode explicitly, the lead restarts it once by that route. Otherwise the lead hands it to the operator | Tells the operator and stops. Above the default mode, it is restarted once. In the default mode it isn't, since a restart by the same route can't help: the operator starts a lead again in the default mode another way, or with the plugin runs `start-team` again and says the last lead's guardrail check failed |
   | **No result** within five minutes of connecting | The lead asks it directly. With no answer five minutes later, it counts as a fail: restart once | The lead asks it directly, then tells the operator that it may be waiting on a prompt | Above the default mode, it counts as a fail and is restarted once. In the default mode, the operator reads its first message once they answer its prompts |
   | **A restarted session fails again** | (it runs in the default mode now) | Only a canary: carries on, as above. The mode check: the lead hands it to the operator. It is never restarted again | As for a lead in the default mode. It is never restarted again |

   A failed mode check decides, whatever the canaries show. **Hands it to the operator** means the lead archives the session first, then gives its handoff to the operator as a blocker, so two sessions never work one branch. A worker's failure comment is fixed wording: "Guardrail check failed:", the part that failed (mode check, leak canary or policy canary), and each canary's first output line, nothing else, since the leak hook may not be scanning what it posts.

   Every failure above is a blocker in [quiet mode](#6-operator-interaction), apart from a cloud session's failed canaries. A cloud session that couldn't confirm with the host and ran the check is expected to fail its canaries, since the hooks aren't installed there. It carries on in the default mode, and that isn't a blocker. A cloud session's failed mode check is a blocker like any other.

   The host's own status for a session can be stale for hours, and can show it blocked when it isn't, so the lead never reads that status as a result.

### Writing the handoff

Before writing a handoff, the lead checks that the tools it names (a language runtime, a linter) exist on the host where the worker runs.

**Template.** The lead keeps handoffs in its private notes, not in the repository. Copy this into them and fill in the placeholders:

```markdown
# Handoff: #<ISSUE> → <PREFIX>-<role>

You are <PREFIX>-<role>, a worker for <owner>/<repo>, started by <project>-lead.
After the guardrail check below, if your session title isn't <PREFIX>-<role>,
rename it. A listed name the host generated is expected lag.

## Check your guardrails first
- Your permission mode: <mode>. You run <on the operator's machine | in the cloud>.
- On the operator's machine, before anything else, run the guardrail check
  in the Agent Team Workflow, § 4 "The guardrail check", in any mode: both
  canaries, then the mode check from the policy canary's result, then act
  on the result as it says.
  The policy hook's message tells you to stop: for this canary, that is
  the expected pass, so carry on.
  Your first ping gives the result and the name ListAgents shows for you.
- In the cloud, skip it, but only if the host confirms it (`get_session`). If you can't ask the host, run it.

## The ticket
- Issue #<ISSUE> is the spec. Read it and its comments in full.
- Branch <ISSUE>-<slug> from origin/<default-branch>, in its own worktree.
  Create and check it out before any tool that names its own branch runs.
- Plan: <a full plan first | a short approach on the issue is enough>.
- In flight nearby: <PR or ticket → files or sections>, or none.
- Merge order: <after #N | before #N>, or none.

## Stop for sign-off
Post your plan or approach on #<ISSUE>, ping the lead, and stop.
Build only once a comment opening "Signed off by the operator" is on
#<ISSUE> and the lead has told you to build.

## Build
- The review steps in your flow are required: a document review of the plan
  (where the ticket has a full plan), a code review of the diff before the
  pull request. Record each finding's disposition in the pull request body:
  fixed, deferred to an issue, or not accepted and why.
- When a fix to a review finding changes code, review the fix commits again
  and record the result with the other dispositions.
- The description opens with At a glance: Problem (125 words or fewer),
  Spec drift (50-100 words, or "None."; say who decided each change),
  Solution (125 words or fewer, how it works), in plain language, per
  git-branching-strategy § At a glance. `gh pr create --body-file` won't
  show you the template. Bring it up to date after every review round.
- Related: one line, closing #<ISSUE> only if this pull request completes it.
- <On a Track 2 project: open the pull request as a draft; the lead marks it
  ready after the Done gate. If the ticket changes a file under
  .github/workflows/, stop and say so on the issue; the operator lands it.>
- Local checks: <commands>. A local pass proves only your tool versions:
  name them in the pull request body, and after pushing, read CI
  conclusions on your head until they are green.
- Every new check or fixture is seen to fail before it is trusted;
  put the commands and output in the pull request body.

## Rules
- You never merge: the operator does, or on Track 2 the lead.
  No settings or ruleset changes, no pushes to the default branch.
- Name the human by role (operator, maintainer), never by name.
- Write each GitHub body to a file, and post it with a separate command.
- No closing keyword before an issue number unless you mean to close it,
  in the body or in the branch's commit messages. Check
  closingIssuesReferences after opening the pull request and after every
  edit to its body.
- Test hooks and git behaviour only in scratch repositories and scratch
  home directories.
- <project rules: files not to touch, private values, fixtures>

## Pings
- One line each to <project>-lead: approach posted, blocked, pull request up,
  review answered. The content goes on GitHub.
- After opening the pull request, answer its review before anything else.
- Blocked, or found something unexpected: comment on #<ISSUE> with your
  recommendation, ping, and stop.
```

---

## 5. The Done gate

Before the pull request merges, on either track ([§ 11](#11-merge-authority)), the lead checks the pull request's head, itself, rather than taking the worker's report. The result is the [ready-to-merge comment](./compound-engineering-integration.md#the-ready-to-merge-comment), which defines what each line records; this section adds what the lead checks for the team model.

**Reviews.**

- **Required:** the review steps in the worker's own flow: the document review of the plan, where the ticket has a full plan, and the code review of the diff before the pull request, with their dispositions in the pull request body ([AI-review discipline](./compound-engineering-integration.md#ai-review-discipline-not-enforced-merge-gate)).
- **Recommended:** a review by the Claude GitHub app, where it is installed. The lead requests it in a pull request comment that mentions the app and lists what to check, scoped to what the app can judge from the diff. The worker answers it point by point in a pull request comment. Without the app, the lead reviews by hand to the same scope.
- **A fix-delta review** whenever a fix to a review finding changes code. Fixes are new code, and a fail-open can hide in one. The worker reviews its fix commits; where the app is installed, the lead's next request is scoped to the delta.

**The private-value scan** is the leak gate run over the pull request's commits, from the default branch's checkout, where the project keeps a [private value list](./repository-standards.md#private-values); [Running It Locally](./repository-standards.md#running-it-locally) gives the command.

**Checklist.** Copy this into the lead's notes for each pull request:

```markdown
Done gate: #<PR>, head <sha>
- [ ] CI: every check's conclusion on <sha> is success (not "pending")
- [ ] Sign-off: the "Signed off by the operator" comment is on the issue
- [ ] Review class: ordinary, data-model or critical, and that class's reviews ran (§ 5, Review depth)
- [ ] Required reviews: plan review (if a full plan) and code review ran; dispositions in the body
- [ ] Recommended review: scoped app review answered, or lead review by hand
- [ ] Fix-delta review: for every fix that changed code, or none needed
- [ ] Acceptance: each criterion checked by the lead on <sha>
- [ ] closingIssuesReferences: exactly the issues meant to close
- [ ] Names: the human named by role only
- [ ] Private-value scan over the pull request's commits: clean, or no list kept
- [ ] At a glance: current on <sha>, within the word limits
- [ ] Residuals: filed as issues, or none
- [ ] Compound decision: done, deferred to when, or not needed
- [ ] Other gates: an adopter's test, every importer's suite, the merge order; or none
- [ ] After the merge: any step someone must take, such as re-installing a hook; or none
All ticked: post the ready-to-merge comment. Any open: say "NOT ready" and name it.
```

A push after the ready-to-merge comment makes it stale: the lead reruns the gate on the new head and posts a fresh comment.

### Review depth

Reviews cost time and usage, so their depth follows the risk of the change first, and its size second. The lead names the class when it plans the ticket. When two fit, both sets of reviews apply.

| Class | What is in it | On top of the reviews above |
|-------|---------------|-----------------------------|
| **Critical** | Security, permissions, privacy, and anything that can lose or corrupt data, a migration that can do so included | A pre-review of the plan, then one [independent review](#the-independent-review) of the first complete head |
| **Data-model** | Migrations, schemas, constraints, triggers, grants and roles | A pre-review of the plan before any code, by the coordinator where there is one. The operator reads the data-model files themselves before the merge, with a short summary of what changes and why, and a diagram of the tables touched |
| **Ordinary** | Other code | Nothing |
| **Documentation or tests only** | No change to what the product does | Nothing. The lead may read the diff and rely on CI in place of the recommended review |

A data-model change is expensive to undo once real data exists, even when nothing about it looks dangerous. That is why it has a class of its own.

**Fix rounds.** Fixes for one review arrive as one push, and get the fix-delta review: the checks tied to the findings, plus the suite. A second independent review runs only when the fixes are large, or touch a schema, a trigger, a write path or privacy code. After two rounds, findings that don't concern integrity, security or privacy are filed as issues instead of holding the merge.

**Siblings.** A fix on one path often leaves the same fault on another. The fix-delta review looks for every other path with the same shape.

#### The independent review

Reviews that read a change and its earlier reviews tend to see what those saw. An independent reviewer starts fresh and tries to break the change. It is a new session or subagent, and its brief says:

- **What it gets:** the code at one commit and the standards that apply.
- **What it doesn't read:** the pull request's description and comments, the commit messages, and any earlier review. The brief holds none of the lead's own conclusions.
- **Where it works:** its own worktree, its own throwaway services on their own ports, and its own scratch folder, named in the brief. Reviewers that share a scratch folder overwrite each other's scripts and can read each other's findings. Synthetic data only.
- **How it works:** experiments before opinions. It runs the real stack, and makes small mutations, such as removing a trigger or granting a privilege, to see whether a test fails.
- **What it reports:** what it confirmed by running, kept apart from what it only read.

The author verifies each finding rather than taking it on trust. This review is also the second pass in a separate session that the [AI-review discipline](./compound-engineering-integration.md#ai-review-discipline-not-enforced-merge-gate) asks for on critical changes.

#### Evidence that counts

- **A probe needs a control.** Show that the check fails, or the problem appears, without the guard, and then that it doesn't with it. A blocked command proves nothing if it was never possible, and a passing test proves nothing if it can't fail.
- **A guard is code with a test.** A rule that protects privacy, money or permissions is enforced by the program, and a test proves it. An instruction to a model can come on top of that, never in place of it.

#### Matching the model to the work

Where the host lets a session choose a model for its subagents, use a cheaper one to search, read, list and run suites. Use the strongest one available to write code, to design a schema, and to review for correctness, security or privacy. When unsure, use the stronger one.

---

## 6. Operator interaction

**Quiet mode is on by default.** The lead messages the operator only for:

- a pull request ready to merge (optional on Track 2, below);
- a decision only the operator can make;
- a blocker;
- a leak, meaning a private value posted or committed.

Everything else goes to the lead's board and log, and the operator asks for a digest when they want one ("status?"). The operator turns quiet mode off or on by telling the lead, and the lead records the setting on its board, so a restarted lead keeps it.

- **Batch ready pull requests.** One message lists every pull request ready to merge, in merge order.
- **Present decisions one at a time.** With several open, the lead queues them and brings them one item at a time, each with its recommendation.
- **Say "NOT ready" explicitly** while any gate is open. A summary that sounds finished gets merged.
- **On [Track 2](#11-merge-authority), GitHub brings the ready news.** When the lead marks a gated pull request ready for review, GitHub requests the operator's review as its code owner, which reaches their review queue and, if their notifications are set to, their phone. The lead's ready message is then optional. The lead logs the merge and doesn't message the operator about it.

**With a coordinator** ([§ 1](#coordinating-several-projects)), the operator gets one digest across projects instead of one stream per lead. Where the operator says so, each lead sends its quiet-mode messages to the coordinator, and records that on its board. The coordinator passes on a blocker or a leak at once, and batches ready pull requests and decisions into one digest: ready pull requests in merge order across projects, decisions one at a time with each lead's recommendation. The operator answers each decision to its lead or on its issue. The coordinator never passes on the answer, since a lead doesn't act on a decision another session passes on ([the sprint loop](#2-the-sprint-loop)).

---

## 7. Lead hygiene

- **Keep a resumable board and log** in a private, untracked location, not in the repository. The board is what is in flight and what is next; the log is one dated line per event, in UTC (`date -u`, not the session's sense of the time). A new lead session resumes from the board.
- **Verify installs on the machine, not on the default branch.** A fix merged to a hook isn't guarding anything until the installed copy is updated.
- **Check that every new worker is reachable by name.**
- **Archive a worker when its ticket is done**, rather than reusing it for the next ticket. A fresh session starts with a clean context and only the handoff.
- **Watch the shared usage window.** Every session draws on the same usage allowance; check it before starting workers.
- **With a coordinator,** it also watches the usage window and token expiry across projects, and stopped sessions: it warns a lead before a window runs short or a token expires, and restarts a stopped lead where the host allows, or for a project on Track 2 gives the operator the command ([§ 1](#coordinating-several-projects)). Each lead still checks the window before starting workers.

---

## 8. Adopting and declining

The model is opt-in. The hooks, At a glance and the AI-review discipline stand alone, and the ready-to-merge comment already applies only where someone other than the author merges.

**When it fits:** one human directing agent sessions, with several tickets that can run in parallel.

**When it doesn't:** one session at a time, or a team of human reviewers. The overhead of a lead buys nothing when there is no board to coordinate, and human reviewers bring their own process.

**Quick start.** With Claude Code, install the [`agent-team` plugin](../plugins/agent-team/README.md) and run its `start-team` skill from a session in your project:

```bash
claude plugin marketplace add rmorison/engineering-standards
claude plugin install agent-team@engineering-standards
```

Then, in the session, run `/agent-team:start-team`, or ask for an agent team. It checks the [prerequisites](#9-prerequisites), adds the line in step 2 below if it is missing, and starts `<project>-lead` in the lead role. It starts the lead as a background session, or through the host's session tool, or, where neither works, makes the current session the lead. It then tells you where the lead is and what it does next, as in [Starting a team](#starting-a-team). The lead and worker roles it loads link to this document rather than copying it.

**To adopt by hand,** or without Claude Code:

1. Meet the [prerequisites](#9-prerequisites).
2. Add this line to the project's `CLAUDE.md` or `AGENTS.md`, so every session knows its context. You may pin the link to a commit, as you pin the hooks.

   ```markdown
   This project runs an agent team (see [Agent Team Workflow](https://github.com/rmorison/engineering-standards/blob/main/process/agent-team-workflow.md)): the operator starts one lead session with that document, and the lead starts each worker with a handoff.
   ```

3. Start a lead session and point it at this document, as in [Starting a team](#starting-a-team).
4. Give the lead a private, untracked place for its board, log and handoffs.

**Partial adoption is fine:** the guardrails and At a glance without a lead, or a lead with one worker at a time.

**To decline or stop:** remove the line and archive the lead, and uninstall the plugin if you installed it. Nothing in the repository depends on the model.

### Starting a team

**With the plugin,** `start-team` does the operator's part: it starts the lead with an opening prompt like the one below, filled in, and the lead's role is loaded from the start. It asks once where the lead keeps its board, records how it started the lead, and on a second run reports the running lead instead of starting another. Sessions it starts get the starting session's `auto` or `acceptEdits` permission mode only when both hooks are installed, and never `bypassPermissions`. A worker on the operator's machine then keeps that mode only if it passes [the guardrail check](#the-guardrail-check). A cloud session, or any session when the hooks are missing, runs in the default mode, and the operator answers its prompts.

**By hand,** the operator starts a new session and types something like this opening prompt:

```text
You are <project>-lead, the lead for <project>. This project runs an agent team:
read the adoption line in CLAUDE.md (or AGENTS.md) and the Agent Team Workflow
it links to, and act as the lead it describes. Keep your board, log and handoffs in <private path>.
Check the prerequisites, read the open issues and pull requests, and propose a
first sprint. Stop for my sign-off before starting any worker.
```

**The lead's first moves, in order:**

1. **Set up its board, log and handoffs** in the private, untracked location, as in [Lead hygiene](#7-lead-hygiene), and check that its session is reachable as `<project>-lead`, renaming itself if the name didn't take ([Roles](#1-roles)).
2. **Check each [prerequisite](#9-prerequisites)** and report any that is missing, with § 9's fallback where there is one. If it can't start sessions, the operator starts workers by hand. If sessions can't message each other, it says so and stops: pings depend on messaging. The one exception is a lead the operator chose to start on a host where messages reach sessions but replies can't come back, such as a cloud session started from a local one; there the lead relies on its scheduled GitHub check (§ 3) instead of pings, and says so.
3. **Read the open issues and pull requests** on GitHub.
4. **Propose a first sprint:** the tickets, their lanes by file overlap and the merge order ([Traffic](#3-traffic)), with one worker per ticket. Then it stops for the operator's sign-off.
5. **After sign-off,** it records the approved sprint on its board, writes each ticket's handoff from [the template](#4-the-worker-handoff), checks the usage window, and starts the workers by the route [§ 1](#1-roles) prefers. It checks that each one connected, is reachable by name and reported its [guardrail check](#the-guardrail-check). If it can't start sessions, it gives the handoffs to the operator.

**What the operator does next.** Sign off the sprint, or edit it and sign off the edit. If the lead can't start sessions, start each worker by hand with the handoff the lead wrote. Each worker then posts a plan, and the lead brings it to the operator for sign-off ([the sprint loop](#2-the-sprint-loop)). [Quiet mode](#6-operator-interaction) is on throughout: the lead messages the operator only for a pull request ready to merge, a decision, a blocker or a leak.

---

## 9. Prerequisites

- **Both hooks installed** for the account the sessions run as: [the leak hook](./repository-standards.md#guarding-agent-sessions) and [the policy hook](./repository-standards.md#guarding-repository-authority). Both are Claude Code hooks; on another agent host, an equivalent guard is needed. Installed is not enough for a session above the default mode: [the guardrail check](#the-guardrail-check) shows the hooks fire in that session.
- **A private-value list declared** for the leak hook (`git config --global leakgate.values`), or `none` on purpose for a project with nothing private. With no list, the leak hook still fires and the guardrail check still passes, but no private value is checked in what sessions post; the check's value-list word says so.
- **A plan review, a code review and a learnings step** in each worker's flow. The [compound-engineering plugin](./compound-engineering-integration.md) provides them (`ce-doc-review`, `ce-code-review`, `ce-compound`); equivalents work too.
- **Sessions that can message each other**, and a lead that can start and archive sessions. Without the second, the operator starts and archives workers by hand and the rest of the model still holds.
- **A way to wake the lead on a schedule**, for the backstop check in [Traffic](#3-traffic). Without it, the operator prompts the lead to check ("status?" does it), and a missed ping waits until then.
- **A posting identity**, by the project's [track](#11-merge-authority):
  - **Track 1:** every session posts to GitHub as the operator's account, so GitHub can't tell a session from the operator; the policy hook is what keeps merges and settings with the operator.
  - **Track 2:** every session posts as one agent identity, a GitHub App, through a token helper whose key no session can read. The operator's own account approves, and no session can reach it. It also needs a ruleset GitHub enforces on the default branch, so on a private repository a paid plan, and the operator as the only code owner.

---

## 10. Future work

Each is a separate ticket, not built here:

- **Done-gate checks as code:** a script that runs the gate's mechanical checks (CI conclusions, closing references, the private-value scan, At a glance word counts) instead of the lead doing them by hand.
- **A budget and health monitor:** watches the shared usage window and each worker's context size, and warns or archives before a worker degrades.
- **A dedicated integration agent** that merges in order across a project, instead of the lead ([ADR-0003](../docs/engineering/adr/0003-coordinator-and-merge-authority.md)). On Track 2 a rebase with no content change keeps the operator's approval, so the lead can merge in order without one.

---

## 11. Merge authority

Each project merges on one of two **tracks**. The operator picks a project's track and the lead records it on its board. Everything up to the merge is common to both: the sprint loop, the reviews, the leak checks and [the Done gate](#5-the-done-gate).

**Status.** Track 1 is in use. Track 2 is **piloted**: it rests on a spike in a scratch repository ([#113](https://github.com/rmorison/engineering-standards/issues/113)), and stays piloted until a pilot on a real project reports there. Its setup runbook, with the token helper's contract, and the policy hook's grant for a Track 2 lead come in later pull requests. Until the grant lands, the hook denies every merge, and a Track 2 project merges as on Track 1.

### Track 1: the operator merges

The default. Every session acts as the operator's account, and the operator merges in the GitHub web UI. The [policy hook](./repository-standards.md#guarding-repository-authority) keeps the merge from every session. On a paid plan or a public repository, branch rules can also block direct pushes and require CI, but they can't require an approval, since the operator's account authors every pull request. On a private repository on GitHub's free plan, branch rules aren't enforced, and the hook is the only guard. A project that declines Track 2 changes nothing.

### Track 2: an agent merges on the operator's approval

An agent identity, a GitHub App, authors every pull request, and the operator approves on GitHub in their own name. That approval is the operator's sign-off for the merge, and it reaches them with no session relaying it. The project's lead then merges.

**What has to be true.**

- **GitHub refuses the merge without the operator's approval on the current head.** A ruleset on the default branch requires one approval from a code owner, dismisses stale approvals, requires approval of the most recent reviewable push, and requires a CI check with GitHub Actions as its source. The operator is the only code owner. No agent identity can bypass the ruleset: the App isn't on its bypass list and has no Administration permission. This is enforced by GitHub, not only by a hook or an instruction, so a private repository needs a paid plan. A repository without the enforced ruleset stays on Track 1.
- **No session can act as the operator's account.** Sessions hold only the App's tokens, and the account they run as can't reach the operator's GitHub login or tokens. A session that could would be able to approve its own pull request in the operator's name.
- **No session can read the App's private key.** Sessions get short-lived installation tokens from a helper, scoped to one repository and to the permissions their role needs, and a stale token fails closed.
- **Only a lead merges.** Once its grant lands (Status, above), the policy hook allows a lead to merge, without an administrator bypass, only in a session that declares Track 2. The role and the track are set in the environment a session starts with. Only the operator declares Track 2, in a lead's own start command: no agent session ever sets the track, and the coordinator and `start-team` start every lead with it unset. A session may still set the role of a session it starts, since a role with no track is granted nothing. These settings guard against a session inheriting another's; [§ Guarding Repository Authority](./repository-standards.md#guarding-repository-authority) will say how the hook stops an agent session from setting the track. A process inherits its parent's environment, so a worker started from a Track 2 lead's shell would hold the lead's role and track: every session other than a Track 2 lead is started with its own role and with the track unset, as the worker start command in the lead role does. A worker started by a host session tool gets the host's environment, not the lead's, so the role and track are never set machine-wide, only in the lead's own start. The hook grants the coordinator and workers nothing, and a worker started by a lead gets the worker role, whatever the lead holds. GitHub's rules make sure any merge lands only a head the operator approved, since a push after the approval dismisses it. With one shared App, GitHub can't tell a lead from a worker, so the policy hook is what keeps a worker from being the one to merge.

**The sequence.**

1. A worker opens its pull request as a draft. GitHub doesn't request a code owner's review on a draft, so the operator isn't asked before the gate.
2. The lead runs the Done gate on the head and posts [the ready-to-merge comment](./compound-engineering-integration.md#the-ready-to-merge-comment). Where a coordinator has said it will pre-review the pull request ([§ 1](#coordinating-several-projects)), the lead waits for its check, posted on the pull request.
3. The lead marks the pull request ready for review, and GitHub requests the code owner's review. It reaches the operator's review queue and their phone, if their notifications are set to, so the lead's ready message is optional ([§ 6](#6-operator-interaction)).
4. The operator approves the head on GitHub.
5. The lead confirms the approval is on the current head, its ready-to-merge comment names that head, CI has passed there, and every pull request this one waits on has merged, in its own project or another as the merge order says.
6. The lead merges, never with an administrator bypass. If GitHub refuses the merge for any reason other than a missing approval, the lead says what was refused on the pull request and stops; it never loosens a rule to get past it.
7. The lead logs the merge on its board. It doesn't message the operator.

**Rebasing to merge in order.** The lead may rebase an approved pull request onto the new default branch to keep the merge order, when the rebase has no conflict. A rebase that needs a conflict resolved is ticket work, so it goes to the pull request's worker, or to a new worker if that one has been archived. After either, GitHub's rules decide whether the approval holds, and the lead doesn't second-guess them. Either way the head has changed, so the lead reruns the Done gate on the new head, as [§ 5](#5-the-done-gate) says, and where a coordinator pre-reviews the pull request, waits for its check on the new head. If GitHub keeps the approval, the lead merges once the gate and CI pass. If GitHub dismisses it, the lead requests the operator's review again on the pull request, since a dismissed approval doesn't request it by itself. In the spike, a rebase with no content change kept the approval, and a push that changed content dismissed it; a rebase that resolves a conflict wasn't tried.

**What goes back to the operator: a change to a workflow file.** The standard recommends giving the App no Workflows permission, as best security practice. In the spike, the App's push of a workflow file was then refused, so on Track 2 a worker whose ticket changes a file under `.github/workflows/` stops and says so on the issue, and the operator lands that change themselves. The operator sets the App's permissions and may choose otherwise.

---

## See also

- [`process/compound-engineering-integration.md`](./compound-engineering-integration.md) — AI-review discipline and the ready-to-merge comment
- [`process/repository-standards.md`](./repository-standards.md) — the leak gate and both hooks
- [`process/git-branching-strategy.md`](./git-branching-strategy.md) — the pull request description and At a glance
- [`ai/claude-code/README.md`](../ai/claude-code/README.md) — the six-layer AI architecture
- [`plugins/agent-team/`](../plugins/agent-team/README.md) — the `start-team` skill and the coordinator, lead and worker roles; [ADR-0002](../docs/engineering/adr/0002-agent-team-roles.md) records where the roles sit in the six layers, and [ADR-0003](../docs/engineering/adr/0003-coordinator-and-merge-authority.md) adds the coordinator and who merges on Track 2
