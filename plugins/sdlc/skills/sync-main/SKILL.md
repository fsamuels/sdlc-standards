---
name: sync-main
description: Switch the repo's primary checkout back to main, pull the latest, and summarize what changed.
when_to_use: The user asks to go back to main, pull latest, catch up, or see what changed on main since they were last there.
model: haiku
allowed-tools: Bash(git *)
---

# Sync main

Return the primary checkout to an up-to-date `main` and say what arrived. It never discards,
stashes, commits, merges or deletes anything.

## Steps

1. **Find the primary checkout**: the first entry of `git worktree list`. `main` lives there. If
   the session is in a linked worktree, run every command below as `git -C <primary> …` and
   leave this worktree alone.

2. **Look before moving**: `git status --porcelain` and `git branch --show-current` in the
   primary checkout. If there are uncommitted changes to tracked files, **stop**: list them and
   say nothing was changed. Untracked files alone don't stop the run; mention them.

3. **Note where main was**: `git rev-parse --short main`.

4. **Switch and pull**, as two plain commands (the worktree hook allows exactly these):

   ```
   git switch main
   git pull --ff-only origin main
   ```

   If the fast-forward fails, local `main` has commits `origin/main` doesn't. Show them
   (`git log origin/main..main --oneline`) and stop. Don't merge, rebase or reset.

5. **Summarize** what arrived, from the old SHA to the new one:

   ```
   git log <old>..main --oneline
   git diff <old>..main --stat
   ```

   Group by what it means to the user (features, fixes, docs or process), one line each with the
   PR number where the commit has one. Read the CHANGELOG diff or commit bodies if the titles
   aren't enough. Call out anything needing action: new dependencies or lockfile changes,
   migrations, new environment variables, setup or version changes. If nothing arrived, say
   "already up to date".

6. **Report** the branch you left, the old and new SHAs, and any linked worktrees or local
   branches that look finished (`git worktree list`, `git branch -vv` showing `gone`). Only
   mention them; removing them is the user's call.
