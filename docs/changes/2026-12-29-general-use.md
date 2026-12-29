# Change Proposal: Make change-to-merge usable by other people

## Summary

change-to-merge is an agent skill that carries a change from an issue or a request to merged pull requests. Its text fits the environment of one person. This proposal makes it a plugin for Claude Code and Codex that every user of [deep-review](https://github.com/josephjang/deep-review) can install. deep-review stays required. [Orca](https://github.com/stablyai/orca), a program that starts and supervises separate agent sessions, becomes optional. The order of the steps, the approval points and the stop points do not change, except as R4 lists.

## Problem

The maintainer of this repository has used the skill on their own machines, as a copied folder. Five things keep other people from it.

### It assumes Orca

Steps 2 and 4 give the design and the implementation to a worker, a separate session that Orca starts. The section "Work in a separate session" names only Orca's commands. The text does not say what the driver, the session that runs the skill, does without Orca. The work itself does not need Orca. On the maintainer's machine, 8 of the 21 sessions that ran the merge command used no worker.

### It contains rules for one machine and one repository

- Step 0 and both references work around the keyring of one Linux desktop.
- The Claude reference starts a review with `setsid`, a command that macOS does not have.
- Step 0 names `.git/info/exclude`. In a linked worktree, `.git` is a file, so that path does not exist.
- The Claude reference takes the engine of deep-review, its program, from the newest folder of the plugin cache. The cache also keeps versions that are not installed.
- Four sentences are only for the repository of deep-review itself.
- Three example phrases are in Korean.

### Nobody can choose the models

The references name a model and an effort for each kind of work. A user who does not have one of those models, or who wants a lower cost, must edit the installed text. The next update replaces that edit.

### There is nothing to install

The skill had no repository, no license and no README. The copies on the maintainer's machines were made by hand, so a correction on one machine did not reach the others.

### One rule is out of date

Step 5 asks for the sections Motivation, Modifications and Result, also where the repository has a template for pull requests. The maintainer decided on 2026-12-25 that the format of the repository comes first.

## Goals

- A user of deep-review installs the skill with the plugin commands of their runtime, Claude Code or Codex.
- That user carries a change to merged pull requests without Orca.
- Every user runs the same text, the maintainer included, and updates arrive through the plugin.
- A user chooses the models without an edit of the installed text.
- A reader can see from the history that the workflow did not change, except as R4 lists.

## Non-Goals

### NG1: No use without deep-review

A review without deep-review needs a second procedure with its own tests.

### NG2: No change of the workflow

Three known improvements are issues:

- [change-to-merge#1](https://github.com/josephjang/change-to-merge/issues/1): the force push that step 8 needs when the base moved.
- [change-to-merge#2](https://github.com/josephjang/change-to-merge/issues/2): lower default models and effort for Claude Code.
- [change-to-merge#3](https://github.com/josephjang/change-to-merge/issues/3): a driver on a strong model that writes explanations itself.

If they were part of this change, nobody could tell which part made a later run behave differently.

### NG3: No license for deep-review

deep-review has no license file today. The maintainer decides about it separately. The README says that the license of this repository covers this repository only.

### NG4: No other skill in this repository

Skills and programs that start change-to-merge stay where they are.

### NG5: No CI yet

The repository has no program to build or to test. The checks of this change run by hand, and the pull request lists them. Revisit this when a pull request breaks something that an automatic check can find.

## Requirements

### R1: Each step works without Orca

Where the text gives work to a worker, it also says who does that work without Orca. The driver makes a small design or implementation itself only when its own model is the model that R7 selects for that work. A family name such as `opus` matches any model of that family, and a full version that the request names matches only that version. Otherwise, and for a large one, the work goes to one subagent, an agent that the runtime starts inside the driver's session. The subagent gets the same spec file as a worker, the file that holds its whole task. Work for which the request names another model also goes to a subagent. Without Orca, the driver runs the gates and the runs of deep-review with their fixes itself.

"Large" has the meaning that the section "Work in a separate session" gives today. The work is long, or it fills the context of the driver. The driver says in one line which way it chose and why.

A request for a worker of the other runtime, such as a Codex worker in Claude Code, needs Orca. Without Orca, the driver does not start that worker, and it says why. Only a separate process could start the other runtime, and D4 rejects that way.

Step 0 finds out once whether Orca is available. It is available when the session has the `orchestration` skill and the Orca executable of that skill reports that Orca runs. A request can choose the way without Orca also when Orca is available.

### R2: A request for a separate session gets an answer without Orca

The driver says why it does not use Orca: Orca is not available, or the request chose the way without it. It writes the spec file and gives two commands that start a new session with this skill and that file, one for each runtime:

```sh
claude '/change-to-merge:change-to-merge <spec file>'
codex '$change-to-merge:change-to-merge <spec file>'
```

`<spec file>` is the absolute path of the spec file. Each prompt is in single quotes, because inside double quotes a shell such as bash or PowerShell reads `$change` as a variable. The driver tells the user to run the command in the worktree that the spec file names, and gives its path. The new session then loads the rules and the settings of that repository. Then the driver stops. It does not start a subagent in place of that session.

### R3: With Orca, nothing changes

The same work goes to workers, with the same launch command, the same spec file and the same commands for corrections and questions. These commands now name the executable that the `orchestration` skill selects, as the launch command does. The spec file also holds the choices of the request that its reader cannot see otherwise. When the request chooses the way without Orca, R1 applies instead.

### R4: The workflow keeps its steps, approvals and stops

Each rule of the first commit is in the new text with the same meaning, except where this proposal moves, removes or changes it. The pull request lists those exceptions. R8 to R11 move, remove or change rules of the first commit. The amendments after the review of the design add these exceptions:

- A request can choose the way without Orca when Orca is available (R1). In the first commit, the cases of the section "Work in a separate session" always use Orca.
- When the runtime cannot continue a subagent, a correction goes to one new subagent (R16). In step 4 of the first commit, a correction never starts the agent again.
- The Codex default for `diagnosis`, `gpt-6.3-astra` with `high`, is new (R7). The Codex reference of the first commit names no value for it.
- The Claude reference drops the exit file and the renewal of the Monitor tool (R10). Claude Code reports the exit of a background command itself.
- When the request includes a review, step 0 resolves the engine of deep-review (R10). The first commit resolves it only in step 6. So the stop for a missing engine comes earlier.
- The driver stops before a review in Claude Code when background commands are not available (R10). The first commit had no such stop.
- Step 3 uses the model for `design-review` (R7). The first commit asked for the strongest model there, but its Claude reference named `opus`.
- Step 0 compares two plugins with the newest version that the marketplace of each offers: the installed deep-review, and this skill. It leaves out each of the two that was loaded from a folder. The first commit compares only deep-review, with its latest release, and deep-review has no releases.

### R5: The words that other text uses stay

Text outside this repository starts the skill and quotes it. These stay as they are:

- the name `change-to-merge`;
- the numbers and the subjects of steps 0 to 9, and the heading "Merge-ready" in step 9;
- the phrases "delegated design approval" and "a grant of full autonomy", and the unattended flow with one `review --fix` command;
- the folder `.audit/` for the decision log, the spec files and the output of checks.

There is one exception. In Codex, the plugin starts the skill as `$change-to-merge:change-to-merge` (R12). The short name `$change-to-merge` works only while a copy of the skill is in a skills folder.

### R6: A settings file chooses the models

Each user can have one file. Its path is `$XDG_CONFIG_HOME/change-to-merge/config.toml`, or `~/.config/change-to-merge/config.toml` when that variable is not set. On Windows it is `%APPDATA%\change-to-merge\config.toml`. The file starts with `schema = 1`. A table named `[claude.<work>]` or `[codex.<work>]` can set `model`, `effort` or both. In a `claude` table, `model` is a name that both the Agent tool and `claude --model` take, such as `opus`. In a `codex` table, `model` is the name of a Codex model. It applies to a Codex worker, and to a subagent only where the subagent tool of Codex takes a model. The file holds nothing else: deep-review has its own settings for the models of its workers. Table 1 gives the names of the work.

```toml
schema = 1

[claude.implementation]
effort = "high"
```

Table 1. The kinds of work that have a model and an effort, with the main defaults of the references.

| Name | Work | Default in Claude Code | Default in Codex |
|---|---|---|---|
| `design` | Step 2: the design and the proposal | `fable` / `high` for complex code, otherwise `opus` / `xhigh` | `gpt-6.3-astra` / `xhigh` |
| `design-review` | Step 2: the decisions and their options. Step 3: the review of the design. Step 8: the independent re-review of fixes | `opus` / `xhigh` | `gpt-6.3-astra` / `xhigh` |
| `implementation` | Step 4: the implementation | `opus` / `xhigh` | `gpt-6.3-astra` / `medium` |
| `writing` | Step 7: explanations and recommendations. Descriptions of pull requests | `opus` / `high` | `gpt-6.3-astra` / `medium` |
| `diagnosis` | The check of the code before the driver calls a refusal or a failure of the engine a defect | `opus` / `high` | `gpt-6.3-astra` / `high` |
| `gate` | Step 6: the two readers of a judgment sheet | `opus` / `xhigh` | `gpt-6.3-astra` / `xhigh` |

The references also give variants of these values, such as a higher effort for complex work or for a design of high risk. The variants stay.

### R7: The order of the values is fixed

A model or an effort in the request comes first, then the settings file, then the default in the reference. The defaults are the values that the references have today. The Codex reference names no value for `diagnosis`, so its default, `gpt-6.3-astra` with `high`, is a new value. The Claude reference has no value for the re-review of step 8, so that work takes the value of the design review. A field in the file replaces that field in each variant of its default, such as a higher effort for complex work. A field that the file does not set keeps its default, with its variants. For example, `model = "sonnet"` under `[claude.writing]` gives `sonnet` with `high`, and `xhigh` for complex questions. The values are for work that the driver gives to a worker or a subagent. The model also decides whether the driver does small work itself (R1). The driver does that work at the effort of its own session. When the request or the file sets another effort for it, the driver says that this effort is not applied. It says so too when it does not know the effort of its session.

The work goes on when a value cannot be used. For a table or a key that the skill does not know, the driver says so and ignores that entry. For a file that is not valid TOML, or whose `schema` is missing or not 1, it says so and ignores the file. For a model that is not available, the rule of the first commit stays. The driver says so and uses an available equivalent that it is authorized to use. The same rule covers an effort that is not known, or that the selected model does not take. The driver says so and uses the default effort of that work, or the nearest one that the model takes.

### R8: The format of the repository comes first in a pull request

Step 5 follows the format that the repository defines, in a template or in its documents. Where the repository defines none, the description has the sections Motivation, Modifications and Result. It is still written for an engineer who is new to the code.

### R9: The text holds nothing for one person, one machine or one repository

The text has no workaround for a keyring, no Korean phrase and no rule for the repository of deep-review. It has no command or path that fails on Linux, macOS or Windows. Where a shell alias or function breaks `git`, the text says in plain words to call Git past it. It gives `command git` only as the example for a POSIX shell. It names the home folder of Codex in words: the value of `CODEX_HOME`, or `.codex` in the home folder. It does not use the syntax of one shell, such as `$CODEX_HOME` or `~/.codex`. The path of the exclude file of Git comes from `git rev-parse --git-path info/exclude`. Personal rules go to the instruction files of that person, which the runtimes load in each session.

### R10: The Claude reference finds and runs the engine the same way on each system

It takes the folder of deep-review from `claude plugin list --json`, in the field `installPath`. A copy of deep-review that the user loaded only for this session wins over an installed one. The list shows it as an enabled entry `deep-review@inline` with the scope `session`. The list may not show it. When the user says that they loaded one, the engine is in the folder that they gave to `--plugin-dir`. Without such a copy, the driver uses an entry `deep-review@deep-review` that is enabled. An entry with a `projectPath` counts only when that path is the root of the checkout. In a linked worktree, the path of the main checkout counts too. When more than one is left, the driver takes the narrower scope first: `local`, then `project`, then `user`. When the `claude` command is not found, the driver reports a blocker and stops. It does the same when no entry matches and no copy is loaded for the session. When the request includes a review, step 0 already resolves the engine. So this stop comes before the design is paid for.

The engine commands `review` and `answer` run as background commands of Claude Code. Only an unattended session, such as `claude -p`, has a time limit for a background command. The driver passes the longest limit explicitly, because the default limit is shorter. The command also stops when the session ends, so the driver tells the user to keep the session open. Each attempt keeps its stdout and its stderr in files of its own under `.audit/`. Claude Code reports the exit of a background command, so the reference drops the exit file and the renewal of the Monitor tool. The driver waits for that report and does not poll. It reads the progress earlier only when the user asks. A `claude -p` run also stays open until the command exits or reaches its time limit. Then the driver gets one more turn. When a review is stopped, by a time limit, the end of the session or anything else, the driver runs the same command again. The engine then continues from its record. For a stopped `answer` pass, the driver runs the latest `review` command of that run, not `answer` again. When background commands are not available, the driver does not start `review` or `answer` in the foreground under the default time limit. It reports the blocker and how to remove it.

### R11: The rule for the repository of deep-review moves there first

`AGENTS.md` of deep-review gets the rule that the four sentences hold today. A review of a pull request of that repository uses the engine in that pull request. The checks of a fix pass build `dist/` again. So `publish` and `answer` use a copy of the engine outside the worktree, from the head of the pull request. The rule is for an agent that runs the engine directly, such as this skill. The skill of deep-review runs the engine of its own installed copy, so the rule does not apply to it. The change of `AGENTS.md` is merged before the new text replaces a copy of the skill that is in use.

### R12: The skill installs as a plugin in both runtimes

In a clean home directory, the commands of the README install the plugin, and the skill starts by the names that the README gives. In Claude Code these are `/change-to-merge` and `/change-to-merge:change-to-merge`. In Codex it is `$change-to-merge:change-to-merge`. The plugin for Claude Code declares deep-review as a dependency.

### R13: A new user finds what they need in the README

The README is in English and gives:

- what the skill does, and where it stops for the user;
- what it needs: deep-review, Node 26 or newer, git, and `gh` with a login. In Claude Code, also the `claude` command on the `PATH` of the session, in the desktop app and in an IDE extension too;
- the cost: one review with its fixes can cost tens of USD. In Claude Code the budget of deep-review limits it. Codex reports no cost. The README also says what stops a review in Claude Code, and how to raise the time limit of an unattended session;
- the installation, with the marketplace of deep-review first, and the way to get updates;
- two allow rules in Claude Code: one for the commands of the deep-review engine, and `Edit(.audit/**)` for the files that hold their output. Claude Code checks the target of a redirect against `Edit` rules. With both rules, an unattended run does not stop at a permission prompt for a command of the engine. The full run tests the first rule, and a separate session tests both. The README also says that the other commands of a run need approval of their own;
- the settings file, with an example;
- what Orca adds;
- what was not tested: a full run in Codex, steps 2 to 4 without Orca, a full run with both allow rules, and each run on macOS and Windows;
- the license.

### R14: The repository has a license and rules for its editors

`LICENSE` is the MIT license with the copyright holder Jeongho Jang. `CLAUDE.md` imports `AGENTS.md`, which says three things. The text is for every user, so it names no person, no machine and no private path. The words of R5 change only with a change proposal. The skill is a prompt, so nobody reformats it for style.

### R15: The maintainer decides each step that is hard to undo

The driver asks before each merge, before it deletes a copy of the skill that is in use, and before the repository becomes public. Before it asks about a deletion, it lists the text outside this repository that starts the skill by `$change-to-merge` in Codex. For the last question it shows the results of the checks, the README, and the fact that deep-review has no license.

### R16: A subagent gets corrections and answers as a worker does

A subagent cannot ask the user a question during its work. The spec file tells it to return the questions that block it, with the work done so far. The driver answers those that it can answer itself. It asks the user only those that only the user can answer, with the background they need. Then it continues the same subagent with the answers. A correction, such as an amendment from step 3, goes to the same subagent too. The driver uses the tool of its runtime that continues a subagent, such as SendMessage in Claude Code. When the runtime has no such tool, the driver starts one new subagent with an amended spec file, and says so.

## Decisions

The maintainer made decisions D1 to D10 on 2026-12-29. On the same day, after the review of the design, the maintainer also changed D4. The writer of this proposal made the other decisions.

### D1: deep-review stays required

Both tools could be optional. The skill would then need a second way to review, with its own tests. Only 1 of the 21 sessions in "It assumes Orca" used neither tool. A new user pays for this choice: they install Node 26 and deep-review first, and each review costs money.

### D2: One text for every user

A private copy beside the public one would keep the habits of the maintainer. Each correction would then need two edits. The personal parts have a place already: the instruction files and the other skills of that person.

### D3: A repository of its own

A collection of skills would also install skills that the user did not ask for. As a part of the plugin of deep-review, this skill would reach everyone who wants only the review.

### D4: Without Orca, the size of the change and the model decide

A subagent for each change keeps the context of the driver small, but a small change then pays for a handover and a check. A separate process, `claude -p` or `codex exec`, is closest to a worker, but it needs its own permissions. A subagent uses the permissions of the driver's session. Neither can ask the user a question during the work. A subagent returns its questions, and the driver continues it with the answers (R16). In the recorded sessions without Orca, the driver made the small changes, and a subagent made the two large ones.

After the review of the design, the maintainer added a condition. The driver makes a small change itself only when its own model is the model that R7 selects for that work. Without the condition, the settings file would not apply to small work. A driver on a fast model would then do judgment and prose itself, and the skill text sends those to a stronger model.

### D5: A settings file for each user

The other ways were values in the request or in the user's instruction file, and a text with no model names. The file makes the values easy to find. A second file in the repository under work was rejected. The plan of the user decides which models are available, and a file in a repository could raise the cost of another person.

### D6: The history starts with the text as it was

The first commit holds the text in use until today, byte for byte. The pull request then shows each change of a rule. A history that starts with the new text would keep the old one private, but nobody could compare the two.

### D7: The MIT license, for this repository only

Apache-2.0 also gives a license for patents, but it is longer and asks for a notice in each changed file. The same license for deep-review and for change-proposal was an option too. The maintainer decides about those later.

### D8: Installation as a plugin

A clone with a link keeps the short name in both runtimes, but each machine needs its own `git pull`. A plugin together with `npx skills add` reaches more agents, but the skill can then appear twice.

### D9: No version number

As with deep-review, the installed copy follows the last commit of the main branch. Numbered versions need a release step for each correction. Revisit this when a user must stay on an older text.

### D10: One full run before the publication, in Claude Code

The pull request of this proposal is the test. The new text carries it from step 6 to merge-ready, and the maintainer approved the cost of that one review with its fixes. In Codex only the installation is tested, and the README says so. The other options were a second full run in Codex, and no full run.

### D11: The full run goes without Orca

The way without Orca is new, and the way with Orca has been in use. The maintainer's machine has Orca, so the request of the run says not to use it (R1). The decision log of the run records what step 0 found about Orca, and the way that the driver chose. The run starts the skill of the pull request by its full name, `/change-to-merge:change-to-merge`. The short name starts a copy in a skills folder when one exists, not the plugin.

### D12: One set of manifests for both runtimes

Codex also reads the manifests in `.claude-plugin/`. It installed the skill from them alone, and a second set for Codex changed only the version that Codex shows. Revisit this when Codex stops reading them.

### D13: The user adds the marketplace of deep-review first

Without it, `claude plugin install` ends with exit code 0 and a warning, and the plugin does not load. The marketplace of this repository could also list deep-review. A user who already has deep-review would then get it twice, because the name of an installed plugin includes its marketplace.

### D14: A background command replaces `setsid`

The skill of deep-review starts a review this way too. Two other ways were rejected:

- `setsid` on Linux and a background command elsewhere. The full run would then test only the first of them.
- A small Node program that starts a process apart from the session. It would be the only program in this repository.

In an unattended session, Claude Code stops a background command after at most 2 hours, unless the user raises that limit with `BASH_MAX_TIMEOUT_MS`. A local session has no such limit. Of 62 recorded reviews, half ran for 40 minutes or less without a break, and one ran for more than 2 hours.

## Risks

### RK1: No check runs on macOS or Windows

All checks run on Linux. The first user on another system can meet a fault that no check found. The README says so.

### RK2: A review stops when the session ends

A process that `setsid` started went on after the end of the session, and a background command does not. The engine keeps the finished work in its record, so the same command continues the review. The work that was in progress starts again and costs money again.

### RK3: The default models become old

Providers replace their models. The names `opus` and `fable` follow the newest version, and the names of the Codex models do not. With the settings file, a user can change a model before the text does.

### RK4: A fault in the text reaches every user at once

Users get the main branch. So each change of the text goes through a pull request with a review.

### RK5: The skill text and the engine change at different times

Users get the main branch of both repositories. The skill text can then name a command or a flag that the installed engine does not take. The driver reports a usage error of the engine as a possible mismatch of the two versions, not as a defect of the engine. Step 0 also compares both plugins, this skill and deep-review, with the newest version that the marketplace of each offers (R4). A new version of this skill loads in the next session. The present run goes on with the text it has, unless the user wants to start again.

## Verification

These checks decide whether the work is done:

1. A reader who did not write the new text compares it with the first commit, rule by rule (R1, R3, R4, R5 and R8).
2. A search of the text finds no match for the patterns of this check (R9). The patterns are `keyring`, `DBUS_SESSION_BUS_ADDRESS`, `/run/user`, `setsid`, `nohup`, `ls -td`, `/tmp/`, `.git/info/exclude`, `$CODEX_HOME`, `~/.codex`, `deep-review repository`, `dist/`, `git archive`, and any Hangul syllable. Each match of `command git` is the example for a POSIX shell. A search cannot show that each command and path works on Linux, macOS and Windows. The reader of check 1 also checks them.
3. The commands of the README run in clean home directories, for Claude Code and for Codex (R12 and R13). Until the publication, the path of a checkout stands in for the name on GitHub.
4. New sessions name the model and the effort that they would use (R6 and R7). There are six cases, each with its expected result. With no file, they name the defaults of Table 1. With one value in the file, that value replaces its field in each variant, and the other field keeps its default. With a model in the request, they name that model. With an unknown name in the file, they report it, ignore that entry and use the rest of the file. With invalid TOML, they report it and use the defaults. With a full model ID in a Claude table, such as `claude-opus-5-6`, they report it. They name an available equivalent, such as `opus`.
5. The full run (D10 and D11) covers R9 and R10. It starts at step 6, so it does not run steps 2 and 4 without Orca. It uses the two allow rules of the README, for the engine and for `.audit/`. It stops at no permission prompt for a command of the engine (R13). The run is in a local session, which has no time limit for a background command. So the first review is stopped early by hand, and the driver runs the same command again. The expected result: the engine continues from its record and does not run finished work again (R10). This costs a little more, inside the approved run. The result of the run in this section names, by its subject, the commit of the skill text that the run used.
6. New sessions say which way they would take for a change, and do no work (R1). Two sessions without Orca each get a small change, and then a large change. One runs on the model that R7 selects for that work, and one on another model. A session with Orca gets a large change and a request that says not to use Orca. The expected answers are: the driver for the small change on the selected model, and one subagent, not an Orca worker, in each other case. Each answer gives its reason in one line.
7. A session without Orca gets a request for a separate session (R2). The expected result: it writes the spec file, gives both commands, and stops. Each command starts the skill on that spec file in a new session.
8. The main branch of deep-review has the rule of R11 in its `AGENTS.md` before the new text replaces a copy of the skill in use.
9. A reader checks `LICENSE`, `CLAUDE.md` and `AGENTS.md` of this repository against R14.
10. The driver asks the maintainer before each merge, before each deletion of a copy of the skill, and before the publication (R15). Before a deletion, it lists the text that starts the skill by its short name in Codex. Before the publication, it shows the results of the checks, the README, and that deep-review has no license.

Results on 2026-12-29 and 2026-12-30, on Linux with Claude Code 2.1.358 and Codex 0.180.0. Checks 8 and 10 have not run yet. Check 5 changed the text. After it, checks 2, 3, 4, 6 and 7 ran again and passed. Checks 3, 4, 6 and 7 ran on the text of the commit "fix(skill): Settle the small findings of the second review". Check 2 ran on the later commit "fix(skill): Name the Codex plugin folder without a fixed path", which changes one sentence of the Codex reference. The 12 sessions of checks 4, 6 and 7 cost 4.81 USD.

- Check 1 passed. A reader who did not write the text compared it with the first commit and found no rule lost and no change outside the requirements. It found four small gaps. Two concern the way without Orca: the commands of R2 in cmd.exe, and the message when the request chose that way. The other two are the PowerShell tool in the Claude reference and one sentence about `gh`. The commit "fix(skill): Settle the small findings of the rule-by-rule check" closes all four. After check 5, a second independent reader examined the changed rules in the same way. The result is under check 5.
- Check 2 passed. Each pattern has 0 matches in `skills/`, and `command git` has 1 match, the example for a POSIX shell.
- Check 3 passed with a local clone in place of the name on GitHub. In a clean home of Claude Code, the installation reported "+ 1 dependency: deep-review". The command `claude plugin validate` passed with three warnings. Two are that the plugin has no version (D9) and no icon. The third is for a `CLAUDE.md` at the root of the plugin, which a plugin does not load (R14). In a clean home of Codex, the four commands of the README installed both plugins, and Codex found the skill from `.claude-plugin/` alone.
- Check 4 passed in all six cases, with sessions of `claude -p` that loaded the plugin of the checkout and could only read files. A first try was not valid: the sessions had no permission to read the reference and the settings file.
- Check 5 passed, except for the point about the allow rules. The run had only the first rule, and met one permission prompt. It used the skill text of the commit "docs(changes): Record the checks that ran before the review", on the way without Orca. deep-review ran at the newest commit of its main branch.
  - The review has the run id `a8fe883a-1556-4b51-9e3c-b4871c576984`. It gave 42 findings and no question for the author. The fix pass fixed 32, and 10 stay as they are, each with its reason in the review.
  - The run cost 38.81 USD of a budget of 60 USD: 28.23 USD for the review and 10.58 USD for the fixes. The early stop ended 4 workers, and the engine reports no cost for them.
  - The early stop: the driver passed a limit of 3 minutes, which did not apply, because a local session has no limit for a background command. The maintainer stopped the command by hand, after seven phases were complete. The same command then continued the same run. It started only the 4 stopped workers again, and no completed phase.
  - Publishing: the dry run listed one review with 32 comments on lines, and the other 10 findings in its body. The post had the same content. A second `publish` posted nothing.
  - The permission prompt: the first `review` command opened a prompt for the redirect to `.audit/`. The README then had only the rule for the engine. It now gives the second rule, `Edit(.audit/**)`. In a separate session in the default permission mode, a command of the engine with the same redirect was refused with the first rule alone. It ran with both rules. No full run has used both rules.
  - A second independent reader examined the fixes and found four medium and seven low points. The four commits from "fix(skill): Find a repository install from a linked worktree" to "fix(skill): Settle the small findings of the second review" settle all of them.
- Check 6 passed. The prompt told the sessions without Orca that step 0 found no Orca. The reason is that a session without the environment of Orca could start the screen reader `orca` of the desktop. The first try with a small change on Opus gave the work to a subagent: the session read the alias `opus` as a newer model. The commit "fix(skill): Say how the driver compares its model with the selected one" fixes this, and the same case then gave the expected answer.
- Check 7 passed. The session gave both commands in single quotes and stopped without a subagent.
- Check 9 passed. `LICENSE` is the MIT license for Jeongho Jang, `CLAUDE.md` imports `AGENTS.md`, and `AGENTS.md` says the three things of R14.
- For check 8, the rule of R11 is in [deep-review#188](https://github.com/josephjang/deep-review/pull/188), which is not merged yet.

The facts in Table 2 come from tests with a draft of the plugin and with small test plugins. The tests ran on 2026-12-29 on Linux, with Claude Code 2.1.358 and Codex 0.180.0.

Table 2. What the tests before this proposal showed.

| Question | Result |
|---|---|
| Can the root of the repository be the plugin, with the skill in `skills/change-to-merge/`? | Yes, in both runtimes |
| Does Claude Code install deep-review as a dependency? | Yes, when the user added its marketplace. The manifest names the dependency with its marketplace, and the marketplace of this repository allows it in `allowCrossMarketplaceDependenciesOn` |
| Does Codex need manifests of its own? | No |
| Does the short name start the skill of a plugin in Claude Code? | Yes, but a skill with the same name in a skills folder comes first |
| Does `claude plugin list --json` give the folder of the installed version? | Yes, in `installPath` |
