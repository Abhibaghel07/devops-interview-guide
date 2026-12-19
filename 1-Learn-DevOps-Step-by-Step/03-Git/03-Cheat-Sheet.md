# Git Cheat Sheet

One-page revision. For details see [01-Concepts.md](01-Concepts.md).

## Setup

| Command | Purpose |
|---------|---------|
| `git config --global user.name "Name"` | Set author name |
| `git config --global user.email "a@b.com"` | Set author email |
| `git config --global init.defaultBranch main` | Default branch name for new repos |
| `git config --global pull.rebase true` | `git pull` rebases instead of merging |
| `git config --global rerere.enabled true` | Remember conflict resolutions |
| `git config --list --show-origin` | Show all settings and where they come from |

## Daily workflow

| Command | Purpose |
|---------|---------|
| `git init` | Create a new repo |
| `git clone <url>` / `--depth 1` | Copy a repo / shallow copy |
| `git status` / `-s` | Show state / short view |
| `git add <file>` / `-p` | Stage file / stage parts |
| `git commit -m "msg"` | Commit staged changes |
| `git commit --amend` | Replace last commit (only if not pushed) |
| `git log --oneline --graph --all` | Visual history |
| `git log -S "text"` / `--grep="text"` | Search code changes / messages |
| `git diff` | Working tree vs staging |
| `git diff --staged` | Staging vs last commit |
| `git diff main...feature` | Changes on feature since it split from main |
| `git show <sha>` | Show one commit |
| `git blame <file>` | Who changed each line |

## Branches and merging

| Command | Purpose |
|---------|---------|
| `git branch` / `-a` / `-vv` | List local / all / with upstream info |
| `git switch -c <name>` | Create and switch to branch |
| `git switch <name>` | Switch branch |
| `git branch -d` / `-D <name>` | Delete merged / force delete |
| `git merge <branch>` | Merge into current branch |
| `git merge --no-ff` / `--ff-only` / `--squash` | Always merge commit / only fast-forward / squash |
| `git merge --abort` | Cancel a merge with conflicts |
| `git rebase main` | Replay current branch on top of main |
| `git rebase -i HEAD~n` | Edit, squash, reorder, drop last n commits |
| `git rebase --continue` / `--abort` | Continue / cancel rebase |
| `git cherry-pick -x <sha>` | Copy one commit to current branch |

## Remotes

| Command | Purpose |
|---------|---------|
| `git remote -v` | List remotes |
| `git remote add upstream <url>` | Add another remote |
| `git fetch` / `--prune` | Download, do not change files / remove deleted remote branches |
| `git pull` | Fetch + merge |
| `git pull --rebase` | Fetch + rebase |
| `git push -u origin <branch>` | Push and set upstream |
| `git push --force-with-lease` | Safe force push (own branches only) |
| `git push origin --delete <branch>` | Delete remote branch |
| `git push origin <tag>` / `--tags` | Push a tag / all tags |

## Undo and recover

| Command | Purpose |
|---------|---------|
| `git restore <file>` | Discard working tree changes |
| `git restore --staged <file>` | Unstage, keep changes |
| `git restore --source=<sha> <file>` | Get old version of a file |
| `git reset --soft HEAD~1` | Undo commit, keep changes staged |
| `git reset HEAD~1` | Undo commit, keep changes unstaged (mixed) |
| `git reset --hard <ref>` | Move branch and discard all changes |
| `git revert <sha>` | New commit that undoes a commit |
| `git revert -m 1 <merge-sha>` | Undo a merge commit |
| `git stash push -u -m "msg"` | Save work temporarily (with untracked) |
| `git stash list` / `pop` / `apply` / `drop` | Manage stashes |
| `git reflog` | History of HEAD moves; find lost commits |
| `git clean -n` / `-fd` | Preview / delete untracked files |

## Tags, hooks, debugging

| Command | Purpose |
|---------|---------|
| `git tag -a v1.0.0 -m "msg"` | Annotated tag |
| `git describe --tags` | Nearest tag + distance + short SHA |
| `git config core.hooksPath .githooks` | Use shared hooks folder |
| `pre-commit install` / `run --all-files` | Install / run pre-commit framework checks |
| `git bisect start` / `good` / `bad` / `reset` | Binary search for a bad commit |
| `git bisect run ./test.sh` | Automated bisect |
| `git cat-file -p <sha>` | Show any Git object |
| `git filter-repo --path <file> --invert-paths` | Remove a file from all history |

## Reset vs revert vs restore

| | `restore` | `reset` | `revert` |
|-|-----------|---------|----------|
| Works on | Files | Branch pointer (+ index, + files) | Commits |
| Changes history | No | Yes (rewrites) | No (adds a commit) |
| Safe on shared branch | Yes | No | Yes |
| Typical use | Discard edits, unstage | Undo local commits | Undo pushed commits |

## Reset modes

| Mode | HEAD/branch | Staging area | Working tree |
|------|-------------|--------------|--------------|
| `--soft` | Moved | Kept | Kept |
| `--mixed` (default) | Moved | Reset | Kept |
| `--hard` | Moved | Reset | Reset (edits lost) |

## Merge vs rebase

| | Merge | Rebase |
|-|-------|--------|
| History | True, non-linear | Linear, rewritten |
| Commit SHAs | Unchanged | New SHAs for moved commits |
| Extra commit | Merge commit (unless fast-forward) | None |
| Shared branches | Safe | Do not rebase shared/public branches |
| Conflicts | Once | Possibly once per commit |
| Best for | Integrating into `main`, preserving context | Updating your own feature branch, cleaning up |

Fast-forward: target has no new commits, pointer just moves. 3-way merge: both sides changed, Git uses the merge base and creates a merge commit with two parents.

## Branching strategies

| Strategy | Branches | Release style | Best for | Watch out |
|----------|----------|---------------|----------|-----------|
| Trunk-based | `main` + very short-lived branches | Continuous | CI/CD, fast teams | Needs strong tests and feature flags |
| GitHub flow | `main` + feature branches + PR | Deploy after each merge | Web apps, services | `main` must always be deployable |
| GitFlow | `main`, `develop`, `feature/*`, `release/*`, `hotfix/*` | Planned versions | Versioned or shipped software | Heavy, long-lived branches, more conflicts |
| Release branches | `main` + `release/x.y` | Stabilize, then ship; cherry-pick fixes | Supporting multiple versions | Fixes must reach both main and release |

## Git objects

| Object | Stores |
|--------|--------|
| Blob | File content only |
| Tree | Directory: names, modes, pointers to blobs and trees |
| Commit | Tree pointer, parent(s), author, committer, message |
| Tag (annotated) | Target object, tagger, date, message |

- SHA-1 (40 hex chars) by default; SHA-256 supported in newer versions.
- HEAD -> branch ref -> commit -> tree -> blobs.
- Branch = file with a SHA in `.git/refs/heads/`.

## Conventional Commits

```text
<type>(<scope>): <description>

feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert
feat(api)!: ...  or footer "BREAKING CHANGE: ..."   -> major version
feat -> minor version, fix -> patch version
```

## Leaked secret: response order

1. Revoke and rotate the secret.
2. Check logs for misuse.
3. Remove from history (`git filter-repo` or BFG), force push, everyone re-clones.
4. Prevent: `.gitignore`, pre-commit secret scan, platform push protection, secrets manager.

## 10 things to remember before an interview

1. Git is the tool; GitHub, GitLab, and Bitbucket are hosting platforms with PRs, CI/CD, and access control.
2. Git stores snapshots, not diffs. Objects are blob, tree, commit, tag, each named by a hash.
3. A branch is only a pointer to a commit. HEAD points to the current branch (or a commit when detached).
4. `fetch` downloads only; `pull` = fetch + merge (or rebase).
5. Never rebase or force push shared branches. If you must force push your own branch, use `--force-with-lease`.
6. Use `revert` on shared history, `reset` only on local history, `restore` for files.
7. `reflog` can recover almost any committed work for about 30 to 90 days. Uncommitted work is not in the reflog.
8. A pushed secret is leaked forever: rotate first, then clean history.
9. Trunk-based development with short-lived branches, feature flags, and strong CI is the common modern choice for CI/CD; GitFlow fits planned, versioned releases.
10. In CI/CD and GitOps, Git events trigger pipelines, the commit SHA identifies the build, and reverting a commit is the rollback.
