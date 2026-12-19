# 03 - Cheat Sheet: CI/CD and DevSecOps

One-page revision. Read it the day before an interview.

---

## Key definitions (one line each)

| Term | Meaning |
|---|---|
| Continuous Integration | Merge small changes often; every change is built and tested automatically |
| Continuous Delivery | Every green build is releasable; a human approves production |
| Continuous Deployment | Every green build goes to production automatically |
| Build once, promote everywhere | One artifact, same digest, deployed to all environments; only config changes |
| Immutable tag | A version that is never overwritten (`1.4.0-3f9c2ab`), not `latest` |
| Quality gate | Automatic pass/fail rule (tests, coverage, CVEs) that stops the pipeline |
| GitOps | Git holds desired state; an in-cluster agent pulls and reconciles |
| Expand-contract | DB change in backward-compatible steps: add, migrate, switch, remove later |
| Shift left | Find problems (bugs, security) as early as possible |

## DORA metrics

| Metric | Type | Improved by |
|---|---|---|
| Deployment frequency | Throughput | Small batches, automation, trunk-based development |
| Lead time for changes | Throughput | Fast pipelines, caching, fewer manual gates |
| Change failure rate | Stability | Tests, quality gates, canary, feature flags |
| Failed deployment recovery time | Stability | Fast rollback, monitoring, feature flag kill switch |

---

## Pipeline stage checklist

1. [ ] Trigger on PR and on merge to main (webhook, not polling)
2. [ ] Checkout (shallow if possible)
3. [ ] Restore cache (dependencies, build cache)
4. [ ] Build / compile
5. [ ] Lint + unit tests (fast, run first, in parallel)
6. [ ] SAST + SCA + secret scan + IaC scan
7. [ ] Quality gate (coverage on new code, no new critical issues)
8. [ ] Package artifact / image once, tag `version-sha`
9. [ ] Image scan (fail on fixable CRITICAL/HIGH)
10. [ ] SBOM + sign (cosign, by digest) + provenance
11. [ ] Push to artifact repository (immutable tags)
12. [ ] Deploy dev -> integration tests
13. [ ] Deploy staging (same digest) -> E2E, DAST, performance
14. [ ] Approval or automated gate
15. [ ] Production deploy (rolling / blue-green / canary)
16. [ ] Smoke test + metric checks -> promote or roll back
17. [ ] Notify, record deployment (DORA), clean workspace

---

## Jenkinsfile skeleton (declarative)

```groovy
@Library('ci-lib@v1.0.0') _

pipeline {
    agent { label 'linux' }
    options {
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
    }
    parameters {
        choice(name: 'TARGET_ENV', choices: ['dev', 'staging', 'prod'], description: 'Target')
    }
    environment {
        IMAGE = 'registry.example.com/shop/api'
    }
    stages {
        stage('Build') { steps { sh 'make build' } }
        stage('Checks') {
            parallel {
                stage('Test') { steps { sh 'make test' } }
                stage('Lint') { steps { sh 'make lint' } }
            }
        }
        stage('Publish') {
            when { branch 'main' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-creds',
                                                  usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo "$P" | docker login registry.example.com -u "$U" --password-stdin'
                    sh 'docker build -t "$IMAGE:$GIT_COMMIT" . && docker push "$IMAGE:$GIT_COMMIT"'
                }
            }
        }
        stage('Approve') {
            when { expression { params.TARGET_ENV == 'prod' } }
            steps {
                timeout(time: 1, unit: 'HOURS') { input message: 'Deploy to prod?' }
            }
        }
        stage('Deploy') { steps { sh './deploy.sh "$TARGET_ENV" "$GIT_COMMIT"' } }
    }
    post {
        always  { junit allowEmptyResults: true, testResults: '**/reports/*.xml' }
        failure { echo "Failed: ${env.BUILD_URL}" }
        cleanup { cleanWs() }
    }
}
```

Jenkins quick facts: controller = brain (UI, queue, config), agents = workers, controller has 0 executors. Declarative by default, logic in shared libraries (`vars/`, `src/`, `resources/`), pin library versions. Secrets via `withCredentials`, single quotes in `sh`. Kubernetes plugin = one pod per build. Secure with SSO, RBAC, few plugins, LTS updates, JCasC.

---

## GitHub Actions skeleton

```yaml
name: ci-cd

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python: ["3.12", "3.13"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
          cache: pip
      - run: pip install -r requirements.txt
      - run: pytest -q

  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      id-token: write
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: push
        uses: docker/build-push-action@v6
        with:
          push: true
          tags: ghcr.io/example/shop:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
      - uses: sigstore/cosign-installer@v3
      - run: cosign sign --yes ghcr.io/example/shop@${{ steps.push.outputs.digest }}

  deploy-prod:
    needs: build
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy-prod
          aws-region: eu-west-1
      - run: echo "deploy ghcr.io/example/shop@${{ needs.build.outputs.digest }}"
```

GitHub Actions quick facts: workflow > jobs (parallel, own runner) > steps (sequential, shared disk). `needs` for order, `outputs` for values, artifacts for files. Default `permissions` read-only. Secrets: org / repo / environment; not given to fork PRs. OIDC = `id-token: write` + cloud trust on `sub`. Reuse = reusable workflows (`workflow_call`, job level) and composite actions (step level). Pin third-party actions by SHA.

## GitLab CI skeleton

```yaml
stages: [test, build, deploy]

test:
  stage: test
  image: python:3.12
  script:
    - pip install -r requirements.txt
    - pytest -q

build:
  stage: build
  image: docker:27
  services: [docker:27-dind]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

deploy-prod:
  stage: deploy
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  script:
    - ./deploy.sh production "$CI_COMMIT_SHORT_SHA"
```

---

## Deployment strategy comparison

| Strategy | How | Extra capacity | Rollback speed | Risk to users | Best for |
|---|---|---|---|---|---|
| Recreate | Stop old, start new | None | Slow (redeploy) | Downtime | Dev, batch jobs |
| Rolling | Replace pods a few at a time | Small (`maxSurge`) | Medium (`rollout undo`) | All users get new version gradually | Default for stateless apps |
| Blue-green | Two full environments, switch traffic | 2x | Instant (switch back) | All users at once, but tested first | Critical apps, need instant rollback |
| Canary | Small % of traffic first, then increase | Small | Fast (abort) | Only the canary % | High-traffic apps with good metrics |
| Feature flags | Code deployed off, switch on per user | None | Instant (flag off) | Chosen users only | Separating deploy from release |
| Shadow / dark launch | Copy traffic to new version, ignore responses | Yes | N/A | None | Testing performance with real traffic |

All strategies except Recreate run old and new versions together: **DB and API must be backward compatible** (expand-contract).

## Rollback quick commands

```bash
kubectl rollout undo deployment/shop                     # Kubernetes
helm rollback shop <revision>                            # Helm
git revert <sha> && git push                             # GitOps (Argo CD / Flux)
kubectl argo rollouts abort shop                         # Argo Rollouts canary
liquibase rollback-count 1                               # Liquibase (if rollback defined)
# Flyway: roll forward with a new V<n>__fix.sql migration
```

---

## DevSecOps tools table

| Check | What it finds | When | Example tools |
|---|---|---|---|
| Secret scanning | Keys, tokens, passwords in code/history | Pre-commit, push, PR | gitleaks, TruffleHog, GitHub push protection, GitLab Secret Detection |
| SAST | Insecure patterns in your code | PR | Semgrep, CodeQL, SonarQube, Checkmarx, Snyk Code |
| SCA | Vulnerable / badly licensed dependencies | PR + scheduled | Dependabot, Renovate, Snyk, OWASP Dependency-Check, Trivy, Grype |
| IaC scanning | Misconfigured Terraform, K8s YAML, Dockerfiles | PR | Checkov, Trivy config, KICS, tfsec (now in Trivy), Hadolint |
| Image scanning | CVEs in OS and app packages of an image | Build + registry schedule | Trivy, Grype, Docker Scout, Harbor, ECR / Inspector |
| SBOM | List of all components | Build | Syft, Trivy, BuildKit `--sbom`, CycloneDX plugins |
| Signing / provenance | Who built it, was it changed | Build, verified at deploy | cosign (Sigstore), Notation, SLSA generators, GitHub attestations |
| Policy gate | Rule violations (unsigned, root, `latest`) | Pipeline + admission | OPA/Conftest, Gatekeeper, Kyverno, ValidatingAdmissionPolicy |
| DAST | Vulnerabilities in the running app | Staging | OWASP ZAP, Burp Suite, Nuclei |
| Runtime security | Suspicious behaviour in containers | Production | Falco, Tetragon, cloud tools |

## Speeding up pipelines (quick list)

Measure first. Cache dependencies and Docker layers. Parallelise and shard tests. Fail fast (lint/unit first). Build only what changed (path filters, monorepo tools). Shallow clone. Good Dockerfile layer order + `.dockerignore`. Local registry/package proxy. Bigger or closer runners. Cancel outdated runs. Move long E2E/performance to nightly.

## Troubleshooting order

First real error -> what changed since last green -> classify (code, flaky, infra, credentials, config, dependency) -> reproduce with the same image -> debug logging (careful with secrets) -> fix root cause -> prevent (pin, retry, monitor).

Common signs: exit code 137 = out of memory; HTTP 401/403 = credentials or permissions; HTTP 429 = rate limit; `No space left on device` = disk; passes on re-run = flaky or race.

---

## 10 things to remember before an interview

1. **Delivery vs deployment:** delivery = human approves production; deployment = fully automatic. Both need CI first.
2. **Build once, promote everywhere:** same artifact digest in every environment; config is external.
3. **Never deploy `latest`:** use immutable tags (`version-sha`) or digests, which make rollback and audit easy.
4. **Fail fast and keep PR pipelines under about 10 minutes:** caching, parallel jobs, test pyramid.
5. **Secrets:** never in code or logs; use the CI secret store or Vault; prefer **OIDC short-lived credentials**; if leaked, **revoke and rotate first**.
6. **Least privilege everywhere:** `permissions:` in Actions, folder credentials in Jenkins, controller with 0 executors, pin actions/libraries by SHA or tag.
7. **DevSecOps layers:** secret scan + SAST + SCA in PR; image scan + SBOM + sign at build; policy verify at deploy; DAST in staging.
8. **Gate on what is fixable and serious:** block CRITICAL/HIGH with a fix; report the rest; avoid noisy gates people disable.
9. **Safe releases:** rolling with readiness probes, blue-green for instant rollback, canary with metrics, feature flags as kill switch; DB changes with **expand-contract**.
10. **Connect to outcomes:** link every answer to DORA metrics: lead time, deployment frequency, change failure rate, recovery time.

Next: [04-Interview-QA.md](04-Interview-QA.md)
