---
name: mix-overview
description: "Write and update a feature's overview.md, the one-page tracking document for whoever orchestrates it: goal, risks, strengths, weaknesses, alternatives, the PRs with their status, and next actions, every claim sourced and written plainly. The only skill that writes overview.md. Use when the user asks for or about a feature's overview or progress document, and when mix-plan, mix-tasks, mix-implement, mix-pr, mix-land, or mix-housekeep reach a transition (plan written, tasks written, PR started, opened, or merged)."
argument-hint: "create|prs <feature> · status <feature> pr=<n> state=<pendente|em-andamento|em-revisao|mesclado> [url=<url>] [size=<files>/<lines>] [note=\"...\"]"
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

- **Template guidance stays out**: drop every HTML comment and `[PLACEHOLDER]` of the template.
- **Sourced claims only**: each item names the artifact it comes from (`spec.md`, `plan.md`,
  `tasks.md`, `state.yml`, a PR). A claim no artifact supports stays out; a section left empty
  reads "nenhum registrado".
- **No repetition**: each fact lives in one section; the others refer to it. A fact two sources
  state (a plan Risk that is also a Decision's cost) goes in the first section that takes it.
- **User's language**: headings stay as in the template; the text is in the language the user
  writes in.
- **Clear writing**: apply the structural rules and the checklist of
  [CLEAR-WRITING.md](CLEAR-WRITING.md) to every sentence you write.
- **Only your sections change**: each operation rewrites the sections it names, keeps the rest of
  the file, and appends one line to **Histórico**, keeping the last 5:
  `<date> · <operation> · PR <n>` (or `—`), the operation written as `create`, `prs`, or
  `status` plus the state in full (`status em andamento`), as in the PRs table. A `status` call
  that changes the state appends only the `status` line, even when it carries a `note`. One that
  keeps the row's state appends `<date> · note · PR <n>` when it carries a `note`, and no line
  otherwise.

**Done when** the file has the template's headings, no template guidance, and every item carries
a source.

## Operations

Arguments after the feature are named (`key=value`); quote a value with spaces.

### `create <feature>`

Called by `mix-plan` after `plan.md` is written. Read `spec.md`, `plan.md`, and `state.yml`, then
write each section from these sources only:

| Section | Source |
|---------|--------|
| **Objetivo** | spec Problem Statement and Solution |
| **Riscos e pontos de atenção** | plan Risks |
| **Pontos fortes** | plan Prior Art & Reuse, and the reason each plan Decision gives |
| **Pontos fracos** | plan Complexity Tracking, and the cost each plan Decision accepts as a trade-off |
| **Alternativas consideradas** | the options plan Decisions reject, with the reason |
| **Próximas ações** | `state.yml` `next_step` |
| **Fontes** | every file read |

Leave the PRs table with its header only. On an existing file, rewrite these sections and keep
the PRs table and its notes.

**Done when** each of those sections has sourced items or "nenhum registrado".

### `prs <feature>`

Called by `mix-tasks` after `tasks.md` is written. Read `tasks.md`: one row per PR section in
merge order (number, repo, goal, dependencies, estimated size, status `pendente`, link "—").
Without `per-pr`, one row numbered `1` for the feature, with the repos it touches. A row that
already has a status other than `pendente`, a measured size, or a link keeps them. Rewrite
**Próximas ações** and add `tasks.md` to **Fontes**.

**Done when** every PR section in `tasks.md` has exactly one row.

### `status <feature> pr=<n> state=<state> [url=<url>] [size=<files>/<lines>] [note="..."]`

Called by `mix-implement` (`em-andamento`, `size=` once measured), `mix-pr` (`em-revisao`,
`url=`), and `mix-land` or `mix-housekeep` (`mesclado`).

| Argument | Meaning |
|----------|---------|
| `pr` | the PR section's number in `tasks.md` (e.g. `2`); without `per-pr`, every PR uses `1` |
| `state` | `pendente`, `em-andamento`, `em-revisao`, `mesclado`, written in the table as pendente, em andamento, em revisão, mesclado |
| `url` | added to the Link cell, never replacing a link already there: row `1` collects one link per PR (several repos, or several story PRs in one repo); a URL already in the cell is not added again |
| `size` | the measured size the caller got from `mix-pr` `size`, written as `N arquivos, N linhas`; this skill measures nothing |
| `note` | added to **Notas** as `PR <n>: <note> (<date>)`; the user's ok for a PR above `target_lines`, `max_lines`, or `max_files` is `note="ok: <reason>"` |

Check the arguments first, in this order. A `state` outside the four values → change nothing, and
tell the caller. An empty PRs table → run `prs` when `tasks.md` exists. Still no row `pr=<n>` →
change nothing else, and tell the caller the row is missing.

Change that row, then rewrite **Próximas ações** from the PRs table and `state.yml` `next_step`:
the PR in progress or under review first, then the next `pendente` PRs and what they wait on.

**Done when** the row shows the new state and **Próximas ações** agrees with the table, or the
caller got the failed argument and the file is unchanged.

### No `overview.md` yet

`prs` or `status` on a feature with no `overview.md` runs `create` first from the artifacts
present, then `prs` when `tasks.md` exists, then the operation asked.

## Report

One line to the caller: the file path, the operation, and the sections changed. When the user
called the skill directly, also show the PRs table and **Próximas ações**.
