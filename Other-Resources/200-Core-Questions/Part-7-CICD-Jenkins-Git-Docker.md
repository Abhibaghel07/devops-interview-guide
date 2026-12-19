# Part 7 — CI/CD, Jenkins, Git & Docker (Q151–Q175)

How to use this part: say the short answer first, then stop and let the interviewer pull more.
Use the detailed section only when they ask "how" or "why". Keep the snippets in your head as talking points, not as things to recite.
Q151, Q154, Q156 and Q158 are your strongest stories — practise them aloud twice.
Anything in [brackets] is a placeholder: fill it with your real detail or leave it out.

---

### Q151. Walk me through your CI/CD pipeline end to end.

**Short answer (say this first, ~20–30 sec):**
A developer pushes code to Bitbucket, a webhook triggers Jenkins, and the pipeline builds, tests, runs SonarQube, builds the Docker image, scans it and pushes it to the registry. The same image is then promoted through dev, QA and prod using Helm, with an approval gate before prod. Everything is driven by shared libraries, so every team gets the same steps.

**Detailed explanation (how to explain it to the interviewer):**
I explain it as stages, and for each stage I say why it exists:
- **Trigger:** Bitbucket webhook on push or pull request. PR builds run build + tests + scan only; merges to main run the full pipeline.
- **Build and unit test:** Maven/Gradle build inside an ephemeral Kubernetes agent pod. Tests must pass.
- **Code quality:** SonarQube analysis, then `waitForQualityGate` — if the gate fails, the build fails.
- **Package:** JAR goes to Nexus; Docker image built with BuildKit and tagged with version + git SHA.
- **Scan:** Trivy scans the image; HIGH/CRITICAL with a fix available fails the build.
- **Deploy:** `helm upgrade --install --atomic` to dev automatically, then QA, then prod after manual approval with a change ticket.
- **Verify:** smoke tests and health checks; if they fail, Helm rollback.

```groovy
stage('Quality Gate') {
  steps {
    timeout(time: 10, unit: 'MINUTES') {
      waitForQualityGate abortPipeline: true
    }
  }
}
```

The key principles: **build once, promote the same artifact**, secrets come from Vault at runtime, and nothing deploys to prod without an approval and an audit trail.

**Likely follow-ups:**
- *Is it push or pull deployment?* Push — Jenkins runs `helm upgrade`. I know GitOps (Argo CD) is the pull alternative and gives drift detection; I'd consider it for the next step.
- *How do you stop a bad image reaching prod?* Quality gate, image scan, smoke tests in lower environments, and a manual approval with a change ticket.

---

### Q152. Jenkins architecture — controller and agents; scaling with Kubernetes/ephemeral agents; high availability and backup.

**Short answer (say this first, ~20–30 sec):**
Jenkins has a controller that holds configuration, schedules jobs and serves the UI, and agents that actually run the builds. For scaling, we use the Kubernetes plugin so each build gets a fresh pod as an agent and it is deleted after the build. Jenkins open source has no active-active HA, so we protect the controller with persistent storage, backups and configuration as code.

**Detailed explanation (how to explain it to the interviewer):**
- **Controller:** stores job config, credentials, build history in `JENKINS_HOME`. It should run **zero executors** — builds on the controller are a security and stability risk.
- **Agents:** connect over inbound (WebSocket/JNLP) or SSH. They can be static VMs or dynamic pods.
- **Kubernetes agents:** the Kubernetes plugin creates a pod per build using a pod template. Each stage can use a different container (maven, docker/kaniko, helm).

```groovy
pipeline {
  agent {
    kubernetes {
      yaml '''
        apiVersion: v1
        kind: Pod
        spec:
          containers:
          - name: maven
            image: maven:3.9-eclipse-temurin-21
            command: ["sleep"]
            args: ["infinity"]
      '''
    }
  }
  stages {
    stage('Build') {
      steps { container('maven') { sh 'mvn -B package' } }
    }
  }
}
```

- **Why ephemeral agents:** clean environment every time, no "works on agent 3" problems, scales to zero, and cluster autoscaler adds nodes when there are many builds.
- **HA:** run the controller as a StatefulSet (or a single VM) with `JENKINS_HOME` on a persistent volume (EBS/EFS). If the pod dies, Kubernetes restarts it and it re-attaches the volume — that is "fast recovery", not true HA. CloudBees offers HA as a paid option.
- **Backup and DR:** JCasC (Configuration as Code) YAML in Git, jobs created by Job DSL or multibranch from Git, plugin list pinned in `plugins.txt`, plus scheduled volume snapshots of `JENKINS_HOME`. So I can rebuild the controller from Git in minutes.

**Likely follow-ups:**
- *How do you build Docker images inside a Kubernetes agent?* Avoid mounting the Docker socket; use Kaniko, BuildKit rootless, or Buildah instead.
- *How do you upgrade Jenkins safely?* Test the new version and plugins on a staging controller built from the same JCasC, take a snapshot, then upgrade prod.

---

### Q153. Declarative vs scripted pipelines; structure of a Jenkinsfile (agent, stages, when, post, options, parameters, parallel).

**Short answer (say this first, ~20–30 sec):**
Declarative is a structured, opinionated syntax starting with `pipeline { }` — easy to read, validated before it runs, and good for most teams. Scripted starts with `node { }` and is full Groovy — very flexible but harder to maintain. I use declarative in Jenkinsfiles and put complex Groovy logic in shared libraries.

**Detailed explanation (how to explain it to the interviewer):**
Main declarative blocks:
- `agent` — where it runs (`any`, `none`, label, kubernetes).
- `options` — timeout, `buildDiscarder`, `disableConcurrentBuilds`, `timestamps`.
- `parameters` — user inputs like environment or version.
- `environment` — env vars and `credentials()` bindings.
- `stages` / `stage` / `steps` — the actual work.
- `when` — conditional stages (branch, expression, environment).
- `parallel` — run independent stages at the same time.
- `post` — `always`, `success`, `failure`, `cleanup` for notifications and cleanup.

```groovy
pipeline {
  agent none
  options {
    timeout(time: 30, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '20'))
    disableConcurrentBuilds()
  }
  parameters {
    choice(name: 'ENV', choices: ['dev', 'qa', 'prod'], description: 'Target env')
  }
  stages {
    stage('Test') {
      parallel {
        stage('Unit')        { agent { label 'java' } steps { sh 'mvn -B test' } }
        stage('Static scan') { agent { label 'java' } steps { sh 'mvn -B spotbugs:check' } }
      }
    }
    stage('Deploy prod') {
      when { allOf { branch 'main'; expression { params.ENV == 'prod' } } }
      steps {
        input message: 'Approve prod deploy?', submitter: 'release-managers'
        echo 'deploying...'
      }
    }
  }
  post {
    failure { echo 'notify team' }
  }
}
```

Why declarative wins for teams: syntax is checked before execution, restart from a stage is supported, and Blue Ocean / stage view render it nicely. When I need loops or dynamic stages, I use a `script { }` block or, better, move that logic into a shared library step.

**Likely follow-ups:**
- *Where should `input` run?* Outside an agent (with `agent none` at that stage), so you don't hold an executor or pod while waiting for approval.
- *How do you validate a Jenkinsfile?* The declarative linter (`jenkins-cli declarative-linter` or the REST endpoint) and a replay on a test branch.

---

### Q154. Jenkins shared libraries — what they are (vars/, src/, resources/), how you versioned them, and your impact story.

**Short answer (say this first, ~20–30 sec):**
A shared library is a Git repo of reusable Groovy code that all Jenkinsfiles can load, so pipeline logic lives in one place.

**Detailed explanation (how to explain it to the interviewer):**
Structure:
- `vars/` — global steps. `vars/deployApp.groovy` with a `call()` method becomes the step `deployApp(...)`.
- `src/` — normal Groovy classes in packages (e.g. `org/company/Docker.groovy`) for helpers and logic.
- `resources/` — static files like templates or scripts, read with `libraryResource`.

```groovy
// vars/deployApp.groovy
def call(Map cfg) {
  container('helm') {
    sh """
      helm upgrade --install ${cfg.release} ${cfg.chart} \
        --namespace ${cfg.namespace} \
        --set image.tag=${cfg.tag} \
        --atomic --timeout 5m
    """
  }
}
```

```groovy
// Jenkinsfile in an app repo
@Library('devops-lib@v2.3.0') _
standardPipeline(appName: 'payments', language: 'java')
```

Versioning and safety:
- Library repo uses **semantic version tags**. Teams pin a version (`@v2.3.0`); the global default points to a stable tag, never a moving `main` for prod.
- Changes go through PR review and are tested on a sandbox job before tagging.
- Breaking changes get a major version, and we keep the old version available while teams migrate.
- "Trusted" global libraries run outside the Groovy sandbox, so access to the library repo is restricted.

Impact story (STAR): teams copied and changed pipeline code, so fixes had to be done in many places and deployments behaved differently. I designed common steps — build, scan, push, Helm deploy, rollback — and an opinionated `standardPipeline`.

**Likely follow-ups:**
- *How do you test a shared library?* Unit tests with JenkinsPipelineUnit for Groovy logic, plus a test job that loads a branch version with `@Library('devops-lib@feature-x')`.
- *How did you get teams to adopt it?* Made the default path easier — a 5-line Jenkinsfile, docs, and migrating the first few services myself.

---

### Q155. How do you secure Jenkins and manage credentials (credentials plugin, Vault, RBAC, no builds on controller, IAM roles/OIDC)?

**Short answer (say this first, ~20–30 sec):**
I secure Jenkins in layers: SSO login with role-based access, no builds on the controller, plugins kept updated, and secrets never stored in Jenkinsfiles. Secrets come from the credentials store or HashiCorp Vault and are injected only at runtime and masked in logs. For cloud access I prefer IAM roles or OIDC over long-lived access keys.

**Detailed explanation (how to explain it to the interviewer):**
- **Authentication and RBAC:** LDAP/SSO; Role-Based Strategy or folder-based permissions so a team can only see and run its own jobs. Only admins manage credentials and plugins.
- **Controller hardening:** 0 executors on the controller, agent-to-controller security on, CSRF protection on, script approval reviewed, Jenkins behind HTTPS and not exposed to the internet.
- **Plugins:** minimal set, pinned, updated regularly — most Jenkins CVEs are in plugins.
- **Credentials:** use folder-scoped credentials, bind with `withCredentials`, never `echo` them.

```groovy
withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                 usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
  sh 'mvn -B deploy -s settings.xml'   // single quotes: Groovy does not interpolate the secret
}
```

- **Vault:** Jenkins authenticates with AppRole (or Kubernetes auth) and reads secrets per run; short-lived tokens, policies per team, audit log in Vault.

```groovy
withVault(vaultSecrets: [[path: 'secret/payments/db',
          secretValues: [[envVar: 'DB_PASS', vaultKey: 'password']]]]) {
  sh './run-migration.sh'
}
```

- **Cloud access:** agents on EKS use IRSA / EKS Pod Identity; GitHub Actions or other CI use OIDC federation to assume an IAM role. No static AWS keys.
- **Supply chain:** pin agent images, scan them, and don't let PR builds from forks access secrets.

**Likely follow-ups:**
- *Why single quotes in `sh`?* With double quotes Groovy interpolates the secret into the command string, which can leak it; single quotes let the shell read the env var.
- *How do you rotate a leaked Jenkins credential?* Rotate at the source (Vault/Nexus), update the credential, check audit logs for misuse.

---

### Q156. Build once, promote everywhere — artifact versioning and image tagging strategy (semver, git SHA, immutable tags, digests).

**Short answer (say this first, ~20–30 sec):**
We build the artifact and image only once, and the exact same image moves from dev to QA to prod — only configuration changes per environment. Images are tagged with a semantic version plus the git SHA, tags are immutable in the registry, and for prod we can pin by digest. This guarantees that what we tested is exactly what we release.

**Detailed explanation (how to explain it to the interviewer):**
- **Why:** rebuilding per environment can pull different dependencies or base images, so prod would run something never tested.
- **Tag format:** `payments:1.8.0-a1b2c3d` — semver for humans, SHA for traceability back to the commit.
- **Avoid `latest`:** it is mutable, you can't tell what is running, and rollback is unclear.
- **Immutable tags:** enable tag immutability in Harbor/ECR so a tag can never be overwritten.
- **Digests:** `payments@sha256:...` is content-addressed; the strongest guarantee. Signing (cosign) is done on the digest.
- **Config separation:** environment values come from Helm values files, ConfigMaps and Vault — not baked into the image.
- **Promotion:** either deploy the same tag to the next environment, or copy/retag into a "prod" repository after approval.

```bash
GIT_SHA=$(git rev-parse --short HEAD)
VERSION=1.8.0
IMAGE=harbor.example.com/payments/api:${VERSION}-${GIT_SHA}
docker buildx build -t "$IMAGE" --push .
# promote: same image, different values file
helm upgrade --install api ./chart -f values-prod.yaml --set image.tag=${VERSION}-${GIT_SHA}
```

- Add OCI labels (`org.opencontainers.image.revision`, `source`) so anyone can trace an image to its commit and build.

**Likely follow-ups:**
- *Where does the semver come from?* From a git tag or the release pipeline (e.g. conventional commits / release plugin); the SHA is always appended.
- *How do you know what runs in prod?* `kubectl get deploy -o jsonpath` for the image, which maps to the git SHA and the build number via labels.

---

### Q157. Deployment strategies — rolling, blue-green, canary, recreate, feature flags — trade-offs.

**Short answer (say this first, ~20–30 sec):**
Rolling replaces pods gradually and is the Kubernetes default. Blue-green runs two full environments and switches traffic at once, so rollback is instant but costs double. Canary sends a small percentage of traffic to the new version and increases it based on metrics. Recreate stops everything first, so it has downtime. Feature flags separate deploying code from releasing a feature.

**Detailed explanation (how to explain it to the interviewer):**
- **Recreate:** kill old, start new. Simple, has downtime. Use when two versions cannot run together (e.g. incompatible DB schema or a singleton).
- **Rolling update:** controlled by `maxSurge` and `maxUnavailable`; needs good readiness probes. No extra cost, but both versions serve traffic for a while and rollback is another rollout.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 0
```

- **Blue-green:** deploy green next to blue, test it, then switch the Service selector or load balancer. Instant rollback by switching back. Costs double capacity; database must work with both.
- **Canary:** 5% → 25% → 100% with checks on error rate and latency. Lowest risk for real users, but needs traffic splitting (Ingress/service mesh/ALB weights) and good metrics. Argo Rollouts or Flagger automate the analysis and auto-rollback.
- **Feature flags:** code goes to prod switched off and is turned on for some users. Fast to disable, but flags need cleanup or they become tech debt.

How I choose: rolling for most stateless services; canary for high-traffic, customer-facing services; blue-green when we need instant rollback and can afford capacity; recreate only when versions can't co-exist.

**Likely follow-ups:**
- *What makes rolling updates safe?* Readiness probes, `maxUnavailable: 0`, PodDisruptionBudgets, and graceful shutdown (preStop + SIGTERM handling).
- *How does canary auto-rollback?* Argo Rollouts runs an AnalysisTemplate against Prometheus; if error rate crosses the threshold it aborts and shifts traffic back.

---

### Q158. How do you roll back a failed deployment (application and database)?

**Short answer (say this first, ~20–30 sec):**
For the application, I redeploy the previous known-good image — with Helm that is `helm rollback`, or `--atomic` does it automatically if the rollout fails. For the database, I prefer roll-forward: migrations are backward compatible, so the old app version still works with the new schema. Rollback scripts and backups are a last resort.

**Detailed explanation (how to explain it to the interviewer):**
Application:
- `helm upgrade --install --atomic --timeout 5m` — if pods don't become ready, Helm rolls back by itself.
- Manual: `helm history api -n payments` then `helm rollback api <revision> -n payments`.
- Plain Kubernetes: `kubectl rollout undo deployment/api`.
- Because we build once and use immutable tags, the previous image is still in the registry, so rollback is fast and safe.
- Our shared library has a rollback stage/job, so on-call can roll back with one click and the same audit trail.

```bash
helm history api -n payments
helm rollback api 41 -n payments --wait
kubectl rollout status deploy/api -n payments
```

Database:
- Schema changes follow **expand-contract**: add new columns/tables first (old app still works), deploy app, remove old columns in a later release.
- Then app rollback does not need a DB rollback at all.
- Liquibase supports `rollback` tags and changesets with rollback blocks; Flyway Community is forward-only, so you write a new "undo" migration.
- Destructive changes (drop column, data transforms) need a backup or snapshot before running.

Decision rule: if it's code, roll back fast. If data has already been written in a new format, roll forward with a fix instead of forcing a rollback that loses data.

**Likely follow-ups:**
- *Rollback or fix forward?* Rollback when impact is high and the cause is unclear; fix forward when the fix is small and a rollback would be risky for data.
- *What about config/secret changes?* Keep them versioned (Helm values in Git, Vault versioned KV) so they roll back with the release.

---

### Q159. Quality gates — unit tests, SonarQube, SAST/SCA/DAST, image scanning, policy checks — what fails the build?

**Short answer (say this first, ~20–30 sec):**
Quality gates are automatic checks that stop a bad change from moving forward. In our pipeline the build fails on failing unit tests, a failed SonarQube quality gate, critical vulnerabilities with a fix available, and policy violations like running as root. We keep the gates strict on new code so teams are not blocked by old debt.

**Detailed explanation (how to explain it to the interviewer):**
- **Unit tests:** any failure fails the build; coverage threshold on new code (e.g. [80]%).
- **SonarQube (SAST + code quality):** quality gate on *new code* — no new bugs or vulnerabilities, coverage and duplication limits. `waitForQualityGate abortPipeline: true`.
- **SCA (dependencies):** OWASP Dependency-Check, Snyk or Trivy fs — fail on critical CVEs in libraries.
- **Secrets scanning:** gitleaks in PR builds — any secret fails the build.
- **Image scanning:** Trivy on the built image.

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
  harbor.example.com/payments/api:1.8.0-a1b2c3d
```

- **IaC / manifest checks:** Checkov or tfsec for Terraform; kubeconform and Conftest/OPA for Kubernetes manifests (no `latest`, resource limits set, `runAsNonRoot`).
- **DAST:** OWASP ZAP baseline against the QA environment — usually reported, and blocking only for high findings, because it's slower.
- **Admission policy:** Kyverno or OPA Gatekeeper in the cluster as the last gate — even if someone bypasses the pipeline.

What fails vs warns:
- Fail: test failures, quality gate failed, secrets found, CRITICAL CVEs with a fix, policy violations.
- Warn: MEDIUM CVEs, unfixed CVEs, DAST mediums — tracked as tickets with an SLA.
- Exceptions: a time-boxed `.trivyignore` entry with a ticket number, reviewed by security.

**Likely follow-ups:**
- *Teams complain the gate blocks them — what do you do?* Gate on new code only, use `--ignore-unfixed`, and allow documented, time-limited exceptions.
- *Where is the best place for each check?* Fast checks (lint, secrets, unit tests) on PR; heavier ones (DAST, full scans) on main or nightly.

---

### Q160. Git branching strategies — GitFlow vs trunk-based development vs release branches.

**Short answer (say this first, ~20–30 sec):**
GitFlow uses long-lived develop and main branches plus feature, release and hotfix branches — good for scheduled releases but heavy and merge-prone. Trunk-based development means everyone merges small changes to main often, behind feature flags, which fits CI/CD best. Release branches are a middle ground: cut a branch from main for each release and only cherry-pick fixes to it.

**Detailed explanation (how to explain it to the interviewer):**
- **GitFlow:**
  - `main` (prod), `develop` (integration), `feature/*`, `release/*`, `hotfix/*`.
  - Good for: versioned products, slow regulated release cycles.
  - Problems: long-lived branches → big painful merges, slower feedback, not real CI.
- **Trunk-based:**
  - Short-lived feature branches (hours to 1–2 days), PR into `main`, main is always releasable.
  - Needs: strong automated tests, feature flags for unfinished work, fast pipelines.
  - Best for: microservices deploying many times a day. DORA research links it to higher delivery performance.
- **Release branches (GitHub flow + release):**
  - Develop on main; at release time create `release/1.8`; bug fixes go to main first, then cherry-pick to the release branch.
  - Good for supporting more than one version in prod.

Pipeline mapping I use:
- PR branch → build, test, scan (no deploy, or ephemeral env).
- main → build once, deploy to dev/QA automatically.
- Tag `v1.8.0` → promote to prod with approval.
- Branch protection: required reviews, required green build, no force push to main.

**Likely follow-ups:**
- *How do you ship incomplete features with trunk-based?* Feature flags — code is deployed but switched off until ready.
- *Hotfix in trunk-based?* Fix on main and deploy forward; if a release branch exists, cherry-pick the fix into it.

---

### Q161. git merge vs rebase; cherry-pick; revert vs reset — when to use each.

**Short answer (say this first, ~20–30 sec):**
Merge joins two branches and keeps the full history with a merge commit; rebase replays my commits on top of another branch to give a clean linear history. Cherry-pick copies a single commit to another branch. Revert creates a new commit that undoes a change and is safe on shared branches; reset moves the branch pointer and rewrites history, so I only use it locally.

**Detailed explanation (how to explain it to the interviewer):**
- **Merge:** safe, non-destructive, true history. Downside: noisy history with many merge commits.
- **Rebase:** clean linear history and easier `git bisect`. Golden rule: **never rebase commits that others have already pulled** (shared branches), because it rewrites commit IDs.

```bash
# update my feature branch with latest main
git fetch origin
git rebase origin/main
git push --force-with-lease     # only on my own feature branch
```

- **Interactive rebase:** `git rebase -i HEAD~5` to squash/fixup commits before a PR.
- **Cherry-pick:** move a hotfix from main to a release branch.

```bash
git checkout release/1.8
git cherry-pick -x 4f2a9c1     # -x records the original commit in the message
```

- **Revert:** for a bad commit already on main — history stays intact, the pipeline deploys the "undo".

```bash
git revert 4f2a9c1             # for a merge commit: git revert -m 1 <sha>
```

- **Reset:**
  - `--soft` — move HEAD, keep changes staged.
  - `--mixed` (default) — keep changes unstaged.
  - `--hard` — throw away changes. Dangerous.
  - Use on local, unpushed work only. If I lose something, `git reflog` can find it.

**Likely follow-ups:**
- *Why `--force-with-lease` instead of `--force`?* It refuses to overwrite the remote if someone else pushed in the meantime.
- *Merge vs squash merge?* Squash gives one commit per PR on main — clean and easy to revert as a unit.

---

### Q162. Someone pushed a bad commit (or a secret) to main — what do you do?

**Short answer (say this first, ~20–30 sec):**
For a bad commit, I don't rewrite main — I use `git revert` so history stays clean and the pipeline deploys the fix, or I roll back the deployment first if prod is affected. For a secret, the first step is to rotate or revoke it immediately, because once pushed it must be treated as leaked. Cleaning history is second, and then I add prevention like secret scanning.

**Detailed explanation (how to explain it to the interviewer):**
Bad code commit:
1. If prod is impacted: roll back the deployment first (`helm rollback`) — restore service, then fix.
2. `git revert <sha>` via a PR, pipeline runs, deploy.
3. Avoid `reset` + force-push on main: it breaks everyone's clones and bypasses review.
4. RCA: why did tests and review not catch it? Add a test or a gate.

Leaked secret:
1. **Rotate/revoke now** — in Vault, AWS IAM, database, etc. Removing it from Git does not help if it was already cloned, cached, or scanned by bots.
2. **Check for misuse:** CloudTrail, Vault audit logs, access logs for the time window.
3. **Clean history** (coordinated with the team, branch protection temporarily lifted by admins):

```bash
# git-filter-repo is the recommended tool (BFG is an alternative)
git filter-repo --replace-text secrets.txt   # lines like: AKIA...==>***REMOVED***
git push --force --all && git push --force --tags
```

   Everyone must re-clone; ask the Git host to purge cached views/PR refs if needed.
4. **Prevent:** pre-commit hook with gitleaks, server-side secret scanning (Bitbucket/GitHub push protection), pipeline secret scan, and move secrets to Vault so they're never in code.

**Likely follow-ups:**
- *Is deleting the file in a new commit enough?* No — the secret is still in history; and even after rewriting, it must be rotated.
- *How do you stop force-pushes to main?* Branch protection/permissions: no force push, no deletion, PR with required approvals and green build.

---

### Q163. The pipeline is slow — how do you speed it up?

**Short answer (say this first, ~20–30 sec):**
First I measure — I look at stage timings to find where the time really goes instead of guessing. Then the usual wins are caching dependencies and Docker layers, running independent stages in parallel, using faster or pre-warmed agents, and only running heavy jobs when they're needed. The goal is fast feedback on PRs, ideally under [10] minutes.

**Detailed explanation (how to explain it to the interviewer):**
- **Measure:** stage view / pipeline timing, agent queue time vs execution time. Often the slow part is waiting for an agent, not the build.
- **Dependency cache:** Nexus as a proxy for Maven/npm/pip so downloads are local; a persistent cache volume (e.g. `~/.m2`) for Kubernetes agent pods.
- **Docker layer cache:** order the Dockerfile so dependencies are copied before source; use BuildKit cache mounts and a registry cache.

```bash
docker buildx build \
  --cache-from type=registry,ref=harbor.example.com/cache/api:buildcache \
  --cache-to   type=registry,ref=harbor.example.com/cache/api:buildcache,mode=max \
  -t harbor.example.com/payments/api:1.8.0-a1b2c3d --push .
```

- **Parallelism:** run unit tests, Sonar and SCA in `parallel`; split big test suites across agents.
- **Do less:** skip stages with `when { changeset 'service-a/**' }` in monorepos; DAST and full regression nightly, not on every PR.
- **Agents:** right-size pod CPU/memory requests (Maven and tests are CPU-hungry); keep base images pre-pulled; keep a few warm agents for peak hours.
- **Git:** shallow clone and no tags (`depth: 1`) for big repos.
- **Avoid waste:** `disableConcurrentBuilds(abortPrevious: true)` so new pushes cancel old runs on the same branch.
- **Fail fast:** cheap checks (lint, compile, unit tests) first.

**Likely follow-ups:**
- *Builds wait in the queue — fix?* Check agent capacity and pod scheduling (cluster autoscaler, node pool size, container cap in the cloud config).
- *Tests are flaky and cause reruns?* Track flaky tests, quarantine them with an owner, and fix — don't add blind retries everywhere.

---

### Q164. Docker basics — image vs container, layers, and how containers work under the hood (namespaces, cgroups, union filesystem).

**Short answer (say this first, ~20–30 sec):**
An image is a read-only template made of layers; a container is a running instance of that image with a thin writable layer on top. Containers are just Linux processes that use namespaces for isolation and cgroups for resource limits, with a union filesystem like OverlayFS to stack the layers. They share the host kernel, which is why they're lighter than VMs.

**Detailed explanation (how to explain it to the interviewer):**
- **Image layers:** each Dockerfile instruction that changes files (`RUN`, `COPY`, `ADD`) creates a layer. Layers are content-addressed and shared between images, so pulls and storage are efficient.
- **Container:** image layers (read-only) + one writable layer. Delete the container and the writable layer is gone — that's why state goes to volumes.
- **Namespaces (what a process can see):**
  - `pid` — own process tree, app is PID 1.
  - `net` — own network stack and IP.
  - `mnt` — own filesystem view.
  - `uts` — own hostname; `ipc` — own shared memory; `user` — UID mapping (rootless).
  - `cgroup` — own view of cgroups.
- **cgroups (what a process can use):** CPU, memory, PIDs, I/O limits. If memory limit is exceeded, the kernel OOM-kills the process (exit code 137). Modern systems use cgroup v2.
- **OverlayFS:** lower dirs (image layers) + upper dir (writable) merged into one view; copy-on-write when a file is modified.
- **Runtime chain:** Docker CLI → dockerd → containerd → runc (OCI runtime) which sets up namespaces and cgroups and starts the process. Kubernetes uses containerd directly through CRI.

```bash
docker image history myapp:1.0        # see layers and sizes
docker inspect --format '{{.State.Pid}}' web
lsns -p <pid>                          # namespaces of that process
```

- **Security note:** shared kernel means a kernel exploit can escape; that's why we run non-root, drop capabilities, and use seccomp.

**Likely follow-ups:**
- *Container vs VM?* VM virtualises hardware and runs its own kernel; a container shares the host kernel — faster start, less overhead, weaker isolation.
- *Is Docker needed for Kubernetes?* No — dockershim was removed in 1.24; Kubernetes uses containerd/CRI-O, and Docker-built images work because they are OCI images.

---

### Q165. Dockerfile best practices and multi-stage builds (with an example for a Java app).

**Short answer (say this first, ~20–30 sec):**
A multi-stage build uses one stage with the full JDK and Maven to compile, and a second, small runtime stage that only copies the final JAR. So the build tools never reach production, the image is smaller and has fewer vulnerabilities. Other best practices are a pinned small base image, good layer ordering for caching, a non-root user, and a `.dockerignore`.

**Detailed explanation (how to explain it to the interviewer):**

```dockerfile
# syntax=docker/dockerfile:1
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 mvn -B dependency:go-offline
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 mvn -B package -DskipTests

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
RUN groupadd -r app && useradd -r -g app -u 10001 app
COPY --from=build --chown=app:app /src/target/app.jar app.jar
USER 10001
EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0"
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

Why each part:
- **`COPY pom.xml` before `src`:** dependencies are cached as long as the pom doesn't change — code changes rebuild fast.
- **BuildKit cache mount:** Maven repo cached between builds without ending up in the image.
- **JRE runtime stage:** no Maven, no JDK, no source code in the final image.
- **Non-root numeric UID:** works with Kubernetes `runAsNonRoot` and OpenShift's random UIDs (also make app dirs group-writable for group 0 on OpenShift).
- **`MaxRAMPercentage`:** JVM sizes heap from the container memory limit.
- **Exec-form ENTRYPOINT:** Java is PID 1 and receives SIGTERM.

Other practices:
- Pin versions (or digests) of base images; rebuild regularly for patches.
- `.dockerignore` for `.git`, `target/`, secrets, IDE files.
- Combine `apt-get update && install && rm -rf /var/lib/apt/lists/*` in one `RUN`.
- Never put secrets in `ARG`/`ENV`; use `RUN --mount=type=secret`.
- One process per container; add a `HEALTHCHECK` for Compose (Kubernetes uses probes instead).

**Likely follow-ups:**
- *Can you go smaller?* Use a distroless Java image or jlink a custom JRE; layered JARs (Spring Boot) improve caching further.
- *Why skip tests in the Docker build?* Tests run in an earlier pipeline stage with reports; the Docker build only packages.

---

### Q166. CMD vs ENTRYPOINT, COPY vs ADD, ARG vs ENV, exec vs shell form (and why PID 1/signal handling matters).

**Short answer (say this first, ~20–30 sec):**
ENTRYPOINT sets the main executable, and CMD gives default arguments that are easy to override. COPY just copies local files, while ADD can also extract tar files and fetch URLs, so I use COPY unless I need those. ARG exists only at build time and ENV also exists at runtime. I always use exec form so my app is PID 1 and receives SIGTERM for a clean shutdown.

**Detailed explanation (how to explain it to the interviewer):**
- **ENTRYPOINT + CMD together:**

```dockerfile
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
CMD ["--server.port=8080"]
# docker run img --server.port=9090  -> replaces only CMD
```

  In Kubernetes, `command` overrides ENTRYPOINT and `args` overrides CMD.
- **COPY vs ADD:** COPY is explicit and predictable. ADD auto-extracts local tar archives and can download URLs — surprising behaviour and no checksum by default. Use COPY; use `curl` + checksum (or `ADD --checksum`) when downloading.
- **ARG vs ENV:**
  - `ARG VERSION` — build-time only, set with `--build-arg`; but values are visible in image history, so never use for secrets.
  - `ENV APP_ENV=prod` — persists into the running container.
- **Exec vs shell form:**
  - Exec: `["java","-jar","app.jar"]` — runs directly as PID 1.
  - Shell: `java -jar app.jar` — runs as `/bin/sh -c ...`; the shell is PID 1 and usually does **not** forward SIGTERM.
- **Why PID 1 matters:** on `docker stop` or pod termination, SIGTERM goes to PID 1. If the app doesn't get it, it is killed with SIGKILL after the grace period (10s in Docker, 30s in Kubernetes) — no graceful shutdown, dropped requests, unflushed data. PID 1 also must reap zombie processes.
- **Fixes:**
  - Exec form, or `exec "$@"` at the end of an entrypoint script.
  - `docker run --init` or `tini` as init when the app spawns child processes.

```sh
#!/bin/sh
# entrypoint.sh
set -e
export DB_URL="jdbc:postgresql://${DB_HOST}:5432/app"
exec java -jar /app/app.jar "$@"
```

**Likely follow-ups:**
- *How do you pass secrets at build time?* `RUN --mount=type=secret,id=npmrc` with `docker build --secret id=npmrc,src=.npmrc` — not stored in any layer.
- *Exit code 137 vs 143?* 143 = SIGTERM (graceful stop); 137 = SIGKILL (OOM kill or grace period expired).

---

### Q167. Docker networking modes (bridge, host, none, overlay) and container-to-container communication.

**Short answer (say this first, ~20–30 sec):**
Bridge is the default — containers get a private IP on a virtual bridge and you publish ports to reach them from outside. Host mode shares the host's network stack, so no isolation and no port mapping. None has no network at all. Overlay connects containers across multiple hosts, mainly in Swarm. For container-to-container traffic, I put them on the same user-defined bridge network and use the container name as DNS.

**Detailed explanation (how to explain it to the interviewer):**
- **Default bridge (`docker0`):** containers get IPs like `172.17.x.x`, NAT to the outside, `-p 8080:80` publishes a port. No DNS by container name on the default bridge.
- **User-defined bridge:** built-in DNS — containers resolve each other by name; better isolation between app groups.

```bash
docker network create appnet
docker run -d --name db  --network appnet -e POSTGRES_PASSWORD=dev postgres:16
docker run -d --name api --network appnet -p 8080:8080 myapi:1.0
# inside api: jdbc:postgresql://db:5432/postgres
```

- **Host:** container uses the host's interfaces directly; best performance, but port conflicts and no network isolation. Useful for some monitoring agents.
- **None:** only loopback — for batch jobs that must not have network access.
- **Overlay:** VXLAN network across Docker hosts (Swarm). In Kubernetes, the CNI plugin (Calico, Cilium, AWS VPC CNI) does this job instead.
- **Macvlan/ipvlan:** container gets an IP on the physical LAN — for legacy apps that need it.
- **Container-to-container in the same pod (Kubernetes):** containers share one network namespace, so they talk over `localhost`.

Common gotchas:
- Inside a container, `localhost` is the container itself, not the host. Use the service name, or `host.docker.internal` on Docker Desktop.
- Published ports bypass some host firewall (ufw) rules because Docker writes iptables rules directly.
- Bind to `0.0.0.0` inside the container, not `127.0.0.1`, or the published port won't work.

**Likely follow-ups:**
- *App works in the container but not from the host?* Check the app listens on `0.0.0.0`, the port is published, and the right host port is used (`docker port <name>`).
- *How does Kubernetes networking differ?* Every pod gets its own routable IP, no NAT between pods, and Services give stable DNS names and load balancing.

---

### Q168. Docker volumes vs bind mounts vs tmpfs.

**Short answer (say this first, ~20–30 sec):**
Volumes are managed by Docker, stored under Docker's own directory, and are the recommended way to persist data. Bind mounts map a specific host path into the container — great for local development, but tied to the host's file layout. tmpfs mounts live only in memory and disappear when the container stops, good for temporary or sensitive files.

**Detailed explanation (how to explain it to the interviewer):**
- **Volumes:**
  - `docker volume create pgdata`, stored in `/var/lib/docker/volumes/`.
  - Portable, easy to back up, work with volume drivers (NFS, cloud storage), and don't depend on host paths.
  - Use for databases and any app state.
- **Bind mounts:**
  - Any host path, e.g. source code for hot reload in development.
  - Risks: host-dependent, permission/UID mismatches, and mounting sensitive paths (like `/var/run/docker.sock`) gives root-level control of the host.
- **tmpfs:**
  - In RAM only, never written to disk; good for scratch files, caches, secrets at runtime.
  - Lost on stop; limited by memory.

```bash
docker run -d -v pgdata:/var/lib/postgresql/data postgres:16          # named volume
docker run -d --mount type=bind,src="$(pwd)"/src,dst=/app/src,readonly myapp:dev
docker run -d --read-only --tmpfs /tmp:rw,size=64m myapp:1.0          # read-only root + tmpfs
```

- **Prefer `--mount` syntax:** more explicit than `-v`, and it errors if a bind source doesn't exist instead of silently creating a directory.
- **Pattern for hardening:** `--read-only` root filesystem + tmpfs for `/tmp` + a volume only where the app must write.
- **Kubernetes mapping:** volume ≈ PersistentVolumeClaim, bind mount ≈ `hostPath` (avoid in prod), tmpfs ≈ `emptyDir` with `medium: Memory`.

**Likely follow-ups:**
- *Container can't write to a mounted volume — why?* UID mismatch: container runs as a non-root UID that doesn't own the directory; fix ownership or use `fsGroup` in Kubernetes.
- *How do you back up a volume?* Run a temporary container that mounts the volume and tars it to a bind-mounted backup path, or use storage-level snapshots.

---

### Q169. How do you reduce image size and harden container images (distroless/slim, non-root, scanning, SBOM, signing)?

**Short answer (say this first, ~20–30 sec):**
I use multi-stage builds with small base images like slim or distroless, so only the app and its runtime go to production. Then I harden it: run as non-root, read-only filesystem, no shell or package manager if possible, and scan it with Trivy in the pipeline. For supply chain security I generate an SBOM and sign the image with cosign, and the cluster only accepts signed images.

**Detailed explanation (how to explain it to the interviewer):**
Reduce size:
- Multi-stage builds; copy only the artifact.
- Base image choice: `distroless` / `-slim` / `alpine` (watch musl vs glibc issues for some apps) / `scratch` for static Go binaries.
- Clean package caches in the same `RUN`; `--no-install-recommends`.
- `.dockerignore`; check layers with `docker image history` or `dive`.

Harden:
- `USER` with a numeric non-root UID; `runAsNonRoot`, `allowPrivilegeEscalation: false`, drop all capabilities, `readOnlyRootFilesystem: true` in the pod spec.
- Fewer packages = fewer CVEs; distroless has no shell, so attackers can't easily use one.
- Pin base images by digest and rebuild often for patches (Renovate/Dependabot to bump them).

Scan, SBOM, sign:

```bash
IMAGE=harbor.example.com/payments/api:1.8.0-a1b2c3d
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE"
syft "$IMAGE" -o cyclonedx-json > sbom.cdx.json          # or: trivy image --format cyclonedx
DIGEST=$(crane digest "$IMAGE")
cosign sign --yes --key cosign.key harbor.example.com/payments/api@"$DIGEST"
cosign attest --yes --key cosign.key --type cyclonedx --predicate sbom.cdx.json \
  harbor.example.com/payments/api@"$DIGEST"
```

- Sign by **digest**, not tag. Keyless signing with OIDC (Sigstore) is also an option.
- **Enforce:** Kyverno `verifyImages` or Sigstore policy-controller so only signed images from approved registries run.
- Harbor can also scan on push and block pulls of images with critical CVEs.

**Likely follow-ups:**
- *How do you debug a distroless container with no shell?* `kubectl debug -it <pod> --image=busybox --target=<container>` to attach an ephemeral debug container.
- *Why is an SBOM useful?* When a new CVE appears (like Log4Shell), you can quickly find which images contain the affected library.

---

### Q170. A container exits immediately or keeps restarting — how do you debug it?

**Short answer (say this first, ~20–30 sec):**
First I check the exit code and the logs, including the logs of the previous run. The exit code tells me a lot — 137 is usually an OOM kill, 1 is an app error, 127 is command not found. Then I check the config: entrypoint, env vars, secrets, mounts and health checks, and if needed I start the container with a shell to test by hand.

**Detailed explanation (how to explain it to the interviewer):**
Docker:

```bash
docker ps -a                                   # status and exit code
docker logs --tail 100 <container>
docker inspect <container> --format '{{.State.ExitCode}} {{.State.OOMKilled}} {{.State.Error}}'
docker run -it --entrypoint sh myapp:1.0       # override entrypoint to explore
```

Kubernetes:

```bash
kubectl get pod api-7d9f -o wide
kubectl describe pod api-7d9f                  # events, Last State, Reason, probes
kubectl logs api-7d9f --previous               # logs from the crashed run
kubectl get events --sort-by=.lastTimestamp
```

Common exit codes and causes:
- **0:** the process finished — no long-running foreground process (e.g. a service started in background, or `CMD` runs a script that ends).
- **1:** application error — bad config, missing env var, can't connect to DB.
- **126 / 127:** permission denied / command not found — wrong path, missing binary, Windows line endings in a script, wrong architecture (arm64 vs amd64 gives "exec format error").
- **137:** SIGKILL — OOMKilled (raise memory or fix JVM heap) or killed after the grace period.
- **143:** SIGTERM — stopped normally.

Kubernetes-specific causes:
- **Liveness probe too aggressive:** app is killed before it finishes starting → add a `startupProbe` or increase delays.
- Missing ConfigMap/Secret, wrong mount, PVC not bound, read-only filesystem but app writes to disk.
- Non-root user can't write to a directory.

If the image has no shell: `kubectl debug` with an ephemeral container, or copy the pod with a different command (`kubectl debug api-7d9f -it --copy-to=api-debug --container=api -- sh`).

**Likely follow-ups:**
- *What is CrashLoopBackOff?* Kubernetes restarts the failing container with an exponential back-off delay (up to 5 minutes); it's a symptom, not the cause.
- *Logs are empty — next?* Check `describe` events (image pull, mount errors, OOMKilled) and run the entrypoint manually in a debug container.

---

### Q171. Docker Compose — use cases and limitations vs Kubernetes.

**Short answer (say this first, ~20–30 sec):**
Docker Compose defines a multi-container app in one YAML file and runs it on a single host with `docker compose up`. It's great for local development, integration tests in CI, and small single-host setups. But it has no multi-node scheduling, no self-healing across hosts, no autoscaling and limited rolling updates — for production at scale I use Kubernetes.

**Detailed explanation (how to explain it to the interviewer):**
Use cases:
- Local dev: app + database + cache + mock services in one command.
- CI integration tests: start dependencies, run tests, tear down.
- Small internal tools on one VM.

```yaml
# compose.yaml  (Compose v2 — "version:" key is no longer needed)
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      DB_HOST: db
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: dev
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
volumes:
  pgdata:
```

```bash
docker compose up -d --build
docker compose logs -f api
docker compose down -v      # -v also removes volumes
```

Limitations vs Kubernetes:
- **Single host** — no scheduling across nodes, no node failure recovery.
- **Self-healing:** only `restart:` policies on the same host.
- **Scaling:** `--scale` on one host; no HPA, no load balancing across nodes.
- **Deployments:** no real rolling update, canary or rollback history.
- **Secrets/config:** basic compared to Kubernetes Secrets + Vault/External Secrets; no RBAC, no NetworkPolicies.

Notes: Compose v2 is a Docker CLI plugin (`docker compose`, not `docker-compose`). `depends_on` with `service_healthy` waits for readiness — otherwise it only waits for the container to start.

**Likely follow-ups:**
- *How do you move a Compose app to Kubernetes?* Tools like Kompose give a starting point, but I'd write a proper Helm chart with probes, resources, Secrets and Ingress.
- *Compose profiles?* `profiles:` let you start optional services (e.g. debug tools) only when asked with `--profile`.

---

### Q172. Artifact and container registries — Nexus, Harbor, ECR; retention/cleanup, replication, proxy caches.

**Short answer (say this first, ~20–30 sec):**
Nexus is a universal artifact repository — Maven, npm, PyPI, Helm and Docker — and we use it for build artifacts and as a proxy to public repos. Harbor is a container registry with scanning, RBAC, replication and signing support, and ECR is AWS's managed registry that integrates with IAM and EKS. In all of them I set up retention rules, immutable tags and proxy caches so storage and external dependencies stay under control.

**Detailed explanation (how to explain it to the interviewer):**
- **Nexus repository types:**
  - *Hosted* — our own artifacts (releases, snapshots).
  - *Proxy* — caches Maven Central, npm, PyPI: faster builds and protection from outages/rate limits.
  - *Group* — one URL combining hosted + proxy.
  - Cleanup policies + compact blob store task to actually free disk.
- **Harbor:**
  - Projects with RBAC and robot accounts for CI.
  - Built-in Trivy scanning, prevent pulling vulnerable images, tag immutability, cosign signature support.
  - Tag retention rules (e.g. keep last [20] builds per repo, keep all release tags).
  - Replication to/from other registries (e.g. on-prem ↔ ECR, DR site).
  - Proxy cache project for Docker Hub to avoid pull rate limits.
- **ECR:**
  - IAM-based auth; EKS nodes pull using the node role (or IRSA for CI).
  - Lifecycle policies, scan on push (basic or Amazon Inspector enhanced), tag immutability, cross-region/cross-account replication, pull-through cache rules.

```json
{
  "rules": [{
    "rulePriority": 1,
    "description": "Expire untagged images after 14 days",
    "selection": { "tagStatus": "untagged", "countType": "sinceImagePushed",
                   "countUnit": "days", "countNumber": 14 },
    "action": { "type": "expire" }
  }]
}
```

- **Retention care:** never delete what's running in prod or needed for rollback — keep release tags and the last N builds.

**Likely follow-ups:**
- *Why a proxy cache?* Faster pulls, fewer Docker Hub rate-limit failures, and builds still work if the public registry is down.
- *How does CI authenticate to ECR?* `aws ecr get-login-password | docker login --username AWS --password-stdin <acct>.dkr.ecr.<region>.amazonaws.com` using an IAM role, not static keys.

---

### Q173. DevSecOps — how do you shift security left in the pipeline?

**Short answer (say this first, ~20–30 sec):**
Shift left means finding security problems as early as possible — in the IDE, on the pull request and in the build — instead of after deployment. I add secret scanning, SAST, dependency scanning, IaC scanning and image scanning to the pipeline, get secrets from Vault, and enforce policies in the cluster. The key is fast, automated checks with clear rules, so security does not slow teams down.

**Detailed explanation (how to explain it to the interviewer):**
By stage:
- **Developer laptop:** pre-commit hooks (gitleaks), IDE plugins (SonarLint).
- **Pull request:** secret scan, SAST (SonarQube/Semgrep), SCA (Dependency-Check/Snyk/Trivy fs), IaC scan (Checkov/tfsec), manifest policy (Conftest).
- **Build:** image scan (Trivy), SBOM (syft/Trivy), sign the image (cosign), minimal non-root base images.
- **Deploy:** admission control (Kyverno/Gatekeeper): signed images only, approved registries, no privileged pods, resource limits.
- **Runtime:** Falco or GuardDuty for runtime threats, continuous re-scan in Harbor/ECR, patch base images regularly.
- **Secrets:** Vault/AWS Secrets Manager, short-lived credentials, IRSA/OIDC instead of static keys.

```groovy
stage('Security scans') {
  parallel {
    stage('Secrets') { steps { sh 'gitleaks detect --source . --redact --exit-code 1' } }
    stage('SCA')     { steps { sh 'trivy fs --scanners vuln --severity CRITICAL --exit-code 1 .' } }
    stage('IaC')     { steps { sh 'checkov -d infra/ --quiet' } }
  }
}
```

Making it work with people:
- Put scans in the shared library so every team gets them with no extra work.
- Start in "report" mode, then make critical findings blocking.
- Clear exception process with expiry dates; findings go to tickets with SLAs.
- Pipeline itself is an attack target: least-privilege credentials, pinned plugins and agent images.

**Likely follow-ups:**
- *SAST vs DAST vs SCA?* SAST reads your source code; SCA checks third-party libraries for known CVEs; DAST attacks the running app from outside.
- *How do you measure success?* Mean time to fix critical vulns, number of criticals in prod images, and percentage of pipelines with all gates enabled.

---

### Q174. How do you handle database schema changes in CI/CD (Liquibase/Flyway, backward-compatible migrations, expand-contract)?

**Short answer (say this first, ~20–30 sec):**
Schema changes are versioned in Git as migration scripts and applied automatically by the pipeline with Liquibase or Flyway, which track what's already applied in a history table. The rule is that every migration must be backward compatible, so old and new app versions both work during a rolling deploy. For breaking changes I use expand-contract across multiple releases.

**Detailed explanation (how to explain it to the interviewer):**
- **Tools:** Liquibase (changelogs in XML/YAML/SQL, `DATABASECHANGELOG` table, rollback support, contexts/labels per environment) or Flyway (versioned SQL `V1__init.sql`, `flyway_schema_history`, forward-only in the free edition).
- **Where it runs:** a pipeline stage before the app deploy, or a Kubernetes Job / Helm pre-upgrade hook. Not on every app pod startup — many replicas racing to migrate is risky (Liquibase uses a lock table, but long migrations block startup).
- **Same artifact everywhere:** migrations are tested in dev/QA with production-like data volume before prod.

```yaml
# Liquibase changelog (YAML)
databaseChangeLog:
  - changeSet:
      id: 2026-12-add-email-v2
      changes:
        - addColumn:
            tableName: customer
            columns:
              - column: { name: email_v2, type: varchar(320) }
      rollback:
        - dropColumn: { tableName: customer, columnName: email_v2 }
```

```bash
liquibase --changelog-file=db/changelog.yaml update-sql   # review SQL first
liquibase --changelog-file=db/changelog.yaml update
liquibase --changelog-file=db/changelog.yaml tag release-1.8.0
```

**Expand-contract (rename a column example):**
1. Expand: add new column; app writes to both, reads old.
2. Backfill data in batches.
3. App reads new column.
4. Contract (later release): stop writing old column, then drop it.

Other rules: no long locks in peak hours (create indexes concurrently where the DB supports it), backups/snapshots before destructive changes, DBA review for risky changes, and DB credentials from Vault.

**Likely follow-ups:**
- *Migration failed halfway — what now?* Check the changelog/history table and lock; fix forward with a new changeset, or run the rollback to the last tag; release a stuck lock only after confirming nothing is running.
- *Why not let Hibernate `ddl-auto` do it?* It's not reviewed, not versioned and can drop data — fine for local dev only.

---

### Q175. Jenkins vs GitHub Actions vs GitLab CI (and where Argo CD fits).

**Short answer (say this first, ~20–30 sec):**
Jenkins is self-hosted and extremely flexible with thousands of plugins, but you own the maintenance, upgrades and security. GitHub Actions and GitLab CI are YAML pipelines built into the Git platform, with managed runners and less to operate. Argo CD is different — it's not CI, it's a GitOps continuous delivery tool that pulls the desired state from Git and keeps the cluster in sync.

**Detailed explanation (how to explain it to the interviewer):**
- **Jenkins:**
  - Pros: works with any SCM (we use Bitbucket), on-prem and hybrid friendly, shared libraries, huge plugin ecosystem, full control — good for regulated banks.
  - Cons: controller is a pet to maintain, plugin upgrades and CVEs, Groovy learning curve, no native HA.
- **GitHub Actions:**
  - Pros: tight GitHub integration, marketplace actions, OIDC to AWS/GCP with no stored keys, reusable workflows, hosted or self-hosted runners (ARC on Kubernetes).
  - Cons: tied to GitHub; third-party actions are a supply chain risk (pin by SHA).
- **GitLab CI:**
  - Pros: all-in-one (SCM, CI, registry, security scanning), `.gitlab-ci.yml` with `include` templates, Kubernetes runners.
  - Cons: tied to GitLab; advanced security features in paid tiers.
- **Argo CD (GitOps CD):**
  - Watches a Git repo of Helm/Kustomize manifests and syncs the cluster; shows drift and can self-heal.
  - Pull model: cluster credentials stay inside the cluster, not in CI.
  - Easy rollback = `git revert`; full audit trail in Git.

Typical modern split:
- CI (Jenkins/Actions/GitLab) builds, tests, scans, pushes the image, then updates the image tag in a GitOps repo.
- Argo CD deploys it; Argo Rollouts adds canary/blue-green.

How I'd answer "which is best?": it depends on where the code lives and the compliance needs. For a Bitbucket + hybrid on-prem setup, Jenkins makes sense; for a team fully on GitHub, Actions with OIDC is simpler to run.

**Likely follow-ups:**
- *Push vs pull deployment?* Push: CI runs `helm upgrade` and needs cluster credentials. Pull: Argo CD inside the cluster syncs from Git — safer credentials and drift correction.
- *How would you migrate Jenkins to GitHub Actions?* Map shared-library steps to reusable workflows/composite actions, migrate a pilot service, run both in parallel, then move teams in waves.

