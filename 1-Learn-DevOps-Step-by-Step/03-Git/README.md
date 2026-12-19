# 03 - Git and Version Control for DevOps

Git is the starting point of almost every DevOps workflow. Every pipeline, every infrastructure change, and every deployment begins with a commit. This module teaches Git from zero and also works as a quick revision guide before interviews.

## What you will learn

- What version control is and why teams need it
- The difference between Git and hosting platforms such as GitHub, GitLab, and Bitbucket
- The three areas of Git: working tree, staging area, and repository
- How Git stores data internally: blobs, trees, commits, SHA hashes, HEAD, and refs
- The daily workflow: `init`, `clone`, `add`, `commit`, `status`, `log`, `diff`
- Branching, merging, fast-forward merges, 3-way merges, and merge conflicts
- Rebase, interactive rebase, and when to choose merge or rebase
- Undoing work: `revert`, `reset` (soft, mixed, hard), `restore`, `stash`, `cherry-pick`
- Recovering lost work with `reflog` and finding bugs with `bisect`
- Remotes: `fetch`, `pull`, `push`, and upstream branches
- Tags, releases, and `.gitignore`
- Pull requests, code review, and branch protection
- Branching strategies: trunk-based development, GitFlow, GitHub flow, release branches
- Commit message conventions and Git hooks (pre-commit)
- What to do when a secret is committed by mistake
- Monorepo vs polyrepo
- How Git drives CI/CD and GitOps

## Prerequisites

- Basic command line skills (see `../01-Linux/`)
- A computer with Git installed (version 2.23 or newer, so that `git switch` and `git restore` are available)
- A free GitHub account (for the remote and pull request labs)
- A text editor (any editor is fine)

Check your Git version:

```bash
git --version
```

## Time estimate

| Activity | Time |
|----------|------|
| Read 01-Concepts.md | 3 to 4 hours |
| Complete the labs in 02-Labs-and-Practice.md | 5 to 7 hours |
| Practice tasks and mini challenges | 3 to 4 hours |
| Revise with 03-Cheat-Sheet.md | 30 minutes |
| Practice answers in 04-Interview-QA.md | 2 to 3 hours |
| **Total** | **about 14 to 18 hours** |

## Two ways to use this module

### Beginner path (learning from scratch)

1. Read `01-Concepts.md` from top to bottom. Do not skip the basic sections.
2. After every few concepts, open a terminal and try the example commands.
3. Do all labs in `02-Labs-and-Practice.md` in order. Do the "Break it and fix it" part of every lab; this is where real learning happens.
4. Try the practice tasks and mini challenges before opening the solutions.
5. Read `04-Interview-QA.md` last, after you are comfortable with the commands.

### Revision path (interview in a few days)

1. Read `03-Cheat-Sheet.md` first (about 30 minutes).
2. Go through `04-Interview-QA.md`. Say each answer out loud in your own words.
3. For any question you cannot answer, jump back to the matching section in `01-Concepts.md`.
4. Do Labs 4 (conflicts), 6 (undo), and 7 (reflog) to refresh hands-on memory.

## Files in this module

| File | Purpose |
|------|---------|
| [01-Concepts.md](01-Concepts.md) | Every concept explained one at a time, basic to advanced |
| [02-Labs-and-Practice.md](02-Labs-and-Practice.md) | Hands-on labs, practice tasks, and mini challenges with solutions |
| [03-Cheat-Sheet.md](03-Cheat-Sheet.md) | One-page revision with command tables and comparisons |
| [04-Interview-QA.md](04-Interview-QA.md) | Interview questions with spoken answers, easy to hard, including scenarios |

## How this topic connects to the rest of DevOps

- **CI/CD** (`../06-CI-CD/`): pipelines start on a push, a pull request, or a tag.
- **Docker** (`../05-Docker/`): image tags are often the Git commit SHA.
- **Kubernetes and GitOps** (`../07-Kubernetes/`): tools like Argo CD and Flux treat a Git repository as the source of truth for the cluster.
- **Terraform and Ansible** (`../09-Terraform-Ansible/`): infrastructure as code lives in Git and goes through pull request review.

## Navigation

- Previous: [../02-Networking/](../02-Networking/)
- Next topic: [../04-Scripting-Bash-Python/](../04-Scripting-Bash-Python/)
