---
name: mix-pr
description: Ship work as pull requests in one run, with no approval step - branch, commit, push, and open the PR (one per repo touched; single, per-story, stacked story, or per-pr size-bounded PRs), then report each PR's link, title, and body. Also the single owner of branch, commit, and PR naming. Use when the user runs /mix-pr or asks to open a PR, ship, or push, and whenever another mix-* skill needs a branch, a commit, a name, or a PR size.
argument-hint: "[branch | commit | size] [feature dir] [story] [repo]"
---

# Branches & PRs

The single owner of naming and delivery conventions. Every branch, commit, and PR name comes from
the config, never from habit.

**Context**: call the Skill tool with `mix-scope` for the project config (its repos, `git` and
`tracker` blocks). Nothing configured → `spec/[NNN]-[slug]`, PR branches
`spec/[NNN]-[slug]-[pr]`, strategy `single`, PR title `[type]: [title]`, conventional commits.

## Who triggers what

- **`/mix-pr` (no action), or the user asking in their own words to open a PR, ship, or push**:
  that request is the approval. Run **ship** end to end with no confirmation step, then show the
  result. Changes to title or body come afterwards, when the user asks in the chat.
- **`mix-ticket` or `mix-land` calling ship** while carrying the user's own request to open the
  PR or push (in their words, earlier in the session): that request is the approval; run ship.
- **`branch` / `commit` requested by another skill**: local only; the calling skill owns the
  user's approval. Push and PR never start from another skill's request: answer it with the
  command to run (`/mix-pr`) and stop.

## Ship (default)

Per repo touched by the current work (repos with no changes get nothing):

0. **Preflight**, once per run, before touching anything: `gh auth status` (or `glab auth
   status`), `gh api rate_limit --jq .resources.core.remaining`, and, when the repo signs
   commits (`git config commit.gpgsign` is `true`), a signing probe:
   `git commit-tree HEAD^{tree} -S -m probe` (it creates no ref). A failure → stop and report
   what to fix (re-auth, unlock the key agent such as 1Password, wait for the rate-limit reset)
   before any commit.
1. **Branch**: on the base branch → resolve the name and create it (`branch`). On any other
   branch → keep it.
2. **Commit**: uncommitted changes → `commit` them. Files that clearly do not belong to the work
   (secrets such as `.env`, build output, unrelated strays) stay unstaged and go in the report.
3. **Push**: `git -C <repo> push -u origin <branch>`, then confirm
   `git -C <repo> ls-remote origin <branch>` returns the local `HEAD` SHA. A mismatch is a
   failed push: no PR is opened or updated on a stale commit.
4. **PR**: open it (`pr`). A PR already open for the branch → update its title and body instead
   of opening a second one.
5. **Report**, per PR:

   ```text
   <repo> → <PR URL>
   Title: <title>
   <body, verbatim>
   ```

   Then list files left unstaged, and close with: "Want a different title or description? Tell
   me what to change and I update the PR."

Values that would otherwise be asked (`[ticket]`, unknown variables) are inferred from the
branch name, spec, or commits; ask only when no source has them, in one question, before step 1.
`[type]` is inferred without confirmation.

With `per-pr`, ship opens only the current PR (see Delivery strategies) and leaves the later PRs
untouched; their branches are created when their work starts.

Stop and report only on: a failed preflight, a failed push (rejected, no remote, remote SHA not
the local one), no changes and no commits ahead of
the base, or a merge conflict. Never force-push.

**Edits after the report**: on request, `gh pr edit <n> --title ... --body-file ...` (or
`glab mr update`); show the new title and body.

## Git is optional

- `git.enabled: false`, or a repo is not a git repo → touch no git there. Write the planned
  branch names, commit messages, and PR titles/bodies to `<feature>/delivery.md` for the user to
  apply by hand, and continue the calling flow.
- Git but no `gh` / `glab` (or not authenticated) → for PRs, print the title and body ready to
  paste, and the compare URL when the remote is known.

## Multi-repo

A feature touches one or more repos. Branches and PRs are per repo: the same branch name in every
repo the feature (or story) touches, one PR per repo. Each PR body links its sibling PRs and says
the merge order (provider before consumer: api → bff → web, per the system architecture doc's
order of change). Repos the feature doesn't touch get no branch.

## Resolving a name

Patterns are fixed text plus `[variables]`:

| Variable | Source |
|----------|--------|
| `[NNN]` | feature folder number |
| `[slug]` | feature short name |
| `[story]` | story id + short name, e.g. `us1-login` |
| `[pr]` | PR number + short name from its `tasks.md` section, e.g. `pr1-base` |
| `[title]` | feature or story title, sentence case |
| `[type]` | inferred (feat, fix, chore, refactor, docs, test, perf) |
| `[ticket]` | from the branch, spec, or commits, else asked; validated against `tracker.key_example` |
| any other | inferred when a source has it, else asked |

Values already recorded in the spec's **Delivery** line or the story's Delivery line in
`tasks.md` are reused, never asked twice. Every asked value is written back there.

## Delivery strategies

From `git.strategy`, unless overridden for this feature in the spec's Delivery line:

- **single**: one branch from the base branch using `branch_pattern`; one PR per repo at the end.
- **per-story**: per story, a branch from the base using `story_branch_pattern`; one PR per repo
  when the story is done. A story depending on an earlier one branches from that story's branch
  and says so in the PR body.
- **per-story-stacked**: a feature branch from the base using `branch_pattern` with a draft macro
  PR; story branches from the feature branch, each PR targeting it. The macro PR is marked ready
  when every story PR is merged into it.
- **per-pr**: `tasks.md` groups the tasks into PRs, each in one repo, in merge order. Per PR, a
  branch using `pr_branch_pattern` (see `branch`), and one PR when its tasks are done. The
  current PR is the first in merge order whose tasks are done and whose Delivery line records no
  PR yet; ship opens that one only.

## Actions

**branch**: resolve the name, then in each repo touched `git -C <repo> switch -c <name> <base>`.
If it exists, switch to it. Never switch over uncommitted work that belongs to another branch.
With `per-pr`, `<base>` is the base branch for a PR with no dependency, and the branch of the PR
it depends on while that PR is unmerged (`gh pr view <branch> --json state`; no PR found counts
as unmerged; no `gh` → ask). When that PR is already merged, warn that the base must be the base
branch, then `git -C <repo> fetch origin <base branch>` and branch from `origin/<base branch>`.
The same warning applies when this PR's branch already exists and was cut from the merged one.

**commit**: per repo, stage only the files the current task or story touched (check
`git status` for strays; never stage everything blindly). Message per `commit_style`:
`conventional` → `<type>(<scope>): <summary>`; `ticket-prefix` → `<ticket> <summary>`; `free` →
a plain summary. Imperative mood, under 72 characters; a body only for a non-obvious why.

**push**: `git -C <repo> push -u origin <branch>` for each repo touched.

**size**: read-only; any skill may call it. Input: a repo and a base ref, or "working diff".
Limits and patterns come from `git.pr_size` in the project's `mix.yml`; a missing key takes the
default below. Patterns are gitignore-style globs.

| Key | Default |
|-----|---------|
| `target_lines` / `max_lines` / `max_files` | 500 / 600 / 20 |
| `exclude.tests` | `**/*.test.*`, `**/*.spec.*`, `**/__tests__/**`, `**/tests/**`, `**/test/**` |
| `exclude.migrations` | `**/migrations/**`, `**/migrate/**` |
| `exclude.lockfiles` | `*.lock`, `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `go.sum` |
| `exclude.generated` | `**/generated/**`, `**/*.gen.*`, `**/__snapshots__/**`, `**/*.pb.go` |

1. Set `<from>` to `git -C <repo> merge-base <base ref> HEAD`, or `HEAD` for a working diff.
   List the changes with `git -C <repo> diff --numstat --no-renames <from>` (uncommitted changes
   included); a binary file (`-` in numstat) counts 0 lines. Add each untracked file from
   `git -C <repo> ls-files --others --exclude-standard`, its line count as additions.
2. Exclude a file when its path matches an `exclude` group (the reason is the group name) or
   its first 5 lines carry `@generated` or `DO NOT EDIT` (reason `generated`). The source a
   generated file comes from stays counted.
3. Sum additions + deletions of the files left: that is `lines`; their count is `files`.
4. Report, per repo:

   ```text
   <repo> vs <base ref | working diff>: <files> files, <lines> lines
   Over target (<target_lines>): yes|no · Over ceiling (<max_lines>): yes|no · Over files (<max_files>): yes|no
   Excluded: <path> (<reason>), ...
   ```

No git: measure the repo's entries in the `## Files touched` list of `tasks.md`; a file created
by the feature counts its line count, an edited one counts as a file with unknown lines. Mark the
report `approximate`.

**Done when** the report is printed for every repo asked.

**pr**: title from `pr_title_pattern`; body from the repo's PR template when `pr_template: auto`
finds one, else:

```markdown
## What
<one to three sentences: the behaviour this PR delivers>

## Why
<the problem, linking the ticket(s)>

## Scope
- Story: <US# title> (<ticket>) · Spec: <spec link, omitted when the spec lives outside the repo>
- Related PRs: <sibling PRs in other repos, with merge order> · Part of: <macro PR, if stacked>
- PR <n> of <total> (per-pr only) · Base: <branch> · Depends on: <PR, or none> · Merge order:
  <PR 1, PR 2, ...>
- Generated files (per-pr only): <paths `size` excluded as generated; omitted when none>

## How to verify
- [ ] <acceptance scenario as a check>

## Notes for reviewers
<decisions or trade-offs a reviewer would otherwise ask about; known limitations; omit when none>
```

Keep it short; reviewers read the diff. Every claim in **What** is something the diff does; a
requirement delivered only in part is named as partial under **Notes for reviewers**.

`gh pr create --base <base> --title ... --body-file ...` (draft for macro PRs); `gh pr create`
refused by a rate limit → the same PR through the REST API
(`gh api repos/<owner>/<repo>/pulls -f head=<branch> -f base=<base> -f title=... -F body=@<file>`);
GitLab → `glab mr create`; other hosts (Bitbucket, etc.) without a CLI →
print the title and body and the create-PR URL for the remote. Record each PR URL in the story's
Delivery line, or the PR section's with `per-pr`, and append it under `prs` in `state.yml` in the
feature folder, next to `spec.md`:

```yaml
prs:
  - https://github.com/acme/web/pull/5
```

File missing → create it with only `prs`. File present → add the URL to the list unless it is
already there, and keep every other key (such as `status` and `next_step`) and comment. A PR that
was only printed (no `gh`/`glab`): ask for its URL once the user opens it by hand. Accept it only
when it has `/pull/<n>` or `/merge_requests/<n>` and the host and repo path of `git remote get-url
origin`, compared without `.git`, user, or port, the host case-insensitively (so SSH
`git@host:o/r.git`, `ssh://git@host:port/o/r.git`, and GitLab subgroups `g/sub/r` match); else ask
again. Record an accepted URL as an opened PR, in the Delivery line, `prs`, and the `mix-overview`
call below; no URL, or no git, writes nothing there.

When the work belongs to a feature folder with a `plan.md`, for each PR opened, in every strategy,
call the Skill tool with `mix-overview` `status <feature> pr=<n> state=em-revisao url=<url>`; `<n>`
is the PR section's number with `per-pr`, else `1` for every PR. A failure there goes into the
report and leaves the PR as it is. With `per-pr`, set `next_step` in `state.yml`, keeping the
other keys: `none` when `status` is already `Implemented` and every PR section has a PR, else
`/mix-implement`.

**Done when** every repo touched has its PR open, the Delivery line and `prs` list them, each
`mix-overview` call is done or its failure is in the report, and the report shows each PR's link,
title, and body.
