---
title: worktree
audience:
  - taskfile-consumer-project
  - consumer-developer
  - consumer-ci
content_mode: reference
track: developer-docs
last_updated: 2026-12-22
---

# worktree

Create and manage parallel working copies as [git worktrees](https://git-scm.com/docs/git-worktree).
Every project that consumes this collection gets the same predictable, reusable
way to spin up an isolated checkout for a feature branch, without ever switching
the primary checkout off `develop`.

See [References → Common contract](../index.md#common-contract) for the
`USER_WORKING_DIR`, pin-strategy, and override-syntax conventions that
apply across every module.

## Prerequisites

- `git` on the `PATH`, run from inside a repository that has the remote named
  by the `WORKTREE_FETCH_REMOTE` variable (default `origin`). The
  module derives `<repo>` from that remote's URL, never from the current
  working directory.
- When you wire the module as a remote include: a `.taskrc.yml` in the
  consumer repository that trusts the host, so Task loads the module in a
  freshly added worktree too. See
  [Troubleshooting](#troubleshooting) for the file and the alternatives.
- Optionally, the `NOLTE_WORKTREE_ROOT` environment variable to choose where
  worktrees land. It wins over the `WORKTREE_ROOT_DEFAULT` variable at
  runtime; both default to `~/repos/.worktrees`.

## Layout

Every worktree lands in the same predictable place:

```text
${NOLTE_WORKTREE_ROOT:-~/repos/.worktrees}/<repo>/<slug>/
```

`<repo>` comes from the URL of the remote named by `WORKTREE_FETCH_REMOTE`
(default `origin`), the same remote the module fetches the base ref from, and
`<slug>` is a single kebab-case path segment (the branch name with its prefix
stripped, unless you pass one explicitly).

## Tasks

| Task | Description |
|------|-------------|
| `worktree:add -- <branch> [slug]` | Fetch the base ref, create `<branch>` off it in a new worktree, and seed a `.resume/<slug>/plan.md` plan stub. |
| `worktree:remove -- <slug> [force]` | Remove the worktree for `<slug>`. The branch remains intact. Pass `force` to discard a worktree that still holds uncommitted or untracked work (including the seeded plan stub). |
| `worktree:list` | Run `git worktree list` for the current repository. |
| `worktree:root` | Print the resolved worktree root for this machine. |

`worktree:add` validates the branch prefix against
`WORKTREE_ALLOWED_PREFIXES` (the branching-model rule): the path slug may
drop the prefix, but the branch itself must carry one. The branch is always
cut from the freshly fetched base ref, so it starts from the remote tip
regardless of the local checkout's state. The base ref is
`<WORKTREE_FETCH_REMOTE>/<WORKTREE_FETCH_BRANCH>`, which resolves to
`origin/develop` by default, unless `WORKTREE_BASE_REF` names another ref.

The seeded `.resume/<slug>/plan.md` is a plan-before-work gate. Fill it in
before starting substantive work, so a fresh resumable session started in the
worktree can pick the work up from a known starting point. It lives under
`.resume/`, which the consumer repository typically keeps out of version
control.

## Variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `WORKTREE_FETCH_REMOTE` | `origin` | Remote fetched before the worktree is created; `<repo>` comes from its URL. |
| `WORKTREE_FETCH_BRANCH` | `develop` | Branch fetched before the worktree is created. |
| `WORKTREE_BASE_REF` | empty | Ref that `add` cuts new branches from. Empty means `<WORKTREE_FETCH_REMOTE>/<WORKTREE_FETCH_BRANCH>`, which is `origin/develop` with the defaults. |
| `WORKTREE_ALLOWED_PREFIXES` | `feat fix chore docs exp` | Space-separated branch prefixes accepted by `add`. |
| `WORKTREE_ROOT_DEFAULT` | `~/repos/.worktrees` | Fallback root when `NOLTE_WORKTREE_ROOT` is unset. |

A value passed in the `vars:` block of the `includes:` entry overrides each of
these defaults, as the following example shows. Keep in mind:

- **The base ref follows the fetch settings.** Setting only
  `WORKTREE_FETCH_REMOTE: upstream` fetches `upstream/develop` and cuts the
  branch from it. Set `WORKTREE_BASE_REF` only to cut from a ref other than
  the fetched one. An explicit value always wins, and the module doesn't
  check that it matches the fetched branch.
- **Exported environment variables reach the defaults.** A variable of the
  same name in the calling environment, such as an exported
  `WORKTREE_FETCH_BRANCH`, replaces the default too. A value passed at the
  `includes:` site wins over the environment. The tasks read every value as
  plain data: shell syntax in a value, such as `$(…)` or backticks, isn't
  evaluated. `WORKTREE_ROOT_DEFAULT` expands a leading `~` and nothing else.
- **Set overrides at the `includes:` site.** A same-named variable in the
  root `vars:` block of the consumer Taskfile doesn't reach the module.

## Example

```yaml
version: '3'

vars:
  TASK_COLLECTION_BASE: https://raw.githubusercontent.com/nolte/taskfiles/main/src

includes:
  worktree:
    taskfile: "{{.TASK_COLLECTION_BASE}}/taskfile-include-worktree.yaml"
    vars:
      WORKTREE_FETCH_BRANCH: "main"
      WORKTREE_ALLOWED_PREFIXES: "feat fix chore"
```

With these values `worktree:add` fetches `origin main`, cuts the branch from
`origin/main`, and accepts only the three listed prefixes.

The `includes:` key is the task namespace, and the consumer chooses it. If
"worktree" is not the vocabulary you want, mount the same module under a
different key — for example `workingcopy` — and every task answers under that
prefix instead, with identical behaviour:

```yaml
includes:
  workingcopy: "{{.TASK_COLLECTION_BASE}}/taskfile-include-worktree.yaml"
```

```bash
task workingcopy:add -- feat/parser-fix
task workingcopy:remove -- parser-fix
```

Then, from the consumer's working directory:

```bash
# Create a worktree for a feature branch off the base ref.
task worktree:add -- feat/parser-fix

# Pass an explicit short slug for the directory name.
task worktree:add -- chore/ci-tidy ci

# Inspect and clean up.
task worktree:list
task worktree:remove -- ci
```

## Troubleshooting

- **`worktree:add` rejects the branch.** The branch must carry one of the
  prefixes in `WORKTREE_ALLOWED_PREFIXES` (default `feat fix chore docs
  exp`). The slug may drop the prefix, but the branch must not. The error
  names the cause:
    - `has no prefix`: the branch has no `<prefix>/` segment at all (for
      example `parser-fix` or a bare `feat`). Pass the full name, such as
      `feat/parser-fix`.
    - `lacks an allowed prefix`: the branch has a prefix, but it isn't
      exactly one of the listed prefixes (for example `wip/parser-fix`, or
      `fix chore/parser-fix`). Use one of the listed prefixes, or pass your
      own list as `WORKTREE_ALLOWED_PREFIXES` at the `includes:` site (see
      [Variables](#variables)). The message prints the list in effect.
    - `has an empty name after`: the branch is a bare prefix with a
      trailing slash (for example `feat/`). Add the name after the slash.
    - `must not contain whitespace`: the quoted branch name holds a blank
      or a tab (for example `"feat/parser fix"`). Join the words with a
      dash, such as `feat/parser-fix`.
    - `is not a valid git branch name`: the name breaks the ref-name
      rules (`git check-ref-format`), for example `feat/x~1`,
      `feat/x.lock`, `feat/x:y`, `feat/a..b` or a trailing slash as in
      `feat/x/`. `add` stops before the fetch. Drop the offending
      characters, such as `feat/x-1`.
- **`✖ Slug '<slug>' must be a single kebab-case path segment.`** The slug
  names one directory under `<root>/<repo>/`, so `add` and `remove` reject a
  slug with a `/` or `..`, a leading `.` or `-`, and the bare `.` (which
  would make `<root>/<repo>` itself the worktree). Pass a plain name, such
  as `parser-fix`.
- **`✖ Not inside a git repository: <dir>`.** `add` and `remove` derive
  `<repo>` from the current checkout, so they stop before any fetch or
  filesystem write when the working directory belongs to no repository.
  Change into a clone of the repository and retry.
- **`worktree:remove` fails without `force`.** `git worktree remove`
  refuses to drop a worktree with uncommitted or untracked files, and the
  seeded `.resume/<slug>/plan.md` counts as untracked unless the consumer
  gitignores `.resume/`. Re-run with `task worktree:remove -- <slug> force`
  to discard it, or commit/move the work first.
- **The worktree landed in the wrong place.** The root is
  `NOLTE_WORKTREE_ROOT` if set, otherwise `WORKTREE_ROOT_DEFAULT`. Run
  `task worktree:root` to see the resolved value for the current machine.
- **`task: Taskfile "<url>" not trusted by user`, in a new worktree.** Task
  itself prints this message while it loads the consumer Taskfile, before
  any task of this module runs, so the module can't report or repair it. Task
  stores the answer to its trust prompt per directory, in that directory's
  `.task/` folder. A worktree that `add` just created is a new directory and
  inherits no answer, so every `task` call there stops when no terminal is
  attached to confirm on. Commit a `.taskrc.yml` next to the consumer
  Taskfile; every worktree then checks it out with the branch:

    ```yaml
    remote:
      trusted-hosts:
        - raw.githubusercontent.com
    ```

    For one shell, export `TASK_REMOTE_TRUSTED_HOSTS=raw.githubusercontent.com`;
    for one call, pass `--trusted-hosts raw.githubusercontent.com`. Running
    `task --yes <task>` once in the worktree accepts the prompt for that
    directory. Task doesn't read a variable named `TASK_TRUSTED_HOSTS`.
    Measured with go-task 3.52.0 and 3.55.0.
- **`✖ No remote '<name>' to derive <repo> from (WORKTREE_FETCH_REMOTE).`**
  `add` and `remove` derive `<repo>` from the remote named by
  `WORKTREE_FETCH_REMOTE` (default `origin`) and stop before any fetch or
  filesystem write when the repository lacks it. The message lists the
  existing remotes. Add the missing remote (`git remote add <name> <url>`),
  run inside a clone that already has it, or name one of the existing
  remotes by passing `WORKTREE_FETCH_REMOTE` at the `includes:` site (see
  [Variables](#variables)). The base ref follows that remote, so you don't
  need a second variable.
- **`✖ Cannot derive <repo> from URL '<url>' of remote '<name>'.`**
  `<repo>` is the last segment of the remote URL: the module strips any
  trailing `/`, takes the part after the last `/` or `:`, and drops a `.git`
  suffix, so `git@host:org/repo.git`, `git@host:repo.git` and
  `https://host/repo/` all yield `repo`. When nothing usable remains (for
  example a remote URL of `.`), `add` and `remove` stop before any fetch or
  filesystem write. Point the remote at a URL that names the repository
  (`git remote set-url`).
