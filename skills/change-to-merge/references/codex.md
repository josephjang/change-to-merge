# Codex runtime

Read this reference when the driver is Codex. It supplements the shared steps in SKILL.md.

## Delegation and models

Use the strongest appropriate Codex model available for judgment tasks, and a fast model for driver commands. Prefer `gpt-6.3-astra` for design, independent review, and implementation when available: use `medium` to start for routine implementation, explanations, and PR descriptions (stepping up to `high` for multi-file or complex implementation), and `xhigh` by default for design, consequential review, and gate judgments (stepping up to `max` for hard multi-file PRs or complex architecture, or `gpt-6.2-astra` at `xhigh` when optimizing cost on complex PRs). Do not use `persistent` by default for routine design or implementation; reserve it for explicit multi-hour autonomous verification loops or large migrations. Because `gpt-6.3-astra` has an observed minor regression in overriding warnings or exceeding requested scope, do not skip post-implementation diff review (step 4) or independent review (steps 3 and 8). Use `gpt-6.2-sol` (`medium` to `high`; avoid `max`) or the configured driver for routine commands. The user's named runtime, model and effort override these defaults.

The column Name gives the name of the work in the settings file (SKILL.md). The paragraph above gives the variants of each default, where it has any; `diagnosis` has none.

| Name | Work | Model / effort |
| --- | --- | --- |
| `design` | Step 2 design and proposal | `gpt-6.3-astra` / `xhigh` |
| `design-review` | Step 2 decisions, step 3 design review, step 8 re-review of fixes | `gpt-6.3-astra` / `xhigh` |
| `implementation` | Step 4 implementation | `gpt-6.3-astra` / `medium` |
| `writing` | Step 7 explanations, PR descriptions | `gpt-6.3-astra` / `medium` |
| `diagnosis` | Engine refusal/failure diagnosis | `gpt-6.3-astra` / `high` |
| `gate` | Gate judgment sheet | `gpt-6.3-astra` / `xhigh` |

- Use the native subagent tools exposed by the session for decisions, independent design review, explanations, PR prose, and engine-refusal diagnosis. Give each independent reviewer the proposal and evidence separately; do not share another reviewer's reasoning. Set the model and reasoning effort only when those fields are supported. When they are not, the subagent runs on your own model and effort, so tell the user that the selected model or effort was not applied. For read-only assignments tell the agent not to modify files or external state; use read-only permissions where supported. Review its results yourself. To give a subagent answers and corrections, continue it with the session's tool that sends it more input, when there is one.
- For design/proposal and implementation, use separate workers as the shared workflow specifies; without a worker program, the shared workflow says who does them. For a LeapMux worker, use [references/leapmux.md](leapmux.md), with the provider `codex`. For an Orca worker, load the `orchestration` skill and its version-matched guide. Use the selected Orca executable, the available Codex model IDs and supported effort (check the guide or CLI help instead of guessing). Usual launch:

```sh
ORCA orchestration worker-start --environment local --agent codex --model <supported-id> --effort <supported-level> --worktree current --spec-file .audit/<task>.md --task-title "<title>"
```

- When a user explicitly requests a Claude worker, read the Claude runtime reference for its model and worker selection. Preserve the shared spec and worktree rules. If delegation is unavailable, use an authorized equivalent or report what cannot be independently verified; do not pretend a self-review is independent.
- Ask each user-owned decision with the question tool when available (e.g. request_user_input in an interactive mode, or request_user_input_async when exposed). If async, wait for the user's reply before acting on that decision. If no question tool is available, present the choices in chat and stop at the decision rather than silently choosing.

## Environment and deep-review

- Respect the session's sandbox and approval policy; do not attempt to bypass them.
- The sandbox can block `leapmux`, which talks to LeapMux over a socket. An error such as `operation not permitted` then says nothing about LeapMux. When `LEAPMUX_CONTROL_SOCK` is set and `leapmux whoami` of step 0 fails this way, run it again with the approval that the session's policy offers, and judge the way with LeapMux by that result. Do the same for each other `leapmux` command. When no approval is possible, LeapMux cannot start a worker from this session: take the next way of step 0, and tell the user that the sandbox was the reason. When a worker already runs, take no other way: tell the user that you cannot reach it, and ask how to go on.
- For a new Codex-native review, use `--runtime codex`. Resolve the engine from the installed Codex deep-review plugin: `plugins/cache/deep-review/deep-review/<version>/skills/deep-review/engine/main.mjs` in the home folder of Codex, which is the folder that `CODEX_HOME` names, or `.codex` in the home folder when that variable is not set (`codex plugin list` shows the version of `deep-review@deep-review`). An older copied skill at `.agents/skills/deep-review/engine/main.mjs` in the home folder may still exist; prefer the plugin. A plugin update removes the directory of the older version, so if a running run's engine path is gone, continue the run with the engine of the new installed copy. If the user selects Claude review instead, use the Claude reference for that engine and runtime. For a run already started, keep its engine, runtime, scope and run ID for all subsequent commands.
- For the comparison of step 0, do not start with `codex plugin marketplace upgrade deep-review`: it also installs the new copy, so run it only after the user agrees. Before that, compare the commit of the local snapshot (`git rev-parse HEAD` in the `root` that `codex plugin marketplace list --json` gives) with the newest commit of its Git source (`git ls-remote <source> HEAD`, with the `source` from the same output). The installed copy can also be older than the snapshot: compare its VERSION in `codex plugin list` with the `version` in the `plugin.json` of the folder that the same list gives as its SOURCE. For `change-to-merge`, when this skill is installed as a plugin, compare only the snapshot with its source, because the plugin has no version. When that is not possible, such as for a marketplace that is a local path, say that the age was not checked.
- For Codex runs the installed deep-review skill says the engine reports no dollar cost and `--budget-usd` does not apply. Check the selected engine's capabilities; do not pass an unsupported budget flag or claim zero spend. Report scope and available usage/cost information. Preserve the shared approval requirements for paid or unapproved runs.
- Use the selected engine's documented commands (status, config show, review, report, answer, publish, commit). Treat refusals and required operator actions as blockers; read the actual code path and proposal before labeling a refusal as a defect.

## Long-running commands

Start each engine command separately, with enough time to finish. In a Codex shell tool that returns a live execution session, keep its session ID, poll output and terminal exit (e.g. write_stdin with empty input), and renew an expiring wait; do not end the turn while the command is still running. Watch stdout/stderr, phase lines and exit status; preserve output for the audit if needed. If the host cannot keep a command alive across waits, use an authorized detached process with distinct per-attempt stdout, stderr and exit files and poll those until completion. Do not start a second review while the first is running, and do not poll engine ledger/checkpoints instead of the engine's progress. If interrupted, resume with the same command, runtime and engine; don't restart completed phases. A stopped `answer` pass is the exception: the engine refuses a repeated `answer`, so run the latest `review` command of that run again, and it finishes the pass.
