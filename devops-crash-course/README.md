# The Complete DevOps Crash Course (Beginner → Job-Ready, 2026 Edition)

> Written from the perspective of a Senior DevOps Engineer / Cloud Architect / Technical Trainer.
> Goal: not just *understand* DevOps, but pass interviews, land a Junior DevOps / Cloud / Platform Engineer role, and build real projects.

This course is **practical first**. Every topic follows the same template:

- **What it is**
- **Why companies use it**
- **Real-world examples**
- **Common interview questions**
- **Hands-on exercises**
- **Beginner mistakes**
- **Industry best practices**

---

## How to use this course

1. Follow the **roadmap order below**. Topics are sequenced so each builds on the previous.
2. Don't just read — **do every hands-on exercise**. DevOps is a doing discipline.
3. After each module, attempt the **interview questions** out loud, as if in a real interview.
4. Build the **5 portfolio projects** ([11-projects.md](./11-projects.md)) and push them to GitHub.
5. Pick a **learning plan** (30/60/90 day) in [13-learning-plans.md](./13-learning-plans.md) and stick to it.

---

## The Roadmap (exact learning order)

| # | Module | File | Level |
|---|--------|------|-------|
| 0 | Foundation: DevOps, SDLC, Agile, CI/CD, IaC, Cloud & Networking concepts | [00-foundation.md](./00-foundation.md) | Beginner |
| 1 | Linux | [01-linux.md](./01-linux.md) | Beginner |
| 2 | Networking | [02-networking.md](./02-networking.md) | Beginner → Intermediate |
| 3 | Git & Version Control | [03-git.md](./03-git.md) | Beginner |
| 4 | CI/CD (Jenkins, GitHub Actions, GitLab CI) | [04-cicd.md](./04-cicd.md) | Intermediate |
| 5 | Containers (Docker) | [05-containers.md](./05-containers.md) | Intermediate |
| 6 | Container Orchestration (Kubernetes, Helm) | [06-kubernetes.md](./06-kubernetes.md) | Intermediate → Advanced |
| 7 | Cloud (AWS) | [07-cloud-aws.md](./07-cloud-aws.md) | Intermediate → Advanced |
| 8 | Infrastructure as Code (Terraform) | [08-terraform.md](./08-terraform.md) | Intermediate → Advanced |
| 9 | Monitoring & Observability | [09-monitoring-observability.md](./09-monitoring-observability.md) | Advanced |
| 10 | Security & DevSecOps | [10-security.md](./10-security.md) | Advanced |
| 11 | 5 Portfolio Projects | [11-projects.md](./11-projects.md) | All |
| 12 | Interview Preparation (500+ questions) | [12-interview-prep.md](./12-interview-prep.md) | All |
| 13 | Learning Plans (30/60/90 day) | [13-learning-plans.md](./13-learning-plans.md) | All |
| 14 | Skill Tree, Dependency Map & Minimum Job Skills | [14-skill-tree-and-job-readiness.md](./14-skill-tree-and-job-readiness.md) | All |

---

## The four levels (final deliverable structure)

### 🟢 Beginner Level
Foundation concepts, Linux, Git, basic networking. You can navigate a server, version code, and explain what DevOps is.
- Modules 0, 1, 3, parts of 2
- Project 1 (Linux + Git + Docker basics)

### 🟡 Intermediate Level
Docker, CI/CD pipelines, AWS core services, basic Terraform. You can containerize an app and automate its build/deploy.
- Modules 2 (full), 4, 5, parts of 7 & 8
- Projects 2 & 3

### 🔴 Advanced Level
Kubernetes, advanced Terraform, monitoring/observability, security. You can run and observe production-grade workloads.
- Modules 6, 8 (full), 9, 10
- Project 4

### 🏆 Job-Ready Level
You can design, build, secure, and operate a full platform end-to-end, and articulate trade-offs in an interview.
- Project 5 (production-grade platform)
- Full interview prep ([12-interview-prep.md](./12-interview-prep.md))

---

## What a DevOps engineer actually does day-to-day

So you know what you're training for:

- **Morning:** Check overnight alerts/dashboards (Grafana, CloudWatch). Triage failed CI pipelines. Check on-call handover.
- **Build/automate:** Write or fix CI/CD pipelines, Terraform modules, Helm charts, Bash/Python scripts.
- **Support developers:** Help debug a failing deploy, grant access (IAM), provision a new environment.
- **Reliability:** Investigate latency/error spikes, tune autoscaling, patch servers, rotate secrets.
- **Cost & security:** Review cloud spend, fix a flagged vulnerability, tighten an over-permissive IAM policy.
- **Incident response:** When something breaks, lead/assist the firefight, then write the postmortem.

> The throughline: **automate everything, make systems observable, and reduce the time between "idea" and "running safely in production."**

---

## Conventions used in this course

- 💡 = key insight / "remember this for interviews"
- ⚠️ = common beginner mistake
- 🛠️ = hands-on exercise
- ✅ = best practice
- 🎯 = interview question

Let's begin → [00-foundation.md](./00-foundation.md)
