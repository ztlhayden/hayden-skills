# Run sheet: <feature>, <date>

Everything particular to one unattended run; the orchestrator brief
(`~/.claude/skills/ticket-run/briefs/orchestrator.md`) holds the rest. Start the run with
`/ticket-run <this file>`. Copy to the notes repo's `sessions/<date>-run-sheet.md`, fill every
line, delete none.

- **Tickets:** issues in milestone `<project>/<feature>`.
- **Repo:** `<owner/repo>` at `~/code/<owner>/<repo>`.
- **Feature branch:** `<branch>`, worktree `~/code/<owner>/<repo>.<branch>`.
- **PR:** `<owner/repo#n>`, or "open a draft" (`gh pr create --draft --base main --head <branch> ...`; `--draft` comes first, straight after `create`, so it runs without a prompt).
- **Desks:** <n>.
- **Report:** `sessions/<date>-<slug>.md`.

## Repo facts

The four role briefs hold only what is the same for every repo and read these entries by
name ("the sheet's Checks"); every agent's prompt names this sheet. An entry that doesn't
apply says "none". The example, in italics, is an invented Next.js shop on Postgres. Copy the
last sheet for the same repo where there is one.

- **Stack:** <one line>. _Example: a Next.js 16 shop on Postgres, its schema in Drizzle._
- **Install:** <command per new worktree; what the merger runs when the lockfile changes>. _Example: `npm ci`, in each worktree and after a merge that changes `package-lock.json`._
- **Checks:** <full set, in order; format fix; one test file; any check that already fails on `main`, its error count, and how agents count it as passing; any on-disk cache the test runner keeps, and its clear command>. _Example: `npm run format:check` (fix with `npm run format`), `npm run lint`, `npm run typecheck`, `npm test`; one file: `npm test -- tests/orders/<file>.test.ts`. The pre-commit hook runs prettier, typecheck and lint._
- **Database:** <none, or: container, one database per worktree and its name, how the worktree points at it, reset command>. _Example: Postgres container `shop-db` (user and password `shop`, port 5432); databases `shop_t<NN>` per developer, `shop_check` for the tester, `shop_<feature>` for the feature worktree; each worktree's `.env` `DATABASE_URL` names its own. Reset: `docker exec shop-db psql -U shop -c 'drop database if exists <db>'`, then `-c 'create database <db>'`. Tests truncate the database they run against._
- **Generated files:** <each file and its regenerate command; migrations; what to do with each, and the lockfile, on a merge conflict>. _Example: `src/db/types.ts` (`npm run generate:types`). A schema change: `npm run generate:types`, then `npm run db:migration <name>`; read the SQL (a rename stays a rename, not a drop and an add) and check it on an empty database; a migration with guards gets a test of its refusal where the harness can seed old-shape rows, otherwise the report says how it was checked. On a conflict take either side of a generated file and regenerate; `package-lock.json`: the feature branch's side, then `npm install`, and commit what it writes. Two migrations from the same base: keep the feature branch's, delete the incoming one and its journal entry, generate it again on the merged code, and compare that it carries exactly the incoming schema change._
- **Developers read:** <README sections, code folders, library docs; check each path with `ls` on the branch the run starts from>. _Example: `README.md` (Orders, Local development, Tests); `src/orders/`, `src/components/admin/`, `tests/orders/` (prior art and helpers), `src/db/types.ts`; the ORM's docs for relations and transactions in `node_modules/drizzle-orm/`._
- **Standards:** <files and sections the reviewer checks against>. _Example: `CODING_STANDARDS.md`, and `README.md`'s Orders section for the rules the code keeps; a README rule the change alters changes in the same commit._
- **Tests:** <the seam tests drive, and their rules>. _Example: the spec's Testing Decisions: drive the app from outside (its route handlers through the test client, signed in as a user the rule refuses), assert the refusal messages, one test per endpoint or per role it refuses; made-up content._
- **Prototype:** <path and how to read it, or none>. _Example: `<project>/notes/<date>-admin-screens-prototype.html`, self-contained; the script at the bottom renders one `render*` function per question: read the one for the ticket's question. The check message names the anchor._
- **Browser:** <README sections to read; session name; start command; sign-in or reader switch; seed; the tester kit an earlier run saved in the project's notes folder (its path, and what this run's tickets need added), or where this run saves its own; an env file already in the feature worktree, which the sweep copies aside and puts back; sizes and schemes; per ticket, the pages the tester can't reach (signed in, a role it lacks)>. _Example: README Local development and Orders; session `-s=shop-run`; reset `shop_check`, then `(cd <worktree> && DATABASE_URL=postgres://shop:shop@127.0.0.1:5432/shop_check npm run dev -- -p <port>)`, opened at `http://localhost:<port>/admin` (at `127.0.0.1` Next refuses its own scripts). Seed: `scripts/seed-check.ts` from the worktree with the same `DATABASE_URL` where it exists (prints the admin and customer accounts and each record's admin URL; developers keep it in step with their schema); otherwise create a throwaway first admin (e.g. tester@example.test, kept in `<scratchpad>/tester/accounts.md`) and seed over the API with a copy of a script kept in the project's notes folder, named here. Sign in through the form; for another account sign out, then in, in the same session. Sizes: phone for a small change; all three when layout changed; light scheme only._

## Read, beyond the brief's list

- Tickets: issues <#n, #n, ...>.
- Decisions: `<project>/decisions/<NNNN>`, ...
- Spec blocks: `<project>/specs/<feature>/spec.md`, "<heading>" (stories <a> to <b>) and its implementation block.

## Blocker walk

Every ticket's blockers walked to the end of the chain (`issues.py survey <milestone>`, `chain
<n>`, `check`), when the sheet was written. The orchestrator
walks them again before the first agent and reports what changed.

- <ticket>: waits on <ticket> (<a person: ready-for-human / an agent: built in this run or elsewhere>). The run: <waits / leaves it out / the user fixes it first>.
- Problems (a blocker with a lower priority than what waits on it, a cycle): <each, and what the user decided>, or "none".

## Lanes

| Lane | Tickets, in order | Model | Blockers outside the lane | Notes |
| --- | --- | --- | --- | --- |
| Phase 0 (optional) | <NN> | Sonnet | | merges before any other branch is cut; no browser check |
| <name> | <NN> → <NN> | <Opus/Sonnet per ticket> | | |

A ticket left `ready-for-human` only for a check by eye: its dependents start <on its merge / once it is closed>.

Critical path: <the longest chain of blockers, ticket by ticket, and the tickets in other lanes that wait on its middle>. When most lanes wait on one chain, the run is mostly serial: one run with five lanes had no developer running for over a third of its time. Say so here, and where a lane can start without the chain, start it first.

More than about 15 buildable tickets: split them into two sheets, each run in its own session, the second cut from the first's merged tip. The orchestrator re-reads its whole context every turn, and on runs of 25 and 26 tickets it compacted twice, at about 365k each time.

Longest lane first. Opus for a custom admin screen or framework internals; Sonnet for a rule, a field or a migration. A ticket that changes more than about ten files gets steps in Notes, each one that passes the Checks alone and is built by its own fresh developer (example: "steps: the shared price read; its callers and the migration; the admin form"). Size each step by counting the files it names with their tests (`grep -rl` for each function's callers), and cut any step over ten: five of one run's six step developers changed 12 to 29 files each and ended past 200k; the sixth changed ten and didn't. A ticket built in steps gets its browser check in two messages when its screens number more than about six. A "fresh developer past 200k tokens" line can't do this: the orchestrator sees a developer's context only when it hands back.

A release lane (version bumps, a package published from `main`): its packed-app check (built, packed, installed in a fresh app, drawn) runs again on the tip that will merge, after any later change; the Final sweep lists it.

## Gates

Which checks each ticket passes through, and how its work lands. Each option names its choice; the first is the default, the full set. A lighter choice saves agents, and every agent saved also saves the orchestrator six to eight turns, each re-reading its whole context. The Lanes table's Notes column marks the tickets an option singles out.

- **Per-ticket review:** <every ticket / marked only>. _Marked only: a ticket marked "review" in Notes gets its own reviewer (mark Opus tickets, and any that set a pattern others copy); the rest go from developer to merger, and the whole-run review covers them. Example: "marked only: 04 and 07"._
- **Browser checks:** <every ticket / screens only>. _Screens only: a ticket whose boxes change no page (a server rule, an import, a refusal its tests pin) gets no per-ticket check, marked "no check" in Notes; the final sweep still opens what it lists._
- **Branches:** <per ticket / per lane>. _Per lane: a lane with more than one ticket is built on one branch, `<feature>-<lane-slug>`, in one worktree, each ticket by its own developer starting from the last one's head once it has passed; each gets its review and check there, and the lane merges once, when its last ticket passes, or earlier when a ticket in another lane is next to start and waits on it. Notes says how many merges that makes. A lane of one ticket is per ticket either way._
- **Final sweep:** <all listed / changed since checked>. _Changed since checked: the sweep opens only the listed screens whose code changed after their own check passed (a later merge, a seam, the whole-run fixes), and every seam; the report names the screens it skipped and the check that covered each._

## Seams

- <Ticket A> changes <thing>; <ticket B> reads it. Named check for the second merger: "<what to confirm on the merged code>". The sweep opens <page> on <data>.
- A check that greps names the file it greps, not a folder that holds files outside the run's tickets (a `grep 'confirm(' src/routes/account` also catches `account/history/`, which no ticket changed).

## Out of scope, even if shown as ready

- <tickets or folders>
- <ticket NN> names <other repo> too: build this repo's boxes only; it ends `ready-for-human`.

## Tickets elsewhere that this run unblocks

- <#n> (from the `blocks:` line of `issues.py chain`), blocked by <#n>. Closing the blocker clears the link; the issue keeps its status, and a comment says it waits on this PR reaching `main`.
- PR: if `gh pr create --draft ...` is refused, the run goes on and the report asks the user to open it.

## Final sweep

- <screen>, <screen>, <screen>: three sizes.
- <where a package is released: the packed-app check, on the tip that will merge>
- <each state only a fault or timing shows (an error page, a spinner, a draft lost with its tab): how the tester reaches it (a fault switch, a slowed request, a closed tab), or "not reachable" here, so the report doesn't first find it unchecked at the end>.
- <where a scheduled job is to fail or be refused (a service down): the seed rows that give the job work, and that no other limit trips first. On an empty database a job with nothing to do passes>.
- <where the scheduled jobs are run once to see that none throws: the stand-ins that must be up for it (the fake sign-in, a service fake), and the jobs expected to refuse with the keys unset. A job that fails because a stand-in was down has not been checked>.
