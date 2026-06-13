# Module 0 — Foundation

> Before touching tools, you need the mental model. This module covers the *why* behind everything else. Interviewers for junior roles love conceptual questions here because tools change, fundamentals don't.

Topics: What is DevOps · SDLC · Agile & Scrum · DevOps Culture · CI/CD Concepts · Infrastructure as Code · Cloud Computing Fundamentals · Networking Fundamentals (conceptual).

---

## 0.1 What is DevOps

**What it is.** DevOps is a *culture and set of practices* that unifies software **Dev**elopment and IT **Op**erations to shorten the delivery lifecycle and deliver high-quality software continuously. It is **not** a tool, a job title only, or a single team. It's a way of working: automate the path from code commit to production, and share responsibility for reliability across dev and ops.

The classic definition: **CALMS** —
- **C**ulture — collaboration over silos
- **A**utomation — remove manual, error-prone steps
- **L**ean — small batches, eliminate waste
- **M**easurement — you can't improve what you don't measure
- **S**haring — knowledge, ownership, blameless learning

**Why companies use it.** Before DevOps, "devs write code, ops deploy it" caused the *wall of confusion*: slow releases (quarterly), finger-pointing during outages, and risky big-bang deploys. DevOps lets companies:
- Release faster (Amazon deploys thousands of times/day).
- Recover from failures faster (lower MTTR).
- Improve quality (catch bugs early via automation).
- Scale operations without scaling headcount linearly.

The research backing this is **DORA** (DevOps Research & Assessment). The **4 key DORA metrics** — memorize these:
1. **Deployment Frequency** — how often you deploy to prod.
2. **Lead Time for Changes** — commit → running in prod.
3. **Change Failure Rate** — % of deploys causing a failure.
4. **MTTR (Mean Time To Restore)** — how fast you recover.

> 💡 Elite performers deploy on-demand (multiple times/day), have lead times under an hour, change failure rate < 15%, and restore in under an hour.

**Real-world examples.**
- **Netflix:** thousands of deploys/day, Chaos Monkey to test resilience.
- **Amazon:** every team owns its service end-to-end ("you build it, you run it").
- **Etsy:** famous for continuous deployment and blameless postmortems.

**🎯 Common interview questions.**
- "What is DevOps in your own words?" → Culture + automation bridging dev and ops to deliver faster and more reliably.
- "Is DevOps a tool or a role?" → It's a culture/practice; tools and roles support it.
- "What are the DORA metrics?" → the 4 above.
- "What problem does DevOps solve?" → the wall of confusion / slow, risky releases.

**🛠️ Hands-on exercise.** Write a one-page "before vs after DevOps" comparison for a fictional company that releases quarterly with manual deploys. List 5 concrete improvements DevOps would bring.

**⚠️ Beginner mistakes.**
- Thinking DevOps = "knowing Docker and Jenkins." Those are tools *enabling* DevOps.
- Believing DevOps replaces ops/QA. It redistributes responsibility, doesn't delete it.

**✅ Best practices.** Optimize for **flow** (small, frequent changes), **feedback** (fast signals from prod/tests), and **continuous learning** (blameless postmortems). These are Gene Kim's *Three Ways* from *The Phoenix Project* / *The DevOps Handbook* — great reads.

---

## 0.2 SDLC — Software Development Life Cycle

**What it is.** The structured process software goes through from idea to retirement. Phases:
1. **Planning / Requirements** — what are we building and why.
2. **Design** — architecture, APIs, data models.
3. **Development** — write the code.
4. **Testing** — verify it works (unit, integration, e2e).
5. **Deployment** — release to users.
6. **Operations / Maintenance** — run, monitor, patch, improve.

**Models:**
- **Waterfall** — sequential, each phase finishes before the next. Predictable but slow and inflexible; failures discovered late.
- **Agile / Iterative** — short cycles, continuous feedback. Dominant today.
- **DevOps** — extends Agile into *operations*, automating deploy + run.

**Why it matters for DevOps.** DevOps automates the *right side* of the SDLC (testing → deploy → operate). You must know where CI/CD, IaC, and monitoring fit:
- CI → development + testing phases
- CD → deployment phase
- Monitoring/observability → operations phase

**🎯 Interview questions.**
- "Walk me through the SDLC." (list the phases)
- "Where does DevOps fit in the SDLC?" (automates build/test/deploy/operate; shifts testing *left*)
- "Waterfall vs Agile?" (sequential & rigid vs iterative & adaptive)

**⚠️ Beginner mistake.** Confusing SDLC (the *process*) with CI/CD (the *automation* of parts of it).

**✅ Best practice.** **Shift left** — move testing and security as early in the lifecycle as possible. A bug caught in dev costs ~10x less than one caught in production.

---

## 0.3 Agile & Scrum

**What it is.** **Agile** is a mindset (from the Agile Manifesto, 2001) valuing: individuals & interactions, working software, customer collaboration, and responding to change — over rigid processes and documentation. **Scrum** is the most common Agile *framework*.

**Scrum essentials:**
- **Roles:** Product Owner (owns the backlog/priorities), Scrum Master (facilitates, removes blockers), Development Team.
- **Artifacts:** Product Backlog, Sprint Backlog, Increment.
- **Events (ceremonies):**
  - **Sprint** — fixed timebox (usually 2 weeks).
  - **Sprint Planning** — pick work for the sprint.
  - **Daily Standup** — 15 min: what I did, what I'll do, blockers.
  - **Sprint Review** — demo to stakeholders.
  - **Sprint Retrospective** — how do we improve our process.
- **Kanban** — alternative: continuous flow, visualize work on a board, limit WIP (work in progress). DevOps/ops teams often prefer Kanban because work is interrupt-driven.

**Why companies use it.** Faster feedback, ability to change direction, predictable cadence, transparency. DevOps engineers participate in these ceremonies and often manage the tooling (Jira, boards, CI integration).

**🎯 Interview questions.**
- "Agile vs Scrum vs Kanban?" (mindset vs framework vs flow-based method)
- "What happens in a daily standup?"
- "What's a sprint retrospective for?"
- "Scrum or Kanban for an ops team — why?" (Kanban: interrupt-driven, WIP limits)

**🛠️ Exercise.** Create a Kanban board (use a free Trello/GitHub Projects board) with columns *Backlog → To Do → In Progress → Review → Done* and add 5 fake DevOps tasks. Move them across over a week.

**⚠️ Beginner mistakes.** Treating standups as status reports to a manager (they're for the team), and treating retros as blame sessions.

**✅ Best practice.** Keep batches small, make work visible, and protect retrospectives — process improvement compounds.

---

## 0.4 DevOps Culture

**What it is.** The human side: shared ownership, collaboration, blameless postmortems, psychological safety, and "you build it, you run it." Tools fail to deliver DevOps benefits without culture change.

**Key cultural practices:**
- **Blameless postmortems** — after an incident, focus on *systems and process*, not punishing individuals. People are honest → you actually learn.
- **Shared on-call** — developers carry pagers for their services → they build more reliable software.
- **Everything as code** — infra, config, pipelines, docs in version control.
- **Fail fast, learn fast** — small reversible changes; failure is data.

**🎯 Interview questions.**
- "What does a blameless postmortem look like?"
- "What does 'you build it, you run it' mean?"
- "How would you handle a teammate who caused a production outage?" (focus on process fix, not blame)

**⚠️ Beginner mistake.** Thinking culture is "soft" and optional. It's the #1 predictor of DevOps success.

**✅ Best practice.** Make the right thing the easy thing — golden paths, paved roads, self-service tooling so devs do the safe thing by default.

---

## 0.5 CI/CD Concepts

**What it is.** The automation backbone of DevOps.
- **CI — Continuous Integration:** developers merge code to a shared branch frequently (multiple times/day); each merge triggers an automated **build + test**. Goal: catch integration problems early.
- **CD — Continuous Delivery:** every change that passes CI is *automatically prepared* for release; deploying to prod is a **manual button press**. The artifact is always releasable.
- **CD — Continuous Deployment:** goes one step further — every change that passes the pipeline is **automatically deployed to prod**, no human gate.

> 💡 Delivery = "ready to deploy anytime, human approves." Deployment = "auto-deployed, no human." This distinction is a *guaranteed* interview question.

**A typical pipeline:**
```
Commit → Build → Unit Tests → Static Analysis/Lint → Package (artifact/image)
       → Integration Tests → Deploy to Staging → E2E Tests → (Approval) → Deploy to Prod → Smoke Tests
```

**Why companies use it.** Faster, safer, repeatable releases; smaller blast radius; less human error; instant feedback to developers.

**Key concepts:**
- **Artifact** — the built, deployable output (JAR, Docker image, zip).
- **Pipeline as code** — the pipeline definition lives in the repo (`.github/workflows`, `Jenkinsfile`, `.gitlab-ci.yml`).
- **Build once, deploy everywhere** — build a single artifact, promote the *same* artifact through staging → prod. Never rebuild per environment.
- **Deployment strategies:** Blue/Green, Canary, Rolling (covered deeply in [04-cicd.md](./04-cicd.md) and [06-kubernetes.md](./06-kubernetes.md)).

**🎯 Interview questions.**
- "Difference between Continuous Delivery and Continuous Deployment?"
- "What stages are in a CI/CD pipeline?"
- "What is an artifact and why build once?"
- "What's blue/green deployment?"

**⚠️ Beginner mistakes.** Rebuilding the artifact for each environment (breaks reproducibility); putting secrets in the pipeline file; no automated tests ("CI" that only builds).

**✅ Best practice.** Fast pipelines (< 10 min ideal), fail fast (cheap checks first), build-once/promote, secrets from a vault, and a pipeline that anyone can read.

---

## 0.6 Infrastructure as Code (IaC)

**What it is.** Managing and provisioning infrastructure (servers, networks, databases, load balancers) through **machine-readable definition files** instead of manual clicking in a console. Examples: Terraform, CloudFormation, Pulumi, Ansible (config), Bicep.

Two styles:
- **Declarative** ("what I want") — Terraform, CloudFormation. You describe the desired end state; the tool figures out how to get there.
- **Imperative** ("how to do it") — scripts, some Ansible usage. You specify the steps.

**Why companies use it.**
- **Reproducibility** — spin up identical environments (dev = staging = prod).
- **Version control** — infra changes are reviewed via PRs, with full history.
- **Speed & scale** — provision 100 servers as easily as 1.
- **Disaster recovery** — rebuild everything from code.
- **Eliminates config drift & "snowflake servers"** (unique, hand-tuned, irreproducible servers).

**🎯 Interview questions.**
- "What is IaC and why use it?"
- "Declarative vs imperative IaC?"
- "What is config drift?" (real infra diverging from the defined state)
- "Terraform vs Ansible?" (provisioning/orchestration vs configuration management — they overlap but Terraform shines at provisioning, Ansible at config)

**⚠️ Beginner mistakes.** Editing infra manually after creating it with IaC (causes drift); committing state files with secrets; no remote state.

**✅ Best practice.** **Never make manual changes** to IaC-managed resources — change the code and re-apply. Keep state remote and locked. Review infra changes like app code.

---

## 0.7 Cloud Computing Fundamentals

**What it is.** On-demand delivery of compute, storage, networking, and services over the internet, pay-as-you-go, from providers like **AWS, Azure, GCP**. No buying/maintaining physical data centers.

**Service models:**
- **IaaS** (Infrastructure as a Service) — raw building blocks: VMs, storage, network. *You manage OS & up.* Example: AWS EC2.
- **PaaS** (Platform as a Service) — managed platform; you deploy code, provider handles OS/runtime. Example: AWS Elastic Beanstalk, Heroku.
- **SaaS** (Software as a Service) — finished software over the web. Example: Gmail, Salesforce.

> 💡 Pizza analogy: IaaS = take-and-bake (you cook), PaaS = delivery (you provide table/drinks), SaaS = dine-out (everything done for you).

**Deployment models:** Public cloud, Private cloud, Hybrid, Multi-cloud.

**Core cloud concepts:**
- **Regions** — geographic areas (e.g. `us-east-1`).
- **Availability Zones (AZs)** — isolated data centers within a region. Deploy across multiple AZs for high availability.
- **Elasticity** — scale up/down with demand automatically.
- **Shared Responsibility Model** — provider secures the cloud *infrastructure*; you secure what's *in* the cloud (your data, IAM, OS patches depending on service). Critical for security interviews.

**Why companies use it.** No capex, elastic scaling, global reach in minutes, managed services reduce ops burden, pay only for what you use.

**🎯 Interview questions.**
- "IaaS vs PaaS vs SaaS — give an example of each."
- "Region vs Availability Zone?"
- "Explain the Shared Responsibility Model."
- "What is cloud elasticity vs scalability?"

**⚠️ Beginner mistakes.** Assuming cloud is automatically cheaper (it's not without governance); deploying everything in one AZ (no HA); ignoring the shared responsibility model.

**✅ Best practice.** Design for failure (multi-AZ), tag everything for cost tracking, use managed services where they reduce toil, and apply least privilege from day one.

---

## 0.8 Networking Fundamentals (conceptual primer)

> Deep dive is in [02-networking.md](./02-networking.md). Here's the minimum mental model before Linux/Cloud.

- **IP address** — a device's address on a network (IPv4 `192.168.1.10`, IPv6).
- **Port** — a numbered endpoint on a host for a service (HTTP 80, HTTPS 443, SSH 22, DNS 53).
- **Public vs private IP** — private (`10.x`, `172.16–31.x`, `192.168.x`) are internal; public are internet-routable.
- **DNS** — translates names (`example.com`) to IPs.
- **Client–server model** — client requests, server responds. Most of what you'll operate.
- **Firewall** — controls allowed traffic by IP/port/protocol.
- **Load balancer** — spreads traffic across multiple servers.

**🎯 Interview questions.**
- "What happens when you type a URL and hit enter?" (DNS lookup → TCP handshake → TLS → HTTP request → response render — *the* classic; full answer in [02-networking.md](./02-networking.md))
- "Common port numbers?" (22 SSH, 80 HTTP, 443 HTTPS, 53 DNS, 3306 MySQL, 5432 Postgres)

**🛠️ Foundation capstone exercise.** Write a single document explaining how a user's request to a web app travels from their browser, through DNS, a load balancer, to a containerized app on a cloud VM, and how a code change reaches that container via CI/CD. Don't worry about being perfect — this becomes your mental map for the whole course.

---

## Module 0 checklist (you're ready to move on when you can…)
- [ ] Define DevOps and name the 4 DORA metrics.
- [ ] List SDLC phases and where DevOps automates them.
- [ ] Explain Scrum roles, events, and Kanban.
- [ ] Explain CI vs CD (delivery) vs CD (deployment).
- [ ] Explain IaC and config drift.
- [ ] Explain IaaS/PaaS/SaaS, regions/AZs, shared responsibility.
- [ ] Explain IP, port, DNS at a high level.

Next → [01-linux.md](./01-linux.md)
