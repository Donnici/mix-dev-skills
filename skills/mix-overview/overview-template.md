# Overview: [FEATURE NAME]

**Input**: `specs/[###-feature-name]/` (spec.md, plan.md, tasks.md, state.yml)
**Updated**: [YYYY-MM-DD] by [calling skill or operation]

- Headings stay as below; the content is in the user's language.
- Every item ends with its source in parentheses: `(spec.md "Problem Statement")`,
  `(plan.md "Decisions")`, `(tasks.md PR 2)`. No source → the item stays out.
- Each fact appears in one section only; a later section links back instead of restating it.
- A section with nothing sourced reads "—".

## Objetivo

[One to three sentences: the problem and what the feature delivers.] ([source])

## Riscos e pontos de atenção

- [Risk or open point, and its mitigation when the plan names one] ([source])

## Pontos fortes

- [What the chosen approach does well] ([source])

## Pontos fracos

- [Known limit, cost, or debt the approach accepts] ([source])

## Alternativas consideradas

- [Rejected option]: [why it was rejected] ([source])

## PRs

| # | Repo | Objetivo | Depende de | Tamanho (estimado / medido) | Status | Link |
|---|------|----------|------------|-----------------------------|--------|------|
| [1] | [repo] | [goal from the PR section] | [PR # or —] | [~N files, ~N lines] / [measured or —] | [pendente] | [URL or —] |

Status: `pendente` · `em andamento` · `em revisão` · `mesclado`. Without `per-pr`, one row for
the whole feature.

Notas: [only when a `status` call carried a note, e.g. the user's ok for a PR over the ceiling;
`PR [#]: [note] ([date])`. Omit the line when there are none.]

## Próximas ações

1. [Next concrete step, who runs it, and the command when there is one]

## Fontes

- `[file]`: [what was read from it]
