<!--
Guidance for mix-overview. Every HTML comment in this template is removed when the document is
written; nothing inside one reaches overview.md.
- Headings stay as below; the text is in the user's language.
- Every item ends with its source in parentheses: (spec.md "Problem Statement"),
  (plan.md "Decisions"), (tasks.md PR 2). No source -> the item stays out.
- Each fact appears in one section only.
- A section with nothing sourced reads "nenhum registrado".
-->
# Overview: [FEATURE NAME]

**Input**: `specs/[###-feature-name]/`

## Objetivo

[One to three sentences: the problem and what the feature delivers.] ([source])

## Riscos e pontos de atenção

- [Risk, and its mitigation when the plan names one] ([source])

## Pontos fortes

- [A gain the plan states] ([source])

## Pontos fracos

- [A violation the plan accepts, or the cost of a trade-off, and why] ([source])

## Alternativas consideradas

- [Rejected option]: [why it was rejected] ([source])

## PRs

| # | Repo | Objetivo | Depende de | Tamanho (estimado / medido) | Status | Link |
|---|------|----------|------------|-----------------------------|--------|------|
| [n] | [repo] | [goal from the PR section] | [PR # or —] | [~N arquivos, ~N linhas] / [N arquivos, N linhas or —] | [pendente] | [URL or —] |

<!-- Notas line: only when a status call carried a note; omit the line otherwise. -->
Notas: [PR n: note (YYYY-MM-DD)]

## Próximas ações

1. [Next concrete step, who runs it, and the command when there is one] ([source])

## Fontes

- `[file]`: [what was read from it]

## Histórico

<!-- The last 5 operations, oldest first; drop the oldest past 5. -->
- [YYYY-MM-DD] · [create | prs | status <state> | note] · [PR n or —]
