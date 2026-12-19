# 01 - Concepts: CI/CD and DevSecOps

Each concept is explained in the same format:

- **In simple words** - a short explanation with an analogy
- **How it works** - the main points
- **Example** - a small Jenkinsfile, YAML or command example
- **Why it matters / how it connects** - why you should care and how it links to other concepts

The concepts go from basic to advanced. Read them in order the first time.

---

## Part 1 - Foundations

### What DevOps is

**In simple words:** DevOps is a way of working where the people who build software and the people who run it work as one team, with shared goals and lots of automation. Think of a restaurant where the cooks and the waiters talk all the time, instead of passing notes through a small window.

**How it works:**

- Culture: shared ownership of the product from code to production ("you build it, you run it").
- Automation: build, test, security checks, deployment and infrastructure are automated.
- Measurement: teams measure delivery speed and stability and improve them over time.
- Sharing: knowledge, tools and on-call duty are shared, not owned by one silo.
- Small batches: small, frequent changes are safer than large, rare releases.
- Feedback loops: fast feedback from tests, monitoring and users.

**Example:** A team without DevOps releases every 3 months, with a 40-page manual run book and a weekend outage window. The same team with DevOps merges small pull requests every day; each merge runs tests and security scans automatically and is deployed to production in less than one hour with no downtime.

**Why it matters / how it connects:** CI/CD is the main technical practice that makes DevOps real. Without automation, "small and frequent releases" is impossible. DORA metrics (next concept) are how you prove that DevOps is working.

---

### DORA metrics

**In simple words:** DORA metrics are a small set of numbers that show how well a team delivers software. They come from many years of research by the DevOps Research and Assessment (DORA) group. They are like the health check numbers a doctor uses: a few numbers that tell you a lot.

**How it works:**

- **Deployment frequency** - how often you deploy to production (per day, per week).
- **Lead time for changes** - time from code commit to that code running in production.
- **Change failure rate** - percentage of deployments that cause a failure in production (needing a rollback, hotfix or patch).
- **Failed deployment recovery time** (older name: mean time to restore, MTTR) - how long it takes to recover from a failed deployment.
- Recent DORA reports also track **rework rate** (unplanned deployments to fix user-facing problems) as a fifth stability signal.
- The first two measure **throughput** (speed). The others measure **stability**. Elite teams are good at both at the same time.
- Research shows speed and stability are not a trade-off: small, automated changes improve both.

**Example:** A simple way to measure lead time with Git and your deploy log:

```bash
# Commit time of the change that was deployed
git show -s --format=%cI 3f9c2ab
# 2026-03-10T09:12:00+00:00

# Deployment record from the pipeline: deployed at 2026-03-10T10:02:00+00:00
# Lead time for this change = 50 minutes
```

**Why it matters / how it connects:** Every practice in this module improves at least one DORA metric. CI and fast pipelines improve lead time. Automated tests and quality gates lower change failure rate. Canary deployments and easy rollback lower recovery time.

---

### Continuous Integration (CI)

**In simple words:** Continuous Integration means every developer merges small changes into the main branch often (at least daily), and every change is automatically built and tested. It is like checking your spelling after every sentence instead of after writing the whole book.

**How it works:**

- Developers work on short-lived branches (hours or a few days) or directly on trunk.
- Every push or pull request triggers a pipeline.
- The pipeline compiles the code, runs unit tests, linters and static checks.
- If the pipeline fails, the team fixes it first ("stop the line"). A red main branch is an emergency.
- Branch protection rules require a green pipeline before merge.

**Example:** A minimal CI workflow in GitHub Actions:

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
```

**Why it matters / how it connects:** CI finds bugs minutes after they are written, when they are cheap to fix. It is the base for Continuous Delivery: you cannot deliver safely if you do not know whether your code works.

---

### Continuous Delivery vs Continuous Deployment

**In simple words:** Continuous Delivery means every change that passes the pipeline is **ready** to go to production, but a human presses the button. Continuous Deployment means every change that passes the pipeline **goes** to production automatically, with no human step. Delivery is a train waiting at the station with doors closed; deployment is a train that leaves as soon as it is full.

**How it works:**

| | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Build and unit test on every change | Yes | Yes | Yes |
| Deploy automatically to test/staging | Optional | Yes | Yes |
| Production deploy | Manual, rare | One-click, human approves | Automatic |
| Needs very strong automated tests | Helpful | Yes | Absolutely |

- Continuous Delivery is common in regulated industries (finance, health) where a person must approve.
- Continuous Deployment needs high test coverage, good monitoring, feature flags and automatic rollback.

**Example:** The only difference is often a single approval in the production stage:

```groovy
stage('Deploy to prod') {
    steps {
        // Continuous Delivery: a human must approve
        input message: 'Deploy to production?', ok: 'Deploy'
        sh './deploy.sh prod'
    }
}
```

Remove the `input` step and you have Continuous Deployment.

**Why it matters / how it connects:** Interviewers often ask for this difference. It also decides how you design environments and approvals (covered later).

---

### Pipeline and pipeline stages

**In simple words:** A pipeline is an automated set of steps that takes code from a commit to a running application. Stages are the big phases of the pipeline. It is like a car factory line: each station does one job, and a car only moves forward if the station passes it.

**How it works:** A typical pipeline has these stages:

1. **Checkout** - get the source code for a specific commit.
2. **Build / compile** - compile code and resolve dependencies.
3. **Unit test and lint** - fast tests and code style checks.
4. **Static analysis and security (SAST, SCA, secret scan)** - find bugs and vulnerable libraries.
5. **Package** - create the artifact (JAR, wheel, Docker image, Helm chart).
6. **Scan artifact** - image scan, SBOM, sign.
7. **Publish** - push the artifact to a repository with a unique version.
8. **Deploy to dev/test** - deploy and run integration tests.
9. **Deploy to staging** - run end-to-end, performance and DAST tests.
10. **Approval** (if needed) and **deploy to production** using a safe strategy.
11. **Verify** - smoke tests, monitoring checks; roll back if unhealthy.

- Put the fastest and cheapest checks first ("fail fast").
- Stages can run in parallel when they do not depend on each other.

**Example:** A declarative Jenkinsfile skeleton with these stages:

```groovy
pipeline {
    agent any
    stages {
        stage('Checkout')  { steps { checkout scm } }
        stage('Build')     { steps { sh 'mvn -B -DskipTests package' } }
        stage('Test')      { steps { sh 'mvn -B test' } }
        stage('Package')   { steps { sh 'docker build -t myapp:${GIT_COMMIT} .' } }
        stage('Publish')   { steps { sh 'docker push myapp:${GIT_COMMIT}' } }
        stage('Deploy dev'){ steps { sh './deploy.sh dev ${GIT_COMMIT}' } }
    }
}
```

**Why it matters / how it connects:** Knowing the stage order and why it is ordered that way (fail fast, build once) is one of the most common interview questions.

---

### Build once, promote everywhere

**In simple words:** You build the artifact one time, and you deploy that exact same artifact to dev, test, staging and production. You never rebuild for each environment. It is like a sealed package: the courier moves the same box from warehouse to warehouse; nobody repacks it on the way.

**How it works:**

- The build stage creates one artifact with a unique, immutable version (for example the Git commit SHA).
- The artifact is stored in an artifact repository.
- Each environment deploy pulls the same artifact by version or digest.
- Environment differences (URLs, passwords, replica counts) come from **configuration** outside the artifact: environment variables, ConfigMaps, Secrets, Helm values.
- "Promotion" means marking or copying the same artifact to the next stage, not rebuilding it.

**Example:**

```bash
# Build ONE time
docker build -t ghcr.io/example/shop:1.4.0-3f9c2ab .
docker push ghcr.io/example/shop:1.4.0-3f9c2ab

# Deploy the SAME image everywhere, only config changes
helm upgrade --install shop ./chart -f values-dev.yaml     --set image.tag=1.4.0-3f9c2ab
helm upgrade --install shop ./chart -f values-staging.yaml --set image.tag=1.4.0-3f9c2ab
helm upgrade --install shop ./chart -f values-prod.yaml    --set image.tag=1.4.0-3f9c2ab
```

**Why it matters / how it connects:** If you rebuild for production, you are deploying something that was never tested. Dependencies may have changed between builds. Build once is the reason we need artifact versioning and artifact repositories.

---

### Artifact versioning and immutable tags

**In simple words:** Every artifact gets a unique version name that never points to anything else. Once `1.4.0` is published, it is always the same bytes. It is like a passport number: one number, one person, forever.

**How it works:**

- Common schemes:
  - **Semantic Versioning (SemVer):** `MAJOR.MINOR.PATCH`, for example `2.3.1`. Major = breaking change, minor = new feature, patch = bug fix.
  - **Git SHA:** `3f9c2ab` - unique and traceable to the exact code.
  - **Combined:** `2.3.1-3f9c2ab` or `2.3.1+build.457`.
  - **CalVer:** `2026.03.10` for date-based releases.
- **Mutable tags** such as `latest` or `dev` can move to a new image. They are fine for humans but bad for deployments.
- **Immutable tags:** the registry refuses to overwrite an existing tag (Harbor, ECR, Artifactory and GHCR settings support this).
- **Digest:** a content hash like `sha256:9b2...`. Deploying by digest is the strongest guarantee because it cannot change.
- Store metadata with the artifact: commit, build number, pipeline URL, SBOM, signature.

**Example:** Turn on tag immutability in Amazon ECR and deploy by digest:

```bash
aws ecr put-image-tag-mutability \
  --repository-name shop \
  --image-tag-mutability IMMUTABLE

# Kubernetes manifest using a digest
# image: 123456789012.dkr.ecr.eu-west-1.amazonaws.com/shop@sha256:9b2c1f...
```

**Why it matters / how it connects:** Immutable versions make rollback trivial ("deploy the previous version") and make audits possible ("exactly what is running in production?"). Using `latest` in production is a classic interview red flag.

---

### Artifact repositories (Nexus, Artifactory, Harbor, ECR, GHCR)

**In simple words:** An artifact repository is a storage server for build outputs: libraries, packages and container images. It is like a warehouse with a catalogue, where every box has a label and a history.

**How it works:**

- **Hosted repositories** store your own artifacts (your JARs, your images).
- **Proxy (remote) repositories** cache public sources such as Maven Central, npm or Docker Hub. This makes builds faster and protects you when the public site is down or rate limits you.
- **Group (virtual) repositories** combine hosted and proxy repositories behind one URL.
- Features: access control, retention and cleanup policies, immutability, vulnerability scanning, replication.

| Tool | Type | Notes |
|---|---|---|
| Sonatype Nexus Repository | Universal (Maven, npm, PyPI, Docker, Helm, raw) | Popular self-hosted option, free Community Edition |
| JFrog Artifactory | Universal | Strong enterprise features, Xray for scanning |
| Harbor | Container images, Helm charts (OCI) | CNCF graduated project, built-in Trivy scanning, signing support, replication |
| Amazon ECR | Container images (OCI) | Managed by AWS, IAM-based access, scan on push, lifecycle policies |
| GitHub Container Registry (GHCR) | Container images (OCI) | Works well with GitHub Actions and `GITHUB_TOKEN` |
| GitLab Container Registry / Package Registry | Images and packages | Built into GitLab |

**Example:** Point npm to a Nexus proxy so all packages are cached internally:

```bash
npm config set registry https://nexus.example.com/repository/npm-group/
npm ci
```

**Why it matters / how it connects:** The repository is the "single source of truth" for what can be deployed. It enables build once and promote, rollback, and supply-chain security (scan, sign, SBOM).

---

### Environments and promotion

**In simple words:** An environment is a place where the application runs, such as dev, test, staging and production. Promotion is moving a version from one environment to the next after it passes checks. It is like a student moving from one school grade to the next after passing the exams.

**How it works:**

- **Dev:** fast feedback, may break often.
- **Test / QA:** integration and functional tests.
- **Staging / pre-prod:** as close to production as possible (same infrastructure code, similar data size).
- **Production:** real users.
- Each environment has its own configuration and secrets, but uses the same artifact.
- Infrastructure as Code (Terraform, Helm) keeps environments similar and reduces "it works on staging" surprises.
- Ephemeral (preview) environments can be created per pull request and destroyed after merge.

**Example:** GitHub Actions jobs that target environments:

```yaml
jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: ./deploy.sh staging "${{ github.sha }}"
  deploy-prod:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: ./deploy.sh production "${{ github.sha }}"
```

**Why it matters / how it connects:** Environments give you safe places to find problems before users do. They connect to approvals (next) and to secrets, because each environment can have its own secrets.

---

### Approvals and manual gates

**In simple words:** An approval is a pause in the pipeline where a named person or group must say "yes" before it continues. It is like a second key needed to open a bank vault.

**How it works:**

- **Jenkins:** the `input` step pauses a pipeline and waits for an authorised user.
- **GitHub Actions:** environment protection rules: required reviewers, wait timers, allowed branches, and custom deployment protection rules.
- **GitLab CI:** `when: manual` jobs and protected environments with deployment approvals.
- Good practice: do not hold an executor while waiting; put a timeout on approvals; record who approved (audit trail).
- Separation of duties: the person who wrote the code should not be the only approver in regulated setups.

**Example:** Jenkins approval that does not hold an agent while waiting, with a timeout. The pipeline uses `agent none` at the top, and only the stages that do real work ask for an agent:

```groovy
pipeline {
    agent none
    stages {
        stage('Build') {
            agent { label 'linux' }
            steps { sh 'make build' }
        }
        stage('Approve prod') {
            steps {
                timeout(time: 2, unit: 'HOURS') {
                    input message: 'Deploy to production?', submitter: 'release-managers'
                }
            }
        }
        stage('Deploy prod') {
            agent { label 'linux' }
            steps { sh './deploy.sh prod' }
        }
    }
}
```

**Why it matters / how it connects:** Approvals are the difference between Continuous Delivery and Continuous Deployment. Too many approvals slow down lead time, so mature teams replace manual checks with automated quality gates where they can.

---

## Part 2 - Jenkins

### Jenkins architecture: controller and agents

**In simple words:** Jenkins is an open-source automation server. The **controller** is the brain: it stores job configuration, schedules builds and shows the web UI. **Agents** are the workers that actually run the build steps. It is like a project manager (controller) giving tasks to many workers (agents).

**How it works:**

- **Controller** (old name: master): web UI, job configs, plugins, credentials, build history, queue and scheduling.
- **Agent** (old name: slave): a machine, VM or container that runs builds. Connects to the controller using SSH or the inbound (JNLP / WebSocket) agent protocol.
- **Executor:** a slot on an agent that runs one build at a time. An agent with 4 executors can run 4 builds in parallel.
- **Labels:** tags on agents such as `linux`, `docker`, `maven`. Pipelines ask for a label: `agent { label 'docker' }`.
- **Best practice:** set the controller to **0 executors**, so no build runs on it. Builds on the controller can read its files, including secrets.
- **Plugins** add almost every feature (Git, Pipeline, Kubernetes, Credentials). Too many plugins = upgrade pain and security risk.
- `JENKINS_HOME` holds all state; back it up, or better, define config as code (JCasC).

**Example:** Ask for an agent with a label and a Docker image:

```groovy
pipeline {
    agent { label 'linux && docker' }
    stages {
        stage('Build in container') {
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-21'
                    reuseNode true
                }
            }
            steps { sh 'mvn -B -v' }
        }
    }
}
```

**Why it matters / how it connects:** Scaling Jenkins means adding agents, not making the controller bigger. Kubernetes agents (later) make agents temporary and clean.

---

### Jenkins job types and Multibranch pipelines

**In simple words:** A Jenkins job is a configured task. Modern Jenkins uses **Pipeline** jobs defined in a file in the repository. A **Multibranch Pipeline** automatically creates one pipeline per branch and pull request. It is like a teacher who automatically creates a new folder for every new student.

**How it works:**

- **Freestyle job:** configured with UI forms. Old style, hard to review and version. Avoid for new work.
- **Pipeline job:** the pipeline is written as code (a `Jenkinsfile`).
- **Multibranch Pipeline:** scans a repository; every branch or PR with a `Jenkinsfile` gets its own job.
- **Organization Folder:** scans a whole GitHub organisation or Bitbucket project and creates Multibranch jobs for every repository.
- Triggers: webhooks (best), polling SCM (wasteful), cron, upstream jobs, manual.

**Example:** A webhook-friendly trigger and a cron backup:

```groovy
pipeline {
    agent any
    triggers {
        cron('H 2 * * *')   // nightly run; H spreads load across jobs
    }
    stages {
        stage('Build') { steps { echo "Branch: ${env.BRANCH_NAME}" } }
    }
}
```

**Why it matters / how it connects:** Pipeline as code means the pipeline is reviewed, versioned and rolled back like application code.

---

### Declarative vs scripted pipeline

**In simple words:** Both are ways to write a Jenkinsfile. **Declarative** has a fixed, simple structure (`pipeline { ... }`) and is easy to read. **Scripted** is full Groovy code (`node { ... }`) and is very flexible but harder to maintain. Declarative is a form with fields; scripted is a blank sheet of paper.

**How it works:**

| | Declarative | Scripted |
|---|---|---|
| Starts with | `pipeline { }` | `node { }` |
| Structure | Fixed sections: `agent`, `stages`, `post`, `options`, `environment`, `when` | Any Groovy code |
| Syntax validation | Validated before running | Errors found at runtime |
| Learning curve | Easy | Harder |
| Flexibility | Use `script { }` block for small logic | Full Groovy |
| Restart from stage | Supported | Not supported |
| Recommendation | Default choice | Rare, complex cases or inside shared libraries |

**Example:** The same pipeline in both styles:

```groovy
// Declarative
pipeline {
    agent any
    stages {
        stage('Test') {
            steps { sh 'make test' }
        }
    }
    post {
        failure { echo 'Tests failed' }
    }
}
```

```groovy
// Scripted
node {
    try {
        stage('Test') {
            sh 'make test'
        }
    } catch (err) {
        echo 'Tests failed'
        throw err
    }
}
```

**Why it matters / how it connects:** Interviewers love this question. The safe answer: "I use declarative by default and put complex logic in shared libraries."

---

### Jenkinsfile structure

**In simple words:** A declarative Jenkinsfile has a set of well-known blocks. Once you know them, you can read any Jenkinsfile. It is like the parts of a letter: address, greeting, body, signature.

**How it works:**

- `pipeline` - the root block.
- `agent` - where to run (`any`, `none`, `label`, `docker`, `kubernetes`).
- `options` - timeouts, build discarder, timestamps, disable concurrent builds.
- `parameters` - inputs a user can set when starting a build.
- `environment` - environment variables, including credentials.
- `tools` - tool installations configured in Jenkins (JDK, Maven).
- `triggers` - cron, pollSCM, upstream.
- `stages` / `stage` / `steps` - the work.
- `parallel` - run stages at the same time.
- `when` - run a stage only if a condition is true (branch, tag, expression).
- `post` - actions after the run: `always`, `success`, `failure`, `unstable`, `changed`, `cleanup`.

**Example:** A realistic declarative Jenkinsfile:

```groovy
pipeline {
    agent { label 'docker' }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timestamps()
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: 'RUN_E2E', defaultValue: false, description: 'Run end-to-end tests')
    }

    environment {
        IMAGE = "registry.example.com/shop/api"
        TAG   = "${env.GIT_COMMIT?.take(7) ?: 'local'}"
    }

    stages {
        stage('Build') {
            steps { sh 'make build' }
        }
        stage('Checks') {
            parallel {
                stage('Unit tests') { steps { sh 'make test' } }
                stage('Lint')       { steps { sh 'make lint' } }
            }
        }
        stage('E2E') {
            when { expression { params.RUN_E2E } }
            steps { sh 'make e2e' }
        }
        stage('Publish') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                      echo "$REG_PASS" | docker login registry.example.com -u "$REG_USER" --password-stdin
                      docker build -t "$IMAGE:$TAG" .
                      docker push "$IMAGE:$TAG"
                    '''
                }
            }
        }
    }

    post {
        always  { junit allowEmptyResults: true, testResults: 'reports/**/*.xml' }
        failure { echo "Build failed: ${env.BUILD_URL}" }
        cleanup { cleanWs() }
    }
}
```

Note: the shell script uses single quotes `'''` so that Groovy does not put the password into the command string. The shell reads it from the environment instead.

**Why it matters / how it connects:** Timeouts, build discarders and `post` cleanup are the small details that keep a Jenkins installation healthy. They show maturity in interviews.

---

### Jenkins shared libraries

**In simple words:** A shared library is a Git repository of reusable pipeline code that many Jenkinsfiles can call. It is like a company cookbook: every team uses the same tested recipes instead of writing their own.

**How it works:**

- Folder layout:
  - `vars/` - global steps. `vars/buildApp.groovy` becomes the step `buildApp(...)`. The function is named `call`.
  - `src/` - Groovy classes in packages (for example `src/org/example/Docker.groovy`).
  - `resources/` - non-Groovy files (scripts, templates) loaded with `libraryResource`.
- Configured in Jenkins (Manage Jenkins > System > Global Trusted Pipeline Libraries) with a name and a default version.
- Loaded with `@Library('name@version') _` at the top of the Jenkinsfile.
- **Pin a version** (Git tag) so a library change does not break every pipeline at once.
- Global (trusted) libraries run outside the Groovy sandbox; so library changes need code review.
- Test libraries with tools like JenkinsPipelineUnit.

**Example:** A library step and how a Jenkinsfile uses it:

```groovy
// vars/dockerBuildPush.groovy (in the shared library repository)
def call(Map cfg) {
    String image = cfg.image
    String tag   = cfg.tag
    withCredentials([usernamePassword(credentialsId: cfg.credentialsId,
                                      usernameVariable: 'REG_USER',
                                      passwordVariable: 'REG_PASS')]) {
        sh """
          echo "\$REG_PASS" | docker login ${cfg.registry} -u "\$REG_USER" --password-stdin
          docker build -t ${image}:${tag} .
          docker push ${image}:${tag}
        """
    }
}
```

```groovy
// Jenkinsfile in an application repository
@Library('ci-lib@v1.3.0') _

pipeline {
    agent { label 'docker' }
    stages {
        stage('Publish') {
            steps {
                dockerBuildPush(registry: 'registry.example.com',
                                image: 'registry.example.com/shop/api',
                                tag: env.GIT_COMMIT.take(7),
                                credentialsId: 'registry-creds')
            }
        }
    }
}
```

**Why it matters / how it connects:** Shared libraries give you consistency, one place to fix bugs and one place to add security checks for hundreds of pipelines. GitHub Actions reusable workflows and GitLab `include` solve the same problem.

---

### Jenkins credentials

**In simple words:** Jenkins has a built-in safe for passwords, tokens, SSH keys and certificates. Pipelines refer to a secret by its ID and never see it in plain text in the code. It is like a hotel safe: you know the box number, not what is inside other boxes.

**How it works:**

- Credential types: Username with password, Secret text, Secret file, SSH username with private key, Certificate.
- Scopes: **System** (only for Jenkins itself), **Global** (all jobs), and **Folder-level** credentials (only jobs in that folder). Use folder scope to limit access.
- Use in pipelines with `withCredentials` or `environment { X = credentials('id') }`.
- Jenkins masks known secret values in the console log, but masking is not perfect (for example, base64 or split values are not masked).
- Better: store secrets in an external manager (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault) and fetch them at runtime, or use short-lived cloud credentials.
- Never use Groovy string interpolation (`"${PASSWORD}"`) for secrets in `sh` steps; use single quotes so the shell expands the variable.

**Example:**

```groovy
pipeline {
    agent any
    environment {
        // Creates SONAR_TOKEN (secret text)
        SONAR_TOKEN = credentials('sonar-token')
    }
    stages {
        stage('Deploy') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'deploy-key',
                                                   keyFileVariable: 'KEY_FILE',
                                                   usernameVariable: 'SSH_USER')]) {
                    sh 'ssh -i "$KEY_FILE" -o StrictHostKeyChecking=yes "$SSH_USER"@app01.example.com "sudo systemctl restart shop"'
                }
            }
        }
    }
}
```

**Why it matters / how it connects:** Leaked CI credentials are one of the most common causes of supply-chain attacks. This connects to secret scanning and OIDC later in this module.

---

### Jenkins Kubernetes agents

**In simple words:** With the Kubernetes plugin, Jenkins creates a new pod for each build, runs the build inside it and deletes the pod at the end. It is like hiring a fresh worker for every task who leaves when finished, so nothing is left behind.

**How it works:**

- The controller talks to the Kubernetes API and creates an agent pod per build.
- The pod always has a `jnlp` container (the agent) plus any tool containers you define (maven, node, kaniko).
- `container('maven') { sh '...' }` runs a step inside a specific container. All containers share the workspace volume.
- Benefits: clean builds, elastic scaling, no idle VMs, different tools per pipeline.
- Considerations: pod start time, caching (use a persistent volume or a remote cache), and building images without Docker-in-Docker (use Kaniko, BuildKit rootless or Buildah).
- Give pods resource requests/limits and a dedicated service account with minimal permissions.

**Example:**

```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: jenkins-agent
  containers:
    - name: maven
      image: maven:3.9-eclipse-temurin-21
      command: ["sleep"]
      args: ["infinity"]
      resources:
        requests: { cpu: "500m", memory: "1Gi" }
        limits:   { memory: "2Gi" }
'''
        }
    }
    stages {
        stage('Build') {
            steps {
                container('maven') {
                    sh 'mvn -B package'
                }
            }
        }
    }
}
```

**Why it matters / how it connects:** This is the modern way to run Jenkins at scale. It also connects to the Kubernetes module (`../07-Kubernetes/`).

---

### Securing Jenkins

**In simple words:** Jenkins has access to source code, secrets and production, so it is a top target for attackers. Securing it means locking every door: who can log in, what they can do, what plugins run and where builds run.

**How it works:**

- **Authentication:** use SSO (LDAP, SAML, OIDC). No anonymous access. No shared admin account.
- **Authorization:** Role-Based Strategy or Matrix-based security; give least privilege; use folders to separate teams.
- **Controller:** 0 executors; builds only on agents.
- **Plugins:** install only what you need; update often; check the Jenkins security advisories; remove unused plugins.
- **Update Jenkins core:** use the LTS line and patch quickly (there have been critical CVEs, such as file-read issues in the CLI).
- **Credentials:** folder scope, external secret managers, short-lived tokens, rotate regularly.
- **Script security:** keep the Groovy sandbox on; approve scripts carefully; avoid giving "Overall/Administer" or "Run Scripts" to many people.
- **Network:** HTTPS only, controller not exposed to the internet, agent-to-controller security enabled.
- **Configuration as Code (JCasC):** configuration in Git, reviewed and reproducible.
- **Audit:** audit-trail plugin, logs sent to a central place.
- **Untrusted pull requests:** do not run builds from forks with access to secrets.

**Example:** A small piece of Jenkins Configuration as Code (JCasC):

```yaml
jenkins:
  numExecutors: 0
  securityRealm:
    local:
      allowsSignup: false
  authorizationStrategy:
    globalMatrix:
      entries:
        - group:
            name: "authenticated"
            permissions:
              - "Overall/Read"
        - group:
            name: "jenkins-admins"
            permissions:
              - "Overall/Administer"
```

**Why it matters / how it connects:** A compromised CI server can push malware into every product you ship. This is part of software supply-chain security, which DevSecOps covers.

---

## Part 3 - GitHub Actions

### GitHub Actions: workflows, jobs, steps

**In simple words:** GitHub Actions is the CI/CD system built into GitHub. A **workflow** is a YAML file in `.github/workflows/`. A workflow has **jobs**, and each job has **steps**. It is like a recipe book (workflow) with recipes (jobs) and instructions (steps).

**How it works:**

- **Events** (`on:`) start a workflow: `push`, `pull_request`, `workflow_dispatch` (manual button), `schedule` (cron), `release`, `workflow_call` (called by another workflow).
- **Jobs** run in parallel by default, each on a fresh runner. Use `needs:` to make one job wait for another.
- **Steps** run in order in the same runner and share the file system. A step is either `run:` (shell command) or `uses:` (an action).
- **Actions** are reusable units from the Marketplace or your own repository, such as `actions/checkout@v4`.
- **Contexts and expressions:** `${{ github.sha }}`, `${{ secrets.NAME }}`, `${{ matrix.os }}`, `if:` conditions.
- **Outputs and artifacts:** pass small values between jobs with `outputs`; pass files with `actions/upload-artifact` and `actions/download-artifact`.
- **Concurrency:** `concurrency:` cancels older runs on the same branch.
- **Permissions:** `permissions:` limits what the automatic `GITHUB_TOKEN` can do. Default it to read-only.

**Example:**

```yaml
name: build
on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: build-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install -r requirements.txt
      - run: pytest -q

  package:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.version }}
    steps:
      - uses: actions/checkout@v4
      - id: ver
        run: echo "version=1.0.${{ github.run_number }}" >> "$GITHUB_OUTPUT"
      - run: tar czf app.tgz src/
      - uses: actions/upload-artifact@v4
        with:
          name: app
          path: app.tgz
```

**Why it matters / how it connects:** GitHub Actions is now the most common CI tool for projects on GitHub. The same ideas (stages, artifacts, secrets) apply as in Jenkins, only the syntax changes.

---

### GitHub Actions runners

**In simple words:** A runner is the machine that runs a job. GitHub can give you one (GitHub-hosted), or you can run your own (self-hosted). It is like renting a car (hosted) vs owning your own car (self-hosted).

**How it works:**

- **GitHub-hosted runners:** `ubuntu-latest`, `windows-latest`, `macos-latest`, plus ARM and larger runners. A fresh VM for every job, then destroyed. Free minutes for public repositories.
- **Self-hosted runners:** your own VM, server or Kubernetes pod. Use when you need private network access, special hardware (GPU), or lower cost at high volume.
- **Actions Runner Controller (ARC):** runs self-hosted runners as auto-scaling pods in Kubernetes using runner scale sets.
- **Labels** choose a runner: `runs-on: [self-hosted, linux, x64]`.
- **Security:** never attach persistent self-hosted runners to public repositories; a pull request from a fork could run code on your machine. Prefer ephemeral (one job then destroyed) runners.

**Example:**

```yaml
jobs:
  deploy-internal:
    runs-on: [self-hosted, linux, prod-network]
    steps:
      - run: ./deploy-internal.sh
```

**Why it matters / how it connects:** Runner choice affects speed, cost and security. This is the GitHub Actions version of Jenkins agents.

---

### GitHub Actions secrets and variables

**In simple words:** Secrets are encrypted values (tokens, passwords) that workflows can use without showing them in code or logs. Variables are non-secret settings. It is like a locked drawer for secrets and a notice board for normal settings.

**How it works:**

- Levels: **organization**, **repository** and **environment** secrets. Environment secrets are only available to jobs that use that environment (and pass its protection rules).
- Use as `${{ secrets.MY_TOKEN }}`; non-secret configuration as `${{ vars.MY_SETTING }}`.
- Secrets are masked in logs. If you build a new secret value at runtime, mask it with `echo "::add-mask::$VALUE"`.
- Secrets are **not** passed to workflows triggered by pull requests from forks (except with `pull_request_target`, which is dangerous if you check out untrusted code).
- `GITHUB_TOKEN` is created automatically for each run and expires after the job. Limit it with `permissions:`.
- Prefer OIDC (next concept) over long-lived cloud keys stored as secrets.

**Example:**

```yaml
jobs:
  notify:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Call API with a secret
        env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: curl -fsS -H "Authorization: Bearer $API_TOKEN" https://api.example.com/deployments
```

Pass secrets through `env:` and use the shell variable. Do not paste `${{ secrets.X }}` directly into the middle of a script.

**Why it matters / how it connects:** Secret handling is a common interview topic and a common real-world incident cause.

---

### OIDC from CI to the cloud

**In simple words:** With OpenID Connect (OIDC), the pipeline proves who it is to the cloud provider with a short-lived signed token, and gets temporary cloud credentials. No long-lived access keys are stored anywhere. It is like a visitor badge that is printed at the door, valid for one hour, and only for one building.

**How it works:**

1. The workflow asks GitHub for an OIDC token (needs `permissions: id-token: write`).
2. The token contains claims: repository, branch, environment, workflow (in the `sub` claim and others).
3. The cloud (AWS IAM, Azure Entra ID, Google Cloud Workload Identity Federation) trusts GitHub's OIDC issuer `https://token.actions.githubusercontent.com`.
4. A trust policy says which `sub` values are allowed, for example only `repo:example/shop:environment:production`.
5. The cloud returns temporary credentials (valid for minutes to hours).

- GitLab CI (`id_tokens:`), Jenkins (with plugins) and other CI tools support the same pattern.
- Always restrict the `sub` claim. A trust policy that allows any repository is a serious security hole.

**Example:** GitHub Actions to AWS with OIDC:

```yaml
permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy-prod
          aws-region: eu-west-1
      - run: aws sts get-caller-identity
```

The IAM role trust policy condition:

```json
{
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:example/shop:environment:production"
    }
  }
}
```

**Why it matters / how it connects:** OIDC removes the most valuable secret from CI: long-lived cloud keys. It is the current best practice and a strong interview point.

---

### Reusable workflows and composite actions

**In simple words:** A reusable workflow is a complete workflow that other workflows can call, like a function. A composite action bundles several steps into one step. Both stop teams copying and pasting the same YAML everywhere.

**How it works:**

- **Reusable workflow:** has `on: workflow_call` with `inputs`, `secrets` and `outputs`. Called at the **job** level with `uses: org/repo/.github/workflows/file.yml@ref`.
- **Composite action:** an `action.yml` with `runs: using: composite`. Called at the **step** level.
- Pass secrets explicitly or with `secrets: inherit`.
- Pin by tag or commit SHA so changes are controlled.
- Similar to Jenkins shared libraries and GitLab `include:` / CI/CD components.

**Example:** A reusable workflow and a caller:

```yaml
# .github/workflows/docker-build.yml  (in repository example/ci-templates)
name: docker-build
on:
  workflow_call:
    inputs:
      image:
        type: string
        required: true
    outputs:
      digest:
        value: ${{ jobs.build.outputs.digest }}

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: push
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: ${{ inputs.image }}:${{ github.sha }}
```

```yaml
# .github/workflows/release.yml  (in an application repository)
name: release
on:
  push:
    branches: [main]
jobs:
  image:
    uses: example/ci-templates/.github/workflows/docker-build.yml@v2
    permissions:
      contents: read
      packages: write
    with:
      image: ghcr.io/example/shop
```

**Why it matters / how it connects:** Platform teams use reusable workflows to give every team a secure "golden path" pipeline with built-in scans.

---

### Matrix builds

**In simple words:** A matrix runs the same job many times with different settings, such as several language versions or operating systems. It is like testing a recipe in three different ovens at the same time.

**How it works:**

- Define `strategy.matrix` with lists; GitHub creates one job per combination.
- `include` adds extra combinations; `exclude` removes some.
- `fail-fast: false` lets all combinations finish even if one fails.
- `max-parallel` limits how many run at once.

**Example:**

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest]
        python: ["3.11", "3.12", "3.13"]
        exclude:
          - os: windows-latest
            python: "3.11"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
      - run: pip install -r requirements.txt
      - run: pytest -q
```

This creates 5 jobs (6 combinations minus 1 excluded).

**Why it matters / how it connects:** Matrix builds test compatibility without writing duplicate jobs. In Jenkins the same idea is the `matrix` directive; in GitLab it is `parallel: matrix:`.

---

### Caching dependencies

**In simple words:** Caching saves downloaded dependencies between runs so the next run does not download them again. It is like keeping your tools in the car instead of buying new ones for every job.

**How it works:**

- `actions/cache` stores a directory under a **key**. If the key matches, it is restored.
- The key usually includes a hash of the lock file: `hashFiles('**/package-lock.json')`. When the lock file changes, a new cache is created.
- `restore-keys` give a partial match fallback.
- Many setup actions have built-in caching: `actions/setup-node` with `cache: npm`, `actions/setup-python` with `cache: pip`, `actions/setup-java` with `cache: maven`.
- Docker layer cache: `docker/build-push-action` with `cache-from: type=gha` and `cache-to: type=gha,mode=max`.
- Never cache secrets. Caches from the default branch can be read by pull request branches.

**Example:**

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 22
      cache: npm
  - run: npm ci

  - uses: actions/cache@v4
    with:
      path: ~/.cache/my-tool
      key: ${{ runner.os }}-mytool-${{ hashFiles('tool.lock') }}
      restore-keys: |
        ${{ runner.os }}-mytool-
```

**Why it matters / how it connects:** Caching is usually the biggest and easiest win when a pipeline is slow. In Jenkins, the same effect comes from persistent agent workspaces, a local Nexus proxy, or a remote build cache.

---

## Part 4 - GitLab CI

### GitLab CI basics

**In simple words:** GitLab CI/CD is the pipeline system built into GitLab. You define it in a file called `.gitlab-ci.yml` in the repository root. Jobs are grouped into stages; stages run in order and jobs inside a stage run in parallel.

**How it works:**

- `stages:` lists the order, for example `build`, `test`, `deploy`.
- Each top-level key that is not a keyword is a **job**. A job has `stage`, `image`, `script`.
- **GitLab Runner** executes jobs. Executors: Docker, Kubernetes, shell, and others. GitLab.com offers hosted runners.
- `rules:` decides when a job runs (branch, merge request, changed files). It replaces the older `only/except`.
- `needs:` lets a job start as soon as the jobs it depends on finish, building a DAG instead of waiting for the whole stage.
- `artifacts:` passes files to later jobs; `cache:` keeps dependencies between pipelines.
- `environment:` tracks deployments; `when: manual` creates a manual gate; protected environments add approvals.
- Variables: project, group and instance **CI/CD variables**, with options "masked" and "protected" (only for protected branches).
- Reuse: `include:` (local, project, remote, template, CI/CD component) and `extends:`.
- Built-in security templates (SAST, Dependency Scanning, Secret Detection, Container Scanning, DAST) can be included.

**Example:**

```yaml
stages:
  - build
  - test
  - package
  - deploy

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

build:
  stage: build
  image: node:22
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/]
  script:
    - npm ci --cache .npm --prefer-offline
    - npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 week

unit-test:
  stage: test
  image: node:22
  needs: [build]
  script:
    - npm ci
    - npm test

docker-image:
  stage: package
  image: docker:27
  services: [docker:27-dind]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$IMAGE" .
    - docker push "$IMAGE"

deploy-prod:
  stage: deploy
  image: alpine:3.20
  environment:
    name: production
    url: https://shop.example.com
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  script:
    - ./deploy.sh production "$CI_COMMIT_SHORT_SHA"

include:
  - template: Jobs/Secret-Detection.gitlab-ci.yml
```

**Why it matters / how it connects:** Many companies use GitLab end to end. The concepts map directly: stage = stage, job = job, runner = agent, CI/CD variables = secrets, `include` = shared library.

**Quick mapping between the three tools:**

| Concept | Jenkins | GitHub Actions | GitLab CI |
|---|---|---|---|
| Pipeline file | `Jenkinsfile` | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| Worker | Agent | Runner | Runner |
| Unit of work | Stage / step | Job / step | Job |
| Secrets | Credentials | Secrets | CI/CD variables (masked, protected) |
| Reuse | Shared library | Reusable workflow, composite action | `include`, `extends`, CI/CD components |
| Manual gate | `input` | Environment required reviewers | `when: manual`, protected environments |
| Matrix | `matrix` directive | `strategy.matrix` | `parallel: matrix:` |

---

## Part 5 - Testing and quality

### Testing strategy and the test pyramid

**In simple words:** A good pipeline runs many small fast tests, fewer medium tests and very few slow end-to-end tests. This shape is called the test pyramid. It is like checking each brick (unit), then each wall (integration), then walking through the finished house once (end-to-end).

**How it works:**

- **Unit tests:** test one function or class, no network or database. Milliseconds each. Run on every commit.
- **Integration tests:** test components together (app + real database in a container, app + message queue). Seconds each. Tools: Testcontainers, Docker Compose.
- **Contract tests:** check that a service and its consumers agree on the API (for example Pact). Useful for microservices.
- **End-to-end (E2E) tests:** test the full system like a user, through the UI or public API (Playwright, Cypress, Selenium). Minutes. Run on staging or before release.
- **Non-functional tests:** performance (k6, JMeter, Gatling), security (DAST), accessibility.
- **Smoke tests:** a few quick checks right after deploy ("is the home page up, can I log in").
- "Shift left": run tests as early as possible; "shift right": test and observe in production (canary analysis, synthetic monitoring).

**Example:** Fast tests on every PR, slow tests only on main:

```yaml
jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make unit-test
  integration:
    needs: unit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker compose -f compose.test.yml up -d
      - run: make integration-test
  e2e:
    if: github.ref == 'refs/heads/main'
    needs: integration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npx playwright install --with-deps && npx playwright test
```

**Why it matters / how it connects:** The test pyramid controls both pipeline speed and change failure rate. Too many E2E tests make pipelines slow and flaky.

---

### Quality gates and SonarQube

**In simple words:** A quality gate is a rule that the pipeline checks automatically, such as "test coverage on new code must be at least 80 percent" or "no new critical bugs". If the rule fails, the pipeline stops. It is like a security guard who only lets in people with a valid ticket.

**How it works:**

- **SonarQube** (self-hosted) and **SonarQube Cloud** (formerly SonarCloud) analyse code for bugs, code smells, security hotspots, duplication and coverage.
- A quality gate is a set of conditions, usually on **new code** ("clean as you code"), so old technical debt does not block every change.
- The pipeline runs the scanner, waits for the result, and fails if the gate fails.
- Other gates: minimum coverage, zero failing tests, no critical vulnerabilities from scanners, linting, license policy, performance budget.
- Gates must be fast and reliable; a gate that is often wrong gets ignored or disabled.

**Example:** Jenkins with the SonarQube Scanner plugin:

```groovy
stage('SonarQube analysis') {
    steps {
        withSonarQubeEnv('sonarqube') {
            sh 'mvn -B verify sonar:sonar'
        }
    }
}
stage('Quality gate') {
    steps {
        timeout(time: 10, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
```

**Why it matters / how it connects:** Quality gates replace slow manual reviews with automatic, consistent checks. They make Continuous Delivery and Continuous Deployment safe.

---

### Flaky tests

**In simple words:** A flaky test sometimes passes and sometimes fails with the same code. It is like a smoke alarm that rings randomly: soon nobody trusts it.

**How it works:**

- Common causes: timing and `sleep` calls, test order dependency, shared state or data, real network calls, time zones and dates, random data, resource limits on runners.
- Detect: re-run failed tests and record which ones pass on retry; track failure rates per test.
- Handle: quarantine (move to a non-blocking job) with a ticket and an owner, then fix the root cause.
- Fix: use explicit waits instead of sleeps, isolate test data, mock external services, use Testcontainers for real dependencies.
- Automatic retries hide problems; use them only as a short-term measure and report them.

**Example:** Retry once with pytest and mark the test so it is visible:

```bash
pip install pytest-rerunfailures
pytest --reruns 1 --reruns-delay 2 -q
```

**Why it matters / how it connects:** Flaky tests destroy trust in the pipeline. People start clicking "re-run" without looking, and real failures get through.

---

## Part 6 - DevSecOps

### What DevSecOps is

**In simple words:** DevSecOps means security is built into every step of the pipeline and is a shared responsibility, not a final check by a separate team just before release. It is like building a house with locks and smoke alarms from the start instead of adding them after people move in.

**How it works:**

- **Shift left:** find security problems early (in the IDE, in the pull request).
- **Automate:** security scans run in the pipeline on every change.
- **Gate on risk:** block only on serious, fixable issues; report the rest. This keeps the pipeline usable.
- **Secure the supply chain:** know what is in your software (SBOM), prove where it came from (provenance, signing), and protect the build system itself.
- Frameworks: OWASP Top 10, OWASP SAMM, NIST SSDF, and **SLSA** (Supply-chain Levels for Software Artifacts).

**Example:** Where each security check fits:

| Pipeline stage | Security check |
|---|---|
| Developer laptop | Pre-commit secret scanning, IDE linters |
| Pull request | SAST, SCA, secret scanning, IaC scanning |
| Build / package | Image scanning, SBOM, signing, provenance |
| Deploy | Policy gate (signature verified, no critical CVEs), admission control |
| Running | DAST, runtime security, continuous re-scanning for new CVEs |

**Why it matters / how it connects:** Attacks on dependencies and build systems are now common. Interviewers expect you to know where each tool fits.

---

### SAST (Static Application Security Testing)

**In simple words:** SAST reads your source code without running it, and finds dangerous patterns such as SQL injection or hard-coded passwords. It is like a proofreader looking for dangerous sentences in a book before it is printed.

**How it works:**

- Runs on source code, early in the pipeline (pull request).
- Tools: Semgrep, CodeQL (GitHub code scanning), SonarQube security rules, Checkmarx, Fortify, Snyk Code, GitLab SAST.
- Pros: early, points to the exact line. Cons: false positives, cannot see runtime configuration.
- Results often uploaded in **SARIF** format so they appear in the pull request.

**Example:**

```yaml
jobs:
  semgrep:
    runs-on: ubuntu-latest
    container:
      image: semgrep/semgrep
    steps:
      - uses: actions/checkout@v4
      - run: semgrep scan --config auto --error
```

**Why it matters / how it connects:** SAST finds bugs in **your** code. SCA (next) finds problems in **other people's** code that you use.

---

### SCA (Software Composition Analysis)

**In simple words:** SCA checks the open-source libraries you depend on for known vulnerabilities (CVEs) and license problems. Most modern applications are 70 - 90 percent open-source code. It is like checking a list of product recalls for every ingredient in your kitchen.

**How it works:**

- Reads lock files and manifests (`package-lock.json`, `pom.xml`, `requirements.txt`, `go.sum`), including transitive (indirect) dependencies.
- Matches them against vulnerability databases (NVD, GitHub Advisory Database, OSV).
- Tools: Dependabot (alerts and update PRs), Renovate, Snyk Open Source, OWASP Dependency-Check, Trivy (`trivy fs`), Grype, GitLab Dependency Scanning, JFrog Xray.
- Prioritise with severity (CVSS), exploitability (EPSS, CISA KEV list) and reachability (is the vulnerable function actually used?).
- Check licenses too (for example, block strong copyleft licenses if company policy requires).

**Example:** Dependabot configuration:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: npm
    directory: "/"
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

**Why it matters / how it connects:** Many real breaches came from vulnerable libraries (for example Log4Shell in 2021) or malicious packages. SCA plus SBOM tells you quickly whether you are affected.

---

### DAST (Dynamic Application Security Testing)

**In simple words:** DAST attacks a running application from the outside, like a real attacker would, to find problems such as missing security headers, injection or weak authentication. It is like a guard testing every door and window of a finished building.

**How it works:**

- Runs against a deployed environment (test or staging), not source code.
- Tools: OWASP ZAP (now "ZAP by Checkmarx"), Burp Suite, Nuclei, GitLab DAST.
- **Baseline scan:** passive, fast, safe for CI. **Full scan:** active attacks, slower, only on non-production.
- Finds runtime and configuration issues that SAST cannot see. Harder to map to a line of code.

**Example:**

```yaml
jobs:
  dast:
    runs-on: ubuntu-latest
    steps:
      - name: ZAP baseline scan against staging
        run: |
          docker run --rm -v "$PWD:/zap/wrk" ghcr.io/zaproxy/zaproxy:stable \
            zap-baseline.py -t https://staging.example.com -r zap-report.html
```

**Why it matters / how it connects:** SAST + SCA + DAST together cover your code, your libraries and your running app.

---

### Secret scanning

**In simple words:** Secret scanning looks for passwords, API keys and tokens that were accidentally committed to code or printed in logs. It is like checking every letter before you post it, to make sure you did not put your bank PIN inside.

**How it works:**

- **Before commit:** pre-commit hooks with gitleaks or detect-secrets.
- **On push:** GitHub secret scanning and **push protection** (blocks the push), GitLab Secret Detection, TruffleHog, gitleaks in CI.
- **History:** scan the whole Git history, because deleted secrets are still in old commits.
- If a secret leaks: **revoke and rotate it first**, then clean history, then find the root cause. Deleting the commit is not enough; assume it was copied.

**Example:**

```yaml
jobs:
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Run gitleaks
        run: |
          docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:latest \
            detect --source /repo --redact --exit-code 1
```

**Why it matters / how it connects:** Leaked credentials are one of the most common causes of cloud breaches. OIDC and short-lived credentials reduce the damage when something leaks.

---

### Container image scanning

**In simple words:** Image scanning checks every package inside a container image (OS packages and language libraries) for known vulnerabilities and misconfigurations. It is like an X-ray of a suitcase at the airport.

**How it works:**

- Tools: **Trivy**, Grype, Docker Scout, Snyk Container, Harbor (built-in Trivy), ECR scanning (basic and enhanced with Amazon Inspector), Clair.
- Scan in CI before push, and again in the registry on a schedule, because new CVEs are published every day.
- Gate on severity: fail on `CRITICAL` (and maybe `HIGH`) that have a fix available (`--ignore-unfixed`).
- Reduce findings with small base images (distroless, Alpine, Chainguard/Wolfi, slim images) and multi-stage builds.
- Trivy also scans IaC (Terraform, Kubernetes YAML), file systems and Git repositories.

**Example:**

```bash
trivy image --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 ghcr.io/example/shop:3f9c2ab
```

**Why it matters / how it connects:** A secure app in an insecure base image is still insecure. Image scanning is a standard gate before publishing.

---

### SBOM (Software Bill of Materials)

**In simple words:** An SBOM is a complete list of all the components (and their versions) inside your software. It is like the ingredient list on a food package.

**How it works:**

- Standard formats: **SPDX** and **CycloneDX** (both JSON or XML).
- Generate with Syft, Trivy, Docker BuildKit (`--sbom=true`), or build plugins (CycloneDX Maven plugin).
- Store the SBOM with the artifact, often attached to the image as an **attestation** in the registry.
- When a new CVE appears, search all SBOMs to find which services are affected, in minutes.
- Increasingly required by regulation and customers (for example, US federal software rules and the EU Cyber Resilience Act).

**Example:**

```bash
# Generate an SBOM in CycloneDX format with Syft
syft ghcr.io/example/shop:3f9c2ab -o cyclonedx-json > sbom.cdx.json

# Or with Trivy
trivy image --format spdx-json --output sbom.spdx.json ghcr.io/example/shop:3f9c2ab

# Scan the SBOM later for new vulnerabilities
grype sbom:./sbom.cdx.json
```

**Why it matters / how it connects:** SBOM answers "what is inside?". Signing (next) answers "who built it and was it changed?".

---

### Signing artifacts with cosign

**In simple words:** Signing puts a digital seal on an artifact. Before deploying, you check the seal to prove the image came from your pipeline and was not changed. It is like a wax seal on an old letter.

**How it works:**

- **Sigstore** is an open-source project for signing. **cosign** is its tool for container images and other OCI artifacts.
- **Keyless signing:** in CI, cosign uses the pipeline's OIDC identity to get a short-lived certificate from **Fulcio**; the signature is recorded in the **Rekor** transparency log. No private key to protect.
- **Key-based signing:** `cosign generate-key-pair` and keep the private key in a KMS or secret store.
- Always sign the **digest**, not a tag, because tags can move.
- **Attestations:** signed statements about the image, such as SBOM or SLSA **provenance** (how and where it was built).
- Verification happens at deploy time by a policy engine (Kyverno, Sigstore policy-controller, Connaisseur, OPA Gatekeeper with external data).

**Example:** Keyless signing in GitHub Actions and verification:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write

steps:
  - uses: sigstore/cosign-installer@v3
  - name: Sign image by digest
    env:
      DIGEST: ${{ steps.push.outputs.digest }}
    run: cosign sign --yes ghcr.io/example/shop@"$DIGEST"
```

```bash
cosign verify ghcr.io/example/shop@sha256:9b2c1f... \
  --certificate-identity-regexp 'https://github.com/example/shop/.github/workflows/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

**Why it matters / how it connects:** Signing plus verification stops someone from pushing a malicious image to your registry and getting it deployed. It is a key part of SLSA.

---

### Policy gates and policy as code

**In simple words:** Policy as code means writing security and compliance rules as code that a computer checks automatically. A policy gate blocks a deploy that breaks the rules. It is like a building inspector with a written checklist that never gets tired.

**How it works:**

- In the pipeline: Conftest (OPA/Rego) checks Kubernetes YAML, Terraform plans and Dockerfiles; Checkov and Trivy check IaC.
- In the cluster (admission control): **Kyverno**, **OPA Gatekeeper** or Kubernetes built-in **ValidatingAdmissionPolicy** (CEL) reject resources that break policy.
- Example rules: images only from approved registries; images must be signed; no `latest` tag; no privileged containers; resource limits required.
- Start in **audit** mode (report only), then move to **enforce** mode.

**Example:** Kyverno policy that requires signed images from your registry:

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-signed-images
spec:
  validationFailureAction: Enforce
  webhookTimeoutSeconds: 30
  rules:
    - name: verify-cosign-signature
      match:
        any:
          - resources:
              kinds: [Pod]
      verifyImages:
        - imageReferences:
            - "ghcr.io/example/*"
          attestors:
            - entries:
                - keyless:
                    subject: "https://github.com/example/*"
                    issuer: "https://token.actions.githubusercontent.com"
                    rekor:
                      url: https://rekor.sigstore.dev
```

**Why it matters / how it connects:** Pipeline gates can be bypassed if someone deploys by hand. Cluster admission policies are the last line of defence and enforce the rules for everyone.

---

## Part 7 - Releasing safely

### Deployment vs release

**In simple words:** **Deploying** means putting new code on servers. **Releasing** means letting users actually use the new feature. With modern techniques you can deploy without releasing. It is like delivering a new shop sign at night (deploy) but only uncovering it in the morning (release).

**How it works:**

- Deploy: new version running in production.
- Release: traffic or users exposed to the change.
- Tools to separate them: blue-green switch, canary traffic split, feature flags, dark launches.

**Example:** Code is deployed with a feature turned off:

```python
if flags.is_enabled("new-checkout", user_id=user.id):
    return new_checkout(cart)
return old_checkout(cart)
```

**Why it matters / how it connects:** Separating deploy from release reduces risk and lets you deploy many times a day without changing user experience until you are ready.

---

### Rolling deployment

**In simple words:** A rolling deployment replaces old instances with new ones a few at a time, until all are new. It is like changing the tyres of a bus one by one while it stays in service.

**How it works:**

- Default strategy in Kubernetes Deployments (`RollingUpdate`).
- `maxSurge`: how many extra new pods can be created above the desired count.
- `maxUnavailable`: how many pods can be unavailable during the update.
- **Readiness probes** decide when a new pod gets traffic. Without good probes, rolling updates send traffic to broken pods.
- Old and new versions run at the same time for a while, so they must be compatible (API and database).
- Rollback: `kubectl rollout undo`.

**Example:**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: shop
  template:
    metadata:
      labels:
        app: shop
    spec:
      containers:
        - name: shop
          image: ghcr.io/example/shop:1.4.0-3f9c2ab
          readinessProbe:
            httpGet:
              path: /healthz/ready
              port: 8080
            periodSeconds: 5
```

```bash
kubectl rollout status deployment/shop --timeout=5m
kubectl rollout undo deployment/shop
```

**Why it matters / how it connects:** Rolling is simple and needs no extra capacity, but you cannot test the new version with real traffic before all users get it.

---

### Blue-green deployment

**In simple words:** You run two identical environments: blue (current) and green (new). You deploy to green, test it, then switch all traffic from blue to green at once. Rollback is switching back. It is like having two stages in a theatre: you prepare the next show on the second stage, then turn the audience's chairs.

**How it works:**

- Needs double capacity during the switch.
- Traffic switch at the load balancer, DNS, Kubernetes Service selector or ingress.
- Instant rollback: switch traffic back to blue (as long as blue is still running).
- Database must work with both versions (see expand-contract).
- Tools: Argo Rollouts (`blueGreen` strategy), AWS CodeDeploy, load balancer target groups.

**Example:** Switch a Kubernetes Service from blue to green:

```bash
kubectl apply -f shop-green-deployment.yaml
kubectl rollout status deployment/shop-green
# smoke test green through an internal preview service, then switch:
kubectl patch service shop -p '{"spec":{"selector":{"app":"shop","color":"green"}}}'
# rollback if needed:
kubectl patch service shop -p '{"spec":{"selector":{"app":"shop","color":"blue"}}}'
```

**Why it matters / how it connects:** Blue-green gives the fastest rollback, at the cost of extra infrastructure.

---

### Canary deployment

**In simple words:** A canary sends a small percentage of real traffic (for example 5 percent) to the new version, watches metrics, and increases traffic step by step if all looks healthy. The name comes from canaries that miners used to detect gas early.

**How it works:**

- Steps such as 5% > 25% > 50% > 100%, with pauses for analysis.
- Compare error rate, latency and business metrics between canary and stable.
- **Automated canary analysis:** a tool queries Prometheus or Datadog and promotes or aborts automatically.
- Traffic split with a service mesh (Istio, Linkerd), ingress controller (NGINX, Gateway API), or cloud load balancer.
- Tools: **Argo Rollouts**, **Flagger**, Spinnaker, AWS CodeDeploy, cloud-native options.

**Example:** Argo Rollouts canary with automatic analysis:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: shop
spec:
  replicas: 10
  selector:
    matchLabels:
      app: shop
  template:
    metadata:
      labels:
        app: shop
    spec:
      containers:
        - name: shop
          image: ghcr.io/example/shop:1.5.0-8a1d2e0
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: success-rate
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
```

**Why it matters / how it connects:** Canary limits the "blast radius" of a bad release to a small share of users and directly lowers change failure impact and recovery time.

---

### Feature flags

**In simple words:** A feature flag is an on/off switch in the code, controlled from outside the deploy, that turns a feature on for some or all users. It is like a light switch that you can flip without calling the electrician.

**How it works:**

- Types: release flags (hide unfinished work), experiment flags (A/B tests), ops flags / kill switches (turn off an expensive feature during an incident), permission flags.
- Targeting: by user, percentage, region, customer tier.
- Tools: LaunchDarkly, Unleash, Flagsmith, Flipt, GrowthBook, cloud services such as AWS AppConfig; **OpenFeature** is the CNCF vendor-neutral standard API.
- Enables **trunk-based development**: merge unfinished code behind a flag.
- Risk: flag debt. Remove flags after the feature is fully released.

**Example:** OpenFeature style in Node.js:

```javascript
const client = OpenFeature.getClient();
const enabled = await client.getBooleanValue('new-checkout', false, { targetingKey: user.id });
if (enabled) {
  renderNewCheckout();
} else {
  renderOldCheckout();
}
```

**Why it matters / how it connects:** Feature flags give the fastest "rollback" of all: turn the flag off, no deploy needed.

---

### Rollback vs roll forward

**In simple words:** Rollback means going back to the last good version. Roll forward means fixing the problem with a new version quickly. Both are valid; the right choice depends on the situation.

**How it works:**

- **Rollback** is best when the previous version is known good and the database is still compatible. It should be one command or one click, and practised.
- **Roll forward** is best when the fix is small and known, when rollback is risky (data already changed), or when the pipeline is very fast.
- Ways to roll back: redeploy the previous immutable tag, `kubectl rollout undo`, `helm rollback`, `git revert` in a GitOps repository, switch blue-green back, abort canary, turn a feature flag off.
- Automate rollback based on health checks and metrics where possible.
- **Mitigate first, then investigate**: restore service, then find the root cause in a blameless post-incident review.

**Example:**

```bash
helm history shop -n prod
helm rollback shop 41 -n prod

# GitOps: revert the commit that changed the image tag
git revert 7c1e9fa && git push
```

**Why it matters / how it connects:** Fast, safe rollback directly lowers failed deployment recovery time, one of the DORA metrics.

---

### Database migrations (Flyway and Liquibase)

**In simple words:** Database migrations are versioned scripts that change the database schema step by step, stored in Git with the application code. Tools apply them in order and remember which ones already ran. It is like a numbered list of building works: you always know which step the building is at.

**How it works:**

- **Flyway:** SQL files named `V1__create_orders.sql`, `V2__add_status.sql`. Stores history in the `flyway_schema_history` table. Undo migrations (`U` files) exist only in paid editions, so most teams roll forward.
- **Liquibase:** changelogs in XML, YAML, JSON or SQL, made of **changesets**. Stores history in `DATABASECHANGELOG`. Supports `rollback` blocks and `rollback-count`, `rollback-to-tag`.
- Run migrations as a separate pipeline step or Kubernetes Job **before** the new app version, not by every app pod at startup in large systems.
- Migrations must be **backward compatible** with the currently running app version during rolling or blue-green deploys.
- Never edit a migration that has already run; add a new one.
- Take a backup or snapshot before risky migrations; test migrations on a copy of production-sized data.

**Example:** Liquibase changeset with an explicit rollback:

```yaml
databaseChangeLog:
  - changeSet:
      id: 20260310-1
      author: shop-team
      changes:
        - addColumn:
            tableName: orders
            columns:
              - column:
                  name: status
                  type: varchar(20)
      rollback:
        - dropColumn:
            tableName: orders
            columnName: status
```

```bash
liquibase update
liquibase rollback-count 1
flyway -url=jdbc:postgresql://db:5432/shop -user=app migrate
flyway info
```

**Why it matters / how it connects:** Application rollback is easy; database rollback is hard because data changes. This is why the expand-contract pattern exists.

---

### Expand-contract (parallel change) pattern

**In simple words:** Expand-contract changes a database in small safe steps so that old and new app versions can both work at every moment. First you **expand** (add new things), then migrate, then **contract** (remove old things) later. It is like building a new bridge next to the old one, moving traffic, and only then removing the old bridge.

**How it works:** Example: rename column `name` to `full_name`.

1. **Expand:** add the new column `full_name` (nullable). Old app still works.
2. **Dual write:** deploy app version that writes to both `name` and `full_name`, and reads `name`.
3. **Backfill:** copy old data into `full_name` in batches.
4. **Switch reads:** deploy app version that reads `full_name` (still writes both).
5. **Stop writing old:** deploy version that only uses `full_name`.
6. **Contract:** in a later release, drop column `name`.

- At every step you can roll back the **application** one version without breaking the database.
- Destructive changes (drop, rename, type change) only happen in the contract step, after the old code is gone.

**Example:**

```sql
-- V10__expand_add_full_name.sql
ALTER TABLE customers ADD COLUMN full_name VARCHAR(200);

-- V11__backfill_full_name.sql  (in batches for large tables)
UPDATE customers SET full_name = name WHERE full_name IS NULL;

-- V12__contract_drop_name.sql  (only weeks later, after all code uses full_name)
ALTER TABLE customers DROP COLUMN name;
```

**Why it matters / how it connects:** This is the standard answer to "how do you roll back a release that included a database change?". It makes rolling, blue-green and canary deployments safe with databases.

---

## Part 8 - GitOps

### GitOps

**In simple words:** GitOps means the desired state of your systems (Kubernetes manifests, Helm values) is stored in Git, and an agent in the cluster continuously makes the real state match Git. To change production, you change Git. It is like a thermostat: you set the temperature (Git), and the system keeps the room at that temperature.

**How it works:** The four OpenGitOps principles:

1. **Declarative:** the whole system is described declaratively.
2. **Versioned and immutable:** the desired state is stored in Git with full history.
3. **Pulled automatically:** agents pull the desired state; CI does not push into the cluster.
4. **Continuously reconciled:** agents detect drift and correct it.

- CI builds, tests and pushes the image, then updates the image tag in a config repository (or a tool like Argo CD Image Updater does it).
- CD (Argo CD or Flux) pulls the change and applies it.
- Benefits: audit trail, easy rollback (`git revert`), no cluster credentials in CI, drift detection.
- Common layout: separate application code repository and environment config repository; folders or Kustomize overlays per environment.

**Example:** CI updates the tag in the config repository:

```bash
git clone https://github.com/example/shop-config.git && cd shop-config
yq -i '.image.tag = "1.5.0-8a1d2e0"' envs/staging/values.yaml
git commit -am "shop: deploy 1.5.0-8a1d2e0 to staging"
git push
```

**Why it matters / how it connects:** GitOps is the most common way to do CD on Kubernetes in 2025-2026. It replaces `kubectl apply` from CI.

---

### Argo CD basics

**In simple words:** Argo CD is a GitOps tool for Kubernetes. You tell it "this Git folder should be deployed to this cluster and namespace", and it keeps them in sync and shows the status in a web UI.

**How it works:**

- **Application:** a custom resource that links a Git source (repo, path, revision; plain YAML, Helm or Kustomize) to a destination (cluster, namespace).
- **Sync status:** `Synced` or `OutOfSync` (Git and cluster differ).
- **Health status:** `Healthy`, `Progressing`, `Degraded`, `Missing`.
- **Sync policy:** manual, or automated with `prune` (delete resources removed from Git) and `selfHeal` (undo manual changes).
- **Projects (AppProject):** limit which repositories, clusters and namespaces an Application can use; RBAC per team.
- **ApplicationSet:** generate many Applications from one template (per cluster, per environment, per folder).
- **Sync waves and hooks:** order resources (for example, run a DB migration Job before the Deployment with a `PreSync` hook).
- Argo CD works with Argo Rollouts for canary and blue-green.

**Example:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/shop-config.git
    targetRevision: main
    path: envs/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-staging
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
argocd app list
argocd app get shop-staging
argocd app sync shop-staging
argocd app history shop-staging
```

**Why it matters / how it connects:** Argo CD (a CNCF graduated project) is a very common interview topic for Kubernetes and DevOps roles. Flux is the main alternative.

---

## Part 9 - Running pipelines well

### Speeding up pipelines

**In simple words:** A fast pipeline gives fast feedback, so developers stay focused and merge small changes. A slow pipeline makes people batch changes and skip checks. Target: pull request checks under 10 minutes.

**How it works:**

- **Measure first:** find the slowest stages (stage timings, workflow run durations, build scans).
- **Cache:** dependencies (npm, Maven, pip), Docker layers (BuildKit cache, registry cache), build outputs (Gradle/Bazel remote cache).
- **Parallelise:** run independent jobs at the same time; split tests into shards.
- **Fail fast:** run lint and unit tests before slow tests.
- **Do less:** only build and test what changed (path filters, `rules: changes`, monorepo tools like Nx, Turborepo, Bazel).
- **Better Dockerfiles:** order layers from least to most changing; copy the lock file and install dependencies before copying source; use `.dockerignore`; multi-stage builds.
- **Faster runners:** more CPU/RAM, ARM runners, runners close to the artifact repository, warm pools.
- **Local proxies:** Nexus/Artifactory proxy for packages and images (also avoids Docker Hub rate limits).
- **Shallow clone:** `fetch-depth: 1` when full history is not needed.
- **Cancel outdated runs:** concurrency groups.
- **Move slow tests:** nightly or pre-release for full E2E and performance suites.

**Example:** Docker layer ordering for good caching:

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
USER node
CMD ["node", "dist/server.js"]
```

**Why it matters / how it connects:** Pipeline speed directly drives lead time for changes, a DORA metric.

---

### Troubleshooting failing pipelines

**In simple words:** When a pipeline fails, read the error, find which stage and step failed, reproduce it, and fix the root cause instead of clicking "re-run" again and again. It is like a doctor: look at the symptoms, run a test, then treat the cause.

**How it works:** A simple method:

1. **Read the first real error**, not the last line. Scroll up to where it started.
2. **What changed?** Compare with the last green run: code, dependencies, base image, runner image, pipeline config, secrets, external services.
3. **Classify the failure:**
   - Code or test failure (real bug) - fix the code.
   - Flaky test - re-run once to confirm, then quarantine and fix.
   - Environment/infra - disk full, out of memory (exit code 137), network/DNS, rate limits (HTTP 429 from Docker Hub), expired certificate.
   - Credentials - expired token, rotated password, wrong scope or permissions (HTTP 401/403).
   - Configuration - YAML indentation, wrong path, missing variable, wrong `if:` condition.
   - Dependency - new version of a library or action, unpinned `latest` tag.
4. **Reproduce locally** with the same container image (`docker run` the CI image), or use `act` for GitHub Actions.
5. **Get more detail:** debug logging (`ACTIONS_STEP_DEBUG=true` secret or "Re-run with debug logging" in GitHub; `CI_DEBUG_TRACE` in GitLab - careful, it can expose secrets; `set -x` in shell).
6. **Fix and prevent:** pin versions, add a retry for known network steps, add monitoring for runners, write it down.

**Example:** Useful debug commands inside a failing job:

```bash
set -euxo pipefail
df -h
free -m
env | sort | grep -v -i -E 'token|password|secret'
docker info
cat /etc/resolv.conf
curl -sSI https://registry.example.com/v2/
```

**Why it matters / how it connects:** Troubleshooting stories are the core of most scenario interview questions. Show a calm, structured approach.

---

### Software supply-chain security and SLSA (advanced)

**In simple words:** Supply-chain security protects everything that goes into your software and the systems that build it, not only your own code. SLSA is a framework with levels that describe how trustworthy your build process is.

**How it works:**

- Threats: malicious dependencies (typosquatting), compromised build systems, stolen CI credentials, tampered artifacts, compromised third-party actions or plugins.
- **SLSA Build levels:** L1 provenance exists; L2 provenance is generated and signed by a hosted build platform; L3 build platform is hardened so builds cannot affect each other or forge provenance.
- **Pin third-party actions to a full commit SHA**, not a tag, because tags can be moved by an attacker (this happened in a real incident in 2025 with a popular GitHub Action).
- Use least-privilege tokens (`permissions:`), ephemeral runners, OIDC, signed commits, protected branches, required reviews, CODEOWNERS.
- Generate provenance: `actions/attest-build-provenance`, SLSA GitHub generator, or BuildKit provenance.
- OpenSSF Scorecard checks a repository for good security practices.

**Example:** Pin an action by SHA and create build provenance:

```yaml
permissions:
  contents: read
  id-token: write
  attestations: write
  packages: write

steps:
  # pinned to a full commit SHA; the comment shows the human-readable version
  - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
  - uses: actions/attest-build-provenance@v2
    with:
      subject-name: ghcr.io/example/shop
      subject-digest: ${{ steps.push.outputs.digest }}
      push-to-registry: true
```

**Why it matters / how it connects:** This combines everything in the DevSecOps part: scanning, SBOM, signing, policy gates and CI hardening. Senior interviews often end here.

---

## Summary - how it all connects

```
Developer -> Pull request -> CI (build, unit test, lint, SAST, SCA, secret scan)
          -> Merge to main -> Package image once (tag = version + SHA)
          -> Image scan, SBOM, sign, provenance -> Push to registry (immutable)
          -> Update GitOps repo (dev) -> Argo CD sync -> integration tests
          -> Promote same digest to staging -> E2E, DAST, performance
          -> Approval or automatic gate -> Production (canary / blue-green)
          -> Monitor (DORA + SLOs) -> Promote to 100% or roll back
```

Next: practise all of this in [02-Labs-and-Practice.md](02-Labs-and-Practice.md).
