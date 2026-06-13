# Module 13 — Learning Plans (30 / 60 / 90 Day)

> Pick the plan that fits your time. Each has a **daily schedule**, **weekly milestones**, **hands-on labs**, and **expected outcomes**. Consistency beats intensity — but these are designed to be intense and practical.

**Ground rules for all plans:**
- **70% hands-on, 30% reading.** Don't watch/read passively — build.
- Keep a **learning journal** (a Git repo) and commit every day (proves consistency + builds a green GitHub).
- End each week by **explaining** what you learned out loud (rubber-duck / blog / notes).
- Build the [11-projects.md](./11-projects.md) projects as you go — they ARE the curriculum's output.

---

## 🔥 30-Day Intensive Roadmap (~4–6 hrs/day — for full-time learners / career switchers)

**Daily structure (template):**
- Hour 1: Read the day's module section + take notes.
- Hours 2–4: Hands-on labs / build.
- Hour 5: Interview questions out loud + journal commit.
- (Optional) Hour 6: review/extend.

### Week 1 — Foundations + Linux + Git
| Day | Focus | Lab |
|-----|-------|-----|
| 1 | DevOps, SDLC, Agile, CI/CD concepts ([00](./00-foundation.md)) | Write the "request lifecycle" doc |
| 2 | IaC, Cloud, Networking concepts ([00](./00-foundation.md)) | IaaS/PaaS/SaaS + VPC sketch |
| 3 | Linux basics, filesystem, commands ([01](./01-linux.md)) | 30-command drills, find/grep/awk |
| 4 | Permissions, users, SSH ([01](./01-linux.md)) | Harden a VM, key-based SSH |
| 5 | Processes, systemd, package mgmt ([01](./01-linux.md)) | Write a systemd service |
| 6 | Bash scripting, logs, monitoring ([01](./01-linux.md)) | Backup + health-check scripts |
| 7 | Git fundamentals → workflows ([03](./03-git.md)) | Branch/merge/rebase/PR drills |

**Milestone:** Linux capstone done; comfortable in the shell + Git.

### Week 2 — Docker + CI/CD + Networking
| Day | Focus | Lab |
|-----|-------|-----|
| 8 | Containers concepts, Docker arch, images ([05](./05-containers.md)) | Build/run/push an image |
| 9 | Containers, volumes, networks ([05](./05-containers.md)) | Persist a DB, container DNS |
| 10 | Dockerfile best practices, Compose ([05](./05-containers.md)) | Multi-stage image + compose stack |
| 11 | Networking deep dive ([02](./02-networking.md)) | dig/curl/ss/traceroute drills |
| 12 | CI/CD concepts + GitHub Actions ([04](./04-cicd.md)) | Build/test/push pipeline |
| 13 | GitLab CI + Jenkins basics ([04](./04-cicd.md)) | Replicate pipeline; Jenkinsfile |
| 14 | **Project 1** (Linux+Git+Docker) | Ship it to GitHub |

**Milestone:** Project 1 live; first CI/CD pipeline green.

### Week 3 — AWS + Terraform
| Day | Focus | Lab |
|-----|-------|-----|
| 15 | AWS account setup, IAM, EC2 ([07](./07-cloud-aws.md)) | Secure account, launch EC2 |
| 16 | S3, RDS ([07](./07-cloud-aws.md)) | Static site on S3; RDS instance |
| 17 | VPC, Route53, ALB ([07](./07-cloud-aws.md)) | Build a VPC by hand |
| 18 | Auto Scaling, CloudWatch ([07](./07-cloud-aws.md)) | ASG + alarms |
| 19 | ECS/EKS/Lambda overview ([07](./07-cloud-aws.md)) | Deploy a container to ECS Fargate |
| 20 | Terraform fundamentals + state ([08](./08-terraform.md)) | First TF: VPC + EC2 |
| 21 | TF variables, modules, **Project 3 start** ([08](./08-terraform.md)) | Write a VPC module |

**Milestone:** Comfortable provisioning AWS by hand and with Terraform.

### Week 4 — Kubernetes + Observability + Security + Interview
| Day | Focus | Lab |
|-----|-------|-----|
| 22 | K8s fundamentals, Pods, Deployments ([06](./06-kubernetes.md)) | minikube; deploy app |
| 23 | Services, Ingress, Config/Secrets ([06](./06-kubernetes.md)) | Ingress + TLS routing |
| 24 | StatefulSets, Helm, troubleshooting ([06](./06-kubernetes.md)) | Helm chart + debug pods |
| 25 | Monitoring & observability ([09](./09-monitoring-observability.md)) | Prometheus+Grafana+Loki stack |
| 26 | Security / DevSecOps ([10](./10-security.md)) | Add scans to a pipeline |
| 27 | **Project 2** (Docker+Jenkins+AWS) | Ship it |
| 28 | **Project 4** (K8s) start | Deploy microservices |
| 29 | Interview prep blitz ([12](./12-interview-prep.md)) | Mock interview out loud |
| 30 | Polish GitHub + resume; review skill tree ([14](./14-skill-tree-and-job-readiness.md)) | Pin projects, write READMEs |

**30-day expected outcomes:** Junior-DevOps-interview-ready on fundamentals; Projects 1–2 shipped, 3–4 in progress; can discuss every core tool; daily-committed GitHub.

---

## 🟡 60-Day Roadmap (~2–3 hrs/day — for working professionals)

Same content as the 30-day, **at half pace with more depth and more labs**. Two weeks per phase.

- **Weeks 1–2 — Foundations + Linux + Git.** Milestone: Linux capstone + Git fluency. Outcome: confident on servers + version control.
- **Weeks 3–4 — Networking + Docker.** Milestone: **Project 1 shipped**; multi-stage images + Compose. Outcome: can containerize and network apps; troubleshoot connectivity.
- **Weeks 5–6 — CI/CD (all 3 tools) + AWS core (IAM/EC2/S3/RDS/VPC).** Milestone: full GitHub Actions + GitLab + Jenkins pipelines; AWS by hand. Outcome: can automate build→deploy and use core AWS.
- **Weeks 7–8 — AWS advanced (Route53/ALB/ASG/CloudWatch/ECS/EKS/Lambda) + Terraform.** Milestone: **Project 3 (Terraform+AWS) shipped**. Outcome: provision HA infra as code.
- **Weeks 9–10 — Kubernetes + Helm + observability.** Milestone: **Project 4 (K8s) shipped**; Prometheus/Grafana/Loki running. Outcome: deploy + observe workloads on k8s.
- **Weeks 11–12 — Security/DevSecOps + Project 5 + interview prep.** Milestone: **Project 5 started**, security baked into pipelines, mock interviews. Outcome: job-applications-ready.

**60-day expected outcomes:** Projects 1–4 shipped, Project 5 underway; solid on all domains with more hands-on depth; actively interviewing for Junior DevOps roles.

---

## 🟢 90-Day Roadmap (~1.5–2 hrs/day — sustainable, deepest mastery)

Three months; same arc with the most repetition, deeper labs, and full completion of all 5 projects + certification prep.

### Month 1 — Beginner Level (Foundations → Docker)
- **Weeks 1–2:** Foundations + Linux (do every exercise twice; learn `vim`).
- **Week 3:** Networking deep dive + Git + GitHub.
- **Week 4:** Docker + Compose → **Project 1**.
- *Milestones:* Linux/Git/Docker fluency; Project 1 shipped. *Outcome:* solid Beginner Level.

### Month 2 — Intermediate Level (CI/CD → AWS → Terraform)
- **Week 5:** CI/CD (GitHub Actions deep) → **Project 2** start.
- **Week 6:** Jenkins + GitLab CI → **Project 2** shipped.
- **Week 7:** AWS core + advanced services (hands-on each).
- **Week 8:** Terraform (state, modules, multi-env) → **Project 3**.
- *Milestones:* Projects 2 & 3 shipped; **consider AWS Cloud Practitioner / Solutions Architect Associate** prep. *Outcome:* solid Intermediate Level.

### Month 3 — Advanced + Job-Ready (K8s → Observability → Security → Capstone)
- **Week 9:** Kubernetes fundamentals + Helm → **Project 4** start.
- **Week 10:** K8s advanced (StatefulSets, autoscaling, GitOps) → **Project 4** shipped.
- **Week 11:** Observability + Security/DevSecOps (integrate into projects).
- **Week 12:** **Project 5 (production platform)** + interview prep + portfolio/resume polish.
- *Milestones:* All 5 projects shipped; **consider CKA / Terraform Associate** prep; mock interviews. *Outcome:* **Job-Ready Level** — applying confidently to Junior DevOps / Cloud Engineer roles.

**90-day expected outcomes:** Full 5-project portfolio; deep, repeated hands-on across every domain; certification-ready (CCP/SAA, Terraform Associate, optionally CKA); strong interview performance; a green, story-telling GitHub profile.

---

## Weekly milestone checklist (any plan)
Each week, you should be able to check:
- [ ] Completed the module's hands-on capstone.
- [ ] Committed to GitHub every day.
- [ ] Answered that module's interview questions out loud.
- [ ] Wrote a short summary of what you learned.
- [ ] Advanced (or shipped) a portfolio project.

## Study tips
- **Spaced repetition** for interview Q&A (Anki works well).
- **Break things on purpose** and fix them — that's where real learning + interview stories come from.
- **Don't tutorial-hop** — finish a project before chasing the next shiny tool.
- **Teach it** — write a blog/LinkedIn post per module; recruiters notice.
- **Free credits:** AWS free tier, GitHub Student/Actions minutes, local k8s (kind/minikube) to avoid cloud cost.
- **Always tear down** cloud resources after labs (billing alarms on!).
- **Certifications help screening, projects win interviews** — prioritize building.

Next → [14-skill-tree-and-job-readiness.md](./14-skill-tree-and-job-readiness.md)
