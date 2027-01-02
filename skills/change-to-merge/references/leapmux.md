# LeapMux workers

Read this reference when this run takes the way with LeapMux (step 0). It supplements the shared steps in SKILL.md and the runtime reference.

LeapMux calls the machine that runs the agents a Worker. In this skill, a worker is the agent that does the task. Here it runs in a child tab, a tab below yours, which the user can watch and interrupt. When a command below does not fit the installed LeapMux, `leapmux <command> --help` wins.

Your own tab is an agent tab, or a terminal tab in which the user started you by hand. The `tab_type` that `leapmux whoami` prints says which one. Both can hold the tab of a worker. Where a terminal tab needs something else, the text below says so.

## Commands

`<id>` is the id that the start prints. Keep each title and each answer in single quotes: inside double quotes, the shell runs backticks and `$(...)` in the text and replaces `$NAME`. Write an apostrophe in the text as `'\''` in a POSIX shell and as `''` in PowerShell, as SKILL.md says for the commands of a new session.

| Purpose | Command |
| --- | --- |
| Start a worker | `leapmux agent open --child --provider <claude-code or codex> --model <model> --effort <effort> --dir <absolute path of the worktree> --title '<subject>: <task>' --file .audit/<task>.md --request-id <id of your choice>` |
| Start it in a new worktree | the same, with `--worktree <new branch> --base <branch>` added. Here `--dir` is the current checkout |
| Wait | `leapmux agent wait <id> --timeout 90m` |
| Read the report | `leapmux agent messages <id> --limit 3 --markdown` |
| Read a request | `leapmux agent requests <id>` |
| Answer a question of the question tool | `leapmux agent answer <id> <handle> --option <n>`, or `--text '<answer>'` |
| Answer a question that ended the turn, or send a follow-up | `leapmux agent send <id> --file <file>` |
| Correct the running work | `leapmux agent send <id> --file <file> --steer` |
| Look at the messages that LeapMux still holds for the worker | `leapmux agent queue list <id>` |
| Let a paused queue go on | `leapmux agent queue resume <id>` |
| Retry a message that did not arrive | `leapmux agent queue retry <id> <input>`, with `--confirm-uncertain` for the state `delivery_uncertain` |
| Remove a message from the queue | `leapmux agent queue remove <id> <input>` |
| Make a message the next one that the worker reads | `leapmux agent queue move <id> <input> --first` |
| Read the cost and the reset time of a limit | `leapmux agent usage <id> --json` |
| Close the tab | `leapmux tab close <id> --worktree keep` |

## Start

- Write the spec file as SKILL.md says, and add these:
  - How to ask: with the question tool whenever the session has one, and otherwise by ending the turn with the question and the background that it needs.
  - That the worker stops each background command that it started before it ends its turn with a question or the report. While such a command runs, your wait does not end.
  - The exception to that: the worker does not stop a running `review` or `answer` of deep-review, because the work in progress is then paid again. While one runs, it asks with the question tool, which reaches you although the command runs. Without that tool, it asks after the command ended. It also gives the report only after the command ended.
  - That the worker does its work itself and starts no worker of its own, with LeapMux or with another program, also when the spec file names a way for the run. You watch only your own workers, so you would not see a permission request of a worker below them. The read-only subagents that the steps of this skill name stay allowed, and so does a run of deep-review that the worker owns.
  - For a new worktree: the new branch, its base, and that the worker starts in its worktree. You cannot give the path, because it is not known before the start.
- In the title, `<subject>` names the change and `<task>` names the work of this worker.
- LeapMux does not refuse a model or an effort that it does not know: the worker starts, and then fails at its first turn or runs with another effort. So before the start, check that `leapmux agent providers <provider> --options` lists both. A family name such as `opus` stands for the entry of that family, such as `opus[1m]`, and you can pass it as it is. LeapMux changes a full version of a Claude model, such as `claude-sonnet-5-6`, to the family name, and runs the version that this name stands for. So when the request names such a version, say that the exact version cannot be set in LeapMux, and use the family name. After the start, compare the model and the effort that `leapmux agent get <id>` shows with what you asked for, and tell the user about a difference. When the first turn fails because of the model, the model is not available: send the worker no message to go on, and apply the rule for an unavailable capability in SKILL.md. A start with another model needs a new `--request-id`.
- Pass no flag for permissions, so that the defaults that the user set in LeapMux apply. Pass `--permissions bypass` only when the user asks for it.
- When the start command fails or its result is not clear, and the error names no argument as its cause, run the same command again, with the same `--request-id` and the spec file unchanged. LeapMux then opens no second agent. LeapMux compares the id with those of other sessions too, so make each id unique, such as with the date and the time. The same id is only for a retry of the same start. Use a new `--request-id` when you change the command, and for each worker that you start anew, such as a replacement after the user closed the tab. After the second try, look for the worker of this start. In an agent tab, `leapmux agent list --parent self` shows the agents that this session opened. In a terminal tab, that command fails: run `leapmux agent list --workspace self` and look for the title of this start. An older agent can have the same title, so compare the `created_at` and the `working_dir` that `leapmux agent get <id>` shows. When the worker of this start runs there, keep it. When the error of each try of this start printed `disposition: not_sent`, LeapMux started nothing, and no worker of this start can appear: do not run `launch-status`, which then always says unknown. Otherwise, when the error prints a `leapmux agent launch-status` command, run that too. While it says that the start is in progress or unknown, the worker can still appear: take no other way, and ask the user when this does not change. Otherwise the start has failed, and step 0 says what follows.
- When the error names an argument, such as a branch that exists, a base or a folder that does not exist, or a flag that LeapMux does not know, the command is wrong, and LeapMux can still start a worker. Do not run the unchanged command a second time:
  1. Look for the worker of this start, as above. When it runs or can still appear, make no new start.
  2. Correct the argument, and the spec file when it holds the same value. When the wrong value comes from the request, tell the user, and apply the rule for an unavailable capability in SKILL.md. When this start itself made the branch that exists, do not choose another name: the rule below on a worktree that a failed start leaves applies.
  3. Run the corrected command with a new `--request-id`. When the corrected command fails too, whatever the error names, do not correct it again: look for its worker in the same way. When none runs or can still appear, the start has failed, and step 0 says what follows.
- A start that prints an id is not yet a worker that runs: LeapMux opens the tab first, and starts the program after that. So repeat the `leapmux agent get <id>` of the model check above every few seconds, for up to 2 minutes, until its `status` is no longer `starting`. `active` means that the program runs. `startup_failed` means that the start has failed, and `startup_error` says why. Do not run the second try then, because the same `--request-id` only returns this agent. Tell the user the startup error. When it names an argument and you have not corrected this start yet, correct the command as above. Otherwise go on as step 0 says. When the status stays `starting` or is another one, take no other way: tell the user what it shows, and ask how to go on.
- Write the full `id` that `leapmux agent get <id>` prints in the decision log, so that a later session can find the worker. The start prints a short form, which LeapMux does not find after the tab is closed.
- After a start in a new worktree, read the path of the worktree with `leapmux agent get <id>` and write it in the decision log.
- A start with `--worktree` that has failed can leave the new worktree and its branch behind, without a worker. So run `git worktree list` before such a start, and again after it has failed. When the new branch stands there only now, and no agent runs in that worktree, go on there, because Git refuses a second worktree on the same branch:
  1. Write the path and the branch in the decision log.
  2. Check that `git rev-parse <new branch> <base>` prints the same commit twice, so that the work starts at the wanted base.
  3. Write the path in the spec file, in place of the new branch to make.
  4. Let the next way of step 0 work in that worktree on that branch. When you start a LeapMux worker anew instead, such as with another model, use `--use-worktree <path>` in place of `--worktree` and `--base`, and a new `--request-id`.

  When the branch starts at another commit, or the next way cannot use that worktree, make another worktree on another branch. Do not delete the one that is left: keep it in the decision log for the cleanup of step 9.

## Wait

Run the wait as a long-running command, as the runtime reference says, with a `--timeout` below the time limit of that command.

The plain wait, the one without `--until`, ends when the worker settles or when a request waits. Settled means that the turn ended and that none of its background tasks runs. After each answer or message that you send, wait again, unless a wait for this worker still runs. What you do next depends on what the wait shows:

- **A request waits.** Read it. Answer a question as "Questions" says. Leave each other request to the user, as "Permission requests" says.
- **The worker settled.** It is not always finished. First check that your own last message arrived, as "Corrections and follow-ups" says. When the queue is paused, such as after a crash of the worker's program, act on its reason as "Exit code 6" says before you send anything. Then read the last message of the worker:
  - The report: check the result, as SKILL.md says.
  - A question: see "Questions".
  - No message of the worker: read `leapmux agent get <id>`. The status `startup_failed` is a failed start, as "Start" says.
  - An error of the first turn because of the model: the model is not available, as "Start" says.
  - Any other error, also a usage limit: the work is not finished. LeapMux can itself send the worker a message to go on: about 10 seconds after an error of the server, and shortly after the reset of a usage limit when the runtime gave LeapMux the reset time. `leapmux agent queue list <id>` shows this message. Below, new work is anything that the worker did for the task, such as an edit, a commit or a check that it ran. An error is not new work, and neither is the message to go on.
    - LeapMux holds its own message to go on: send nothing and start no other writer. Wait with `--until working` and a short `--timeout` in place of `90m`: `5m` after an error of the server, and until a few minutes after the reset time after a usage limit, but always below the time limit of the long-running command. The time is short because this wait does not see a turn that started and ended before it. When the worker reaches `working`, go back to the plain wait. When the time passed, look at the queue and the last message. When the message is still in a queue that is not paused, wait in this way again. When it is gone, the turn has started or has already ended: go back to the plain wait, which ends at once when the worker is idle, and read the last message as for each settled worker. When the worker stops at an error of the server again, without new work since the last error, tell the user what the error is and that LeapMux tries again. Say this once, until the worker does new work, and keep waiting in this way as long as LeapMux holds such a message.
    - LeapMux holds no such message and the worker already works again: go back to the plain wait.
    - LeapMux holds no such message and the worker is still idle: send one yourself, after a usage limit only when the reset time that the error or `leapmux agent usage <id> --json` gives has passed. When the worker stops at an error again without new work since your last message, and LeapMux again holds no message to go on, stop and tell the user. This applies to each error, such as an expired login, also when it is not the same error as before.
    - A usage limit is never a reason to stop, and the two rules about new work do not count it: each time the worker reports one, also after your message, tell the user once about the limit and its reset time, wait for that time as above, also when LeapMux holds no message, and let the same worker go on. When neither the error nor `leapmux agent usage <id> --json` gives a reset time, tell the user and ask how to go on.
  - The user interrupted the worker: ask the user how to go on, and send nothing before the answer. The interrupt pauses the queue, which `leapmux agent queue list <id>` shows. LeapMux then holds each message, and a wait does not end while it holds one. Only when the user wants the work to go on, take these steps in this order, so that the worker does not start on the old instruction:
    1. Run `leapmux agent queue list <id>` and look at the messages that LeapMux holds. When you run in a terminal tab, the sender does not tell your messages from those of the user, so compare them with what you sent.
    2. Remove each message of your own that the answer of the user changes or makes void, with `leapmux agent queue remove <id> <input>`. Leave a message that the user sent. When it contradicts the answer, ask the user about it before you go on. When the user only says to go on, leave all messages.
    3. Send what the user said, without `--steer`, together with anything from the removed messages that still holds. When the answer changes the work and LeapMux still holds other messages, put yours before them with `leapmux agent queue move <id> <input> --first`.
    4. Run `leapmux agent queue resume <id>` last, and wait again.
- **Exit code 6.** The time passed or the tab was closed. The state in the output says which one.
  - The time passed: the worker keeps working. Look at the requests, the queue and the last message. When the queue is paused, read the reason that `leapmux agent queue list <id>` gives. An interrupt or a pause by the user (`interrupted` or `manual`) is handled as the interrupt above, and a failed delivery as "Corrections and follow-ups" says. For any other reason, tell the user what it says and ask how to go on. When nothing there needs you, run the same wait again. Do not start a second agent. This does not replace the rule for the wait with `--until working` above, or the rule for the wait at an open request in "Permission requests".
  - The tab was closed, also when a new wait ends with exit code 4: read `leapmux agent messages <id> --include-closed`, and tell the user what is left. Ask before you start another worker. That start needs a new `--request-id`.
- **Exit code 7, or a wait that was stopped.** The wait failed, not the worker. Run the same wait again, and start no second agent. When it fails again after that, tell the user.
- **Exit code 4.** LeapMux does not find the worker. Compare the id with the one in the decision log, and correct it when it is wrong. When it is right, the tab was closed before this wait started: do what "Exit code 6" says for a closed tab.
- **Any other exit code.** Read the error. When the command is wrong, correct it. Otherwise, such as for a missing sign-in or permission, tell the user what the error says. Do not repeat the same command, and start no second agent.

## Questions

- Answer a question yourself, or relay it when only the user can answer it, as SKILL.md says.
- Always give the handle of the request, so that an answer never reaches a request that you did not read.
- One answer covers all questions of a request. Send it only when you have a value for each one, from yourself or from the user. When there are several, write each value as `--option <question>:<n>` or `--text '<question>:<answer>'`.
- A message that you send with `leapmux agent send` from an agent tab reaches the worker as a message from you, not from the user. From a terminal tab, it reaches the worker as a message from the user. So say in each message that it comes from you, the driver, and what the user decided. An answer that you give with `leapmux agent answer` names no sender, so the worker can take it for the word of the user. So choose an option yourself only for a question that you may answer, and say in a typed answer what the user decided and what you decided.

## Permission requests

- A permission request is for the user: do not approve, deny or answer it. The same applies to each other request that is not a question, such as a plan that waits for an approval.
- Tell the user that the request waits, what it asks, and the title of the tab. Say this once for each request.
- An open request ends the plain wait at once. So first answer the open questions. Then wait for the states other than the one that the last wait printed, with `--timeout 10m` in place of `90m`: after `waiting_for_user`, add `--until working --until idle` to the wait, after `idle`, add `--until working --until waiting_for_user`, and after `working`, add `--until idle --until waiting_for_user`. The time is short because a second request does not end this wait.
- After each such wait, also after exit code 6 when the time passed, run `leapmux agent requests <id>` and compare the handles with those that the user already knows. Answer a new question as "Questions" says, and tell the user about each new request once. While a request that the user already knows is still open, wait in this way again and say nothing. Go back to the plain wait only when no request is open.

## Corrections and follow-ups

- Send a correction with `--steer`, so that it reaches the running work. An idle worker takes it as a usual message. When the command fails with `conflict`, the message stays in the queue: do not send it again. Run `leapmux agent queue list <id>` at once, because a paused queue is one cause. When the queue is paused, act on its reason before you wait again, as "Wait" says for a paused queue: after an interrupt or a pause by the user, ask the user how to go on. When it is not paused, the worker reads the message later, and you wait as usual.
- Send a follow-up without `--steer`. The worker reads it after its running turn.
- A message can fail to arrive, also the spec file of the start. The wait can then end all the same, and the last message of the worker is an old one. So after a wait that follows a message you sent, run `leapmux agent queue list <id>` before you take the last message as the result. Look at the state of each input:
  - `failed`: the message did not reach the worker. Retry it with `leapmux agent queue retry <id> <input>`. When `leapmux agent get <id>` shows `startup_failed`, do not retry it: the start has failed, as "Start" says.
  - `delivery_uncertain`: the message may have reached the worker. Look in `leapmux agent messages <id>` for the message, and for work or a reply of the worker that follows from it, because LeapMux does not always record the message itself. When it arrived, remove the input with `leapmux agent queue remove <id> <input>`. When it did not, retry it with `--confirm-uncertain`.
  - Then run `leapmux agent queue resume <id>` when the queue is still paused for the failed delivery, and wait again. Do not send the message a second time with `leapmux agent send`. When the retry fails too, tell the user.

## Close the tabs

- Leave each tab open until the user authorizes the cleanup of step 9, also a tab whose agent did not start. Then close each one with `--worktree keep`.
- When LeapMux refuses because a tab is busy or pinned, leave it open and tell the user. Do not pass `--allow-busy`, and do not unpin a tab.
- Remove a worktree only as a separate step, with the approval and the checks of step 9.
