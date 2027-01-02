# change-to-merge

change-to-merge is an agent skill for Claude Code and Codex. It carries a change in any repository from an issue or a request to merged pull requests. On the way, it writes a design or a change proposal and has it reviewed. It implements the change and opens the pull request. It has [deep-review](https://github.com/josephjang/deep-review) review the pull request and fix what it finds. Then it makes the pull requests ready to merge.

The skill is a prompt. The session that runs it is the driver: it runs the commands, watches them, and checks each result. Work that needs judgment or prose goes to a stronger model, as a subagent. When [LeapMux](https://github.com/leapmux/leapmux) or [Orca](https://github.com/stablyai/orca) can start a worker from your session, that work can also go to a worker in a separate session.

## What it does

The skill has ten steps. It starts at the first step that is not complete. So you can also ask for only a part, such as a review of an open pull request.

0. Probe the environment once.
1. Frame the change: name it, learn the conventions of the repository, and state the definition of done.
2. Design: write a change proposal or a design before the code, when the repository asks for one or the change alters behavior.
3. Review the design before the code lands.
4. Implement.
5. Open the pull request.
6. Review the pull request with deep-review.
7. Answer the questions of the review.
8. Land the fixes, on the branch of the pull request or as a stacked pull request.
9. Make the pull requests merge-ready, then merge them only when you ask.

The skill goes on from step to step without a wait. It stops for you at each decision that you own:

- a material design choice, and the final approval of an important design;
- a question of the review;
- a cost that you have not approved;
- a merge, a force push or a deletion, with one exception.

The exception is the push after a rebase in step 8. When the base branch moved, the skill rebases the branch of your pull request, and only a force push can then update it. The skill makes this push without a question only when the conditions of step 8 are true. It asks when the pull request is from another account than the one that `gh` uses. It asks when the pushed commits contain a merge commit, for example because you merged `main` into the branch. It asks when the remote branch has a commit that the local branch does not have. Then somebody else pushed, or the local branch was rewritten after the push. It asks when somebody moved the remote branch back or rewrote it since the last push or the review. It asks when the branch is already rebased and the record of the last push is missing. It asks when an open pull request of another account is based on the branch. It asks when a rule of the repository or of your instructions forbids the push or requires a question. It also asks when Git refuses the push, for example because somebody else pushed in between. To keep the question, use your request or your instruction files. Say there that the skill must ask before a force push, or must not make one.

The skill keeps its decision log and its working files in the folder `.audit/` of the repository, and excludes that folder from Git.

## What it needs

- [deep-review](https://github.com/josephjang/deep-review), installed as a plugin of the same runtime. The skill does not review a pull request without it.
- Node 26 or newer, which the engine of deep-review runs on.
- git.
- `gh`, the GitHub command, with a login (`gh auth login`).
- Claude Code or Codex. In Claude Code, the `claude` command must be on the `PATH` of the session, because the skill and deep-review run it. This also applies in the desktop app and in an IDE extension, which may not add the command.

## What it costs

One review with its fixes can cost tens of USD. In Claude Code, the run budget of deep-review limits the cost of a review; `config show` of deep-review prints the budget before the run. Codex reports no cost, so a run in Codex has no budget. The skill states the expected cost and asks before a cost that you have not approved. The subagents and workers of the skill add the cost of their own models.

In Claude Code, a review stops when you close the session, so keep the session open while a review runs. The same request continues a stopped review. You pay again only for the work that was in progress. An unattended session, or one that runs through the Agent SDK, also stops a review after at most 2 hours. Examples are `claude -p` and a session in a LeapMux tab. For a run that can take longer, set the environment variable `BASH_MAX_TIMEOUT_MS`, in milliseconds, before you start the session. For a LeapMux tab, set it in the startup file of your shell, such as `~/.zshrc`. Then open a new tab, or restart the agent in its tab. LeapMux starts the agent itself, so the agent does not get a variable that you set only in a terminal.

## Installation

Add the marketplace of deep-review first. The plugin needs deep-review. Without that marketplace, the installation in Claude Code ends with exit code 0 and a warning, and the plugin does not load.

### Claude Code

At a terminal:

```sh
claude plugin marketplace add josephjang/deep-review
claude plugin marketplace add josephjang/change-to-merge
claude plugin install change-to-merge@change-to-merge
```

The plugin declares deep-review as a dependency, so the last command also installs deep-review when it is not installed. In a session, the same commands start with `/plugin`, such as `/plugin marketplace add josephjang/deep-review`.

Start the skill with `/change-to-merge` or `/change-to-merge:change-to-merge`, followed by your request. When a skills folder also holds a skill named `change-to-merge`, the short name starts that skill, not the plugin. Use the full name then.

### Codex

At a terminal:

```sh
codex plugin marketplace add josephjang/deep-review
codex plugin add deep-review@deep-review
codex plugin marketplace add josephjang/change-to-merge
codex plugin add change-to-merge@change-to-merge
```

Codex does not install a dependency, so install deep-review yourself, as above. Start the skill with `$change-to-merge:change-to-merge`, followed by your request. Codex puts the name of a plugin before the name of each of its skills.

### Updates

The plugin has no version number. Each commit on the main branch is a new version.

In Claude Code, a marketplace that you add does not update itself by default. To get the newest commit of both plugins:

```sh
claude plugin marketplace update deep-review
claude plugin update deep-review@deep-review
claude plugin marketplace update change-to-merge
claude plugin update change-to-merge@change-to-merge
```

The new version loads in your next session, or after `/reload-plugins`. You can also turn on the automatic update of each marketplace under Marketplaces in `/plugin`.

In Codex, `codex plugin marketplace upgrade change-to-merge` and `codex plugin marketplace upgrade deep-review` get the newest commit. Codex can also get the newest commit by itself when a session starts; the README of deep-review describes how.

## Allow rules for the engine

The skill runs the engine of deep-review with Node, for example `node <engine> review --runtime claude --pr 12`. In the default permission mode, Claude Code asks before each command that no rule allows, except for some commands that only read, such as `ls`. An unattended run stops at the first such question. The two allow rules below, in `~/.claude/settings.json`, cover only the commands of the engine and the files in `.audit/`.

An unattended run also needs approval for its other commands. Examples are `claude plugin list`, `claude plugin marketplace update`, `gh`, `git push`, `leapmux` and the checks of the repository. Some of them run before the first command of the engine. Allow them with rules of your own, or choose a permission mode for the run. When the base branch moved, the run also needs approval for `git push --force-with-lease=<branch>:<commit> <remote> HEAD:<branch>`. A rule that allows every `git push` also allows each force push. A rule that allows every `leapmux agent` command also allows `leapmux agent approve`, and `leapmux agent answer`, which can also approve a permission request.

A worker in LeapMux does not get the permission mode of your session, or the rules that you gave only to that session. It has the permissions that you set in LeapMux. A Claude Code worker also reads the allow rules in your settings files. A Codex worker does not read them. When the worker still asks for a permission, an unattended run waits until somebody answers in the tab of the worker. So decide before such a run: set the permissions in LeapMux with `leapmux agent defaults`, or ask for no worker program. "With a worker program and without" says more about these permissions.

The first rule allows the commands of the engine. To write it, run `claude plugin list --json`. Take the `installPath` of `deep-review@deep-review`, with forward slashes. Replace its last folder, the version, with `*`, and add `/engine/main.mjs *`. Copy the second rule as it is. For example:

```json
{
  "permissions": {
    "allow": [
      "Bash(node /home/you/.claude/plugins/cache/deep-review/deep-review/*/engine/main.mjs *)",
      "Edit(.audit/**)"
    ]
  }
}
```

The second rule is necessary because the skill writes the output of the engine to files in `.audit/`. Claude Code checks the target of a redirect against the `Edit` rules, not against the `Bash` rule. The relative path counts from the current directory. So one rule serves each repository, when you start the session at the root of the repository.

The `*` in place of the version keeps the first rule valid after each update of deep-review. The skill writes the path of the engine with forward slashes, so the rule matches it. The skill puts the path in double quotes when it holds a space or another character that the shell reads specially. Examples are an apostrophe, a parenthesis and `&`. Then put the path in double quotes in the rule too. The rule is a JSON string, so write each quote inside it as `\"`:

```json
"Bash(node \"C:/Users/John Smith/.claude/plugins/cache/deep-review/deep-review/*/engine/main.mjs\" *)"
```

On Windows with the PowerShell tool, write the first rule as `PowerShell(...)`.

The first rule allows each command of the engine. Some of them run what they name, such as `--check <kind>=<command>`, which runs a check command.

## Choosing the models

The skill gives each kind of work a default model and effort. The references in `skills/change-to-merge/references/` list them. To choose others, write a settings file:

- on Linux and macOS: `~/.config/change-to-merge/config.toml`, or `change-to-merge/config.toml` in `$XDG_CONFIG_HOME` when you set that variable;
- on Windows: `%APPDATA%\change-to-merge\config.toml`.

```toml
schema = 1

[claude.implementation]
effort = "high"

[claude.writing]
model = "sonnet"
```

A table `[claude.<work>]` or `[codex.<work>]` sets `model`, `effort`, or both, for one kind of work:

| Name | Work |
|---|---|
| `design` | The design and the proposal (step 2) |
| `design-review` | The decisions and their options (step 2), the review of the design (step 3), the re-review of fixes (step 8) |
| `implementation` | The implementation (step 4) |
| `writing` | Explanations and recommendations (step 7), and the descriptions of pull requests |
| `diagnosis` | The check of the code before the driver calls a refusal or a failure of the engine a defect |
| `gate` | The two readers of a judgment sheet (step 6) |

In a `claude` table, `model` is a name that the Agent tool and `claude --model` both take, such as `opus` or `sonnet`. In a `codex` table, it is the name of a Codex model. That model reaches a Codex worker, and it reaches a subagent only when the subagent tool of the Codex session takes a model. Otherwise the subagent runs on the model of your session. A model or an effort in your request comes first, then the file, then the default. A field that the file does not set keeps its default. An effort does not apply to small work that the driver does itself; see "With a worker program and without". The models of the workers of deep-review are not in this file; deep-review has its own settings.

## With a worker program and without

A worker is an agent in a separate session, with its own context and model, which you can watch and interrupt. A worker program starts and supervises workers. The skill knows two, [LeapMux](https://github.com/leapmux/leapmux) and [Orca](https://github.com/stablyai/orca), and does not need either of them.

The skill takes the first of these ways that is possible:

1. the way that your request names;
2. LeapMux, when your session runs in a LeapMux tab;
3. Orca, when it can start a worker from your session;
4. no worker program.

A request such as "do not use Orca" excludes only that program. To exclude both, ask for no worker program. When a worker cannot be started later in the run, the skill takes the next way and tells you why.

With a worker program, the skill gives the design and the implementation to a worker. When you ask for it, a worker can also be of the other runtime, such as a Codex worker for a driver in Claude Code. You can ask for a separate session, and the skill sends corrections and questions through the worker program.

In LeapMux, each worker runs in a tab below the tab of the driver. It has the permissions that you set in LeapMux for agents that another agent opens. When you started your session by hand in a LeapMux terminal tab, it has the permissions for new tabs instead. When it asks for a permission, or waits for the approval of a plan, you answer in its tab. The driver does not answer in your place: it tells you once what waits and in which tab. When you close the tab of the driver, LeapMux also closes the tabs of its workers, and their work stops.

Without a worker program, the driver makes a small design or implementation itself when its own model is the model for that work. It then works at the effort of your session. When your request or the settings file sets another effort for that work, the driver says that it does not apply it. In each other case, one subagent in the same session makes the design or the implementation. The driver runs the reviews and the gates itself. When you ask for a separate session, the skill writes the task to a file. It also gives you a command for each runtime. Each command starts a new session on that file.

## What was not tested

All checks ran on Linux. These were not tested:

- a full run in Codex: only the installation was tested;
- steps 2 to 4 without a worker program;
- a driver in Codex with LeapMux;
- a Codex worker in LeapMux that finishes its work: one was started and then reached its usage limit;
- a LeapMux worker that goes on after a usage limit;
- a LeapMux worker that goes on after the session of the driver ended;
- a full run with both allow rules: a short session tested them together;
- each run on macOS and on Windows.

## License

The MIT license in [LICENSE](LICENSE) covers this repository only. It does not cover deep-review or any other program that the skill runs.
