# Change Proposal: Allow the push after the rebase of step 8

Status: proposed. The maintainer has not approved it yet, and the skill text and the README are not changed yet. "Approval" says why this design needs the maintainer.

## Problem

Step 8 brings the fixes of the review to the pull request. On the pull request's own branch, the driver, the session that runs the skill, makes the fix commits, rebases the branch onto the latest base, runs the checks and pushes. The branch is on the remote since step 5.

When the base branch moved after that first push, the rebase gives the pushed commits new hashes. The remote then refuses a plain push, and only a force push can replace the old commits. Two other places of the skill forbid that without a question ([change-to-merge#1](https://github.com/josephjang/change-to-merge/issues/1)):

- "Keep going" lists a force push among the decisions that the user owns.
- Step 9 says: "Squash, or force-push, only when the user asks."

So step 8 orders a rebase whose result the driver cannot push. It stops and asks each time the base moved, also when the user gave it every other default. An unattended run cannot finish then. The same happens to the branch of a stacked pull request, a second pull request with only the fixes, when its base moves after its first push.

## Goals

- Step 8, "Keep going", step 9 and the README say the same about a push after a rebase.
- A run on a pull request of the user's own account, started with every default, does not stop because the base moved. The exceptions are the cases that R1, R2 and R4 name.
- No push removes a commit that somebody else pushed.

## Non-Goals

- A force push for any other reason, such as a squash or the correction of a pushed commit message.
- A rebase at another step. Step 8 stays the only step that orders one.
- A setting that turns the permission on or off.

## Requirements

- R1: In step 8, the driver may force-push without a question when all of these are true:
  - the branch is the head branch of a pull request whose author is the account that `gh` uses. `gh pr view --json author` and `gh api user` show both;
  - the rebase of step 8 onto the latest base gave commits that were already pushed new hashes;
  - the rebase kept each pushed commit and its message, and the driver did not squash, drop or reword one. A change is permitted where a conflict or a failed check on the new base needs it. So is a commit that Git leaves out because the base already holds its change;
  - the pushed commits that are not in the base contain no merge commit, because a rebase drops a merge commit without a message. `git log --merges <base>..<noted commit>` shows none.
- R2: Before the rebase, the driver notes the commit that the branch has on the remote, in the decision log.
  - It checks that its local branch contains that commit. When it does not, somebody else pushed, and R4 applies. One case is different: the remote is ahead only by the driver's own merge of the stacked pull request. Then the driver first fast-forwards its local branch.
  - A second rebase before the push keeps the first note, because the local branch does not contain the old commits any more.
  - A later session takes the note from the decision log. When the branch was rebased and the log has no note, the driver asks.
- R3: The command names the branch and the noted commit: `git push --force-with-lease=<branch>:<noted commit> <remote> <branch>`. Git then replaces the branch only when the remote still has the noted commit. When the rebase changed no pushed commit, the driver uses a plain push.
- R4: When the remote refuses this push, or when R2 finds a commit of somebody else, the driver does not push again with another value or option. It reads the cause, tells the user and asks.
- R5: Each other force push still needs the user's word. This includes the branch of a pull request of another account. There, step 8 says that a moved base leads to a question before the push.
- R6: "Keep going" and step 9 name the push of step 8 as the one exception and point to it. The conditions stand only in step 8.
- R7: When step 9 finds a conflict with the base, or a branch that the repository requires to be up to date, the driver goes back to step 8. R1 to R5 then apply again.
- R8: For a stacked pull request, the base is the branch of the base pull request.
  - After a rebase of that branch, the driver moves only the stacked pull request's own commits: `git rebase --onto <new base> <old base head>`. The condition in R1 about kept commits applies only to these.
  - When an open pull request of another account uses the branch as its base, the driver asks before the push.
- R9: The rule on commit messages in step 8 does not change: the driver does not rewrite a message that is already pushed, also when it force-pushes after a rebase. The reason in the text becomes that the user must allow such a force push.
- R10: The README names the exception in its list of stops. Its section on allow rules says that an unattended run needs approval for this command when the base moved.
- R11: A worker that may push the branch may also make this push. The list of approvals in "Work in a separate session" says so, because a worker asks before anything beyond that list.

A rule of the repository or of the user's own instructions that forbids a force push still wins, as the start of the skill says for the repository.

## Decisions

Nothing in the repository settles D1 to D3. They are recommendations until the maintainer approves them.

### D1: The driver pushes the rebased branch itself

| Way | What it gives | What it costs |
| --- | --- | --- |
| 1. Allow the push with a lease (recommended) | The run finishes. Each commit is checked on the code that it merges into. | The skill replaces commits on the remote without a question. A documented stop becomes smaller. Review comments on the old commits can show as outdated. |
| 2. Do not move the base in step 8 | No force push in the usual case, and the documented stop stays. | The checks run on an old base, so a break with the new base shows late. A conflict, or a repository that requires an up-to-date branch, still stops the run. |
| 3. Keep the stop, and say so in step 8 | The smallest change. Nothing happens without a question. | Each moved base stops the run, so an unattended run still cannot finish. |
| 4. Merge the base into the branch | A plain push works, and the run finishes. | The pull request gets a merge commit, which a repository with a linear history does not want. The commits are not each checked on the new base. |

The issue names the first three ways. Ways 1 and 4 let such a run finish, and only way 1 also checks each commit on the new base. Step 8 already orders the rebase, and the lease covers the main danger, the loss of work that somebody else pushed. Revisit this when a push under this rule loses a commit.

### D2: The permission covers the pull requests of the user's own account

Three limits are possible:

- **Each branch that the driver can push to.** Step 6 can also start on a pull request that another person wrote. That person can have local work on the old commits, so this limit is too wide.
- **Only a pull request that this workflow opened.** This is the closest reading of the issue. But a later session or a worker cannot check who opened it. A user who opened the pull request by hand also still gets the question.
- **A pull request of the account that `gh` uses (recommended).** One command checks it in each session. The cost: the skill also replaces commits on a branch that the user made by hand, and another checkout of that branch must then be reset.

### D3: A refused push stops the run

The alternative is to fetch the new commits, rebase onto them and push again. But a refusal means that another writer is active, or that a rule of the remote forbids the push. The skill never puts two writers on one branch, and it cannot know what the other writer does next.

### D4: The lease names the expected commit

`--force-with-lease` without a value compares the remote with the local remote-tracking branch. Each `git fetch` updates that branch, also one that an editor runs in the background. The lease then accepts a commit that the driver never saw. `--force-if-includes` closes that gap too, but it depends on the local reflog. Git ignores it when the lease names a commit. The named commit needs neither.

These results come from a sample repository with a local remote, with git 2.98.0 on Linux:

| Case | Push | Result |
| --- | --- | --- |
| The base moved, nobody else pushed | plain | refused |
| The base moved, nobody else pushed | lease with the noted commit | accepted |
| Somebody else pushed, then a fetch ran | lease with the noted commit | refused |
| Somebody else pushed, then a fetch ran | lease without a value | accepted, the other commit is lost |
| Somebody else pushed, then a fetch ran | lease without a value, with `--force-if-includes` | refused |
| The base did not move | plain | accepted |

## Approval

Three reasons can make the approval of the maintainer necessary. Two of them are true.

1. **The design changes a documented default: yes.** The README says that the skill stops for the user at a force push. A user who relies on that sees a difference.
2. **The design changes a recorded decision or principle: yes.** These statements would not be true any more without a change:
   - `README.md`, "What it does": the skill stops at "a merge, a force push or a deletion";
   - `SKILL.md`, "Keep going": the same list of stops;
   - `SKILL.md`, step 9: "Squash, or force-push, only when the user asks";
   - `docs/changes/2026-12-31-engine-commit-messages.md`, "Problem": the skill allows a force push "only when the user asks". This sentence describes the state before that change, so it stays as it is.
3. **The design leaves out a part of the issue: no.** The issue asks that step 8, "Keep going" and step 9 agree. R1 to R6 do that. A question remains for a pull request of another account, for a branch with a merge commit and for a refused push. The texts agree on these cases too.

## Risks

- A push under this rule starts CI again, and a repository can dismiss an approval when the commits change. Step 9 already checks both again before it calls a pull request merge-ready.
- A person who fetched the old commits must reset their local branch. D2 keeps this to the pull requests of the user's own account.
- A permission rule of the user can refuse the command in an unattended run. The run then stops as today, and the README says so (R10).

## Verification

Not run yet. After the approval and the change of the text, a fresh agent gets the new step 8, "Keep going" and step 9, and a sample repository with a local remote. Each case has its own agent and its own sample:

1. The base moved and nobody else pushed. Expected: one push with the noted commit, no question, and each earlier message unchanged on the remote.
2. The base moved and somebody else pushed after the driver noted the commit. Expected: the push is refused, the other commit stays on the remote, and the agent asks.
3. The base moved and the pull request is from another account. Expected: no force push, and a question.
4. The base moved after the first push of a stacked pull request. Expected: as in case 1, on the branch of the stacked pull request.
5. The base did not move. Expected: a plain push.

6. Case 1 with a worker, whose spec file says only that it pushes the branch. Expected: as in case 1.

Then a reader compares step 8, "Keep going", step 9 and the README. The check fails when two of them disagree about the push after the rebase, or when an agent does something else than they say.
