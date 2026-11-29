# GitHub Workflow

## Commit authorship

**Use your configured Git identity. Do not add AI attribution.**

- Do not add an AI `Co-Authored-By` trailer or a generated-by footer.
- Don't override `--author`; use the configured global git identity.
- If a repo has a stale local `user.email` (e.g. a work address), drop the local
  override so it inherits the global identity — don't silently commit as someone else.

## Commit cadence

**Commit small, and commit every time a milestone is reached** — don't wait to be asked, and don't save it all
for the end. I want to track the work step by step and revert any one step on its own.

- A milestone is a working, self-contained step: a layer done, a test going green, a refactor finished before the
  feature that needs it.
- One logical change per commit; never bundle unrelated changes.
- Commit only changes meant for main: no debug code, experiments, personal notes or temp files. Leave those
  uncommitted and name them when you finish.
- A push to a PR or remote branch means it is ready to merge into main: scope done, tests green, description
  current. Not ready means don't push. No draft or WIP PRs; in a stack, each PR is ready on its own.
- Validation belongs at pre-push, not pre-commit: small commits run the commit hook often, so a slow pre-commit
  hook slows every step. Before the first commit in a repo, check for commit-time hooks
  (`lefthook.yml` `pre-commit:`, `.husky/pre-commit`, `.pre-commit-config.yaml`, `core.hooksPath`,
  `.git/hooks/pre-commit`). If they run lint, tests or builds, ask the user to move them to pre-push first. Never skip a
  hook with `--no-verify`.
- Push and open PRs once the work is ready; don't wait for my go-ahead. Force-push still needs an explicit ask.

## Branches and syncing main

- Work on the current branch, and create another branch when the task needs one. Don't create a worktree
  without the user's approval.
- One worktree = one branch = one task. Report unrelated findings; don't fix them there.
- Before planning a new feature, `git fetch origin`. If the branch is behind `origin/main`, say so and plan against
  `origin/main` (read changed files with `git show origin/main:<path>`).
- After the user approves a new feature's plan, before any code: with a clean tree (if it is dirty, stop and say
  so), run `git fetch origin && git merge origin/main` into the current branch and resolve conflicts then. Don't
  rebase for this: merging rewrites no history, so no force-push is needed. Stacked PRs follow the stacked PRs rule.
- After a merge, report it. Never delete the branch or its worktree.
- End every task by naming what is uncommitted, unpushed or unverified.

## PR assignee

Assign every PR you open to the authenticated user. Pass `--assignee @me` to
`gh pr create`, and check each PR `gh stack submit` opens. To fix an existing PR, see PR edits.

## PR edits

```bash
gh pr edit <n> --title "..." --body "..."
gh pr edit <n> --add-assignee @me
```
