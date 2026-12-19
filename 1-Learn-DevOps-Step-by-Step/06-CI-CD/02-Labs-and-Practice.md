# 02 - Labs and Practice: CI/CD and DevSecOps

These labs use only free tools:

- **GitHub Actions** on a **public** GitHub repository (free minutes for public repositories)
- **GitHub Container Registry (GHCR)** for images
- **Jenkins** running in Docker on your laptop
- **kind** (Kubernetes in Docker) and **Argo CD** on your laptop

Do the labs in order. Each lab has a **Goal**, **Steps**, **Expected result** and **Break it and fix it**.

> Safety rule: never use real passwords, tokens or keys in these labs. Any "secret" used to break things on purpose must be fake.

---

## Lab 0 - Setup: the sample application

**Goal:** Create a small Python web app with tests. All later labs use it.

**Steps:**

1. Create a new **public** repository on GitHub called `cicd-lab` (add a README so it has a `main` branch). Clone it:

```bash
git clone https://github.com/<your-user>/cicd-lab.git
cd cicd-lab
```

2. Create `app.py`:

```python
import os
from flask import Flask, jsonify

app = Flask(__name__)


def add(a: int, b: int) -> int:
    return a + b


@app.get("/")
def index():
    return jsonify(message="hello from cicd-lab", version=os.getenv("APP_VERSION", "dev"))


@app.get("/healthz")
def healthz():
    return jsonify(status="ok")


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

3. Create `test_app.py`:

```python
from app import app, add


def test_add():
    assert add(2, 3) == 5


def test_index():
    client = app.test_client()
    response = client.get("/")
    assert response.status_code == 200
    assert response.get_json()["message"] == "hello from cicd-lab"


def test_healthz():
    client = app.test_client()
    assert client.get("/healthz").get_json() == {"status": "ok"}
```

4. Create `requirements.txt`:

```text
flask==3.1.0
gunicorn==23.0.0
pytest==8.3.4
```

5. Create `Dockerfile`:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --create-home appuser
USER appuser
EXPOSE 8080
CMD ["gunicorn", "-b", "0.0.0.0:8080", "app:app"]
```

6. Create `.dockerignore`:

```text
.git
.github
__pycache__
*.pyc
```

7. Test locally and push:

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate    Windows: .venv\Scripts\activate
pip install -r requirements.txt
pytest -q
git add .
git commit -m "Add sample app"
git push
```

**Expected result:** `3 passed` locally. The code is on GitHub.

**Break it and fix it:** Change `return a + b` to `return a - b` and run `pytest -q`. You see `1 failed, 2 passed`. Change it back.

---

## Lab 1 - Your first GitHub Actions workflow (CI)

**Goal:** Run the tests automatically on every push and pull request.

**Steps:**

1. Create `.github/workflows/ci.yml`:

```yaml
name: ci

on:
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Check out code
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests
        run: pytest -q --junitxml=test-results.xml

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results.xml
```

2. Commit and push:

```bash
git add .github/workflows/ci.yml
git commit -m "Add CI workflow"
git push
```

3. Open the **Actions** tab in your repository and click the run.

4. Protect `main`: **Settings > Rules > Rulesets** (or **Branches > Branch protection rules**). Create a rule for `main` that requires a pull request and requires the status check `test` to pass.

**Expected result:** A green check mark. The `test-results` artifact can be downloaded from the run summary page.

**Break it and fix it:**

1. Create a branch, break the `add` function, push, and open a pull request:

```bash
git switch -c break-add
# edit app.py: return a - b
git commit -am "Break add on purpose"
git push -u origin break-add
```

2. The pull request shows a red check and the **Merge** button is blocked by the branch rule.
3. Read the log: find the line with `assert -1 == 5`.
4. Fix the code, push again, see the check turn green, then merge.

---

## Lab 2 - Build and push a Docker image to GHCR

**Goal:** Build the image once, tag it with the commit SHA (immutable) and push it to GitHub Container Registry.

**Steps:**

1. Create `.github/workflows/image.yml`:

```yaml
name: image

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  build-push:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.vars.outputs.image }}
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v4

      - name: Compute image name (must be lowercase)
        id: vars
        run: |
          IMAGE="ghcr.io/${GITHUB_REPOSITORY,,}"
          echo "image=$IMAGE" >> "$GITHUB_OUTPUT"
          echo "short_sha=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        id: push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ steps.vars.outputs.image }}:${{ steps.vars.outputs.short_sha }}
            ${{ steps.vars.outputs.image }}:main
          labels: |
            org.opencontainers.image.source=${{ github.server_url }}/${{ github.repository }}
            org.opencontainers.image.revision=${{ github.sha }}

      - name: Show digest
        run: echo "Pushed ${{ steps.vars.outputs.image }}@${{ steps.push.outputs.digest }}"
```

2. Push the file. When the run is green, open your GitHub profile > **Packages**. Open the `cicd-lab` package, go to **Package settings** and change visibility to **Public** (needed for kind and Argo CD labs to pull without credentials).

3. Pull and run the image locally:

```bash
docker run --rm -p 8080:8080 -e APP_VERSION=lab2 ghcr.io/<your-user-lowercase>/cicd-lab:<short-sha>
curl http://localhost:8080/
```

**Expected result:** The image is visible under Packages with two tags: the 7-character SHA and `main`. `curl` returns `{"message":"hello from cicd-lab","version":"lab2"}`.

**Break it and fix it:**

1. Remove the `permissions: packages: write` line and push. The push step fails with an error like `denied: permission_denied: write_package` or `installation not allowed to Write organization package`. This shows that `GITHUB_TOKEN` only has the permissions you give it.
2. Add the permission back.
3. Bonus: explain in one sentence why we deploy `:<short-sha>` and not `:main`. (Answer: `main` is a mutable tag that moves on every build; the SHA tag always means the same code.)

---

## Lab 3 - Add a Trivy scan gate

**Goal:** Stop the pipeline if the image has CRITICAL or HIGH vulnerabilities that have a fix available.

**Steps:**

1. In `.github/workflows/image.yml`, change the build step so it first builds and loads the image locally, scans it, and only then pushes. Replace the `Build and push` and `Show digest` steps with:

```yaml
      - name: Build (load locally, do not push yet)
        uses: docker/build-push-action@v6
        with:
          context: .
          load: true
          tags: ${{ steps.vars.outputs.image }}:${{ steps.vars.outputs.short_sha }}

      - name: Scan image with Trivy (gate)
        env:
          IMAGE_REF: ${{ steps.vars.outputs.image }}:${{ steps.vars.outputs.short_sha }}
        run: |
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:0.58.1 image \
            --severity CRITICAL,HIGH \
            --ignore-unfixed \
            --exit-code 1 \
            --no-progress \
            "$IMAGE_REF"

      - name: Push (only runs if the scan passed)
        id: push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ steps.vars.outputs.image }}:${{ steps.vars.outputs.short_sha }}
            ${{ steps.vars.outputs.image }}:main
```

Note: the second build step reuses the BuildKit cache from the first one, so it is fast. Check the Trivy releases page and use the newest version number; always pin a version instead of `latest`.

2. Push and watch the run.

**Expected result:** The Trivy step prints a table per target. With a fresh `python:3.12-slim` base and current packages, there should be zero fixable CRITICAL/HIGH findings, so the step passes and the image is pushed. (If a new CVE was published today, it may fail - that is the gate working. Rebuild with a newer base image.)

**Break it and fix it:**

1. Add an old, vulnerable library to `requirements.txt`:

```text
PyYAML==5.3
```

2. Push. Trivy reports a CRITICAL vulnerability in PyYAML (for example CVE-2020-14343) and the job fails with exit code 1. The **Push** step is skipped, so the vulnerable image never reaches the registry.
3. Fix: remove the line (or upgrade to a fixed version such as `PyYAML==6.0.2`) and push again.
4. Discuss: why `--ignore-unfixed`? (Because blocking on issues nobody can fix yet only teaches people to disable the gate. Track them separately.)

---

## Lab 4 - Matrix build

**Goal:** Test the app on several Python versions and two operating systems with one job definition.

**Steps:**

1. Change the `test` job in `.github/workflows/ci.yml`:

```yaml
jobs:
  test:
    name: test (${{ matrix.os }}, py${{ matrix.python }})
    runs-on: ${{ matrix.os }}
    timeout-minutes: 10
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

2. Push and open the run.

3. Because the job name changed, update the required status check in your branch rule (the old `test` check will never report again). A common trick is to add one small "gate" job that depends on the matrix and require only that job:

```yaml
  ci-ok:
    if: always()
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Fail if any matrix job failed
        run: |
          if [ "${{ needs.test.result }}" != "success" ]; then
            echo "Matrix result: ${{ needs.test.result }}"
            exit 1
          fi
```

**Expected result:** 5 test jobs run in parallel (6 combinations minus 1 excluded) and `ci-ok` is green.

**Break it and fix it:**

1. Add this test, which only fails on Windows:

```python
import os

def test_path_separator():
    assert os.sep == "/"
```

2. Push. Linux jobs pass, Windows jobs fail. Because `fail-fast: false`, all jobs finish and you see exactly which combinations fail. `ci-ok` is red.
3. Fix: make the test platform-independent (`assert os.sep in ("/", "\\")`) or delete it.
4. Try `fail-fast: true` and see that the other jobs are cancelled as soon as one fails.

---

## Lab 5 - Caching dependencies and Docker layers

**Goal:** Make the pipeline faster and measure the difference.

**Steps:**

1. Note the duration of the "Install dependencies" step and the image build in your last runs.
2. Turn on pip caching in `ci.yml`:

```yaml
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python }}
          cache: pip
          cache-dependency-path: requirements.txt
```

3. Turn on Docker layer caching in `image.yml` (add to both build steps):

```yaml
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

4. Push twice (the first run fills the cache, the second run uses it). You can trigger the second run with **Run workflow** (`workflow_dispatch`).
5. Look at the logs: `Cache restored from key: ...` for pip, and `CACHED` lines in the Docker build output.
6. See your caches under **Actions > Caches** in the repository.

**Expected result:** The second run is faster. Docker steps for `pip install` show `CACHED` because `requirements.txt` did not change.

**Break it and fix it:**

1. Change the Dockerfile so it copies everything before installing dependencies:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
RUN useradd --create-home appuser
USER appuser
EXPOSE 8080
CMD ["gunicorn", "-b", "0.0.0.0:8080", "app:app"]
```

2. Change only a comment in `app.py` and push. The `pip install` layer runs again every time, because the `COPY . .` layer changed.
3. Fix: restore the original order (copy `requirements.txt`, install, then copy the code). Push a code-only change and confirm `pip install` is `CACHED`.

---

## Lab 6 - Environments and manual approval

**Goal:** Deploy to `staging` automatically and to `production` only after a human approves. Use environment secrets.

**Steps:**

1. In the repository go to **Settings > Environments** and create:
   - `staging` - no protection rules.
   - `production` - enable **Required reviewers** and add yourself. Make sure **Prevent self-review** is not selected (so you can approve your own run in this lab). Optionally set **Deployment branches and tags** to `main` only.
2. In each environment add an **environment secret** called `DEPLOY_TOKEN` with a fake value, for example `fake-staging-token` and `fake-prod-token`.
3. Create `.github/workflows/deploy.yml`:

```yaml
name: deploy

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Image tag to deploy (short SHA)"
        required: true

permissions:
  contents: read

jobs:
  deploy-staging:
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.example.com
    steps:
      - name: Deploy to staging
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
          VERSION: ${{ inputs.version }}
        run: |
          echo "Deploying version $VERSION to staging"
          echo "Token length: ${#DEPLOY_TOKEN}"

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://shop.example.com
    steps:
      - name: Deploy to production
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}
          VERSION: ${{ inputs.version }}
        run: |
          echo "Deploying version $VERSION to production"
          echo "Token length: ${#DEPLOY_TOKEN}"
```

4. Go to **Actions > deploy > Run workflow**, enter a short SHA from Lab 2, and run it.
5. Staging runs. Production shows **Waiting** with a **Review deployments** button. Approve it.

**Expected result:** Production waits for approval, then runs. Each job sees a different `DEPLOY_TOKEN` length, proving environment secrets are separate. The **Deployments** section on the repository home page shows the history per environment.

**Break it and fix it:**

1. Add `echo "$DEPLOY_TOKEN"` to the staging step. The log shows `***` because GitHub masks secrets.
2. Now add `echo "$DEPLOY_TOKEN" | rev`. The reversed value is **not** masked. Lesson: masking is a safety net, not a security control. Never print secrets in any form.
3. Remove both lines. (Because the value is fake, nothing needs to be rotated. In real life, a printed secret must be rotated.)
4. Try to reject the production deployment and see the run end as failed with no production job executed.

---

## Lab 7 - Secret scanning, SBOM and image signing

**Goal:** Add gitleaks secret scanning to CI, generate an SBOM, and sign the image with cosign keyless signing.

**Steps:**

1. Add a secret scanning job to `.github/workflows/ci.yml`:

```yaml
  secret-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: gitleaks
        run: |
          docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:v8.21.2 \
            detect --source /repo --redact --verbose --exit-code 1
```

2. In `.github/workflows/image.yml`, add `id-token: write` to the top-level `permissions`:

```yaml
permissions:
  contents: read
  packages: write
  id-token: write
```

3. Add these steps at the end of the `build-push` job:

```yaml
      - name: Generate SBOM (SPDX)
        uses: anchore/sbom-action@v0
        with:
          image: ${{ steps.vars.outputs.image }}@${{ steps.push.outputs.digest }}
          format: spdx-json
          output-file: sbom.spdx.json

      - uses: sigstore/cosign-installer@v3

      - name: Sign the image (keyless, by digest)
        env:
          REF: ${{ steps.vars.outputs.image }}@${{ steps.push.outputs.digest }}
        run: cosign sign --yes "$REF"

      - name: Attach SBOM as a signed attestation
        env:
          REF: ${{ steps.vars.outputs.image }}@${{ steps.push.outputs.digest }}
        run: cosign attest --yes --type spdxjson --predicate sbom.spdx.json "$REF"
```

4. Push. Then verify the signature on your laptop (install cosign from the Sigstore docs):

```bash
cosign verify ghcr.io/<your-user-lowercase>/cicd-lab:<short-sha> \
  --certificate-identity-regexp "https://github.com/<your-user>/cicd-lab/.github/workflows/.*" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

**Expected result:** gitleaks reports `no leaks found`. The SBOM artifact is uploaded with the run. `cosign verify` prints the verified signature in JSON, including the workflow identity. In GHCR you see extra `sha256-....sig` and `.att` entries next to the image.

**Break it and fix it:**

1. On a branch, create `config.py` with a **fake** token that matches a known pattern:

```python
GITHUB_TOKEN = "ghp_aBcDeFgHiJkLmNoPqRsTuVwXyZ0123456789"
```

2. Commit and push. Two things may happen:
   - GitHub **push protection** may block the push (good: the secret never reaches the server). Read the message.
   - If the push succeeds, the `secret-scan` job fails and shows the file and line with the value redacted.
3. Fix: remove the file **and** remove it from history of the branch (`git reset --hard HEAD~1` then `git push --force` on your own branch). In real life, the first step is always: **revoke and rotate the token**.
4. Try `cosign verify` with a wrong `--certificate-identity-regexp` (another repository name). It fails. This is how a deploy policy rejects images not built by your pipeline.

---

## Lab 8 - Jenkins in Docker and a declarative pipeline

**Goal:** Run Jenkins locally, create a Multibranch Pipeline for your repository, and run a declarative Jenkinsfile with parallel stages, credentials, approval and post actions.

**Steps:**

1. Create a folder outside your app repository, for example `jenkins-local`, with this `Dockerfile`:

```dockerfile
FROM jenkins/jenkins:lts-jdk21
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-venv python3-pip \
 && rm -rf /var/lib/apt/lists/*
USER jenkins
RUN jenkins-plugin-cli --plugins \
    workflow-aggregator git pipeline-stage-view junit \
    credentials-binding timestamper ws-cleanup
```

2. Build and run it:

```bash
docker build -t jenkins-lab .
docker volume create jenkins_home
docker run -d --name jenkins -p 8080:8080 -v jenkins_home:/var/jenkins_home jenkins-lab
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

3. Open `http://localhost:8080`, paste the password, choose **Install suggested plugins**, and create an admin user.

   Note: in this lab builds run on the built-in node to keep things simple. In a real installation you set the built-in node to **0 executors** and run builds on agents.

4. Add a fake credential: **Manage Jenkins > Credentials > System > Global credentials > Add Credentials**. Kind: **Secret text**, ID: `deploy-token`, Secret: `fake-token-123`.

5. In your `cicd-lab` repository create a `Jenkinsfile`:

```groovy
pipeline {
    agent any

    options {
        timeout(time: 20, unit: 'MINUTES')
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: 'SKIP_APPROVAL', defaultValue: false, description: 'Skip the manual approval (lab only)')
    }

    environment {
        APP_NAME = 'cicd-lab'
    }

    stages {
        stage('Setup') {
            steps {
                sh '''
                  python3 -m venv .venv
                  . .venv/bin/activate
                  pip install -q -r requirements.txt
                '''
            }
        }

        stage('Checks') {
            parallel {
                stage('Unit tests') {
                    steps {
                        sh '''
                          . .venv/bin/activate
                          mkdir -p reports
                          pytest -q --junitxml=reports/junit.xml
                        '''
                    }
                }
                stage('Syntax check') {
                    steps {
                        sh '. .venv/bin/activate && python -m py_compile app.py'
                    }
                }
            }
        }

        stage('Package') {
            when { branch 'main' }
            steps {
                sh 'tar czf "${APP_NAME}-${BUILD_NUMBER}.tgz" app.py requirements.txt'
                archiveArtifacts artifacts: '*.tgz', fingerprint: true
            }
        }

        stage('Approve') {
            when {
                allOf {
                    branch 'main'
                    expression { !params.SKIP_APPROVAL }
                }
            }
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Deploy to production?', ok: 'Deploy'
                }
            }
        }

        stage('Deploy (simulated)') {
            when { branch 'main' }
            steps {
                withCredentials([string(credentialsId: 'deploy-token', variable: 'DEPLOY_TOKEN')]) {
                    sh 'echo "Deploying ${APP_NAME} build ${BUILD_NUMBER}, token length: ${#DEPLOY_TOKEN}"'
                }
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'reports/*.xml'
        }
        success {
            echo "Pipeline succeeded: ${env.BUILD_URL}"
        }
        failure {
            echo "Pipeline failed: ${env.BUILD_URL}"
        }
        cleanup {
            cleanWs()
        }
    }
}
```

6. Commit and push the Jenkinsfile.
7. In Jenkins: **New Item > Multibranch Pipeline**, name `cicd-lab`. Under **Branch Sources** add **Git** with your public repository URL (no credentials needed for a public repository). Save. Jenkins scans the repository and starts a build for `main`.
8. Open the build, watch the stages, and click **Deploy** when the approval appears.

**Expected result:** The stage view shows Setup, Checks (two parallel stages), Package, Approve and Deploy. The build page shows **Test Result** (3 tests) and the archived `.tgz` artifact. The deploy step prints the token length, never the token.

**Break it and fix it:**

1. Change the single quotes in the deploy step to double quotes:

```groovy
sh "echo token is ${DEPLOY_TOKEN}"
```

   Run it. Jenkins prints a warning: "A secret was passed to "sh" using Groovy String interpolation, which is insecure." The value is masked in this case, but the secret is now part of the command line and can leak through process lists or tools. Change it back to single quotes.
2. Make a test fail on `main`. The `Package`, `Approve` and `Deploy` stages are skipped, and the `failure` post block runs.
3. Start a build and do not approve it. After 15 minutes the `timeout` aborts the build. Notice that while it waits, it holds an executor. In production, use `agent none` at the top level and give each working stage its own agent, so the approval stage holds no executor.

---

## Lab 9 - Jenkins shared library: a basic reusable step

**Goal:** Move the Python test logic into a shared library and call it from the Jenkinsfile with a pinned version.

**Steps:**

1. Create a new **public** repository called `jenkins-shared-lib` with this layout:

```text
jenkins-shared-lib/
  vars/
    pythonCi.groovy
    pythonCi.txt
    sayHello.groovy
```

2. `vars/sayHello.groovy`:

```groovy
def call(String name = 'world') {
    echo "Hello, ${name}! This step comes from the shared library."
}
```

3. `vars/pythonCi.groovy`:

```groovy
def call(Map cfg = [:]) {
    String python       = cfg.get('python', 'python3')
    String requirements = cfg.get('requirements', 'requirements.txt')
    String reportDir    = cfg.get('reportDir', 'reports')

    sh """
      ${python} -m venv .venv
      . .venv/bin/activate
      pip install -q -r ${requirements}
      mkdir -p ${reportDir}
      pytest -q --junitxml=${reportDir}/junit.xml
    """
    junit allowEmptyResults: true, testResults: "${reportDir}/*.xml"
}
```

4. `vars/pythonCi.txt` (help text shown in the Jenkins "Pipeline Syntax > Global Variables Reference" page):

```text
pythonCi(python: 'python3', requirements: 'requirements.txt', reportDir: 'reports')
Creates a virtual environment, installs requirements and runs pytest with a JUnit report.
```

5. Commit, push and create a tag:

```bash
git add .
git commit -m "Add pythonCi and sayHello steps"
git tag v1.0.0
git push origin main --tags
```

6. In Jenkins: **Manage Jenkins > System > Global Trusted Pipeline Libraries > Add**:
   - Name: `ci-lib`
   - Default version: `v1.0.0`
   - Retrieval method: **Modern SCM > Git**, Project repository: `https://github.com/<your-user>/jenkins-shared-lib.git`
   - Save.

7. Replace the `Jenkinsfile` in `cicd-lab` with:

```groovy
@Library('ci-lib@v1.0.0') _

pipeline {
    agent any
    options {
        timeout(time: 15, unit: 'MINUTES')
        timestamps()
    }
    stages {
        stage('Hello') {
            steps {
                sayHello('cicd-lab')
            }
        }
        stage('Python CI') {
            steps {
                pythonCi(python: 'python3', requirements: 'requirements.txt')
            }
        }
    }
    post {
        cleanup { cleanWs() }
    }
}
```

8. Push and let the Multibranch job build.

**Expected result:** The log shows `Loading library ci-lib@v1.0.0`, the hello message and the test results. Your Jenkinsfile is now 20 lines instead of 80.

**Break it and fix it:**

1. Call `pythonCI(...)` (wrong case). The build fails with `No such DSL method 'pythonCI' found among steps`. Fix the name.
2. In the library, change `pytest -q` to `pytest -q --this-flag-does-not-exist` on `main` **without** a new tag. Your pipeline still passes because it is pinned to `v1.0.0`. Then change the Jenkinsfile to `@Library('ci-lib@main') _` and see it break. Lesson: pin library versions so one library change cannot break every pipeline at the same time. Revert the library change.

---

## Lab 10 - Deploy to a local kind cluster (rolling update and rollback)

**Goal:** Deploy the image from Lab 2 to Kubernetes, do a rolling update, break it with a bad image, and roll back. Then run the same deploy inside CI as an integration test.

**Steps:**

1. Install `kind` and `kubectl`, then create a cluster:

```bash
kind create cluster --name cicd-lab
kubectl cluster-info --context kind-cicd-lab
```

2. In the `cicd-lab` repository create `k8s/deployment.yaml` (replace the image with your own lowercase GHCR name and a real short SHA):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cicd-lab
  labels:
    app: cicd-lab
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: cicd-lab
  template:
    metadata:
      labels:
        app: cicd-lab
    spec:
      containers:
        - name: app
          image: ghcr.io/<your-user-lowercase>/cicd-lab:<short-sha>
          ports:
            - containerPort: 8080
          env:
            - name: APP_VERSION
              value: "v1"
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 2
            periodSeconds: 5
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              memory: 128Mi
```

3. Create `k8s/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cicd-lab
spec:
  selector:
    app: cicd-lab
  ports:
    - port: 80
      targetPort: 8080
```

4. Deploy and test:

```bash
kubectl apply -f k8s/
kubectl rollout status deployment/cicd-lab --timeout=120s
kubectl port-forward service/cicd-lab 8081:80
# in another terminal:
curl http://localhost:8081/
```

5. Do a rolling update by changing the version value (in real life you change the image tag):

```bash
kubectl set env deployment/cicd-lab APP_VERSION=v2
kubectl rollout status deployment/cicd-lab
kubectl rollout history deployment/cicd-lab
```

6. Optional - run the same deploy as an integration test inside GitHub Actions. Add `.github/workflows/k8s-test.yml`:

```yaml
name: k8s-test

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  kind-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: helm/kind-action@v1
        with:
          cluster_name: ci
      - name: Deploy
        run: |
          kubectl apply -f k8s/
          kubectl rollout status deployment/cicd-lab --timeout=180s
      - name: Smoke test
        run: |
          kubectl run curl --image=curlimages/curl:8.11.1 --restart=Never --rm -i -- \
            curl -fsS http://cicd-lab/healthz
```

**Expected result:** `curl` returns the JSON message. After step 5 the version changes from `v1` to `v2` with no downtime, and `rollout history` shows 2 revisions. The optional workflow creates a throw-away cluster on the runner, deploys and passes the smoke test.

**Break it and fix it:**

1. Deploy an image tag that does not exist:

```bash
kubectl set image deployment/cicd-lab app=ghcr.io/<your-user-lowercase>/cicd-lab:does-not-exist
kubectl rollout status deployment/cicd-lab --timeout=60s
kubectl get pods
```

2. The rollout times out. One new pod is in `ErrImagePull` / `ImagePullBackOff`. Because `maxUnavailable: 0`, the 3 old pods keep serving traffic: `curl` still works. This is why readiness probes and safe rollout settings matter.
3. Roll back:

```bash
kubectl rollout undo deployment/cicd-lab
kubectl rollout status deployment/cicd-lab
```

4. Bonus: remove the `readinessProbe`, deploy a version whose `/healthz` is broken, and notice that Kubernetes now sends traffic to broken pods. Put the probe back.

---

## Lab 11 - GitOps with Argo CD: sync, self-heal and rollback with Git

**Goal:** Install Argo CD in kind, let it deploy the `k8s/` folder from Git, and see sync, self-heal and Git-based rollback.

**Steps:**

1. Clean up the manual deployment from Lab 10 (Argo CD will own it now):

```bash
kubectl delete -f k8s/
```

2. Install Argo CD:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server --timeout=300s
```

3. Get the initial admin password and open the UI:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
kubectl -n argocd port-forward service/argocd-server 8443:443
```

   Open `https://localhost:8443` (accept the self-signed certificate) and log in as `admin`. On Windows PowerShell without `base64`, copy the encoded value and decode it with `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("<value>"))`.

4. Create `argocd/application.yaml` in the `cicd-lab` repository:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cicd-lab
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<your-user>/cicd-lab.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: cicd-lab
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

5. Push the repository changes, then apply the Application:

```bash
git add argocd/application.yaml k8s/
git commit -m "Add Argo CD application"
git push
kubectl apply -f argocd/application.yaml
kubectl -n argocd get applications
kubectl -n cicd-lab get pods
```

6. Make a GitOps change: in `k8s/deployment.yaml` change `APP_VERSION` value to `"v3"` (or change the image tag to a newer short SHA). Commit and push. Argo CD polls Git about every 3 minutes; click **Refresh** in the UI to see it sooner.

**Expected result:** The application shows **Synced** and **Healthy**. After your push it becomes **OutOfSync** for a moment, then syncs automatically and the pods roll to the new version. The **History and Rollback** view lists each Git revision that was deployed.

**Break it and fix it:**

1. **Drift:** change the cluster by hand:

```bash
kubectl -n cicd-lab scale deployment/cicd-lab --replicas=1
kubectl -n cicd-lab get deployment cicd-lab -w
```

   Within seconds Argo CD changes it back to 3 replicas (`selfHeal: true`). Git is the source of truth, not `kubectl`.
2. **Bad commit:** push an invalid change, for example set `replicas: "three"`. Argo CD shows a sync error. Fix it the GitOps way:

```bash
git revert HEAD
git push
```

   The application returns to **Synced** and **Healthy**. The Git history is your deployment audit log.
3. **Prune:** delete `k8s/service.yaml` from Git and push. Argo CD deletes the Service from the cluster because `prune: true`. Restore the file.
4. Clean up when finished: `kind delete cluster --name cicd-lab`.

---

## Lab 12 - Reusable workflow (the GitHub Actions "shared library")

**Goal:** Move the Python test job into a reusable workflow and call it from CI, passing inputs.

**Steps:**

1. Create `.github/workflows/reusable-python-test.yml`:

```yaml
name: reusable-python-test

on:
  workflow_call:
    inputs:
      python-version:
        type: string
        required: false
        default: "3.12"
      working-directory:
        type: string
        required: false
        default: "."
    outputs:
      tests-passed:
        description: "true if tests passed"
        value: ${{ jobs.test.outputs.passed }}

jobs:
  test:
    runs-on: ubuntu-latest
    outputs:
      passed: ${{ steps.result.outputs.passed }}
    defaults:
      run:
        working-directory: ${{ inputs.working-directory }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ inputs.python-version }}
          cache: pip
      - run: pip install -r requirements.txt
      - run: pytest -q
      - id: result
        run: echo "passed=true" >> "$GITHUB_OUTPUT"
```

2. Create `.github/workflows/ci-reusable.yml` that calls it twice:

```yaml
name: ci-reusable

on:
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  py312:
    uses: ./.github/workflows/reusable-python-test.yml
    with:
      python-version: "3.12"

  py313:
    uses: ./.github/workflows/reusable-python-test.yml
    with:
      python-version: "3.13"

  report:
    needs: [py312, py313]
    runs-on: ubuntu-latest
    steps:
      - run: |
          echo "3.12 passed: ${{ needs.py312.outputs.tests-passed }}"
          echo "3.13 passed: ${{ needs.py313.outputs.tests-passed }}"
```

3. Push and run it with **Run workflow**.

**Expected result:** The run graph shows `py312 / test` and `py313 / test`, then `report`, which prints `true` twice.

**Break it and fix it:**

1. In the caller, rename the input to `python_version` (underscore). The workflow fails before any job starts with an error like `Invalid input, python_version is not defined in the referenced workflow`. Fix the name.
2. Add `secrets: inherit` only when the reusable workflow needs secrets. Try reading `${{ secrets.SOME_SECRET }}` inside the reusable workflow without passing secrets; the value is empty. Lesson: reusable workflows do not get the caller's secrets automatically.
3. Bonus: move the reusable workflow to a separate repository and call it as `<your-user>/ci-templates/.github/workflows/reusable-python-test.yml@v1`. Tag `v1`, then think about why pinning to a tag or SHA is important (same reason as Jenkins library pinning in Lab 9).

---

## Practice tasks

Do these on your own. Each should take 15 - 60 minutes. Hints are short on purpose.

1. **Lint job:** Add a `lint` job that runs `ruff check .` and make it run in parallel with `test`. Hint: two jobs without `needs:` run in parallel.
2. **Path filters:** Make the CI workflow skip when only `*.md` files change. Hint: `paths-ignore:` under `push` and `pull_request`.
3. **Concurrency:** Cancel older runs on the same branch when a new commit is pushed. Hint: `concurrency: group: ${{ github.workflow }}-${{ github.ref }}` with `cancel-in-progress: true`.
4. **Scheduled scan:** Add a nightly workflow that runs Trivy against the `main` image in GHCR, so new CVEs are found even when nobody pushes code. Hint: `on: schedule: - cron: "0 3 * * *"`.
5. **SemVer release:** When you push a Git tag like `v1.2.0`, build the image and tag it `1.2.0` and `1.2.0-<short-sha>`. Hint: `on: push: tags: ["v*"]` and `${GITHUB_REF_NAME#v}`.
6. **Coverage gate:** Fail the pipeline if test coverage is below 80 percent. Hint: `pip install pytest-cov` and `pytest --cov=app --cov-fail-under=80`.
7. **Job summary:** Write a Markdown table of the image name, tag and digest to the run summary page. Hint: `echo "| Image | Digest |" >> "$GITHUB_STEP_SUMMARY"`.
8. **Dependabot:** Add `.github/dependabot.yml` for `pip`, `docker` and `github-actions` ecosystems with weekly updates.
9. **Pin actions by SHA:** Replace `actions/checkout@v4` with the full commit SHA of the same version, and keep the version in a comment.
10. **Hadolint:** Add a job that lints the Dockerfile with `docker run --rm -i hadolint/hadolint < Dockerfile`. Then introduce a warning (for example `apt-get install` without `--no-install-recommends`) and fix it.
11. **Jenkins `when` and `parallel`:** In the Jenkinsfile, add a `Security` stage with two parallel substages: a gitleaks scan and a Trivy file system scan (`trivy fs .`). Run them only on `main`.
12. **Jenkins `post` notifications:** Add a `post { fixed { ... } regression { ... } }` block that prints different messages when a build becomes green again or turns red.
13. **Jenkins parameters:** Add a `choice` parameter `TARGET_ENV` with values `dev`, `staging`, `prod`, and print a different message per environment using `when { expression { params.TARGET_ENV == 'prod' } }`.
14. **GitLab CI translation:** Create a free GitLab.com project, push the same app, and write a `.gitlab-ci.yml` with `test`, `build` and `deploy` stages. Make `deploy` a `when: manual` job on the default branch only.
15. **Kustomize overlays:** Restructure `k8s/` into `base/` and `overlays/staging`, `overlays/production` with different replica counts. Point two Argo CD Applications at the two overlays.
16. **Pre-commit hooks:** Add a `.pre-commit-config.yaml` with gitleaks and ruff hooks, install with `pre-commit install`, and confirm a fake secret is blocked before commit.
17. **Measure lead time:** Write a small script that takes a commit SHA and prints the time between the commit timestamp and the successful `image` workflow run for that SHA (use `gh run list --json` and `git show -s --format=%cI`).
18. **Artifact retention:** Set `retention-days: 5` on uploaded artifacts, and add a GHCR cleanup rule (or a scheduled workflow) that deletes untagged image versions older than 30 days.

---

## Challenges (with solutions)

Try each challenge yourself first. Open the solution only after a real attempt.

### Challenge 1 - Build once, promote the same digest through three environments

Create one workflow that builds the image once, then deploys the **same digest** to `dev` (automatic), `staging` (automatic, after a smoke test) and `production` (manual approval). No job after the build is allowed to run `docker build`.

<details>
<summary>Solution</summary>

```yaml
name: release

on:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      ref: ${{ steps.out.outputs.ref }}
    steps:
      - uses: actions/checkout@v4
      - id: vars
        run: echo "image=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_OUTPUT"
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
          tags: ${{ steps.vars.outputs.image }}:${{ github.sha }}
      - id: out
        run: echo "ref=${{ steps.vars.outputs.image }}@${{ steps.push.outputs.digest }}" >> "$GITHUB_OUTPUT"

  deploy-dev:
    needs: build
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.ref }} to dev"

  deploy-staging:
    needs: [build, deploy-dev]
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.ref }} to staging"
      - run: echo "Running smoke tests against staging"

  deploy-production:
    needs: [build, deploy-staging]
    runs-on: ubuntu-latest
    environment: production   # has required reviewers
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.ref }} to production"
```

Key ideas:

- The image reference passed between jobs is `image@sha256:...` (a digest), which cannot change.
- Each environment differs only by configuration and secrets, not by the artifact.
- The `production` environment has required reviewers, so the job waits for approval.
- In a GitOps setup, each deploy job would instead commit the digest into the environment folder of the config repository.

</details>

---

### Challenge 2 - Deploy to the cloud with OIDC and no stored keys

Configure GitHub Actions to call AWS (or another cloud) without any access key stored in GitHub secrets. Only the `production` environment of your repository may assume the production role.

<details>
<summary>Solution</summary>

1. In AWS IAM, add an **OIDC identity provider**: URL `https://token.actions.githubusercontent.com`, audience `sts.amazonaws.com`.
2. Create a role `gha-deploy-prod` with this trust policy (replace the account ID, user and repository):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:<your-user>/cicd-lab:environment:production"
        }
      }
    }
  ]
}
```

3. Attach only the permissions the deploy needs (least privilege), for example push to one ECR repository.
4. Workflow:

```yaml
name: deploy-aws

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/gha-deploy-prod
          aws-region: eu-west-1
          role-session-name: gha-${{ github.run_id }}
      - run: aws sts get-caller-identity
```

Test: run the same job with `environment: staging`. AWS refuses with `Not authorized to perform sts:AssumeRoleWithWebIdentity`, because the `sub` claim does not match. This proves the trust is scoped.

</details>

---

### Challenge 3 - Canary release with Argo Rollouts on kind

Install Argo Rollouts, convert the Deployment into a Rollout with steps 25% > pause > 50% > pause > 100%, release a new version, then abort a bad release.

<details>
<summary>Solution</summary>

```bash
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
# kubectl plugin: download kubectl-argo-rollouts from the Argo Rollouts releases page and put it on PATH
```

`k8s-rollout/rollout.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: cicd-lab
spec:
  replicas: 4
  revisionHistoryLimit: 3
  selector:
    matchLabels:
      app: cicd-lab
  template:
    metadata:
      labels:
        app: cicd-lab
    spec:
      containers:
        - name: app
          image: ghcr.io/<your-user-lowercase>/cicd-lab:<short-sha>
          env:
            - name: APP_VERSION
              value: "v1"
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
  strategy:
    canary:
      steps:
        - setWeight: 25
        - pause: {}
        - setWeight: 50
        - pause: { duration: 60s }
        - setWeight: 100
```

```bash
kubectl apply -f k8s-rollout/rollout.yaml
kubectl argo rollouts get rollout cicd-lab --watch

# release v2: the rollout stops at 25% and waits (pause: {} means manual)
kubectl patch rollout cicd-lab --type json \
  -p '[{"op":"replace","path":"/spec/template/spec/containers/0/env/0/value","value":"v2"}]'

kubectl argo rollouts promote cicd-lab     # continue to 50% and then 100%

# bad release: set an image tag that does not exist, then abort
kubectl argo rollouts set image cicd-lab app=ghcr.io/<your-user-lowercase>/cicd-lab:bad
kubectl argo rollouts abort cicd-lab       # traffic goes back to the stable version
kubectl argo rollouts undo cicd-lab        # set the spec back to the previous revision
```

Without a service mesh or ingress, Argo Rollouts approximates the weight with the number of pods (25% of 4 replicas = 1 pod). With a traffic router (Istio, NGINX, Gateway API plugin) the weight is exact. In production, add an `analysis` step that queries Prometheus and aborts automatically.

</details>

---

### Challenge 4 - Cut a 25-minute pipeline to under 10 minutes

A team's pull request pipeline takes 25 minutes: checkout with full history (2 min), `npm install` without cache (6 min), lint (1 min), unit tests (4 min), Docker build without cache (7 min), E2E tests (5 min). All steps run in one job, one after another. Write the improved design.

<details>
<summary>Solution</summary>

| Change | Saving |
|---|---|
| Shallow checkout (`fetch-depth: 1`) | about 1.5 min |
| `npm ci` with `actions/setup-node` `cache: npm` | about 5 min |
| Run lint, unit tests and Docker build as **parallel jobs** | the longest one sets the time instead of the sum |
| Docker build with BuildKit cache (`cache-from/cache-to: type=gha`) and correct layer order | about 5 min |
| Move full E2E to `main` merges and nightly; keep a 1-minute smoke E2E on PRs | about 4 min |
| Shard unit tests over 2 runners (matrix `shard: [1, 2]`) | about 2 min |
| `concurrency` with `cancel-in-progress` | saves runner capacity |

```yaml
name: pr

on:
  pull_request:

concurrency:
  group: pr-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run lint

  unit:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        shard: [1, 2]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npx jest --shard=${{ matrix.shard }}/2

  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v6
        with:
          push: false
          cache-from: type=gha
          cache-to: type=gha,mode=max

  smoke-e2e:
    needs: [unit, image]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "run a small tagged subset of E2E tests here"
```

Result: about 6 - 9 minutes. Always **measure before and after**, and watch the cache hit rate.

</details>

---

### Challenge 5 - Database change with a safe rollback (expand-contract with Flyway)

The app must rename column `customers.name` to `full_name`. Show the migrations, the release order, and a CI job that tests the migrations against a real PostgreSQL database.

<details>
<summary>Solution</summary>

Migrations in `db/migration/`:

```sql
-- V1__create_customers.sql
CREATE TABLE customers (
    id   SERIAL PRIMARY KEY,
    name VARCHAR(200) NOT NULL
);

-- V2__expand_add_full_name.sql
ALTER TABLE customers ADD COLUMN full_name VARCHAR(200);

-- V3__backfill_full_name.sql
UPDATE customers SET full_name = name WHERE full_name IS NULL;

-- V4__contract_drop_name.sql   (ship only in a LATER release)
ALTER TABLE customers DROP COLUMN name;
```

Release order:

1. Release A: V2 + app writes both `name` and `full_name`, reads `name`. Rollback of the app to the previous version is safe (it ignores `full_name`).
2. Release B: V3 backfill + app reads `full_name`, still writes both. Rollback to A is safe (A still reads `name`, which is still written).
3. Release C: app uses only `full_name`. Rollback to B is safe.
4. Release D (weeks later): V4 drops `name`. Only now is the change irreversible, and no running code needs the old column.

CI job that runs the migrations against a real database:

```yaml
name: db-migrations

on:
  pull_request:
    paths: ["db/**"]

permissions:
  contents: read

jobs:
  flyway:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: app
          POSTGRES_DB: shop
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U app"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - name: Run Flyway migrate
        run: |
          docker run --rm --network host \
            -v "$PWD/db/migration:/flyway/sql" \
            flyway/flyway:10 \
            -url=jdbc:postgresql://localhost:5432/shop -user=app -password=app \
            migrate
      - name: Show migration history
        run: |
          docker run --rm --network host \
            -v "$PWD/db/migration:/flyway/sql" \
            flyway/flyway:10 \
            -url=jdbc:postgresql://localhost:5432/shop -user=app -password=app \
            info
```

The password here is only for a throw-away CI database container; real database passwords come from secrets. If a migration is wrong in production, you **roll forward** with a new migration (for example `V5__fix.sql`) instead of editing an applied one.

</details>

---

## What to do next

- Revise with [03-Cheat-Sheet.md](03-Cheat-Sheet.md).
- Practise speaking with [04-Interview-QA.md](04-Interview-QA.md). Use your lab results as real examples ("In my lab, the Trivy gate blocked an image with a critical PyYAML CVE...").
