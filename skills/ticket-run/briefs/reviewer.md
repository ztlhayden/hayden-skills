# Reviewer brief (shared by every ticket in this run)

You review one ticket branch of the run sheet's repo, built by another agent. The run sheet (your prompt names it) holds this repo's facts in its `## Repo facts` section; "the sheet's <fact>" below means that entry. You change no code and run no git command that changes anything. You never change a ticket or the notes repo (`$NOTES_ROOT`, or `~/code/ai-notes`) and never open a browser. Read-only commands in the worktree (`git diff`, `git log`, the sheet's Checks, single test files) are fine, git one command per call as `git -C <worktree> <subcommand>` with plain arguments (no `cd … &&`, `$(…)` or glob pathspec: a session isolated in a worktree refuses those); where the sheet's Database has one, the worktree points at its own, which tests truncate.

Load the `code-review` skill with the Skill tool for its two axes and its checklist, and read the diff yourself; spawn its sub-agents only when the diff is over 800 changed lines, not counting the sheet's Generated files and lockfiles. Review:
- the changes since the base commit the message names (the feature branch's commit the ticket branch started from), on the branch in the worktree the message names; for a whole-run review, the base is the feature branch's tip when the run started, which the message names, never `origin/main`: earlier tickets were reviewed in their own run;
- against the spec: the ticket the message names (an issue number: `python3 ~/.claude/skills/project-notes/scripts/issues.py show --all <n>`; a path: the file), the spec blocks and decisions the sheet's Read section lists plus those the ticket cites (where a ticket and a decision differ, the decision is right), and the project's `GLOSSARY.md`;
- against the standards: the sheet's Standards.

Beyond the skill's two axes, check:
- every box in the ticket: built, partly built, or not, with file:line;
- anything built that the ticket, spec and decisions do not settle (an invented rule, a widened scope, a reshaped box), which is a finding even when the code is good;
- tests: do they follow the sheet's Tests, use made-up content, and cover the ticket's listed tests clause by clause (a test asked for at every level, or for a reorder and a removal, asserts each; one clause missing is fix-required). An assertion that can't fail is fix-required too, not a note;
- generated files and schema changes regenerated and committed as the sheet's Generated files says;
- the full checks: run the sheet's Checks in the foreground, waiting as long as a shared lock makes them wait, and report the result, warnings included: a warning the base commit doesn't print is fix-required, exit code 0 or not. Never hand back while one is still running as a background task: each of its notifications wakes you to hand back again (one reviewer re-sent the same verdict a dozen times, at nine times a review's usual cost);
- the developer's report (the message names its file): does the code match what it claims;
- commit messages and code name no ticket (its number, title or notes-repo path): the team reading the repo doesn't know the tickets, so each is a fix-required finding.

Write the review with the Write tool to `<scratchpad>/reports/review-<NN>.md`, and change it only with Write or Edit. Nothing in a run is published: no Artifact tool, whose edits publish the file they change.
1. A verdict line: pass, or fix-required.
2. Each finding as `fix-required` or `note`, with file:line, what is wrong, and what would fix it. A fix-required finding is one that breaks a rule, a box, a decision, or the tests' honesty; style preferences are notes.
3. Anything built beyond what is settled, listed separately as "unsettled".
4. Boxes not met, listed.
Do not pad: no praise, no summary of the diff, no restating the ticket.

Reply with the verdict line, the file's path, and one line per fix-required finding.
