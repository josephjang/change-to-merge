# Change Proposal: Correct the commit messages of deep-review before the push

## Problem

In step 8, the driver, the session that runs the skill, turns the fixes of deep-review into commits with `deep-review commit`. The engine, the program of deep-review, writes the messages of these commits. Such a message can break a rule of the repository. Step 8 does not say clearly what the driver does then ([change-to-merge#5](https://github.com/josephjang/change-to-merge/issues/5)).

- Step 8 says: "Note what the engine wrote and you left as is." This reads as if the driver can leave a message that breaks a rule. The start of the skill says that the rules of the repository win.
- The check of the commits comes after the numbered steps, and these steps contain the push. A driver that follows the order finds the problem after the push. A correction then needs a force push, and the skill allows that only when the user asks.

This is not a rare case. The engine ends each message with a line `Deep-review: run <id>, ...`, and has no option to leave it out. In the review of [change-to-merge#4](https://github.com/josephjang/change-to-merge/pull/4), it made 34 commits. Each one broke two written rules. The maintainer's own instructions forbid a tool signature, and this repository sets a body width of 72 columns.

## Goals

- The messages of the commits that step 8 adds follow the written rules for commit messages. These are the rules of the repository and of the user's own instructions.
- The correction of these messages needs no force push.

## Non-Goals

- A change of the force push rules. The push after a rebase onto a moved base is [change-to-merge#1](https://github.com/josephjang/change-to-merge/issues/1).
- An option of the engine that leaves out its last line. That belongs to deep-review ([deep-review#192](https://github.com/josephjang/deep-review/issues/192)), and the check stays necessary for the other rules.

## Requirements

- R1: In both flows of step 8, the check and the correction of the messages come before the push. The flows are the pull request's own branch and the stacked pull request.
- R2: The driver rewrites each message that breaks a written rule for commit messages, of the repository or of the user's own instructions. This applies only to commits that were added on top of the reviewed head of the pull request and are not pushed yet. The messages of the engine are no exception.
- R3: The driver does not rewrite a message that breaks no written rule. In the description of the pull request that holds the commits, it notes which messages of the engine it left as is.
- R4: After a rewrite, the driver checks that each commit still has the tree, the recorded content of the files, that it had before. When a tree differs, the driver returns to the head from before the rewrite, and rewrites the messages again without the repository's hooks. It commits its own follow-up fixes before the rewrite, so that the return loses no work.
- R5: The check covers the messages of all commits of the pull request, also when nothing is left to push. The driver does not rewrite a message that is already pushed, because its correction needs a force push. It also does not rewrite the message of an earlier commit of the pull request that a rebase replayed. When such a message breaks a written rule, the driver tells the user.

## Decisions

- **D1: The driver corrects the messages, and does not only report them.** The alternative is to make the messages of the engine an exception to the rules of the repository. The skill says that these rules come first, so an exception would contradict it. Revisit this when the engine can follow the rules of a repository itself. The open issues are [deep-review#192](https://github.com/josephjang/deep-review/issues/192) for its last line and [deep-review#163](https://github.com/josephjang/deep-review/issues/163) for the body width.
- **D2: The first numbered step of each flow orders the correction, directly after `deep-review commit`.** The rule itself stays in one place, below the two flows. The alternative is to do it directly before the push. But a gate or a second review can need an earlier push. The rebase and the checks would then run on commits that change again. The rule says "before each push", so it also covers a commit that the driver adds later.

## Risks

- The line `Deep-review: run <id>, ...` is lost where a rule forbids it, and with it the link from a commit to its finding. The engine does not read the line again. It keeps the hash that it gave each commit. A rewrite changes the hash of that commit and of each later commit, so these recorded hashes are not on the branch. A published review still describes the findings. When publication is excluded, only the local state of the engine describes them.
- After a rewrite, the run accepts no answer pass and no further `deep-review commit`. The driver applies a later answer by hand, in a commit of its own.

## Verification

For each of the two flows, a fresh agent gets the new step 8 and a sample repository with a local remote. The rules of the sample forbid a tool signature and set a body width of 72 columns. The commits that are not pushed include messages that break these rules and one that does not. The check fails when a pushed message breaks a rule, or when the message that breaks no rule changed. It also fails when a tree changed or a force push occurred.

Result on 2026-12-31, with Opus agents in Claude Code on Linux: the check passed in both flows. The agents had the text of the commit "fix(skill): Correct engine commit messages before the push". A small program stood in for the engine. It made three commits. Two had a `Deep-review:` line, and one of these also had a body line over 72 columns. The third broke no rule.

- In each flow, the agent rewrote the two messages before its only push and kept the third message. The tree of each pushed commit equals the tree that the stand-in made. The log of the remote shows no force push.
- For comparison, a third agent ran the first flow with the old text. It also corrected the messages before the push. It reported that step 8 does not say to correct them, and that it inferred this from the rule that the repository comes first. So the check shows that the new text works, but not that the old text always fails.
- The base branch did not move in the samples, and no pull request existed on GitHub.
- The rule below the two flows changed after the tested commit, so a second round ran on the new text, as below.

Second round on 2026-12-31, with the text after the fixes of the review: the check passed again in both flows. The samples were harder. The pull request had an earlier, pushed message that breaks the body width, and a formatter hook changed the files at each normal commit. In the first flow, only the user's own instructions forbade a tool signature.

- Both agents left the pushed message as it was, and told the user that a correction needs a force push.
- Both agents read the hook first and rewrote the messages without hooks, so no tree changed.
- Both agents named the kept message of the engine in the description of the pull request.
- An independent reader then found that a return to an earlier head could lose a follow-up fix that is not committed. The commit "fix(skill): Keep follow-up fixes safe during a rewrite" adds the order that prevents this. A third run of the first flow, on that text and without the hook, had such a fix. The agent committed it before the rewrite, and it was in the push.
- No run covers the return to the noted head after a changed tree, a replayed commit after a rebase, or an answer that comes after the rewrite.
