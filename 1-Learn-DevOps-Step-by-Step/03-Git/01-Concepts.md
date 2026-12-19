# Git Concepts for DevOps

Each concept follows the same pattern:

- **In simple words**: a short explanation, often with an analogy
- **How it works**: the important details
- **Example**: commands you can run
- **Why it matters in DevOps**: how it connects to CI/CD, GitOps, code review, and daily work

Concepts go from basic to advanced. Read them in order the first time.

---

## Part 1: Foundations

### Version control

**In simple words:** Version control is a system that records changes to files over time, so you can see who changed what, when, and why, and go back to any earlier version. Think of it as an unlimited "undo" history that a whole team can share.

**How it works:**
- Every saved change (a "version" or "commit") is stored with an author, a time, and a message.
- You can compare any two versions and see the exact lines that changed.
- Many people can work on the same files at the same time and combine their work later.
- There are two main types:
  - **Centralized** (for example SVN): one central server holds the history. You need the server for most actions.
  - **Distributed** (for example Git): every developer has a full copy of the history on their machine. Most actions work offline.

**Example:**

```bash
git log --oneline          # list the history of changes
git show HEAD~2            # see what changed three commits ago
git diff HEAD~5 HEAD       # compare the version from five commits ago with now
```

**Why it matters in DevOps:** Everything in DevOps is "as code": application code, infrastructure (Terraform), configuration (Ansible), pipelines (Jenkinsfile, GitHub Actions YAML), and Kubernetes manifests. Version control gives all of it history, review, rollback, and an audit trail. Without it, you cannot automate safely.

### Git

**In simple words:** Git is a free, open-source, distributed version control system. It is the most widely used version control tool in the world.

**How it works:**
- Git runs locally on your machine. It is a command line tool (`git`).
- Each clone of a repository contains the complete history.
- Git stores snapshots of your project, not just a list of differences.
- Git is fast because most operations (commit, log, diff, branch) do not need the network.

**Example:**

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --list
```

**Why it matters in DevOps:** Git is the shared language between developers, operations, and automation. CI servers, deployment tools, and GitOps controllers all speak Git.

### Git vs GitHub, GitLab, and Bitbucket

**In simple words:** Git is the tool. GitHub, GitLab, and Bitbucket are websites (hosting platforms) that store Git repositories on a server and add team features. Git is like the engine; GitHub is like the garage and service center built around the engine.

**How it works:**
- Git works fully without any of these platforms.
- Hosting platforms add: remote storage, a web UI, pull requests (GitLab calls them merge requests), code review, issues, permissions, branch protection, and built-in CI/CD.
- Built-in CI/CD: GitHub Actions, GitLab CI/CD, Bitbucket Pipelines.
- All of them can be used as SaaS (cloud) or, for GitLab and some GitHub and Bitbucket editions, self-hosted.

| Item | What it is |
|------|------------|
| Git | Version control tool installed on your machine |
| GitHub | Hosting platform with pull requests, GitHub Actions, and a large open-source community |
| GitLab | Hosting platform with merge requests and a strong built-in CI/CD; popular for self-hosting |
| Bitbucket | Hosting platform with pull requests and Bitbucket Pipelines; integrates with Jira |

**Example:**

```bash
# Same Git commands work with any platform; only the URL changes
git clone https://github.com/example-org/app.git
git clone https://gitlab.com/example-org/app.git
git clone https://bitbucket.org/example-org/app.git
```

**Why it matters in DevOps:** In interviews, mixing up "Git" and "GitHub" is a common mistake. In real work, the platform is where pipelines are triggered, reviews happen, and access is controlled.

### Repository

**In simple words:** A repository (repo) is a project folder that Git is tracking. It contains your files plus a hidden `.git` folder that holds the whole history.

**How it works:**
- `git init` turns a normal folder into a repository by creating `.git`.
- `git clone` copies an existing repository, including all history.
- The `.git` folder contains objects (your data), refs (branch and tag pointers), config, and hooks.
- If you delete `.git`, the folder becomes a normal folder again and the history is gone.

**Example:**

```bash
mkdir demo && cd demo
git init
ls -a            # you will see .git
ls .git          # HEAD  config  hooks  objects  refs ...
```

**Why it matters in DevOps:** A CI job always starts by getting a repository (usually a clone or a shallow clone). Knowing what is inside `.git` helps you debug pipeline checkout problems.

### The three areas: working tree, staging area, repository

**In simple words:** Git has three places where your changes can live. The working tree is your desk, the staging area is a box where you put the items you want to ship, and the repository is the warehouse where shipped boxes are stored forever.

**How it works:**
- **Working tree (working directory):** the actual files you see and edit.
- **Staging area (index):** a list of changes that will go into the next commit. You add to it with `git add`.
- **Repository (local history):** committed snapshots stored in `.git`. You add to it with `git commit`.
- A file can be: untracked, modified (in working tree), staged, or committed.
- The staging area lets you commit only part of your changes, which keeps commits small and focused.

**Example:**

```bash
echo "hello" > app.txt
git status                  # app.txt is untracked
git add app.txt
git status                  # app.txt is staged ("Changes to be committed")
git commit -m "Add app.txt"
git status                  # working tree clean
echo "world" >> app.txt
git diff                    # working tree vs staging area
git add app.txt
git diff --staged           # staging area vs last commit
```

**Why it matters in DevOps:** Small, focused commits make code review easier, make `git revert` safer, and make `git bisect` more useful. The staging area is the tool that makes this possible.

### Commit

**In simple words:** A commit is a saved snapshot of the whole project at one moment, with a message that explains the change. It is like a save point in a game.

**How it works:**
- Each commit has a unique ID (a SHA hash), an author, a committer, a date, a message, and a pointer to its parent commit(s).
- The first commit has no parent. A merge commit has two (or more) parents.
- Commits are immutable. "Changing" a commit (amend, rebase) actually creates a new commit with a new SHA.
- `git commit --amend` replaces the last commit (useful to fix a message or add a forgotten file, before pushing).

**Example:**

```bash
git add .
git commit -m "Add health check endpoint"
git commit --amend -m "Add /healthz endpoint for Kubernetes probes"
git show --stat HEAD
```

**Why it matters in DevOps:** The commit SHA is the most reliable version identifier. Pipelines often tag Docker images with it (for example `app:3f9c2ab`), so you can trace any running container back to the exact code.

---

## Part 2: Git internals

### Git objects: blob, tree, commit, tag

**In simple words:** Inside `.git/objects`, Git stores everything as four kinds of objects. A blob is file content, a tree is a folder listing, a commit is a snapshot with metadata, and an annotated tag is a named label with metadata.

**How it works:**
- **Blob:** stores the content of one file. No file name, no permissions, only bytes.
- **Tree:** stores a directory listing: names, file modes, and pointers to blobs and other trees.
- **Commit:** points to one top-level tree, to parent commit(s), and stores author, committer, date, and message.
- **Tag (annotated):** points to a commit (usually) and stores the tagger, date, and message.
- Identical file content is stored once, even if it appears in many files or many commits. This is called content-addressable storage.
- Objects are compressed with zlib and later packed into pack files to save space.

**Example:**

```bash
git cat-file -t HEAD              # commit
git cat-file -p HEAD              # shows tree, parent, author, message
git cat-file -p 'HEAD^{tree}'     # list of files (blobs) and folders (trees)
git cat-file -p HEAD:app.txt      # content of a blob
git count-objects -v
```

**Why it matters in DevOps:** Understanding that Git stores snapshots (not diffs) explains why branching is cheap, why large binary files make repos slow, and why tools like Git LFS exist.

### SHA hashes

**In simple words:** Every Git object has an ID that is a hash of its content. If the content changes even by one character, the ID changes. It is like a fingerprint for data.

**How it works:**
- Git uses SHA-1 by default (40 hex characters). Newer Git versions also support SHA-256 repositories, but SHA-1 is still the default in most places.
- The hash of a commit depends on its tree, parents, author, date, and message. So changing any old commit changes every commit after it.
- You can use a short SHA (first 7 or more characters) when it is unique.
- This chain of hashes gives Git strong integrity: history cannot be silently changed.

**Example:**

```bash
git rev-parse HEAD            # full SHA
git rev-parse --short HEAD    # short SHA, for example 3f9c2ab
echo "hello" | git hash-object --stdin
```

**Why it matters in DevOps:** Pipelines and GitOps tools pin deployments to an exact SHA. Because the SHA covers the full history, you can prove what code is running. This is also why rewriting shared history (rebase, force push) breaks other people's clones.

### HEAD

**In simple words:** HEAD is a pointer that says "where you are right now". Usually it points to a branch name, and the branch points to a commit.

**How it works:**
- HEAD is stored in the file `.git/HEAD`. Normally it contains `ref: refs/heads/main`.
- When you commit, the branch that HEAD points to moves forward to the new commit.
- **Detached HEAD:** HEAD points directly to a commit instead of a branch (for example after `git switch --detach <sha>` or checking out a tag). New commits made here are not on any branch and can be lost if you switch away without creating a branch.
- `HEAD~1` means the parent of HEAD. `HEAD~3` means three commits back. `HEAD^2` means the second parent of a merge commit.

**Example:**

```bash
cat .git/HEAD                 # ref: refs/heads/main
git switch --detach HEAD~2    # detached HEAD
git switch -c fix-from-old    # save work in detached state as a new branch
git switch main
```

**Why it matters in DevOps:** CI systems often check out a specific commit, which leaves the repo in detached HEAD state. Scripts that run `git branch --show-current` can return an empty string in CI because of this.

### Refs: branches, tags, and remote-tracking branches

**In simple words:** A ref is a human-friendly name that points to a commit SHA. Branches, tags, and remote-tracking branches are all refs.

**How it works:**
- Branches live in `.git/refs/heads/` (for example `refs/heads/main`). A branch is just a small file containing a SHA. This is why creating a branch is instant.
- Tags live in `.git/refs/tags/`.
- Remote-tracking branches live in `.git/refs/remotes/origin/` (for example `origin/main`). They record where the remote's branches were the last time you fetched.
- Refs may also be stored in `.git/packed-refs` for efficiency.

**Example:**

```bash
cat .git/refs/heads/main
git show-ref
git branch -a            # local and remote-tracking branches
git for-each-ref --format='%(refname) %(objectname:short)'
```

**Why it matters in DevOps:** Pipeline triggers are often defined on refs: "run on push to `refs/heads/main`" or "run on tags matching `refs/tags/v*`". Knowing refs makes pipeline rules easier to write and debug.

---

## Part 3: The basic workflow

### git init and git clone

**In simple words:** `git init` starts a brand new repository. `git clone` downloads a copy of an existing repository.

**How it works:**
- `git init` creates `.git` in the current folder. The first branch name comes from `init.defaultBranch` (set it to `main`).
- `git clone <url>` creates a folder, copies all objects and refs, sets up a remote called `origin`, and checks out the default branch.
- `git clone --depth 1 <url>` makes a shallow clone with only the latest commit. It is faster and common in CI.
- Clone URLs can be HTTPS (uses a token or credential helper) or SSH (uses an SSH key).

**Example:**

```bash
git init my-project
git clone https://github.com/example-org/app.git
git clone git@github.com:example-org/app.git
git clone --depth 1 --branch main https://github.com/example-org/app.git
```

**Why it matters in DevOps:** Every CI job clones. Shallow clones save time but can break tools that need history (for example `git describe` or versioning tools). Know when to fetch more history (`git fetch --unshallow`).

### git add, git commit, git status

**In simple words:** `add` puts changes in the staging area, `commit` saves them as a snapshot, and `status` tells you what state everything is in.

**How it works:**
- `git add <file>` stages one file. `git add .` stages all changes in the current folder and below.
- `git add -p` lets you pick parts (hunks) of a file to stage.
- `git commit -m "message"` creates a commit from the staging area.
- `git commit -a -m "message"` stages all modified tracked files and commits (does not include new untracked files).
- `git status -s` gives a short view.

**Example:**

```bash
git status
git add src/app.py
git add -p src/config.py
git commit -m "Add retry logic to config loader"
git status -s
```

**Why it matters in DevOps:** Checking `git status` before every commit prevents accidental commits of build output, `.env` files, or secrets.

### git log

**In simple words:** `git log` shows the commit history, newest first.

**How it works:**
- `--oneline` shows one line per commit.
- `--graph --all` draws branches and merges as ASCII art.
- `-p` shows the patch (diff) of each commit. `--stat` shows changed files.
- You can filter by author, date, message, file, or content.

**Example:**

```bash
git log --oneline --graph --all --decorate
git log -n 5 --stat
git log --author="you@example.com" --since="2 weeks ago"
git log --grep="hotfix"
git log -- path/to/file.yaml        # history of one file
git log -S "API_TIMEOUT"            # commits that added or removed this text
```

**Why it matters in DevOps:** During an incident, `git log` on a config or manifest file quickly answers "what changed recently?"

### git diff

**In simple words:** `git diff` shows the exact lines that are different between two states.

**How it works:**
- `git diff` : working tree vs staging area (unstaged changes).
- `git diff --staged` (same as `--cached`): staging area vs last commit.
- `git diff HEAD` : working tree vs last commit.
- `git diff main..feature` : between two branches.
- `git diff main...feature` : changes on `feature` since it split from `main` (what a pull request shows).

**Example:**

```bash
git diff
git diff --staged
git diff main...feature/login
git diff --name-only HEAD~1 HEAD
```

**Why it matters in DevOps:** Pipelines use `git diff --name-only` to decide what to build (for example, only rebuild the services whose folders changed in a monorepo).

### .gitignore

**In simple words:** `.gitignore` is a file that lists patterns of files Git should not track, such as build output, logs, and secret files.

**How it works:**
- Each line is a pattern: `*.log`, `node_modules/`, `.env`, `/build`.
- `!` negates a pattern: `!keep.log`.
- `.gitignore` only affects untracked files. If a file is already tracked, you must remove it from the index: `git rm --cached <file>`.
- There can be `.gitignore` files in subfolders, a global ignore file (`core.excludesFile`), and a local-only file `.git/info/exclude`.
- `git check-ignore -v <file>` tells you which rule ignores a file.

**Example:**

```gitignore
# Build output
dist/
build/
*.log

# Dependencies
node_modules/
.venv/

# Secrets and local config
.env
*.pem
terraform.tfstate*
.terraform/
```

```bash
git rm --cached .env
echo ".env" >> .gitignore
git commit -m "Stop tracking .env"
git check-ignore -v .env
```

**Why it matters in DevOps:** A good `.gitignore` is the first defense against leaking secrets, Terraform state files, and large build artifacts into the repository.

---

## Part 4: Branching and merging

### Branches

**In simple words:** A branch is a separate line of work. It lets you build a feature or fix a bug without touching the main code until it is ready. Technically, a branch is just a movable pointer to a commit.

**How it works:**
- Creating a branch creates a small ref file; no files are copied.
- When you commit on a branch, only that branch pointer moves.
- `git switch` (Git 2.23+) is the modern command to change branches. `git checkout` still works but does many unrelated jobs.
- `git branch -d` deletes a merged branch. `git branch -D` forces deletion.

**Example:**

```bash
git branch                       # list local branches
git switch -c feature/login      # create and switch
git switch main                  # switch back
git branch -m old-name new-name  # rename
git branch -d feature/login      # delete after merge
git branch --merged main         # branches already merged into main
```

**Why it matters in DevOps:** Branches are the basis of pull requests, preview environments, and branching strategies. Many pipelines behave differently per branch (for example, deploy `main` to staging, deploy tags to production).

### Merging

**In simple words:** Merging takes the changes from one branch and combines them into another branch.

**How it works:**
- You switch to the target branch, then run `git merge <source>`.
- Git finds the **merge base** (the last common commit of the two branches).
- Depending on history, Git does a fast-forward merge or a 3-way merge.
- `git merge --no-ff` always creates a merge commit, even when a fast-forward is possible.
- `git merge --squash` combines all changes into the staging area so you make one single commit (no merge commit, no branch history).

**Example:**

```bash
git switch main
git merge feature/login
git merge --no-ff feature/login -m "Merge feature/login"
git merge --squash feature/login && git commit -m "Add login feature"
git merge --abort               # cancel a merge in progress
```

**Why it matters in DevOps:** Pull request "merge buttons" on GitHub, GitLab, and Bitbucket use these exact options (merge commit, squash, rebase). Teams choose one to keep history clean and predictable.

### Fast-forward merge vs 3-way merge

**In simple words:** If the target branch has not moved since you created your branch, Git just slides the pointer forward (fast-forward). If both branches have new commits, Git creates a new merge commit that joins them (3-way merge).

**How it works:**
- **Fast-forward:** `main` is a direct ancestor of `feature`. Git moves `main` to the tip of `feature`. No new commit. History stays linear.
- **3-way merge:** both branches moved. Git compares three snapshots: the merge base, the tip of the target, and the tip of the source. It creates a merge commit with two parents.
- `git merge --ff-only` refuses to merge unless a fast-forward is possible. Useful for strict linear history.

```text
Fast-forward:
  main:    A---B
  feature:      \---C---D
  after:   A---B---C---D   (main now points at D)

3-way merge:
  main:    A---B---E
  feature:      \---C---D
  after:   A---B---E---M   (M has parents E and D)
                \---C---D/
```

**Example:**

```bash
git merge --ff-only feature/login
git log --oneline --graph
```

**Why it matters in DevOps:** Merge commits record exactly when a feature entered `main`, which helps with reverting a whole feature. Linear history is easier to read and bisect. Interviewers often ask you to explain this difference.

### Merge conflicts

**In simple words:** A conflict happens when two branches change the same lines of the same file (or one deletes a file the other edits), and Git cannot decide which version to keep. You must decide.

**How it works:**
- Git stops the merge and marks the conflicting files.
- Inside the file you will see conflict markers:

```text
<<<<<<< HEAD
timeout: 30
=======
timeout: 60
>>>>>>> feature/tuning
```

- You edit the file to the correct final content, remove the markers, then `git add` the file and `git commit` (or `git merge --continue`).
- `git merge --abort` returns to the state before the merge.
- `git checkout --ours <file>` or `--theirs <file>` takes one side completely.
- Enabling `git config --global rerere.enabled true` makes Git remember how you resolved a conflict and reuse it.

**Example:**

```bash
git merge feature/tuning
git status                     # shows "both modified: config.yaml"
# edit config.yaml and remove markers
git add config.yaml
git commit                     # or: git merge --continue
```

**Why it matters in DevOps:** Conflicts are common in shared config files, lockfiles, and Kubernetes manifests. Small, frequent merges (trunk-based development) reduce conflicts. Never commit conflict markers; CI linting can catch them.

### Rebase

**In simple words:** Rebase moves your commits so they start from a new base commit. It is like saying "pretend I started my work from the latest `main`". The result is a straight, linear history.

**How it works:**
- `git rebase main` (while on `feature`) takes each commit from `feature` that is not in `main` and replays it on top of `main`.
- Each replayed commit gets a new SHA, because its parent changed.
- Conflicts can happen per commit. Fix them, `git add`, then `git rebase --continue`. Use `git rebase --abort` to cancel.
- **Golden rule:** do not rebase commits that others have already pulled (shared/public branches). It rewrites history and forces others to fix their clones.
- After rebasing a branch you already pushed, you must force push. Use `git push --force-with-lease`, which refuses to overwrite work you have not seen.

```text
Before:  main:    A---B---E
         feature:      \---C---D
After:   main:    A---B---E
         feature:          \---C'---D'
```

**Example:**

```bash
git switch feature/login
git fetch origin
git rebase origin/main
# resolve conflicts if any
git add <file> && git rebase --continue
git push --force-with-lease
```

**Why it matters in DevOps:** Rebasing your feature branch on the latest `main` before opening or updating a pull request makes CI test your code against current `main` and keeps history clean.

### Interactive rebase

**In simple words:** Interactive rebase lets you edit your own recent commits before sharing them: squash several into one, reorder them, change messages, or drop some.

**How it works:**
- `git rebase -i HEAD~4` opens an editor with the last 4 commits, oldest first.
- Commands per line: `pick` (keep), `reword` (change message), `edit` (stop to change content), `squash` (combine with previous, keep both messages), `fixup` (combine, discard this message), `drop` (remove).
- `git commit --fixup <sha>` followed by `git rebase -i --autosquash <base>` automatically places fixup commits.

**Example:**

```bash
git rebase -i HEAD~4
```

```text
pick 1a2b3c4 Add login form
fixup 5d6e7f8 Fix typo
reword 9a8b7c6 Add validation
drop 3c4d5e6 Debug prints
```

**Why it matters in DevOps:** Clean commits make reviews faster, make `git revert` precise, and make generated changelogs readable. Do this only on your own branch before merging.

### Merge vs rebase

**In simple words:** Both combine work from two branches. Merge keeps the true history and adds a merge commit. Rebase rewrites your commits to create a straight line.

**How it works:**

| Point | Merge | Rebase |
|-------|-------|--------|
| History | True, shows branches | Linear, rewritten |
| New commit | Merge commit (unless fast-forward) | None, but new SHAs for moved commits |
| Safe on shared branches | Yes | No (rewrites history) |
| Conflicts | Resolved once | May be resolved per commit |
| Reverting a feature | Revert the one merge commit | Revert each commit (or squash first) |

- Common team practice: rebase your private feature branch on `main` to stay up to date, then merge (or squash merge) into `main` through a pull request.

**Example:**

```bash
# Update feature branch with latest main
git rebase origin/main        # linear
# or
git merge origin/main         # keeps a merge commit
```

**Why it matters in DevOps:** This is one of the most common interview questions. The best answer shows you know the trade-off and the golden rule, and that the team's choice is usually enforced by repository settings.

### Cherry-pick

**In simple words:** Cherry-pick copies one specific commit from another branch and applies it to your current branch.

**How it works:**
- `git cherry-pick <sha>` creates a new commit with the same changes but a new SHA.
- You can pick several commits or a range: `git cherry-pick A^..B`.
- `-x` adds "(cherry picked from commit ...)" to the message, which helps tracking.
- Conflicts are handled like a merge: fix, `git add`, `git cherry-pick --continue`.

**Example:**

```bash
git switch release/1.4
git cherry-pick -x 7f3e2d1
git push origin release/1.4
```

**Why it matters in DevOps:** The classic use is a hotfix: the fix is merged to `main`, then cherry-picked into a release branch so it can be shipped without other unreleased features.

---

## Part 5: Undoing and saving work

### git restore

**In simple words:** `git restore` undoes changes to files. It can throw away edits in your working tree or remove files from the staging area.

**How it works:**
- `git restore <file>` discards unstaged changes in the working tree (the edits are lost).
- `git restore --staged <file>` unstages a file but keeps your edits.
- `git restore --source=HEAD~2 <file>` brings back a file as it was two commits ago.
- It was added in Git 2.23 to replace the file-related jobs of `git checkout`.

**Example:**

```bash
git restore app.py
git restore --staged app.py
git restore --source=main -- config.yaml
```

**Why it matters in DevOps:** It is the safe, clear way to undo local file changes without touching commits or branches.

### git revert

**In simple words:** `git revert` creates a new commit that does the opposite of an old commit. History is not rewritten; you just add an "undo" commit on top.

**How it works:**
- `git revert <sha>` computes the reverse patch and commits it.
- Safe for shared branches like `main`, because no existing commit is changed.
- To revert a merge commit you must choose which parent is the mainline: `git revert -m 1 <merge-sha>`.
- `git revert --no-commit` lets you revert several commits and make one combined commit.

**Example:**

```bash
git revert 4b5c6d7
git revert -m 1 9e8f7a6        # undo a merged pull request
git push origin main
```

**Why it matters in DevOps:** When a bad change reaches `main` and production, revert is the standard, auditable rollback. In GitOps, reverting the commit makes the controller roll the cluster back automatically.

### git reset (soft, mixed, hard)

**In simple words:** `git reset` moves the current branch pointer to another commit. The mode decides what happens to the staging area and your files.

**How it works:**

| Mode | Branch pointer | Staging area | Working tree | Use case |
|------|----------------|--------------|--------------|----------|
| `--soft` | Moves | Kept (changes stay staged) | Kept | Combine last commits into one |
| `--mixed` (default) | Moves | Reset (changes unstaged) | Kept | Undo commits but keep edits to re-stage |
| `--hard` | Moves | Reset | Reset (edits lost) | Throw everything away |

- `git reset` rewrites history of the current branch. Do not use it on commits that are already pushed to a shared branch.
- Uncommitted changes lost with `--hard` cannot be recovered with reflog. Committed work usually can.
- `git reset <file>` (no commit) unstages a file, same as `git restore --staged <file>`.

**Example:**

```bash
git reset --soft HEAD~3     # last 3 commits become staged changes
git commit -m "Single clean commit"

git reset HEAD~1            # undo last commit, keep changes unstaged
git reset --hard origin/main   # make local branch exactly match remote
```

**Why it matters in DevOps:** Very useful locally, dangerous on shared branches. Interviewers often ask "revert vs reset" to see if you understand shared history safety.

### Revert vs reset vs restore

**In simple words:** `restore` works on files, `reset` moves a branch pointer (rewrites history), and `revert` adds a new undo commit (keeps history).

**How it works:**
- Use **restore** to undo file changes that are not committed.
- Use **reset** to undo local commits that nobody else has.
- Use **revert** to undo commits that are already pushed and shared.

**Example:**

```bash
git restore file.txt        # discard local edits
git reset --soft HEAD~1     # undo my last local commit
git revert abc1234          # undo a pushed commit safely
```

**Why it matters in DevOps:** Choosing the wrong one can break teammates' clones or erase work. Branch protection on `main` usually blocks force pushes, which makes revert the only option there.

### Stash

**In simple words:** Stash saves your uncommitted changes in a temporary shelf and gives you a clean working tree. Later you take them back.

**How it works:**
- `git stash` (or `git stash push -m "msg"`) saves tracked changes. Add `-u` to include untracked files.
- `git stash list` shows saved stashes.
- `git stash pop` applies the latest stash and removes it. `git stash apply` applies but keeps it.
- `git stash drop` deletes one stash. `git stash branch <name>` creates a branch from a stash.

**Example:**

```bash
git stash push -u -m "WIP: login form"
git switch main
# fix urgent bug, commit, push
git switch feature/login
git stash pop
```

**Why it matters in DevOps:** Perfect when you must quickly switch to a hotfix or pull the latest changes without committing half-done work.

### Tags and releases

**In simple words:** A tag is a permanent name for a specific commit, usually a version like `v1.4.0`. A release is a platform feature (GitHub, GitLab) built on a tag, with notes and downloadable files.

**How it works:**
- **Lightweight tag:** just a ref pointing to a commit. `git tag v1.0.0`
- **Annotated tag:** a full object with tagger, date, message, and optional signature. `git tag -a v1.0.0 -m "Release 1.0.0"`. Recommended for releases.
- Tags are not pushed by default: use `git push origin v1.0.0` or `git push origin --tags`.
- Unlike branches, tags should not move. If a tag was wrong, create a new version instead of moving it.
- Versions usually follow Semantic Versioning: `MAJOR.MINOR.PATCH`.
- `git describe --tags` prints the nearest tag plus commits since then (for example `v1.4.0-3-g3f9c2ab`).

**Example:**

```bash
git tag -a v1.4.0 -m "Release 1.4.0"
git push origin v1.4.0
git tag -l "v1.*"
git show v1.4.0
git tag -d v1.4.0-bad && git push origin --delete v1.4.0-bad
```

**Why it matters in DevOps:** Many pipelines deploy to production only when a tag like `v*` is pushed. The tag becomes the Docker image tag and the release version.

---

## Part 6: Working with remotes

### Remotes and origin

**In simple words:** A remote is a named link to another copy of the repository, usually on GitHub, GitLab, or Bitbucket. `origin` is the default name for the one you cloned from.

**How it works:**
- `git remote -v` lists remotes and their URLs.
- You can have several remotes, for example `origin` (your fork) and `upstream` (the original project).
- Remote-tracking branches like `origin/main` are your local, read-only memory of the remote state.

**Example:**

```bash
git remote -v
git remote add upstream https://github.com/example-org/app.git
git remote set-url origin git@github.com:my-user/app.git
git remote remove upstream
```

**Why it matters in DevOps:** Mirroring repositories, fork-based contributions, and migrating between platforms are all remote operations.

### Fetch vs pull

**In simple words:** `fetch` downloads new commits from the remote but does not change your files. `pull` is `fetch` plus `merge` (or `rebase`) into your current branch.

**How it works:**
- `git fetch origin` updates `origin/main` and other remote-tracking branches only. Safe at any time.
- `git pull` = `git fetch` + `git merge origin/<branch>`.
- `git pull --rebase` = `git fetch` + `git rebase origin/<branch>`. Avoids extra merge commits.
- `git config --global pull.rebase true` makes rebase the default. `pull.ff only` refuses non-fast-forward pulls.
- `git fetch --prune` removes remote-tracking branches that were deleted on the remote.

**Example:**

```bash
git fetch origin
git log --oneline main..origin/main    # what is new on the remote
git diff main origin/main
git pull --rebase
```

**Why it matters in DevOps:** Fetching first and reviewing changes before merging is safer on servers and in scripts. GitOps controllers essentially "fetch" on a schedule and compare desired state with live state.

### Push and upstream branches

**In simple words:** `push` uploads your local commits to the remote. The upstream is the remote branch your local branch is linked to, so that `git push` and `git pull` know where to go.

**How it works:**
- `git push -u origin feature/login` pushes and sets upstream (`-u` = `--set-upstream`).
- After that, plain `git push` and `git pull` work on that branch.
- A push is rejected if the remote has commits you do not have (non-fast-forward). Fetch and integrate first.
- `git push --force-with-lease` is the safe force push. Plain `--force` can overwrite others' work.
- `git branch -vv` shows each branch's upstream and whether it is ahead or behind.
- `git push origin --delete feature/login` deletes a remote branch.

**Example:**

```bash
git push -u origin feature/login
git branch -vv
git status       # "Your branch is ahead of 'origin/feature/login' by 2 commits."
```

**Why it matters in DevOps:** A push is the event that triggers most CI pipelines. Branch protection rules on the server decide who can push where.

---

## Part 7: Team workflows

### Pull requests and code review

**In simple words:** A pull request (PR), called a merge request (MR) in GitLab, is a request to merge one branch into another, with a page where teammates review the changes and CI checks run before merging.

**How it works:**
- You push a branch and open a PR targeting `main`.
- CI runs automatically: build, tests, linting, security scans. Results appear as status checks.
- Reviewers comment on lines, request changes, or approve.
- **Branch protection rules** can require: a number of approvals, passing checks, up-to-date branches, signed commits, linear history, and no force pushes.
- `CODEOWNERS` file assigns reviewers automatically based on file paths.
- Merge options: merge commit, squash and merge, rebase and merge.
- Draft PRs show work in progress without asking for review.

**Example:**

```bash
git switch -c feature/rate-limit
git commit -am "Add rate limiting to API"
git push -u origin feature/rate-limit
# with GitHub CLI:
gh pr create --base main --title "Add rate limiting" --body "Closes #42"
gh pr checks
gh pr merge --squash --delete-branch
```

```text
# .github/CODEOWNERS
/terraform/      @example-org/platform-team
/k8s/            @example-org/sre-team
*.md             @example-org/docs-team
```

**Why it matters in DevOps:** PRs are the quality gate of the whole delivery process. They combine human review with automated checks, and they provide the audit trail for every change to code and infrastructure.

### Branching strategies

**In simple words:** A branching strategy is a team agreement about which branches exist, how long they live, and how code moves to production.

**How it works:**
- **Trunk-based development:** everyone integrates into `main` (the trunk) very often, at least daily. Feature branches are tiny and short-lived (hours to a day or two). Unfinished features are hidden behind feature flags. Best fit for continuous delivery.
- **GitHub flow:** `main` is always deployable. Create a feature branch, open a PR, review, merge to `main`, deploy. Simple and popular for web apps and services.
- **GitFlow:** long-lived `main` (production) and `develop` (integration) branches, plus `feature/*`, `release/*`, and `hotfix/*` branches. Good for software with planned, versioned releases. Heavy for continuous deployment.
- **Release branches:** cut `release/1.4` from `main` when preparing a release. Only fixes go there (often cherry-picked from `main`). Lets you support several versions at once.
- GitLab flow is a related model that adds environment branches (for example `staging`, `production`) or release branches.

| Strategy | Long-lived branches | Release speed | Complexity | Good for |
|----------|--------------------|---------------|------------|----------|
| Trunk-based | `main` only | Very fast | Low (needs good CI and feature flags) | CI/CD, high-performing teams |
| GitHub flow | `main` only | Fast | Low | Web services, SaaS |
| GitFlow | `main`, `develop` | Slower, planned | High | Versioned products, mobile, on-prem software |
| Release branches | `main` + `release/*` | Medium | Medium | Supporting multiple versions |

**Example:**

```bash
# GitHub flow
git switch -c feature/search main
git push -u origin feature/search   # then open PR to main

# Release branch with hotfix
git switch -c release/1.4 main
git cherry-pick -x <fix-sha-from-main>
git tag -a v1.4.1 -m "Hotfix 1.4.1"
```

**Why it matters in DevOps:** The branching strategy decides how pipelines are designed: which branches deploy where, how hotfixes flow, and how often conflicts happen. Research on delivery performance (for example the DORA reports) links trunk-based development with better delivery performance.

### Commit message conventions

**In simple words:** A commit message should explain what changed and why, in a consistent format, so humans and tools can read history easily.

**How it works:**
- Common rules: short subject line (about 50 characters, imperative mood: "Add", "Fix", not "Added"), blank line, then a body explaining why (wrapped near 72 characters).
- **Conventional Commits** format: `<type>(<optional scope>): <description>`.
  - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
  - `!` after the type or a `BREAKING CHANGE:` footer marks a breaking change.
- Tools like semantic-release or release-please read these messages to calculate the next version and generate changelogs.
- Reference issue or ticket IDs (for example `Refs: PROJ-123`) so tools can link commits.

**Example:**

```text
feat(api): add rate limiting to login endpoint

Limit login attempts to 5 per minute per IP to reduce
brute-force attacks.

Refs: PROJ-123
```

```text
fix(helm)!: rename service port from http to web

BREAKING CHANGE: ingress rules must use the new port name.
```

**Why it matters in DevOps:** Consistent messages enable automatic semantic versioning, changelogs, and release notes. A commitlint check in CI or a commit-msg hook can enforce the format.

### Git hooks and pre-commit

**In simple words:** Hooks are scripts that Git runs automatically at certain moments, such as before a commit or before a push. They let you check things early on your own machine.

**How it works:**
- Client-side hooks live in `.git/hooks/` (for example `pre-commit`, `commit-msg`, `pre-push`). They are not committed or shared by default.
- To share hooks, store them in the repo and set `git config core.hooksPath .githooks`, or use a framework.
- The **pre-commit framework** (pre-commit.com) uses a `.pre-commit-config.yaml` file to install and run checks: formatting, linting, YAML validation, secret scanning, Terraform fmt.
- Server-side hooks (`pre-receive`, `update`, `post-receive`) run on the server. Hosting platforms provide similar controls through branch protection and push rules.
- Hooks can be skipped with `git commit --no-verify`, so CI must still run the same checks.

**Example:**

```bash
# simple shared hook
mkdir -p .githooks
cat > .githooks/pre-commit <<'EOF'
#!/bin/sh
if git diff --cached | grep -qE 'AKIA[0-9A-Z]{16}'; then
  echo "Possible AWS key found. Commit blocked."
  exit 1
fi
EOF
chmod +x .githooks/pre-commit
git config core.hooksPath .githooks
```

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-merge-conflict
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
```

```bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

(Use the latest `rev` values available when you set this up.)

**Why it matters in DevOps:** Hooks "shift left": problems are caught on the developer's machine in seconds instead of minutes later in CI. The same checks then run in CI as the enforced gate.

---

## Part 8: Advanced and operational topics

### Handling secrets committed by mistake

**In simple words:** If a password, token, or key is committed, assume it is leaked, even if you delete it in the next commit. The old commit still contains it. The first job is to revoke the secret, then clean the history.

**How it works:**
1. **Revoke and rotate the secret immediately** (create a new key, disable the old one). This is the most important step. Cleaning history does not "un-leak" a secret that was already pushed.
2. Check access logs of the affected system for misuse.
3. If the commit was **not pushed yet**: fix it locally with `git commit --amend` or `git reset` and recommit.
4. If it **was pushed**: remove it from all history with `git filter-repo` (recommended) or BFG Repo-Cleaner. The older `git filter-branch` is slow and not recommended.
5. Force push the cleaned history, and ask everyone to re-clone (old clones still contain the secret).
6. On hosted platforms, cached views, forks, and pull request refs may still hold the data; contact platform support if needed.
7. Prevent it next time: `.gitignore`, pre-commit secret scanning (gitleaks, detect-secrets), push protection / secret scanning on the platform, and a secrets manager (Vault, cloud secret managers).

**Example:**

```bash
# Not pushed yet: remove the file from the last commit
git rm --cached .env
echo ".env" >> .gitignore
git commit --amend --no-edit

# Already pushed: rewrite history (after rotating the secret!)
pip install git-filter-repo
git filter-repo --path .env --invert-paths
# or replace the secret text everywhere:
# echo 'AKIAEXAMPLEKEY==>REMOVED' > replacements.txt
# git filter-repo --replace-text replacements.txt
git remote add origin <url>    # filter-repo removes origin as a safety step
git push --force --all
git push --force --tags
```

**Why it matters in DevOps:** Leaked cloud keys are found by automated scanners within minutes and abused. Interviewers want to hear "rotate first, then clean, then prevent".

### Monorepo vs polyrepo

**In simple words:** A monorepo keeps many projects or services in one repository. A polyrepo setup gives each project or service its own repository.

**How it works:**

| Point | Monorepo | Polyrepo |
|-------|----------|----------|
| Code sharing | Easy, one place | Needs packages or submodules |
| Atomic changes across services | One commit or PR | Several PRs, must coordinate |
| CI | Needs path filters and smart build tools (for example Bazel, Nx, Turborepo) to build only what changed | Simple per-repo pipelines |
| Access control | Harder (CODEOWNERS helps) | Easy per repo |
| Repo size and speed | Can get large; use sparse checkout, partial clone | Small and fast |
| Versioning | Often one version for all, or per-folder tags | Independent versions |

- Git features that help monorepos: `git sparse-checkout`, partial clone (`--filter=blob:none`), and `git worktree`.
- Git submodules and subtrees can link repositories, but submodules add complexity.

**Example:**

```bash
git clone --filter=blob:none --sparse https://github.com/example-org/monorepo.git
cd monorepo
git sparse-checkout set services/payments libs/common

# CI: only build services that changed
git diff --name-only origin/main...HEAD | cut -d/ -f1-2 | sort -u
```

**Why it matters in DevOps:** The repo layout shapes the CI/CD design, ownership, and release process. There is no single right answer; explain the trade-offs.

### Git in CI/CD

**In simple words:** Git events (push, pull request, tag) are the triggers for CI/CD pipelines, and Git data (SHA, branch, tag) becomes the version of what is built and deployed.

**How it works:**
- **Triggers:** push to a branch, opening or updating a PR, pushing a tag, or a schedule.
- **Checkout:** CI clones the repo, often shallow (`fetch-depth: 1` in GitHub Actions). Some steps need full history (`fetch-depth: 0`) for tags, changelogs, or `git describe`.
- **Versioning:** build artifacts and images are tagged with the commit SHA and/or Git tag.
- **Path filters:** only run pipelines when certain folders change.
- **Status checks:** CI reports pass/fail back to the PR. Branch protection blocks merging until checks pass.
- **GitOps:** a Git repo holds the desired state (Kubernetes manifests, Helm values). A controller like Argo CD or Flux syncs the cluster to match Git. Deploy = merge a PR. Rollback = revert a commit.
- **Credentials:** CI uses deploy keys, tokens with minimal scope, or the platform's built-in token. Never hard-code tokens in the repo.

**Example:**

```yaml
# .github/workflows/ci.yml
name: ci
on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]
    paths: ['src/**', 'Dockerfile']
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - run: echo "Building commit ${GITHUB_SHA::7}"
      - run: docker build -t app:${GITHUB_SHA::7} .
```

**Why it matters in DevOps:** This is where Git and DevOps meet directly. A good engineer can explain the full chain: commit, push, PR, checks, merge, build, tag, deploy, and rollback.

### Reflog: recovering lost work

**In simple words:** The reflog is Git's private diary of where HEAD and each branch pointed in your local repository. Even if a commit seems lost after a reset, rebase, or deleted branch, the reflog usually still knows its SHA.

**How it works:**
- `git reflog` lists every move of HEAD: commits, checkouts, resets, rebases, merges.
- Entries look like `HEAD@{3}`. You can reset to them or create a branch from them.
- The reflog is local only. It is not pushed or cloned.
- Entries expire (by default after 90 days for reachable commits and 30 days for unreachable ones), and `git gc` can then delete unreferenced objects.
- Reflog cannot recover changes that were never committed (for example, edits lost with `reset --hard`). For staged but uncommitted files, `git fsck --lost-found` can sometimes find dangling blobs.

**Example:**

```bash
git reset --hard HEAD~3          # oops, lost 3 commits
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~3
# 9f8e7d6 HEAD@{1}: commit: Add payment retry
git reset --hard 9f8e7d6         # or: git reset --hard HEAD@{1}

git branch -D feature/x          # oops, deleted a branch
git reflog | grep feature/x
git branch feature/x <sha>
```

**Why it matters in DevOps:** Knowing reflog turns a panic moment into a one-minute fix. It is a favorite scenario question in interviews.

### Bisect: finding the commit that introduced a bug

**In simple words:** `git bisect` finds the exact commit that broke something by doing a binary search through history. You mark a good commit and a bad commit, and Git checks out commits in the middle until it finds the first bad one.

**How it works:**
- `git bisect start`, `git bisect bad` (current is broken), `git bisect good <sha-or-tag>` (this one worked).
- Git checks out a middle commit. You test and mark it `good` or `bad`. Repeat.
- With 1,000 commits, you need only about 10 steps (log2 of 1000).
- `git bisect run <script>` automates it: the script exits 0 for good, 1 to 124 or 126 to 127 for bad, and 125 to skip.
- `git bisect reset` returns to where you started.

**Example:**

```bash
git bisect start
git bisect bad HEAD
git bisect good v1.3.0
git bisect run ./test.sh
# Git prints: "<sha> is the first bad commit"
git bisect reset
```

**Why it matters in DevOps:** When a regression appears and nobody knows why, bisect with an automated test finds the cause quickly. It works best with small commits where every commit builds.

### Other useful advanced tools

**In simple words:** A few extra commands that make daily work easier and often come up in senior interviews.

**How it works:**
- `git blame <file>`: shows who last changed each line and in which commit.
- `git worktree add ../hotfix main`: check out a second branch in another folder without stashing.
- `git shortlog -sn`: commit counts per author.
- `git clean -fd`: delete untracked files and folders (use `-n` first for a dry run).
- Signed commits (`git commit -S`, GPG or SSH signing) prove who made a commit; platforms show them as "Verified".
- Git LFS stores large binary files outside normal Git objects.

**Example:**

```bash
git blame -L 10,30 deploy.yaml
git worktree add ../app-hotfix main
git clean -n && git clean -fd
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git commit -S -m "Signed commit"
```

**Why it matters in DevOps:** These tools help in investigations (blame, log), in fast context switching (worktree), and in supply chain security (signed commits).

---

## Summary

- Git stores snapshots as objects (blob, tree, commit, tag) identified by SHA hashes. Branches and tags are just refs that point to commits. HEAD points to where you are.
- Daily flow: edit, `git add`, `git commit`, `git push`, open a PR, review, merge.
- Merge keeps true history; rebase makes it linear but rewrites SHAs. Never rebase shared branches.
- Undo safely: `restore` for files, `reset` for local commits, `revert` for shared commits.
- `reflog` recovers lost commits. `bisect` finds the commit that broke something.
- Leaked secret: rotate first, then clean history, then prevent.
- Git events trigger CI/CD; in GitOps, Git is the source of truth for deployments.

Next: practice everything in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
