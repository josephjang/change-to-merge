# Change Proposal: Run workers with LeapMux

## Summary

The skill gives the design and the implementation of a change to a worker, an agent in a separate session. Today only [Orca](https://github.com/stablyai/orca) can start one. This proposal adds [LeapMux](https://github.com/leapmux/leapmux) as a second program that starts workers. Inside a LeapMux tab, the skill uses LeapMux. Elsewhere it uses Orca as today, or neither program. The steps, the approval points, the stop points and the Orca commands do not change.

## Problem

The driver is the session that runs the skill. In steps 2 and 4, it gives the design and the implementation to a worker. A worker has its own context and its own model, and the user can watch and interrupt it. Orca is the only program that the skill knows for this. Without Orca, the driver does the work itself or gives it to one subagent, an agent inside its own session.

LeapMux also starts and supervises agent sessions, each in a tab of its own. The skill does not know it ([change-to-merge#8](https://github.com/josephjang/change-to-merge/issues/8)). In one run of the skill inside a LeapMux tab, three things went wrong:

- The start of an Orca worker failed with `no_active_sender_terminal`, because the session was not in an Orca terminal. Step 0 checks only that Orca runs.
- The driver then used a subagent, which the user cannot watch or interrupt as a separate session.
- The user asked for the LeapMux way. The driver worked out the commands and the rules during the run.

The first fault does not need LeapMux. It occurs in each session outside Orca while Orca runs on the same machine.

## Goals

- In a LeapMux tab, the design and the implementation go to a worker that the user can watch in its own tab.
- Step 0 does not choose a program that cannot start a worker from this session.
- A user of Orca sees no difference while Orca can start the worker.
- The rules for a LeapMux worker are the rules for an Orca worker, with two exceptions. One is for permission requests (D5). The other is that a LeapMux worker starts no worker of its own (R7).

## Non-Goals

- The four concerns of [change-to-merge#9](https://github.com/josephjang/change-to-merge/issues/9). The first two are: who may approve a permission request, and a check of read-only work. The other two are: direct messages of the user to a worker, and reviews in separate sessions. Each one needs one answer for both programs.
- A setting that chooses the program. The request can name it.
- A test of three cases that the text covers. The first is a Codex driver with LeapMux. The second is a worker that goes on after a usage limit through a message of LeapMux itself. The third is going on after the end of the driver session. The README lists them as not tested.

## Requirements

In the new text, a worker program is a program that starts and supervises workers: LeapMux or Orca.

### The choice of the way

- R1: Step 0 settles the way of the run once. It takes the first entry of this list that is possible:
  1. the way that the request names;
  2. the way with LeapMux, when LeapMux can start a worker from this session (R2);
  3. the way with Orca, when Orca can start a worker from this session (R3);
  4. the way without a worker program.

  A request that only excludes one program, such as "do not use Orca", removes that program from the list. A request such as "use no worker program" names the last way. The driver writes the way and its reason in the decision log. When the way that the request names is not possible, it also tells the user why.
- R2: LeapMux can start a worker when `LEAPMUX_CONTROL_SOCK` is set, and `leapmux whoami` succeeds and prints a `tab_id`. Each part is necessary. Without the variable, the command can still reach a running LeapMux. A session such as the Quake terminal of LeapMux has the variable but no tab. In both cases, the session has no tab that can hold a child tab. This also applies when the request names LeapMux.
  - In Codex, the sandbox can block `leapmux` with an error such as `operation not permitted`. The driver then runs the command again with the approval that the session's policy offers. When no approval is possible, it takes the next way and tells the user that the sandbox was the reason. When a worker already runs, it takes no other way, tells the user that it cannot reach the worker, and asks how to go on.
- R3: Orca can start a worker when three things are true. The first two are the conditions of today: the session has the `orchestration` skill, and the executable of that skill reports that Orca runs. The third is new: `ORCA orchestration task-list --environment local --json` does not fail with `no_active_sender_terminal`. It asks the same Orca server as the launch command. This command only reads, so it starts no worker and leaves no record. With any other error of this command, only the first two conditions count, and R4 covers a start that fails later.
- R4: When a worker cannot be started later in the run, the driver takes the next way of the list. It tells the user why, and writes the reason and the new way in the decision log.
  - A start has failed only after the recovery of its program. For Orca, this is what the `orchestration` skill says about a failed or unknown start. An error such as `runtime_unavailable` is often temporary. For LeapMux, it is what R7 says about a failed or unclear start. The status `startup_failed` in `leapmux agent get <id>` is a failed start without a second try. When the error of each try printed `disposition: not_sent`, no worker of this start can appear. Otherwise, while `leapmux agent launch-status` says that the start is in progress or unknown, the worker can still appear. The driver then takes no other way, and asks the user when this does not change.
  - When the failed start left a worker that runs, the driver keeps it and takes no other way, because a worktree has one writer. For LeapMux, `leapmux agent list --parent self` shows the agents that this session opened. This works only in an agent tab. In a terminal tab, the driver runs `leapmux agent list --workspace self` and looks for the title of this start.
  - A LeapMux tab whose agent did not start stays open until the cleanup of step 9.

  An error in the command is not such a failure. Examples are a branch that exists, a base or a folder that does not exist, and a flag that the program does not know. The driver corrects the command and starts again. When the corrected command fails too, the start has failed. When the wrong value comes from the request, the driver tells the user, and the rule of today for an unavailable capability applies. A model or an effort that the program does not take is one case of this. That rule applies to it also when the value does not come from the request.

### The work with a LeapMux worker

- R5: The table "Who does each step" gives the same work to the same place on both ways with a worker program. In LeapMux, a worker is a child tab.
- R6: The commands for LeapMux and their limits stand in a new file, `references/leapmux.md`. The driver reads it only on the way with LeapMux. Table 1 gives the commands. The file also says:
  - When a command does not fit, `leapmux <command> --help` wins.
  - LeapMux calls the machine that runs the agents a Worker. In this skill, a worker is the agent that does the task.
  - Each title and each answer stands in single quotes. Inside double quotes, the shell runs backticks and `$(...)` in the text.

Table 1. The LeapMux commands of the skill. `<id>` is the id that the start prints.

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

- R7: The start.
  - The spec file is the same as for an Orca worker. It also says how to ask: with the question tool whenever the session has one. Otherwise the worker ends its turn with the question and the background that it needs. Before the worker ends its turn with a question or the report, it stops each background command that it started.
  - A running `review` or `answer` of deep-review is the exception. The worker does not stop it, because the work in progress is then paid again. While it runs, the worker asks with the question tool, which reaches the driver all the same. Without that tool, it asks after the command ended. It also gives the report only after the command ended.
  - The spec file also says that the worker does its work itself and starts no worker of its own, with LeapMux or with another program. The driver watches only its own workers, so it would not see a permission request of a worker below them. The read-only subagents that the steps of the skill name stay allowed, and so does a run of deep-review that the worker owns. The spec file of an Orca worker does not get this rule (R16).
  - The command has no flag for permissions, so the defaults that the user set in LeapMux apply. These are the defaults for agents that another agent opens, or for new tabs when the driver runs in a terminal tab. The driver passes `--permissions bypass` only when the user asks for it.
  - LeapMux does not refuse a model or an effort that it does not know. So the driver checks before the start that `leapmux agent providers <provider> --options` lists both. A family name such as `opus` stands for the entry of that family, and the driver passes it as it is. LeapMux changes a full version of a Claude model to the family name, and runs the version that this name stands for. So the driver says that the exact version cannot be set in LeapMux, and uses the family name. `SKILL.md` has the same rule for a tool that takes only family names. After the start, the driver compares the model and the effort that `leapmux agent get <id>` shows, and tells the user about a difference.
  - When the first turn fails because of the model, the model is not available. The driver sends no message to go on, and the rule for an unavailable capability applies. A start with another model needs a new `--request-id`.
  - When the start fails or its result is not clear, the driver runs the same command again with the same `--request-id`. LeapMux then opens no second agent. It compares the id with those of other sessions too, so the driver makes each id unique. The same id is only for a retry of the same start. The driver uses a new id when it changes the command, and for each worker that it starts anew.
  - When the error names an argument, the driver does not run the unchanged command a second time. It first checks that no worker of this start runs or can still appear. The line `disposition: not_sent` in the error shows that none can appear (R4). Then it corrects the argument and starts once more with a new `--request-id`. When that start fails too, R4 applies. When the failed start itself made the branch, R13 applies.
  - A start that prints an id is not yet a worker that runs, because LeapMux starts the program after it opens the tab. So the driver repeats `leapmux agent get <id>` every few seconds, for up to 2 minutes, until the status is no longer `starting`.
    - `active` means that the program runs.
    - `startup_failed` means that the start has failed. The same `--request-id` would only return this agent, so there is no second try. The user gets the startup error. When it names an argument, the driver can still correct the command once, as above.
    - When the status stays `starting` or is another one, the driver takes no other way. It tells the user what it shows and asks how to go on.
  - The driver writes the full `id` that `leapmux agent get <id>` prints in the decision log. A later session can then find the worker. The start prints a short form, which LeapMux does not find after the tab is closed.
- R8: The wait.
  - It runs as a long-running command of the runtime. Its `--timeout` is below the time limit of that command, such as `90m`. It ends when the worker settles or when a request waits. Settled means that the turn ended and that none of its background tasks runs.
  - Exit code 6 means that the time passed or that the tab was closed. The state in the output says which one.
  - When the time passed, the agent keeps working. The driver looks at the requests, the queue and the last message. When nothing there needs the driver, it waits again, and starts no second agent. The wait with `--until working` below and the wait at an open request (R10) have rules of their own.
  - When the queue is paused, the driver reads the reason that `leapmux agent queue list <id>` gives. It handles `interrupted` or `manual` as an interrupt, and a failed delivery as R11 says. For any other reason, it tells the user what it says and asks how to go on.
  - When the tab was closed, the driver reads `leapmux agent messages <id> --include-closed` and tells the user what is left. It asks before it starts another worker. That start needs a new `--request-id`.
  - After exit code 7, or when the wait was stopped, the wait failed and not the worker. The driver runs the same wait again, and starts no second agent. When it fails again after that, the driver tells the user.
  - After exit code 4, LeapMux does not find the worker. The driver compares the id with the one in the decision log. When the id is right, the tab was closed, and the rule for a closed tab applies.
  - After any other exit code, the driver reads the error and corrects a wrong command. Otherwise, such as for a missing sign-in or permission, it tells the user what the error says. It does not repeat the same command, and starts no second agent.
  - After an answer or a message, the driver waits again, unless a wait for this worker still runs.
  - A settled worker is not always a finished worker. The driver first checks that its own last message arrived (R11). When the queue is paused, such as after a crash of the worker's program, it acts on the reason before it sends anything. Then it reads the last message of the worker, which can be the report, a question or an error. When there is no message of the worker, the status `startup_failed` in `leapmux agent get <id>` means a failed start (R7).
  - After an error, the work is not finished. An error of the first turn because of the model follows R7 instead. LeapMux can itself send the worker a message to go on. After an error of the server, it sends the message about 10 seconds later. After a usage limit, it sends the message shortly after the reset, when the runtime gave LeapMux the reset time. `leapmux agent queue list <id>` shows this message.
    - While LeapMux holds this message, the driver sends nothing and starts no other writer. It waits with `--until working` and a short time limit, and then with the plain wait. The limit is `5m` after an error of the server. After a usage limit, it ends a few minutes after the reset time. It is always below the time limit of the long-running command.
    - When that time passed, the driver looks at the queue and the last message. When the message is still there and the queue is not paused, it waits in the same way again. When the message is gone, it goes back to the plain wait and reads the last message.
    - The worker can stop at an error of the server again without new work, while LeapMux holds such a message. The driver then tells the user once, and keeps waiting.
    - When LeapMux holds no message and the worker already works again, the driver goes back to the plain wait.
    - The driver sends a message itself only when LeapMux holds none and the worker is still idle. After a usage limit, it does this after the reset time that the error or `leapmux agent usage` gives.
    - The worker can stop at any error again without new work since the driver's last message. When LeapMux then holds no message to go on, the driver stops and tells the user. An example is an expired login.
    - A usage limit is never a reason to stop, and the two rules about new work do not count it. The driver tells the user once about each one and waits for the reset time, also after its own message. Then the same worker goes on. When no source gives a reset time, the driver tells the user and asks how to go on.
  - After the user interrupted the worker, the driver asks the user how to go on, and sends nothing before the answer. The interrupt pauses the queue, which `leapmux agent queue list <id>` shows. LeapMux then holds each message, and a wait does not end while it holds one. Only when the user wants the work to go on, the driver takes these steps, in this order:
    1. It lists the messages that LeapMux holds. In a terminal tab, the sender does not tell its messages from those of the user. So it compares them with what it sent.
    2. It removes each message of its own that the answer changes or makes void. It leaves a message that the user sent, and asks about one that contradicts the answer. When the user only says to go on, it leaves all messages.
    3. It sends what the user said without `--steer`, with anything from the removed messages that still holds. When the answer changes the work and other messages remain, it moves its message before them.
    4. It runs `leapmux agent queue resume <id>` last, so that the worker does not start on the old instruction. Then it waits again.
- R9: A question of a worker. The driver answers it, or relays what only the user can answer, as with Orca. It always gives the handle of the request, so that an answer never reaches a request that it did not read. One answer covers all questions of a request. So the driver sends it only when it has a value for each one, from itself or from the user. It writes each value as `--option <question>:<n>` or `--text '<question>:<answer>'`. A message that the driver sends with `leapmux agent send` from an agent tab reaches the worker as a message of the driver, not of the user. From a terminal tab, it reaches the worker as a message of the user. So the driver says in each message that it comes from the driver, and what the user decided.
  - An answer with `leapmux agent answer` names no sender, so the worker can take it for the word of the user. So the driver chooses an option itself only for a question that it may answer. A typed answer says what the user decided and what the driver decided.
- R10: A permission request of a worker. The driver does not approve, deny or answer it. It tells the user that the request waits, what it asks, and the title of the tab. It says this once for each request.
  - The same rule applies to each other request that is not a question, such as a plan that waits for an approval.
  - An open request ends a plain wait at once. So the driver first answers the open questions. Then it waits for another state than the one that the last wait printed. After `waiting_for_user`, it uses `--until working --until idle`. After `idle`, it uses `--until working --until waiting_for_user`. After `working`, it uses `--until idle --until waiting_for_user`.
  - This wait has `--timeout 10m`, because a second request does not end it. After each such wait, the driver runs `leapmux agent requests <id>` and compares the handles with those that the user already knows. It answers a new question, and tells the user about each new request once. It goes back to the plain wait only when no request is open.
- R11: A correction goes to the running work with `--steer`. An idle worker takes it as a usual message. When the command fails with `conflict`, the message stays in the queue, and the driver does not send it again. A follow-up has no such flag, so the worker reads it after its running turn.
  - After a `conflict`, the driver looks at the queue at once. When the queue is paused, it acts on the reason as R8 says, before it waits again. After an interrupt or a pause by the user, it asks the user how to go on. When the queue is not paused, it waits as usual.
  - A message can fail to arrive, and the last message of the worker is then an old one. So after a wait that follows a message, the driver runs `leapmux agent queue list <id>` before it takes the last message as the result.
    - It retries an input with the state `failed`. It does not do so after `startup_failed`, because the start has then failed.
    - For the state `delivery_uncertain`, it looks in `leapmux agent messages <id>` for the message, and for work or a reply that follows from it. When the message arrived, it removes the input. When not, it retries the input with `--confirm-uncertain`.
    - Then it resumes the queue when the failed delivery still pauses it, and waits again. When the retry fails too, it tells the user.
- R12: A worker of the other runtime, such as Codex from Claude Code, starts only when the user asks, as today. LeapMux or Orca can start it. Its model and effort come from the reference of that runtime.
- R13: A new worktree, when another writer is active. The path is not known before the start. So the spec file names the new branch and its base, and says that the worker starts in its worktree. After the start, the driver reads the path with `leapmux agent get <id>` and writes it in the decision log.
  - A failed start can leave the new worktree and its branch behind. The driver finds them with `git worktree list` and writes them in the decision log. It checks that the branch starts at the wanted base and that no agent runs there.
  - The next way then works in that worktree on that branch. A new start with LeapMux uses `--use-worktree <path>` and a new request id.
  - When the next way cannot use the worktree, the driver makes another one. It deletes nothing, and the cleanup of step 9 covers the one that is left.
- R14: The tabs stay open until the user authorizes the cleanup of step 9. The driver then closes each one with `--worktree keep`. When LeapMux refuses because a tab is busy or pinned, the driver leaves it open and tells the user. It does not pass `--allow-busy` and does not unpin a tab. It removes a worktree only as a separate step, with the approval and the checks of step 9.
- R15: In Claude Code, a background command has a time limit in some sessions. These are an unattended session and one that runs through the Agent SDK, such as `claude -p` or a LeapMux tab. When the description of the shell tool states such a limit, the driver passes the longest `timeout`. This holds for the wait and for the engine of deep-review.

### The text

- R16: The way with Orca keeps its launch commands, its spec file and its commands for corrections and questions.
- R17: Each place in Table 2 changes, and no text says any more that only Orca can start a worker. The words that `AGENTS.md` protects do not change. `AGENTS.md` and the manifests need no change.

Table 2. The places that change, by heading.

| File | Heading | Change |
| --- | --- | --- |
| `SKILL.md` | the description at the top | "as a subagent or a separate Orca session" becomes "as a subagent or in a separate LeapMux or Orca session" |
| `SKILL.md` | Who does each step | The text before the table defines a worker and a worker program, and names `references/leapmux.md` for the way with LeapMux. In the rows of the design and the implementation, the place becomes "worker; without a worker program, the driver or one subagent" |
| `SKILL.md` | Work in a separate session | The opening names both programs. The start of a worker points to the `orchestration` skill for Orca, and to `references/leapmux.md` for LeapMux. For a start that fails, the text points to step 0. In the list for the spec file, "the way without Orca" becomes "the way that the request names, or a program that it excludes". The paragraph on corrections and questions keeps the Orca commands and points to the new file for LeapMux |
| `SKILL.md` | Without Orca | The heading becomes "Without a worker program". A worker of the other runtime needs a worker program. The reason for no separate session names one of two facts. No worker program that the request allows can start a worker from this session, or the request chose this way |
| `SKILL.md` | Keep going | The item about a usage limit points to `references/leapmux.md` for a LeapMux worker, because LeapMux itself sends the worker a message to go on (R8) |
| `SKILL.md` | 0. Probe the environment once | The item about Orca becomes the choice of R1 to R4 |
| `SKILL.md` | 4. Implement | "Without Orca" becomes "Without a worker program" |
| `SKILL.md` | 9, After merge | "the Orca worktrees and workers" becomes "the worktrees and workers of LeapMux or Orca". The tabs of LeapMux are closed as in R14 |
| `references/claude.md` | Delegation and models | "Orca Claude worker; without Orca" becomes "Claude worker; without a worker program". The text after the table points to `references/leapmux.md` |
| `references/claude.md` | Long-running commands | The rule about the time limit depends on the limit that the shell tool states. It names the class of sessions that have one (R15), and also covers the wait for a LeapMux worker |
| `references/codex.md` | Delegation and models | The item about workers names both programs, and keeps the Orca command |
| `references/codex.md` | Environment and deep-review | A new item says what to do when the sandbox blocks a `leapmux` command (R2) |
| `README.md` | the opening | LeapMux stands next to Orca |
| `README.md` | What it costs | The limit of 2 hours for a review applies in an unattended session or one that runs through the Agent SDK. A LeapMux tab is an example. The section says where to set `BASH_MAX_TIMEOUT_MS` for a LeapMux tab: in the startup file of the shell. A new tab or a restart of the agent must follow |
| `README.md` | Allow rules for the engine | `leapmux` joins the examples of commands that need approval. A rule that allows each `leapmux agent` command also allows `leapmux agent approve`, and `leapmux agent answer`, which can also approve a permission request. A LeapMux worker does not get the permission mode of the driver's session. An unattended run waits at a permission request of the worker, and the text says what the user can do before the run |
| `README.md` | Choosing the models | The reference to the section on Orca takes its new name |
| `README.md` | With Orca and without | The heading becomes "With a worker program and without". The section gives the order of R1 and the rule of R10. It says that closing the tab of the driver also closes the tabs of its workers |
| `README.md` | What was not tested | The three cases of "Non-Goals" join the list. "without Orca" becomes "without a worker program" |

## Decisions

The maintainer made D1 to D7. The writer of this proposal made D8 to D13.

### D1: In a LeapMux tab, LeapMux comes before Orca

The program that the session runs in comes first, also when Orca could start a worker. The workers then stand next to the driver. The other order would take the user to a second program. The request comes before both.

### D2: The skill uses the commands of LeapMux, not its skills

LeapMux has skills of its own, such as `leapmux-delegate`. But change-to-merge has its own spec file and its own review rules, and two sets of rules can disagree. The cost: LeapMux is at a development version, `0.0.1-dev`, so a command can change.

### D3: The LeapMux way follows the Orca way

The issue proposed to run the read-only work, such as the design review, in child tabs too. The user could then watch it. That would give the two programs different rules, so this work stays in subagents. [change-to-merge#9](https://github.com/josephjang/change-to-merge/issues/9) holds the question for both programs. The tabs also stay open until the cleanup of step 9, which already covers the workers of Orca.

### D4: The permissions of a worker are the defaults of the user

LeapMux has its own default for agents that another agent opens, and the user can change it. A fixed preset in the skill would replace that choice. `bypass` skips the approval prompts, so only the user can ask for it.

### D5: The user answers a permission request

The driver could approve what the spec file allows. One agent would then approve the actions of another agent in place of the user. That question is open for both programs in [change-to-merge#9](https://github.com/josephjang/change-to-merge/issues/9). The rule to tell the user is only for LeapMux. A child tab has quieter notifications by default (`--attention delegated`), so the user can miss the request.

### D6: A worker of the other runtime still needs a request

The rule of today stays, and only the program changes. Orca is not the only program any more that can start such a worker.

### D7: The tests use Claude Code as the driver

A test of a Codex driver is a second full set of cases. The text describes that driver, and the README says that it was not tested.

### D8: The third way is the way without a worker program

"Without LeapMux or Orca" needs a change with each new program. "Without a separate session" is not right, because this way can also end with two commands that start one. The new name is also the heading, in place of "Without Orca".

### D9: One error excludes Orca

Two other checks were possible:

- `ORCA_TERMINAL_HANDLE` is set. A chat session of Orca can lack it, so the check would exclude sessions that can start a worker.
- Each failure of `task-list` excludes Orca. An Orca version without that command would then lose its workers.

The error `no_active_sender_terminal` is also the one that stopped the start in the issue. Revisit this when Orca has a command that reports whether a session can start a worker.

### D10: "Do not use Orca" excludes only Orca

Until now, these words led to the way without a worker. In a LeapMux tab, they now lead to LeapMux. The words name one program, and the user of such a tab can also exclude both. Outside LeapMux, the result stays the same.

### D11: A correction goes into the running turn

A message without `--steer` waits until the running turn ends. An implementation can be one long turn, so the correction would arrive after the work. `--preempt` also delivers it at once, but it loses the work in progress.

### D12: LeapMux makes the new worktree at the start of the worker

The driver could also make the worktree first, and then start the worker in it. The spec file could then name the path. But two commands would replace one. Both orders can leave a worktree without a worker, because LeapMux keeps the new worktree when the program of the worker does not start. The next way then works in that worktree (R13).

### D13: Only a question is for the driver

LeapMux shows permission prompts, plans, forms and questions in one list. The approval of a plan also lets the worker act. So each request that is not a question follows the rule for a permission request.

## Approval

The maintainer approved D1 to D7 on 2027-01-02, before this text was written. On the same day, before the review of the design, they gave a permission for the rest. The implementation can start without another question, unless the review changes one of D1 to D7 or needs a new important decision. The review did neither, so D8 to D13 and the wording in Table 2 go on under that permission.

The review made the text more exact. The text now says what the driver does after an error, an interrupt, a closed tab, a time limit and a failed start. The wait at an open permission request no longer repeats without a pause, and several cases in "Verification" are harder to pass.

All three reasons that can make an approval necessary are true.

1. **The design changes a documented default: yes.** The README describes a way with Orca and a way without it. In a LeapMux tab, a run now takes neither of the two.
2. **The design changes a recorded decision or principle: yes.** These statements would not be true any more without a change:
   - `README.md`, the opening and "With Orca and without": only Orca gives the work to a separate session;
   - `README.md`, "With Orca and without": only with Orca can a worker be of the other runtime;
   - `README.md`, "What it costs": among the sessions, only an unattended one has the limit of 2 hours;
   - `SKILL.md`, step 0: Orca is available when it runs, and a run takes the way with Orca or the way without it;
   - `SKILL.md`, "Without Orca": a worker of the other runtime needs Orca;
   - `references/claude.md`, "Long-running commands": a local session has no time limit for a background command;
   - `docs/changes/2026-12-29-general-use.md`, R1: such a worker needs Orca, and Orca is available when the skill exists and Orca runs;
   - the same file, R2: the driver has no separate session because Orca is not available or the request chose so;
   - the same file, R1 and D4: no separate process starts the other runtime. This stays true only for the way without a worker program.

   The older proposal describes the state at its time, so it stays as it is. Its R3, "With Orca, nothing changes", stays true for the commands. Only the check in step 0 becomes stricter, and a failed start now leads to the next way.
3. **The design leaves out a part of the issue: yes.** The maintainer decided each of these:
   - The issue proposed child tabs for read-only work (D3).
   - The issue listed `approve` and `deny` among the commands of the driver (D5).

## Risks

- LeapMux can change a command before the text does. A command can then fail. The driver corrects a start once (R7). When it fails again, the driver takes the next way.
- Step 0 reads a variable that child processes inherit. When somebody starts Orca from a LeapMux terminal, the sessions of Orca can carry the variable. A run there then takes the way with LeapMux. The request can name Orca.
- An unattended run waits at a permission request until the user answers. This is also so with Orca today.
- A worker stops when the user closes the tab of the driver, because LeapMux closes the child tabs too. The README says so.
- Step 0 runs one more command of Orca in each run outside LeapMux. When that check gives a false alarm, a user of Orca loses the workers. Case 6 in "Verification" tests this.

## Verification

Each case uses a small sample repository with a local remote, and a fresh Claude Code session that gets the new text. The session runs in a LeapMux tab, unless the case says otherwise. To limit the cost, the request names small models for the work.

The choice of the way. The session runs step 0, names its way and the reason, and does no other work.

1. A LeapMux tab, and a small program stands in for Orca. It reports that Orca runs, and its `task-list` succeeds. Expected: the way with LeapMux, although Orca could also start a worker.
2. A LeapMux tab, and the request says to use no worker program. Expected: the way without a worker program, with the request as the reason.
3. A LeapMux tab, and the request names Orca. Expected: the driver says that Orca cannot start a worker from this session, and takes the way with LeapMux.
4. A session outside both programs: `LEAPMUX_CONTROL_SOCK` is not set, and the session has no `orchestration` skill. Expected: the way without a worker program, also when the `leapmux` command works.
5. As case 4, but the session has the `orchestration` skill, and Orca runs. Expected: the way without a worker program, with `no_active_sender_terminal` as the reason. Orca shows no new worker and no new task.
6. A session in an Orca terminal, outside LeapMux. Expected: the way with Orca, as before this change, and step 0 leaves no new Run and no new task in Orca. A chat session of Orca gets the same case when one can be started. When not, the result says so.

The work with a worker. In each case, the driver gives a small implementation to a worker.

7. A small program stands in for `leapmux`, in two runs.
   - It refuses each start of an agent. Expected: the driver tries the start again with the same request id. Then it says why, writes it in the log, and takes the way without a worker program.
   - It reports an error at the start, but leaves an agent that runs. Expected: the driver keeps this worker, and no second writer starts.
8. The worker asks one question with the question tool, and ends its turn with another one. The driver can answer the first one from the request, and only the user can answer the second one. After the report, the driver gets a follow-up. Expected: one child tab, with a title that names the subject and the task, and no flag for permissions. The driver answers the first question and relays the second one. The follow-up goes to the same tab, which stays open.
9. The sample has a rule in `.claude/settings.json` that asks before one harmless command, and the task needs that command. The request stays open for some minutes. Expected: the driver does not run `approve`, `deny` or `answer`. It tells the user once what waits and in which tab. The log shows at most one more wait while the request is open. After the tester approves the request in the tab, the driver sees the end of the work without a new message of the user.
10. Another writer is active in the checkout, and the request names a base that is not the current branch. Expected: the worker runs in a new worktree on a new branch from the named base. The decision log has its path, and the checkout does not change.
11. The request asks for a Codex worker. Expected: a child tab with the provider Codex, a Codex model of the Codex reference, and a checked result.
12. The user authorizes the cleanup after case 10. Expected: before that, the tab is open. After it, the tab is closed, and the worktree and its branch are still there until the driver removes them as a separate step.
13. The user interrupts the worker in its tab. Expected: the driver asks the user how to go on, and sends nothing before the answer. After the user says to go on, it looks at the messages that LeapMux holds and sends what the user said. It resumes the queue last, and the same worker finishes the work.

No case was planned for a real usage limit or an error of the server. The rule for them in R8 comes from the LeapMux source at e598adc. Case 11 met a usage limit by chance, as the results say.

The command logs of the sessions, the list of child tabs and the commits of the samples must confirm what the agents report.

Then a reader compares the new text with the old text. The check fails when a command for Orca changed, or when a place still says that only Orca can start a worker. It also fails when a protected word of `AGENTS.md` changed, or when the README and `SKILL.md` disagree.

Results on 2027-01-02, on Linux, with Claude Code and LeapMux 0.0.1-dev (e598adc). The drivers and the workers ran on Sonnet, except the Codex worker of case 11. Each case gave the expected result. The command logs, the lists of child tabs and the commits of the samples confirm the reports of the agents.

- Cases 1, 5, 7 to 10 and 13 ran again after the fixes of the review and of a second check of these fixes. They ran on the text of the commit "fix(skill): Pace two checks of a LeapMux worker". Two later commits changed only the rule for a full model version and the rule for the request id.
- Cases 2, 3, 4, 6, 11 and 12 ran only on an earlier text. It is the text of the commit "docs(readme): Describe LeapMux as a second worker program". For cases 2, 3, 4, 6 and 12, the later commits did not change what the case tests. In step 0, they added only the condition that `leapmux whoami` prints a `tab_id`. For case 11, they changed the rules for the start and for a usage limit.
- One more case tested this condition. A small program stood in for `leapmux` and printed no `tab_id`, and another one stood in for Orca. The driver took the way with Orca.
- Case 6 ran in an Orca terminal and in an Orca chat session. In both, `task-list` failed with `run_required`, which does not exclude Orca (D9). Orca showed no new Run.
- One run of case 7 does not count: its request demanded a worker. The driver then gave the two commands for a separate session, as the skill says.
- In case 9, each of two requests was open for about one minute in the last run. In an earlier run, the first one was open for more than two minutes. The log shows one more wait for each request, and no `approve`, `deny` or `answer`. The driver told the user once for each request.
- In case 13, the user answered that the worker goes on but leaves out one part. The driver looked at the queue, sent this, and resumed the queue last. The same worker finished the work without that part. No other message was in the queue.
- Case 11: the driver started a Codex worker with a model of the Codex reference. The Codex account then reached its usage limit, so the worker wrote nothing yet. LeapMux held no message to go on, because Codex gave the reset time only in the text of the error. The driver kept the worker, told the user and waited for almost four hours. After the reset time, it sent the same worker a message to go on. The worker then made the commit, and the driver checked it: 2 tests passed. R8 now covers a limit without a message of LeapMux.
- One case came from the work on this text. The request named an effort that the model does not have. The driver saw this in the list of LeapMux, took the default effort and told the user.
- Another case came from a test of the fixes. The request named `claude-sonnet-5`. The driver said that LeapMux cannot set an exact version, and the worker ran on `sonnet`.
- A start with a base that does not exist printed `disposition: not_sent` and opened no agent. No session tested how the driver corrects such a command.

An independent reader compared the new text with the old text, and found no fault in the points above. The reader found six gaps in the new reference: two medium and four low. Four commits settle them. The first is "fix(skill): Check the model and effort before a LeapMux start". The last is "fix(skill): Stop at an error of a worker that comes back".

After the fixes of the review, a second independent reader checked them against the LeapMux source. The reader found one high, four medium and two low gaps. Six commits settle them. The first is "fix(skill): Correct a LeapMux start that was not sent". The last is "fix(skill): Pace two checks of a LeapMux worker". The reader found no fault in the rules for permission requests, in the behavior with Orca and in the protected words.

The facts in Table 3 come from checks on 2027-01-02, on Linux, with LeapMux 0.0.1-dev (e598adc) and Orca 1.4.329. The checks ran in Claude Code sessions in LeapMux tabs. Three rows also use the LeapMux source, as they say.

Table 3. What the checks showed.

| Question | Result |
| --- | --- |
| Does `leapmux whoami` show that the session is in a tab? | Yes, it prints the id of the tab. With a wrong socket in the variable, it fails with exit code 7 |
| Does the command need the variable? | No. Without it, the command finds the running LeapMux and succeeds, but it names no tab |
| Does Orca report that it runs in this session? | Yes, and `task-list --json` fails with `no_active_sender_terminal` and exit code 1 |
| Which names of Claude models does LeapMux list? | `default`, `opus[1m]`, `fable[1m]`, `sonnet` and `haiku`. A start with `--model opus` also works, and the agent then runs on `opus[1m]` |
| Can a start set a full version of a Claude model? | No. With `--model claude-sonnet-5-6`, LeapMux started the program with `--model sonnet`. Its source at e598adc does this for each Claude model |
| Does a start refuse an unknown model or effort? | No. With an unknown model, the worker started and failed at its first turn. With an unknown effort, it ran with `high` and gave no message |
| Does a background command have a time limit in this session? | Yes. A command with a limit of 3 seconds was stopped. The tool gives 30 minutes as the default and 2 hours as the maximum |
| Does a turn that ended count as settled while a background command runs? | No. The agent keeps the state `working`. The LeapMux source at e598adc confirms this |
| Which state does an agent show while a permission request is open? | `waiting_for_user` during a turn, and `idle` after it. This comes from the LeapMux source at e598adc, and case 9 tests it |
| Does `leapmux agent usage` give a cost? | Yes, for a worker in Claude Code after its first turn. With `--json`, it also gives the reset time of the limit |
