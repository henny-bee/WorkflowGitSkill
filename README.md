# Git project skills

Two Claude Code skills for working on a GitHub repository the same way every
time.

| Skill | What it does |
| --- | --- |
| [`git-project-workflow`](git-project-workflow/SKILL.md) | Takes a change from start to finish: issue → linked branch → commits → push (after your OK) → pull request → comment on what changed → squash-merge into `main` once every check passes. |
| [`git-conventions`](git-conventions/SKILL.md) | How to write commit messages, branch names, issues, PRs and code comments. The workflow uses it for every title and name. |

## Install

Copy both folders into a skills directory:

- for every project: `~/.claude/skills/`
- for one repository: `<repo>/.claude/skills/`

```
~/.claude/skills/
├── git-conventions/SKILL.md
└── git-project-workflow/SKILL.md
```

Install both. The workflow refers to `git-conventions` by name.

## Requirements

- `git`
- [GitHub CLI](https://cli.github.com/) (`gh`), logged in with `gh auth login`

## How it behaves

- **Asks before every push.** The issue, branch and commits happen once you've
  approved the plan. After you OK the push, the PR, the comment and the
  squash-merge follow on their own.
- **Merges only on green.** If a check fails, it shows you the log and stops.
- **Leaves your work alone.** Uncommitted files that aren't part of the task
  stay uncommitted.
- **Never force-pushes or pushes straight to `main`** unless you ask.

## Customizing

A repository's own instructions (`CLAUDE.md`, `CONTRIBUTING.md`, `.github/`
templates) override these skills. For example, to allow pushes without
asking, add a line like this to the repository's `CLAUDE.md`:

```
Pushing a task branch doesn't need my OK; force-pushing and pushing to main still do.
```

Commit areas and issue labels come from the repository itself (its folders,
`git log` and `gh label list`), so nothing needs to be set per project.
