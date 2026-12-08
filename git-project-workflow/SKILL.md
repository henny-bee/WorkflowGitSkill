---
name: git-project-workflow
description: Takes a code change in a GitHub repository from start to finish — issue, linked branch, commits, push (after the user's OK), pull request, a comment on what changed, and a squash-merge into main once every check passes. Use it whenever the user asks to fix a bug, build a feature or change code in a GitHub repo and the task has more than a few steps, or says things like "open an issue for this", "make a branch", "push it", "open a PR", "merge it", "squash it into main" or "ship it", even if they name only one of the steps. Uses the git-conventions skill for every title and name.
---

# Git project workflow

Every change of any size travels the same road, so anyone can trace it later:
an issue says why, a branch linked to the issue holds the work, the PR shows
how it was tested, and one squash commit lands on `main`.

Use the **git-conventions** skill for every issue title, branch name, commit
message, PR and code comment. If the repo has its own instructions (a
`CLAUDE.md`, `CONTRIBUTING.md`, `.github/` templates), they override this
skill, including the permission rules below.

`main` below means the repo's default branch. Check it with
`gh repo view --json defaultBranchRef -q .defaultBranchRef.name` and use that
name if it differs.

## When to use it

Use the full flow when the task has more than 3 steps **and** changes the
product: its code, assets, build or CI. Skip the issue and branch for
questions, research, and changes only to docs or to agent/editor config
(`.claude/`, `.vscode/`). For a one-line fix, ask the user whether they want
the full flow or a direct commit.

## Before you start

1. `gh auth status`: `gh` must be logged in to the repo's host.
2. `git status`: note uncommitted files. Files you didn't change are the
   user's work in progress. They stay as they are and never go into your
   commits.
3. `git fetch origin`, then decide where the work goes:
   - The current branch is an unmerged feature and the task fixes that
     feature: stay on it. A branch from `main` would lack the feature.
   - Otherwise start from up-to-date `main`. Check with
     `git merge-base --is-ancestor HEAD origin/main`; a merged branch is done.
4. Show the user a short plan: the files, what changes, how it is tested,
   and the git steps. End it with "commit; push when you say, then PR,
   comment and squash-merge", never a bare "push".

## The seven steps

### 1. Issue

Write the body to a file outside the repo, then:

```
gh issue create --title "[Bug]: [Area] …" --label bug --body-file <file>
```

Only claim what you verified. If the issue says "collapsing and expanding the
folder doesn't help", read the code that proves it first.

### 2. Branch, linked to the issue

```
gh issue develop <issue> --name type/<issue>-short-desc --base main --checkout
```

This puts the branch in the issue's Development box. A branch made with plain
`git` isn't linked. Uncommitted files carry over to the new branch. That's
fine, so don't stash the user's work without asking.

### 3. Work and commit

- Stage files by path: `git add <file> <file>`. Never `git add -A` or
  `git add .` while the tree holds changes that aren't yours.
- One logical change per commit. If the user adds an unrelated fix to the
  same PR, give it its own commit.
- The last commit says `Closes #<issue>`.

### 4. Check, then push after the user's OK

- Run the checks CI runs. Read `.github/workflows/*`, `package.json` scripts or
  the `Makefile` to see which. Run at least the tests near your change, the
  linter and the formatter.
- For a bug fix, prove the new test catches the bug: undo the fix, run the
  test and see it fail, then restore the fix. Put both results in the PR.
- Confirm a clean merge: `git merge-tree --write-tree origin/main HEAD`.
- **Ask the user for an OK to push.** An approved plan or an OK for an earlier
  push doesn't count for this one.
- `git push -u origin <branch>`

### 5. Pull request

```
gh pr create --base main --head <branch> --title "<main commit title>" \
  --label <the issue's label> --body-file <file>
```

The PR gets the same label as its issue. The body follows the PR rules in
git-conventions: the repo template without any checklist, `Closes #<issue>`
in What changed, a `## Testing` section, and a before/after table for a bug
fix.

### 6. Comment on what changed

```
gh pr comment <pr> --body-file <file>
```

List each changed file, what changed in it and why, and any side effect a
reviewer would not guess from the title, such as other bugs the same root
cause fixed.

### 7. Squash-merge once every check passes

```
gh pr checks <pr> --watch --interval 60
```

CI can take half an hour (macOS runners especially). Run the watch in the
background and tell the user you're waiting.

- **All pass:** `gh pr merge <pr> --squash`, then
  `git checkout main && git pull --ff-only`. Confirm the issue closed
  (`gh issue view <issue> --json state`).
- **Any fail:** stop. Read `gh run view <run-id> --log-failed`, show the user
  the failing test and the error, and don't merge.
- **The same check already fails on `main`:** say it's not from this change
  (`gh run list --branch main`), and ask whether to fix it in this PR or in a
  separate one.

## Permissions

| Step | Needs the user's OK? |
| --- | --- |
| Plan before editing | Yes, once per task |
| Issue, branch, commits | No, once the plan is approved |
| Push | Yes, every time |
| PR, comment, squash-merge on green checks | No, once the push is approved |
| Force-push, pushing straight to `main`, merging with a failing or pending check, deleting branches | Only when the user asks for exactly that |

The user can loosen or tighten this in the repo's instructions. Those win.

## When things go wrong

- **`index.lock: File exists`**: another git process holds the lock, often an
  editor or app that watches the repo. List running `git` processes, wait a
  moment and retry. Delete the lock file only when no git process is running.
- **Long builds:** run them in the background. Don't start a second build
  while one is running: they wait on the same lock and both get slower.
- **A file you didn't touch disappears:** say so in your report. Don't
  recreate or restore it without asking.

## Report at the end

Tell the user, briefly:
- the issue, branch, commits, PR link and merge commit
- which checks ran and their results, including anything not run
- the branch they are on now, and that their uncommitted files are untouched
- anything left over, such as a branch that wasn't deleted or a skipped check
