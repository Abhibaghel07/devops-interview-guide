# Git Labs and Practice

These labs use local Git and a free GitHub account. Run all commands in a terminal (Linux, macOS, WSL, or Git Bash on Windows).

## Before you start

```bash
git --version                          # 2.23 or newer
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"     # or "code --wait", "vim"
```

Create a practice folder that you can delete later:

```bash
mkdir -p ~/git-labs && cd ~/git-labs
```

A helpful alias for viewing history (used in many labs):

```bash
git config --global alias.lg "log --oneline --graph --all --decorate"
```

## Lab list

| Lab | Topic |
|-----|-------|
| 1 | First repository and the three areas |
| 2 | Looking inside Git (objects, SHA, HEAD, refs) |
| 3 | Branches, fast-forward and 3-way merge |
| 4 | Merge conflicts |
| 5 | Rebase and interactive rebase |
| 6 | Undo: restore, reset, revert |
| 7 | Recover lost work with reflog |
| 8 | Stash and cherry-pick |
| 9 | Remotes on GitHub: push, fetch, pull, upstream |
| 10 | Pull request, branch protection, and a CI check |
| 11 | Tags, pre-commit hooks, and secret cleanup |
| 12 | Bisect to find a bad commit |

---

## Lab 1: First repository and the three areas

**Goal:** Create a repository and see how a file moves from working tree to staging area to commit.

**Setup:**

```bash
mkdir lab1 && cd lab1
git init
```

**Steps:**

1. Check the empty state:
   ```bash
   git status
   ```
2. Create a file and check status:
   ```bash
   echo "app: demo" > config.yaml
   git status
   ```
3. Stage the file:
   ```bash
   git add config.yaml
   git status
   ```
4. Commit:
   ```bash
   git commit -m "Add config file"
   git log --oneline
   ```
5. Change the file and compare the areas:
   ```bash
   echo "replicas: 2" >> config.yaml
   git diff              # working tree vs staging
   git add config.yaml
   git diff              # now empty
   git diff --staged     # staging vs last commit
   git commit -m "Set replicas to 2"
   ```
6. Add a `.gitignore`:
   ```bash
   echo "debug log" > app.log
   echo "*.log" > .gitignore
   git status            # app.log is not shown
   git add .gitignore
   git commit -m "Ignore log files"
   ```

**Expected result:** `git log --oneline` shows 3 commits. `git status` shows "nothing to commit, working tree clean". `app.log` is never listed.

**Break it and fix it:**

- Commit a file that should be ignored, then stop tracking it:
  ```bash
  echo "SECRET=123" > .env
  git add .env && git commit -m "Oops add env"
  echo ".env" >> .gitignore
  git status                 # .env still tracked, .gitignore change shows
  git rm --cached .env
  git add .gitignore
  git commit -m "Stop tracking .env"
  git status                 # .env is now ignored
  ```
- Note: `.env` is still inside the "Oops add env" commit. Lab 11 shows how to clean history.

---

## Lab 2: Looking inside Git

**Goal:** See blobs, trees, commits, SHA hashes, HEAD, and refs with your own eyes.

**Setup:** Use the `lab1` repository.

```bash
cd ~/git-labs/lab1
```

**Steps:**

1. Look at HEAD and the branch ref:
   ```bash
   cat .git/HEAD                 # ref: refs/heads/main
   cat .git/refs/heads/main      # a SHA
   git rev-parse HEAD            # same SHA
   ```
2. Inspect the commit object:
   ```bash
   git cat-file -t HEAD          # commit
   git cat-file -p HEAD          # tree, parent, author, committer, message
   ```
3. Inspect the tree:
   ```bash
   git cat-file -p 'HEAD^{tree}'
   ```
4. Inspect a blob:
   ```bash
   git cat-file -p HEAD:config.yaml
   ```
5. Prove content addressing:
   ```bash
   git hash-object config.yaml          # SHA of the current content
   git rev-parse HEAD:config.yaml       # same SHA, the blob in HEAD
   ```
6. Detached HEAD:
   ```bash
   git switch --detach HEAD~1
   cat .git/HEAD                 # a raw SHA, not a ref
   git switch main
   ```

**Expected result:** You can explain that a commit points to a tree, the tree points to blobs, and `main` is a file containing a commit SHA.

**Break it and fix it:**

- Make a commit in detached HEAD and "lose" it:
  ```bash
  git switch --detach HEAD
  echo "temp" > temp.txt && git add temp.txt && git commit -m "Detached work"
  git rev-parse --short HEAD    # note this SHA
  git switch main               # Git warns you are leaving a commit behind
  ```
- Fix: create a branch from it (Git prints the SHA in the warning):
  ```bash
  git branch saved-work <sha>
  git lg
  ```

---

## Lab 3: Branches, fast-forward and 3-way merge

**Goal:** See the difference between a fast-forward merge and a 3-way merge.

**Setup:**

```bash
cd ~/git-labs && mkdir lab3 && cd lab3 && git init
echo "line 1" > app.txt && git add . && git commit -m "Initial commit"
```

**Steps:**

1. Fast-forward merge:
   ```bash
   git switch -c feature/a
   echo "feature a" > a.txt && git add . && git commit -m "Add feature a"
   git switch main
   git merge feature/a           # "Fast-forward"
   git lg                        # straight line, no merge commit
   ```
2. 3-way merge:
   ```bash
   git switch -c feature/b
   echo "feature b" > b.txt && git add . && git commit -m "Add feature b"
   git switch main
   echo "main change" > main.txt && git add . && git commit -m "Change on main"
   git merge feature/b -m "Merge feature/b"
   git lg                        # merge commit with two parents
   git cat-file -p HEAD          # two "parent" lines
   ```
3. Force a merge commit even when fast-forward is possible:
   ```bash
   git switch -c feature/c
   echo "c" > c.txt && git add . && git commit -m "Add feature c"
   git switch main
   git merge --no-ff feature/c -m "Merge feature/c"
   git lg
   ```
4. Clean up merged branches:
   ```bash
   git branch --merged main
   git branch -d feature/a feature/b feature/c
   ```

**Expected result:** The graph shows one straight section (fast-forward) and two merge commits (3-way and `--no-ff`).

**Break it and fix it:**

- Try a strict fast-forward when it is not possible:
  ```bash
  git switch -c feature/d
  echo "d" > d.txt && git add . && git commit -m "Add d"
  git switch main
  echo "more" >> main.txt && git commit -am "More on main"
  git merge --ff-only feature/d    # fails: "Not possible to fast-forward"
  ```
- Fix: rebase the feature on main, then fast-forward:
  ```bash
  git switch feature/d
  git rebase main
  git switch main
  git merge --ff-only feature/d    # works now
  ```

---

## Lab 4: Merge conflicts

**Goal:** Create a merge conflict on purpose and resolve it correctly.

**Setup:**

```bash
cd ~/git-labs && mkdir lab4 && cd lab4 && git init
printf "service: web\ntimeout: 30\nreplicas: 2\n" > config.yaml
git add . && git commit -m "Add config"
```

**Steps:**

1. Change the same line on two branches:
   ```bash
   git switch -c tune-timeout
   sed -i 's/timeout: 30/timeout: 60/' config.yaml
   git commit -am "Increase timeout to 60"
   git switch main
   sed -i 's/timeout: 30/timeout: 45/' config.yaml
   git commit -am "Set timeout to 45"
   ```
   (On macOS use `sed -i '' 's/.../.../' config.yaml`.)
2. Merge and see the conflict:
   ```bash
   git merge tune-timeout
   git status                   # both modified: config.yaml
   cat config.yaml
   ```
   You will see:
   ```text
   service: web
   <<<<<<< HEAD
   timeout: 45
   =======
   timeout: 60
   >>>>>>> tune-timeout
   replicas: 2
   ```
3. Resolve: edit the file so it contains the final correct content (for example `timeout: 60`) and no markers.
   ```bash
   printf "service: web\ntimeout: 60\nreplicas: 2\n" > config.yaml
   grep -n '<<<<<<<\|>>>>>>>\|=======' config.yaml   # should print nothing
   git add config.yaml
   git commit -m "Merge tune-timeout, use timeout 60"
   ```
4. Check history:
   ```bash
   git lg
   ```

**Expected result:** A merge commit exists, `config.yaml` has `timeout: 60`, and no conflict markers remain.

**Break it and fix it:**

- Start a conflicting merge and abort it:
  ```bash
  git switch -c c1 && sed -i 's/replicas: 2/replicas: 3/' config.yaml && git commit -am "3 replicas"
  git switch main && sed -i 's/replicas: 2/replicas: 4/' config.yaml && git commit -am "4 replicas"
  git merge c1                 # conflict
  git merge --abort            # back to clean state
  git status
  ```
- Resolve by taking one side completely:
  ```bash
  git merge c1
  git checkout --theirs config.yaml   # take c1's version
  git add config.yaml && git commit -m "Merge c1, take theirs"
  ```

---

## Lab 5: Rebase and interactive rebase

**Goal:** Rebase a feature branch onto `main`, then clean up commits with interactive rebase.

**Setup:**

```bash
cd ~/git-labs && mkdir lab5 && cd lab5 && git init
echo "base" > base.txt && git add . && git commit -m "Initial commit"
git switch -c feature/report
for i in 1 2 3 4; do echo "step $i" >> report.txt; git add .; git commit -m "WIP step $i"; done
git switch main
echo "hotfix" > hotfix.txt && git add . && git commit -m "Hotfix on main"
```

**Steps:**

1. Look at the diverged history:
   ```bash
   git lg
   ```
2. Rebase the feature onto main:
   ```bash
   git switch feature/report
   git rebase main
   git lg                     # feature commits now sit on top of "Hotfix on main"
   ```
   Note that the 4 feature commits have new SHAs.
3. Squash the 4 WIP commits into one clean commit:
   ```bash
   git rebase -i HEAD~4
   ```
   In the editor change the lines to:
   ```text
   pick   <sha1> WIP step 1
   fixup  <sha2> WIP step 2
   fixup  <sha3> WIP step 3
   fixup  <sha4> WIP step 4
   ```
   Save and close. Then fix the message:
   ```bash
   git commit --amend -m "feat(report): add report steps"
   git lg
   ```
4. Merge with a fast-forward:
   ```bash
   git switch main
   git merge --ff-only feature/report
   git lg                     # linear history
   ```

**Expected result:** `main` has a straight history: Initial commit, Hotfix on main, feat(report): add report steps.

**Break it and fix it:**

- Create a rebase conflict and abort, then do it properly:
  ```bash
  git switch -c feature/x
  echo "x version" > hotfix.txt && git commit -am "Change hotfix in x"
  git switch main
  echo "main version" > hotfix.txt && git commit -am "Change hotfix on main"
  git switch feature/x
  git rebase main            # conflict
  git rebase --abort         # back to before the rebase
  git rebase main            # try again
  echo "final version" > hotfix.txt
  git add hotfix.txt
  git rebase --continue      # an editor may open for the message; save and close
  git lg
  ```

---

## Lab 6: Undo with restore, reset, and revert

**Goal:** Use the right undo tool for each situation.

**Setup:**

```bash
cd ~/git-labs && mkdir lab6 && cd lab6 && git init
for i in 1 2 3 4 5; do echo "v$i" > app.txt; git add .; git commit -m "Version $i"; done
git lg
```

**Steps:**

1. Discard an uncommitted edit with `restore`:
   ```bash
   echo "broken" > app.txt
   git restore app.txt
   cat app.txt                # v5
   ```
2. Unstage a file with `restore --staged`:
   ```bash
   echo "draft" > notes.txt && git add notes.txt
   git restore --staged notes.txt
   git status                 # notes.txt is untracked again, content kept
   rm notes.txt
   ```
3. `reset --soft`: undo last 2 commits, keep changes staged:
   ```bash
   git reset --soft HEAD~2
   git status                 # app.txt staged (v5 content)
   git commit -m "Versions 4 and 5 combined"
   ```
4. `reset --mixed`: undo last commit, keep changes unstaged:
   ```bash
   git reset HEAD~1
   git status                 # app.txt modified, not staged
   git commit -am "Version 5 again"
   ```
5. `reset --hard`: throw away the last commit and its changes:
   ```bash
   git reset --hard HEAD~1
   cat app.txt                # v3
   ```
6. `revert`: undo a commit safely by adding a new commit:
   ```bash
   git revert HEAD --no-edit
   cat app.txt                # v2
   git lg                     # new "Revert ..." commit on top
   ```

**Expected result:** You used five different undo methods and can say which one rewrites history (`reset`) and which one does not (`revert`, `restore`).

**Break it and fix it:**

- Revert a merge commit:
  ```bash
  git switch -c feature/m && echo "m" > m.txt && git add . && git commit -m "Add m"
  git switch main && echo "x" > x.txt && git add . && git commit -m "Add x"
  git merge feature/m -m "Merge feature/m"
  git revert HEAD            # fails: "is a merge but no -m option was given"
  git revert -m 1 HEAD --no-edit
  ls                         # m.txt is gone, x.txt stays
  ```

---

## Lab 7: Recover lost work with reflog

**Goal:** Recover commits after a bad `reset --hard` and after deleting a branch.

**Setup:**

```bash
cd ~/git-labs && mkdir lab7 && cd lab7 && git init
for i in 1 2 3 4; do echo "feature $i" >> feature.txt; git add .; git commit -m "Feature part $i"; done
```

**Steps:**

1. Simulate a mistake:
   ```bash
   git reset --hard HEAD~3
   git log --oneline          # only "Feature part 1"
   ```
2. Find the lost commit:
   ```bash
   git reflog
   ```
   Look for the line `commit: Feature part 4` and note the SHA (or `HEAD@{n}`).
3. Restore it:
   ```bash
   git reset --hard HEAD@{1}  # the state before the reset
   git log --oneline          # all 4 commits are back
   ```
4. Delete a branch that was never merged, then recover it:
   ```bash
   git switch -c experiment
   echo "idea" > idea.txt && git add . && git commit -m "Experimental idea"
   git switch main
   git branch -D experiment
   git reflog | grep "Experimental idea"
   git branch experiment <sha-from-reflog>
   git log --oneline experiment
   ```

**Expected result:** All 4 feature commits and the `experiment` branch are back.

**Break it and fix it:**

- Show the limit of reflog: uncommitted work is not recoverable.
  ```bash
  echo "unsaved work" > draft.txt
  git add draft.txt                # staged, not committed
  git reset --hard
  git fsck --lost-found            # may list a "dangling blob"
  git show <blob-sha>              # can recover staged content this way
  ```
- Lesson: commit (or stash) early. Work that was never staged is gone after `reset --hard`.

---

## Lab 8: Stash and cherry-pick

**Goal:** Save unfinished work with stash and copy a single fix to a release branch with cherry-pick.

**Setup:**

```bash
cd ~/git-labs && mkdir lab8 && cd lab8 && git init
echo "v1" > app.txt && git add . && git commit -m "Release 1.0"
git switch -c release/1.0
git switch main
echo "new feature" > feature.txt && git add . && git commit -m "Add new feature"
```

**Steps:**

1. Start some work, then get interrupted:
   ```bash
   echo "half done" >> feature.txt
   echo "new file" > wip.txt
   git stash push -u -m "WIP feature work"
   git status                     # clean
   git stash list
   ```
2. Make an urgent fix on main:
   ```bash
   echo "bug fixed" > fix.txt && git add . && git commit -m "fix: correct crash on start"
   git rev-parse --short HEAD     # note the SHA
   ```
3. Cherry-pick the fix into the release branch:
   ```bash
   git switch release/1.0
   git cherry-pick -x <fix-sha>
   ls                             # fix.txt present, feature.txt NOT present
   git log -1                     # message contains "cherry picked from commit"
   ```
4. Return and restore your work:
   ```bash
   git switch main
   git stash pop
   git status                     # feature.txt modified, wip.txt untracked
   ```

**Expected result:** The release branch has only the fix, not the new feature. Your stashed work is back on `main`.

**Break it and fix it:**

- Stash pop with a conflict:
  ```bash
  git stash push -m "edit app"   # stash current changes
  echo "changed" > feature.txt && git commit -am "Change feature on main"
  git stash pop                  # conflict in feature.txt; the stash is kept
  # edit feature.txt to the final content
  git add feature.txt
  git stash drop                 # remove the stash manually after resolving
  ```

---

## Lab 9: Remotes on GitHub: push, fetch, pull, upstream

**Goal:** Connect a local repository to GitHub and understand fetch vs pull.

**Setup:**

1. On GitHub, create a new **empty** repository named `git-practice` (do not add a README, so there is nothing to merge).
2. Set up authentication. Either:
   - SSH: `ssh-keygen -t ed25519 -C "you@example.com"`, then add `~/.ssh/id_ed25519.pub` in GitHub > Settings > SSH and GPG keys. Test with `ssh -T git@github.com`.
   - Or HTTPS with the GitHub CLI: `gh auth login`.

```bash
cd ~/git-labs && mkdir lab9 && cd lab9 && git init
echo "# git-practice" > README.md && git add . && git commit -m "Initial commit"
```

**Steps:**

1. Add the remote and push with upstream:
   ```bash
   git remote add origin git@github.com:<your-user>/git-practice.git
   git remote -v
   git push -u origin main
   git branch -vv              # main tracks origin/main
   ```
2. Simulate a teammate: clone the same repo into a second folder:
   ```bash
   cd ~/git-labs
   git clone git@github.com:<your-user>/git-practice.git teammate
   cd teammate
   echo "teammate change" >> README.md
   git commit -am "Teammate update"
   git push
   ```
3. Back in the first copy, fetch and inspect before merging:
   ```bash
   cd ~/git-labs/lab9
   git fetch origin
   git status                       # "behind 'origin/main' by 1 commit"
   git log --oneline main..origin/main
   git diff main origin/main
   ```
4. Integrate:
   ```bash
   git pull --rebase                # or: git merge origin/main
   git log --oneline
   ```
5. Push a feature branch and delete it:
   ```bash
   git switch -c feature/docs
   echo "docs" > docs.md && git add . && git commit -m "docs: add docs page"
   git push -u origin feature/docs
   git push origin --delete feature/docs
   git fetch --prune
   git branch -a
   ```

**Expected result:** Both folders have the same history. You saw that `fetch` did not change your files, while `pull` did.

**Break it and fix it:**

- Rejected push (non-fast-forward):
  ```bash
  cd ~/git-labs/teammate && git switch main && git pull
  echo "t2" >> README.md && git commit -am "Teammate second update" && git push
  cd ~/git-labs/lab9 && git switch main
  echo "mine" > mine.txt && git add . && git commit -m "My update"
  git push                         # rejected: "fetch first"
  git pull --rebase                # put my commit on top of teammate's
  git push                         # works
  ```
- Never fix this with `git push --force` on a shared branch; it would delete the teammate's commit.

---

## Lab 10: Pull request, branch protection, and a CI check

**Goal:** Practice the real team workflow: branch, PR, automated check, review rules, merge.

**Setup:** Use the `git-practice` repository from Lab 9.

**Steps:**

1. Add a simple CI workflow on `main`:
   ```bash
   cd ~/git-labs/lab9 && git switch main && git pull
   mkdir -p .github/workflows
   cat > .github/workflows/ci.yml <<'EOF'
   name: ci
   on:
     pull_request:
       branches: [main]
   jobs:
     check:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
         - name: Fail on conflict markers
           run: |
             if grep -rnE '^(<<<<<<<|>>>>>>>)' --exclude-dir=.git .; then
               echo "Conflict markers found"; exit 1
             fi
         - name: Show commit
           run: echo "Testing ${GITHUB_SHA}"
   EOF
   git add . && git commit -m "ci: add basic PR check" && git push
   ```
2. Protect `main` on GitHub: Settings > Branches (or Rules > Rulesets) > add a rule for `main`:
   - Require a pull request before merging
   - Require status checks to pass (select the `check` job after it has run once)
   - Block force pushes
3. Create a branch and open a PR:
   ```bash
   git switch -c feature/greeting
   echo "Hello" > greeting.txt && git add . && git commit -m "feat: add greeting"
   git push -u origin feature/greeting
   gh pr create --base main --title "Add greeting" --body "Adds a greeting file."
   ```
   (Without the GitHub CLI, open the "Compare & pull request" link in the browser.)
4. Watch the check, then merge using squash:
   ```bash
   gh pr checks --watch
   gh pr merge --squash --delete-branch
   git switch main && git pull
   ```

**Expected result:** The PR shows a green check, merging creates one squashed commit on `main`, and the feature branch is deleted.

**Break it and fix it:**

- Try to push directly to `main`:
  ```bash
  echo "direct" >> greeting.txt && git commit -am "Direct push"
  git push                       # rejected by branch protection
  git reset --hard origin/main   # discard the local commit (it was never shared)
  ```
- Open a PR containing a conflict marker line (`<<<<<<< test`) in a file. The CI check fails and the merge button is blocked. Remove the line, push again, and the check passes.

---

## Lab 11: Tags, pre-commit hooks, and secret cleanup

**Goal:** Create release tags, block secrets with a hook, and remove a secret from history.

**Setup:**

```bash
cd ~/git-labs && mkdir lab11 && cd lab11 && git init
echo "app v1" > app.txt && git add . && git commit -m "feat: first release"
pip install pre-commit git-filter-repo
```

**Steps:**

1. Create an annotated tag:
   ```bash
   git tag -a v1.0.0 -m "Release 1.0.0"
   git tag -l
   git show v1.0.0
   git describe --tags            # v1.0.0
   echo "app v1.1" > app.txt && git commit -am "feat: improve app"
   git describe --tags            # v1.0.0-1-g<sha>
   ```
2. Add a simple shared hook that blocks AWS-style keys:
   ```bash
   mkdir -p .githooks
   cat > .githooks/pre-commit <<'EOF'
   #!/bin/sh
   if git diff --cached -U0 | grep -qE 'AKIA[0-9A-Z]{16}'; then
     echo "ERROR: possible AWS access key in staged changes. Commit blocked."
     exit 1
   fi
   EOF
   chmod +x .githooks/pre-commit
   git config core.hooksPath .githooks
   git add .githooks && git commit -m "chore: add pre-commit secret check"
   ```
3. Test the hook:
   ```bash
   echo "key=AKIAABCDEFGHIJKLMNOP" > creds.txt
   git add creds.txt
   git commit -m "add creds"      # blocked
   git restore --staged creds.txt && rm creds.txt
   ```
4. Use the pre-commit framework:
   ```bash
   cat > .pre-commit-config.yaml <<'EOF'
   repos:
     - repo: https://github.com/pre-commit/pre-commit-hooks
       rev: v4.6.0
       hooks:
         - id: check-yaml
         - id: end-of-file-fixer
         - id: check-merge-conflict
         - id: detect-private-key
   EOF
   git config --unset core.hooksPath   # pre-commit installs into .git/hooks
   pre-commit install
   pre-commit run --all-files
   git add . && git commit -m "chore: add pre-commit config"
   ```

**Expected result:** Tags exist, the custom hook blocks the fake key, and pre-commit runs its checks on every commit.

**Break it and fix it:** Remove a secret that was already committed.

```bash
echo "DB_PASSWORD=SuperSecret123" > .env
git add .env && git commit -m "Add env file"
echo "more" >> app.txt && git commit -am "feat: more work"
git log --oneline -- .env        # the secret is in history

# 1. In real life: ROTATE the password first.
# 2. Rewrite history to remove the file from every commit:
git filter-repo --force --path .env --invert-paths
git log --oneline -- .env        # nothing
echo ".env" >> .gitignore && git add .gitignore && git commit -m "chore: ignore .env"
# 3. If the repo had a remote: re-add origin, force push all branches and tags,
#    and ask all teammates to re-clone.
```

---

## Lab 12: Bisect to find a bad commit

**Goal:** Use `git bisect` (manual and automatic) to find the commit that introduced a bug.

**Setup:** Create 20 commits where commit 13 introduces a bug.

```bash
cd ~/git-labs && mkdir lab12 && cd lab12 && git init
echo 'echo OK' > check.sh && chmod +x check.sh
git add . && git commit -m "Commit 1"
git tag good-version
for i in $(seq 2 20); do
  if [ "$i" -eq 13 ]; then echo 'echo BROKEN; exit 1' > check.sh; fi
  echo "change $i" >> history.txt
  git add . && git commit -q -m "Commit $i"
done
./check.sh; echo "exit code: $?"   # BROKEN, exit code: 1
```

**Steps:**

1. Manual bisect:
   ```bash
   git bisect start
   git bisect bad HEAD
   git bisect good good-version
   ./check.sh                   # test the current commit
   git bisect good              # if it printed OK
   # or: git bisect bad         # if it printed BROKEN
   # repeat until Git prints "... is the first bad commit"
   git bisect reset
   ```
2. Automatic bisect:
   ```bash
   git bisect start HEAD good-version
   git bisect run ./check.sh
   git bisect log
   git bisect reset
   ```

**Expected result:** Git reports "Commit 13" as the first bad commit, in about 5 steps.

**Break it and fix it:**

- Mark a commit you cannot test: run `git bisect skip` and Git picks a nearby commit.
- Forgot to reset? `git status` shows "You are currently bisecting". Run `git bisect reset` to go back to your branch.

---

## Practice tasks

Try each task yourself first. Open the solution only after you try.

**Task 1.** Configure Git so that new repositories use `main`, and `git pull` rebases by default.

<details><summary>Solution</summary>

```bash
git config --global init.defaultBranch main
git config --global pull.rebase true
git config --global --list | grep -E 'defaultbranch|pull.rebase'
```
</details>

**Task 2.** Stage only part of a file that has two unrelated changes, and commit them as two separate commits.

<details><summary>Solution</summary>

```bash
git add -p file.txt      # answer y for the first hunk, n for the second
git commit -m "First change"
git add file.txt
git commit -m "Second change"
```
</details>

**Task 3.** Show the last 5 commits as one line each, with a graph of all branches.

<details><summary>Solution</summary>

```bash
git log --oneline --graph --all --decorate -n 5
```
</details>

**Task 4.** Find all commits that added or removed the text `MAX_CONNECTIONS`.

<details><summary>Solution</summary>

```bash
git log -S "MAX_CONNECTIONS" --oneline
```
</details>

**Task 5.** List only the names of files changed between `main` and your feature branch since they diverged.

<details><summary>Solution</summary>

```bash
git diff --name-only main...feature/x
```
</details>

**Task 6.** You forgot to add a file to your last commit (not pushed). Add it without creating a new commit.

<details><summary>Solution</summary>

```bash
git add forgotten.txt
git commit --amend --no-edit
```
</details>

**Task 7.** Rename the local branch `feat-login` to `feature/login` and push it with upstream.

<details><summary>Solution</summary>

```bash
git branch -m feat-login feature/login
git push -u origin feature/login
git push origin --delete feat-login    # if the old name was pushed
```
</details>

**Task 8.** Make your local `main` exactly match `origin/main`, discarding local commits and changes.

<details><summary>Solution</summary>

```bash
git fetch origin
git switch main
git reset --hard origin/main
git clean -fd      # also remove untracked files (check first with git clean -n)
```
</details>

**Task 9.** Bring back `config.yaml` as it was 3 commits ago, without changing any commits.

<details><summary>Solution</summary>

```bash
git restore --source=HEAD~3 config.yaml
git diff            # review
```
</details>

**Task 10.** Undo a pushed commit `abc1234` on `main` safely.

<details><summary>Solution</summary>

```bash
git revert abc1234
git push origin main
```
</details>

**Task 11.** Stash changes including untracked files with a message, list stashes, and apply the second-newest stash without removing it.

<details><summary>Solution</summary>

```bash
git stash push -u -m "WIP api"
git stash list
git stash apply stash@{1}
```
</details>

**Task 12.** Create an annotated tag `v2.1.0` on the commit `def5678` and push only that tag.

<details><summary>Solution</summary>

```bash
git tag -a v2.1.0 def5678 -m "Release 2.1.0"
git push origin v2.1.0
```
</details>

**Task 13.** Find out which `.gitignore` rule is ignoring `logs/app.log`.

<details><summary>Solution</summary>

```bash
git check-ignore -v logs/app.log
```
</details>

**Task 14.** See who last changed lines 20 to 40 of `deploy.yaml`.

<details><summary>Solution</summary>

```bash
git blame -L 20,40 deploy.yaml
```
</details>

**Task 15.** Add the original project as `upstream` in your fork and update your fork's `main` with it.

<details><summary>Solution</summary>

```bash
git remote add upstream https://github.com/example-org/project.git
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
```
</details>

**Task 16.** Delete all local branches that are already merged into `main` (except `main`).

<details><summary>Solution</summary>

```bash
git switch main
git branch --merged main | grep -vE '^\*|^\s*main$' | xargs -r git branch -d
```
</details>

**Task 17.** Work on a hotfix in a separate folder without stashing your current work.

<details><summary>Solution</summary>

```bash
git worktree add ../app-hotfix -b hotfix/crash main
cd ../app-hotfix
# fix, commit, push
cd -
git worktree remove ../app-hotfix
```
</details>

**Task 18.** In a CI script, print the short SHA, the current branch (or tag), and the files changed in the last commit.

<details><summary>Solution</summary>

```bash
git rev-parse --short HEAD
git describe --tags --exact-match 2>/dev/null || git rev-parse --abbrev-ref HEAD
git diff --name-only HEAD~1 HEAD
```
Note: in a shallow clone with depth 1, `HEAD~1` does not exist. Use `fetch-depth: 2` or more.
</details>

---

## Mini challenges

### Challenge 1: The wrong branch

You made 3 commits on `main` (not pushed) that should be on a new branch `feature/cache`. Move them, and make `main` match `origin/main` again.

<details><summary>Solution</summary>

```bash
git switch -c feature/cache      # new branch keeps the 3 commits
git switch main
git reset --hard origin/main     # remove them from main
git switch feature/cache
git log --oneline -n 4
```
Because nothing was pushed, `reset` on `main` is safe.
</details>

### Challenge 2: Clean up before review

Your feature branch has 6 commits: "wip", "fix typo", "wip 2", "add tests", "fix test", "final". Turn them into 2 commits: one for the feature, one for the tests, with Conventional Commit messages. Then update the remote branch safely.

<details><summary>Solution</summary>

```bash
git fetch origin
git rebase -i origin/main
```
In the editor (order may need changing so related commits are together):
```text
pick   aaa wip
fixup  bbb fix typo
fixup  ccc wip 2
fixup  fff final
reword ddd add tests
fixup  eee fix test
```
Set messages such as `feat(cache): add response cache` and `test(cache): add cache tests`. Then:
```bash
git push --force-with-lease
```
</details>

### Challenge 3: Bad merge on main

A pull request was merged to `main` with a merge commit `m1a2b3c` and it broke production. Other commits were pushed after it. Roll back only that PR without rewriting history. Later, the fixed feature must be merged again.

<details><summary>Solution</summary>

```bash
git switch main && git pull
git revert -m 1 m1a2b3c
git push origin main
```
Later, when the feature is fixed, merging the same branch again will not bring back the old changes, because Git thinks they are already merged. First revert the revert, then merge the fix:
```bash
git revert <sha-of-the-revert-commit>
git merge feature/fixed
```
</details>

### Challenge 4: Lost after a rebase

You ran an interactive rebase, dropped a commit by mistake, and the rebase finished. Get the dropped commit back.

<details><summary>Solution</summary>

```bash
git reflog
# find the entry before "rebase (start)", for example HEAD@{7}
git log --oneline HEAD@{7}       # check it has the dropped commit
git cherry-pick <dropped-sha>    # bring back just that commit
# or reset the whole branch to the old state:
# git reset --hard HEAD@{7}
```
`ORIG_HEAD` also points to the branch tip before the rebase: `git log ORIG_HEAD`.
</details>

### Challenge 5: Leaked token

A teammate pushed a commit with a GitHub token in `scripts/deploy.sh` to a feature branch 2 days ago. Several people have pulled it. Describe and run the full response.

<details><summary>Solution</summary>

1. Revoke the token immediately in the platform settings and create a new one, stored in the CI secret store or a secrets manager.
2. Check audit logs for any use of the old token.
3. Clean history (coordinate with the team first):
   ```bash
   git clone --mirror git@github.com:example-org/app.git
   cd app.git
   echo 'ghp_oldTokenValue==>REMOVED' > ../replacements.txt
   git filter-repo --replace-text ../replacements.txt
   git push --force --mirror
   ```
   Note: the hosting platform may reject updates to read-only refs such as `refs/pull/*`; contact platform support to purge cached data if needed.
4. Ask everyone to delete old clones and re-clone.
5. Prevent: add secret scanning (gitleaks in pre-commit and in CI), enable the platform's push protection, and load secrets from environment variables at runtime.
</details>

---

Next: revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).
