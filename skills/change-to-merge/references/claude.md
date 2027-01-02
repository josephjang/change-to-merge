# Claude Code runtime

Read this reference when the driver is Claude Code. It supplements the shared steps in SKILL.md.

## Delegation and models

| Name | Work | Tool | Model / effort |
| --- | --- | --- | --- |
| `design` | Step 2 design and proposal | Claude worker; without a worker program, see SKILL.md | `fable` / `high` (complex code design), or `opus` / `xhigh` (general or document-focused design); reserve `fable` / `max` for explicit highest-risk designs |
| `design-review` | Step 2 decisions, step 3 design review, step 8 re-review of fixes | read-only Agent | `opus` / `xhigh` (or `opus` / `max` or `fable` / `high` for high-risk designs) |
| `implementation` | Step 4 implementation | Claude worker; without a worker program, see SKILL.md | `opus` / `xhigh` |
| `writing` | Step 7 questions, PR descriptions | Agent | `opus` / `high` (`xhigh` for complex review questions) |
| `diagnosis` | Engine refusal/failure diagnosis | read-only Agent | `opus` / `high` (`xhigh` for complex code-path tracing) |
| `gate` | Gate judgment sheet | two independent read-only Agents | `opus` / `xhigh` |

The column Name gives the name of the work in the settings file (SKILL.md).

Use the Agent tool's `model` and `effort` fields; keep reviewers read-only.
Use AskUserQuestion for decisions, one self-contained question per item.
Continue an Agent with SendMessage, by its ID or name, to give it answers and corrections.
The user's explicit model and effort override these defaults.

For a LeapMux worker, use [references/leapmux.md](leapmux.md), with the provider `claude-code`.

For an Orca worker, load the `orchestration` skill and use its version-matched guide and selected executable. The usual launch, with `ORCA` replaced by that executable, is:

```sh
ORCA orchestration worker-start --environment local --agent claude --model <id> --effort <level> --worktree current --spec-file .audit/<task>.md --task-title "<title>"
```

If the user requests a Codex worker, use that worker's runtime reference for its model and agent selection, retaining the shared spec requirements.

## Environment and deep-review

- For a new Claude review, use `--runtime claude`. Resolve the engine from `claude plugin list --json`. A copy of deep-review that the user loaded for this session only, such as with `--plugin-dir`, wins over an installed one: take the `installPath` of the enabled entry `deep-review@inline` with scope `session`. A separate `claude plugin list` may not show that copy. When the user says that they loaded one, take the folder that they gave to `--plugin-dir`, and ask for it when you do not know it. Without a session copy, take the `installPath` of an entry `deep-review@deep-review` that is enabled. An entry with a `projectPath` counts only when that path is the root of this checkout or, in a linked worktree, of its main checkout (the first entry of `git worktree list`); skip the entries of other repositories, also when they show as enabled. When more than one is left, take the narrower scope first: `local`, then `project`, then `user`. The engine is `engine/main.mjs` in that folder. Write its path with forward slashes, in double quotes only when it holds a space or another character that the shell reads specially, such as an apostrophe, a parenthesis or `&`, so that the user's allow rule for the engine matches it. When the `claude` command is not found, or no entry matches and no session copy is loaded, report a blocker and stop. Respect an existing run's original engine and runtime.
- For the comparison of step 0, run `claude plugin marketplace update deep-review` first, and `claude plugin marketplace update change-to-merge` when this skill is installed as a plugin. This refreshes the marketplace and does not change the installed plugin. Then compare the `version` of the plugin in `claude plugin list --json`, which is a short commit hash, with the commit of the refreshed marketplace: `git rev-parse HEAD` in the `installLocation` that `claude plugin marketplace list --json` gives.
- Report the engine's scope, budget, and actual spend; obtain any needed approval under the shared workflow.

## Long-running commands

Run the engine commands `review` and `answer`, and the wait for a LeapMux worker, as background commands of the Bash tool, or of the PowerShell tool when the session runs commands with it. When the description of that tool states a time limit for a background command, pass the longest `timeout` explicitly. This is so in an unattended session or one that runs through the Agent SDK, such as `claude -p` or a LeapMux tab: the limit is 30 minutes or less by default, and at most 2 hours, or `BASH_MAX_TIMEOUT_MS` when that is longer. A session whose tool states no such limit has none. In each session, the command stops when the session ends, so tell the user to keep the session open while a review runs. Keep the stdout and the stderr of each attempt in files of its own under `.audit/`. Example for a review, after creating the output directory (substitute the concrete engine, PR, runtime, approved flags and attempt number):

```sh
node <engine> review --runtime claude --pr <n> [--fix] > .audit/gate/review-1.stdout 2> .audit/gate/review-1.stderr
```

Claude Code reports the exit of a background command, with its exit code. Wait for that notice and do not poll. Read the two files after the exit; read the phase lines and failures in the stderr file earlier only when the user asks how far the review is. A `claude -p` run also stays open after the end of the turn until the command exits or reaches its time limit, and then gives you one more turn. So do not wait inside the turn there either. When a review is stopped, by a time limit, the end of the session or anything else, run the same command again, with new output paths: the engine continues from its record and does not run a completed phase again. When an `answer` pass is stopped, do not repeat `answer`, which the engine refuses, and do not abandon the run: run the latest `review` command of that run again, and it finishes the pass. If the tool cannot run a command in the background, do not start `review` or `answer` in the foreground: the time limit there, 10 minutes at most by default, stops the command and loses the work in progress. Report the blocker and name the two ways out: turn background commands on again (unset `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`, or start without bare mode), or raise `BASH_MAX_TIMEOUT_MS` above the length of the run. Once that maximum is raised, a foreground run with that time limit is fine.
