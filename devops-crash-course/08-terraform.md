# Module 8 — Infrastructure as Code (Terraform)

> Terraform is the dominant multi-cloud IaC tool. It turns your AWS architecture from [07-cloud-aws.md](./07-cloud-aws.md) into versioned, reviewable, reproducible code. (Concept intro in [00-foundation.md](./00-foundation.md#06-infrastructure-as-code-iac).)

Topics: Terraform fundamentals · State files · Variables · Modules · Workspaces · Best practices — with a complete project.

> Note: Terraform's license changed to BSL (2023); **OpenTofu** is the open-source fork and is largely drop-in compatible. Syntax/concepts here apply to both.

---

## 8.1 Terraform fundamentals

**What it is.** A **declarative** IaC tool: you describe desired infrastructure in **HCL** (HashiCorp Configuration Language); Terraform computes and applies the changes to reach that state. Cloud-agnostic via **providers** (AWS, Azure, GCP, Kubernetes, GitHub, etc.).

**The core workflow:**
```bash
terraform init       # download providers + configure backend (run first / after adding providers)
terraform fmt        # format code
terraform validate   # syntax/config check
terraform plan       # preview changes (what will be created/changed/destroyed) — ALWAYS review
terraform apply      # make it real (plan + confirm)
terraform destroy    # tear everything down
terraform show       # show current state
terraform state list # list managed resources
```

**Building blocks:**
- **Providers** — plugins for a platform (`hashicorp/aws`).
- **Resources** — infrastructure objects (`aws_instance`, `aws_s3_bucket`).
- **Data sources** — read existing/external info (`data "aws_ami"`).
- **Variables / Outputs / Locals** — inputs, exposed values, computed locals.
- **State** — Terraform's record of what it manages (see 8.2).

**Minimal example:**
```hcl
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
}

provider "aws" {
  region = var.region
}

resource "aws_s3_bucket" "artifacts" {
  bucket = "${var.project}-artifacts-${var.env}"
  tags   = { Project = var.project, Env = var.env }
}

output "bucket_name" {
  value = aws_s3_bucket.artifacts.id
}
```

**Why companies use it.** Reproducible environments, version-controlled & peer-reviewed infra (PRs), multi-cloud, drift detection, fast disaster recovery, self-service modules.

**🎯 Interview questions.** "What is Terraform / why IaC?" · "plan vs apply?" · "Declarative vs imperative — which is Terraform?" · "Resource vs data source?" · "What does `terraform init` do?" · "Terraform vs CloudFormation vs Ansible?" (multi-cloud declarative provisioning vs AWS-only vs config management).

---

## 8.2 State files

**What it is.** `terraform.tfstate` — a JSON file mapping your config to **real-world resources** (IDs, attributes, dependencies). Terraform diffs *desired config* vs *state* vs *real infra* to plan changes.

**Critical points:**
- **State can contain secrets** (DB passwords, keys) in plaintext → never commit it to Git; secure it.
- **Remote state** — store in a shared backend (S3, Terraform Cloud, GCS) so teams share one source of truth.
- **State locking** — prevents two people applying at once (corruption). S3 backend uses **DynamoDB** for locks (newer Terraform supports native S3 lockfile too).
- **Don't hand-edit** state; use `terraform state` subcommands (`mv`, `rm`, `import`).
- **`terraform import`** — bring existing (manually-created) resources under Terraform management.
- **Drift** — when real infra differs from state (manual change); `plan` reveals it.

**Remote backend (S3 + DynamoDB lock):**
```hcl
terraform {
  backend "s3" {
    bucket         = "mycompany-tfstate"
    key            = "prod/network/terraform.tfstate"
    region         = "eu-west-1"
    dynamodb_table = "tf-locks"
    encrypt        = true
  }
}
```

**🎯 Interview questions.** "What is the state file and why does it matter?" · "Why use remote state?" (collaboration, security, locking) · "What is state locking and why?" (prevent concurrent corruption) · "How do you import existing resources?" (`terraform import`) · "Someone changed infra manually — what happens?" (drift; next `plan` shows diff) · "Why never commit state to Git?" (secrets + conflicts) · "How do you move/rename a resource without destroying it?" (`terraform state mv` / `moved` block).

**⚠️ Beginner mistakes.** Committing `.tfstate`; no remote state on a team; no locking; editing state by hand; running `apply` without reading the `plan`.

---

## 8.3 Variables (and outputs/locals)

```hcl
# variables.tf
variable "region"  { type = string, default = "eu-west-1" }
variable "env"     { type = string }
variable "instance_count" { type = number, default = 2 }
variable "tags"    { type = map(string), default = {} }

# locals.tf
locals {
  name_prefix = "${var.project}-${var.env}"
  common_tags = merge(var.tags, { ManagedBy = "terraform", Env = var.env })
}

# outputs.tf
output "alb_dns" { value = aws_lb.this.dns_name }
output "db_endpoint" {
  value     = aws_db_instance.this.endpoint
  sensitive = true     # hide from CLI output
}
```
**Setting variable values (precedence, low→high):** defaults → `terraform.tfvars` / `*.auto.tfvars` → `TF_VAR_*` env vars → `-var`/`-var-file` flags.

```bash
terraform apply -var-file=prod.tfvars
TF_VAR_env=prod terraform plan
```
Mark sensitive values `sensitive = true`; pull real secrets from a vault/Secrets Manager, not from committed tfvars.

**🎯 Interview questions.** "How do you parameterize per environment?" (var files: `dev.tfvars`/`prod.tfvars`) · "Variable precedence?" · "What are locals vs variables?" (computed/internal vs inputs) · "How do you handle sensitive variables?".

---

## 8.4 Modules

**What it is.** Reusable, parameterized groups of resources — the key to DRY, maintainable Terraform. A module is just a directory of `.tf` files with inputs (variables) and outputs.

```
modules/
└── vpc/
    ├── main.tf       # resources
    ├── variables.tf  # inputs
    └── outputs.tf    # outputs
```
**Using a module:**
```hcl
module "vpc" {
  source   = "./modules/vpc"        # or a registry / git source
  cidr     = "10.0.0.0/16"
  azs      = ["eu-west-1a", "eu-west-1b"]
  env      = var.env
}

module "vpc_registry" {
  source  = "terraform-aws-modules/vpc/aws"   # public registry module
  version = "5.8.1"
  # ...
}

output "vpc_id" { value = module.vpc.vpc_id }
```
**Why it matters.** Reuse the same VPC/EKS/RDS pattern across dev/staging/prod; share via private registry; standardize "golden" infra.

**🎯 Interview questions.** "What's a Terraform module?" · "Root vs child module?" · "How do you reuse infra across environments?" (modules + per-env var files / separate state) · "Where do modules come from?" (local, Git, Terraform Registry) · "How do modules pass data?" (inputs/outputs).

---

## 8.5 Workspaces (and environment strategy)

**What it is.** **Workspaces** let one configuration have multiple **separate state instances** (e.g., `dev`, `prod`) without copying code.
```bash
terraform workspace new dev
terraform workspace select prod
terraform workspace list
# reference in code:  terraform.workspace
```
> ⚠️ **Honest take (and a common interview nuance):** CLI workspaces are handy for small/ephemeral cases but are **discouraged for strong dev/prod separation** because they share the same backend/credentials and it's easy to apply to the wrong env. The widely-recommended pattern is **separate directories/state per environment** (`environments/dev`, `environments/prod`) — or separate accounts — each with its own backend and `.tfvars`, reusing shared **modules**.

**🎯 Interview questions.** "What are workspaces?" · "Workspaces vs separate state dirs for environments — which and why?" (separate state/accounts for prod isolation; workspaces for lightweight cases) · "How do you keep dev and prod from clobbering each other?".

---

## 8.6 Best practices

**✅ Industry best practices:**
1. **Remote state + locking + encryption** (S3+DynamoDB / Terraform Cloud).
2. **Never commit state or secrets;** use `.gitignore` for `*.tfstate`, `.terraform/`, `*.tfvars` with secrets.
3. **Modules** for reuse; pin module + provider versions.
4. **`terraform fmt` + `validate` + `tflint` + security scan (tfsec/Checkov)** in CI.
5. **Always review `plan`** before `apply`; gate prod applies behind PR review + approval (Atlantis / Terraform Cloud / CI).
6. **Separate state per environment** (and ideally per layer: network/data/app) to limit blast radius.
7. **Pull secrets at runtime** from Secrets Manager/Vault, not tfvars.
8. **Tag everything** (cost/ownership).
9. **Don't make manual changes** to managed resources (drift); change code and re-apply.
10. **Use `for_each`/`count`** for repetition; prefer `for_each` (stable keys) over `count` (index churn).

**CI/CD for Terraform (typical pipeline):** `fmt` → `validate` → `tflint`/`tfsec` → `plan` (post plan as PR comment) → manual approval → `apply` on merge to main.

**🎯 Interview questions.** "Terraform best practices?" · "count vs for_each?" (index vs keyed map — for_each avoids destroy/recreate churn) · "How do you do Terraform in CI/CD safely?" (plan on PR, apply on merge with approval) · "How do you scan IaC for security issues?" (tfsec/Checkov) · "How do you limit blast radius?" (state separation per env/layer).

---

## 8.7 Complete project — HA web app infrastructure on AWS

A realistic structure you can build and put on GitHub (mirrors the [07-cloud-aws.md](./07-cloud-aws.md) capstone):

```
terraform-aws-webapp/
├── README.md
├── modules/
│   ├── vpc/            # VPC, subnets (pub/priv x2 AZ), IGW, NAT, route tables
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── alb/            # ALB, target group, listener, SG
│   ├── ecs/            # ECS Fargate cluster, service, task def, SG
│   └── rds/            # RDS Postgres Multi-AZ, subnet group, SG
├── environments/
│   ├── dev/
│   │   ├── main.tf         # wires modules together for dev
│   │   ├── backend.tf      # S3 backend key = dev/...
│   │   ├── dev.tfvars
│   │   └── outputs.tf
│   └── prod/
│       ├── main.tf
│       ├── backend.tf      # S3 backend key = prod/...
│       ├── prod.tfvars
│       └── outputs.tf
└── .github/workflows/terraform.yml   # fmt/validate/tfsec/plan/apply
```

**`environments/prod/main.tf` (wiring modules):**
```hcl
module "vpc" {
  source = "../../modules/vpc"
  cidr   = "10.0.0.0/16"
  azs    = ["eu-west-1a", "eu-west-1b"]
  env    = "prod"
}

module "rds" {
  source            = "../../modules/rds"
  vpc_id            = module.vpc.vpc_id
  private_subnets   = module.vpc.private_data_subnets
  multi_az          = true
  instance_class    = "db.t3.medium"
  allowed_sg        = module.ecs.service_sg_id
  env               = "prod"
}

module "alb" {
  source         = "../../modules/alb"
  vpc_id         = module.vpc.vpc_id
  public_subnets = module.vpc.public_subnets
  env            = "prod"
}

module "ecs" {
  source          = "../../modules/ecs"
  vpc_id          = module.vpc.vpc_id
  private_subnets = module.vpc.private_app_subnets
  target_group    = module.alb.target_group_arn
  image           = var.app_image
  desired_count   = 3
  db_endpoint     = module.rds.endpoint
  env             = "prod"
}
```

**CI snippet (`.github/workflows/terraform.yml`):**
```yaml
name: terraform
on: [pull_request, push]
jobs:
  tf:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: environments/prod } }
    permissions: { contents: read, id-token: write, pull-requests: write }
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform fmt -check -recursive
      - run: terraform init
      - run: terraform validate
      - name: tfsec
        uses: aquasecurity/tfsec-action@v1.0.0
      - run: terraform plan -var-file=prod.tfvars -out=tfplan
      - name: Apply (main only, after approval)
        if: github.ref == 'refs/heads/main'
        run: terraform apply -auto-approve tfplan
```

**Build it incrementally:** start with just the VPC module, `plan`/`apply`, then add ALB, then ECS, then RDS — reviewing each `plan`. Always `terraform destroy` dev when done to avoid charges.

---

## Module 8 capstone
1. Set up remote state (S3 + DynamoDB lock) by hand or with a bootstrap config.
2. Write a reusable **VPC module** and consume it from `environments/dev`.
3. Add ALB + ECS Fargate + RDS modules to build the full HA app.
4. Parameterize dev vs prod via `*.tfvars` and separate state.
5. Add `fmt`/`validate`/`tfsec`/`plan` to CI; gate `apply` behind merge to main.
6. Practice: `terraform import` an existing resource; cause and detect drift; `state mv` a resource.

## Module 8 checklist
- [ ] Run the full init/plan/apply/destroy workflow confidently.
- [ ] Explain state, remote state, locking, and drift.
- [ ] Parameterize with variables/locals/outputs and tfvars.
- [ ] Write and consume modules.
- [ ] Explain workspaces vs per-env state and recommend the right one.
- [ ] List Terraform best practices and CI/CD integration.
- [ ] Build a complete multi-module AWS environment.

Next → [09-monitoring-observability.md](./09-monitoring-observability.md)
