# Git Interview Questions and Answers

Questions go from easy to hard. Scenario questions are near the end. Read each answer out loud and then say it again in your own words.

---

### Q1. What is version control, and why do we need it?

**Answer (say this):** Version control is a system that records every change to a set of files over time. For each change it stores who made it, when, and why, so I can compare versions, see history, and go back to any earlier state. We need it because teams work on the same code at the same time, and we need a safe way to combine that work, review it, and roll back mistakes. In DevOps it is even more important, because not only application code but also infrastructure, pipelines, and Kubernetes manifests are stored as code. Version control gives all of that an audit trail and makes automation possible.

**Key points:**
- Records history: who, what, when, why
- Enables parallel work, review, and rollback
- Foundation for "everything as code" and CI/CD

**Follow-up:** What is the difference between centralized and distributed version control? In centralized systems like SVN there is one server with the history; in distributed systems like Git every clone has the full history, so most work is offline and fast.

---

### Q2. What is the difference between Git and GitHub?

**Answer (say this):** Git is the version control tool itself. It runs on my machine and manages commits, branches, and history, and it works without any server. GitHub is a hosting platform for Git repositories. It stores repositories on a server and adds collaboration features on top: pull requests, code review, issues, permissions, branch protection, and GitHub Actions for CI/CD. GitLab and Bitbucket are similar platforms. GitLab is known for strong built-in CI/CD and self-hosting, and Bitbucket integrates well with Jira. So Git is the engine, and these platforms are services built around it.

**Key points:**
- Git = local tool; GitHub/GitLab/Bitbucket = hosting + collaboration
- Platforms add PRs/MRs, reviews, permissions, CI/CD
- Same Git commands work with all of them

**Follow-up:** What does GitLab call a pull request? A merge request. It is the same idea: a request to merge one branch into another with review and checks.

---

### Q3. Explain the working tree, staging area, and repository.

**Answer (say this):** Git has three main areas. The working tree is the actual files I see and edit. The staging area, also called the index, holds the changes I have selected for the next commit; I put changes there with `git add`. The repository is the `.git` folder, where committed snapshots are stored permanently; I move staged changes there with `git commit`. The staging area is useful because I can commit only part of my work, for example two unrelated fixes as two separate commits. Small, focused commits are easier to review and easier to revert.

**Key points:**
- Working tree -> `git add` -> staging area -> `git commit` -> repository
- `git diff` compares working tree to staging; `git diff --staged` compares staging to last commit
- Staging allows small, focused commits

**Follow-up:** How do you stage only part of a file? With `git add -p`, which shows each change block and asks whether to stage it.

---

### Q4. What is a commit, and what does it contain?

**Answer (say this):** A commit is a snapshot of the whole project at one moment. Internally, a commit object contains a pointer to a tree object, which represents the top-level directory, plus pointers to one or more parent commits, the author and committer with timestamps, and the commit message. The commit is identified by a SHA hash calculated from all of that content. Because the parent is part of the hash, each commit depends on all the history before it. Commits are immutable; when I amend or rebase, Git actually creates a new commit with a new SHA.

**Key points:**
- Tree pointer, parent(s), author, committer, message
- Identified by a hash of its content
- Immutable; amend and rebase create new commits

**Follow-up:** How many parents can a commit have? The first commit has zero, a normal commit has one, and a merge commit has two or more.

---

### Q5. What does `git status` tell you?

**Answer (say this):** `git status` shows the current state of my repository. It tells me which branch I am on, whether my branch is ahead of or behind its upstream, which files are staged for the next commit, which tracked files are modified but not staged, and which files are untracked. It also tells me if I am in the middle of a merge, rebase, cherry-pick, or bisect, and gives hints on how to continue or abort. I run it before every commit to make sure I am not committing something by mistake, like a log file or an `.env` file.

**Key points:**
- Shows branch, ahead/behind, staged, unstaged, untracked
- Shows in-progress operations (merge, rebase)
- `git status -s` for a short view

**Follow-up:** Why can `git status` say "ahead by 2" when the remote has new commits? Because it compares with your local `origin/main`, which is only updated when you fetch.

---

### Q6. What is the difference between `git clone` and `git init`?

**Answer (say this):** `git init` creates a brand new, empty repository in the current folder by creating the `.git` directory. There is no history and no remote. `git clone` copies an existing repository from a URL. It downloads all commits and branches, creates a remote called `origin` that points to the source, sets up remote-tracking branches, and checks out the default branch. So I use `init` when starting a new project and `clone` when I want to work on a project that already exists. In CI, the pipeline usually clones, often with `--depth 1` to make it faster.

**Key points:**
- `init`: new empty repo, no remote
- `clone`: full copy plus `origin` remote and checked-out branch
- Shallow clone (`--depth 1`) is common in CI

**Follow-up:** What is a risk of shallow clones in CI? Commands that need history, like `git describe` or changelog generators, may fail or give wrong results; use a deeper fetch when needed.

---

### Q7. What is `.gitignore`, and what if a file is already tracked?

**Answer (say this):** `.gitignore` is a file that lists patterns of files Git should not track, for example build output, `node_modules`, logs, `.env` files, and Terraform state files. The important detail is that `.gitignore` only affects untracked files. If a file is already tracked, adding it to `.gitignore` does nothing. I have to remove it from the index with `git rm --cached <file>`, which keeps the file on disk but stops tracking it, and then commit. If the file contained a secret, it is still in the history, so I would also need to rotate the secret and clean the history.

**Key points:**
- Patterns for files to ignore
- Only works on untracked files
- `git rm --cached` to stop tracking
- `git check-ignore -v` to debug rules

**Follow-up:** How do you ignore a file only on your machine? Add it to `.git/info/exclude` or to a global ignore file set with `core.excludesFile`.

---

### Q8. What is a branch in Git?

**Answer (say this):** A branch is a separate line of development. Technically, it is just a lightweight, movable pointer to a commit, stored as a small file under `.git/refs/heads` that contains a commit SHA. When I make a new commit on a branch, the pointer moves forward to the new commit. Because nothing is copied, creating and switching branches is almost instant. This is why Git encourages using a branch for every feature or fix. In DevOps, branches drive pull requests, preview environments, and pipeline rules, such as deploying only from `main`.

**Key points:**
- A pointer to a commit, not a copy of files
- Creating branches is cheap and fast
- `git switch -c <name>` creates and switches

**Follow-up:** What is the difference between `git switch` and `git checkout`? `switch` only changes branches and `restore` only restores files; `checkout` does both jobs, which was confusing, so Git 2.23 split them.

---

### Q9. What is HEAD, and what is a detached HEAD?

**Answer (say this):** HEAD is a pointer to where I am right now. Normally it points to a branch name, for example `refs/heads/main`, and that branch points to a commit. When I commit, the branch moves and HEAD follows. A detached HEAD happens when HEAD points directly to a commit instead of a branch, for example when I check out a tag or a specific SHA. I can look around and even commit, but new commits do not belong to any branch, so if I switch away they can be lost. To keep them, I create a branch with `git switch -c <name>`. CI systems often run in detached HEAD because they check out a specific commit.

**Key points:**
- HEAD usually points to a branch
- Detached: HEAD points to a commit
- Save detached work with a new branch; reflog can recover it

**Follow-up:** What do `HEAD~2` and `HEAD^2` mean? `HEAD~2` is the grandparent following first parents; `HEAD^2` is the second parent of a merge commit.

---

### Q10. What is the difference between `git fetch` and `git pull`?

**Answer (say this):** `git fetch` downloads new commits and branches from the remote and updates my remote-tracking branches, like `origin/main`, but it does not change my local branches or my files. It is always safe. `git pull` is `git fetch` followed by integrating the changes into my current branch, by default with a merge, or with a rebase if I use `--rebase` or set `pull.rebase true`. I often prefer to fetch first, review with `git log main..origin/main`, and then merge or rebase. This avoids surprise merge commits and conflicts.

**Key points:**
- fetch = download only, safe
- pull = fetch + merge (or rebase)
- `git pull --rebase` keeps history linear

**Follow-up:** What does `git fetch --prune` do? It removes remote-tracking branches whose branches were deleted on the remote.

---

### Q11. What is `origin`, and what is an upstream branch?

**Answer (say this):** `origin` is just the default name Git gives to the remote I cloned from; it is a short name for the remote URL. An upstream branch is the remote branch that my local branch tracks, for example local `main` tracks `origin/main`. When an upstream is set, I can run plain `git push` and `git pull` without arguments, and `git status` tells me if I am ahead or behind. I set it with `git push -u origin <branch>` the first time I push. In fork workflows, people also add a second remote, often named `upstream`, pointing to the original project.

**Key points:**
- `origin` = default remote name
- Upstream = tracked remote branch
- `git push -u` sets it; `git branch -vv` shows it

**Follow-up:** How do you change the URL of origin? Use `git remote set-url origin <new-url>`.

---

### Q12. What are tags, and what is the difference between lightweight and annotated tags?

**Answer (say this):** A tag is a permanent name for a specific commit, usually used to mark a release like `v1.4.0`. A lightweight tag is only a ref pointing to a commit, like a branch that does not move. An annotated tag is a full Git object with the tagger name, date, a message, and optionally a signature. For releases I use annotated tags because they carry metadata and can be signed. Tags are not pushed automatically, so I push them with `git push origin v1.4.0`. In CI/CD, pushing a tag often triggers the production release pipeline, and the tag becomes the artifact or image version.

**Key points:**
- Tag = fixed pointer, usually a version
- Annotated tags store metadata; preferred for releases
- Push tags explicitly
- Tags often trigger release pipelines

**Follow-up:** Should you move a tag after it is published? No; others and pipelines may have used it. Create a new version tag instead.

---

### Q13. What is the difference between a fast-forward merge and a 3-way merge?

**Answer (say this):** A fast-forward merge happens when the target branch has no new commits since the feature branch was created. The target is a direct ancestor, so Git simply moves the branch pointer forward to the tip of the feature branch. No new commit is created and the history stays linear. A 3-way merge happens when both branches have new commits. Git compares three snapshots: the common ancestor, called the merge base, and the tips of both branches. It combines the changes and creates a merge commit with two parents. I can force a merge commit with `--no-ff`, or refuse anything except fast-forward with `--ff-only`.

**Key points:**
- Fast-forward: pointer moves, no new commit
- 3-way: merge base + two tips, creates merge commit
- `--no-ff` and `--ff-only` control the behavior

**Follow-up:** Why would a team use `--no-ff`? To keep a merge commit that groups the feature, so the whole feature can be identified and reverted as one unit.

---

### Q14. What is a merge conflict, and how do you resolve it?

**Answer (say this):** A merge conflict happens when two branches change the same lines in the same file, or one branch edits a file the other deletes, and Git cannot decide which version is correct. Git stops and marks the file with conflict markers: the current branch's version between `<<<<<<<` and `=======`, and the other branch's version between `=======` and `>>>>>>>`. I open the file, decide the correct final content, which may combine both sides, remove the markers, then run `git add` and `git commit` or `git merge --continue`. If I want to stop, I run `git merge --abort`. After resolving, I run the tests, because a clean merge can still be logically wrong.

**Key points:**
- Same lines changed on both sides
- Edit, remove markers, `git add`, commit
- `--abort` to cancel; test after resolving

**Follow-up:** How do you reduce conflicts in a team? Merge small changes often, keep branches short-lived, and rebase or sync with `main` regularly.

---

### Q15. What does `git stash` do, and when do you use it?

**Answer (say this):** `git stash` takes my uncommitted changes, saves them on a stack, and gives me a clean working tree. I use it when I need to switch context quickly, for example to fix an urgent bug on `main` or to pull changes, but my current work is not ready to commit. Later I run `git stash pop` to apply and remove the stash, or `git stash apply` to apply and keep it. By default stash only saves tracked files, so I add `-u` to include untracked files. I also add a message with `-m` so I remember what each stash is.

**Key points:**
- Saves uncommitted work temporarily
- `pop` applies and removes; `apply` keeps it
- `-u` includes untracked files

**Follow-up:** What happens if `stash pop` has a conflict? The stash is applied with conflict markers but not removed; resolve the files, then run `git stash drop`.

---

### Q16. What is `git cherry-pick`, and when would you use it?

**Answer (say this):** Cherry-pick takes the changes from one specific commit and applies them as a new commit on my current branch. The new commit has the same changes but a different SHA, because its parent is different. The most common use is hotfixes: a bug fix is merged to `main`, and I need the same fix on a release branch without bringing all the other unreleased features. I switch to the release branch and run `git cherry-pick -x <sha>`. The `-x` option adds a line to the message saying which commit it came from, which helps tracking. I avoid using cherry-pick as a normal way to move features, because duplicate commits can cause confusion and conflicts.

**Key points:**
- Copies one commit to another branch
- New SHA
- Typical for backporting hotfixes; use `-x`

**Follow-up:** Can you cherry-pick a range? Yes, for example `git cherry-pick A^..B` picks commits from A to B inclusive.

---

### Q17. How do you undo changes in a file that you have not committed yet?

**Answer (say this):** It depends on whether the change is staged. If I edited a file and did not stage it, `git restore <file>` throws away the edits and brings back the version from the staging area. If I already staged it, `git restore --staged <file>` removes it from the staging area but keeps my edits in the working tree; then I can run `git restore <file>` if I also want to discard them. If I want a file as it was in an older commit, I use `git restore --source=<commit> <file>`. These commands only affect files, not commits or branches. Before Git 2.23 people used `git checkout -- <file>` and `git reset HEAD <file>` for the same jobs.

**Key points:**
- `git restore <file>`: discard working changes
- `git restore --staged <file>`: unstage
- `--source` to get an older version

**Follow-up:** Can you recover changes discarded with `git restore`? Usually not, because they were never committed; that is why committing or stashing early is a good habit.

---

### Q18. What is the difference between `git revert` and `git reset`?

**Answer (say this):** `git revert` creates a new commit that applies the opposite of an earlier commit. History is not changed; I just add an undo commit on top, so it is safe for shared branches like `main` and it leaves an audit trail. `git reset` moves the current branch pointer back to an earlier commit, which removes the later commits from the branch. That rewrites history, so it should be used only on local commits that nobody else has. If I reset a pushed branch, I would need a force push, and teammates' clones would break. So my rule is: revert for shared history, reset for local history.

**Key points:**
- revert = new undo commit, safe for shared branches
- reset = move branch pointer, rewrites history
- Protected branches usually block force push, so revert is the only option there

**Follow-up:** How do you revert a merge commit? Use `git revert -m 1 <merge-sha>`, where `-m 1` keeps the first parent (the main line) as the base.

---

### Q19. Explain `git reset --soft`, `--mixed`, and `--hard`.

**Answer (say this):** All three move the current branch pointer to the target commit. The difference is what happens to the staging area and working tree. With `--soft`, only the pointer moves; the changes from the removed commits stay staged, which is useful to squash the last few commits into one. With `--mixed`, which is the default, the pointer moves and the staging area is reset, so the changes stay in my files but are unstaged. With `--hard`, the pointer moves and both the staging area and working tree are reset, so all changes are thrown away. `--hard` is the dangerous one, because uncommitted work is lost and cannot be recovered with reflog.

**Key points:**
- soft: keep staged
- mixed (default): keep in files, unstaged
- hard: discard everything
- Committed work can be recovered with reflog; uncommitted cannot

**Follow-up:** How would you squash your last 3 local commits quickly? `git reset --soft HEAD~3` and then one `git commit`.

---

### Q20. What is a pull request, and what happens during code review?

**Answer (say this):** A pull request is a request to merge changes from one branch into another, usually a feature branch into `main`. It creates a page where teammates can see the diff, comment on lines, request changes, and approve. At the same time, CI runs automatically, such as build, tests, linting, and security scans, and reports status checks on the PR. Branch protection rules can require a number of approvals, passing checks, and an up-to-date branch before merging. A `CODEOWNERS` file can automatically request review from the right team. When everything passes, the PR is merged with a merge commit, a squash, or a rebase, depending on repository settings.

**Key points:**
- Diff + discussion + approvals
- Automated CI checks gate the merge
- Branch protection and CODEOWNERS enforce rules
- Merge, squash, or rebase options

**Follow-up:** What makes a good PR? It is small, focused on one change, has a clear description and linked ticket, and includes tests.

---

### Q21. What is `git log` used for, and which options do you use most?

**Answer (say this):** `git log` shows commit history, newest first. I use `--oneline --graph --all --decorate` to see branches and merges visually. I use `-p` to see the patch of each commit and `--stat` to see which files changed. To investigate a problem, I filter: `--author`, `--since`, `--grep` to search commit messages, and `-S "text"` to find commits that added or removed a specific string. I also run `git log -- path/to/file` to see the history of one file. During an incident, `git log --since="1 day ago" -- k8s/` quickly shows what changed in deployment manifests.

**Key points:**
- `--oneline --graph --all` for overview
- `-p`, `--stat` for details
- `--grep`, `-S`, `--author`, `--since`, `-- <path>` for filtering

**Follow-up:** What is the difference between `--grep` and `-S`? `--grep` searches commit messages; `-S` searches the code changes themselves.

---

### Q22. What are good commit message practices? What are Conventional Commits?

**Answer (say this):** A good commit message has a short subject line, about 50 characters, written in the imperative mood like "Add retry to upload", then a blank line, then a body that explains why the change was made, not only what. Each commit should be one logical change. Conventional Commits is a standard format: type, optional scope, and description, for example `feat(api): add rate limiting` or `fix(helm): correct service port`. Types include feat, fix, docs, refactor, test, ci, and chore, and a `!` or a `BREAKING CHANGE` footer marks a breaking change. Tools use this format to calculate the next semantic version and generate changelogs automatically.

**Key points:**
- Short imperative subject, body explains why
- One logical change per commit
- Conventional Commits enables automated versioning and changelogs
- Can be enforced with commitlint or a commit-msg hook

**Follow-up:** How does Conventional Commits map to semantic versioning? `fix` bumps the patch version, `feat` bumps minor, and a breaking change bumps major.

---

### Q23. What are Git hooks? How do you use pre-commit?

**Answer (say this):** Git hooks are scripts that Git runs automatically at certain events. Client-side hooks include `pre-commit`, `commit-msg`, and `pre-push`, and they live in `.git/hooks`, which is not shared by default. To share hooks with the team, I either commit a hooks folder and set `core.hooksPath`, or use the pre-commit framework. With pre-commit, I add a `.pre-commit-config.yaml` listing checks like YAML validation, formatting, Terraform fmt, and secret scanning with gitleaks, then each developer runs `pre-commit install`. Because hooks can be skipped with `--no-verify`, I always run the same checks in CI as the real enforcement.

**Key points:**
- Scripts triggered by Git events
- Share via `core.hooksPath` or the pre-commit framework
- Local hooks = fast feedback; CI = enforcement
- Server-side hooks: `pre-receive`, `post-receive`

**Follow-up:** What is a server-side hook used for? To reject pushes that break rules on the server, for example blocking commits without a ticket ID; hosted platforms offer similar controls through push rules and branch protection.

---

### Q24. What is rebase, and what is the golden rule of rebasing?

**Answer (say this):** Rebase takes the commits from my branch that are not in the target branch and replays them one by one on top of the target. For example, `git rebase main` on my feature branch makes it look like I started my work from the latest `main`. The result is a clean, linear history. Because each replayed commit gets a new parent, it also gets a new SHA, so rebase rewrites history. The golden rule is: never rebase commits that other people have already pulled, such as `main` or a shared branch. It is fine on my own feature branch; if I already pushed it, I update it with `git push --force-with-lease`.

**Key points:**
- Replays commits on a new base; new SHAs
- Linear history
- Never rebase shared/public branches
- Use `--force-with-lease` after rebasing your own pushed branch

**Follow-up:** Why `--force-with-lease` instead of `--force`? It refuses to overwrite the remote branch if someone pushed commits you have not fetched, so you do not delete their work.

---

### Q25. What is interactive rebase, and what can you do with it?

**Answer (say this):** Interactive rebase, `git rebase -i`, lets me edit a series of commits before sharing them. Git opens an editor with a list of commits, oldest first, and I choose an action for each one: `pick` to keep, `reword` to change the message, `edit` to stop and change the content, `squash` to combine with the previous commit and merge messages, `fixup` to combine and discard the message, and `drop` to remove it. I can also reorder lines to reorder commits. I use it to turn messy work-in-progress commits into a few clean, meaningful commits before opening a pull request. Like any rebase, I only use it on my own unshared commits.

**Key points:**
- pick, reword, edit, squash, fixup, drop, reorder
- Cleans up history before review
- `--autosquash` with `git commit --fixup`

**Follow-up:** How do you cancel an interactive rebase in the middle? Run `git rebase --abort` to return to the state before it started.

---

### Q26. Merge vs rebase: which one do you use and why?

**Answer (say this):** Both integrate changes from one branch into another, but they produce different history. Merge keeps the real history, including when branches split and joined, and adds a merge commit. It never rewrites existing commits, so it is safe on shared branches. Rebase rewrites my commits on top of the target to create a linear history, which is easier to read and to bisect, but it changes SHAs. In practice I rebase my own feature branch onto the latest `main` to stay up to date and clean up commits, and then merge into `main` through a pull request, often with squash merge. The exact choice is a team agreement, usually enforced in repository settings.

**Key points:**
- Merge: true history, safe, extra merge commits
- Rebase: linear, cleaner, rewrites history
- Common pattern: rebase locally, merge via PR

**Follow-up:** What is a squash merge? All commits from the branch are combined into one new commit on the target; history is clean, but individual commits from the branch are not kept on `main`.

---

### Q27. Explain the Git object model: blob, tree, commit, and tag.

**Answer (say this):** Git is a content-addressable store, and everything is saved as objects in `.git/objects`. A blob stores the content of a file, only the bytes, without its name. A tree stores a directory listing: file names, permissions, and pointers to blobs and other trees. A commit points to one top-level tree, which is the full snapshot, plus parent commits, author, committer, and message. An annotated tag points to an object, usually a commit, with a tagger and message. Every object is named by a hash of its content, so identical files are stored only once. This is why Git stores snapshots efficiently and why branching is cheap.

**Key points:**
- Blob = content, tree = directory, commit = snapshot + metadata, tag = named pointer with metadata
- Content-addressable, deduplicated
- `git cat-file -p` to inspect

**Follow-up:** Does Git store diffs or snapshots? Logically snapshots; physically, pack files may use delta compression to save space, but that is an internal storage detail.

---

### Q28. What is a SHA in Git, and why is it important?

**Answer (say this):** A SHA is the hash that identifies every Git object. By default Git uses SHA-1, which gives a 40-character hex string, and newer versions also support SHA-256 repositories. The hash is calculated from the object content, and for commits that includes the tree, parents, author, and message. This means if anything in history changes, all later commit hashes change too, so history cannot be silently modified. That gives integrity. In DevOps the commit SHA is the most precise version identifier: pipelines tag Docker images with it, and GitOps tools deploy an exact SHA, so I can always trace what is running back to the exact source.

**Key points:**
- Content hash, SHA-1 default, SHA-256 supported
- Changing history changes all later SHAs
- Used for traceability of builds and deployments

**Follow-up:** Why is SHA-1 still used even though it has known weaknesses? Git added collision detection to its SHA-1 implementation, and the migration to SHA-256 is ongoing but not yet the default on major platforms.

---

### Q29. What are refs in Git?

**Answer (say this):** Refs are human-readable names that point to commit SHAs. Local branches are stored under `refs/heads`, tags under `refs/tags`, and remote-tracking branches under `refs/remotes`, for example `refs/remotes/origin/main`. Each ref is basically a file containing a SHA, or an entry in `packed-refs`. HEAD is a special ref that usually points to another ref, the current branch. Platforms also create their own refs, like `refs/pull/<n>/head` on GitHub for pull requests. Knowing refs helps in CI, because pipeline triggers and checkout steps often work with full ref names like `refs/tags/v1.2.0`.

**Key points:**
- Names that point to commits
- heads, tags, remotes namespaces
- HEAD is a symbolic ref
- `git show-ref` lists them

**Follow-up:** What is a symbolic ref? A ref that points to another ref instead of a SHA; HEAD is the main example.

---

### Q30. Compare trunk-based development, GitHub flow, and GitFlow.

**Answer (say this):** In trunk-based development, everyone integrates into `main` very often, at least daily. Branches are tiny and short-lived, and unfinished features are hidden behind feature flags. It needs strong automated tests but gives the fastest delivery and fewest conflicts. GitHub flow is similar and simple: `main` is always deployable, I create a feature branch, open a PR, get review and green CI, merge, and deploy. GitFlow is heavier: it has long-lived `main` and `develop` branches, plus feature, release, and hotfix branches. It fits software with planned, versioned releases, but long-lived branches create more merge work and slow down continuous delivery. For most cloud services I would choose trunk-based or GitHub flow.

**Key points:**
- Trunk-based: short branches, feature flags, fastest
- GitHub flow: main + PRs, deploy after merge
- GitFlow: develop/release/hotfix, planned releases, heavier

**Follow-up:** Where do release branches fit? Teams that must support several versions cut `release/x.y` from `main` and cherry-pick fixes into it, while `main` keeps moving.

---

### Q31. What is the reflog, and how is it different from `git log`?

**Answer (say this):** The reflog is a local record of every position HEAD and each branch has pointed to: commits, checkouts, resets, rebases, merges, and amends. `git log` shows the commit history reachable from the current commit, so commits removed by a reset or rebase disappear from it. The reflog still shows them, with entries like `HEAD@{3}`, so I can find the SHA and recover with `git reset --hard` or `git branch <name> <sha>`. The reflog is local only, it is not pushed or cloned, and entries expire, by default after 90 days, or 30 days for unreachable commits. It cannot recover changes that were never committed.

**Key points:**
- History of where HEAD/branches pointed
- Recovers commits lost by reset, rebase, deleted branches
- Local only, expires
- Uncommitted work is not in reflog

**Follow-up:** Can you recover a commit after the reflog expired? Possibly with `git fsck --lost-found` if `git gc` has not pruned it yet, but there is no guarantee.

---

### Q32. What is `git bisect`, and how do you use it?

**Answer (say this):** `git bisect` finds the commit that introduced a bug using binary search. I start with `git bisect start`, mark the current broken commit with `git bisect bad`, and mark a known working commit or tag with `git bisect good v1.3.0`. Git checks out a commit in the middle, I test it and mark it good or bad, and Git halves the range each time. With 1,000 commits it takes about 10 steps. Even better, `git bisect run ./test.sh` automates it: exit code 0 means good, most non-zero codes mean bad, and 125 means skip. At the end Git prints the first bad commit, and I run `git bisect reset` to go back.

**Key points:**
- Binary search through history
- good/bad marking or `bisect run` with a script
- Works best with small commits that each build

**Follow-up:** What if a commit in the range does not build? Run `git bisect skip`, or have the script exit with 125, so Git tries a nearby commit.

---

### Q33. Monorepo vs polyrepo: what are the trade-offs?

**Answer (say this):** A monorepo keeps many services and libraries in one repository; a polyrepo setup gives each service its own repository. A monorepo makes code sharing and atomic changes easy: one pull request can update a library and all its users together, and tooling and standards are consistent. But CI must be smarter, using path filters or build tools like Bazel or Nx to build only what changed, and the repo can get large, so features like sparse checkout and partial clone help. Polyrepos give clear ownership, simple pipelines, and independent versioning, but cross-repo changes need several coordinated PRs and shared code must be published as packages. I choose based on team size, coupling between services, and tooling maturity.

**Key points:**
- Monorepo: atomic changes, shared tooling, needs smart CI
- Polyrepo: clear ownership, simple CI, harder cross-repo changes
- Git helpers: sparse-checkout, partial clone, CODEOWNERS

**Follow-up:** How do you run CI only for changed services in a monorepo? Use path filters in the pipeline trigger, or compute changed folders with `git diff --name-only origin/main...HEAD` and build only those.

---

### Q34. How is Git used in CI/CD pipelines?

**Answer (say this):** Git is the trigger and the source of truth for CI/CD. A push to a branch, a pull request, or a new tag triggers a pipeline through a webhook or the platform's built-in CI. The pipeline checks out the exact commit, often with a shallow clone for speed, and uses Git data for versioning: the short SHA becomes the Docker image tag, and a tag like `v2.3.0` becomes the release version. Pipelines report status checks back to the pull request, and branch protection blocks merging until they pass. Different branches map to different environments, for example `main` deploys to staging and tags deploy to production. Rollback is often just a revert commit that triggers the pipeline again.

**Key points:**
- Push/PR/tag events trigger pipelines
- SHA and tags used for artifact versions
- Status checks + branch protection = quality gate
- Revert = rollback

**Follow-up:** Why might a CI job need `fetch-depth: 0`? Steps like `git describe`, changelog generation, or comparing with the base branch need full history and tags.

---

### Q35. What is GitOps, and how does Git fit into it?

**Answer (say this):** GitOps is a way of managing infrastructure and deployments where a Git repository holds the desired state of the system, for example Kubernetes manifests or Helm values. A controller running in the cluster, such as Argo CD or Flux, continuously compares the live state with what is in Git and syncs any difference. So to deploy, I open a pull request that changes the image tag in the manifest; after review and merge, the controller applies it. To roll back, I revert the commit. Git gives GitOps its audit trail, review process, and access control, and nobody needs direct `kubectl` access to production for normal changes.

**Key points:**
- Git = single source of truth for desired state
- Pull-based controller (Argo CD, Flux) syncs cluster
- Deploy = merge PR; rollback = revert
- Audit trail and least privilege

**Follow-up:** What is drift? Drift is when the live system differs from Git, for example after a manual `kubectl edit`; the GitOps controller detects it and can revert it automatically.

---

### Q36. How do you handle large files and keep a repository fast?

**Answer (say this):** Git keeps every version of every file forever, so large binary files like videos, datasets, or build artifacts make the repository big and slow to clone. First, I keep build outputs out of Git with `.gitignore` and store artifacts in an artifact repository like Nexus, Artifactory, or a container registry. For binaries that must be versioned with code, I use Git LFS, which stores the files on a separate server and keeps only small pointer files in Git. For very large repositories, I use shallow clones in CI, partial clone with `--filter=blob:none`, and sparse checkout. If a big file was already committed, I remove it from history with `git filter-repo`.

**Key points:**
- Do not commit build artifacts
- Git LFS for large binaries
- Shallow/partial clone and sparse checkout for speed
- `git filter-repo` to clean history

**Follow-up:** Why does deleting a large file in a new commit not shrink the repo? Because the file is still stored in older commits; only rewriting history removes it.

---

### Q37. Scenario: You pushed a bad commit to `main` and it broke production. What do you do?

**Answer (say this):** My first goal is to restore service, so I roll back quickly and safely. Because `main` is shared and usually protected, I do not use reset or force push. I run `git revert <bad-sha>`, which creates a new commit that undoes the change, and I push it through the normal pipeline, usually with a fast-track PR. If the bad change came in as a merge commit, I use `git revert -m 1 <merge-sha>`. In a GitOps setup the revert automatically rolls the cluster back. If the pipeline is slow, I may also redeploy the previous known-good artifact. After the incident, I find the root cause, fix it properly, and add a test or check to prevent it.

**Key points:**
- Revert, do not reset shared history
- `-m 1` for merge commits
- Redeploy previous artifact if faster
- Follow up with root cause and a test

**Follow-up:** How do you bring the feature back later after reverting a merge? Revert the revert commit and then add the fix; simply merging the same branch again will not re-add the old changes.

---

### Q38. Scenario: You accidentally committed and pushed a secret (API key, password). What do you do?

**Answer (say this):** I treat the secret as compromised the moment it was pushed, even if the repository is private. The first step is to revoke and rotate the secret, creating a new key and disabling the old one, and to check the provider's logs for misuse. Deleting the file in a new commit is not enough, because it stays in history. Then, in coordination with the team, I remove it from all history with `git filter-repo` or BFG, force push all branches and tags, and ask everyone to re-clone. Platforms may still have cached copies or pull request refs, so I may need to contact support. Finally, I add prevention: `.gitignore`, gitleaks in pre-commit and CI, push protection, and a secrets manager.

**Key points:**
- Rotate first, then clean history
- `git filter-repo` / BFG, force push, re-clone
- Prevent with scanning, push protection, secrets manager

**Follow-up:** What if the secret was committed but not pushed yet? Then it is only local: remove it with `git commit --amend` or `git reset`, add it to `.gitignore`, and commit again; rotation is still wise if there is any doubt.

---

### Q39. Scenario: You made several commits on the wrong branch. How do you fix it?

**Answer (say this):** It depends on where the commits should go and whether I pushed. Say I made three commits on `main` locally but they belong on a new feature branch. I run `git switch -c feature/x`, which creates the branch at the current commit, so it already has the three commits. Then I switch back to `main` and run `git reset --hard origin/main` to remove them from `main`, which is safe because they were never pushed. If the commits should go to an existing branch, I switch to that branch and cherry-pick them, then reset the wrong branch. If I had already pushed to a shared branch, I would revert instead of reset.

**Key points:**
- New branch: `git switch -c` then reset original
- Existing branch: cherry-pick, then reset original
- If pushed to shared branch: revert

**Follow-up:** What if you have uncommitted changes on the wrong branch? Just `git switch` to the right branch if there is no conflict, or `git stash`, switch, and `git stash pop`.

---

### Q40. Scenario: You ran `git reset --hard` and lost commits. How do you recover them?

**Answer (say this):** As long as the work was committed, I can almost always recover it with the reflog. I run `git reflog`, which shows every position HEAD has been at, including the state before the reset. I find the entry just before the reset, for example `HEAD@{1}`, or the commit message I recognize, and I run `git reset --hard HEAD@{1}`, or I create a branch from that SHA with `git branch recovered <sha>` to inspect it safely first. The same method works after a bad rebase or a deleted branch. The important limit is that uncommitted changes are not in the reflog, so changes in the working tree that were never committed are gone.

**Key points:**
- `git reflog` to find the old SHA
- `git reset --hard HEAD@{n}` or `git branch <name> <sha>`
- Works for reset, rebase, deleted branches
- Uncommitted work cannot be recovered this way

**Follow-up:** What is `ORIG_HEAD`? A ref Git sets before risky operations like reset, rebase, and merge, so `git reset --hard ORIG_HEAD` often undoes the last one.

---

### Q41. Scenario: Your pull request has merge conflicts with `main`. How do you resolve them?

**Answer (say this):** I resolve them locally, because that is where I can run the tests. First I fetch the latest changes with `git fetch origin`. Then, on my feature branch, I either rebase with `git rebase origin/main` or merge with `git merge origin/main`, depending on the team's preference. Git stops at the conflicting files. I open each one, understand both changes, often by looking at the other PR or commit that changed it, and write the correct combined content, removing all conflict markers. Then I `git add` the files and run `git rebase --continue` or commit the merge. I run the tests locally, then push; after a rebase I use `git push --force-with-lease`. CI then runs again on the updated PR.

**Key points:**
- Fetch, then rebase or merge `origin/main` locally
- Understand both sides; do not just pick one blindly
- Test, then push (`--force-with-lease` after rebase)

**Follow-up:** When is it acceptable to resolve conflicts in the web UI? For small, simple text conflicts; for code that needs testing, resolving locally is safer.

---

### Q42. Scenario: A bug appeared somewhere in the last 200 commits, and nobody knows which change caused it. How do you find it?

**Answer (say this):** I use `git bisect`. First I write a small script that reproduces the bug and exits with 0 when the behavior is good and 1 when it is bad. Then I run `git bisect start`, mark the current commit as bad, and mark a release tag where it worked as good. Then `git bisect run ./repro.sh` checks out commits automatically and finds the first bad commit in about 8 steps, since log2 of 200 is about 8. If some commits do not build, the script exits with 125 to skip them. Once I have the commit, I read the diff, find the cause, and add the reproduction as a regression test so it does not happen again.

**Key points:**
- Write a reproduction script
- `bisect start`, `bad`, `good`, `run`
- About log2(N) steps; 125 = skip
- Turn the script into a regression test

**Follow-up:** What makes bisect less effective? Huge commits that change many things, and commits that do not build; small, buildable commits make bisect precise.

---

### Q43. Scenario: You need to ship an urgent fix to production, but `main` contains unreleased features that are not ready. What do you do?

**Answer (say this):** This is a hotfix situation. I make the fix on `main` first, through a normal fast PR, so the fix is not lost in future releases. Then I create or use a release branch based on the production tag, for example `git switch -c release/1.4 v1.4.0` if it does not exist yet. I cherry-pick the fix with `git cherry-pick -x <fix-sha>`, run the pipeline, tag it as `v1.4.1`, and deploy that tag. This ships only the fix without the unfinished features. In the long term, trunk-based development with feature flags reduces this problem, because unfinished features can be merged but stay switched off.

**Key points:**
- Fix on `main` first, then backport
- Release branch from production tag + cherry-pick
- Tag a patch version and deploy it
- Feature flags reduce the need

**Follow-up:** In GitFlow, where does the hotfix go? A `hotfix/*` branch is created from `main`, and when finished it is merged into both `main` and `develop`.

---

### Q44. Scenario: Your `git push` is rejected with "Updates were rejected because the remote contains work that you do not have locally". What do you do?

**Answer (say this):** This means someone else pushed new commits to the same branch after my last fetch, so my push would not be a fast-forward. I should not use `--force` on a shared branch, because that would delete their commits. Instead I run `git fetch`, check what is new with `git log HEAD..origin/<branch>`, and then integrate with `git pull --rebase` to put my commits on top of theirs, or `git pull` to merge. If there are conflicts, I resolve them and continue. Then I run the tests and push again. If this is my own feature branch and I rebased it on purpose, then `git push --force-with-lease` is the right tool.

**Key points:**
- Remote has commits you do not have
- Fetch, integrate (rebase or merge), push
- Never plain `--force` on shared branches

**Follow-up:** Can branch protection prevent this mistake? Yes, protected branches can block force pushes and direct pushes completely, so changes must go through PRs.

---

### Q45. Scenario: A large binary or a huge log file was committed months ago and now clones are very slow. How do you fix it?

**Answer (say this):** Removing the file in a new commit does not help, because it is still in history. I first find the large objects, for example with `git rev-list --objects --all` combined with `git cat-file --batch-check`, or with `git filter-repo --analyze`. Then, after agreeing with the team on a time window, I run `git filter-repo --path <file> --invert-paths` or `--strip-blobs-bigger-than 50M` on a fresh mirror clone. I force push all branches and tags and ask everyone to re-clone, because old clones still contain the objects. If the file is needed, I move it to Git LFS or an artifact store, and I add a `.gitignore` rule and a pre-commit check for large files to prevent it again.

**Key points:**
- Find large objects, rewrite history with `filter-repo`
- Force push, everyone re-clones
- Use Git LFS or artifact storage
- Prevent with `.gitignore` and size checks

**Follow-up:** Why do this on a mirror clone? A mirror clone contains all refs, so the rewrite covers every branch and tag, and it protects your normal working copy.

---

### Q46. Scenario: Two teams keep breaking each other's changes in a shared configuration repository. How would you improve the Git workflow?

**Answer (say this):** I would add structure and automation around the repository. First, protect `main`: require pull requests, at least one approval, passing status checks, and block force pushes. Second, add a `CODEOWNERS` file so changes to each team's folders automatically need review from that team. Third, add CI validation: schema checks for YAML or JSON, linting, a dry-run or `terraform plan` or `kubectl diff`, and secret scanning, so broken config cannot be merged. Fourth, encourage small, short-lived branches and frequent rebasing on `main` to reduce conflicts. I would also adopt Conventional Commits so changes are easy to read, and document the workflow in the README.

**Key points:**
- Branch protection + required reviews + checks
- CODEOWNERS for ownership
- Automated validation in CI
- Small, short-lived branches

**Follow-up:** What does "require branches to be up to date before merging" do? It forces the PR to include the latest `main` before merging, so CI has tested the exact combination that will land.

---

## How to practice these answers

- Read one question, close the file, and answer out loud in about one minute.
- For scenario questions, always say the order of actions: first make it safe, then fix, then prevent.
- Practice the related lab in [02-Labs-and-Practice.md](02-Labs-and-Practice.md) for any answer you are not confident about.
- Back to the module index: [README.md](README.md)
