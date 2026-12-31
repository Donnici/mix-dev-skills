---
name: mix-implement
description: "Execute tasks.md task by task, across every repo the feature touches: read the exemplar before writing, use installed libraries, test-first at agreed seams, honour the contracts, then prune tests, strip comment noise, and self-review. Never pushes or opens PRs. Spec Kit's implement merged with implement + tdd."
disable-model-invocation: true
argument-hint: "[feature dir] [task range, e.g. T001-T010 or US1]"
---

# Implement

Build what `tasks.md` describes, so that the diff in each repo looks like it was written by
someone who has worked there for years: same patterns, same libraries, no noise.

**Context**: call the Skill tool with `mix-scope` to resolve the project: its repos (one or
several) and the paths to the constitution, architecture docs, glossary, ADRs, and specs folder.
A git repo is not required.

**Feature**: the folder in the project's `specs/` passed as argument; else the one whose spec
**Delivery** line names the current git branch; else the most recently modified one. Confirm it in one line. No
`tasks.md` → point to `/mix-tasks`. An optional task range limits the run (`T001-T010`, `US1`).

## Hard rule: nothing leaves the machine

This skill **never pushes and never opens, updates, or comments on a PR**, and never asks
`mix-pr` to. Commits are local and happen only after the user explicitly approves each one. When
a unit is ready, report it and tell the user they can run `/mix-pr` when they choose.

## 1. Load

Read in full: `tasks.md`, `plan.md`, the constitution, and the architecture doc of every repo the
tasks touch (plus the system architecture doc for multi-repo projects). Read `spec.md`,
`data-model.md`, `contracts/`, and the glossary when present. The constitution applies to every
line you write in this session; re-read it if the session gets long.

**Checklist gate**: if `checklists/` has unchecked items, show a table (checklist / total / checked
/ unchecked) and ask whether to proceed. Never edit checklist files.

**Baseline**: in each repo touched, bring up what its architecture doc's **Local environment**
lists, then run the gates from its **Commands** table once before changing anything and note
pre-existing failures, so they are not mistaken for yours. A setup step you had to discover (a
service, env var, database name, port) goes into that **Local environment** table, with the
user's approval, so the next session starts from it.

**Change tracking**: per repo, with git, note the starting commit (`git rev-parse HEAD`) and any
files already dirty; the diff since then is "this feature's diff" in that repo. Without git, keep
a `## Files touched` list at the end of `tasks.md` (`<repo>:<path>`), adding each file as you
create or edit it; that list is the diff for hardening and review.

**Delivery**: read the spec's **Delivery** line and each story's Delivery line in `tasks.md`.
Strategy `single` → work on the feature branch in each repo touched (create it through `mix-pr`
`branch` if missing, after the user confirms the name). Per-story strategies → each story works
on its own branch (step 2). `per-pr` → each PR section of `tasks.md` is a delivery unit with its
own branch, and a run covers one PR (step 2). Without git, skip every branch and commit step.

## 2. Work the tasks

In order, respecting `(after T###)` blockers and phase checkpoints. Each task names its repo
(`[api]`, `[web]`); run its commands from that repo's folder. With a per-story strategy, switch
to the story's branch in each repo before its first task there, creating it through `mix-pr`
`branch` (from the base branch, the feature branch when stacked, or the blocking story's branch).
Never switch branches over uncommitted work: stop and ask.

With `per-pr`, the current PR is the first PR section in merge order with open tasks. Its row in
`overview.md` reads mesclado → stop and ask, proposing to move those tasks to a new PR section;
the row stays mesclado. Before its first task, check the previous PR (PR 1 has none and starts
at once): its Delivery line records no PR → ask for the URL of the PR the user opened by hand,
accepted only with `/pull/<n>` or `/merge_requests/<n>` and the host and repo path of `git remote
get-url origin`, compared without `.git`, user, or port, the host case-insensitively (so SSH
`git@host:o/r.git`, `ssh://git@host:port/o/r.git`, and GitLab subgroups `g/sub/r` match; else ask
again), and record it: that Delivery line, `prs` in `state.yml` (not added twice), and
`mix-overview` `status <feature> pr=<previous> state=em-revisao url=<url>`; no URL → stop and name
`/mix-pr`. A PR recorded → unless its row in `overview.md` reads mesclado, ask whether the user
reviewed it and start only on a yes (no merge is needed). Then create the branch through `mix-pr`
`branch`, which picks the base.

When a delivery unit starts (a story, a PR section, or the first task with `single`) in a feature
with a `plan.md`, call the Skill tool with `mix-overview` `status <feature> pr=<n>
state=<state>`; `<n>` is the PR section's number with `per-pr`, else `1`. `<state>` comes from
the row's state, so the row never moves back: pendente and em andamento → `em-andamento`, em
revisão → `em-revisao`, mesclado → `mesclado`. A failure there goes into the report and
leaves the work as it is.

For **each task**:

1. **Read the prior art.** Open the task's `mirror` exemplar and every file the task edits. No
   exemplar named → search the task's repo for the closest file of the same kind and read it.
   Note its structure, naming, imports, error handling, and test style; your code follows them.
   Then find the tests that already cover each function you will edit and name the invariants
   they enforce (call order, locks, permissions, valid flag or config combinations); your change
   keeps every one of them.
2. **Check what's installed.** Before writing any capability (formatting, validation, requests,
   state, dates, ids, retries, styling), look it up in that repo's **Libraries to use** and its
   manifest. Use the installed library and the repo's wrapper around it. Search for an existing
   helper before writing a new one. A new dependency is never added here: stop and ask.
3. **Honour the contract.** Code on either side of a repo boundary matches the plan's contract
   exactly: route, method, field names, types, optionality, error shapes, auth. Providers expose
   it, consumers call it through the repo's existing client. A contract that turns out wrong is
   changed in the plan first, with the user, then on both sides.
4. **Test tasks** go red first: write the test at the agreed seam, run it, see it fail for the
   right reason. **Implementation tasks** write the least code that turns it green. Call the Skill
   tool with `mix-testing` the first time you write a test in the session.
5. **Write the simplest version.** Direct code, no speculative parameters, no abstraction with a
   single implementation, no defensive checks for states the types or callers rule out. Names
   explain *what*; a comment appears only for a non-obvious *why*, in one line.
6. **Stay in scope.** Touch only what the task needs. A problem you notice elsewhere becomes a note
   for the report, not an edit.
7. **Verify.** Run the repo's formatter, then its lint and typecheck over the whole package (the
   commands in its **Commands** table, at the scope CI runs them), and the affected test
   file(s). Fix before moving on.
8. **Mark** the task `[X]` in `tasks.md`.

When a task turns out wrong (the plan missed something, the exemplar doesn't fit, a blocker is
missing), stop and tell the user what you found and what you propose. Do not silently redesign.
The same applies when the code cannot deliver a requirement as the spec states it (the session
model, a platform limit): stop, say which part is achievable, and let the user decide; a partial
delivery is reported as partial, never described as complete.
A failing sequential task halts the run; for `[P]` tasks, finish the others and report the failure.

A bug that survives one fix attempt (a test still red, a symptom the user still sees) goes to
the `mix-diagnose` skill, through the Skill tool, before a second attempt.

Large features may run work through implementer subagents, one per repo or per story. Brief them
with **pointers** (feature folder, task IDs, repo path, constitution and architecture paths), not
copies; require them to follow this section's per-task steps and the hard rule above. When a repo has a code graph (the `mix-graph` skill), add its briefing line to each subagent, so it asks the graph before grep.
Before reading the prior art of a task, ask the graph for the exemplar's callers and the symbols
it touches (`mix-graph`); sync the graph after editing code in an area you will query again.

## 3. Harden

At each **delivery boundary** (the end of every story with a per-story strategy, of every PR
section with `per-pr`, or after the last task with `single`), over that unit's diff in every repo
it touched:

1. **Quality gates.** Full suite and all gates per repo; everything green except baseline failures.
2. **Test pruning pass** from the `mix-testing` skill over every test the unit added or changed.
   Delete, merge, and rewrite as it says; re-run the suite.
3. **Comment pass**: list every comment line the diff adds. Keep only those that explain a
   non-obvious why in one or two lines. Remove narrating comments, commented-out code,
   change-history notes, comments addressed to the reviewer, docblocks restating the signature.
4. **Leftovers**: remove debug logs, unused imports and exports, dead branches, unreferenced files.
5. **Self-review**: call the Skill tool with `mix-review` with `--fix`, scoped to this unit's diff
   and its story. Fix every blocking finding and every one you agree with; list the rest with your
   reason. Re-run the gates.
6. **Measure** (`per-pr` only): call the Skill tool with `mix-pr` `size` for the PR's repo against
   the base its branch was cut from. Over `max_lines` or `max_files` → stop and propose a split
   (which tasks move to a new PR section); go on only on an explicit yes. Then call the Skill
   tool with `mix-overview` `status <feature> pr=<n> state=<state> size=<files>/<lines>`
   (`<state>` as in section 2), adding `note="ok: <reason>"` for a yes when the overview
   **Notas** have no `PR <n>: ok:` yet.
7. **Offer a local commit** (git only): show, per repo, the files and the commit message from the
   `mix-pr` naming rules, and ask. When the spec lives in that repo, write `state.yml` first
   (section 4) and include it. Commit only on an explicit yes. Then continue to the next story,
   or stop if the user declined and the next story needs a different branch. With `per-pr`,
   stop after the commit: the next PR starts in a new run (step 2).

## 4. Record state

Write `state.yml` in the feature folder, next to `spec.md`, creating it when missing, including
when the run halts early. With open tasks in `tasks.md`, counting every task whatever range this
run covered:

```yaml
status: Implementing
next_step: /mix-implement
```

With every task done, `status: Implemented` and `next_step: none`. With `per-pr`, a run that
reached a PR boundary writes `next_step: /mix-pr`, whatever tasks remain; `status` still follows
the task count. When the file exists,
change only these two values and keep every other key (such as `prs`) and comment.

**Done when** `state.yml` matches the task count and the report names the same next step.

## 5. Report

Tasks completed; files changed per repo; with `per-pr`, the PR's measured size; tests added /
deleted / merged in the pruning pass; comments removed; review findings fixed vs left (with
reasons); local commits made; branches
ready to push and the command to do it (`/mix-pr`); things noticed out of
scope; deviations from the plan; and the next step, the same as `next_step`.
