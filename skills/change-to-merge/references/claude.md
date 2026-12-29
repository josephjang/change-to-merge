# Claude Code runtime

Read this reference when the driver is Claude Code. It supplements the shared steps in SKILL.md.

## Delegation and models

| Name | Work | Tool | Model / effort |
| --- | --- | --- | --- |
| `design` | Step 2 design and proposal | Orca Claude worker; without Orca, the driver or an Agent | `fable` / `high` (complex code design), or `opus` / `xhigh` (general or document-focused design); reserve `fable` / `max` for explicit highest-risk designs |
| `design-review` | Step 2 decisions, step 3 design review, step 8 re-review of fixes | read-only Agent | `opus` / `xhigh` (or `opus` / `max` or `fable` / `high` for high-risk designs) |
| `implementation` | Step 4 implementation | Orca Claude worker; without Orca, the driver or an Agent | `opus` / `xhigh` |
| `writing` | Step 7 questions, PR descriptions | Agent | `opus` / `high` (`xhigh` for complex review questions) |
| `diagnosis` | Engine refusal/failure diagnosis | read-only Agent | `opus` / `high` (`xhigh` for complex code-path tracing) |
| `gate` | Gate judgment sheet | two independent read-only Agents | `opus` / `xhigh` |

The column Name gives the name of the work in the settings file (SKILL.md).

Use the Agent tool's `model` and `effort` fields; keep reviewers read-only.
Use AskUserQuestion for decisions, one self-contained question per item.
Continue an Agent with SendMessage, by its ID or name, to give it answers and corrections.
The user's explicit model and effort override these defaults.

For an Orca worker, load the `orchestration` skill and use its version-matched guide and selected executable. The usual launch, with `ORCA` replaced by that executable, is:

```sh
ORCA orchestration worker-start --environment local --agent claude --model <id> --effort <level> --worktree current --spec-file .audit/<task>.md --task-title "<title>"
```

If the user requests a Codex worker, use that worker's runtime reference for its model and agent selection, retaining the shared spec requirements.

## Environment and deep-review

- On Linux, if the Orca chat has an inaccessible keyring, run `gh auth status` and other authorized gh calls or tools using gh with `XDG_RUNTIME_DIR=/run/user/$(id -u) DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus`. Use the runtime's permitted execution environment; request authorization only if needed and available. Do not assume a new login is necessary before checking.
- For a new Claude review, use `--runtime claude`. Resolve the installed engine with `ls -td ~/.claude/plugins/cache/deep-review/deep-review/*/engine/main.mjs | head -1` or the engine path named by the installed Claude deep-review skill. In the deep-review repository use the PR's `dist/claude/engine/main.mjs`. Respect an existing run's original engine and runtime.
- Report the engine's scope, budget, and actual spend; obtain any needed approval under the shared workflow.

## Long-running commands

Run deep-review commands detached so a tool timeout does not kill them. Example for a review, after creating the output directory (substitute the concrete engine, PR, runtime and approved flags):

```sh
setsid nohup sh -c 'node <engine> review --runtime claude --pr <n> [--fix] > .audit/gate/review.stdout 2> .audit/gate/review.stderr; echo "exit $?" > .audit/gate/review.exit' &
```

Use distinct output and exit paths for each command or attempt so an old exit file is not mistaken for completion. Watch phase lines, failures, and the exit file with Monitor. A Monitor ends after 30 minutes; arm it again until the exit file appears. Give background waits a time limit longer than the work. If Monitor is unavailable, poll the command's logs and terminal exit using the available authorized tools. Resume the same review on interruption, never restart a completed phase.
