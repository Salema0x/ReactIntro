# Module 4 — CI/CD

> This is where DevOps becomes real automation. You'll build pipelines that take code from commit to production with no manual steps. Concepts were introduced in [00-foundation.md](./00-foundation.md#05-cicd-concepts); here we go hands-on with Jenkins, GitHub Actions, and GitLab CI.

Topics: Pipelines · Build/Test/Deploy stages · Secrets management · Jenkins · GitHub Actions · GitLab CI/CD — with complete example pipelines.

---

## 4.1 Pipeline anatomy (tool-agnostic)

A **pipeline** is an automated sequence of **stages**, each with **steps/jobs**, triggered by an event (push, PR, tag, schedule, manual).

```
Trigger (push/PR)
   │
   ├─ Stage: Build      → compile / install deps / build artifact or image
   ├─ Stage: Test       → unit tests → integration tests → coverage
   ├─ Stage: Quality    → lint, static analysis (SonarQube), security scan (SAST/SCA)
   ├─ Stage: Package    → build & tag artifact / Docker image, push to registry
   ├─ Stage: Deploy-Stg → deploy to staging
   ├─ Stage: Test-E2E   → smoke / end-to-end tests against staging
   ├─ Approval gate     → (manual for continuous delivery)
   └─ Stage: Deploy-Prod→ deploy to production → smoke test → notify
```

**Core concepts:**
- **Runner / Agent / Executor** — the machine (or container) that runs jobs (GitHub-hosted runner, GitLab Runner, Jenkins agent).
- **Artifact** — build output passed between stages or published (image, jar, zip).
- **Cache** — speed up by reusing deps between runs.
- **Matrix** — run the same job across versions/OSes in parallel.
- **Environment** — named deploy target (staging/prod) with its own secrets + approvals.
- **Fail fast** — cheap checks (lint/unit) before expensive ones (e2e/deploy).

**Build once, promote everywhere** — build the artifact/image **once**, then promote that *same* immutable artifact through staging → prod. Never rebuild per environment.

**Deployment strategies (know all of these):**
- **Recreate** — stop old, start new (downtime).
- **Rolling** — replace instances gradually (k8s default).
- **Blue/Green** — two identical environments; switch traffic from blue→green instantly; instant rollback.
- **Canary** — send a small % of traffic to the new version, watch metrics, ramp up.

**🎯 Interview questions.** "What stages are in a pipeline?" · "What's a runner/agent?" · "What's an artifact and why build once?" · "Blue/green vs canary vs rolling?" · "How do you make a pipeline fast?" (parallelize, cache, fail fast, run e2e only when needed).

---

## 4.2 Secrets Management in CI/CD

**The rule:** secrets (API keys, cloud creds, DB passwords, tokens) **never** go in the repo, the pipeline YAML, or logs.

**Where they go instead:**
- Native secret stores: **GitHub Actions Secrets / Environments**, **GitLab CI/CD Variables (masked + protected)**, **Jenkins Credentials**.
- Dedicated vaults: **HashiCorp Vault**, **AWS Secrets Manager / SSM Parameter Store**, **Azure Key Vault**, **GCP Secret Manager**.
- **OIDC federation** (best practice 2026): the pipeline assumes a cloud IAM role via short-lived OIDC tokens — **no long-lived cloud keys stored at all**. GitHub Actions ↔ AWS IAM via OIDC is the gold standard.

**Best practices:**
- Mask secrets in logs; never `echo` them.
- Scope secrets to environments (prod secrets only available to prod jobs with approval).
- Rotate regularly; prefer short-lived/OIDC over static keys.
- Scan repos for leaked secrets (gitleaks, truffleHog, GitHub secret scanning).

**🎯 Interview questions.** "How do you handle secrets in a pipeline?" · "What's OIDC in CI/CD and why is it better than stored AWS keys?" · "A secret leaked into a commit — what do you do?" (rotate it immediately, then purge history) · "How do you prevent secrets being logged?".

---

## 4.3 GitHub Actions

**What it is.** CI/CD built into GitHub. Workflows are YAML in `.github/workflows/`. Concepts: **workflow** → **jobs** (run on runners, parallel by default) → **steps** (commands or reusable **actions**). Triggered by **events** (`on:`).

### Complete example: Node app → test → build Docker image → push → deploy

`.github/workflows/ci-cd.yml`:
```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read
  id-token: write   # required for AWS OIDC

env:
  IMAGE: ghcr.io/${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  build-and-push:
    needs: test                       # only after tests pass
    if: github.ref == 'refs/heads/main'   # only on main
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build & push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ env.IMAGE }}:${{ github.sha }}
            ${{ env.IMAGE }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build-and-push
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production           # enables required approvals + scoped secrets
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS via OIDC (no stored keys!)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-deploy
          aws-region: eu-west-1
      - name: Deploy to ECS
        run: |
          aws ecs update-service \
            --cluster prod --service web \
            --force-new-deployment
```

**Matrix example** (test across versions):
```yaml
strategy:
  matrix:
    node: [18, 20, 22]
runs-on: ubuntu-latest
steps:
  - uses: actions/setup-node@v4
    with: { node-version: '${{ matrix.node }}' }
```

**Key features:** reusable workflows (`workflow_call`), composite actions, caching, environments + approvals, OIDC, self-hosted runners, concurrency control.

**🎯 Interview questions.** "Workflow vs job vs step?" · "How do jobs share data?" (artifacts / outputs / cache) · "How do you run jobs sequentially?" (`needs:`) · "What's `GITHUB_TOKEN`?" (auto-generated scoped token per run) · "How do you deploy only from main?" (`if:` condition).

---

## 4.4 GitLab CI/CD

**What it is.** CI/CD defined in `.gitlab-ci.yml`, executed by **GitLab Runners**. Concepts: **stages** (run in order) → **jobs** (run in parallel within a stage). Built into GitLab.

### Complete example
`.gitlab-ci.yml`:
```yaml
stages: [build, test, package, deploy]

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

cache:
  paths: [node_modules/]

build:
  stage: build
  image: node:20
  script:
    - npm ci
    - npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 hour

unit-tests:
  stage: test
  image: node:20
  script:
    - npm ci
    - npm test
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'

lint:
  stage: test
  image: node:20
  script: [npm ci, npm run lint]

package:
  stage: package
  image: docker:27
  services: [docker:27-dind]
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $IMAGE .
    - docker push $IMAGE

deploy-staging:
  stage: deploy
  image: alpine
  environment: { name: staging, url: https://staging.example.com }
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  script:
    - apk add --no-cache curl
    - ./deploy.sh staging

deploy-prod:
  stage: deploy
  image: alpine
  environment: { name: production, url: https://example.com }
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual          # manual approval gate (continuous delivery)
  script: [./deploy.sh production]
```

**Key features:** `rules`/`only`/`except` (when jobs run), `needs:` (DAG for faster pipelines), environments, manual gates, `include` (reuse templates), CI/CD variables (masked/protected), GitLab Runner types (shared/specific/group).

**🎯 Interview questions.** "Stages vs jobs in GitLab?" · "What's a GitLab Runner and executor types?" (shell, docker, kubernetes) · "How do artifacts pass between stages?" · "How do you add a manual approval?" (`when: manual`) · "`rules` vs `only/except`?" (rules is the modern, flexible way).

---

## 4.5 Jenkins

**What it is.** The veteran, self-hosted, plugin-driven automation server. Still huge in enterprises. Pipelines are written in a **`Jenkinsfile`** (Groovy-based, "Pipeline as Code"). Architecture: **controller (master)** + **agents (nodes)** that execute jobs.

### Declarative pipeline example
`Jenkinsfile`:
```groovy
pipeline {
    agent any
    environment {
        IMAGE = "myregistry/myapp:${env.BUILD_NUMBER}"
        AWS_CREDS = credentials('aws-deploy')   // from Jenkins Credentials store
    }
    options { timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds() }
    stages {
        stage('Checkout') { steps { checkout scm } }

        stage('Build') {
            steps { sh 'npm ci && npm run build' }
        }

        stage('Test') {
            parallel {
                stage('Unit')  { steps { sh 'npm test' } }
                stage('Lint')  { steps { sh 'npm run lint' } }
            }
            post { always { junit 'reports/*.xml' } }
        }

        stage('Docker Build & Push') {
            when { branch 'main' }
            steps {
                sh 'docker build -t $IMAGE .'
                withCredentials([usernamePassword(credentialsId: 'registry',
                    usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo $P | docker login -u $U --password-stdin'
                    sh 'docker push $IMAGE'
                }
            }
        }

        stage('Deploy to Prod') {
            when { branch 'main' }
            steps {
                input message: 'Deploy to production?'   // manual approval gate
                sh './deploy.sh production $IMAGE'
            }
        }
    }
    post {
        success { echo 'Pipeline succeeded' }
        failure { mail to: 'team@example.com', subject: "Build ${env.BUILD_NUMBER} failed" }
        always  { cleanWs() }
    }
}
```

**Key concepts:** declarative vs scripted pipelines, agents/nodes, plugins (the power and the pain), Jenkins Credentials store, `post` blocks, parallel stages, `input` for approval, shared libraries (reuse pipeline code), webhooks/polling triggers, Blue Ocean UI.

**Why companies still use it.** Self-hosted control, mature, runs anything, massive plugin ecosystem, on-prem/air-gapped support.

**🎯 Interview questions.** "Declarative vs scripted pipeline?" · "Controller vs agent?" · "How do you store credentials in Jenkins?" (Credentials plugin, `withCredentials`) · "How do you trigger a build?" (webhook, poll SCM, cron, manual) · "What's a shared library?" · "Downsides of Jenkins?" (plugin hell, maintenance, scaling agents).

---

## 4.6 Tool comparison (interview)

| | Jenkins | GitHub Actions | GitLab CI/CD |
|---|---------|----------------|--------------|
| Hosting | Self-hosted | SaaS (or self-hosted runners) | SaaS or self-hosted |
| Config | Jenkinsfile (Groovy) | YAML in `.github/workflows` | `.gitlab-ci.yml` |
| Setup effort | High (you run it) | Low | Low–Medium |
| Ecosystem | Plugins (huge, fragile) | Marketplace actions | Built-in features |
| Best for | Enterprise/on-prem, complex | GitHub repos, OSS | All-in-one DevOps platform |

> 💡 Trend: managed/YAML-based (Actions, GitLab) for new projects; Jenkins persists in large enterprises and regulated/on-prem environments.

---

## Module 4 capstone (do this for real)
Take a simple web app and build a full pipeline in **GitHub Actions**:
1. On PR: install deps, lint, run unit tests (fail the PR if red).
2. On merge to main: build a Docker image, tag with the commit SHA, push to GHCR.
3. Deploy to a staging environment automatically.
4. Require a manual approval to deploy to production.
5. Add a secret via Actions Secrets and use it without leaking it to logs.
6. Bonus: set up AWS OIDC so no cloud keys are stored.

Then replicate the same pipeline in **GitLab CI** and a **Jenkinsfile** to prove you understand all three.

## Module 4 checklist
- [ ] Explain pipeline stages and the build-once/promote principle.
- [ ] Compare blue/green, canary, rolling deployments.
- [ ] Handle secrets correctly (native stores + OIDC).
- [ ] Write a GitHub Actions workflow with jobs, needs, matrix, environments.
- [ ] Write a `.gitlab-ci.yml` with stages, artifacts, manual gates.
- [ ] Write a declarative Jenkinsfile with parallel stages and approval.
- [ ] Compare the three tools and justify a choice.

Next → [05-containers.md](./05-containers.md)
