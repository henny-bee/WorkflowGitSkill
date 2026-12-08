---
name: git-conventions
description: How to write commit messages, branch names, GitHub issues, pull requests and code comments in any repository — Conventional Commits with an area, type/12-short-desc branches named after their issue, "[Bug]: [Area] exact symptom" issue titles, PRs that show their testing and a before/after table. Use it every time you commit, name or create a branch, open or draft an issue or PR, or write code comments, even for a one-line commit and even if the user only says "commit this", "push it", "make a branch" or "open an issue". The git-project-workflow skill uses it for every title and name.
---

# Git conventions

One rule sits under all of these: **say what is true now and why, in the fewest
exact words.** Write for someone reading `git log` or a comment months later,
who doesn't have this conversation.

If the repository has its own rules (`CONTRIBUTING.md`, a commitlint config,
`.github/` templates, a `CLAUDE.md`), those win. This skill fills the gaps.

## Commit messages

```
type(area): what the code does now

- Optional bullets, only for a change with several parts.
- Say what was wrong and why, then what changed.

Closes #12
```

**Title**
- `type` is one of: `feat`, `fix`, `perf`, `refactor`, `test`, `docs`, `ci`,
  `build`, `chore` or `revert`.
- `area` is the top-level module or folder the changed files belong to, in the
  repo's own words: `src/git/history.rs` → `git`, `packages/api/...` → `api`,
  `.github/workflows/` → `ci`. Look at `git log --oneline -30` first and reuse
  the areas the repo already uses.
- For two areas, join them with a comma: `fix(git,vcs)`. If it spans more,
  pick the one where the behaviour changes, not where the plumbing changes.
  Drop the area when nothing fits: `ci: run clippy on Windows`.
- After the colon, write lowercase, imperative and without a final period.
  Aim for 50 characters for the whole title, `type(area): ` included; 72 is
  the hard limit.
- Describe the behaviour after the change, not the activity of fixing it:
  `fix(engine): close coverage only after every item has a verdict`, never
  `fix(engine): fix coverage bug`.

| Weak | Good |
| --- | --- |
| `fix: bug in graph` | `fix(git): keep the graph after a project switch` |
| `update stuff` | `refactor(chat): split the composer into its own module` |
| `feat: languages` | `feat(git): show project languages in a CODE tab` |
| `Fixed the Windows paste issue.` | `fix(terminal): paste once on Ctrl+V on Windows` |

**Body:** only for bigger changes. Use 2–6 short bullets, wrapped at 72
characters: the symptom, the cause, the fix, and the test that proves it. A
small commit is title only.

**Footer**
- `Closes #N` when the commit finishes an issue, `Refs #N` when it's part of one.
- `Co-authored-by:` lines go last.
- Don't type `(#PR)` in the title. GitHub adds it when it squash-merges.

Keep one logical change per commit. If the title needs "and", consider two
commits.

## Branch names

`type/short-desc`, lowercase kebab-case, 2–5 words. Add the issue number when
there is one: `type/<issue>-short-desc`.

```
feat/branch-switcher
fix/12-graph-after-switch
docs/code-tab
refactor/split-composer
```

Use the same `type` set as commits. Branch from an up-to-date `main` (or the
repo's default branch), and never commit straight to it.

## Issues

**Title:** `[Bug]: [Area] <exact symptom and when it happens>` or
`[Feature]: [Area] <what the user can do>`.

- `Area` is the part of the product as its users name it: a screen, panel or
  command for an app (`Explorer`, `Settings`, `Terminal`), a module or command
  for a library or CLI (`Parser`, `deploy`), `CI` for the build itself.
- Add a second tag when the bug happens only on one OS or setup:
  `[Bug]: [Terminal][Windows] Ctrl+V pastes twice`.
- Be exact: `[Bug]: [CPU] Range returns elements when step points away from
  stop, and crashes on an integer step of 0`, not `Range is broken`.

**Bug body:** if the repo has `.github/ISSUE_TEMPLATE/bug_report.yml` (or
`.md`), fill its fields. Otherwise use: version or commit, OS, what happened,
steps to reproduce. Inside "What happened", add:
- the exact error text in a code block, or "No error is shown."
- the cause, if you know it, with the file and function
- a before/after table when the bug depends on input:

  | Input | Expected | Actual |
  | --- | --- | --- |
  | remote project | note "not available" | empty list |

- any workaround you found, and a suggested fix
- long logs inside `<details><summary>Log</summary> … </details>`

**Feature body:** the repo's feature template, or the sections Problem,
Proposed solution, Alternatives considered and Additional context.

**Labels:** use labels the repo already has (`gh label list`), usually `bug`,
`enhancement` or `documentation`. Create the issue with a body file kept
outside the repo:
`gh issue create --title "…" --label bug --body-file <file>`

## Pull requests

- **Title:** the same as the main commit title, because it becomes the squash
  commit.
- **Label:** the same label as its issue (`bug`, `enhancement` or
  `documentation`), so the PR list can be filtered like the issue list:
  `gh pr create --label bug …`.
- **Body:** the repo's `.github/pull_request_template.md` if it has one,
  otherwise What changed, Why and UI.
  - Put `Closes #N` in **What changed**.
  - Add a `## Testing` section after **Why**. List what you ran and the
    result, such as `npm test: 214 passed` or a manual check on Windows 11.
    Say when a new test fails without the fix.
  - For bug fixes, add a before/after table:

    | Case | Before | After |
    | --- | --- | --- |
    | branch list, remote project | empty | note shown |

  - Leave out checklist sections, even when a template has one. The Testing
    section already says what ran, and a box left unticked reads as a warning.

## Code comments

Full, capitalized sentences that explain **why**, or what isn't obvious. Don't
repeat what the code already says.

```rust
// Outside any repository Git reports no branch and no HEAD.
// The same diff the view showed, so the same hunk is staged.
```

- Explain the constraint, the reason or the trap, not the next line:
  `// A failed read leaves the card with the row's subject.`
- Give public items a doc comment that starts with what the item does. Add an
  input → output example when the item transforms text:
  ``/// `https://a.com/x?y=1` -> `a.com` ``.
- A short label is fine for a guard: `// suffix-confusion guard`.
- Write no bare `TODO`. Open an issue and write `// TODO(#12): …`.
- Leave history out of comments ("fixed X", names, dates); that belongs in the
  commit. Delete commented-out code instead of keeping it.
- When you change code, fix or delete any comment it made untrue.
