# Module 10 — Security & DevSecOps

> Security is no longer a separate team you hand off to — it's built into every stage. This module makes you "shift-left" capable and ready for the security questions that increasingly appear in DevOps interviews.

Topics: DevSecOps · Secrets Management · IAM Best Practices · Container Security · Kubernetes Security · Cloud Security · Vulnerability Scanning.

---

## 10.1 DevSecOps

**What it is.** Integrating security into the *entire* DevOps lifecycle ("**shift left**") and automating it, rather than bolting it on at the end. Security becomes everyone's responsibility, enforced by tooling in the pipeline.

**Where security lives across the pipeline:**
| Stage | Security activity | Tools |
|-------|-------------------|-------|
| Code | Pre-commit hooks, secret scanning, SAST | gitleaks, SonarQube, Semgrep, CodeQL |
| Dependencies | SCA (vulnerable libraries) | Dependabot, Snyk, OWASP Dependency-Check, Trivy |
| Build | Image scanning, IaC scanning | Trivy, Grype, tfsec, Checkov |
| Test | DAST (running app) | OWASP ZAP, Burp |
| Deploy | Policy as code, signed images | OPA/Gatekeeper, Kyverno, cosign/Sigstore |
| Runtime | Threat detection, drift | Falco, GuardDuty, runtime scanning |

**SAST vs DAST vs SCA (must know):**
- **SAST** (Static) — scans *source code* for vulns without running it.
- **DAST** (Dynamic) — tests the *running* app from outside (like an attacker).
- **SCA** (Software Composition Analysis) — scans *third-party dependencies* for known CVEs.

**Why companies use it.** Catch vulnerabilities early (cheaper to fix), meet compliance (SOC2, ISO27001, PCI), reduce breach risk, faster + safer releases. **The CIA triad** underpins it all: **C**onfidentiality, **I**ntegrity, **A**vailability.

**🎯 Interview questions.** "What is DevSecOps / shift-left?" · "SAST vs DAST vs SCA?" · "Where in CI/CD do you add security checks?" · "What's the CIA triad?" · "What's an SBOM?" (Software Bill of Materials — inventory of components, key for supply-chain security) · "What is supply-chain security / SLSA?".

---

## 10.2 Secrets Management

**What it is.** Securely storing, distributing, rotating, and auditing secrets (passwords, API keys, certs, tokens) — *never* in code, images, or plaintext config. (CI/CD specifics in [04-cicd.md](./04-cicd.md#42-secrets-management-in-cicd).)

**Tools:** HashiCorp **Vault**, **AWS Secrets Manager** / **SSM Parameter Store**, Azure Key Vault, GCP Secret Manager; in k8s: **External Secrets Operator**, **Sealed Secrets**, SOPS.

**Best practices:**
- Centralize in a secrets manager; apps fetch at runtime via IAM/role identity.
- **Rotate** regularly; prefer **dynamic/short-lived** secrets (Vault can generate ephemeral DB creds).
- **Least privilege** access to each secret; full **audit logging**.
- Prefer **OIDC / workload identity** over long-lived static keys.
- **Scan repos & history** for leaked secrets (gitleaks, truffleHog, GitHub secret scanning); if leaked, **rotate immediately** (don't just delete the commit — assume it's compromised).
- Encrypt at rest and in transit; never log secrets.

**🎯 Interview questions.** "How do you manage secrets across environments?" · "A secret was committed to Git — steps?" (rotate immediately, then purge/invalidate) · "Static keys vs dynamic secrets?" · "How do apps get secrets without storing them?" (runtime fetch via role/OIDC) · "Why is Vault better than env vars in many cases?" (rotation, audit, dynamic, central).

---

## 10.3 IAM Best Practices

(Builds on [07-cloud-aws.md](./07-cloud-aws.md#71-iam-identity-and-access-management).)

**The principles:**
1. **Least privilege** — grant only what's needed; start minimal, add as required.
2. **Use roles, not long-lived keys** — temporary credentials for services & humans (SSO/federation).
3. **MFA everywhere**, especially root/admin; **lock away the root account**.
4. **Separate accounts/environments** (AWS Organizations + **SCPs** as guardrails); separate dev/prod.
5. **No wildcards** (`"*":"*"`) in policies; scope actions + resources + conditions.
6. **Rotate credentials**; remove unused users/keys/roles (use Access Analyzer / credential reports).
7. **Audit & log** all access (CloudTrail); review regularly.
8. **Permission boundaries** to cap what roles can grant.

**🎯 Interview questions.** "IAM best practices?" · "Why roles over access keys?" · "How do you enforce least privilege at scale?" (SCPs, boundaries, IaC-reviewed policies, Access Analyzer) · "How do you secure the root account?" · "How do you detect over-permissive access?" (Access Analyzer, CloudTrail, last-accessed data).

---

## 10.4 Container Security

**What it is.** Securing images, registries, runtime, and the host. Containers share the host kernel → weaker isolation than VMs, so discipline matters.

**Best practices:**
- **Minimal base images** (alpine/distroless) → smaller attack surface, fewer CVEs.
- **Run as non-root**; drop Linux capabilities; **read-only root filesystem**; no `--privileged`.
- **Scan images** for CVEs in CI (Trivy, Grype, Snyk) and at the registry; fail builds on critical vulns.
- **No secrets in images** (they persist in layers); use runtime injection.
- **Pin image versions / use digests**; **sign images** (cosign/Sigstore) and verify provenance.
- **Trusted registries** only; limit who can push; enable registry scanning (ECR scan on push).
- Keep the **host & runtime patched**; isolate the Docker daemon (don't expose its socket; mounting `/var/run/docker.sock` into a container = root on host).
- **Runtime protection** (Falco) to detect anomalous syscalls/behavior.

**🎯 Interview questions.** "How do you secure a container/image?" · "Why not run as root in a container?" · "Why is mounting the Docker socket dangerous?" (effectively host root) · "How do you scan images and where in the pipeline?" · "Distroless — why?" · "How do you ensure image integrity?" (signing/digests).

---

## 10.5 Kubernetes Security

**What it is.** Hardening the cluster across the "**4 C's**": **C**loud, **C**luster, **C**ontainer, **C**ode.

**Key controls:**
- **RBAC** — least-privilege Roles/ClusterRoles + bindings for users & ServiceAccounts; avoid `cluster-admin`.
- **Namespaces** for isolation + **ResourceQuotas/LimitRanges**.
- **NetworkPolicies** — default-deny, allow only needed pod-to-pod traffic (k8s is open by default!).
- **Pod Security** — **Pod Security Admission** (restricted profile): no privileged pods, non-root, drop caps, read-only FS, no host namespaces.
- **Secrets** — enable **encryption at rest** in etcd; use External Secrets; restrict access via RBAC (recall: base64 ≠ encrypted, from [06-kubernetes.md](./06-kubernetes.md#66-configmaps--secrets)).
- **Image controls** — admission policies (**OPA/Gatekeeper**, **Kyverno**) to enforce signed images, no `:latest`, resource limits, etc.
- **API server** — secure, audit logging on, limit access; rotate certs; keep k8s patched.
- **IRSA / Workload Identity** — give pods cloud permissions without node-wide keys.
- Scan manifests (kubesec, Checkov), run **CIS Benchmark** (kube-bench), runtime security (Falco).

**🎯 Interview questions.** "How do you secure a Kubernetes cluster?" (4 C's) · "What is RBAC?" · "What's a NetworkPolicy and why default-deny?" · "Pod Security Standards/Admission?" · "How do you enforce policies on what gets deployed?" (OPA/Gatekeeper, Kyverno) · "How do pods get cloud creds securely?" (IRSA).

---

## 10.6 Cloud Security

**What it is.** Securing the cloud account/infra beyond IAM. Anchored by the **Shared Responsibility Model** ([00-foundation.md](./00-foundation.md#07-cloud-computing-fundamentals)): provider secures *of* the cloud; you secure *in* the cloud.

**Best practices (AWS-flavored):**
- **Network:** least-exposure SGs/NACLs, private subnets for data, no `0.0.0.0/0` on SSH/DB, VPC endpoints, WAF on public apps, DDoS protection (Shield).
- **Data:** encrypt at rest (KMS) + in transit (TLS); Block Public Access on S3; key rotation.
- **Detection:** **CloudTrail** (API audit log — turn on, protect it), **GuardDuty** (threat detection), **AWS Config** (compliance/drift), **Security Hub** (aggregate findings), Access Analyzer.
- **Posture:** CSPM tooling, **CIS Benchmarks**, automated remediation.
- **Governance:** multi-account (Organizations), SCP guardrails, tagging, budgets.

**🎯 Interview questions.** "Explain the Shared Responsibility Model with an example." · "How do you secure an S3 bucket / VPC?" · "What does CloudTrail vs GuardDuty vs Config do?" · "How do you detect a misconfigured/public resource?" · "How do you encrypt data in AWS?" (KMS, TLS) · "How do you secure multi-account environments?".

---

## 10.7 Vulnerability Scanning

**What it is.** Continuously finding known weaknesses across code, dependencies, images, IaC, and running infra.

**By target:**
- **Code:** SAST (Semgrep, CodeQL, SonarQube), secret scanning (gitleaks).
- **Dependencies (SCA):** Dependabot, Snyk, Trivy, OWASP Dependency-Check.
- **Container images:** Trivy, Grype, Clair, ECR scanning.
- **IaC:** tfsec, Checkov, KICS, Terrascan.
- **Running app (DAST):** OWASP ZAP, Burp.
- **Infrastructure/network:** Nessus, OpenVAS, Prowler (AWS), cloud-native scanners.

**Concepts:** **CVE** (Common Vulnerabilities and Exposures — a catalogued vuln), **CVSS** (severity score 0–10), **SBOM**, fail-the-build thresholds (block on critical/high), and **prioritization** (don't drown in lows; fix exploitable/critical first, consider reachability).

**Where in the pipeline:** pre-commit (secrets), PR/CI (SAST, SCA, IaC), build (image scan), pre-deploy (policy), runtime (continuous re-scan as new CVEs are published).

**🎯 Interview questions.** "What's a CVE / CVSS?" · "How do you scan for vulnerabilities across the SDLC?" · "Where would you place each scan type in CI/CD?" · "1000 findings — how do you prioritize?" (severity + exploitability + reachability + asset criticality) · "How do you keep dependencies patched?" (Dependabot/Renovate + SCA gates).

---

## 10.8 OWASP & threat awareness (quick reference)

Know the **OWASP Top 10** categories exist (injection, broken access control, security misconfiguration, vulnerable components, etc.) and the general defenses: input validation, least privilege, patching, encryption, logging/monitoring, secure defaults.

**🎯 Interview questions.** "Name a few OWASP Top 10 risks." · "How would you prevent SQL injection?" (parameterized queries) · "What's defense in depth?" (layered controls).

---

## Module 10 capstone
Harden the [11-projects.md](./11-projects.md) Project 5 platform:
1. Add secret + SAST + SCA + IaC + image scanning to the CI pipeline (gitleaks, Semgrep, Trivy, tfsec) and fail on critical findings.
2. Build images as non-root, distroless where possible, scanned and signed (cosign).
3. In k8s: RBAC least-privilege, default-deny NetworkPolicies, Pod Security restricted, Kyverno policy blocking `:latest`/privileged, External Secrets.
4. In AWS: enable CloudTrail + GuardDuty + Config, encrypt with KMS, lock down SGs/S3, least-privilege IAM via roles/OIDC.
5. Document a threat model + incident-response runbook.

## Module 10 checklist
- [ ] Explain DevSecOps/shift-left and SAST vs DAST vs SCA.
- [ ] Manage secrets securely (central, rotated, runtime-injected, OIDC).
- [ ] Apply IAM least privilege (roles, MFA, SCPs, no wildcards).
- [ ] Secure containers (non-root, minimal, scanned, signed, no socket).
- [ ] Secure k8s (RBAC, NetworkPolicy, Pod Security, OPA/Kyverno, IRSA).
- [ ] Secure cloud (shared responsibility, CloudTrail/GuardDuty/Config, encryption).
- [ ] Run vulnerability scans across the SDLC and prioritize findings.

Next → [11-projects.md](./11-projects.md)
