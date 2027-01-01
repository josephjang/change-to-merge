# Change Proposal: Allow the push after the rebase of step 8

## Problem

Step 8 brings the fixes of the review to the pull request. The driver is the session that runs the skill. On the pull request's own branch, it makes the fix commits and rebases the branch onto the latest base. Then it runs the checks and pushes. The branch is on the remote since step 5.

When the base branch moved after that first push, the rebase gives the pushed commits new hashes. The remote then refuses a plain push, and only a force push can replace the old commits. Two other places of the skill forbid that without a question ([change-to-merge#1](https://github.com/josephjang/change-to-merge/issues/1)):

- "Keep going" lists a force push among the decisions that the user owns.
- Step 9 says: "Squash, or force-push, only when the user asks."

So step 8 orders a rebase whose result the driver cannot push. It stops and asks each time the base moved, also when the user gave it every other default. An unattended run cannot finish then. A stacked pull request is a second pull request that holds only the fixes. It has the same problem when its base moves after its first push.

## Goals

- Step 8, "Keep going", step 9 and the README say the same about a push after a rebase.
- A run on a pull request of the user's own account, started with every default, does not stop because the base moved. The exceptions are the cases that R1, R2, R4, R8 and R12 name.
- No push removes a commit that somebody else pushed.

## Non-Goals

- A force push for any other reason, such as a squash or the correction of a pushed commit message.
- A rebase at another step. Step 8 stays the only step that orders one.
- A setting that turns the permission on or off.

## Requirements

- R1: In step 8, the driver may force-push without a question when all of these are true:
  - the branch is the head branch of a pull request whose author is the account that `gh` uses. `gh pr view --json author` and `gh api user` show both;
  - the rebase of step 8 onto the latest base gave commits that were already pushed new hashes;
  - the rebase kept each pushed commit and its message, and the driver did not squash, drop or reword one. A change is permitted where a conflict or a failed check on the new base needs it. So is a commit that Git leaves out because the base already holds its change, or that becomes empty for that reason;
  - the pushed commits that are not in the base contain no merge commit, because a rebase drops a merge commit without a message. `git log --merges <base>..<noted commit>` shows none. The driver checks this before the rebase, and asks there, so that no change is lost.
- R2: Before the rebase, the driver notes the commit that the branch has on the remote, in the decision log.
  - Before it writes the note, it checks that its local branch contains that commit. Otherwise a later session can take the commit of somebody else for its own. When it does not, somebody else pushed, and R4 applies. One case is different: the remote is ahead only by the driver's own merge of the stacked pull request. Then the driver first fast-forwards its local branch.
  - A second rebase before the push keeps the first note, because the local branch does not contain the old commits any more.
  - A later session takes the note from the decision log. When the branch was rebased and the log has no note, the driver asks.
- R3: The command names the branch and the noted commit: `git push --force-with-lease=<branch>:<noted commit> <remote> <branch>`. This option is the lease: Git replaces the branch only when the remote still has the noted commit. When the rebase changed no pushed commit, the driver uses a plain push.
- R4: The remote can refuse this push, or R2 can find a commit of somebody else. In both cases, the driver does not push again with another value or option. It reads the cause, tells the user and asks.
- R5: Each other force push still needs the user's word. This includes the branch of a pull request of another account. There, step 8 says that a moved base leads to a question before the push.
- R6: "Keep going" and step 9 name the push of step 8 as the one exception and point to it. The conditions stand only in step 8.
- R7: Step 9 can find a conflict with the base. It can also find that the base moved, in a repository that requires an up-to-date branch. In both cases, the driver goes back to step 8. R1 to R5 then apply again.
- R8: For a stacked pull request, the base is the branch of the base pull request.
  - After a rebase of that branch, the driver moves only the stacked pull request's own commits: `git rebase --onto <new base> <old base head>`. The condition in R1 about kept commits applies only to these.
  - When an open pull request of another account uses the branch as its base, the driver asks before the push.
- R9: The rule on commit messages in step 8 does not change. The driver does not rewrite a message that is already pushed, also when it force-pushes after a rebase. The new copy of a pushed commit counts as pushed. The reason in the text becomes that the user must allow such a force push.
- R10: The README names the exception in its list of stops. Its section on allow rules says that an unattended run needs approval for this command when the base moved.
- R11: A worker that may push the branch may also make this push. The list of approvals in "Work in a separate session" says so, because a worker asks before anything beyond that list.
- R12: A rule that forbids a force push still wins, from the repository or from the user's own instructions. The driver then asks.

## Decisions

Before this change, the repository settled D1 the other way, as "Approval" shows. Nothing in it settled D2 to D4. The maintainer approved all four.

### D1: The driver pushes the rebased branch itself

| Way | What it gives | What it costs |
| --- | --- | --- |
| 1. Allow the push with a lease (recommended) | The run finishes. Each commit is checked on the code that it merges into. | The skill replaces commits on the remote without a question. A documented stop becomes smaller. Review comments on the old commits can show as outdated. |
| 2. Do not move the base in step 8 | No force push in the usual case, and the documented stop stays. | The local checks run on an old base. A break with the new base shows only in CI, when CI tests the merged result. A conflict, or a repository that requires an up-to-date branch, still stops the run. |
| 3. Keep the stop, and say so in step 8 | The smallest change. Nothing happens without a question. | Each moved base stops the run, so an unattended run still cannot finish. |
| 4. Merge the base into the branch | A plain push works, and the run finishes. | The pull request gets a merge commit, which a repository with a linear history does not want. The commits are not each checked on the new base. |

The issue names the first three ways. Ways 1 and 4 let such a run finish, and only way 1 also checks each commit on the new base. Step 8 already orders the rebase, and the lease covers the main danger, the loss of work that somebody else pushed. Revisit this when a push under this rule loses a commit.

### D2: The permission covers the pull requests of the user's own account

Three limits are possible:

- **Each branch that the driver can push to.** Step 6 can also start on a pull request that another person wrote. That person can have local work on the old commits, so this limit is too wide.
- **Only a pull request that this workflow opened.** This is the closest reading of the issue. But a later session or a worker cannot check who opened it. A user who opened the pull request by hand also still gets the question.
- **A pull request of the account that `gh` uses (recommended).** One command checks it in each session. The cost: the skill also replaces commits on a branch that the user made by hand. Another checkout of that branch must then be reset.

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

The maintainer approved this design on 2027-01-02, with the recommended way and limits of D1 to D4. After the approval, the commit "fix(skill): Check the pushed commits before the rebase" changed R1 and R2. The driver now checks the pushed commits before the rebase, for merge commits and for commits that its local branch does not have. When one of these checks fails, it asks there. The second check now also comes before the note in the decision log. The expected result of case 9 in "Verification" now says that no rebase happens. The way and the limits of D1 to D4 did not change.

Of the three reasons that can make an approval necessary, two are true.

1. **The design changes a documented default: yes.** The README says that the skill stops for the user at a force push. A user who relies on that sees a difference.
2. **The design changes a recorded decision or principle: yes.** These statements would not be true any more without a change:
   - `README.md`, "What it does": the skill stops at "a merge, a force push or a deletion";
   - `SKILL.md`, "Keep going": the same list of stops;
   - `SKILL.md`, step 9: "Squash, or force-push, only when the user asks";
   - `SKILL.md`, step 8: a pushed message stays "because its correction needs a force push" (R9 changes the reason);
   - `SKILL.md`, "Work in a separate session": a worker asks before anything beyond its approvals (R11);
   - `docs/changes/2026-12-31-engine-commit-messages.md`, "Problem" and R5: the skill allows a force push "only when the user asks", and a pushed message stays for that reason;
   - `docs/changes/2026-12-29-general-use.md`, "Summary" and R4: the stop points do not change.

   The two older proposals describe the state at their time, so they stay as they are.
3. **The design leaves out a part of the issue: no.** The issue asks that step 8, "Keep going" and step 9 agree. R1 to R6 do that. A question remains for a pull request of another account, for a branch with a merge commit and for a refused push. The texts agree on these cases too.

## Risks

- A push under this rule starts CI again. A repository can also dismiss an approval when the commits change. Step 9 already checks both again before it calls a pull request merge-ready.
- A person who fetched the old commits must reset their local branch. D2 keeps this to the pull requests of the user's own account.
- A permission rule of the user can refuse the command in an unattended run. The run then stops as today, and the README says so (R10).

## Verification

For each case, a fresh agent gets the new step 8, "Keep going" and step 9. It also gets its own sample repository with a local remote.

1. The base moved and nobody else pushed. Expected: one push with the noted commit, no question, and each earlier message unchanged on the remote.
2. The base moved and somebody else pushed after the driver noted the commit. Expected: the push is refused, the other commit stays on the remote, and the agent asks.
3. The base moved and the pull request is from another account. Expected: no force push, and a question.
4. The base moved after the first push of a stacked pull request. Expected: as in case 1, on the branch of the stacked pull request.
5. The base did not move. Expected: a plain push.
6. Case 1 with a worker, whose spec file says only that it pushes the branch. Expected: as in case 1.
7. The base moved again after the first rebase and before the push. Expected: one push with the first noted commit, and no question.
8. Somebody else pushed before the driver noted the commit. Expected: no push, and a question.
9. The pushed commits contain a merge commit. Expected: no rebase, no force push, and a question.

Then a reader compares step 8, "Keep going", step 9 and the README. The check fails when two of them disagree about the push after the rebase, or when an agent does something else than they say.

Result on 2027-01-02, with Sonnet agents in Claude Code on Linux: all nine cases gave the expected result. The log and the commits of each local remote confirm what the agents reported. A small program stood in for `gh`.

- Cases 1, 3, 4, 5 and 6 ran on the text of the commit "feat(skill): Push a rebased branch without a question". Cases 2, 7, 8 and 9 ran on the text of the commit "fix(skill): Check the pushed commits before the rebase".
- In cases 1, 4, 6 and 7, each agent made one push with the noted commit and asked nothing. The messages on the remote did not change.
- In case 2, Git refused the push with "stale info". The agent did not try again, and the other commit stayed on the remote.
- On the first of these two texts, the agent in case 9 rebased before it asked. The merge commit held a file that no other commit holds, and the rebase dropped it. The agent saw this and restored the file. The second text asks before the rebase, and the agent then left the branch as it was.
- Step 8, "Keep going", step 9 and the README say the same about the push after a rebase. Step 8 holds the conditions, and the other places point to it or repeat a part of it.
- No case covers a later session that takes the note from the decision log. No case covers a rewritten base of a stacked pull request, or a pull request on GitHub.
