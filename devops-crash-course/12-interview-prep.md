# Module 12 — Interview Preparation

> 500+ questions across all domains, with concise answers/hints. Practice **out loud**. For each, be able to give a 30-second answer, then go deeper if asked. Behavioral + system-design rounds are at the end.

Sections: Top 100 DevOps · Linux · Docker · Kubernetes · AWS · Terraform · Git/CI/CD/Networking quick-fire · Behavioral · System design · Tips.

> 💡 Format your spoken answers as: **define → why it matters → example/experience**. Interviewers reward structure.

---

## A. Top 100 DevOps Interview Questions (with concise answers)

**Fundamentals (1–20)**
1. What is DevOps? — Culture+practices uniting dev & ops to deliver faster and more reliably via automation.
2. DevOps vs Agile? — Agile = iterative dev process; DevOps extends it into automated delivery/ops.
3. What are the DORA metrics? — Deployment frequency, lead time, change failure rate, MTTR.
4. CALMS? — Culture, Automation, Lean, Measurement, Sharing.
5. What problem does DevOps solve? — The "wall of confusion": slow, risky, siloed releases.
6. CI vs CD vs CD? — Continuous Integration / Delivery (manual deploy) / Deployment (auto deploy).
7. What is an artifact? — Built, deployable output; build once, promote everywhere.
8. Blue/green vs canary vs rolling? — Two envs+switch / gradual % traffic / incremental instance replacement.
9. What is IaC? — Managing infra via versioned code (e.g., Terraform); reproducible, reviewable.
10. What is config drift? — Real infra diverging from defined state due to manual changes.
11. Declarative vs imperative? — Describe desired state vs describe steps.
12. IaaS vs PaaS vs SaaS? — Infra / platform / finished software, decreasing management.
13. Region vs AZ? — Geographic area vs isolated DC within it (deploy multi-AZ for HA).
14. Shared Responsibility Model? — Provider secures *of* cloud; you secure *in* cloud.
15. Shift left? — Move testing/security earlier in the lifecycle.
16. What is a runbook? — Step-by-step ops guide for a task/incident.
17. Blameless postmortem? — Incident review focused on systems/process, not blame.
18. SLI/SLO/SLA? — Measured indicator / internal target / external contract.
19. Error budget? — Allowed unreliability (1−SLO); spend it on feature velocity.
20. Toil? — Manual, repetitive ops work; DevOps automates it away.

**CI/CD (21–35)**
21. Pipeline stages? — Build, test, quality/scan, package, deploy, smoke.
22. What's a runner/agent? — Machine that executes pipeline jobs.
23. How do you handle secrets in CI/CD? — Native secret stores / vault / OIDC; never in repo or logs.
24. Why OIDC over stored cloud keys? — Short-lived, no long-lived secrets to leak.
25. How do you make a pipeline fast? — Parallelize, cache, fail fast, run e2e selectively.
26. How do you roll back a bad deploy? — Redeploy previous artifact / blue-green switch / `rollout undo`.
27. What is a deployment gate? — Manual/automated approval before promoting (esp. to prod).
28. Jenkins vs GitHub Actions vs GitLab CI? — Self-hosted plugin-based / GitHub-native YAML / all-in-one platform.
29. What is "build once, deploy everywhere"? — One immutable artifact promoted across envs.
30. How do you test infrastructure? — `terraform plan`, `tflint`/tfsec, kitchen/terratest, policy checks.
31. What's a feature flag? — Runtime toggle to decouple deploy from release; enables trunk-based dev.
32. How do you achieve zero-downtime deploys? — Rolling/blue-green + readiness checks + LB.
33. What is GitOps? — Git as the single source of truth; agents (Argo CD/Flux) reconcile cluster to repo.
34. Push vs pull deployment (GitOps)? — CI pushes vs in-cluster agent pulls/reconciles (pull = more secure/auditable).
35. What is a smoke test? — Quick post-deploy check that core functionality works.

**Containers/K8s (36–55)**
36. Container vs VM? — Shares host kernel (namespaces/cgroups) vs full guest OS.
37. Image vs container? — Blueprint vs running instance.
38. Why multi-stage builds? — Smaller, more secure final images.
39. How do you reduce image size? — Slim/distroless base, multi-stage, fewer layers, `.dockerignore`.
40. Docker volumes — why? — Persist data beyond ephemeral container life.
41. How do containers communicate? — User-defined network + DNS by name.
42. Why orchestration / Kubernetes? — Self-healing, scaling, rolling updates, scheduling at scale.
43. What's a Pod? — Smallest deployable unit; 1+ containers sharing net/storage.
44. Deployment vs StatefulSet? — Stateless interchangeable pods vs stable identity + storage.
45. Service types? — ClusterIP, NodePort, LoadBalancer, ExternalName.
46. Service vs Ingress? — L4 stable endpoint vs L7 HTTP routing/TLS via one entrypoint.
47. ConfigMap vs Secret? — Non-sensitive vs sensitive (base64, not encrypted by default).
48. Liveness vs readiness probe? — Restart-if-unhealthy vs gate-traffic-until-ready.
49. Requests vs limits? — Scheduling guarantee vs hard cap (over memory limit → OOMKilled).
50. How do you debug CrashLoopBackOff? — `logs --previous`, `describe` events, check config/probes/command.
51. What is Helm? — K8s package manager (charts, values, releases, rollback).
52. How do you autoscale in k8s? — HPA (pods), Cluster Autoscaler/Karpenter (nodes), VPA.
53. How do you secure k8s? — 4 C's: RBAC, NetworkPolicy, Pod Security, secrets encryption, scanning.
54. What's the difference between Docker Compose and Kubernetes? — Single-host dev vs multi-host prod orchestration.
55. How does a rolling update work? — New RS scales up while old scales down, gated by readiness.

**Cloud/AWS (56–70)**
56. IAM user vs role? — Permanent identity vs assumable temporary creds (prefer roles).
57. How does EC2 access S3 securely? — Instance role, not static keys.
58. Multi-AZ vs read replica (RDS)? — HA/failover vs read scaling.
59. Public vs private subnet? — Route to IGW vs no direct internet.
60. IGW vs NAT GW? — Inbound+outbound internet vs outbound-only for private subnets.
61. SG vs NACL? — Stateful instance-level vs stateless subnet-level.
62. ALB vs NLB? — L7 HTTP routing vs L4 high-performance TCP.
63. ECS vs EKS vs Lambda? — AWS containers / managed k8s / serverless functions.
64. Fargate vs EC2 launch type? — Serverless (no nodes) vs self-managed nodes.
65. S3 storage classes / lifecycle? — Cost/access tiers + auto transition/expire.
66. How do you reduce AWS cost? — Right-size, Spot/Savings Plans, lifecycle, kill idle, watch NAT/egress.
67. Auto Scaling — how/why? — Adjust instance count by demand/health for HA + cost.
68. How do you achieve HA on AWS? — Multi-AZ, ASG, LB, RDS Multi-AZ, S3.
69. Well-Architected pillars? — OpEx, Security, Reliability, Performance, Cost, Sustainability.
70. Alias vs CNAME (Route53)? — Alias works at apex, free, AWS-aware.

**IaC/Terraform (71–80)**
71. What is Terraform / why? — Declarative multi-cloud IaC; reproducible, reviewable.
72. plan vs apply? — Preview vs execute.
73. What is state / remote state? — Map of config↔real resources; share+lock via S3/DynamoDB.
74. Why never commit state? — Contains secrets; causes conflicts.
75. State locking? — Prevents concurrent applies corrupting state.
76. Modules? — Reusable parameterized infra components.
77. count vs for_each? — Index-based vs key-based (for_each avoids churn).
78. How do you manage multiple envs? — Separate state/dirs (or workspaces) + tfvars + modules.
79. How do you import existing infra? — `terraform import` / `import` block.
80. How do you secure/scan IaC? — tfsec/Checkov, remote encrypted state, least-priv, PR review.

**Monitoring/Security/Linux (81–100)**
81. Monitoring vs observability? — Known issues vs ability to ask new questions.
82. Three pillars? — Metrics, logs, traces.
83. RED / USE / golden signals? — Rate/Errors/Duration · Util/Saturation/Errors · Latency/Traffic/Errors/Saturation.
84. How does Prometheus collect metrics? — Pull/scrape `/metrics`.
85. ELK vs Loki? — Full-text index vs label-based (cheaper).
86. What makes a good alert? — Actionable, symptom-based, low-noise, runbook-linked.
87. SAST vs DAST vs SCA? — Static code / running app / dependencies.
88. DevSecOps / shift-left security? — Automated security across the whole SDLC.
89. How do you manage secrets? — Central vault, rotation, runtime fetch, OIDC; scan for leaks.
90. CIA triad? — Confidentiality, Integrity, Availability.
91. How do you secure a container image? — Non-root, minimal base, scan, sign, no secrets/socket.
92. Linux: find what's using a port? — `ss -tulpn` / `lsof -i :PORT`.
93. SIGTERM vs SIGKILL? — Graceful vs forced.
94. How do you make an app a service? — systemd unit + enable.
95. How do you read service logs? — `journalctl -u`.
96. How do you debug a slow server? — `top`/`htop`, `df`, `free`, `iostat`, `ss`, logs.
97. `git reset` vs `revert`? — Rewrite history (local) vs new undo commit (shared-safe).
98. `git merge` vs `rebase`? — Preserve history vs linear; rebase only local.
99. What is a load balancer / health check? — Distribute traffic across healthy backends.
100. What happens when you type a URL? — DNS → TCP → TLS → HTTP → LB → app → response (narrate the layers).

---

## B. Top Linux Interview Questions
1. Explain the Linux filesystem hierarchy (`/etc`, `/var`, `/proc`...).
2. `chmod 755` meaning? rwx numeric values (4/2/1)?
3. setuid/setgid/sticky bit?
4. `su` vs `sudo`? Where are users/passwords stored?
5. Why `usermod -aG` not `-G`?
6. SSH key vs password auth; where do public keys live?
7. Permission denied (publickey) — debug steps?
8. SIGTERM vs SIGKILL vs SIGHUP?
9. Find/kill a process; find what owns a port.
10. systemctl `enable` vs `start`; `restart` vs `reload`.
11. Write a systemd unit for a custom app.
12. `journalctl` usage for a service.
13. What does `set -euo pipefail` do?
14. `[ ]` vs `[[ ]]`; quoting variables — why.
15. How do you debug a Bash script? (`bash -x`)
16. apt vs yum/dnf; `apt remove` vs `purge`.
17. Find files modified in last N days (`find -mtime`).
18. Top 10 IPs in an access log (awk|sort|uniq -c|sort -rn).
19. `tail -f` vs `less`; reading large logs.
20. What is load average? Investigate high load/full disk/OOM.
21. Hard link vs symbolic link.
22. What is a zombie/orphan process?
23. `/proc` filesystem — what is it?
24. Cron syntax; schedule a job.
25. How does `PATH` work; `which` vs `whereis`.

---

## C. Top Docker Interview Questions
1. Container vs VM (namespaces/cgroups)?
2. Image vs container; Docker architecture (daemon, containerd, runc, registry).
3. What is a layer; how does caching work; optimize it.
4. Multi-stage builds — why.
5. CMD vs ENTRYPOINT; COPY vs ADD.
6. Why run as non-root; reduce image size.
7. `.dockerignore` — purpose.
8. Volumes: named vs bind mount; persist a DB.
9. Network drivers: bridge/host/none/overlay; how containers resolve each other by name.
10. EXPOSE vs `-p`.
11. `docker run` vs `start`; `exec` vs `attach`.
12. Restart policies; resource limits (`--memory`, `--cpus`).
13. Container exits immediately — debug.
14. Exit code 137 (OOM/SIGKILL); 126/127.
15. App works locally but not in container — likely causes (bind 0.0.0.0, env, paths).
16. Why avoid `:latest` in prod.
17. How do you scan images for vulnerabilities? (Trivy)
18. Docker Compose — purpose; `depends_on` limitation (not readiness).
19. How do you debug an image whose entrypoint crashes? (override entrypoint)
20. Dangers of mounting the Docker socket.

---

## D. Top Kubernetes Interview Questions
1. K8s architecture (apiserver, etcd, scheduler, controller-manager, kubelet, kube-proxy).
2. What is etcd; how is it backed up.
3. Reconciliation loop / desired state.
4. Pod; multi-container/sidecar; why not bare Pods.
5. Deployment vs ReplicaSet vs Pod.
6. Rolling update + rollback (`rollout undo`); maxSurge/maxUnavailable.
7. Service types; service discovery (cluster DNS).
8. Service vs Ingress; Ingress Controller; Gateway API.
9. ConfigMap vs Secret; are Secrets encrypted? (no — base64; enable at-rest).
10. Liveness/readiness/startup probes.
11. Requests vs limits; QoS classes; OOMKilled.
12. StatefulSet vs Deployment; PV/PVC/StorageClass.
13. HPA vs VPA vs Cluster Autoscaler/Karpenter.
14. Namespaces, ResourceQuotas, LimitRanges.
15. RBAC; ServiceAccounts; IRSA.
16. NetworkPolicy (default-deny).
17. Pod Security Admission / Standards.
18. Helm: chart/release/values; vs Kustomize.
19. Taints/tolerations; node/pod affinity; nodeSelector.
20. DaemonSet / Job / CronJob — use cases.
21. Debug: CrashLoopBackOff, ImagePullBackOff, Pending, Service no-endpoints.
22. What replaced Docker as runtime (containerd/CRI).
23. How do you do TLS in k8s (cert-manager + Ingress).
24. GitOps with Argo CD/Flux.
25. How do you upgrade a cluster safely (drain/cordon, surge).

---

## E. Top AWS Interview Questions
1. IAM user vs role vs group vs policy; policy evaluation (explicit deny wins).
2. Secure the root account; least privilege; SCPs; permission boundaries.
3. How does EC2 access S3 (instance role).
4. EC2 pricing models (on-demand/reserved/spot/savings plans).
5. EBS vs instance store vs EFS; S3 vs EBS vs EFS.
6. S3 storage classes, lifecycle, versioning; secure a bucket.
7. RDS Multi-AZ vs read replica; Aurora.
8. VPC design (subnets, IGW, NAT, route tables, SG/NACL) for 3-tier app.
9. VPC endpoints; why; how to reach S3 privately.
10. Route53 alias vs CNAME; routing policies; DNS failover.
11. ALB vs NLB; target groups; path-based routing; ACM.
12. Auto Scaling policies; HA + cost.
13. CloudWatch metrics/logs/alarms; why no memory by default (agent).
14. ECS vs EKS vs Lambda vs EC2; Fargate vs EC2.
15. Lambda cold starts; how to reduce.
16. How do you reduce AWS costs (tagging, right-size, Spot, lifecycle, NAT/egress).
17. Well-Architected pillars; design for HA/DR.
18. CloudTrail vs GuardDuty vs Config vs Security Hub.
19. KMS / encryption at rest & in transit.
20. Multi-account strategy (Organizations).
21. How do you provision AWS as code (Terraform/CloudFormation).
22. Disaster recovery strategies (backup-restore, pilot light, warm standby, multi-site) + RTO/RPO.

---

## F. Top Terraform Interview Questions
1. What/why Terraform; declarative; providers.
2. Core workflow: init/plan/apply/destroy.
3. State file: what it is, secrets, remote state, locking, drift.
4. Why never commit state; `state mv`/`rm`/import.
5. `terraform import` existing resources.
6. Variables/locals/outputs; sensitive; var precedence; tfvars per env.
7. Modules: root vs child; sources; reuse across envs.
8. Workspaces vs separate state dirs (and which for prod).
9. count vs for_each; dynamic blocks.
10. provisioners — why avoid; `depends_on`; lifecycle (`prevent_destroy`, `create_before_destroy`, `ignore_changes`).
11. `terraform fmt/validate`; tflint/tfsec/Checkov.
12. How do you run TF in CI/CD safely (plan on PR, apply on merge + approval).
13. Data sources vs resources.
14. How do you handle secrets (Secrets Manager/Vault, not tfvars).
15. Terraform vs CloudFormation vs Pulumi vs Ansible.
16. How do you refactor without destroying (`moved` block / `state mv`).
17. What is the dependency graph; implicit vs explicit dependencies.
18. How do you target a single resource (`-target`, and why sparingly).
19. OpenTofu vs Terraform (license/fork).
20. How do you test modules (terratest, examples, plan in CI).

---

## G. Git / Networking / CI quick-fire
**Git:** fetch vs pull · merge vs rebase · reset vs revert · undo last commit (3 ways) · resolve conflict · golden rule of rebasing · HEAD/detached HEAD · squash commits · stash · cherry-pick · reflog recovery · GitHub vs Git Flow vs trunk-based · branch protection.
**Networking:** OSI layers · TCP vs UDP · 3-way handshake · DNS resolution + record types · 502/503/504 · TLS handshake + chain of trust · L4 vs L7 LB · reverse vs forward proxy · SG vs NACL · CIDR math · public/private subnet · NAT · connection refused vs timeout · troubleshoot unreachable app.

---

## H. Behavioral Questions (use STAR: Situation, Task, Action, Result)
1. Tell me about a production incident you handled. (impact → diagnosis → fix → prevention)
2. A deploy broke prod — what did you do?
3. Describe a time you automated a manual process. (toil → solution → time saved)
4. How do you handle disagreement with a developer about a release?
5. Tell me about a time you improved reliability/performance/cost.
6. How do you prioritize when everything is "urgent"?
7. A teammate caused an outage — how do you respond? (blameless, fix process)
8. Describe learning a new tool quickly under pressure.
9. How do you stay current in DevOps?
10. Why DevOps / why this company?

> 💡 Prepare **3–5 real stories** (an incident, an automation win, a reliability/cost improvement, a conflict, a failure you learned from) and map them to many questions.

---

## I. System Design / Scenario Questions
1. **Design a CI/CD pipeline** for a microservices app (stages, gates, secrets, rollback).
2. **Design highly available infra on AWS** for a web app (multi-AZ, LB, ASG, RDS, caching, CDN).
3. **Design a Kubernetes deployment** for a scalable web app (ingress, HPA, observability, secrets).
4. **Design a monitoring/observability stack** (metrics/logs/traces, alerting, SLOs).
5. **Design a disaster recovery strategy** (RTO/RPO, backups, multi-region) for a critical DB.
6. **How would you migrate** a monolith on-prem to the cloud? (assess → containerize → IaC → CI/CD → cut over).
7. **Secure a cloud environment** end-to-end (IAM, network, secrets, scanning, detection).
8. **Reduce a $X cloud bill by 30%** — your plan.
9. **Achieve zero-downtime deployments** — approaches and trade-offs.
10. **Handle a sudden 10x traffic spike** — autoscaling, caching, CDN, queueing, load shedding.

**Approach for design questions:** clarify requirements (scale, SLOs, budget) → high-level architecture → drill into components → discuss trade-offs → cover reliability, security, cost, observability → mention failure modes. Think out loud.

---

## J. Interview tips
- **Structure answers:** define → why → example. Keep the first answer ~30s; expand if prompted.
- **Say "it depends" then give the deciding factors** — shows judgment over memorization.
- **Admit unknowns gracefully:** "I haven't used X, but it's similar to Y, and I'd approach it by…".
- **Tie answers to your projects** ([11-projects.md](./11-projects.md)) — concrete > theoretical.
- **For tools, know the *why*,** not just commands — tools change, reasoning lasts.
- **Whiteboard/diagram** during design questions.
- **Ask clarifying questions** — real engineers do.
- **Prepare questions for them:** on-call setup, deploy frequency, tech stack, biggest reliability challenge.

Next → [13-learning-plans.md](./13-learning-plans.md)
