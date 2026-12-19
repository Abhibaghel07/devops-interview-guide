# 04 - Interview Questions and Answers: CI/CD and DevSecOps

How to use this file:

- Questions go from **easy** (Q1 - Q15) to **medium** (Q16 - Q37) to **hard and scenario** questions (Q38 - Q46).
- Read the **Answer (say this)** part out loud. It is written in first person, the way you would speak in an interview. Aim for 30 - 60 seconds per answer.
- Use the **Key points** to check that you did not forget anything important.
- Prepare the **Follow-up** too. Interviewers almost always dig one level deeper.
- Replace general examples with your own lab or work stories when you can.

---

### Q1. What is CI/CD?

**Answer (say this):** CI/CD is a set of practices that automate how code goes from a commit to production. CI, Continuous Integration, means developers merge small changes into the main branch often, and every change is automatically built and tested, so we find problems within minutes. CD means Continuous Delivery or Continuous Deployment: after CI, the same tested artifact is automatically deployed through environments like dev and staging, and it is always ready for production. The goal is to release small changes quickly, safely and in a repeatable way, instead of large risky releases done by hand.

**Key points:**
- CI = frequent merge + automatic build and test on every change
- CD = automatic, repeatable path to production
- Small batches reduce risk and speed up feedback

**Follow-up:** *What tools have you used?* I have used Jenkins with declarative pipelines and shared libraries, GitHub Actions with reusable workflows and OIDC, and I know GitLab CI basics; the concepts are the same, only the syntax differs.

---

### Q2. What is the difference between Continuous Integration, Continuous Delivery and Continuous Deployment?

**Answer (say this):** Continuous Integration is about merging and testing: every change is built and tested automatically. Continuous Delivery goes further: every change that passes the pipeline is deployed to test and staging automatically and is ready for production, but a human decides when to press the button for production. Continuous Deployment removes that last manual step: if all automated checks pass, the change goes to production automatically. Continuous Deployment needs very good automated tests, monitoring and an easy rollback, so many regulated companies choose Continuous Delivery with an approval step.

**Key points:**
- CI: build + test every change
- Delivery: always releasable, manual production approval
- Deployment: fully automatic to production
- The difference is often one approval gate

**Follow-up:** *Which one would you recommend?* Continuous Deployment where the test suite and monitoring are strong, because it gives the best lead time; otherwise Continuous Delivery, while working to replace manual checks with automated gates.

---

### Q3. What is DevOps, in your own words?

**Answer (say this):** For me, DevOps is a culture and a set of practices where development and operations work as one team with shared responsibility for the product, from writing code to running it in production. It has three main parts. First, culture: shared goals, no blame, "you build it, you run it". Second, automation: CI/CD, infrastructure as code, automated testing and monitoring. Third, measurement and feedback: we measure delivery speed and stability, for example with DORA metrics, and keep improving. DevOps is not one tool or one job title; tools like Jenkins or Kubernetes only support the way of working.

**Key points:**
- Culture + automation + measurement + sharing
- Small, frequent changes and fast feedback
- Not a tool or a single team

**Follow-up:** *What is the difference between DevOps and SRE?* SRE is one concrete way to implement DevOps, using software engineering for operations, with SLOs and error budgets to balance reliability and speed.

---

### Q4. What are DORA metrics and why are they useful?

**Answer (say this):** DORA metrics come from years of research on software delivery performance. There are four main ones. Deployment frequency: how often we deploy to production. Lead time for changes: time from commit to running in production. Change failure rate: the percentage of deployments that cause a problem in production. And failed deployment recovery time, which used to be called MTTR: how fast we recover from a bad deployment. The first two measure speed, the last two measure stability. They are useful because they focus on outcomes, not activity, and the research shows the best teams are good at both speed and stability at the same time.

**Key points:**
- Deployment frequency, lead time (throughput)
- Change failure rate, recovery time (stability)
- Speed and stability go together, not against each other
- Newer reports add rework rate

**Follow-up:** *How would you measure lead time?* I would take the commit timestamp from Git and the production deployment timestamp from the pipeline or deployment events, and calculate the median per service, not the average.

---

### Q5. What are the typical stages of a CI/CD pipeline?

**Answer (say this):** A typical pipeline starts with checkout and build. Then fast checks run: linting and unit tests, often in parallel. Then security and quality checks: SAST, dependency scanning, secret scanning and a quality gate like SonarQube. Next we package the artifact once, for example a Docker image tagged with the version and commit SHA, scan it, generate an SBOM, sign it and push it to a registry. Then we deploy to dev and run integration tests, promote the same artifact to staging for end-to-end and DAST tests, then after an approval or automated gate we deploy to production with a safe strategy like canary, run smoke tests and watch metrics.

**Key points:**
- Fast checks first (fail fast)
- Package once, scan, sign, publish
- Promote the same artifact through environments
- Verify after deploy and roll back if unhealthy

**Follow-up:** *Why do you put unit tests before integration tests?* They are faster and cheaper, so if something is broken we find out in a minute instead of waiting for slow tests and environments.

---

### Q6. What is an artifact repository? Which ones do you know?

**Answer (say this):** An artifact repository is a server that stores build outputs like JARs, npm packages, Python wheels, Helm charts and container images, with versions, access control and retention rules. It is the single source of truth for what can be deployed. Good repositories also act as a proxy and cache for public sources like Maven Central, npm or Docker Hub, which makes builds faster and protects us from outages and rate limits. I know Nexus and Artifactory, which are universal and support many formats; Harbor, which is a CNCF registry for images with built-in Trivy scanning and replication; and cloud registries like Amazon ECR and GitHub Container Registry.

**Key points:**
- Hosted, proxy and group/virtual repositories
- Enables build once, promote and rollback
- Features: RBAC, immutability, retention, scanning, replication

**Follow-up:** *How do you stop the registry from growing forever?* With cleanup and lifecycle policies, for example keep the last N tagged releases and delete untagged images older than 30 days, while never deleting versions that are running in production.

---

### Q7. Why should you not use the `latest` tag for deployments?

**Answer (say this):** The `latest` tag is mutable: it moves to a new image every time someone pushes. So if I deploy `latest`, I do not know exactly which code is running, two pods can run different versions after a restart, and rollback is very hard because "the previous latest" no longer exists as a name. Instead I use immutable tags like the version plus the commit SHA, for example `1.4.0-3f9c2ab`, and ideally deploy by digest. I also turn on tag immutability in the registry, for example in ECR or Harbor, so nobody can overwrite a release tag.

**Key points:**
- `latest` is mutable and not traceable
- Breaks reproducibility, rollback and audit
- Use version + SHA tags or digests; enable registry immutability

**Follow-up:** *What is the difference between a tag and a digest?* A tag is a human-friendly label that can be moved; a digest is the SHA-256 hash of the image manifest, so it always points to exactly the same content.

---

### Q8. What does "build once, promote everywhere" mean?

**Answer (say this):** It means we build the artifact only one time in the pipeline and then deploy that exact same artifact, with the same digest, to every environment: dev, test, staging and production. We never rebuild for production. Differences between environments come from configuration, like environment variables, Helm values or secrets, not from different builds. The reason is trust: if I rebuild for production, dependencies or the base image may have changed, so I would deploy something that was never tested. It also makes rollback and audits simpler, because every environment points to a known version.

**Key points:**
- One build, one digest, all environments
- Config is external to the artifact
- Rebuilding means deploying untested code

**Follow-up:** *How do you handle a config value that is different in production?* I keep it in environment-specific config, for example a Helm values file or ConfigMap per environment, and secrets in a secret manager, never baked into the image.

---

### Q9. Explain the Jenkins architecture.

**Answer (say this):** Jenkins has a controller and agents. The controller is the brain: it serves the web UI, stores job configuration, credentials and build history, manages plugins and schedules builds in a queue. Agents are the workers that actually run build steps. They connect to the controller over SSH or the inbound agent protocol, and each agent has one or more executors, which are slots for parallel builds. Pipelines choose agents by label. A best practice is to set the controller to zero executors so builds never run on it, because a build on the controller could read its files and secrets. For scaling, I prefer dynamic agents, for example pods created by the Kubernetes plugin.

**Key points:**
- Controller: UI, config, queue, plugins, credentials
- Agents + executors run the work; selected by labels
- Zero executors on the controller
- Scale out with dynamic agents

**Follow-up:** *What is stored in JENKINS_HOME?* All state: job configs, build records, plugins, credentials (encrypted) and secrets keys, so it must be backed up, or better, rebuilt from Configuration as Code.

---

### Q10. What is the difference between declarative and scripted pipelines?

**Answer (say this):** Both are written in a Jenkinsfile. Declarative pipelines start with `pipeline` and have a fixed structure with sections like `agent`, `stages`, `when`, `post` and `options`. They are easier to read, validated before running and support features like restarting from a stage. Scripted pipelines start with `node` and are full Groovy code, so they are very flexible but harder to read and maintain, and mistakes show up only at runtime. I use declarative by default. When I need complex logic, I put it in a shared library or in a small `script` block, instead of writing the whole pipeline as scripted.

**Key points:**
- Declarative: `pipeline {}`, structured, validated, readable
- Scripted: `node {}`, full Groovy, flexible
- Default to declarative; complex logic into shared libraries

**Follow-up:** *What is the `post` section used for?* It runs actions after the pipeline or stage depending on the result, such as `always` to publish test reports, `failure` to notify, and `cleanup` to clean the workspace.

---

### Q11. What are the main sections of a declarative Jenkinsfile?

**Answer (say this):** The root is the `pipeline` block. Inside it, `agent` says where to run, for example a label, a Docker image or a Kubernetes pod. `options` sets things like timeouts, timestamps, build retention and disabling concurrent builds. `parameters` defines inputs for manual runs, and `environment` defines variables, including credentials. `triggers` can define cron schedules. `stages` contains each `stage` with its `steps`, and stages can run in `parallel` or be conditional with `when`. Finally, `post` defines actions based on the result, like `always`, `success`, `failure` and `cleanup`. I always add a timeout and a build discarder, because pipelines without them cause stuck builds and full disks.

**Key points:**
- `agent`, `options`, `parameters`, `environment`, `triggers`
- `stages` / `stage` / `steps`, `parallel`, `when`
- `post` conditions
- Always set timeout and build retention

**Follow-up:** *How do you run a stage only on the main branch?* With `when { branch 'main' }` in a Multibranch Pipeline, or `when { expression { ... } }` for custom conditions.

---

### Q12. Explain workflows, jobs, steps and runners in GitHub Actions.

**Answer (say this):** A workflow is a YAML file in `.github/workflows` that is triggered by events like push, pull request, a schedule or a manual dispatch. A workflow contains one or more jobs. Jobs run in parallel by default, each on its own fresh runner, and I use `needs` to make one job wait for another. Each job contains steps that run in order on the same runner and share the file system. A step either runs a shell command with `run` or uses a reusable action with `uses`, like `actions/checkout`. A runner is the machine that executes the job, either GitHub-hosted or self-hosted. To pass data between jobs I use job outputs for small values and artifacts for files.

**Key points:**
- Workflow > jobs (parallel, separate runners) > steps (sequential)
- `needs` for ordering, outputs and artifacts for data
- `run` vs `uses`

**Follow-up:** *How do you stop old runs when a new commit is pushed?* With a `concurrency` group based on the branch and `cancel-in-progress: true`.

---

### Q13. What is the difference between GitHub-hosted and self-hosted runners?

**Answer (say this):** GitHub-hosted runners are virtual machines managed by GitHub. Each job gets a clean VM that is destroyed afterwards, so there is no maintenance and good isolation, and they are free for public repositories. Self-hosted runners are machines I manage myself. I use them when I need access to a private network, special hardware like GPUs, custom tools, or lower cost at high volume. The downside is that I must patch, scale and secure them. For security, I make them ephemeral, so each job gets a fresh runner, for example with Actions Runner Controller on Kubernetes, and I never attach persistent self-hosted runners to public repositories, because a fork pull request could run code on them.

**Key points:**
- Hosted: clean, zero maintenance, limited network access
- Self-hosted: private network, custom hardware, you secure it
- Use ephemeral runners; avoid self-hosted on public repos

**Follow-up:** *What is ARC?* Actions Runner Controller is a Kubernetes operator that auto-scales ephemeral self-hosted runners as pods based on queued jobs.

---

### Q14. How does GitLab CI work, and how does it compare to Jenkins and GitHub Actions?

**Answer (say this):** GitLab CI is defined in a `.gitlab-ci.yml` file in the repository. I define `stages`, and each job belongs to a stage. Stages run in order and jobs in the same stage run in parallel, but with `needs` I can build a DAG so jobs start as soon as their dependencies finish. Jobs run on GitLab Runners with executors like Docker or Kubernetes. I control when jobs run with `rules`, pass files with `artifacts`, keep dependencies with `cache`, and reuse configuration with `include` and `extends`. Compared to Jenkins, it is YAML instead of Groovy and fully integrated with the Git server, like GitHub Actions. Jenkins is more flexible with plugins but needs more maintenance.

**Key points:**
- `.gitlab-ci.yml`, stages, jobs, runners
- `rules`, `needs`, `artifacts`, `cache`, `include`
- Built-in registry, environments and security templates

**Follow-up:** *How do you add a manual production gate in GitLab?* Use `when: manual` on the deploy job and a protected environment with approval rules.

---

### Q15. What are environments and approvals in a pipeline?

**Answer (say this):** An environment is a target where the application runs, such as dev, staging or production, each with its own configuration and secrets. In GitHub Actions, a job can reference an environment, and the environment can have protection rules like required reviewers, a wait timer and allowed branches, and its own secrets that are only released after the rules pass. In Jenkins, I use the `input` step with a submitter group and a timeout. In GitLab, I use protected environments and manual jobs. Approvals give control and an audit trail, but each one adds lead time, so I keep them for production and replace other manual checks with automated gates.

**Key points:**
- Environment = target + config + secrets + protection rules
- GitHub: required reviewers; Jenkins: `input`; GitLab: `when: manual`
- Approvals add audit but cost lead time

**Follow-up:** *Why use environment secrets instead of repository secrets?* Because production secrets are only given to jobs that target production and pass its approval rules, so a normal PR job cannot read them.

---

### Q16. What is a Jenkins shared library and why would you use one?

**Answer (say this):** A shared library is a separate Git repository with reusable pipeline code that many Jenkinsfiles can load with the `@Library` annotation. It has a standard layout: `vars` for global steps, where a file like `buildApp.groovy` with a `call` method becomes a step called `buildApp`; `src` for Groovy classes; and `resources` for templates and scripts. I use it so teams do not copy and paste pipeline logic. Security scans, Docker build and deploy logic live in one tested place, and a fix there helps every pipeline. I always pin the library to a tag, like `ci-lib@v1.3.0`, so a change in the library cannot break every pipeline at the same time.

**Key points:**
- `vars/`, `src/`, `resources/`
- Loaded with `@Library('name@version') _`
- Consistency, less duplication, central security
- Pin versions; test and review library changes

**Follow-up:** *What is the risk of global trusted libraries?* They run outside the Groovy sandbox with full permissions, so changes to them must be reviewed like production code.

---

### Q17. How do you manage credentials in Jenkins?

**Answer (say this):** I store secrets in the Jenkins credentials store, never in the Jenkinsfile or job configuration. I scope them as narrowly as possible, using folder-level credentials so only the jobs of one team can use them. In pipelines I use `withCredentials` or the `credentials()` helper in the `environment` block, and in `sh` steps I use single quotes so the shell, not Groovy, expands the secret, which avoids leaking it into the command string. Jenkins masks known values in logs, but I do not rely on that. For better security I integrate with an external secret manager like HashiCorp Vault, and for cloud access I prefer short-lived credentials instead of static keys.

**Key points:**
- Credentials store; types: secret text, username/password, SSH key, file, certificate
- Folder scope, least privilege
- `withCredentials`, single quotes in `sh`
- Vault / short-lived credentials; rotate regularly

**Follow-up:** *Why is Groovy string interpolation of a secret dangerous?* Because Groovy puts the secret value into the command line before the shell runs, where it can appear in process lists, logs or tools; Jenkins even prints a warning for this.

---

### Q18. How do secrets work in GitHub Actions, and what is special about pull requests from forks?

**Answer (say this):** GitHub Actions has encrypted secrets at organization, repository and environment level. Workflows read them with the `secrets` context, and I pass them to steps through `env` instead of pasting them into scripts. Values are masked in logs. Environment secrets are only available to jobs that target that environment and pass its protection rules. For pull requests from forks, secrets are not passed to the workflow and the `GITHUB_TOKEN` is read-only, because the code is untrusted. The `pull_request_target` trigger does have secrets, so it is dangerous if it checks out and runs the fork's code. I also set default `permissions` to read-only and give more only to the jobs that need it.

**Key points:**
- Org / repo / environment secrets; `vars` for non-secret config
- Fork PRs: no secrets, read-only token
- `pull_request_target` + untrusted checkout = risk
- Least-privilege `permissions:`

**Follow-up:** *How do you mask a value that is created during the run?* With the workflow command `echo "::add-mask::$VALUE"` before the value is printed anywhere.

---

### Q19. What is OIDC in CI/CD and why is it better than storing cloud keys?

**Answer (say this):** With OIDC, the CI system gives each job a short-lived signed token that says who it is: which repository, branch, environment and workflow. The cloud provider, for example AWS IAM, Azure or Google Cloud, is configured to trust the CI issuer, and a trust policy allows only specific claims, such as `repo:my-org/shop:environment:production`. The job exchanges the token for temporary cloud credentials that expire in minutes or hours. This is better than storing long-lived access keys because there is no static secret to leak or rotate, access is tied to a specific pipeline context, and everything is auditable. In GitHub Actions I need `permissions: id-token: write`.

**Key points:**
- Short-lived token, exchanged for temporary cloud credentials
- Trust policy restricts the `sub` claim (repo, branch, environment)
- No long-lived keys stored in CI
- Works in GitHub, GitLab (`id_tokens`), and others

**Follow-up:** *What is the most common OIDC misconfiguration?* A trust policy with a wildcard `sub` that allows any repository or any branch, which lets other workflows assume a production role.

---

### Q20. What is the difference between a reusable workflow and a composite action in GitHub Actions?

**Answer (say this):** Both help me avoid duplicated YAML, but at different levels. A reusable workflow is a full workflow with `on: workflow_call`. It is called at the job level, it can contain several jobs, choose its own runners, use environments, and accept inputs, secrets and return outputs. A composite action is a bundle of steps defined in an `action.yml`, and it is called as a single step inside a job, on the caller's runner. I use reusable workflows for complete standard pipelines, like a "golden path" build-scan-sign-push workflow from a platform team, and composite actions for small repeated step groups, like setting up tools. Both should be pinned to a tag or SHA.

**Key points:**
- Reusable workflow: job level, multiple jobs, own runners, `workflow_call`
- Composite action: step level, runs on caller's runner
- Secrets must be passed explicitly or with `secrets: inherit`

**Follow-up:** *How is this similar to Jenkins?* Reusable workflows play the role of Jenkins shared libraries: central, versioned pipeline logic used by many repositories.

---

### Q21. What is a matrix build and when do you use it?

**Answer (say this):** A matrix build runs the same job several times with different parameters, for example different language versions, operating systems or architectures. In GitHub Actions I define `strategy.matrix` with lists, and GitHub creates one job for each combination, running in parallel. I can add special combinations with `include` and remove some with `exclude`. I set `fail-fast: false` when I want to see all failing combinations, and `max-parallel` to limit cost. I use matrices for libraries that must support several runtime versions, for cross-platform tools, and also for test sharding, where each matrix job runs one part of the test suite to make the pipeline faster.

**Key points:**
- One definition, many parallel jobs
- `include`, `exclude`, `fail-fast`, `max-parallel`
- Compatibility testing and test sharding
- Jenkins `matrix`, GitLab `parallel: matrix`

**Follow-up:** *How do you require a matrix in branch protection?* I add a final summary job that `needs` the matrix and checks its result, and make that single job the required status check.

---

### Q22. How does caching work in CI pipelines?

**Answer (say this):** Caching saves files between pipeline runs so we do not download or rebuild them every time. In GitHub Actions, `actions/cache` saves a directory under a key, and the key normally includes a hash of the lock file, so when dependencies change, a new cache is created. Setup actions like `setup-node` or `setup-python` have built-in caching. For Docker builds I use BuildKit cache with `cache-from` and `cache-to`, for example the GitHub Actions cache or a registry cache, plus a good Dockerfile layer order. In Jenkins I use persistent volumes or a Nexus proxy for dependencies. I never cache secrets, and I watch the cache hit rate to make sure it actually helps.

**Key points:**
- Key based on lock-file hash; `restore-keys` for fallback
- Dependency cache vs Docker layer cache
- Layer order: copy lock file, install, then copy source
- Never cache secrets

**Follow-up:** *What is the difference between a cache and an artifact?* A cache is an optional speed optimisation that may be missing; an artifact is a required output of a job that later jobs or people depend on.

---

### Q23. How do Jenkins Kubernetes agents work?

**Answer (say this):** With the Kubernetes plugin, the Jenkins controller creates a new pod for each build, using a pod template. The pod always has the `jnlp` agent container plus the tool containers I define, for example Maven, Node or Kaniko, and they all share the workspace volume. In the pipeline, I use `container('maven') { sh '...' }` to run a step in a specific container. When the build ends, the pod is deleted. The benefits are clean, reproducible builds, elastic scaling and no idle VMs. The challenges are pod start time and caching, so I use a dependency proxy or persistent cache volume, and I build images without Docker-in-Docker, for example with Kaniko or BuildKit.

**Key points:**
- One ephemeral pod per build; `jnlp` + tool containers
- `container('name')` step
- Clean, scalable, cost efficient
- Watch start time, caching, and use least-privilege service accounts

**Follow-up:** *Why avoid Docker-in-Docker or mounting the Docker socket?* Mounting the host Docker socket gives the build root-level control of the node, and privileged DinD weakens isolation; rootless builders are safer.

---

### Q24. How do you secure a Jenkins installation?

**Answer (say this):** I treat Jenkins as a production system with access to code, secrets and production. First, authentication with SSO and no anonymous access, and authorization with role-based or matrix security following least privilege, using folders to separate teams. Second, the controller has zero executors, so builds only run on agents, ideally ephemeral Kubernetes agents. Third, I keep Jenkins core on the LTS line and plugins up to date, follow security advisories, and remove unused plugins. Fourth, credentials are folder-scoped or come from Vault, and I use short-lived tokens. Finally, I manage configuration as code with JCasC, keep the Groovy sandbox on, use HTTPS, do not expose the controller to the internet, and send audit logs to a central system.

**Key points:**
- SSO + RBAC + folders
- 0 executors on controller; ephemeral agents
- Patch core and plugins; minimal plugins
- Scoped credentials, Vault; JCasC; HTTPS; audit logs

**Follow-up:** *Who should have the "Run Scripts" or administer permission?* Only a very small admin group, because the script console can execute any code on the controller and read every secret.

---

### Q25. What is your testing strategy in a CI/CD pipeline?

**Answer (say this):** I follow the test pyramid. At the bottom, many fast unit tests that run on every commit in seconds. In the middle, integration tests that check components with real dependencies, for example a real database started with Testcontainers or a service container in the pipeline, plus contract tests between microservices. At the top, a small number of end-to-end tests through the UI or API, run against staging. After deployment, smoke tests verify the key paths, and in production we use canary analysis and synthetic monitoring. I keep the PR pipeline fast by running unit and integration tests there, and the full end-to-end and performance suites on main or nightly.

**Key points:**
- Many unit, fewer integration, few E2E
- Contract tests for microservices
- Smoke tests after deploy; shift-right with canary and monitoring
- Fast tests on PR, slow suites later

**Follow-up:** *What is the danger of the "ice cream cone" shape?* Too many slow E2E tests make the pipeline slow and flaky, and failures are hard to debug.

---

### Q26. What is a quality gate? How have you used SonarQube?

**Answer (say this):** A quality gate is a set of automatic pass or fail rules that a change must meet before it can continue, for example no failing tests, coverage on new code at least 80 percent, and no new critical bugs or vulnerabilities. With SonarQube, the pipeline runs the scanner, SonarQube analyses the code for bugs, code smells, security hotspots, duplication and coverage, and then the pipeline waits for the gate result. In Jenkins I use `withSonarQubeEnv` and `waitForQualityGate abortPipeline: true`. I focus the gate on new code, so old technical debt does not block every pull request, and teams improve the code step by step as they touch it.

**Key points:**
- Automatic, consistent pass/fail criteria
- SonarQube: bugs, smells, hotspots, coverage, duplication
- "Clean as you code": conditions on new code
- Gate must be fast and trusted

**Follow-up:** *What if developers keep asking to bypass the gate?* I check whether the rules are noisy or wrong and tune them, because a gate people do not trust will be disabled; exceptions should be rare, visible and approved.

---

### Q27. What is DevSecOps?

**Answer (say this):** DevSecOps means building security into every stage of the delivery process, as a shared responsibility, instead of a separate security check at the end. In practice, I shift security left: secret scanning, SAST and dependency scanning run on every pull request, so developers get feedback while the code is fresh. At build time we scan images, create an SBOM, sign the artifact and record provenance. At deploy time, policy checks verify the signature and block things like privileged containers. In staging we run DAST, and in production we monitor runtime behaviour. I also secure the pipeline itself, because a compromised CI system can ship malicious code to every customer.

**Key points:**
- Security in every stage, shared ownership
- Shift left, automate, gate on serious fixable issues
- Supply-chain security: SBOM, signing, provenance
- Protect the CI/CD system too

**Follow-up:** *How do you avoid security slowing down delivery?* Make scans fast and incremental, block only on high-severity fixable issues, give clear fix guidance in the PR, and run deep scans asynchronously or nightly.

---

### Q28. What is the difference between SAST, SCA and DAST?

**Answer (say this):** SAST, static application security testing, reads our own source code without running it and finds insecure patterns like SQL injection or hard-coded secrets; tools are Semgrep, CodeQL or SonarQube. SCA, software composition analysis, checks the open-source libraries we depend on, including transitive ones, for known CVEs and license problems; examples are Dependabot, Snyk, Trivy and OWASP Dependency-Check. DAST, dynamic testing, attacks the running application from outside, like a real attacker, for example with OWASP ZAP against staging. SAST and SCA run early on every PR and point to exact lines or packages. DAST runs later and finds runtime and configuration problems. I use all three because each covers gaps in the others.

**Key points:**
- SAST: our code, static, early
- SCA: third-party dependencies, CVEs and licenses
- DAST: running app, black box, staging
- Complementary, not alternatives

**Follow-up:** *What is IAST?* Interactive testing uses an agent inside the running app during tests to see both the request and the code path, which gives more accurate results than DAST alone.

---

### Q29. How do you use container image scanning in a pipeline?

**Answer (say this):** After building the image, and before pushing it, I scan it with a tool like Trivy or Grype. The scanner looks at OS packages and language libraries inside the image and matches them against vulnerability databases. I make it a gate: the pipeline fails on CRITICAL and HIGH vulnerabilities that have a fix available, using options like `--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1`. Lower findings are reported, not blocking. Because new CVEs appear every day, I also re-scan images in the registry on a schedule, for example with Harbor or ECR scanning. To reduce findings at the source, I use small base images like distroless or slim images and multi-stage builds, and rebuild regularly.

**Key points:**
- Scan before push; gate on fixable CRITICAL/HIGH
- Re-scan in the registry continuously
- Small base images, multi-stage builds, regular rebuilds
- Documented, time-limited exceptions (`.trivyignore` with reason)

**Follow-up:** *What do you do when a critical CVE has no fix yet?* I assess whether it is reachable or exploitable, add a time-limited documented exception, apply mitigations like network policies, and track it until a fixed version exists.

---

### Q30. What is an SBOM and why is it important?

**Answer (say this):** An SBOM, software bill of materials, is a complete list of all the components inside a piece of software, with names, versions and often licenses and hashes, like an ingredient list on food. The common formats are SPDX and CycloneDX. I generate it in the pipeline with tools like Syft or Trivy, or with BuildKit, and store it with the image, often as a signed attestation in the registry. The main value is speed during incidents: when a new critical vulnerability like Log4Shell is announced, we can search all SBOMs and know in minutes which services are affected, instead of days. Customers and regulations also increasingly require SBOMs.

**Key points:**
- Inventory of components; SPDX or CycloneDX
- Generated at build, attached to the artifact
- Fast impact analysis for new CVEs
- Required by more customers and regulations

**Follow-up:** *Is an SBOM enough to be secure?* No, it is only an inventory; you still need scanning, patching, signing and policies to act on it.

---

### Q31. How does image signing with cosign work?

**Answer (say this):** Cosign is the Sigstore tool for signing container images and other OCI artifacts. In CI I use keyless signing: cosign uses the pipeline's OIDC identity to get a short-lived certificate from Sigstore's Fulcio, signs the image digest, and records the signature in the Rekor transparency log, so there is no private key to manage. The signature is stored in the registry next to the image. I always sign the digest, not a tag, because tags can move. At deploy time, a policy engine like Kyverno or the Sigstore policy controller verifies that the image was signed by our specific workflow identity and issuer. If not, the deployment is rejected. I can also attach SBOM and provenance attestations the same way.

**Key points:**
- Keyless: OIDC identity, Fulcio certificate, Rekor log
- Or key-based with a KMS-protected key
- Sign by digest; verify identity and issuer at deploy
- Attestations: SBOM, SLSA provenance

**Follow-up:** *What does signing protect against?* It stops images that were not built by our trusted pipeline, for example pushed by an attacker with stolen registry credentials, from being deployed.

---

### Q32. What is policy as code and where do you enforce it?

**Answer (say this):** Policy as code means writing security and compliance rules as code, stored in Git, reviewed and tested, so a machine checks them automatically and consistently. I enforce policies in two places. In the pipeline, tools like Conftest with OPA, Checkov or Trivy check Terraform plans, Kubernetes manifests and Dockerfiles before merge, so developers get early feedback. In the cluster, an admission controller like Kyverno, OPA Gatekeeper or Kubernetes ValidatingAdmissionPolicy is the final gate that nobody can bypass, even with `kubectl`. Typical rules are: images only from approved registries, images must be signed, no `latest` tag, no privileged containers, and resource limits required. I roll out new policies in audit mode first, then enforce.

**Key points:**
- Rules as versioned, tested code
- Pipeline checks (early feedback) + admission control (cannot be bypassed)
- OPA/Rego, Kyverno, Gatekeeper, ValidatingAdmissionPolicy
- Audit first, then enforce

**Follow-up:** *Why not only check in the pipeline?* Because someone can deploy outside the pipeline, so the cluster admission check is the real guarantee.

---

### Q33. Compare rolling, blue-green and canary deployments.

**Answer (say this):** A rolling deployment replaces old instances with new ones a few at a time. It is the Kubernetes default, needs little extra capacity, but every user eventually gets the new version and rollback means another rollout. Blue-green runs two full environments; I deploy to the idle one, test it, then switch all traffic at once. Rollback is instant by switching back, but it needs double capacity. Canary sends a small percentage of real traffic to the new version, compares metrics like error rate and latency, and increases traffic step by step, aborting automatically if metrics get worse. It limits the blast radius best. In all three, old and new versions run together, so database and APIs must be backward compatible.

**Key points:**
- Rolling: simple, low cost, gradual
- Blue-green: instant switch and rollback, 2x capacity
- Canary: small % first, metric-driven, smallest blast radius
- Backward compatibility required

**Follow-up:** *What tools do you use for canary on Kubernetes?* Argo Rollouts or Flagger, with a traffic router like Istio, NGINX or Gateway API, and Prometheus-based analysis.

---

### Q34. What are feature flags and how do they help CI/CD?

**Answer (say this):** A feature flag is a switch in the code that turns a feature on or off at runtime, controlled from a flag service, without a new deployment. They help CI/CD in three ways. First, they separate deployment from release: we can merge and deploy unfinished code that is turned off, which enables trunk-based development and small batches. Second, they allow progressive release: turn a feature on for internal users, then 5 percent of customers, then everyone. Third, they give a kill switch: if a feature causes problems, we turn it off in seconds, which is faster than any rollback. The risk is flag debt, so every flag needs an owner and is removed after full release.

**Key points:**
- Deploy is not release
- Progressive exposure and A/B tests
- Fastest rollback: flag off
- Tools: LaunchDarkly, Unleash, Flagsmith, OpenFeature standard; remove old flags

**Follow-up:** *Can feature flags replace database rollback?* No, they control code paths, not data; schema changes still need expand-contract.

---

### Q35. What is GitOps and how does Argo CD work?

**Answer (say this):** GitOps means the desired state of our systems, like Kubernetes manifests or Helm values, is stored in Git, and an agent running in the cluster continuously pulls that state and makes the cluster match it. To deploy, we change Git through a pull request; to roll back, we revert the commit. Argo CD is a popular GitOps tool. I define an Application that links a Git repository path to a cluster and namespace. Argo CD shows whether it is Synced or OutOfSync and Healthy or Degraded. With automated sync, prune and self-heal, it applies changes, deletes removed resources and reverts manual changes. A big security benefit is that CI no longer needs cluster credentials.

**Key points:**
- Git = single source of truth; pull-based reconciliation
- Argo CD Application: source (repo, path, revision) + destination
- Sync and health status; prune, self-heal
- Audit trail and easy rollback with `git revert`

**Follow-up:** *How does a new image tag get into the Git repository?* The CI pipeline commits the new tag or digest to the config repository, often via a pull request, or a tool like Argo CD Image Updater does it.

---

### Q36. When do you roll back and when do you roll forward?

**Answer (say this):** My first goal in an incident is to restore service, so I choose the fastest safe option. I roll back when the previous version is known to be good and still compatible with the current data, for example with `helm rollback`, `kubectl rollout undo`, a `git revert` in GitOps, switching blue-green back, or turning off a feature flag. I roll forward when the fix is small and clear and the pipeline is fast, or when rollback is risky, for example because a database migration already changed data in a way the old version cannot handle. Either way, rollback should be automated and practised regularly, not something we try for the first time during an outage.

**Key points:**
- Mitigate first, investigate later
- Rollback: known good version, compatible data
- Roll forward: small fix, fast pipeline, or rollback unsafe
- Practise and automate rollback

**Follow-up:** *How do you make rollback automatic?* Use canary analysis or post-deploy health checks with metrics like error rate, and let Argo Rollouts or the pipeline abort and restore the stable version when thresholds are crossed.

---

### Q37. What is software supply-chain security, and what is SLSA?

**Answer (say this):** Supply-chain security protects everything that goes into our software and the systems that build it: dependencies, build tools, CI runners, actions and plugins, and the artifacts we publish. Attacks include malicious packages, compromised CI credentials, tampered artifacts, and compromised third-party actions; for example, in 2025 a popular GitHub Action was compromised by moving its tags to malicious code. SLSA is a framework that defines levels of build integrity. At the build track, level 1 means provenance exists, level 2 means provenance is signed by a hosted build platform, and level 3 means the build platform is hardened against tampering. In practice I pin actions by SHA, use least-privilege tokens, ephemeral runners, OIDC, signing and provenance attestations.

**Key points:**
- Threats: dependencies, build system, credentials, artifacts
- SLSA build levels 1 - 3, provenance
- Pin third-party actions/plugins by SHA
- Ephemeral runners, least privilege, signing, verification

**Follow-up:** *What is provenance?* A signed record of how an artifact was built: which source commit, which workflow, which builder and which inputs, so consumers can verify it.

---

### Q38. Scenario: Your pipeline takes 40 minutes and developers are complaining. What do you do?

**Answer (say this):** First I measure instead of guessing: I look at stage timings over the last few weeks to find the slowest steps and the queue time. Then I apply the usual fixes in order of value. I add dependency caching keyed on lock files and Docker layer caching with BuildKit, and fix the Dockerfile layer order. I run independent jobs in parallel and shard the test suite. I make the PR pipeline fail fast with lint and unit tests first, and move full end-to-end and performance tests to merge or nightly runs. I use path filters so only changed services build. If queue time is the issue, I add autoscaling runners. Finally I set a target, like under 10 minutes for PRs, and track it.

**Key points:**
- Measure: stage durations and queue time
- Cache, parallelise, shard, fail fast
- Build only what changed; move slow suites
- Scale runners; set and track a target

**Follow-up:** *What if the slowest part is the tests themselves?* I find the slowest tests with timing reports, fix or split them, replace real external calls with mocks or containers, and push slow scenarios down the pyramid into faster integration tests.

---

### Q39. Scenario: A deployment just broke production. Walk me through what you do.

**Answer (say this):** My first priority is to restore service, not to find the root cause. I confirm the impact with monitoring, error rates and alerts, and I communicate in the incident channel. If the problem started with our deployment, I roll back immediately using the prepared method: abort the canary, switch blue-green back, `helm rollback`, revert the GitOps commit, or turn off the feature flag. I check that metrics return to normal. Then I preserve evidence like logs and the diff, and only then investigate the root cause. Afterwards we run a blameless post-incident review and add prevention, for example a missing test, a canary analysis rule, or a better readiness probe.

**Key points:**
- Detect, communicate, mitigate first
- Roll back with a known, practised method
- Verify recovery with metrics
- Blameless review and prevention actions

**Follow-up:** *How would you prevent this next time?* Add the missing automated check, use canary with automatic metric analysis so a bad release only hits a small percentage of users, and make sure rollback is a single tested step.

---

### Q40. Scenario: A secret was printed in the pipeline logs. What do you do?

**Answer (say this):** I treat it as a security incident and assume the secret is compromised, even if the logs are internal. First, I revoke and rotate the secret immediately, because deleting the log does not undo exposure. Second, I check the audit logs of the system that secret protects for any unusual use since the leak. Third, I delete or restrict the affected logs and build artifacts, and if it was committed to Git, I clean the history, but only after rotating. Then I fix the root cause: often a `set -x`, a debug flag, a secret transformed in a way masking does not catch, or Groovy interpolation. Finally I prevent it with secret scanning, OIDC or short-lived tokens, and least-privilege scopes.

**Key points:**
- Revoke and rotate first
- Check for misuse in audit logs
- Remove logs/artifacts; clean Git history if committed
- Fix root cause; prefer short-lived credentials

**Follow-up:** *Why is masking not enough?* Masking only hides exact known values; encoded, split or transformed secrets, and secrets created at runtime without `add-mask`, are printed in plain text.

---

### Q41. Scenario: Your test suite has flaky tests and people just click "re-run". How do you handle it?

**Answer (say this):** Flaky tests are dangerous because people stop trusting the pipeline, and real failures get ignored. First, I make flakiness visible: I track test results over time and identify tests that fail and then pass on retry for the same commit. Then I quarantine the worst ones, moving them to a non-blocking job, each with a ticket and an owner, so the main pipeline is trusted again. Then we fix the root causes, which are usually timing and `sleep` calls, shared test data, test order dependence, real network calls, or time zone issues. Automatic retries can be a short-term measure, but they must be reported, not hidden. Finally, I make the rule: no new flaky tests on main.

**Key points:**
- Measure and identify flaky tests
- Quarantine with owner and deadline
- Fix root cause: waits, isolation, mocks, test data
- Retries only temporary and visible

**Follow-up:** *How do you detect flakiness automatically?* Many CI tools and test reporters flag tests that both pass and fail on the same commit; you can also re-run failed tests once and record which ones passed on retry.

---

### Q42. Scenario: A release included a database migration, and now you must roll back. How do you do it safely?

**Answer (say this):** The safe answer starts before the release: I design schema changes with the expand-contract pattern, so each release is backward compatible. For example, to rename a column I first add the new column, then deploy code that writes both and reads the old one, backfill data, switch reads, and only in a later release drop the old column. Because of that, rolling back the application one version is always safe, since the old code still finds what it needs. If I must reverse the migration itself, I use a tested rollback script, like a Liquibase rollback block, or I roll forward with a new Flyway migration. For destructive changes I take a backup or snapshot first.

**Key points:**
- Expand-contract: add, dual write, backfill, switch, remove later
- App rollback stays safe because schema is compatible
- Liquibase rollback or Flyway roll-forward migration
- Backup before destructive changes; test on production-like data

**Follow-up:** *Where do you run migrations?* As a separate pipeline step or a pre-sync Kubernetes Job before the new version starts, not from every application pod at startup.

---

### Q43. Scenario: The build works on a developer's laptop but fails in CI. How do you troubleshoot?

**Answer (say this):** I start by reading the first real error in the CI log, not the last line. Then I compare the two environments, because "works on my machine" almost always means a difference. Common causes are different tool or runtime versions, missing environment variables or secrets, files that are not committed or are in `.gitignore`, case-sensitive paths on Linux, network access to private registries, uncached dependencies being resolved to a newer version because there is no lock file, and resource limits like memory. I reproduce the CI environment locally by running the same container image the job uses, or with `act` for GitHub Actions. The long-term fix is to pin versions, commit lock files, and build inside containers both locally and in CI.

**Key points:**
- First real error; then what is different
- Versions, env vars, uncommitted files, case sensitivity, network, memory
- Reproduce with the same image
- Pin versions, lock files, containerised builds

**Follow-up:** *What does exit code 137 mean?* The process was killed with SIGKILL, usually by the out-of-memory killer, so I check memory limits on the runner or container.

---

### Q44. Scenario: The Jenkins controller is very slow and builds wait a long time in the queue. What do you check?

**Answer (say this):** I separate two problems: a slow controller and not enough agents. For the controller, I check CPU, memory, JVM heap and garbage collection, disk space and I/O on `JENKINS_HOME`, and whether builds are running on the controller itself; they should not, so executors should be zero. I look for jobs with huge logs, too many kept builds without a build discarder, heavy polling instead of webhooks, and slow or outdated plugins. For the queue, I check why items are waiting: no agent with the required label, offline agents, or the cloud or Kubernetes agent limit reached. Fixes include more or auto-scaling agents, webhooks, build retention, removing unused plugins, and tuning the JVM.

**Key points:**
- Controller health: heap/GC, disk, CPU, plugins
- No builds on controller; build discarder; webhooks instead of polling
- Queue reasons: labels, offline agents, capacity caps
- Scale agents; clean plugins and history

**Follow-up:** *How do you make Jenkins easy to rebuild?* Configuration as Code for system settings, Job DSL or Multibranch with Jenkinsfiles for jobs, and shared libraries in Git, so the controller is mostly disposable.

---

### Q45. Scenario: A critical vulnerability is announced in a popular library this morning. How do you respond across 50 services?

**Answer (say this):** First, I find out who is affected quickly. If we store SBOMs for every image, I search them for the library and version, and I also check registry scans and SCA dashboards. That gives a list of affected services and where they run, prioritising internet-facing ones. Then I check exploitability: is the vulnerable function reachable, and are there mitigations such as WAF rules or configuration flags, which I can apply immediately. Next I patch: update the dependency, often with automated Dependabot or Renovate pull requests, let the normal pipeline test, scan and deploy them, and track progress centrally. Finally, I add a pipeline policy so new builds with the vulnerable version are blocked.

**Key points:**
- SBOM search for impact in minutes
- Prioritise exposed services; apply mitigations
- Patch through the normal pipeline, automated PRs
- Block the vulnerable version with a policy

**Follow-up:** *Why go through the normal pipeline in an emergency?* Because a fast, trusted pipeline is the safest emergency path; skipping tests and scans under pressure is how a second incident happens.

---

### Q46. Scenario: You join a team with no CI/CD and 20 microservices deployed by hand. How would you design the CI/CD platform?

**Answer (say this):** I would start small and standardise. First, every service gets a CI pipeline on pull requests: build, unit tests, lint, secret scanning, SAST and SCA, with branch protection. To avoid 20 different pipelines, I create a reusable template, like a GitHub reusable workflow or Jenkins shared library, versioned and owned by a platform team. Next, each merge builds one container image, tagged with version and SHA, scanned, signed and pushed to a registry with immutable tags. For deployment I use GitOps with Argo CD and Helm or Kustomize, with dev and staging automatic and production gated, using OIDC instead of stored keys. Later I add canary releases, quality gates and DORA metrics to guide improvements.

**Key points:**
- Start with CI and branch protection, then CD
- Golden-path templates, versioned and reused
- Build once, scan, sign, immutable tags
- GitOps, environments, OIDC; measure with DORA

**Follow-up:** *How do you get teams to adopt it?* Make the golden path the easiest option, migrate one willing team first, show improved lead time and fewer incidents, and offer documentation and support rather than forcing it.

---

## Final tips for the interview

- Always connect a tool to its **purpose**: speed, safety, repeatability or security.
- For scenarios, use a clear order: **detect, mitigate, communicate, root cause, prevent**.
- Mention trade-offs. Senior answers include "it depends on..." followed by a clear recommendation.
- Use real numbers from your labs or work: "the pipeline went from 25 to 8 minutes", "the Trivy gate blocked a critical CVE".

Back to the module index: [README.md](README.md)
