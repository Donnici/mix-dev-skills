---
name: mix-overview
description: "Write and update a feature's overview.md, the one-page tracking document for whoever orchestrates it: goal, risks, strengths, weaknesses, alternatives, the PRs with their status, and next actions, every claim sourced and written plainly. The only skill that writes overview.md. Use when the user asks for or about a feature's overview or progress document, and when mix-plan, mix-tasks, mix-implement, mix-pr, mix-land, or mix-housekeep reach a transition (plan written, tasks written, PR started, opened, or merged)."
argument-hint: "[create | prs | status] [feature dir] [PR] [pendente | em andamento | em revisão | mesclado] [url] [measured size] [note]"
---

# Overview

Keep one short document per feature that tells a reader, in under two minutes, what the feature
is for, what can go wrong, and which PRs are done and which are left. The document is
`<feature>/overview.md`; no other skill writes it.

**Context**: call the Skill tool with `mix-scope` to resolve the project and its `specs/` folder.
**Feature**: the folder passed as argument, else the one the calling skill works on; none → ask
which. A git repo is not required.

## The document

Shape: [overview-template.md](overview-template.md) (a `templates/overview-template.md` in the
project's `mix-dev-skills/` folder wins). Every write follows these rules:

- **Sourced claims only**: each item names the artifact it comes from (`spec.md`, `plan.md`,
  `tasks.md`, `state.yml`, a PR). A claim no artifact supports stays out.
- **No repetition**: each fact lives in one section; the others refer to it.
- **User's language**: headings and status values stay as in the template; the text is in the
  language the user writes in.
- **Clear writing**: apply the structural rules and the checklist of
  [CLEAR-WRITING.md](CLEAR-WRITING.md) to every sentence you write.
- **Only your sections change**: each operation below rewrites the sections it names and the
  **Updated** line, and keeps the rest of the file as it is.

**Done when** the file matches the template's headings and every item carries a source.

## Operations

### `create <feature>`

Called by `mix-plan` after `plan.md` is written. Read `spec.md` and `plan.md`, then write
**Objetivo** (Problem Statement and Solution), **Riscos e pontos de atenção** (plan Risks, open
`[NEEDS CLARIFICATION]` markers, Complexity Tracking), **Pontos fortes** and **Pontos fracos**
(the plan's Decisions and Constitution Check), **Alternativas consideradas** (the rejected options
in Decisions), **Próximas ações** (from `state.yml` `next_step`), and **Fontes**. Leave the PRs
table with its header only. On an existing file, rewrite these sections and keep the PRs table and
its notes.

**Done when** each of those sections has sourced items or "—".

### `prs <feature>`

Called by `mix-tasks` after `tasks.md` is written. Read `tasks.md`: one row per PR section in
merge order (number, repo, goal, dependencies, estimated size, status `pendente`, link "—").
Without `per-pr`, one row for the feature, with the repos it touches. A row that already has a
status other than `pendente` or a link keeps them. Rewrite **Próximas ações** and add `tasks.md`
to **Fontes**.

**Done when** every PR section in `tasks.md` has exactly one row.

### `status <feature> <PR> <status> [url] [measured size] [note]`

Called by `mix-implement` (`em andamento`), `mix-pr` (`em revisão` with the URL), and `mix-land`
or `mix-housekeep` (`mesclado`). Status is one of `pendente`, `em andamento`, `em revisão`,
`mesclado`. Change that row's status and measured size when given, and add the link (a row with several
repos keeps one link per repo); a note goes on
the **Notas** line as `PR <n>: <note> (<date>)`, for example the user's ok for a PR over the size
ceiling. Then rewrite **Próximas ações** from the PRs table and `state.yml` `next_step`: the PR in
progress or under review first, then the next `pendente` PR and what it waits on.

**Done when** the row shows the new status and **Próximas ações** agrees with the table.

### No `overview.md` yet

`prs` or `status` on a feature with no `overview.md` runs `create` first from the artifacts
present (sections without a source read "—"), then `prs` when `tasks.md` exists, then the
operation asked.

## Report

One line to the caller: the file path, the operation, and the sections changed. When the user
called the skill directly, also show the PRs table and **Próximas ações**.
