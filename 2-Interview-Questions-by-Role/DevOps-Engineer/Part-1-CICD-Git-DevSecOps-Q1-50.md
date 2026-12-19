# DevOps Engineer — Part 1: DevOps Practices, Git, CI/CD & DevSecOps (Q1–Q50)

> **How to use:** Read the "Answer (say this)" part aloud until it feels natural; it is sized for 30–60 seconds.
> Use "Key points" only when the interviewer goes deeper, and practise the follow-up so you are not surprised.

---

### Q1. What is DevOps, in your own words?
**Answer (say this, 30–60 sec):** For me, DevOps is a way of working where development and operations share ownership of the software, from code commit to running in production. It is not one tool or one team. It is culture plus automation plus feedback. We automate build, test, and deployment so changes are small, frequent, and safe, and we measure production so we learn fast.

**Key points / details:**
- Goal: shorten lead time and increase reliability at the same time, not trade one for the other.
- Core practices: version control for everything, CI, CD, infrastructure as code, monitoring, blameless post-mortems.
- "You build it, you run it" — shared on-call and shared metrics.
- DevOps is often confused with a job title; the title exists, but the practice belongs to the whole team.
- Related ideas: SRE (implements DevOps with SLOs and error budgets), Platform Engineering (internal developer platforms, golden paths).

**Follow-up:** How is DevOps different from SRE? — SRE is a concrete implementation of DevOps principles using engineering practices like SLOs, error budgets, and toil reduction; DevOps is the broader culture and philosophy.

---

### Q2. What is the CALMS framework?
**Answer (say this, 30–60 sec):** CALMS is a simple model to check if an organisation is really doing DevOps. C is Culture — shared responsibility and no blame. A is Automation — build, test, deploy, and infrastructure automated. L is Lean — small batches, remove waste, limit work in progress. M is Measurement — we measure flow and reliability, for example DORA metrics. S is Sharing — knowledge, tools, and lessons are shared across teams. I like it because it reminds people that automation is only one letter out of five. In my work, shared libraries were "Automation" and "Sharing" together, because one team's improvement immediately helped all pipelines.

**Key points / details:**
- Coined by Jez Humble (extending John Willis and Damon Edwards' CAMS).
- Culture: blameless RCA, psychological safety, shared on-call.
- Automation: CI/CD, IaC (Terraform, Ansible), automated testing.
- Lean: value-stream mapping, small PRs, fewer handoffs.
- Measurement: DORA, SLOs, MTTR, pipeline duration.
- Sharing: inner source, wikis, runbooks, shared libraries, demos.

**Follow-up:** Which pillar is hardest to change? — Culture, because it needs leadership support and trust; tools can be bought, but blameless behaviour must be practised.

---

### Q3. What are the DORA metrics and how would you measure them?
**Answer (say this, 30–60 sec):** DORA metrics come from the DevOps Research and Assessment program. The four classic ones are deployment frequency, lead time for changes, change failure rate, and time to restore service. The first two measure speed, the last two measure stability. Newer DORA reports also add rework rate and talk about reliability as an extra dimension. I would measure them from data we already have: Git commit timestamps, pipeline deployment events, and incident tickets. The key is to use them for team improvement, not to compare or punish individuals.

**Key points / details:**
- Deployment frequency: count successful production deployments per day/week (from CD tool or deploy events).
- Lead time for changes: commit time to running in production.
- Change failure rate: % of deployments causing incident, rollback, or hotfix.
- Time to restore (now often called "failed deployment recovery time"): incident open to resolved.
- Sources: Jenkins/GitHub Actions deploy events, Jira/ServiceNow incidents, Git metadata; tools like Four Keys, Sleuth, LinearB, GitLab Value Stream Analytics.
- Avoid Goodhart's law — once a metric becomes a target it can be gamed.

**Follow-up:** How do you improve change failure rate? — Smaller changes, better automated tests, progressive delivery like canary, and good post-incident actions so the same failure does not repeat.

---

### Q4. What is the difference between Continuous Integration, Continuous Delivery, and Continuous Deployment?
**Answer (say this, 30–60 sec):** Continuous Integration means developers merge small changes to the main branch often, and every change is automatically built and tested. Continuous Delivery goes further: every change that passes the pipeline is in a releasable state, and deploying to production is one click, but a human decides when. Continuous Deployment removes that manual step — every change that passes all checks goes to production automatically. Most regulated companies, like banking where I work, do continuous delivery with approvals, because of audit and change-management rules.

**Key points / details:**
- CI: merge at least daily, fast build (<10 min ideal), fail fast, fix broken builds immediately.
- Continuous Delivery: artifact always deployable; production deploy is a business decision.
- Continuous Deployment: needs very strong test automation, monitoring, and automatic rollback.
- Feature flags allow continuous deployment while still controlling release to users.
- Deploy ≠ release: deploy puts code in production; release exposes it to users.

**Follow-up:** Can you do continuous deployment in a regulated environment? — Yes, if controls are automated — policy-as-code, automated evidence, segregation of duties via PR approvals — but many organisations still keep a manual approval gate.

---

### Q5. How does Git store data internally?
**Answer (say this, 30–60 sec):** Git is basically a content-addressable key-value store. Every object is stored by the hash of its content. There are four main object types: blob for file content, tree for a directory listing, commit which points to a tree plus parent commits, author and message, and tag for annotated tags. Branches are just small files containing a commit hash, and HEAD points to the current branch. Because everything is hashed, history is tamper-evident, and branching is very cheap — creating a branch is just writing a 40-character hash into a file.

**Key points / details:**
- Objects live in `.git/objects`; packed into packfiles with delta compression (`git gc`).
- Default hash is SHA-1 (hardened); SHA-256 repositories are supported but not yet default on most hosting.
- Refs: `.git/refs/heads/main`, `.git/refs/tags/v1.0`; `HEAD` is a symbolic ref.
- Index (staging area) is `.git/index`, the snapshot for the next commit.
- Useful commands:
```bash
git cat-file -t <hash>     # type
git cat-file -p HEAD       # show commit object
git ls-tree HEAD           # show tree
git reflog                 # history of HEAD movements
```

**Follow-up:** How can you recover a deleted branch? — Use `git reflog` to find the last commit hash of the branch, then `git branch <name> <hash>`; it works until garbage collection removes unreachable objects.

---

### Q6. Explain trunk-based development vs GitFlow. Which do you prefer?
**Answer (say this, 30–60 sec):** GitFlow uses long-lived branches: main, develop, feature branches, release branches, and hotfix branches. It fits teams with scheduled releases and multiple supported versions. Trunk-based development means everyone integrates into main very often, using short-lived feature branches of a day or two, and incomplete work is hidden behind feature flags. For CI/CD, I prefer trunk-based, because long-lived branches create big merge conflicts and delay feedback. DORA research also links trunk-based development with higher performance. But I am practical — if a product has versioned releases for clients, release branches cut from main are fine.

**Key points / details:**
- GitFlow: `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`; heavier process, slower integration.
- Trunk-based: short-lived branches, PRs merged within ~1 day, main always green.
- Supporting practices: feature flags, strong CI, branch protection, fast code review.
- GitHub Flow: simple — branch from main, PR, merge, deploy. Close to trunk-based.
- Release branches in trunk-based: cut `release/1.4` from main, only cherry-pick fixes into it.

**Follow-up:** How do you ship incomplete features in trunk-based development? — Merge them behind a feature flag that is off by default, so code is deployed but not released to users.

### Q7. What is the difference between git merge and git rebase?
**Answer (say this, 30–60 sec):** Both combine work from one branch into another, but in different ways. Merge creates a new merge commit that joins two histories, and it keeps the exact history as it happened. Rebase takes my commits and replays them on top of the target branch, so history becomes a straight line, but the commit hashes change. My rule is simple: rebase my own local or feature branch to keep it updated and clean, but never rebase a shared branch that others have already pulled. For merging PRs into main, teams usually pick merge commit or squash merge based on their policy.

**Key points / details:**
- Merge: non-destructive, preserves context, but can create noisy history.
- Rebase: linear history, easier `git bisect` and `git log`, but rewrites commits.
- Golden rule: do not rebase public/shared history.
- Interactive rebase cleans up commits before a PR:
```bash
git fetch origin
git rebase -i origin/main   # squash, reword, drop
git push --force-with-lease  # safer than --force
```
- Squash merge: one commit per PR on main; easy revert, but loses granular history.
- `git pull --rebase` avoids unnecessary merge commits when syncing.

**Follow-up:** Why use `--force-with-lease` instead of `--force`? — It refuses to overwrite the remote if someone else pushed in the meantime, so I do not accidentally delete a teammate's commits.

---

### Q8. What is git cherry-pick and when would you use it?
**Answer (say this, 30–60 sec):** Cherry-pick takes the changes from one specific commit and applies them as a new commit on my current branch. The typical use case is a hotfix. For example, we fix a bug on main, and we also need that same fix on a release branch that is already in production. Instead of merging the whole main branch, I cherry-pick only the fix commit. I try to use it carefully, because overusing it creates duplicate commits with different hashes and can make tracking harder.

**Key points / details:**
- Basic usage:
```bash
git checkout release/2.3
git cherry-pick -x <commit-sha>   # -x adds "cherry picked from" to message
git cherry-pick A^..B             # range of commits
```
- On conflict: resolve, `git add`, then `git cherry-pick --continue` (or `--abort`).
- Best practice: fix on main first, then cherry-pick to release branches ("upstream first"), so the fix is never lost.
- Cherry-picking a merge commit needs `-m 1` to choose the parent.
- Many platforms automate backports (e.g., backport bots/labels on GitHub).

**Follow-up:** What is the risk of fixing directly on the release branch? — The fix may be forgotten on main, so the bug comes back in the next release; that is why "upstream first" is preferred.

---

### Q9. What is the difference between git revert and git reset?
**Answer (say this, 30–60 sec):** git revert creates a new commit that undoes the changes of an earlier commit. History is not rewritten, so it is safe on shared branches like main. git reset moves the branch pointer back to an older commit, and depending on the mode, it can also change the staging area and the working directory. Reset rewrites history, so I use it only on local branches that I have not pushed. In production pipelines, if a bad commit reached main, I always revert, never reset, because other people and CI have already used that history.

**Key points / details:**
- `git revert <sha>` — safe, auditable undo; `git revert -m 1 <merge-sha>` for merge commits.
- `git reset --soft HEAD~1` — move pointer, keep changes staged.
- `git reset --mixed HEAD~1` (default) — keep changes in working dir, unstaged.
- `git reset --hard HEAD~1` — discard changes completely (dangerous).
- `git restore <file>` — discard local file changes (modern replacement for `checkout -- file`).
- Lost something after reset? `git reflog` then `git reset --hard <sha>`.

**Follow-up:** You reverted a merge and later want to re-merge the same branch — what happens? — Git thinks those commits are already merged, so you must "revert the revert" first, otherwise the changes will not come back.

---

### Q10. How do you resolve a merge conflict?
**Answer (say this, 30–60 sec):** A conflict happens when two branches change the same lines, or one deletes a file the other edits, and Git cannot decide automatically. First I run git status to see the conflicted files. Then I open each file, look at the conflict markers, and understand both changes — not just pick mine. If needed, I talk to the other developer. After editing, I build and run tests locally, then git add and continue the merge or rebase. To avoid conflicts, I keep branches short-lived and sync with main often.

**Key points / details:**
- Markers: `<<<<<<< HEAD`, `=======`, `>>>>>>> branch`.
- Commands:
```bash
git status
git diff --name-only --diff-filter=U   # list conflicted files
git mergetool                          # optional visual tool
git add <file> && git merge --continue # or git rebase --continue
git merge --abort                      # back out safely
```
- `git checkout --ours/--theirs <file>` to take one side fully (note: meanings swap during rebase).
- `git config --global rerere.enabled true` remembers resolutions for repeated conflicts.
- Lock files (package-lock.json) — usually regenerate instead of hand-editing.

**Follow-up:** Why do "ours" and "theirs" flip during rebase? — During rebase, Git checks out the target branch and replays your commits onto it, so "ours" is the upstream branch and "theirs" is your commit being applied.

---

### Q11. What are Git hooks and how have you used them?
**Answer (say this, 30–60 sec):** Git hooks are scripts that Git runs automatically at certain events, like before a commit or after a push. Client-side hooks, like pre-commit and commit-msg, run on the developer machine — good for formatting, linting, and secret scanning before code leaves the laptop. Server-side hooks, like pre-receive, run on the Git server and can enforce rules for everyone. Since client hooks are not shared through clone and can be skipped, I treat them as a convenience, and I enforce the real rules in CI and with branch protection.

**Key points / details:**
- Location: `.git/hooks/`; share via `git config core.hooksPath .githooks` or the `pre-commit` framework.
- Example `.pre-commit-config.yaml`:
```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: check-yaml
```
- commit-msg hook can enforce Jira key or Conventional Commits.
- Bitbucket Server/Data Center supports pre-receive hooks and merge checks; GitHub uses rulesets and push protection.
- Developers can bypass with `--no-verify`, so CI must repeat checks.

**Follow-up:** How do you make sure everyone uses the same hooks? — Commit the config to the repo and use a framework like pre-commit or Husky, plus repeat the same checks in the CI pipeline.

---

### Q12. Monorepo vs polyrepo — what are the trade-offs?
**Answer (say this, 30–60 sec):** A monorepo keeps many projects or services in one repository; a polyrepo gives each service its own repository. Monorepos make atomic changes across services easy, simplify shared code and consistent tooling, but they need smart CI that builds only what changed, otherwise pipelines become slow. Polyrepos give clear ownership and independent pipelines and permissions, but shared library versioning and cross-repo changes are harder. There is no single right answer; it depends on team size, coupling between services, and tooling maturity.

**Key points / details:**
- Monorepo needs: path-based triggers, build graph tools (Bazel, Nx, Turborepo, Gradle), CODEOWNERS, sparse checkout.
- Path filters example in GitHub Actions:
```yaml
on:
  push:
    paths: ['services/payments/**']
```
- Jenkins: `changeset 'services/payments/**'` in a `when` block.
- Polyrepo needs: versioned shared libraries, dependency bots (Renovate/Dependabot), cross-repo orchestration.
- Git scale features: partial clone (`--filter=blob:none`), shallow clone, `git sparse-checkout`.

**Follow-up:** How do you keep a monorepo CI fast? — Build and test only affected projects using change detection or a dependency graph, and use remote build caching.

### Q13. A developer accidentally committed a secret and pushed it. What do you do?
**Answer (say this, 30–60 sec):** First, I treat the secret as compromised — the moment it is pushed, I assume someone may have it. So step one is to revoke and rotate the secret immediately, for example generate a new API key or database password and update it in Vault. Step two is to check logs for any misuse. Step three is to clean the history using git filter-repo or BFG and force-push, and ask the hosting platform to purge cached views. Finally, I do a short blameless review and add prevention, like secret scanning in pre-commit hooks and in the pipeline.

**Key points / details:**
- Order matters: rotate first, clean history second — deleting the commit does not "un-leak" it.
- Clean history:
```bash
git filter-repo --replace-text secrets.txt   # or --path config.env --invert-paths
git push --force --all && git push --force --tags
```
- Forks, clones, PR refs, and CI logs may still contain the secret.
- Prevention: gitleaks/trufflehog in pre-commit and CI, GitHub push protection, Bitbucket secret scanning.
- Store secrets in Vault/cloud secret managers; inject at runtime, never in code or Jenkinsfiles.

**Follow-up:** Why is just deleting the file in a new commit not enough? — The secret still exists in earlier commits in history, and anyone who cloned or forked the repo already has it.

---

### Q14. How do you design a CI/CD pipeline? What stages would you include?
**Answer (say this, 30–60 sec):** I design the pipeline around fast feedback first and safety later. Typical stages are: checkout, build and unit test, static analysis and security scans, package the artifact or Docker image, push it to a repository like Nexus or Harbor, deploy to a dev environment, run integration and smoke tests, then promote the same artifact to QA, staging, and production with approvals where needed. Cheap and fast checks run first so developers know within minutes if something is wrong.

**Key points / details:**
- Order: lint → compile → unit tests → SAST/SCA → package → image scan → publish → deploy dev → integration/e2e → promote.
- Fail fast; run independent stages in parallel.
- Pipeline as code (Jenkinsfile, `.github/workflows`, `.gitlab-ci.yml`) reviewed via PRs.
- Every stage produces evidence (test reports, scan reports, SBOM) for audit.
- Separate CI (per commit) from CD (per environment promotion).
- Build once, deploy many; configuration injected per environment (Helm values, Vault).
- Include notifications, timeouts, and clean-up (`post { always { ... } }`).

**Follow-up:** How long should a CI pipeline take? — Ideally under 10 minutes for the commit stage; longer suites like e2e or performance can run later or in parallel.

---

### Q15. What does "build once, promote many" mean and why is it important?
**Answer (say this, 30–60 sec):** It means we build the artifact only one time, at the start of the pipeline, and then deploy that exact same binary or image to every environment — dev, QA, staging, production. We do not rebuild for each environment. This matters because a rebuild can pick up different dependencies or a different base image, so what you tested is not what you release. Environment differences should come from configuration, like Helm values or Vault secrets, not from a different build. It also makes rollback and audit simpler, because one version number means one exact artifact.

**Key points / details:**
- Identify artifacts by immutable version and digest (e.g., `sha256:...` for images).
- Promotion options: retag/copy between repos (Nexus staging → release, Harbor project replication), or deploy by digest.
- Externalise config: Helm `values-<env>.yaml`, ConfigMaps, Vault, feature flags.
- Store metadata: Git SHA, build number, test results, SBOM attached to the artifact.
- Anti-pattern: `mvn package` in each environment's job or building images with `latest`.

**Follow-up:** How do you handle environment-specific config like database URLs? — Keep them out of the artifact and inject at deploy time through Helm values, environment variables, or secrets from Vault.

---

### Q16. How do you version artifacts and why should tags be immutable?
**Answer (say this, 30–60 sec):** I use semantic versioning for releases — major, minor, patch — and for every build I add traceable metadata like the Git commit SHA or build number. For Docker images, I never deploy using the latest tag. Tags should be immutable, meaning once version 1.4.2 is pushed, nobody can overwrite it. If a tag can change, two deployments of "the same version" can run different code, and rollback becomes unreliable. In Harbor we can enable tag immutability rules, and in Nexus release repositories we disable redeploy.

**Key points / details:**
- Example tag scheme: `1.4.2`, `1.4.2-<shortsha>`, `main-<buildnumber>-<shortsha>`.
- SemVer: MAJOR (breaking), MINOR (feature), PATCH (fix); pre-release `1.5.0-rc.1`.
- Deploy by digest for strongest guarantee: `image: repo/app@sha256:abc...`.
- Harbor: project-level tag immutability rules; Artifactory/Nexus: disable redeploy on release repos; ECR: `imageTagMutability: IMMUTABLE`.
- Maven: SNAPSHOT for in-progress (mutable), release versions immutable.
- Automate versions with tools like semantic-release, GitVersion, or Git tags.

**Follow-up:** Why is `latest` bad in Kubernetes? — It is mutable and not traceable, and with `IfNotPresent` pull policy different nodes may run different images under the same tag.

---

### Q17. How do you manage environments and approvals in a CD pipeline?
**Answer (say this, 30–60 sec):** I model each environment as a stage the artifact is promoted through — dev, QA, staging, production. Lower environments deploy automatically after tests pass. Higher environments, especially production, need approvals from the right people, plus checks like change ticket number, passing quality gates, and a deployment window. I keep approvals in the tool itself so they are logged and auditable. In Jenkins I use the input step with a submitter group, in GitHub Actions I use environments with required reviewers, and in GitLab protected environments.

**Key points / details:**
- Jenkins approval with timeout (do not hold an agent while waiting):
```groovy
stage('Approve Prod') {
  agent none
  steps {
    timeout(time: 4, unit: 'HOURS') {
      input message: 'Deploy to PROD?', submitter: 'prod-approvers'
    }
  }
}
```
- GitHub: `environment: production` with required reviewers, wait timers, branch restrictions, environment secrets.
- GitLab: `environment: production`, `when: manual`, protected environments and deployment approvals.
- Segregation of duties: author cannot approve own production deploy.
- Integrate with ServiceNow/Jira change requests for regulated environments.

**Follow-up:** Why use `agent none` for the approval stage? — So the pipeline does not occupy an executor while waiting for a human, which could take hours.

---

### Q18. Explain Jenkins architecture.
**Answer (say this, 30–60 sec):** Jenkins has a controller and agents. The controller, earlier called master, hosts the UI, stores configuration and job history, schedules builds, and manages plugins and credentials. Agents are the machines or containers that actually run the build steps. Each agent has executors, which are slots for running builds in parallel. Best practice is to run zero executors on the controller, so builds never run there, both for security and stability. Agents connect over SSH, inbound WebSocket or TCP, or are created dynamically, for example as Kubernetes pods.

**Key points / details:**
- Controller state lives in `JENKINS_HOME` (jobs, config XML, plugins, credentials, build records).
- Agent types: permanent (SSH/inbound), cloud (Kubernetes, EC2), Docker agents.
- Labels route jobs to the right agents: `agent { label 'linux && docker' }`.
- Plugins provide most functionality — keep them few, updated, and tested.
- Scale by adding agents, not by making the controller bigger; split very large setups into multiple controllers.
- Configuration as Code (JCasC) plugin makes controller config reproducible in YAML.

**Follow-up:** Why should builds not run on the controller? — A build on the controller can read `JENKINS_HOME`, including secrets, and heavy builds can make the whole Jenkins slow or crash.

### Q19. Declarative vs scripted pipeline in Jenkins — what is the difference?
**Answer (say this, 30–60 sec):** Both are written in a Groovy-based DSL and stored in a Jenkinsfile. Declarative pipeline has a fixed, structured syntax starting with the pipeline block, with agent, stages, steps, post, when, and so on. It is easier to read, validates syntax early, and supports features like restarting from a stage. Scripted pipeline starts with a node block and is plain Groovy, so it is very flexible but harder to maintain. I use declarative for almost all pipelines, and when I need complex logic, I put it in a script block or, better, in a shared library function.

**Key points / details:**
- Declarative: `pipeline { agent ... stages { stage { steps {} } } post {} }`.
- Scripted: `node('linux') { stage('Build') { sh 'mvn package' } }`.
- Declarative extras: `options`, `parameters`, `triggers`, `when`, `parallel`, `matrix`, "Restart from Stage".
- Both run as CPS-transformed Groovy on the controller; heavy logic there slows the controller — keep work in `sh` steps on agents.
- Script approval / sandbox restricts unsafe Groovy calls in untrusted code.
- Validate with the Pipeline Linter (`jenkins-cli declarative-linter`) or the VS Code extension.

**Follow-up:** Why should you avoid heavy Groovy loops or file parsing in the pipeline? — Pipeline Groovy runs on the controller, not the agent, so heavy logic consumes controller CPU and memory; do it in a shell step or script on the agent.

---

### Q20. Walk me through the structure of a typical declarative Jenkinsfile.
**Answer (say this, 30–60 sec):** A declarative Jenkinsfile starts with a pipeline block. Inside, I define the agent — where it runs, for example a Kubernetes pod. Then options like timeout and build discarder, parameters, and environment variables, often bound to credentials. Then the stages block with each stage and its steps, using when conditions to control which branches deploy. Finally, a post block for actions that must always happen — publishing test reports, cleaning the workspace, and sending notifications on failure.

**Key points / details:**
```groovy
@Library(['tsprime-devops-lib']) _
pipeline {
  agent { label 'linux' }
  options { timeout(time: 30, unit: 'MINUTES'); buildDiscarder(logRotator(numToKeepStr: '30')); disableConcurrentBuilds() }
  parameters { choice(name: 'ENV', choices: ['dev','qa','prod']) }
  environment { NEXUS = credentials('primenexus') }
  stages {
    stage('Build') { steps { sh 'mvn -B clean verify' } }
    stage('Deploy') {
      when { branch 'main' }
      steps { sh "helm upgrade --install app ./chart -f values-${params.ENV}.yaml" }
    }
  }
  post {
    always { junit '**/target/surefire-reports/*.xml'; cleanWs() }
    failure { echo 'notify team here' }
  }
}
```
- `credentials()` with username/password creates `NEXUS_USR` and `NEXUS_PSW` automatically.
- Use single quotes in `sh` for secrets so Groovy does not interpolate them into the log.

**Follow-up:** Why single quotes instead of double quotes for secrets in `sh`? — With double quotes Groovy interpolates the secret into the command string, which can leak it; single quotes let the shell read the environment variable safely.

---

### Q21. What are Jenkins shared libraries and how did you use them?
**Answer (say this, 30–60 sec):** A shared library is a Git repository of reusable pipeline code that many Jenkinsfiles can load with the @Library annotation. It has a vars folder for global steps, like a buildApp step, a src folder for Groovy classes, and a resources folder for templates or scripts. Teams call one simple step instead of copying 200 lines of shell.

**Key points / details:**
- Layout: `vars/deployApp.groovy` (with `def call(Map cfg)`), `src/org/company/Util.groovy`, `resources/templates/...`.
- Example step:
```groovy
// vars/deployApp.groovy
def call(Map cfg) {
  sh "helm upgrade --install ${cfg.name} ${cfg.chart} -n ${cfg.ns} -f ${cfg.values} --atomic --wait"
}
```
- Version the library with tags/branches: `@Library('lib@v2.3.0') _` so changes do not break all pipelines at once.
- Configure as global trusted library (runs outside sandbox) — protect who can merge to it.
- Test with Jenkins Pipeline Unit and a canary set of pipelines before releasing.

**Follow-up:** How do you roll out a breaking change in a shared library? — Release it as a new version tag, migrate pipelines gradually by pinning the new version, and keep the old version until all consumers move.

---

### Q22. How do you manage credentials and secrets in Jenkins?
**Answer (say this, 30–60 sec):** I never hardcode secrets in Jenkinsfiles or job configs. Jenkins has a credentials store, and pipelines access secrets with credential IDs using the credentials helper or withCredentials, which also masks them in logs. Better still, I integrate with an external secret manager like HashiCorp Vault, so Jenkins only holds a short-lived token or role and fetches secrets at runtime. I scope credentials to folders so a team can only use its own secrets.

**Key points / details:**
- Types: username/password, secret text, secret file, SSH key, certificate.
- Usage:
```groovy
withCredentials([usernamePassword(credentialsId: 'primenexus',
    usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
  sh 'curl -u "$NEXUS_USER:$NEXUS_PASS" -T app.jar "$NEXUS_URL"'
}
```
- Vault: HashiCorp Vault plugin with AppRole, or Vault Agent; prefer dynamic, short-lived secrets.
- Folder-scoped credentials + RBAC (Role-based Authorization Strategy / Matrix).
- Masking is not perfect — avoid `echo`, `set -x`, and transforming secrets (base64) in logs.
- Credentials are encrypted in `JENKINS_HOME` using `secrets/master.key` — protect backups.

**Follow-up:** Is Jenkins log masking enough protection? — No, masking only hides exact matches; a script can still leak a modified value, so limit who can edit pipelines and prefer short-lived secrets.

---

### Q23. How do you scale Jenkins using Kubernetes agents?
**Answer (say this, 30–60 sec):** With the Kubernetes plugin, Jenkins creates a new pod for each build and deletes it after the build finishes. The pod template can contain several containers, for example Maven, Docker-less image builders like Kaniko or BuildKit, and kubectl or Helm. This gives elastic capacity — we scale with the cluster instead of maintaining static VMs — and every build gets a clean, consistent environment. I set CPU and memory requests and limits so builds do not starve each other, and I use persistent volumes or a cache for dependencies to keep builds fast.

**Key points / details:**
```groovy
agent {
  kubernetes {
    yaml '''
      apiVersion: v1
      kind: Pod
      spec:
        containers:
        - name: maven
          image: maven:3.9-eclipse-temurin-21
          command: ['sleep']
          args: ['infinity']
          resources: { requests: { cpu: "500m", memory: "1Gi" } }
    '''
  }
}
steps { container('maven') { sh 'mvn -B verify' } }
```
- Avoid mounting the Docker socket (privileged); use Kaniko, Buildah, or BuildKit rootless.
- Cache: PVC for `~/.m2`, or a Nexus proxy repository close to the cluster.
- Use separate namespaces, service accounts with minimal RBAC, and node pools for builds.
- Cluster autoscaler adds nodes when many builds queue.

**Follow-up:** Builds are slow because each pod downloads all dependencies. How do you fix it? — Use a local Nexus/Artifactory proxy, a shared cache volume, or prebuilt builder images with common dependencies.

---

### Q24. How do you secure Jenkins?
**Answer (say this, 30–60 sec):** I secure Jenkins at several layers. First, authentication with SSO or LDAP, and authorization with role-based or matrix permissions, so people see only their folders. Second, zero executors on the controller and builds run on isolated agents. Third, keep Jenkins core and plugins updated, remove unused plugins, and watch security advisories, because most Jenkins vulnerabilities come from plugins. Fourth, credentials in Vault or folder-scoped stores, never in code. And finally, put Jenkins behind HTTPS and a reverse proxy, restrict network access, and enable audit logging.

**Key points / details:**
- Enable CSRF protection (default), agent-to-controller security, script security sandbox.
- Limit who can approve scripts and who can edit Jenkinsfiles on protected branches.
- Do not let untrusted PRs from forks run with secrets.
- Use JCasC so security settings are versioned and reviewed.
- Use LTS releases; test plugin upgrades on a staging controller first.
- Audit Trail plugin; ship logs to a SIEM.
- Restrict agent pods: non-root, no privileged mode, minimal service-account RBAC.

**Follow-up:** How do you safely upgrade Jenkins plugins? — Back up `JENKINS_HOME`, test the upgrade on a staging controller with representative pipelines, then upgrade production in a maintenance window with a rollback plan.

### Q25. How do you back up and recover Jenkins?
**Answer (say this, 30–60 sec):** Jenkins stores everything in the JENKINS_HOME directory, so backup means protecting that directory, especially job configs, credentials, the secrets folder, and plugins. I take regular backups, either volume snapshots if Jenkins runs on Kubernetes or a VM, or file-level backups excluding workspaces and caches. But the better approach is to make Jenkins reproducible: Jenkins Configuration as Code for system settings, Job DSL or seed jobs for jobs, and Jenkinsfiles plus shared libraries in Git. Then backup is mainly for build history and credentials. And I test restores regularly, because an untested backup is not a backup.

**Key points / details:**
- Must back up: `config.xml`, `jobs/*/config.xml`, `credentials.xml`, `secrets/` (incl. `master.key`), `plugins/` list, `users/`.
- Can exclude: `workspace/`, caches, large build artifacts (store artifacts in Nexus instead).
- Tools: ThinBackup plugin, PV snapshots (Velero for Kubernetes), cloud disk snapshots.
- Keep `secrets/` backups encrypted and separate — they decrypt all credentials.
- Recovery plan: new controller from JCasC + plugin list (`plugins.txt`), restore `JENKINS_HOME` data, verify agents reconnect.
- Define RPO/RTO with the business.

**Follow-up:** What happens if you restore `credentials.xml` without the `secrets` folder? — The credentials cannot be decrypted, because the encryption keys are in `secrets/master.key` and `hudson.util.Secret`.

---

### Q26. Explain GitHub Actions — workflows, jobs, steps, and runners.
**Answer (say this, 30–60 sec):** In GitHub Actions, a workflow is a YAML file in the dot-github slash workflows folder, triggered by events like push, pull request, schedule, or manual workflow dispatch. A workflow has jobs, and jobs run in parallel by default unless you add needs for dependencies. Each job runs on a runner and contains steps, which are either shell commands or reusable actions from the marketplace. Runners can be GitHub-hosted, which are fresh VMs for every job, or self-hosted, which you manage yourself, for example on Kubernetes with Actions Runner Controller.

**Key points / details:**
```yaml
name: ci
on:
  pull_request:
  push: { branches: [main] }
permissions: { contents: read }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '21', cache: maven }
      - run: mvn -B verify
  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    environment: production
    runs-on: ubuntu-latest
    steps: [ { run: echo deploy } ]
```
- Set minimal `permissions` for `GITHUB_TOKEN`.
- Pin third-party actions to a full commit SHA for supply-chain safety.
- Self-hosted runners on public repos are risky — untrusted PRs could run code on them.

**Follow-up:** How do jobs share files? — Each job runs on a separate runner, so use `actions/upload-artifact` and `download-artifact`, or job outputs for small values.

---

### Q27. What are reusable workflows and composite actions in GitHub Actions?
**Answer (say this, 30–60 sec):** Both help avoid copy-paste. A reusable workflow is a whole workflow with the workflow_call trigger, which other workflows call as a job. It can contain multiple jobs, environments, and secrets, so it is good for standardising an entire pipeline, like build-scan-publish. A composite action bundles several steps into one action that you use inside a job. It is good for small repeated tasks like setting up tools.

**Key points / details:**
- Reusable workflow:
```yaml
# .github/workflows/build.yml in org/ci-templates
on:
  workflow_call:
    inputs: { java-version: { type: string, default: '21' } }
    secrets: { NEXUS_TOKEN: { required: true } }
```
- Caller:
```yaml
jobs:
  ci:
    uses: org/ci-templates/.github/workflows/build.yml@v1
    with: { java-version: '21' }
    secrets: inherit
```
- Composite action: `action.yml` with `runs: using: composite`.
- Version them with tags and pin consumers; nesting limits apply (reusable workflows can be nested a limited number of levels).
- GitLab equivalent: `include:` templates and CI/CD components.

**Follow-up:** When would you choose a composite action over a reusable workflow? — When I only need to reuse a few steps inside an existing job, not an entire multi-job pipeline with its own runners and environments.

---

### Q28. What is OIDC in CI/CD and why is it better than static cloud keys?
**Answer (say this, 30–60 sec):** OIDC, OpenID Connect, lets the CI system prove its identity to a cloud provider without storing long-lived access keys. The pipeline gets a short-lived signed token from the CI platform, containing claims like the repository, branch, and environment. The cloud provider, for example AWS IAM, trusts that issuer and exchanges the token for temporary credentials that expire in about an hour. So there is no secret to leak or rotate, and I can restrict access precisely — for example, only the main branch of one repo can assume the production deploy role.

**Key points / details:**
- GitHub Actions to AWS:
```yaml
permissions: { id-token: write, contents: read }
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/gha-deploy
      aws-region: ap-south-1
```
- IAM trust policy conditions on `token.actions.githubusercontent.com:sub`, e.g. `repo:org/app:environment:production`.
- Works with Azure (federated credentials), GCP (Workload Identity Federation), Vault (JWT auth).
- GitLab: `id_tokens:` keyword; Jenkins can also act as OIDC issuer via plugin.
- Biggest mistake: wildcard `sub` conditions that allow any repo or branch.

**Follow-up:** What claim would you restrict for production? — The `sub` claim, limited to the specific repo and the production environment or main branch, plus the `aud` claim.

---

### Q29. How do you use caching and matrix builds in CI?
**Answer (say this, 30–60 sec):** Caching saves things that are slow to download or build between runs, like Maven or npm dependencies and Docker layers. The cache key is usually based on a hash of the lock file, so the cache is refreshed when dependencies change. Matrix builds run the same job with different parameters in parallel, for example multiple Java versions or operating systems. It gives wide test coverage without writing separate jobs. I keep the matrix focused, because each combination costs runner time.

**Key points / details:**
```yaml
strategy:
  fail-fast: false
  matrix:
    java: ['17', '21']
    os: [ubuntu-latest, windows-latest]
runs-on: ${{ matrix.os }}
steps:
  - uses: actions/cache@v4
    with:
      path: ~/.m2/repository
      key: m2-${{ runner.os }}-${{ hashFiles('**/pom.xml') }}
      restore-keys: m2-${{ runner.os }}-
```
- Docker layer cache: `docker/build-push-action` with `cache-from/cache-to: type=gha` or registry cache.
- GitLab: `cache: key: files: [package-lock.json]`, and `parallel: matrix:`.
- Jenkins: `matrix { axes { axis { name 'JDK'; values '17','21' } } }`.
- Cache is an optimisation — builds must still succeed with an empty cache.
- Never cache secrets or build outputs that must be reproducible artifacts.

**Follow-up:** What is the difference between cache and artifacts? — Cache speeds up future runs and may be missing; artifacts are outputs of a run that you must keep and pass to later jobs or users.

---

### Q30. How does GitLab CI work, and how is it different from Jenkins?
**Answer (say this, 30–60 sec):** GitLab CI is built into GitLab. The pipeline is defined in a dot-gitlab-ci.yml file in the repo, with stages and jobs. Jobs run on GitLab Runners, which can use Docker, shell, or Kubernetes executors. Compared to Jenkins, GitLab CI is YAML-based, has no plugin system to maintain, and integrates natively with merge requests, the container registry, environments, and security scanning. Jenkins is more flexible with Groovy and thousands of plugins, but needs more maintenance. In my experience I have worked mostly with Jenkins, but the concepts — stages, agents or runners, artifacts, approvals — map directly.

**Key points / details:**
```yaml
stages: [build, test, deploy]
default: { image: maven:3.9-eclipse-temurin-21 }
build:
  stage: build
  script: mvn -B package
  artifacts: { paths: [target/*.jar] }
deploy_prod:
  stage: deploy
  script: ./deploy.sh
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      when: manual
```
- `rules:` replaced older `only/except`.
- `needs:` creates a DAG so jobs start without waiting for full stage.
- Reuse with `include:`, `extends:`, and CI/CD Catalog components.
- Protected variables and protected branches control secret access.

**Follow-up:** What does `needs:` give you? — It lets a job start as soon as its specific dependencies finish, instead of waiting for the whole previous stage, which shortens pipeline time.

### Q31. What is an artifact repository? Compare Nexus, Artifactory, and Harbor.
**Answer (say this, 30–60 sec):** An artifact repository stores the outputs of builds — JARs, npm packages, Helm charts, Docker images — with versions, so deployments pull a known artifact instead of rebuilding. It also proxies public repositories like Maven Central or Docker Hub, which speeds builds and protects us if the internet source is down. Nexus and Artifactory are universal managers supporting many formats. Harbor is focused on container images and OCI artifacts like Helm charts, with built-in vulnerability scanning, signing support, replication, and RBAC per project.

**Key points / details:**
- Repo types: hosted (your artifacts), proxy (cache remote), group/virtual (single URL combining both).
- Nexus: OSS and Pro editions; Maven, npm, PyPI, NuGet, Docker, Helm, raw.
- Artifactory: very broad format support, Xray for scanning, strong enterprise features.
- Harbor: CNCF graduated; Trivy scanning, tag immutability, retention policies, robot accounts, replication, proxy cache.
- Retention/cleanup policies are essential — registries grow fast.
- Use robot/service accounts with least privilege for CI pushes.

**Follow-up:** Why proxy Docker Hub through Harbor or Nexus? — To avoid Docker Hub rate limits, speed up pulls, keep builds working during outages, and scan or control which public images enter the company.

---

### Q32. What testing strategy do you follow in a CI/CD pipeline?
**Answer (say this, 30–60 sec):** I follow the test pyramid. At the bottom, many fast unit tests that run on every commit in seconds or minutes. In the middle, integration and API or contract tests that check services together with real dependencies like a database, often using Testcontainers. At the top, a small number of end-to-end UI tests, because they are slow and flaky. After deployment, I run smoke tests to confirm the service is healthy. Fast tests run first, so most bugs are caught early and cheaply. Then performance and security tests run on a schedule or before release.

**Key points / details:**
- Unit: JUnit/pytest/Jest; measure coverage but do not chase 100%.
- Integration: Testcontainers, docker-compose services, ephemeral namespaces.
- Contract testing: Pact for microservice APIs, reduces need for full e2e.
- E2E: Playwright, Cypress, Selenium — keep few and stable.
- Smoke tests: health endpoint, key API call after each deploy; fail → automatic rollback.
- Non-functional: JMeter/k6 for performance; DAST for security.
- Quarantine flaky tests and fix them; do not just retry forever.

**Follow-up:** How do you handle flaky tests? — Track them, quarantine them so they do not block the pipeline, find the root cause like timing or shared data, and fix or delete them.

---

### Q33. What are quality gates and how do you use SonarQube in a pipeline?
**Answer (say this, 30–60 sec):** A quality gate is a set of conditions that code must pass before it moves forward in the pipeline. In SonarQube, the gate checks things like new bugs, vulnerabilities, security hotspots reviewed, code coverage on new code, and duplication. I focus the gate on new code, so teams are not blocked by old technical debt, but nothing new gets worse. In Jenkins, the pipeline runs the scanner, then waits for the quality gate result using a webhook, and fails the build if the gate fails.

**Key points / details:**
```groovy
stage('SonarQube') {
  steps {
    withSonarQubeEnv('sonar') { sh 'mvn -B sonar:sonar' }
  }
}
stage('Quality Gate') {
  steps {
    timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }
  }
}
```
- Configure SonarQube webhook back to Jenkins (`/sonarqube-webhook/`), otherwise `waitForQualityGate` hangs.
- Default "Sonar way" gate: new code coverage ≥ 80%, no new issues above threshold, hotspots reviewed.
- PR decoration shows issues directly in Bitbucket/GitHub PRs.
- Other gates: test pass rate, vulnerability thresholds, image scan results, policy checks.

**Follow-up:** Why focus the gate on new code? — Because legacy code may have thousands of issues; "clean as you code" improves quality steadily without blocking every release.

---

### Q34. What is DevSecOps and where do security checks fit in the pipeline?
**Answer (say this, 30–60 sec):** DevSecOps means security is part of the whole delivery process and a shared responsibility, not a final gate by a separate team. We "shift left" so issues are found early when they are cheap to fix, but we also protect the right side — runtime. In practice: secret scanning and linting in pre-commit and PR, SAST and dependency scanning in CI, infrastructure-as-code scanning, container image scanning after build, SBOM generation and signing before publishing, DAST against a test environment, and policy checks at deploy time. Then runtime monitoring in production.

**Key points / details:**
- Pre-commit/PR: gitleaks, trufflehog, linters.
- CI: SAST (Semgrep, SonarQube, CodeQL), SCA (OWASP Dependency-Check, Snyk, Trivy, Dependabot/Renovate).
- IaC: Checkov, tfsec/Trivy config, KICS.
- Build: image scan (Trivy, Grype, Harbor), SBOM (Syft), sign (cosign).
- Deploy: admission policies (Kyverno, OPA Gatekeeper), verify signatures.
- Runtime: Falco, WAF, cloud security posture tools.
- Gate by severity and fixability, with an exception process — otherwise teams ignore noisy tools.

**Follow-up:** How do you avoid security scans slowing developers down? — Run fast scans on PRs with incremental analysis, run deeper scans nightly, and only block on high-severity, fixable findings.

---

### Q35. Explain SAST, SCA, and DAST.
**Answer (say this, 30–60 sec):** SAST is Static Application Security Testing. It analyses our source code without running it, to find issues like SQL injection or hardcoded secrets. SCA is Software Composition Analysis. It checks third-party libraries and dependencies for known vulnerabilities, CVEs, and license problems — important because most of our code is actually open-source dependencies. DAST is Dynamic Application Security Testing. It attacks the running application from outside, like a hacker would, to find issues such as missing security headers, XSS, or auth problems. Each finds different things, so we use all three.

**Key points / details:**
- SAST: early in CI, language-specific; tools — SonarQube, Semgrep, CodeQL, Checkmarx, Fortify. Can have false positives.
- SCA: reads `pom.xml`, `package-lock.json`, images; tools — Snyk, OWASP Dependency-Check, Trivy, Grype, Mend, Dependabot.
- DAST: needs a deployed environment; tools — OWASP ZAP, Burp Suite. Slower; run in staging or nightly.
- IAST/RASP: instrument the running app for more accurate results.
- Example SCA gate: `trivy fs --scanners vuln --severity HIGH,CRITICAL --exit-code 1 .`
- Reachability analysis and EPSS/KEV help prioritise which CVEs really matter.

**Follow-up:** A critical CVE is in a transitive dependency with no fix available. What do you do? — Check if the vulnerable code is reachable, apply a mitigation or config workaround, record a time-bound exception, and track it until an upstream fix exists.

---

### Q36. How do you scan container images and harden them?
**Answer (say this, 30–60 sec):** I scan images in the pipeline right after building and before pushing to production registries, and the registry also rescans regularly because new CVEs are published every day. I use tools like Trivy or Grype, or Harbor's built-in Trivy scanner, which can block pulling images above a severity level. For hardening, I start from small base images — distroless, Alpine, or vendor-hardened images — use multi-stage builds so compilers are not shipped, run as a non-root user, and pin base images by digest. Fewer packages means fewer vulnerabilities.

**Key points / details:**
```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 harbor.example.com/app/api:1.4.2
```
- Harbor: "Prevent vulnerable images from running" policy per project.
- Dockerfile hardening: multi-stage, `USER 10001`, no secrets in layers (use BuildKit `--secret`), `.dockerignore`.
- Lint Dockerfiles with hadolint.
- Rebuild images regularly to pick up base-image patches (Renovate can bump base digests).
- Kubernetes side: `runAsNonRoot`, `readOnlyRootFilesystem`, drop capabilities, Pod Security Standards "restricted".

**Follow-up:** Why use `--ignore-unfixed` carefully? — It reduces noise by hiding CVEs without a fix, but those risks still exist, so they should be tracked and reviewed, not forgotten.

### Q37. What is an SBOM and why does it matter?
**Answer (say this, 30–60 sec):** SBOM means Software Bill of Materials. It is a machine-readable list of every component inside our software — libraries, versions, licenses, and where they came from — like an ingredients list on food. It matters for two main reasons. First, when a new vulnerability like Log4Shell appears, we can search our SBOMs and know within minutes which applications are affected, instead of checking every repo manually. Second, regulations and customers increasingly require it, for example US federal requirements and the EU Cyber Resilience Act. I generate the SBOM in the pipeline for every build and store it with the artifact.

**Key points / details:**
- Formats: SPDX and CycloneDX (both JSON/XML).
- Generate:
```bash
syft harbor.example.com/app/api:1.4.2 -o cyclonedx-json > sbom.cdx.json
trivy image --format spdx-json -o sbom.spdx.json <image>
```
- Attach to image as a signed attestation: `cosign attest --predicate sbom.cdx.json --type cyclonedx <image>`.
- Store/analyse in Dependency-Track, Harbor, or Artifactory for continuous CVE matching.
- Build-time SBOM (from the build tool) is more accurate than scanning the final image alone.

**Follow-up:** Is an SBOM alone enough for supply-chain security? — No, it only tells you what is inside; you also need provenance, signing, and vulnerability monitoring to trust and act on it.

---

### Q38. How do you sign and verify container images with cosign?
**Answer (say this, 30–60 sec):** Cosign, from the Sigstore project, signs container images so that at deploy time we can verify the image really came from our pipeline and was not changed. There are two modes. Key-based signing, where the private key is stored in Vault or a KMS. Or keyless signing, where the CI job uses its OIDC identity, Sigstore's Fulcio issues a short-lived certificate, and the signature is recorded in the Rekor transparency log. At deploy time, a Kubernetes admission controller like Kyverno or the Sigstore policy-controller verifies the signature and rejects unsigned images.

**Key points / details:**
```bash
# key-based (key in KMS/Vault)
cosign sign --key hashivault://cosign harbor.example.com/app/api@sha256:<digest>
cosign verify --key cosign.pub harbor.example.com/app/api@sha256:<digest>

# keyless in CI (OIDC)
cosign sign --yes harbor.example.com/app/api@sha256:<digest>
cosign verify --certificate-identity-regexp 'https://github.com/org/app/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com <image>
```
- Always sign the digest, not the tag.
- Harbor supports storing and showing cosign signatures; Notation (Notary v2) is an alternative.
- Add SLSA provenance attestations (e.g., `slsa-github-generator`, BuildKit `--provenance`).

**Follow-up:** Why sign by digest and not by tag? — A tag can be moved to another image, but a digest is the content hash, so the signature is bound to exactly that image.

---

### Q39. What are policy gates / policy as code in CI/CD?
**Answer (say this, 30–60 sec):** Policy as code means writing rules — security, compliance, and operational — as code that is version-controlled and automatically enforced, instead of in documents and manual reviews. In the pipeline, a policy gate might block a build if there are critical CVEs, if the Terraform plan opens a security group to the internet, or if a Kubernetes manifest runs as root. At the cluster level, an admission controller enforces the same rules again, so nobody can bypass the pipeline. This gives consistent decisions and automatic audit evidence, which is very useful in banking.

**Key points / details:**
- Tools: OPA/Rego with Conftest, Gatekeeper; Kyverno (YAML policies); Checkov; Sentinel (HashiCorp).
- Example Conftest in CI: `conftest test k8s/deployment.yaml -p policy/`.
- Kyverno example rules: require resource limits, disallow `:latest`, require signed images, require non-root.
- Run policies in "audit" mode first, then switch to "enforce" to avoid breaking teams.
- Exceptions should be explicit, time-limited, and approved (e.g., Kyverno PolicyException).

**Follow-up:** Why enforce at both pipeline and admission controller? — The pipeline gives early feedback to developers, and the admission controller is the final guard that catches anything deployed outside the pipeline.

---

### Q40. Explain rolling and blue-green deployments.
**Answer (say this, 30–60 sec):** In a rolling deployment, we replace old instances with new ones gradually, a few at a time, until all run the new version. It is the default in Kubernetes Deployments, needs no extra capacity, but for some time both versions run together, and rollback is another rolling update. In blue-green, we have two identical environments. Blue is live, we deploy the new version to green, test it, then switch traffic all at once, usually at the load balancer or service selector. Rollback is very fast — just switch back to blue. The cost is double infrastructure during the release, and databases must be compatible with both versions.

**Key points / details:**
- Kubernetes rolling:
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate: { maxSurge: 25%, maxUnavailable: 0 }
```
- Readiness probes are essential — otherwise traffic hits pods that are not ready.
- `kubectl rollout status deploy/api` and `kubectl rollout undo deploy/api`.
- Blue-green switch: change Service selector `version: green`, ALB target group, or DNS (slow because of TTL).
- Tools: Argo Rollouts (`blueGreen` strategy), AWS CodeDeploy, Spinnaker.
- Both require backward-compatible DB schema during transition.

**Follow-up:** What is the main risk with blue-green and databases? — Both versions share one database, so schema changes must work for old and new versions; otherwise switching back breaks the old version.

---

### Q41. What is a canary deployment and how do you automate it?
**Answer (say this, 30–60 sec):** In a canary deployment, we release the new version to a small percentage of traffic or users first, for example five percent, and watch metrics like error rate and latency. If metrics stay healthy, we increase gradually — twenty-five, fifty, one hundred percent. If something goes wrong, only a small number of users are affected and we roll back quickly. To automate it, I use a progressive delivery tool like Argo Rollouts or Flagger, which shifts traffic through a service mesh or ingress and automatically checks Prometheus metrics at each step, then promotes or aborts.

**Key points / details:**
```yaml
# Argo Rollouts
strategy:
  canary:
    steps:
      - setWeight: 10
      - pause: { duration: 10m }
      - analysis: { templates: [ { templateName: success-rate } ] }
      - setWeight: 50
      - pause: { duration: 10m }
```
- Traffic splitting: Istio, Linkerd, NGINX/Traefik ingress, Gateway API, AWS ALB weighted target groups.
- Analysis compares canary vs baseline (error %, p95 latency, saturation).
- Needs good observability and enough traffic for statistically meaningful signals.
- Canary by user segment (internal users first) is also common, often with feature flags.

**Follow-up:** Canary vs feature flags? — Canary controls which version of the deployment gets traffic; feature flags control which users see a feature inside the same deployment. They are often used together.

---

### Q42. What are feature flags and what are the risks?
**Answer (say this, 30–60 sec):** Feature flags are switches in the code that turn a feature on or off at runtime, without a new deployment. They separate deployment from release. We can merge unfinished code to main with the flag off, enable the feature for internal users, then a percentage of customers, and turn it off instantly if there is a problem — that is often faster than a rollback. The risks are flag debt — old flags that nobody removes — more complex testing because of many combinations, and security issues if flags are controlled wrongly. So every flag needs an owner and a removal date.

**Key points / details:**
- Types: release toggles (short-lived), ops/kill switches, experiment (A/B) flags, permission flags.
- Tools: LaunchDarkly, Unleash, Flagsmith, AWS AppConfig, ConfigCat; OpenFeature is the vendor-neutral standard API.
- Evaluate flags server-side for sensitive features; never trust client-side flags for authorization.
- Default to "off" and safe fallback if the flag service is unreachable.
- Track flags in code (lint for stale flags) and remove after full rollout.
- Audit log who changed which flag — important in regulated environments.

**Follow-up:** How do flags help with incidents? — A kill switch lets on-call disable a broken feature in seconds without redeploying, which reduces time to restore.

### Q43. How do you design rollback for an application deployment?
**Answer (say this, 30–60 sec):** I design rollback before the deployment, not during the incident. Because we build once and use immutable versions, rollback simply means redeploying the previous known-good version. With Helm, that is helm rollback to the previous revision; with Kubernetes directly, rollout undo; with GitOps, reverting the commit in the config repo. I also define clear triggers — failed smoke tests, error rate above a threshold — so the decision is fast.

**Key points / details:**
```bash
helm history api -n payments
helm rollback api 41 -n payments --wait
# or deploy safely with automatic rollback on failure
helm upgrade --install api ./chart -n payments --atomic --wait --timeout 10m
```
- `kubectl rollout undo deployment/api --to-revision=3`.
- GitOps (Argo CD/Flux): `git revert` in the environment repo; avoid manual sync drift.
- Keep previous artifacts in Nexus/Harbor — retention policies must not delete them.
- Roll forward is valid when fix is small and rollback is risky (e.g., data migrated).
- Database changes are the hardest part — see expand-contract.

**Follow-up:** When would you roll forward instead of rolling back? — When the previous version is incompatible with already-migrated data or the fix is small and fast; otherwise rollback first, then investigate.

---

### Q44. How do you handle database changes and rollback? Explain expand-contract.
**Answer (say this, 30–60 sec):** I manage database changes as versioned migrations with Liquibase or Flyway, stored in Git and applied by the pipeline, never manually. Rolling back a database is harder than an app, because data changes. So I use the expand-contract pattern, also called parallel change. First expand: add new columns or tables in a backward-compatible way, so the old app still works. Then deploy the new app that writes to both or reads the new structure, and migrate data. Only after the old version is fully gone, contract: remove the old columns in a later release. This way, app rollback is always safe because the schema supports both versions.

**Key points / details:**
- Example rename `name` → `full_name`: (1) add `full_name`, (2) app writes both, backfill, (3) app reads `full_name`, (4) later drop `name`.
- Flyway: `V5__add_full_name.sql`, versioned and checksummed; undo migrations exist in paid editions — many teams prefer forward fixes.
- Liquibase: changesets with `rollback` blocks; `liquibase update`, `liquibase rollback-count 1`, `update-sql` for review.
- Avoid destructive changes (drop/rename) in the same release as the code change.
- Large tables: online schema change tools, batch backfills, lock awareness.
- Always back up/snapshot before risky migrations in production.

**Follow-up:** Should the app run migrations at startup or should the pipeline run them? — I prefer a separate pipeline step or Kubernetes Job before the app rollout, so migrations run once, with clear logs, and not concurrently from many pods.

---

### Q45. A pipeline takes 45 minutes. How would you make it faster?
**Answer (say this, 30–60 sec):** First I measure, not guess — I look at stage timings to find where time actually goes. Usually the big wins are: caching dependencies and Docker layers, running independent stages in parallel, splitting the test suite across agents, and making sure agents are available so jobs do not wait in a queue. Then I move slow suites like full end-to-end and DAST out of the PR path into post-merge or nightly runs, while keeping a fast commit stage. I also check for waste — like building the same artifact twice or cloning full Git history.

**Key points / details:**
- Measure: Jenkins stage view / Pipeline Graph View, GitHub Actions job timings, queue time vs run time.
- Dependencies: Nexus/Artifactory proxy near agents, `~/.m2` or npm cache, prebuilt builder images.
- Docker: order Dockerfile layers well, BuildKit cache (`--cache-from`, registry cache), multi-stage builds.
- Parallelism: `parallel {}` in Jenkins, matrix/sharding for tests, Gradle/Maven parallel builds (`mvn -T 1C`).
- Git: shallow clone (`depth: 1`), sparse checkout in monorepos.
- Only build what changed (path filters, Nx/Bazel affected).
- Right-size agents (CPU/memory); avoid noisy neighbours on shared nodes.

**Follow-up:** How do you decide which tests move out of the PR pipeline? — Keep tests that catch most common regressions quickly in the PR; move slow, broad, or environment-heavy tests post-merge, but still block release on them.

---

### Q46. How do you manage releases — versioning, notes, and change control?
**Answer (say this, 30–60 sec):** For releases, I follow semantic versioning and create a Git tag for each release, which triggers the release pipeline. Release notes are generated from commit messages or PR titles, so it is helpful when teams use Conventional Commits and Jira keys. In regulated environments like banking, we also link the release to a change request with approvals, test evidence, and a rollback plan, and deploy within agreed windows. My goal is to make releases boring — small, frequent, automated, and repeatable — so a release is a routine event, not a big-night activity.

**Key points / details:**
- Tag: `git tag -a v1.5.0 -m "Release 1.5.0" && git push origin v1.5.0`.
- Automate: semantic-release, release-please, GitVersion; changelog from commits.
- Release branch only if you support multiple versions; fixes go to main first, then cherry-pick.
- Change control: ServiceNow/Jira change ticket, CAB for high risk; standard pre-approved changes for low-risk automated deploys.
- Evidence bundle: artifact digest, SBOM, scan results, test reports, approvers.
- Release calendar and freeze periods (e.g., month-end processing in banking).

**Follow-up:** How do you reduce the need for CAB meetings? — Show through DORA data and automated controls that small automated changes are low risk, and agree "standard change" categories that are pre-approved.

---

### Q47. Scenario: the build works on a developer's laptop but fails in CI. How do you troubleshoot?
**Answer (say this, 30–60 sec):** "Works on my machine" usually means the environments are different. I first read the CI log carefully from the first error, not the last line. Then I compare the environment: tool versions like Java, Node, Maven; environment variables; OS and file-path case sensitivity, since CI is often Linux and laptops are Windows or Mac; network access to Nexus or the internet; and credentials. I also check for local files that are not committed, like gitignored config, or a cache that hides a missing dependency. The best way is to reproduce it by running the same container image that CI uses locally.

**Key points / details:**
- Reproduce: `docker run --rm -it -v "$PWD":/src -w /src maven:3.9-eclipse-temurin-21 mvn -B verify`.
- Pin tool versions: `.tool-versions`, `.nvmrc`, Maven toolchains, Gradle wrapper, `mvnw`.
- Check for uncommitted files: `git status --ignored`, fresh clone into a new folder.
- Common causes: case-sensitive file names, CRLF vs LF line endings, timezone/locale, test order dependencies, proxy/SSL certificates, missing secrets for PR builds.
- Enable debug: `mvn -X`, `ACTIONS_STEP_DEBUG=true`, `set -x` (careful with secrets).
- Long-term fix: dev containers or the same builder image for local and CI.

**Follow-up:** Tests pass alone but fail when run together in CI. What is likely? — Shared state or test order dependency, such as a shared database, static variables, or port conflicts when tests run in parallel.

---

### Q48. Scenario: Jenkins jobs are stuck in the queue or the controller is very slow. What do you check?
**Answer (say this, 30–60 sec):** First I look at the queue reason by hovering over the job — usually "waiting for next available executor" or "no agent with label". If it is executors, I check whether agents are offline, the Kubernetes cloud cannot create pods because of quota or image pull errors, or labels do not match. If the controller itself is slow, I check CPU, memory, and garbage collection, disk space on JENKINS_HOME, too many builds kept in history, heavy Groovy running on the controller, and recently updated plugins.

**Key points / details:**
- Agents: Manage Jenkins → Nodes; Kubernetes: `kubectl get pods -n jenkins-agents`, `kubectl describe pod` for Pending/ImagePullBackOff.
- Controller health: Monitoring/Metrics plugin, thread dumps (`/threadDump`), GC logs, JVM heap (`-Xmx`).
- Disk: `df -h` on JENKINS_HOME; add `buildDiscarder` to every job.
- Locks: jobs waiting on `lock()` resources or `disableConcurrentBuilds()`.
- Approval stages holding executors because they lack `agent none`.
- Prevention: alerts on queue length and agent provisioning failures.

**Follow-up:** How do you prevent one team's builds from blocking everyone? — Use separate labels or node pools per workload, resource quotas, and limit concurrent builds per job or folder.

---

### Q49. Scenario: a production deployment via Helm failed halfway. What do you do?
**Answer (say this, 30–60 sec):** First, I protect users: check if the service is still healthy. If the old pods are still serving, impact may be low; if not, I roll back immediately to the last good revision. Then I investigate. I check helm status and history, the Kubernetes events, and pod logs — common causes are failing readiness probes, image pull errors, wrong config or secrets, or resource limits. If Helm is stuck in a "pending-upgrade" state, I need to roll back before a new upgrade will work. After recovery, I write an RCA and add a pipeline check so it does not happen again.

**Key points / details:**
```bash
helm status api -n payments
helm history api -n payments
kubectl get events -n payments --sort-by=.lastTimestamp
kubectl describe pod <pod> -n payments
kubectl logs <pod> -n payments --previous
helm rollback api <last-good-revision> -n payments --wait
```
- Use `--atomic --wait --timeout` so failed upgrades auto-rollback.
- Validate before deploy: `helm lint`, `helm template | kubeconform`, `helm diff upgrade`.
- Common fixes: correct image tag/registry credentials, fix probe paths, increase memory limit, missing ConfigMap/Secret.
- Communicate status to stakeholders during the incident.

**Follow-up:** What causes "another operation is in progress" in Helm? — A previous release is stuck in a pending state; check `helm history` and roll back to the last deployed revision to clear it.

---

### Q50. Design an end-to-end secure CI/CD pipeline for a microservice in a regulated bank.
**Answer (say this, 30–60 sec):** I would start with trunk-based development and protected main branch with required reviews and status checks. On every PR: build, unit tests, SonarQube quality gate, SAST, dependency and secret scanning. After merge: build the image once, scan it, generate an SBOM, sign the image and attach provenance, and push to Harbor with immutable tags. Deployment uses Helm, ideally through GitOps, promoting the same digest from dev to QA to production, with automated tests at each stage and a production approval linked to a change ticket. Secrets come from Vault, cloud access uses OIDC or short-lived credentials, and the cluster admission controller only allows signed images. Rollback is standard and tested.

**Key points / details:**
- Source: branch protection, CODEOWNERS, signed commits (optional), pre-commit secret scanning.
- CI: build + unit tests → SAST/SCA/IaC scan → quality gate → image build (rootless) → Trivy scan → Syft SBOM → cosign sign + attest.
- Artifact: Nexus for libraries, Harbor for images and Helm charts; retention and immutability rules.
- CD: Helm `--atomic`, canary or blue-green for critical services, smoke tests, DB migrations with Liquibase/Flyway expand-contract.
- Controls: segregation of duties, audit trail, evidence stored per release, Kyverno/Gatekeeper policies.
- Observability: DORA metrics, alerts tied to automatic rollback.
- Target SLSA Build Level 2–3 for supply-chain maturity.

**Follow-up:** How would you prove to auditors that production runs only approved code? — Show that only signed images from our pipeline can be admitted to the cluster, and link each image digest to its commit, approvals, test evidence, and change ticket.
