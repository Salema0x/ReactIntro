# Module 7 — Cloud (AWS)

> AWS is the market leader and the most-requested cloud in DevOps job postings. Learn AWS deeply; the concepts transfer to Azure/GCP. For each service: what it does, real-world use cases, architecture, and cost considerations.

Services: IAM · EC2 · S3 · RDS · VPC · Route 53 · ALB · Auto Scaling · CloudWatch · EKS · ECS · Lambda.

> 🛠️ **Setup:** create a **free-tier** AWS account, install the **AWS CLI** (`aws configure`), and **immediately**: enable MFA on root, create an admin IAM user (stop using root), set a billing alarm. Then practice everything below — most fits in free tier if you stop resources.

---

## 7.1 IAM (Identity and Access Management)

**What it does.** Controls **who** (identity) can do **what** (actions) on **which** resources. The foundation of AWS security. Global service, free.

**Core concepts:**
- **Users** — individual identities (humans). Avoid using the **root** account for daily work.
- **Groups** — collections of users (attach policies to groups, not users).
- **Roles** — assumable identities with temporary credentials, for **services** (EC2, Lambda) and cross-account/federated access. *Prefer roles over long-lived keys.*
- **Policies** — JSON documents defining permissions (Allow/Deny on Actions/Resources/Conditions).

**Policy example (least privilege):**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:PutObject"],
    "Resource": "arn:aws:s3:::my-bucket/*"
  }]
}
```
**Evaluation logic:** default **deny**; an explicit **Allow** grants; an explicit **Deny** always wins. Effective permissions = intersection of identity policies, resource policies, permission boundaries, SCPs.

**Real-world use cases.** Give an EC2 instance an **instance role** to read S3 (no keys on disk). Let CI assume a deploy role via **OIDC**. Separate dev/prod with **AWS Organizations** + **SCPs**.

**Cost.** Free.

**🎯 Interview questions.** "IAM user vs role?" (permanent identity vs assumable temp creds) · "How does an EC2 instance access S3 securely?" (instance role, not keys) · "Explain least privilege." · "Policy evaluation: what wins, allow or deny?" (explicit deny) · "What's an SCP?" (org-wide guardrail) · "How do you secure the root account?" (MFA, lock it away, don't use it).

**⚠️ Beginner mistakes.** Using root for everything; hardcoding access keys in code/AMIs; `"Action":"*","Resource":"*"` (god-mode); no MFA.

---

## 7.2 EC2 (Elastic Compute Cloud)

**What it does.** Resizable virtual servers (instances) in the cloud. IaaS compute.

**Key concepts:**
- **AMI** — image template (OS + preinstalled software) to launch from.
- **Instance types** — families for workloads: `t` (burstable/general, cheap), `m` (general), `c` (compute), `r` (memory), `g`/`p` (GPU). Size suffix: `.micro`→`.xlarge`...
- **EBS** — network-attached persistent block storage (volumes); **instance store** = ephemeral local disk.
- **Security Groups** — instance-level stateful firewall ([02-networking.md](./02-networking.md#29-firewalls)).
- **Key pairs** — SSH access.
- **User data** — bootstrap script run at first boot (install/configure software).
- **Elastic IP** — static public IP.

**Pricing models (interview gold):**
- **On-Demand** — pay per second, no commitment (flexible, most expensive).
- **Reserved / Savings Plans** — 1–3 yr commitment, up to ~72% off (steady workloads).
- **Spot** — spare capacity up to ~90% off, but can be reclaimed with 2-min notice (fault-tolerant/batch).
- **Dedicated Hosts** — physical isolation (licensing/compliance).

**Real-world use cases.** Web/app servers, k8s nodes, CI runners, legacy lift-and-shift, batch (Spot), bastion hosts.

**Cost considerations.** Right-size (don't over-provision); use Spot for stateless/batch; Savings Plans for baseline; **stop** instances you're not using; watch EBS + data-transfer-out costs; delete unattached EBS/EIPs.

**🎯 Interview questions.** "On-demand vs reserved vs spot — when each?" · "EBS vs instance store?" (persistent vs ephemeral) · "What's user data?" · "How do you patch/configure many EC2s?" (golden AMI, SSM, config mgmt) · "How do you make EC2 highly available?" (ASG across multiple AZs behind an LB).

---

## 7.3 S3 (Simple Storage Service)

**What it does.** Virtually unlimited **object storage** (not a filesystem) — store files ("objects") in **buckets**, accessed via API/HTTP. 11 nines (99.999999999%) durability.

**Key concepts:**
- **Buckets** (globally unique names) → **objects** (key + data + metadata).
- **Storage classes** (cost vs access): Standard, Standard-IA (infrequent), One Zone-IA, **Intelligent-Tiering** (auto), Glacier Instant/Flexible/Deep Archive (archival, cheapest).
- **Versioning** (keep object history), **Lifecycle policies** (auto-transition/expire), **Encryption** (SSE-S3/SSE-KMS, on by default now), **Replication** (CRR/SRR).
- **Static website hosting**, **presigned URLs** (temp access), **bucket policies / Block Public Access**.

**Real-world use cases.** Static website/asset hosting (+ CloudFront CDN), backups, data lake, logs, build artifacts, Terraform state (+ DynamoDB lock), ML datasets.

**Cost considerations.** Pay for storage + requests + **data transfer out** (egress is the sneaky cost). Use lifecycle rules to move cold data to Glacier; pick the right storage class; use CloudFront to cut egress.

**🎯 Interview questions.** "S3 vs EBS vs EFS?" (object vs block vs file storage) · "How do you secure an S3 bucket?" (Block Public Access, bucket policy, encryption, least privilege; never public unless static site) · "What are storage classes / lifecycle policies?" · "How do you give temporary file access?" (presigned URL) · "How do you host a static site on AWS?" (S3 + CloudFront + Route 53).

**⚠️ Beginner mistakes.** Accidentally public buckets (major breach source); not enabling versioning for important data; ignoring egress costs.

---

## 7.4 RDS (Relational Database Service)

**What it does.** Managed relational databases (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, **Aurora**). AWS handles patching, backups, replication, failover — you focus on data.

**Key concepts:**
- **Multi-AZ** — synchronous standby in another AZ for **automatic failover** (HA, *not* for read scaling).
- **Read replicas** — asynchronous copies for **read scaling** (and cross-region DR).
- **Automated backups + snapshots**, **point-in-time recovery**.
- **Aurora** — AWS's cloud-native MySQL/Postgres-compatible engine (faster, auto-scaling storage, Serverless v2).
- Place RDS in **private subnets**; access via SG from app tier.

**Real-world use cases.** App databases without DBA overhead, HA production DBs (Multi-AZ), read-heavy apps (replicas).

**Cost considerations.** Instance size + storage + IOPS + backups + Multi-AZ (~2x). Reserved instances for steady DBs; Aurora Serverless v2 for variable load; right-size; stop dev DBs.

**🎯 Interview questions.** "Multi-AZ vs read replica?" (HA/failover vs read scaling — classic) · "RDS vs self-managed DB on EC2?" (managed ops vs control) · "How do you scale reads? writes?" (replicas; vertical/sharding/Aurora) · "Where should an RDS live?" (private subnet) · "What's Aurora?".

---

## 7.5 VPC (Virtual Private Cloud)

**What it does.** Your isolated private network in AWS. You control subnets, routing, gateways, and firewalls. (Deep networking concepts in [02-networking.md](./02-networking.md#211-subnets-cidr-nat-cloud-networking-core).)

**Components:**
- **VPC** — a CIDR block (e.g. `10.0.0.0/16`).
- **Subnets** — public (route to IGW) / private (no direct internet), spread across **AZs**.
- **Internet Gateway (IGW)** — internet access for public subnets.
- **NAT Gateway** — outbound internet for private subnets (no inbound).
- **Route tables** — direct traffic between subnets/gateways.
- **Security Groups** (stateful, instance) & **NACLs** (stateless, subnet).
- **VPC Peering / Transit Gateway** — connect VPCs.
- **VPC Endpoints** — private access to AWS services (e.g., S3) without internet.

**Reference architecture (3-tier web app):**
```
Internet → IGW → [Public subnets: ALB, NAT GW]  (AZ-a, AZ-b)
                       │
                 [Private app subnets: EC2/ECS/EKS]  (AZ-a, AZ-b)
                       │
                 [Private data subnets: RDS Multi-AZ] (AZ-a, AZ-b)
   Private subnets reach internet for updates via NAT GW (outbound only)
```

**Cost.** VPC/subnets/IGW free. **NAT Gateway costs** (hourly + per-GB) — a common surprise; use VPC endpoints or a NAT instance to cut cost in dev.

**🎯 Interview questions.** "Design a VPC for a 3-tier app." · "Public vs private subnet?" · "IGW vs NAT GW?" · "SG vs NACL?" · "How do private instances get updates?" (NAT GW) · "How to access S3 privately from a private subnet?" (VPC Gateway Endpoint) · "Why multiple AZs?".

---

## 7.6 Route 53

**What it does.** Scalable **DNS** + domain registration + health checks. (DNS fundamentals in [02-networking.md](./02-networking.md#23-dns).)

**Key concepts:**
- **Hosted zones** (public/private), record sets.
- **Alias records** — AWS-specific, point a root/apex domain at AWS resources (ALB, CloudFront, S3) for free, where a CNAME can't be used at apex.
- **Routing policies:** Simple, **Weighted** (A/B, canary), **Latency-based**, **Failover** (active/passive DR), **Geolocation**, **Multivalue**.
- **Health checks** drive failover.

**Real-world use cases.** Domain → ALB/CloudFront; blue/green or canary via weighted routing; multi-region failover/DR; latency routing for global apps.

**Cost.** ~$0.50/hosted zone/month + per-query; health checks small. Cheap.

**🎯 Interview questions.** "Alias vs CNAME record?" (alias works at apex, free, AWS-aware) · "How do you do DNS failover/DR?" (failover routing + health checks) · "How would you do canary at the DNS level?" (weighted routing) · "Latency-based routing use case?".

---

## 7.7 ALB (Application Load Balancer) & ELB family

**What it does.** Distributes traffic across targets for HA/scaling. The **ELB** family:
- **ALB** — L7 (HTTP/HTTPS): host/path routing, TLS termination, WebSockets, target groups, integrates with WAF/Cognito. Most common for web apps.
- **NLB** — L4 (TCP/UDP): ultra-high performance, static IPs, low latency.
- **GWLB** — for inserting network appliances (firewalls).
(CLB = legacy, avoid.)

**Key concepts:** **target groups** (EC2/IP/Lambda/containers), **health checks**, **listeners + rules**, cross-zone load balancing, sticky sessions, TLS via ACM certs.

**Real-world use cases.** Front web/app tiers; path-based microservice routing (`/api`→service A, `/`→service B); blue/green via target groups; TLS offload; ingress for EKS (ALB Controller).

**Cost.** Hourly + **LCU** (capacity units). Generally cheaper than per-app instances; one ALB can serve many services via rules.

**🎯 Interview questions.** "ALB vs NLB?" (L7 vs L4) · "What's a target group?" · "How does ALB do path-based routing?" · "How does the LB enable zero-downtime deploys + HA?" · "Where do TLS certs come from?" (ACM).

---

## 7.8 Auto Scaling (ASG)

**What it does.** Automatically adjusts the number of EC2 instances based on demand/health. Maintains availability and optimizes cost.

**Key concepts:**
- **Launch template** — instance blueprint (AMI, type, user data, SG).
- **ASG** — min / desired / max capacity across multiple AZs; replaces unhealthy instances.
- **Scaling policies:** **target tracking** (e.g., keep avg CPU at 50% — easiest), step scaling, scheduled scaling, predictive scaling.
- Integrates with ALB target groups + health checks.

**Real-world use cases.** Handle traffic spikes (Black Friday), self-heal failed instances, scale to zero overnight in dev, cost optimization.

**Cost.** ASG itself free; you pay for instances running. The *point* is cost efficiency — scale down when idle. Combine with Spot for cheap scale-out.

**🎯 Interview questions.** "How does auto scaling work?" · "Target tracking vs step scaling?" · "How does ASG improve availability *and* cost?" · "Vertical vs horizontal scaling?" (bigger instance vs more instances — ASG = horizontal) · "Difference between scalability and elasticity?".

---

## 7.9 CloudWatch

**What it does.** AWS-native **monitoring & observability**: metrics, logs, alarms, dashboards, events. (Broader observability in [09-monitoring-observability.md](./09-monitoring-observability.md).)

**Components:**
- **Metrics** — CPU, network, custom app metrics; namespaces/dimensions.
- **Logs** — **CloudWatch Logs** (log groups/streams); ship from EC2/Lambda/ECS via agent.
- **Alarms** — threshold/anomaly → SNS notification / Auto Scaling action.
- **Dashboards** — visualize metrics.
- **Events / EventBridge** — react to events (cron, state changes) → trigger Lambda/etc.
- **CloudWatch Agent** — collect OS-level metrics (memory, disk — not provided by default!).

**Real-world use cases.** Billing alarms, CPU/latency alarms → autoscale or page on-call, centralized logs, Lambda monitoring, scheduled jobs via EventBridge.

**Cost.** Metrics/alarms/logs ingest+storage billed; custom metrics + high-resolution + log volume add up. Set log retention (default = forever = $$$).

**🎯 Interview questions.** "How do you monitor EC2/an app on AWS?" · "Why doesn't CloudWatch show memory by default?" (need the agent — guest-OS metrics) · "How do you alert on high CPU?" (alarm → SNS / scaling) · "Metrics vs logs vs alarms?" · "What's EventBridge?".

---

## 7.10 Container & serverless compute: ECS, EKS, Lambda

### ECS (Elastic Container Service)
AWS's **own** container orchestrator. Simpler than k8s, deep AWS integration.
- **Launch types:** **Fargate** (serverless — no servers to manage, pay per task) vs **EC2** (you manage the cluster nodes, cheaper at scale).
- Concepts: **task definition** (container spec), **task**, **service** (keeps N tasks running behind an ALB), cluster.
- **Use when:** you want containers on AWS without k8s complexity.

### EKS (Elastic Kubernetes Service)
Managed **Kubernetes** control plane on AWS. You run standard k8s ([06-kubernetes.md](./06-kubernetes.md)).
- Worker nodes: managed node groups, self-managed, or **Fargate**.
- Integrates with IAM (IRSA — IAM Roles for Service Accounts), ALB Ingress Controller, EBS/EFS CSI.
- **Use when:** you need portability/k8s ecosystem/multi-cloud or already run k8s.

### Lambda (serverless functions)
Run code **without managing servers**; pay per invocation + duration. Event-driven (API Gateway, S3 events, EventBridge, SQS).
- Concepts: handler, triggers, **cold starts**, timeout (15 min max), memory→CPU, layers, concurrency limits.
- **Use when:** event-driven/glue tasks, APIs (with API Gateway), automation, infrequent/spiky workloads.

**ECS vs EKS vs Lambda vs EC2 (the decision question):**
| | Control | Ops burden | Best for |
|---|---------|-----------|----------|
| Lambda | Low | Lowest | Event-driven, spiky, short tasks |
| Fargate (ECS/EKS) | Medium | Low | Containers, no node mgmt |
| ECS on EC2 | Medium-High | Medium | AWS-centric containers at scale |
| EKS | High | High | k8s ecosystem, portability |
| EC2 | Highest | Highest | Full control, legacy, custom |

**Cost considerations.** Lambda: cheap for low/spiky volume, expensive at constant high throughput. Fargate: convenient, pricier per-compute than EC2. EKS: ~$0.10/hr control plane + nodes. Pick managed unless scale/cost justifies self-management.

**🎯 Interview questions.** "ECS vs EKS — when each?" · "Fargate vs EC2 launch type?" (serverless vs self-managed nodes) · "When Lambda vs containers?" · "What's a Lambda cold start and how to reduce it?" (provisioned concurrency, smaller package, keep-warm) · "How does a Pod/task get AWS permissions?" (IRSA / task role).

---

## 7.11 AWS well-architected & cost (cross-cutting)

**Well-Architected Framework — 6 pillars** (interviewers love this): Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability.

**Cost optimization toolkit:** tagging strategy, Cost Explorer + Budgets/billing alarms, right-sizing, Savings Plans/Reserved, Spot, S3 lifecycle, delete idle resources (EIPs, EBS, old snapshots), watch NAT GW + egress, use VPC endpoints.

**🎯 Interview questions.** "Name the Well-Architected pillars." · "How do you reduce AWS costs?" · "How do you track which team spends what?" (tagging + Cost Explorer) · "How do you design for high availability on AWS?" (multi-AZ, ASG, LB, RDS Multi-AZ, S3) · "Region vs AZ?".

---

## Module 7 capstone
Build a **highly available 3-tier web app on AWS** (manually first, then with Terraform in [08-terraform.md](./08-terraform.md)):
1. VPC with public + private subnets across 2 AZs, IGW, NAT GW, route tables.
2. ALB in public subnets → EC2 (in an ASG) or ECS Fargate in private subnets.
3. RDS Multi-AZ Postgres in private data subnets; SG locked to the app tier.
4. S3 bucket (private) for assets/artifacts; CloudFront optional.
5. Route 53 domain → ALB (alias record), ACM TLS cert.
6. CloudWatch alarms (CPU, 5xx) + billing alarm; logs centralized.
7. IAM: instance/task role for S3 access (no static keys), admin user with MFA.
Tear it all down afterward to avoid charges.

## Module 7 checklist
- [ ] Secure IAM (roles vs users, least privilege, root hygiene).
- [ ] Launch/right-size EC2; explain pricing models & EBS.
- [ ] Use S3 securely; explain storage classes & egress cost.
- [ ] Explain RDS Multi-AZ vs read replicas.
- [ ] Design a multi-AZ VPC (subnets, IGW, NAT, SG/NACL).
- [ ] Use Route 53 (alias, routing policies) and ALB (L7 routing, target groups).
- [ ] Configure Auto Scaling (target tracking) for HA + cost.
- [ ] Monitor with CloudWatch (metrics, logs, alarms, agent).
- [ ] Choose between EC2/ECS/EKS/Lambda with justification.
- [ ] Apply cost optimization and name the Well-Architected pillars.

Next → [08-terraform.md](./08-terraform.md)
