# Module 14 — Skill Tree, Dependency Map & Job Readiness

> The capstone reference. Use this to see the whole landscape, learn things in the right order, and know exactly what "ready to apply" means for 2026 roles.

---

## 14.1 The Complete DevOps Skill Tree

Organized by the four levels from the [README](./README.md).

```
🟢 BEGINNER (foundations — can navigate, version, and run things)
├── Concepts: What is DevOps · DORA · SDLC · Agile/Scrum · CI/CD concepts · IaC concept · Cloud concept
├── Linux: shell · filesystem · permissions · users/groups · SSH · processes · systemd · bash · logs · packages · monitoring
├── Git: add/commit/branch/merge/rebase · PRs · workflows · GitHub
└── Networking (concept): IP/port/DNS · HTTP · client-server · firewall basics

        ▼ (requires Beginner)

🟡 INTERMEDIATE (can build, containerize, automate, deploy to cloud)
├── Networking (deep): OSI · TCP/IP · DNS · HTTP/S · TLS · LB · proxy · firewalls · subnets/CIDR · NAT
├── Docker: images · containers · volumes · networks · Dockerfile · Compose · debugging
├── CI/CD: pipelines · GitHub Actions · GitLab CI · Jenkins · secrets · deploy strategies
├── AWS core: IAM · EC2 · S3 · RDS · VPC · Route53 · ALB · CloudWatch · Auto Scaling
└── Terraform (core): init/plan/apply · state · variables · basic modules

        ▼ (requires Intermediate)

🔴 ADVANCED (can orchestrate, observe, and secure production)
├── Kubernetes: pods · deployments · services · ingress · config/secrets · statefulsets · helm · RBAC · autoscaling · troubleshooting
├── Terraform (advanced): remote state · modules · multi-env · for_each · CI integration · scanning
├── AWS advanced: EKS · ECS · Lambda · multi-AZ/DR · KMS · CloudTrail/GuardDuty/Config · cost optimization
├── Observability: Prometheus · Grafana · ELK/Loki · tracing/OTel · alerting · SLO/SLI
└── Security/DevSecOps: SAST/DAST/SCA · secrets mgmt · container/k8s/cloud security · vuln scanning

        ▼ (requires Advanced)

🏆 JOB-READY (can design, build, secure, operate a full platform + interview well)
├── GitOps (Argo CD/Flux) · progressive delivery (canary/blue-green) · Helm/Kustomize at scale
├── Platform engineering: golden paths · self-service · internal developer platforms
├── Reliability/SRE: error budgets · incident response · postmortems · DR/chaos · capacity planning
├── End-to-end Project 5 (production platform)
└── Communication: system design · trade-off reasoning · behavioral/STAR stories
```

**Cross-cutting skills (grow at every level):** scripting (Bash → Python), problem-solving/troubleshooting, documentation, cost-awareness, security mindset, collaboration.

---

## 14.2 Dependency Map (learn-before order)

What must be learned before what. Arrows = "is a prerequisite for".

```
                         ┌──────────────────────────────────────────────┐
                         │  DevOps concepts (00) — learn first, lightly  │
                         └───────────────┬──────────────────────────────┘
                                         ▼
        ┌──────────────┐        ┌──────────────┐        ┌───────────────────┐
        │   Linux (01) │        │   Git (03)   │        │ Networking concept │
        └───────┬──────┘        └──────┬───────┘        └─────────┬─────────┘
                │                       │                          │
                ▼                       ▼                          ▼
        ┌────────────────────────────────────────────────────────────────┐
        │  Docker (05)   ◄── needs Linux                                   │
        │  CI/CD (04)    ◄── needs Git + Docker                            │
        │  Networking deep (02) ◄── needs Linux + networking concept       │
        └───────────────┬──────────────────────────┬─────────────────────┘
                        ▼                            ▼
        ┌────────────────────────┐      ┌────────────────────────────────┐
        │  AWS / Cloud (07)       │      │  Terraform (08)                 │
        │  ◄── needs Networking   │◄────▶│  ◄── needs Cloud + Git          │
        └───────────┬────────────┘      └──────────────┬─────────────────┘
                    ▼                                   │
        ┌────────────────────────────┐                 │
        │  Kubernetes (06)            │◄────────────────┘
        │  ◄── needs Docker + Network │
        │      + Cloud (for EKS)      │
        └───────────┬────────────────┘
                    ▼
        ┌────────────────────────────┐   ┌────────────────────────────┐
        │ Observability (09)          │   │ Security/DevSecOps (10)     │
        │ ◄── needs apps running      │   │ ◄── spans ALL above         │
        │     (Docker/K8s/Cloud)      │   │                             │
        └───────────┬────────────────┘   └──────────────┬─────────────┘
                    └───────────────┬───────────────────┘
                                    ▼
                    ┌────────────────────────────────────┐
                    │  Project 5 — Production Platform     │
                    │  (integrates everything = Job-Ready) │
                    └────────────────────────────────────┘
```

**Hard prerequisites (don't skip):**
- **Linux before everything** technical — it's the substrate.
- **Docker before Kubernetes** — k8s orchestrates containers.
- **Networking before Cloud** — VPC/subnets/SG are networking.
- **Cloud (basic) before Terraform** — you must know what you're provisioning.
- **Cloud + Docker before Kubernetes-on-cloud (EKS)**.
- **Apps running before Observability** — you need something to observe.
- **Git + CI/CD before GitOps**.
- **Security is cross-cutting** — layer it onto each topic, not last.

---

## 14.3 Minimum skills for a **Junior DevOps role** in 2026

> You do **not** need to know everything. This is the realistic bar to start applying and pass screens. Depth over breadth on these.

**Must-have (non-negotiable):**
- **Linux:** confident in the shell — files, permissions, SSH, processes, systemd, basic Bash scripting, log reading, package management.
- **Git:** branching, merging, rebasing basics, PR workflow, resolve conflicts.
- **Docker:** build images (multi-stage), run containers, volumes, networks, Compose, debug a failing container.
- **CI/CD:** build a working pipeline in **at least one** tool (GitHub Actions recommended) — build, test, deploy, secrets.
- **One cloud (AWS):** IAM, EC2, S3, VPC basics, RDS, security groups; deploy something real.
- **Networking:** DNS, HTTP/HTTPS status codes, TCP/UDP, ports, load balancer concept, basic troubleshooting (`dig`, `curl`, `ss`).
- **IaC (Terraform) basics:** init/plan/apply, variables, simple modules, state awareness.
- **Scripting:** Bash (and ideally a little Python).
- **A portfolio:** Projects 1–3 from [11-projects.md](./11-projects.md) on GitHub with good READMEs.

**Nice-to-have (sets you apart for junior):**
- Kubernetes fundamentals (even just minikube + Deployments/Services).
- Basic monitoring (Prometheus/Grafana or CloudWatch).
- Awareness of DevSecOps (scanning, secrets management).
- A cloud cert (AWS Cloud Practitioner or Solutions Architect Associate).

**Soft skills:** troubleshooting mindset, communication, willingness to be on-call/learn, basic system-design reasoning.

**The honest summary:** *Linux + Git + Docker + one CI/CD tool + AWS basics + Terraform basics + 3 portfolio projects + good fundamentals communication* = interview-ready for Junior DevOps in 2026.

---

## 14.4 Minimum skills for a **Cloud / Platform Engineer role** in 2026

> A step up — more design ownership, deeper cloud + k8s, platform/self-service thinking. Usually expects 1–3 yrs or a *very* strong portfolio.

**Must-have (everything in Junior, plus):**
- **Deep AWS (or Azure/GCP):** VPC design (multi-AZ, subnets, NAT, endpoints), IAM at depth (roles, OIDC, SCPs), EKS/ECS, RDS HA/DR, KMS, CloudTrail/GuardDuty/Config, cost optimization, Well-Architected.
- **Kubernetes (production-level):** Deployments/Services/Ingress, Helm, RBAC, NetworkPolicies, autoscaling (HPA/Cluster Autoscaler/Karpenter), StatefulSets/storage, troubleshooting, upgrades.
- **Terraform (advanced):** remote state + locking, robust modules, multi-env/multi-account, for_each, CI-driven plan/apply, IaC security scanning.
- **GitOps:** Argo CD or Flux; declarative, pull-based delivery.
- **Observability (full):** Prometheus/Grafana, logs (Loki/ELK), tracing (OTel), SLO/SLI/error budgets, actionable alerting.
- **DevSecOps:** integrated scanning (SAST/SCA/IaC/image), secrets management (Vault/External Secrets), policy-as-code (OPA/Kyverno), supply-chain (signing/SBOM).
- **Reliability/SRE practices:** incident response, postmortems, DR strategy + RTO/RPO, capacity planning.
- **Platform mindset:** building golden paths / self-service tooling for developers; treating internal platform as a product.
- **Strong scripting/automation:** Python + Bash; sometimes Go for tooling.
- **Portfolio:** Projects 4 & 5 (Kubernetes + full production platform) with GitOps, observability, and security.

**Nice-to-have / differentiators:**
- Certs: **CKA** (Kubernetes), **AWS Solutions Architect/DevOps Engineer Pro**, **Terraform Associate**.
- Service mesh (Istio/Linkerd), progressive delivery (Argo Rollouts/Flagger), multi-cloud, FinOps, eBPF/Cilium awareness.
- Contributions to OSS / IaC modules / internal tooling.

**The honest summary:** *Junior skills + deep cloud architecture + production Kubernetes + advanced Terraform + GitOps + full observability + DevSecOps + SRE/reliability + platform thinking + Projects 4–5* = ready for Cloud/Platform Engineer in 2026.

---

## 14.5 Final readiness checklist

**🟢 Beginner — you can:**
- [ ] Explain DevOps, CI/CD, IaC, cloud concepts clearly.
- [ ] Operate a Linux server and write Bash scripts.
- [ ] Use Git/GitHub with a real PR workflow.
- [ ] Containerize and run a multi-service app with Docker Compose.
- [ ] Ship **Project 1**.

**🟡 Intermediate — you can:**
- [ ] Troubleshoot networking end-to-end.
- [ ] Build CI/CD pipelines in GitHub Actions (and read GitLab/Jenkins).
- [ ] Use core AWS services and deploy a real app.
- [ ] Provision infra with Terraform (state, variables, modules).
- [ ] Ship **Projects 2 & 3**.

**🔴 Advanced — you can:**
- [ ] Deploy, scale, secure, and debug workloads on Kubernetes (+ Helm).
- [ ] Build an observability stack and define SLOs/alerts.
- [ ] Integrate security across the SDLC (DevSecOps).
- [ ] Use advanced Terraform + advanced AWS (EKS, DR, cost).
- [ ] Ship **Project 4**.

**🏆 Job-Ready — you can:**
- [ ] Design, build, secure, and operate a full platform with GitOps (**Project 5**).
- [ ] Reason about trade-offs in system-design interviews.
- [ ] Tell strong STAR stories (incident, automation, reliability, conflict).
- [ ] Present a polished GitHub portfolio + resume.
- [ ] Confidently answer the question banks in [12-interview-prep.md](./12-interview-prep.md).

---

## 14.6 Where to go after job-ready (continuous growth)
- **Specialize:** SRE, Platform Engineering, Cloud Security, FinOps, MLOps, Data Platform.
- **Go deeper:** service mesh, eBPF/Cilium, multi-cluster/multi-cloud, advanced k8s operators.
- **Broaden:** a second cloud, programming (Go for platform tooling).
- **Lead:** drive reliability culture, mentor, design org-wide golden paths.
- **Certs to consider:** CKA/CKAD/CKS, AWS DevOps Pro / Solutions Architect Pro, Terraform Associate, HashiCorp Vault.

---

## You've reached the end 🎉
You now have a complete, ordered, practical path from zero to job-ready DevOps. The difference between reading this and getting hired is **building**:
1. Do the hands-on capstones in every module.
2. Ship all 5 projects to GitHub.
3. Drill the interview banks out loud.
4. Apply, iterate on feedback, and keep building.

Back to the [README / roadmap](./README.md).
