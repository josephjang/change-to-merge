---
name: change-to-merge
description: "Carry a change in any repository from where it stands to merged: an issue or request, a design or change proposal, the implementation, a review of the PR by deep-review, its fixes on the branch or as a stacked PR, the author's answers to its questions, and the PRs merge-ready, then merged and cleaned up when asked. The session that runs it drives the steps; work that needs judgment or prose goes to a stronger model, as a subagent or in a separate LeapMux or Orca session. Use when asked to solve an issue end to end, write a proposal and implement it, review a PR with deep-review and apply its fixes, answer a review's questions, run a gate in a separate session, or get PRs merge-ready, including unattended runs."
---

# From a change to merged code

Resume at the first required step that is not complete for the requested scope. Check evidence of completion, including decisions, reviews and verification; an existing artifact alone is not evidence. Skip completed and inapplicable steps, and honor a request for only part of the workflow. Revisit a completed step only when a subsequent change invalidates its result. For example:

| The work stands at | Start at |
| --- | --- |
| An issue or a request, nothing written | 1 |
| A design or proposal written, but required design review not done | 3 |
| Design reviewed, but required final approval outstanding | 3 (approval) |
| Design complete and approved where required, no code | 4 |
| Implementation complete and verified, no implementation PR | 5 |
| Implementation PR open, prior required steps complete, not reviewed | 6 |
| Review run finished | 7 if answers remain; otherwise resume the unfinished publish, fix or verification work in 6 or 8 |
| PRs merge-ready, waiting on merge | 9 |

The repository's own rules come first: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, and any design or vision document they name. Follow them, point to them, and never restate them. When a rule here conflicts with one of theirs, theirs wins.

## Who does each step

The session that runs this skill is the driver. Before using tools, read the matching runtime reference for the driver:

- Claude Code: [references/claude.md](references/claude.md).
- Codex: [references/codex.md](references/codex.md).

The reference selects the models, worker and question tools, long-running command handling, and deep-review engine/runtime. Read only the matching runtime reference unless explicitly delegating to the other runtime. A model, effort, or runtime the user names wins over the defaults. If a requested capability is unavailable, explain the limitation and use an available authorized equivalent, or stop at the actual blocker.

The driver can run on a fast model; send judgment and prose to a stronger model within the available tools and authorization.

A worker is an agent in a separate session, with its own context and its own model, which the user can watch and interrupt. A worker program is a program that starts and supervises workers: LeapMux or Orca. Step 0 settles which one this run uses, or none. On the way with LeapMux, also read [references/leapmux.md](references/leapmux.md), which holds its commands and its limits; on each other way, leave it out.

| Work | Where |
| --- | --- |
| Steps 0, 1, 5, 6, 8, 9: commands, watching, publish, commits, CI, merge, cleanup | driver |
| Step 2: the design and the proposal | worker; without a worker program, the driver or one subagent |
| Step 2: the decisions and their options; step 3: design review | read-only subagent |
| Step 4: the implementation | worker; without a worker program, the driver or one subagent |
| Step 7: explanations and recommendations | subagent |
| PR description and stacked PR description | subagent |
| Before calling an engine refusal, retry, or failure a defect: read the code path and its proposal | read-only subagent |
| Step 8: risk-based independent re-review of fixes | fresh read-only subagent, or deep-review for a whole-PR re-review |
| A gate's judgment sheet | two independent read-only subagents |

- The driver keeps the decisions it owns: what to run, the order, when to ask the user. It also checks every result. A report from an agent or a worker is not a check.
- deep-review's own workers take their models from the engine's role policy and its `--strong-model` and `--fast-model` flags. The driver's model does not change the quality of the review.

### The settings file

Each user can choose the models in one file: `change-to-merge/config.toml` in the folder that `XDG_CONFIG_HOME` names, or in `.config` in the home folder when that variable is not set. On Windows, it is `change-to-merge\config.toml` in the folder that `APPDATA` names. Step 0 reads it.

```toml
schema = 1

[claude.implementation]
effort = "high"
```

The file starts with `schema = 1`. A table `[claude.<work>]` or `[codex.<work>]` can set `model`, `effort`, or both. `<work>` is a name of the column Name in the runtime reference: `design`, `design-review`, `implementation`, `writing`, `diagnosis` or `gate`. In a `claude` table, `model` is a name that both the Agent tool and `claude --model` take, such as `opus`; another value counts as a model that is not available. In a `codex` table, `model` is the name of a Codex model. It applies to a Codex worker, and to a subagent only where the subagent tool of Codex takes a model. The file holds nothing else: deep-review has its own settings for the models of its workers.

A model or an effort in the request comes first, then the file, then the default in the runtime reference. A field in the file replaces that field in each variant of its default, such as a higher effort for complex work. A field that the file does not set keeps its default, with its variants. For example, `model = "sonnet"` under `[claude.writing]` gives `sonnet` with `high`, and `xhigh` for complex questions. These values are for work that you give to a worker or a subagent. The model also decides whether you do small work yourself (Work in a separate session).

When a value cannot be used, the work goes on. For a table or a key that this skill does not know, say so and ignore that entry. For a file that is not valid TOML, or whose `schema` is missing or not 1, say so and ignore the file. For a model that is not available, or an effort that is not known or that the selected model does not take, the rule above for an unavailable capability applies. For an effort, this means: say so, and use the default effort of that work, or the nearest one that the model takes.

## Work in a separate session

On the way with LeapMux or with Orca (step 0), use a worker in these cases:

- The user asks for one ("in a separate session", "in an independent session").
- The work is long or fills the context: an implementation, a gate, a run of deep-review with its fixes.
- The work needs a model other than the driver's.

For Orca, use the `orchestration` skill and the worker-launch instructions in the runtime reference. For LeapMux, start the worker as [references/leapmux.md](references/leapmux.md) says. When a start fails, step 0 says what follows. Use a new worktree when another writer is active in this one. The spec file is the worker's whole context. It holds:

- The worktree, the branch, the PR, and the head commit.
- What is done and what remains.
- The files to read first: the proposal and the repository's rules.
- The steps of this skill that the worker owns, by number.
- What is approved: the spend, the commands that cost money, and whether the worker pushes, publishes, or opens a PR. A worker that may push the branch may also make the push after the rebase of step 8, unless the user's request or rules forbid a force push or ask for a question first; write in the spec file which of the two holds. Say "ask before anything beyond them".
- The choices of the request that the reader of the file cannot see otherwise: the way that the request names, or a program that it excludes, a limit on force pushes, and a model or an effort that the request names, with the kind of work it is for.
- The language for replies to the user, and that everything written into the repository follows its rules.
- What to report at the end: commits by subject, the head of its last push of each branch, checks with counts, run ids, spend, and departures from the design.
- For a subagent: return the questions that block it, with the work done so far.

Send a correction or a follow-up to the same worker. Do not start a new worker for it. With Orca, send it with `ORCA orchestration send --to <dispatch> --subject <s> --body-file <f>`, with `ORCA` replaced by the executable that the `orchestration` skill selects, and answer a worker's question with `ORCA orchestration reply`. With LeapMux, wait, answer and send as [references/leapmux.md](references/leapmux.md) says. Relay a worker's question that only the user can answer, with the background it needs.

A subagent cannot ask the user during its work. When it returns its questions, answer those that you can answer yourself. Ask the user only those that only the user can answer, with the background they need. Then continue the same subagent with the answers, with the tool that the runtime reference names. Send a correction, such as an amendment from step 3, to the same subagent too. When the runtime cannot continue a subagent, start one new subagent with an amended spec file, and say so.

### Without a worker program

Take this way when step 0 chose it. Say in one line which way you chose and why.

- Make a small design or implementation yourself only when your own model is the model that this skill selects for that work (Who does each step). Compare as exactly as the selected model is named: a family name such as `opus` matches any Opus model, and a full version that the request names matches only that version. When the tool that starts the subagent takes only family names, say that the exact version cannot be set, and use the family name. The effort does not count. Otherwise, and for a large one, give it to one subagent, with the same spec file as a worker. Large means that the work is long, or that it fills your context. When you do the work yourself and the request or the settings file sets an effort for it that is not the effort of your session, or you do not know the effort of your session, say in the line about your way that this effort is not applied. In Claude Code, the variable `CLAUDE_EFFORT` in the Bash tool gives the effort of your session.
- Give work for which the request names another model to a subagent too.
- Run the gates and the runs of deep-review with their fixes yourself.
- A worker of the other runtime, such as a Codex worker in Claude Code, needs a worker program. Do not start one, and say why.
- When the user asks for a separate session, give the reason that step 0 found: no worker program that the request allows can start a worker from this session, or the request chose this way. Write the spec file and give the two commands below, then stop. Do not start a subagent in place of that session. Each command starts a new session with this skill on that file, one for each runtime. `<spec file>` is its absolute path. Tell the user to run the command in the worktree that the spec file names, and give the path of that worktree, so that the new session loads the rules and the settings of that repository. Keep each prompt in single quotes: inside double quotes, a shell such as bash or PowerShell reads `$change` as a variable. When the path holds an apostrophe, escape it for the user's shell: as `'\''` in a POSIX shell, and as `''` in PowerShell. In cmd.exe, which does not read `$` and does not take single quotes, use double quotes instead.

```sh
claude '/change-to-merge:change-to-merge <spec file>'
codex '$change-to-merge:change-to-merge <spec file>'
```

## Keep going

- Go on to the next step without waiting. Stop only at a decision the user owns or an actual blocker: a material design choice, required final design approval, a question of the review, a cost not yet approved, a merge, a force push (except the push after the rebase of step 8, under its conditions), a deletion.
- At the end of each step, tell the user what was done and what comes next, in one or two lines.
- A usage limit is not a failure. When a worker reports "hit its usage limit", or a deep-review worker fails with the provider's usage limit, wait until the reset time it gives. Then resume the same worker (with LeapMux, as [references/leapmux.md](references/leapmux.md) says, because LeapMux can itself send the worker a message to go on), or resume the same deep-review run: run the same `review` command again, and the engine continues from its ledger. Do not start a replacement run unless the user says so or the run cannot resume; say why. An intentional re-review of a changed head under step 8 is a new review, not a restart.
- Watch long-running commands until their terminal exit using the runtime reference. Renew any expiring monitor or wait; do not treat its expiry as the job ending.

## 0. Probe the environment once

- Run `gh auth status`. When it fails, report the actual error; do not conclude from it alone that a new login is necessary.
- Look for shell wrappers that break commands, such as a `git` alias or a `cd` hook. When any shows up, call the program past the wrapper (in a POSIX shell, `command git`), and use absolute paths.
- Keep a decision log, worker specs and working files in `.audit/`, which you add to the exclude file of Git (`git rev-parse --git-path info/exclude` prints its path). Never commit them.
- When the request includes a review (step 6), resolve the engine of deep-review now, as the runtime reference says. A missing engine or command then stops the run here, before the design and the implementation are paid for.
- Before a run of deep-review, compare two plugins, each with the newest version that its own marketplace offers: the selected installed engine or plugin of deep-review, and this skill when it is installed as a plugin. The comparison needs a fresh view of each marketplace, taken as the runtime reference says. Versions have no order: an installed version that differs from the newest one is not the newest. When a plugin is not the newest, say so and offer to update it. When you cannot get a fresh view, say that the age was not checked. A new version of this skill loads in the next session, so go on with the text you have, unless the user wants to start again. Leave out each of the two that was loaded from a folder, such as a skills folder or a checkout.
- Settle the way of this run once. It is the first entry of this list that is possible. Record the way and its reason in the decision log. When the way that the request names is not possible, also tell the user why.
  1. The way that the request names, when the condition of that way below is true. "Use no worker program" names the last entry. A request that only excludes one program, such as "do not use Orca", names no way; it removes that program from this list.
  2. The way with LeapMux, when the variable `LEAPMUX_CONTROL_SOCK` is set, and `leapmux whoami` succeeds and prints a `tab_id`. Each part is necessary: without the variable, the command can still reach a running LeapMux, and a session such as the Quake terminal of LeapMux has the variable but no tab. In both cases, this session has no tab that can hold the tab of a worker.
  3. The way with Orca, when the session has the `orchestration` skill, the Orca executable of that skill reports that Orca runs, and `ORCA orchestration task-list --environment local --json`, with `ORCA` replaced by that executable, does not fail with `no_active_sender_terminal`. That error means that Orca cannot start a worker from this session. With any other error of this command, only the first two conditions count.
  4. The way without a worker program.
- When a worker cannot be started later in the run, leave its program out and take the next way of that list that is possible. Tell the user why, and record the reason and the new way in the decision log.
  - A start has failed only after the recovery of its program: for Orca, what the `orchestration` skill says about a failed or unknown start; for LeapMux, what [references/leapmux.md](references/leapmux.md) says about a failed or unclear start. An error such as `runtime_unavailable` of Orca is often temporary.
  - When the failed start left a worker that runs, keep that worker and take no other way, because a worktree has one writer.
  - An error in the command is not a failed start of the program: a branch that exists, a base or a folder that does not exist, a flag that the program does not know, or a model or an effort that it does not take. Correct the command and start again. For a model or an effort, and for each other wrong value that comes from the request, tell the user, and the rule for an unavailable capability applies (Who does each step). When the corrected command fails too, the start has failed.
- Read the settings file (Who does each step) when it exists.

## 1. Frame

- Name the change. When the request names no issue, check an issue linked to the workspace, the branch name, and the newest open issues. Pick one and state your choice and the reason in the reply. Ask only when two candidates fit equally well.
- Learn the repository's conventions before writing: how proposals are written and where, commit and branch names, the PR description form, the merge method, the check commands, generated output that must be rebuilt, and attribution rules.
- State the definition of done as checks you can run, and name any blocker now. Examples: a missing credential, a gate that costs money, a merge that needs the author's word. Identify required verification and place real-run gates by their purpose (step 6).

## 2. Design

- Read the code path end to end, and the documents its comments cite, before you call anything a defect or change it.
- Prefer the design that reuses what exists: data formats, events, commands, code paths. Every new format or version is something every later reader must learn.
- Ask the user about material design decisions not already decided or delegated: purpose, scope, observable behavior, design principles, major architecture, compatibility, data changes, and significant cost or maintenance trade-offs. For each, give the options, costs and a recommendation using the runtime’s user-question tool, one self-contained question per decision. Decide routine, reversible implementation details yourself within established patterns; ask if they would depart from a principle or materially change the design. If the runtime cannot ask interactively, return the blocking choices and wait for the user’s reply.
- Decide where the change's words live. Use a change proposal or design document when the repository asks for one, or when the change alters observable behavior. Otherwise the PR description and the commit messages carry it.
- Write the proposal before the code, against the repository's design principles. Name each principle a decision rests on, and each one it departs from with the reason. Commit it first.
- Resolve remaining material questions of the proposal in the same way and amend it for the answers. Keep the final approval for step 3, after review.

## 3. Review the design before the code lands

For a non-trivial design, spawn a fresh read-only agent on the model for `design-review`. Give it the proposal, the code it relies on, and the repository's principles, but not your reasoning. Ask for findings ranked by severity, each with file:line evidence and the smallest amendment. For a consequential design, spawn two such agents apart, and treat the findings both agree on first.

- Decide every finding: accept and amend, reject with a reason, or defer with a reason and a follow-up condition. Record each disposition, including low findings. A reviewer supplies evidence, not the decision. Ask about material design choices; get the user's approval before deferring any unresolved high or medium finding.
- Make each accepted high or medium finding its own amendment commit, with the reason in its body. Low findings can share one commit.
- Close design review only after every finding has a disposition and every significant unresolved issue has an approved disposition.
- After review and amendments, present the final design for the user's approval before implementation when the design is important (material effects on behavior, architecture, compatibility, data, cost or scope). Do not require separate final approval for simple changes or when the user has delegated design approval. When an important design does not require an independent review under the repository rules, get final approval after its design checks. An approval of the same final design already given is sufficient; a subsequent material design change requires renewed approval unless delegated.

## 4. Implement

- When the change is large, give it to one worker in a separate session, or to one fresh agent in the worktree. Without a worker program, "Work in a separate session" says who makes it. Give it the proposal as its spec, a suggested commit series, the repository's commit rules, and an order to report every departure from the design. Never put two writers in one worktree.
- Send that worker or subagent mid-course corrections, such as amendments from step 3, rather than restarting it. For a runtime that cannot continue a subagent, see "Work in a separate session".
- Review the diff yourself. Then re-run the repository's full checks at the head and keep the counts.
- Explain each departure from the design to the user in detail, and ask the user about each one that changes behavior.
- Fill any verification section the proposal has. Cite commits by subject, not hash, when the repository merges by rebase or squash.

## 5. Open the PR

When a PR already holds the proposal, push the implementation to it, and rewrite its description so that it covers the implementation. Otherwise open it ready, not draft. Follow the format that the repository defines for a PR description, in a template or in its documents. Where the repository defines none, describe it in three sections, Motivation, Modifications and Result. Write it for an engineer new to the code. Push only your own branch.

## 6. Review the PR with deep-review

deep-review reviews a PR with model workers and, with `--fix`, fixes what it decides to fix. Resolve the engine and review runtime from the driver's reference and the user’s request; verify the selected engine exists and supports that runtime. Below, `<engine>` and `<runtime>` mean those resolved values; `deep-review <command>` means `node <engine> <command>` with the selected engine, not an unrelated executable. For a run already started, preserve its original engine, runtime, scope, head, and run ID rather than switching providers or starting over. Use that same engine for status, report, answer, publish, and commit. Report a usage error of the engine as a possible mismatch between this text and the installed engine, not as a defect of the engine.

### Before the run

- Check the PR head out with a clean tree.
- Run `config show --runtime <runtime> --pr <n> --fix` to see the scope and the budget.
- State the expected cost or usage constraints when the user has not approved spending. Follow the runtime reference when the engine does not report a dollar cost.

### Choose the flow

- **The user can answer (the default): review, answer, publish, then fix.** Run `review --runtime <runtime> --pr <n>` first, read-only. Answer its questions (step 7). Then publish by default within the authorized workflow (see Publish). Then continue the same run with `review --runtime <runtime> --pr <n> --fix`.
  - The posted review then shows the user's answers, so it agrees with the code that is pushed.
  - The fixers are told the answers from the start, so no answer pass is needed afterwards.
  - When the run asks no question, go straight from the review to publish (unless excluded) and fix.
- **Unattended, or the user gave you every default: one command.** Run `review --runtime <runtime> --pr <n> --fix`.
  - The posted review is folded from the run as it stood before the fix pass. An answer recorded after that does not reach the PR, so the review shows each question open with its default.
  - Say this in the reply.

### Run and watch

- Run and watch the review with the long-running command handling in the runtime reference. Preserve stdout, stderr, and exit status. Do not start duplicate runs if the wait times out or the turn is interrupted.
- Relay the decision counts and the spend or reported usage; distinguish unreported cost from zero.

### Publish

- Publishing the review is part of the default change-to-merge workflow; no separate question is needed when the user authorizes that workflow. Omit it when the user excludes publication, the repository forbids it, or the requested scope is review-only without publication. For other partial requests, respect their authorization boundary; the default does not expand the scope of an explicitly restricted request.
- Publish before any fix is pushed to the reviewed PR's branch: a push moves the head, and `publish` refuses a head that is not the run's. Local commits do not move the PR's head. If publishing is excluded, state that later publishing the original review may be impossible; if required publishing is blocked, resolve it or obtain a decision to omit it before moving the head.
- `publish` is refused while a `review` command holds the run's lock.
- Run `publish --dry-run` first and read it. Afterwards, check that a second `publish` posts nothing.

### Real-run gates (at the stage they verify)

- Use real-run gates when required by the repository or needed to establish the agreed definition of done. Place each at the stage suited to its purpose: feasibility in design, behavior in implementation, finding validation in review and fixes, and final merge verification after all fixes. Do not require a separate real-run gate for every repository.
- Obtain approval for paid runs and real-system operations outside the authorized scope. List each planned run and cost; run from cheapest to most costly, sequentially unless the user asks for parallel runs.
- Run the required final gate at the final candidate after fixes. If later changes invalidate any gate result, repeat the affected verification, not unrelated expensive runs. Record which head or tree each result covers.
- When the gate has a judgment sheet, give it to two independent read-only reviewers first. Ask the user only about the items they disagree on or mark as unclear, and explain each item in detail.
- Record the gate in the proposal's verification section (or the PR description or decision log when there is no proposal): the run ids, the counts, the cost, and what the dry run and the post showed, where applicable. Commit any tracked verification record on the change branch, using a temporary `git worktree` when needed, so you never switch the branch of a worktree where checks or a run are going. A verification-only record update need not repeat gates whose inputs are unchanged.

## 7. Answer the review's questions

- Read "What needs you" in the run's read-only report. It lists the questions and the fixes that go against a written rule.
- Explain each item in the user's language for a reader with no context. Cover the background of the change, what goes wrong and for whom, each option with its cost, and your recommendation. Name no ID (such as R9 or PD3) without saying what it is.
- Then ask with the runtime’s user-question tool, one self-contained question per item. Under a grant of full autonomy, apply the default deep-review gave, and report it the same way instead of asking.
- Record each answer with `deep-review answer --run <id> --finding <k> --option <n>`, or with `--accept` or `--reject` for a departure.
  - On a read-only run, the answer is only recorded. The `--fix` continuation then gives it to a fixer.
  - On a run that fixed, the answer opens an answer pass. It is refused while a fix pass runs, so record it once that pass has ended. Run and watch it as in step 6.
  - Finish every answer pass before `deep-review commit`, because an answer pass is held to the run's head.

## 8. Land the fixes

- Reconcile every finding selected for a fix against the actual result, not merely the fix pass exit status. Verify successful fixes; diagnose failed or incomplete fixes and finish them within the approved design and scope. If a fix is no longer justified, record the changed disposition and its evidence. Ask the user about material changes of design or findings that cannot be resolved; do not leave a required decision outstanding and call the PR merge-ready.
- Complete required publication (step 6) before moving the reviewed PR head, in either flow; honor any publication exclusion. Preserve the engine's required run state until its commits are made, then commit any driver follow-up fixes separately.
- **On the PR's own branch (the default).**
  1. On that branch, run `deep-review commit --run <id>`, which makes one commit per finding. Then check the messages of these commits and correct them, as below.
  2. Go through "Before the rebase" below first; its checks can stop the run. Then rebase onto the latest fetched base, not onto a local copy of it, with `--exec` running the repository's fast checks (typecheck and lint where available), so each commit stands. This plain rebase is right when the base only moved forward. When the base branch was rewritten, so that the new base does not contain the base commit that the branch stands on (`git merge-base --is-ancestor <old base head> <new base>` fails), it would also replay old commits of the base. Then move only the PR's own commits, with the same checks: `git rebase --exec "<fast checks>" --onto <new base> <old base head>`. `<old base head>` is the base commit that "Before the rebase" notes.
  3. Rebuild generated output when the repository asks for it, then run the full checks and verify at the head. Apply the re-review and gate rules below.
  4. Push, as "The push after the rebase" says, and update the PR description so that it covers the fixes.
- **As a stacked PR, when the user asks for it, or when the author should review the fixes apart from the change.**
  1. Run `git switch -c fix/<topic>-findings`. Fetch, and write the head that the base PR's branch has on the remote in the decision log as the base commit of the new branch, as below. A local commit that is not on the remote yet then counts as a commit of the stacked PR, and a rebase does not lose it. Then run `deep-review commit --run <id>`. Then check the messages of these commits and correct them, as below.
  2. Rebase, check, rebuild and verify as above, including re-review and gates. The base here is the base PR's branch. After a rebase of that branch, use the `git rebase --onto` form above. This flow does not move that branch, unless step 9 sends you back to rebase it. When the base PR's own base moved and you did not rebase onto it, say in the report of step 9 that the stack was not checked against the moved base.
  3. Push, as "The push after the rebase" says, and open the PR against the base PR's branch.
  4. In that PR, say what each fix changes for a user, the questions with their answers, the departures from rules, and notes on the commits. Link it from the base PR's description.
- Before each push, and also when nothing is left to push, check the messages of the PR's commits against every written rule for them, of the repository (step 1) or of the user's own instructions, such as attribution lines, body width and the scope in the subject. Among the commits that were added on top of the reviewed PR head and are not pushed yet, rewrite each message that breaks such a rule, and no other message; the engine's messages are no exception. Before a rewrite, commit any follow-up fix and note the head. Then check that each commit still has the tree it had; when one differs, return to the noted head and rewrite the messages again without the repository's hooks. After a rewrite, the run accepts no answer pass and no further `deep-review commit`: apply a later answer by hand, in a commit of its own. A commit that is already on the remote counts as pushed, also after a rebase gave it a new hash. The commits that are not pushed yet are those that `git log <pushed head>..HEAD` lists before the rebase, with the pushed head of "Before the rebase" below, and each commit that you make after it. After the rebase, that range also lists the new copies of pushed commits. So write the list in the decision log, by subject, before the first rebase after your last push. On a branch that is not on the remote yet, all its own commits are not pushed. Do not rewrite the message of a pushed commit, because its correction needs a force push that only the user can allow: when it breaks such a rule, tell the user. In the description of the PR that holds the commits, note what the engine wrote and you left as is because it breaks no written rule.
- **Before the rebase.** Go through these items in order. Items 2 to 6 are for a branch that is on the remote, before the first rebase after your last push of that branch.
  1. Fetch before each rebase, also before a second one and when the branch is not on the remote yet.
  2. The pushed head is the commit that the branch has on the remote after this fetch. When the remote is ahead only by your own merge of the stacked PR, fast-forward your local branch.
  3. Check that your local branch contains the pushed head (`git merge-base --is-ancestor <pushed head> HEAD`). When it does not, the remote has a commit that your branch lacks, because somebody else pushed or because the local branch was rewritten after the push: do not rebase or push, tell the user which commits differ, and ask.
  4. Check that the pushed head contains the last head that you know (`git merge-base --is-ancestor <last known head> <pushed head>`): the head of your last push of this branch, which you write in the decision log at each push, or, when you have not pushed this branch since the review, the reviewed PR head. Take it from the decision log or the review run, not from the remote-tracking branch, because a background fetch updates that. When the pushed head does not contain it, somebody moved the remote branch back or rewrote it: do not rebase or push, tell the user and ask. When there is neither a logged push of this branch nor a review of it, this check does not apply and counts as passed.
  5. Check that the PR's pushed commits contain no merge commit (`git log --merges <fetched base>..<pushed head>` prints nothing), because a rebase drops one with its changes and without a message, also when the base did not move. When the base branch was rewritten, as after a rebase of the base PR's branch, that range also holds the old commits of the base. Then start it at the old base head, the base commit of item 7: `git log --merges <old base head>..<pushed head>`. When the PR's pushed commits contain a merge commit, ask before the rebase. Make this one question cover the rebase and the push that follows: say in it that the rebase drops the merge commit with its changes, and that a force push then replaces the pushed commits.
  6. When all three checks pass, or when the user allowed the rebase of a branch with a merge commit, write the pushed head in the decision log before the rebase, with the list of the commits that are not pushed yet, as above, and the user's answer when there is one. Never write this note when your local branch does not contain the pushed head.
  7. The base commit, the commit of the base that the branch stands on, is a second note in the decision log, also for a branch that is not on the remote. Write it when you create a stacked branch, and for any other branch before its first rebase. After each rebase onto the base, replace it with the commit of the base that you rebased onto. `<old base head>` is this noted commit, not the pushed head. When the log has no base commit, take the parent of the first commit that belongs to the PR itself, and ask when it is not clear which commit that is. Do not take it from `git merge-base`, which gives an older commit after the base was rewritten.
  8. A second rebase before the push keeps the note of item 6 and its list.
  9. A later session takes the notes from the log. When a branch that is on the remote was rebased and the log has no pushed head, ask.
- **The push after the rebase.** When the base moved, the rebase gives commits that are already pushed new hashes, and the remote refuses a plain push. This is the one force push that needs no word of the user, under these conditions. When the rebase gave no pushed commit a new hash, push plainly.
  - Fetch again directly before the push. When the branch on the remote is no longer at the pushed head that the decision log holds, somebody else pushed or moved it: do not push, tell the user and ask. Never replace the noted pushed head with the commit that this fetch shows, because the lease would then accept the loss of that commit.
  - Force-push without asking only when all of these are true. The author of the PR is the account that `gh` uses (compare `gh pr view <n> --json author` with `gh api user`). The three checks of "Before the rebase" passed, or the user allowed the rebase and the push in the question about a merge commit and the other two checks passed. The rebase kept each pushed commit of the PR (of a stacked PR, only its own commits) and its message: you changed a commit only where a conflict or a failed check on the new base needed it, and left one out only because the base already holds its change, or because it is a merge commit that the user allowed the rebase to drop. No open PR of another account uses the branch as its base. No rule of the repository or of the user, in the instruction files or in the request, forbids a force push or asks for a question before one. Otherwise ask before the push. Another open PR of the user's own account that uses the branch as its base (`gh pr list --repo <repository that holds the branch> --base <branch> --json number,author` lists such PRs) is no reason to ask. Push, and name that PR in the report, because it still stands on the replaced commits and needs a rebase of its own. This does not apply to the stacked PR of this flow, which you move yourself.
  - Name the branch and the noted pushed head in the command: `git push --force-with-lease=<branch>:<pushed head> <remote> HEAD:<branch>`. `<branch>` is the name of the PR's head branch on the remote, which can differ from the local name. Run the command with the rebased branch checked out. Git then refuses the push when somebody else pushed in between. A lease without a value does not protect against that after a fetch.
  - When the remote refuses this push, do not push again with another value or option. Find the cause, tell the user and ask.
- Re-review in proportion to the risk introduced by fixes. For simple local fixes, driver diff review and tests suffice. For material behavior changes, use a fresh independent reviewer focused on the changed parts. For expanded scope, architecture changes or cross-cutting effects requiring whole-PR review, run deep-review again at the updated PR head within the approved scope and budget. Do local re-review before push when possible; when the engine or gate requires a remote candidate, push or open the updated PR after local checks and publishing any required prior review, then finish the remote verification before declaring merge-ready. Validate follow-up changes against the original findings. Resolve any new required findings and repeat affected checks; use a targeted re-review rather than restarting the whole cycle when the risk is local.
- Complete all required final real-run gates and checks on the final candidate. A check run on an earlier candidate is sufficient only for inputs unaffected by later edits. See step 6 for gate rules.

## 9. Merge-ready, then merged only when asked

### Merge-ready

- Watch CI on every PR until each job ends. Report each PR's base, head, mergeable state and checks.
- Call a PR or stack merge-ready only when the user's merge approval is the sole remaining decision: the agreed definition of done is met, design approvals and review questions are resolved, findings have final dispositions, required local checks, gates and CI pass for the candidate, required review approvals and repository merge requirements are satisfied, PR descriptions match the changes, and there are no merge conflicts. An approved deferral is a disposition, not an unacknowledged failure. If CI is not configured, state that and give the alternative verification; absence of CI is not itself a failure. Report anything still blocking readiness rather than calling it merge-ready.
- When the PR has a conflict with its base, or the repository requires an up-to-date branch and the base moved, go back to the rebase of step 8 and continue from there.

### Merge

- Never merge without the user's word. A word with a condition is a word: on "merge when CI passes", merge once every job passes at the exact head and all other merge-ready conditions are satisfied. When asked, merge with the repository's method, from the top of the stack down:
  1. Merge the stacked PR into the base branch.
  2. Check that the merged tree equals the head that passed CI (`git diff <tested head> <new head>` is empty).
  3. Update the base PR's description.
  4. Wait for CI at the base PR's new head and recheck readiness, including any gates or approvals invalidated by the merge.
  5. Merge the base PR.
- Squash, or force-push, only when the user asks. The one exception is the push after the rebase of step 8, under its conditions.

### After merge

- Confirm that the PR was merged into the intended target and verify the merged result. Check linked issue status and close issues only as the repository's rules and the completed scope warrant. Safely fast-forward the local default branch when possible without disturbing local changes, another worktree or another writer; otherwise report what remains. Do not reset or overwrite local work.
- Clean up only when the user authorizes deletion.
  - Determine the actual merge target and method, including a stacked PR's immediate target. Verify the PR was merged, its approved changes are incorporated, and the branch has no additional unmerged commits. Use ancestry when meaningful and merge records or patch/tree comparison at the relevant merge point for squash or rebase, not just a diff against today's default branch. Verify no other PR or writer still depends on the branch and no worktree has unsaved changes. If safety is uncertain, leave it in place and explain why.
  - Remove only approved temporary worktrees, the `worktree-agent-*` worktrees of agents, and the worktrees and workers of LeapMux or Orca that this work created after checking they are no longer needed and have no unpreserved changes. Close the tabs of LeapMux as [references/leapmux.md](references/leapmux.md) says.
  - Leave the workspace the chat runs in, and say what it still holds.

## The reply

Write in the user's language. Lead with the PR links and their state. Say plainly what is verified, with counts, and what is not, with the reason. List every assumption, every cost spent, and every call the user still owns. List the defects of tools or of the engine found on the way, and offer to open an issue for each one.
