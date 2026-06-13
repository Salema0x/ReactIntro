# Module 11 — 5 Portfolio Projects (Beginner → Advanced)

> Projects are what get you hired. A GitHub profile with these 5 projects — clean READMEs, diagrams, IaC, CI/CD — beats a stack of certifications. Build them in order; each reuses skills from the last.

For each project: **architecture · tools · step-by-step · folder structure · GitHub repo structure.** Put each on GitHub with a strong README (problem, architecture diagram, how to run, what you learned).

> 💡 README formula for every project: **Overview → Architecture diagram → Tech stack → Prerequisites → Setup/Run → How it works → CI/CD → Lessons learned → Teardown.** Recruiters skim READMEs first.

---

## Project 1 — Linux + Git + Docker (Beginner)
**"Containerized multi-service app with automated host setup."**

**Goal.** Prove you can operate Linux, version code, and containerize an app.

**Architecture.**
```
[Browser] → [Nginx reverse proxy :80] → [Flask/Node API :5000] → [Postgres]
                                                              → [Redis cache]
   All on one Linux VM, all in Docker, orchestrated by Docker Compose.
   A Bash script provisions the host; systemd ensures the stack starts on boot.
```

**Tools.** Ubuntu VM, Bash, Git/GitHub, Docker, Docker Compose, Nginx, Postgres, Redis.

**Step-by-step.**
1. Provision an Ubuntu VM; create a non-root `deploy` user with SSH key auth; disable password SSH; set up `ufw` (allow 22, 80).
2. Write a small API (`/`, `/health`, a counter stored in Redis, data in Postgres).
3. Write a **multi-stage Dockerfile** (non-root, healthcheck, `.dockerignore`).
4. Write **compose.yaml** wiring nginx + api + postgres + redis with named volumes + healthchecks.
5. Write a **Bash bootstrap script** (`setup.sh`, `set -euo pipefail`) that installs Docker, clones the repo, and runs `docker compose up -d`.
6. Write a **systemd unit** so the Compose stack starts on boot.
7. Write a **backup script** (pg_dump → tar → keep last 7) scheduled via cron.
8. Document everything; push to GitHub with a clean history (feature branches + PRs).

**Folder / repo structure.**
```
project1-docker-app/
├── README.md
├── docs/architecture.png
├── api/
│   ├── app.py (or index.js)
│   ├── requirements.txt
│   └── Dockerfile
├── nginx/nginx.conf
├── scripts/
│   ├── setup.sh
│   ├── backup.sh
│   └── healthcheck.sh
├── systemd/myapp.service
├── compose.yaml
├── .env.example
├── .dockerignore
└── .gitignore
```

**What you demonstrate.** Linux admin, SSH hardening, Bash automation, Docker + Compose, networking basics, Git workflow.

---

## Project 2 — Docker + Jenkins + AWS (Intermediate)
**"CI/CD pipeline that builds, tests, and deploys a containerized app to AWS."**

**Goal.** Prove you can automate build→test→deploy to the cloud.

**Architecture.**
```
[GitHub] --webhook--> [Jenkins on EC2]
   Jenkins: checkout → test → build Docker image → push to ECR
          → deploy to EC2 (or ECS) → smoke test → notify Slack
[Users] → [ALB] → [EC2/ECS running the container] → [RDS]
Images stored in [Amazon ECR]; secrets in [SSM Parameter Store].
```

**Tools.** Jenkins, Docker, AWS (EC2, ECR, ECS/EC2, ALB, RDS, IAM, SSM), GitHub webhooks, Slack.

**Step-by-step.**
1. Launch an EC2 instance; install Jenkins + Docker; secure it (SG: 8080 from your IP, 22 from your IP).
2. Create an **ECR** repo; create an **IAM role** for Jenkins/EC2 to push/pull (no static keys).
3. Containerize the app (reuse Project 1's image approach).
4. Write a **Jenkinsfile**: stages = Checkout → Unit Test → Build Image → Scan (Trivy) → Push to ECR → Deploy → Smoke Test → Notify.
5. Store secrets in **SSM Parameter Store**; pull at deploy time (no secrets in Jenkins logs/repo).
6. Set up a **GitHub webhook** to trigger builds on push.
7. Deploy target: ECS Fargate service behind an ALB (preferred) or EC2 + `docker run`.
8. Add a manual approval stage for prod; add Slack notifications on success/failure.

**Folder / repo structure.**
```
project2-cicd-aws/
├── README.md
├── docs/pipeline-diagram.png
├── app/ (+ Dockerfile)
├── Jenkinsfile
├── deploy/
│   ├── deploy.sh
│   └── task-definition.json   # if ECS
├── jenkins/setup-notes.md
└── .gitignore
```

**What you demonstrate.** CI/CD design, Jenkins pipelines, Docker registries, AWS deployment, IAM roles, secrets handling, image scanning.

---

## Project 3 — Terraform + AWS (Intermediate → Advanced)
**"Production-style AWS infrastructure, fully as code."**

**Goal.** Prove you can design and provision cloud infrastructure with IaC.

**Architecture.** The HA 3-tier app from [07-cloud-aws.md](./07-cloud-aws.md) / [08-terraform.md](./08-terraform.md):
```
Route53 → ACM(TLS) → ALB (public subnets, 2 AZ)
                       → ECS Fargate / ASG EC2 (private app subnets, 2 AZ)
                       → RDS Postgres Multi-AZ (private data subnets, 2 AZ)
NAT GW for outbound; S3 for artifacts; CloudWatch alarms; all via reusable modules.
Remote state in S3 + DynamoDB lock. CI runs fmt/validate/tfsec/plan.
```

**Tools.** Terraform/OpenTofu, AWS (VPC, ALB, ECS/EC2+ASG, RDS, Route53, ACM, S3, CloudWatch, IAM), GitHub Actions, tfsec.

**Step-by-step.**
1. Bootstrap **remote state** (S3 bucket + DynamoDB lock table).
2. Write a **VPC module** (subnets pub/priv × 2 AZ, IGW, NAT, route tables).
3. Write **ALB**, **compute (ECS Fargate or EC2+ASG)**, and **RDS** modules.
4. Compose them in `environments/dev` and `environments/prod` with separate state + `*.tfvars`.
5. Add Route53 record + ACM cert + HTTPS listener.
6. Add CloudWatch alarms (CPU, ALB 5xx, unhealthy hosts) + billing alarm.
7. Add a **GitHub Actions** workflow: `fmt → validate → tfsec → plan` on PR, `apply` on merge (OIDC, no static keys).
8. Document with an architecture diagram; show `plan` output in the README.

**Folder / repo structure.** (See [08-terraform.md](./08-terraform.md#87-complete-project--ha-web-app-infrastructure-on-aws).)
```
project3-terraform-aws/
├── README.md
├── docs/architecture.png
├── modules/{vpc,alb,ecs,rds}/
├── environments/{dev,prod}/
├── .github/workflows/terraform.yml
└── .gitignore   # *.tfstate, .terraform/, *.tfvars(secrets)
```

**What you demonstrate.** IaC mastery, modules, remote state, multi-env, AWS networking/HA design, IaC security scanning, GitOps for infra.

---

## Project 4 — Kubernetes Deployment (Advanced)
**"Microservices on Kubernetes with Ingress, autoscaling, and observability."**

**Goal.** Prove you can deploy and operate containerized workloads on k8s.

**Architecture.**
```
[Users] → [Ingress (nginx/ALB) + TLS via cert-manager]
            → web Deployment (HPA)  ┐
            → api Deployment (HPA)  ├─ ClusterIP Services
            → postgres StatefulSet (PVC) ┘
ConfigMaps + Secrets (External Secrets); Prometheus + Grafana + Loki for observability;
Packaged with Helm; deployed via GitHub Actions (or Argo CD for GitOps).
Cluster: EKS (or kind/minikube locally).
```

**Tools.** Kubernetes (EKS or kind/minikube), kubectl, Helm, nginx-ingress, cert-manager, HPA + metrics-server, kube-prometheus-stack, Loki/Grafana, GitHub Actions (or Argo CD).

**Step-by-step.**
1. Containerize web + api; push images to a registry.
2. Write manifests: Deployments, ClusterIP Services, ConfigMap, Secret, Postgres StatefulSet + PVC.
3. Add **liveness/readiness probes** + **resource requests/limits**.
4. Install **nginx-ingress** + **cert-manager**; create an Ingress with host/path routing + TLS.
5. Add **HPA** (scale on CPU/RPS) + metrics-server; load-test to watch it scale.
6. Package as a **Helm chart** with dev/prod values; do an upgrade + rollback.
7. Install **kube-prometheus-stack** + **Loki**; build a golden-signals dashboard; add an alert.
8. CI/CD: GitHub Actions builds/pushes images and `helm upgrade`s on merge (or Argo CD syncs from Git = GitOps).
9. Demonstrate self-healing (delete a pod) and rolling update (new image tag).

**Folder / repo structure.**
```
project4-kubernetes/
├── README.md
├── docs/architecture.png
├── apps/{web,api}/ (+ Dockerfiles)
├── k8s/                 # raw manifests (or)
├── charts/myapp/        # Helm chart (templates/, values-dev.yaml, values-prod.yaml)
├── observability/       # prometheus/grafana/loki values
├── .github/workflows/deploy.yml
└── .gitignore
```

**What you demonstrate.** K8s objects, Ingress/TLS, autoscaling, StatefulSets/storage, Helm, observability, GitOps/CD, troubleshooting.

---

## Project 5 — Production-grade DevOps Platform (Capstone / Job-Ready)
**"End-to-end platform: IaC + GitOps + K8s + full observability + security."**

**Goal.** The portfolio centerpiece. Show you can design, build, secure, and operate a complete platform — what a real Platform/DevOps engineer delivers.

**Architecture.**
```
                ┌─────────────── GitHub (app + infra + manifests) ───────────────┐
                │  PR → CI: test, SAST/SCA/IaC/image scan, build+sign image       │
                └───────────────┬──────────────────────────┬─────────────────────┘
                  Terraform (OIDC)│                          │ Argo CD (GitOps pull)
                ┌────────────────▼──────────┐    ┌───────────▼────────────────────┐
                │ AWS: VPC(2AZ), EKS, RDS,   │    │ EKS cluster:                    │
                │ ECR, S3, Route53, ACM,     │───▶│  Ingress+TLS(cert-manager)      │
                │ KMS, IAM(IRSA), CloudTrail │    │  web/api (HPA), Postgres(ext)   │
                │ GuardDuty, Config          │    │  Prometheus/Grafana/Loki/Tempo  │
                └────────────────────────────┘    │  Kyverno/OPA policies, RBAC,    │
                                                   │  NetworkPolicies, ExternalSecrets│
                                                   └─────────────────────────────────┘
   On-call: Alertmanager → Slack/PagerDuty.  Runbooks + blameless postmortems.
```

**Tools (everything).** Terraform, AWS (EKS, VPC, RDS, ECR, Route53, ACM, KMS, IAM/IRSA, CloudTrail, GuardDuty, Config), Kubernetes, Helm, **Argo CD** (GitOps), nginx/ALB Ingress, cert-manager, HPA, kube-prometheus-stack + Loki + Tempo + Grafana, OpenTelemetry, External Secrets + Secrets Manager, Trivy/tfsec/Semgrep/gitleaks, cosign, Kyverno/OPA-Gatekeeper, GitHub Actions.

**Step-by-step (build in phases).**
1. **Foundation (IaC):** Terraform for VPC, EKS, RDS, ECR, Route53/ACM, KMS, IAM/OIDC/IRSA; remote state; modules; multi-env.
2. **CI:** GitHub Actions — test, SAST/SCA/IaC/image scans (fail on critical), build + **sign** image, push to ECR, update manifest/values in Git.
3. **CD (GitOps):** **Argo CD** watches the manifests repo and syncs to EKS automatically (declarative, auditable, self-healing deploys).
4. **App on k8s:** web + api + managed RDS; Ingress + TLS; HPA; ConfigMaps; **External Secrets** from Secrets Manager.
5. **Observability:** metrics (Prometheus), logs (Loki), traces (Tempo + OTel), Grafana dashboards (golden signals), Alertmanager → Slack; define **SLOs + error budgets**.
6. **Security:** RBAC, NetworkPolicies (default-deny), Pod Security restricted, **Kyverno** policies (no `:latest`, must be signed, resource limits), CloudTrail/GuardDuty/Config, KMS encryption.
7. **Reliability/ops:** multi-AZ, autoscaling, rolling/canary (Argo Rollouts), backups/DR, runbooks, a simulated incident + postmortem.
8. **Docs:** architecture diagram, decision records (ADRs), runbooks, cost breakdown, "lessons learned."

**Folder / repo structure** (often a few repos; or a monorepo):
```
project5-platform/
├── README.md  (architecture, decisions, runbooks)
├── docs/{architecture.png, adr/, runbooks/, slo.md, postmortem.md}
├── infra/                 # Terraform (modules + environments)
├── apps/{web,api}/        # source + Dockerfiles
├── ci/.github/workflows/  # build/test/scan/sign
├── gitops/                # Argo CD apps + Helm/Kustomize manifests (the deploy source of truth)
│   ├── apps/
│   └── platform/          # ingress, cert-manager, monitoring, kyverno, external-secrets
└── security/              # policies, scan configs, threat-model.md
```

**What you demonstrate.** The full DevOps/Platform skillset end-to-end: cloud architecture, IaC, CI/CD + GitOps, Kubernetes operations, observability, security/DevSecOps, reliability, and documentation. **This single project can carry an interview.**

---

## How to present projects (interview & profile tips)
- **Diagram first** — every README opens with an architecture diagram (use draw.io / Excalidraw / Mermaid).
- **Explain trade-offs** — "I chose ECS over EKS here because… / Loki over ELK because…". Interviewers test *judgment*.
- **Show the pipeline** — link to passing CI runs; screenshot dashboards.
- **Cost-aware** — note monthly cost and how you'd reduce it; always include a **teardown** section.
- **Lessons learned** — what broke and how you fixed it (shows real operational experience).
- Pin Projects 3/4/5 on your GitHub profile.

Next → [12-interview-prep.md](./12-interview-prep.md)
