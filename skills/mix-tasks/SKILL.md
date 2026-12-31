---
name: mix-tasks
description: "Break the plan into tasks.md: vertical slices per user story, prefactor first, each task naming its file, its exemplar to mirror, and its blockers. Spec Kit's tasks merged with to-tickets."
disable-model-invocation: true
argument-hint: "[feature dir]"
---

# Tasks

Turn `plan.md` into a dependency-ordered `tasks.md` that an agent can execute task by task without
re-reading the whole spec.

**Context**: call the Skill tool with `mix-scope` to resolve the project: its repos (one or
several) and the paths to the constitution, architecture docs, glossary, ADRs, and specs folder.
A git repo is not required.

**Feature**: the folder in the project's `specs/` passed as argument; else the one whose spec
**Delivery** line names the current git branch; else the most recently modified one. Confirm it in one line. Requires
`spec.md` and `plan.md`; if either is missing, name the skill to run.

## 1. Load

`plan.md` and `spec.md` (required); `data-model.md`, `contracts/`, `research.md` if present; the
constitution; the architecture doc for golden files.

## 2. Slice

Organise by **user story**, in priority order. Each story phase is a **vertical slice**: a narrow
but complete path through every layer it needs (data, logic, interface, UI, its tests), so that
when the phase is done the story works and can be demonstrated alone. Never slice horizontally
("all models", then "all services").

- **Prefactor first.** Changes the plan flagged to make the feature easy go in Phase 1, with no
  behaviour change.
- **Foundation** holds only what every story needs. Something one story needs lives in that story.
- **Tests** come only from the plan's **Test Seams**: one test task per seam-behaviour pair, placed
  before the implementation it drives. No test-per-file tasks, no test tasks for seams the plan did
  not agree.
- **Wide refactors** (one mechanical change touching many call sites) use **expand–contract**:
  add the new form beside the old, migrate call sites in batches (one task each), then remove the
  old form in a task blocked by every batch.
- **Multi-repo stories** follow the plan's **Order of Change** inside the story: the contract
  task first, then provider tasks, then consumer tasks (in parallel with the provider when the
  plan builds consumers against a contract mock), then one integration task that verifies the
  story end to end across the repos.
- Each task fits one focused work session and one repo; split anything larger.

**With `per-pr`** (the spec's Delivery strategy), group the sliced tasks into PRs:

- Each PR holds tasks of one repo, under one goal a reviewer can follow; each task sits in
  exactly one PR and keeps its `[US#]`. A multi-repo story becomes one PR per repo, in the plan's
  **Order of Change**.
- Order the PRs for merge; a PR depends only on earlier PRs (`Depends on`).
- Estimate each PR in files and lines: read the `size` rule of `mix-pr` (its limits, defaults,
  and excluded files) through the Skill tool, running no action. With no code yet, count the
  files each task names and the lines the task adds or changes, sized after its exemplar; no
  exemplar → a rough guess, marked `~`. Leave out the excluded files.
- The PR sections replace the phases (prefactor and foundation tasks go into the first PRs), and
  each PR ends with its own Hardening task.

**Done when** every task is in one PR and every PR has a repo, a goal, an estimate, and its
dependencies.

## 3. Write each task

Use `mix-dev-skills/templates/tasks.md` when the project has one, else
[tasks-template.md](tasks-template.md). Every task:

- Starts with `- [ ] T###`, numbered in execution order.
- Names its repo (`[api]`, `[web]`) in multi-repo projects.
- Is one imperative action on named files (`in src/features/orders/api.ts`).
- Names the exemplar to **mirror** from the plan's Prior Art or the architecture's golden files.
- Quotes data constraints verbatim from the data model (max length, required, enum values), so
  they are not left to implementation-time judgement.
- Lists its blockers with `(after T###)` when they are not simply the previous phase.
- Marks `[P]` only when it touches different files from every unfinished task it could run with.

Always end with the **Hardening** phase from the template. With `per-pr`, each PR ends with its
own Hardening task instead, and the Final Phase lists the hardening checklist without task IDs.

## 4. Review with the user

Present the breakdown as a compact list per phase (per PR with `per-pr`): task, blockers, what it
delivers. Ask:

- Is the granularity right (too coarse / too fine)?
- Are the blockers real: does each task depend only on what genuinely gates it?
- Is the MVP (usually US1) the right first cut?
- With a per-story strategy: is each story phase a reviewable PR on its own? Split a story whose
  phase would produce an oversized PR; merge stories too small to be worth a PR.
- With `per-pr`: for each PR estimated above `target_lines`, `max_lines`, or `max_files`, propose
  a split and where to cut. For a PR the user keeps above any of them, note the user's reason:
  step 6 records it as their ok.

Iterate until approved, then write `tasks.md`.

## 5. Tickets and delivery

Read the spec's **Delivery** line and the config's `tracker` block.

- **Stories marked "to create"** with a tracker configured and `create_tickets` not `never`:
  draft one ticket per story (title, the story sentence, acceptance criteria as a checklist,
  link to the spec when in-repo). Show the drafts and create them only after the user confirms,
  with whatever this session offers for that tracker (an MCP server, `gh issue create`,
  `glab issue create`, a CLI from `tracker.notes`). Nothing available → write the drafts to
  `<feature>/delivery.md` and ask the user for the codes once they exist.
- **No tracker** but the patterns use `[ticket]` → ask the user for each story's code.
- Fill each story phase's **Delivery** line: ticket, the branch it will ship from (the story
  branch for `per-story` strategies, resolved through the `mix-pr` naming rules; the feature
  branch for `single`; "none" without git), and the repos it touches (one PR per repo). Update the spec's Delivery line with the codes.
- With `per-pr`, fill each PR section's **Delivery** line instead: its repo, its branch from
  `pr_branch_pattern` through the `mix-pr` naming rules, and its base (the base branch, or the
  branch of the PR it depends on); "none" without git. Update the spec's Delivery line with the
  codes as above.

## 6. Record state

Write `state.yml` in the feature folder, next to `spec.md`, creating it when missing:

```yaml
status: Tasked
next_step: /mix-analyze
```

When the file exists, change only these two values and keep every other key (such as `prs`)
and comment.

Then, in every strategy, call the Skill tool with `mix-overview` `prs <feature>` to write the PRs
table of `overview.md` (one row without `per-pr`). Right after it, for each PR the user kept above
a limit in step 4 whose **Notas** in `overview.md` have no `PR <n>: ok:` yet, call `mix-overview`
`status <feature> pr=<n> state=<current> note="ok: <reason>"`, with `<current>` the state its
row shows in the PRs table in argument form (em andamento → `em-andamento`, em revisão →
`em-revisao`, `pendente` and `mesclado` as they are), so the ok lands in **Notas** without
changing the row. Notes only
append: a PR that already has an ok is skipped, and a changed reason goes into the report for
the user to edit by hand. A failure there goes into the report and leaves `tasks.md` as it is.

**Done when** `state.yml` holds these values, each `mix-overview` call (`prs`, then one `status`
per ok) is done or its failure is in the report, and the report names the same next step.

## 7. Report

Path, task count per phase and per story, parallel opportunities, MVP scope, tickets created or
collected, the branch/PR each story ships in (with `per-pr`: each PR with its repo, estimate, and
dependencies), and the next step: `/mix-analyze` (recommended, the same as `next_step`) or
`/mix-implement`.
