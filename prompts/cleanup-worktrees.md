---
name: cleanup-worktrees
description: Use when the user asks to clean up, prune or delete old, stale or finished git worktrees, or to free disk space taken by worktrees, or invokes /cleanup-worktrees.
---

# Clean up git worktrees

One script does the whole audit: every repo in the folder, uncommitted work, running processes and merge or pull request state.
Do not repeat those checks by hand.

## Scope

$ARGUMENTS

Any folder: it can hold clones, linked worktrees, or be inside a repo. Default: the current directory.
Remotes on GitHub and on any GitLab host work, through `gh` and `glab`.

## Script

`scripts/cleanup_worktrees` in the dotfiles repo. The skill directory is a symlink into that repo, so this finds it wherever the repo is cloned:

```bash
S="$(cd -P ~/.claude/skills/cleanup-worktrees && pwd)/../../scripts/cleanup_worktrees"
```

Set `S` in the same command as each call below, because shell variables do not persist between calls.

## Steps

1. Audit (read only):

   ```bash
   "$S" audit <folder>
   ```

2. Act on the verdicts:

   | Verdict | Action |
   |---|---|
   | `REMOVE` | Merged or closed MR or PR and nothing at risk. The cleanup request covers it: remove it. |
   | `ASK` | No MR or PR, or its state is unknown. Show the user these rows and remove only the ones they pick. |
   | `KEEP` | Leave it. Report the reason. |
   | `PRUNE` | Directory is gone. Run `git -C <repo> worktree prune`. |

   An `[ignored: ...]` note lists ignored files that removal deletes.
   If one looks hand-written, ask before you remove that worktree.

3. Remove, with all paths in one call:

   ```bash
   "$S" remove <path>...
   ```

4. Report the count removed, the space freed, and the kept rows with their reasons.

## Rules

- Branches stay. Say so, with the restore command: `git -C <repo> worktree add <path> <branch>`.
- Do not use `git worktree remove --force`, `rm -rf` or `git branch -D` to get past a `SKIP` or a `KEEP`.
  Each one marks work that exists nowhere else, or a session that is still running.
- If `gh` or `glab` cannot read a repo, its rows are `ASK`. Tell the user which host needs a login.
