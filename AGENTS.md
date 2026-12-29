# Working in this repository

These rules are for every editor of this repository: Claude Code, Codex and people. `CLAUDE.md` imports this file, so both runtimes read the same rules.

The repository holds the skill change-to-merge in `skills/change-to-merge/`, and the manifests in `.claude-plugin/` that make the repository a plugin for Claude Code and Codex. `README.md` says what the skill does and how to install it.

## The skill text

The skill text is for every user. It names no person, no machine and no private path. A rule for one person goes to the instruction files of that person, which their runtime loads in each session.

Text outside this repository starts the skill and quotes it. These words change only with a change proposal:

- the name `change-to-merge`;
- the numbers and the subjects of steps 0 to 9, and the heading "Merge-ready" in step 9;
- the phrases "delegated design approval" and "a grant of full autonomy", and the unattended flow with one `review --fix` command;
- the folder `.audit/` for the decision log, the spec files and the output of checks.

The skill is a prompt: its exact words are what each session reads. Do not reformat it for style. Change only what a change needs, and keep the voice of the text.

## Change proposals

A change that alters what the skill does carries a change proposal in `docs/changes/`. Write it before the work and commit it with the work. Follow the practice at https://github.com/josephjang/change-proposal. A change that does not alter what the skill does says so in its commit message.

## Writing

Reader-facing text is English: the README, this file, the proposals, the commit messages and the pull requests. It reads as typed by a person, so it has no em dash, no middle dot and no ellipsis character. In Markdown, each paragraph and each list item is one line. Commit message bodies wrap at 72 columns.

## Commits and merging

Commits follow the conventional commits form: `<type>(<scope>): <subject>`, with an imperative subject under 72 characters, and a body that says why.

Commits and pull requests have no attribution footer: no `Co-Authored-By` line and no "Generated with" line. This rule overrides the default of each tool.

A pull request is merged with rebase and merge, so the history of `main` is linear. A rebase gives the commits of a branch new hashes, so no document cites a commit of a branch by its hash. Name the commit by its subject.
