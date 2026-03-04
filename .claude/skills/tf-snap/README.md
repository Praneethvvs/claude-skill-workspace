# tf-snap

**Snap your POC cloud infrastructure into production-ready Terraform.**

tf-snap is a [Claude Code](https://claude.ai/code) skill that scans a live cloud environment as a read-only blueprint and generates a complete, validated Terraform project — including CI/CD pipelines, remote state backend, least-privilege credentials, and git repo setup. Supports **Azure** (resource group) and **AWS** (tag-based discovery).

No manual resource cataloging. No writing HCL from scratch. No mid-run questions.

---

## Prerequisites

| Requirement | Version | Check |
|-------------|---------|-------|
| Claude Code | Latest | `claude --version` |
| Terraform | ≥ 1.5 | `terraform version` |
| Azure CLI | Latest (Azure only) | `az --version` |
| AWS CLI | ≥ 2.x (AWS only) | `aws --version` |
| Git | Any | `git --version` |
| az devops extension | Latest (ADO only) | `az extension list` |
| gh CLI | Latest (GitHub Actions) | `gh --version` |

Azure: `az login` | AWS: `aws configure` or set `AWS_PROFILE`

---

## Quickstart

```
/tf-snap <resource-group-name>        # Azure — scan a resource group
/tf-snap <project-tag-value>          # AWS  — scan resources by tag value
/tf-snap                              # Interactive — skill asks which cloud
```

The skill asks all configuration questions upfront (cloud, environments, CI/CD platform, state backend, credentials), runs discovery, checks for blockers, then executes autonomously.

---

## What gets generated

### Azure

```
{project}-iac/
├── provider.tf                  # Azure provider + features block
├── backend.tf                   # Remote state (azurerm, empty — configured per env)
├── versions.tf                  # Required providers with ~> version constraints
├── main.tf                      # Data sources (resource group, client config)
├── variables.tf                 # All variables + sensitive = true on secrets
├── locals.tf                    # common_tags block
├── outputs.tf                   # One output per top-level resource
├── .terraform-version           # Pins version for tfenv/tofuenv
├── .gitignore                   # .terraform/ only — lock file IS committed
├── {prefix}_networking.tf       # VNet, subnets, NSGs, route tables
├── {prefix}_compute.tf          # VMs + NICs + PIPs
├── {prefix}_storage.tf          # Storage accounts + containers
├── {prefix}_keyvault.tf         # Key Vault + managed identity
├── {prefix}_kubernetes.tf       # AKS + node pools
├── {prefix}_*.tf                # One file per resource category
├── tfvars/
│   ├── dev.tfvars
│   ├── staging.tfvars
│   └── prod.tfvars
├── tfbackend/
│   ├── dev.tfbackend            # Central storage, per-project container, per-env key
│   ├── staging.tfbackend
│   └── prod.tfbackend
└── .azurepipelines/ or .github/workflows/
    ├── terraform_apply.yml
    └── terraform_destroy.yml
```

### AWS

```
{project}-iac/
├── provider.tf                  # AWS provider + default_tags (auto-tags all resources)
├── backend.tf                   # Remote state (S3 empty block — configured per env)
├── versions.tf                  # Required providers (aws ~> 5.x)
├── main.tf                      # aws_caller_identity + aws_region + aws_availability_zones
├── variables.tf                 # All variables + sensitive = true on secrets
├── locals.tf                    # common_tags + region_short map + name_prefix
├── outputs.tf                   # One output per top-level resource
├── .terraform-version
├── .gitignore
├── {prefix}_networking.tf       # VPC + subnets + IGW + NAT GW + route tables
├── {prefix}_eks.tf              # EKS cluster + node groups + OIDC provider + IAM
├── {prefix}_rds.tf              # RDS instance + parameter group + subnet group
├── {prefix}_storage.tf          # S3 buckets + versioning + encryption + lifecycle
├── {prefix}_lambda.tf           # Lambda + IAM role + CloudWatch log group
├── {prefix}_*.tf                # One file per resource category
├── tfvars/
│   ├── dev.tfvars
│   ├── staging.tfvars
│   └── prod.tfvars
├── tfbackend/
│   ├── dev.tfbackend            # S3 backend: bucket, key, region, DynamoDB table
│   ├── staging.tfbackend
│   └── prod.tfbackend
├── .github/workflows/ or .codebuild/
│   ├── terraform_apply.yml
│   └── terraform_destroy.yml
└── {prefix}_codepipeline.tf     # (CodePipeline only) pipeline infrastructure as code
```

---

## Key features

| Feature | Detail |
|---------|--------|
| **Read-only scanning** | Source environment is never modified. No imports. |
| **Azure: 91 resource types** | Compute, Networking, Storage, Databases, AKS, Web, Functions, Key Vault, Communication, Messaging, Data Factory, AI/Cognitive, Monitoring, DNS, API Management |
| **AWS: 80+ resource types** | EC2, VPC, EKS, ECS, Lambda, S3, RDS, Aurora, DynamoDB, ElastiCache, ALB, CloudFront, Route 53, API Gateway, SQS, SNS, EventBridge, MSK, Secrets Manager, KMS, IAM, SageMaker, Bedrock, Glue, Redshift, OpenSearch, and more |
| **Tag-based AWS discovery** | No resource groups. Uses `resourcegroupstaggingapi` + service-specific APIs to find resources by project tag |
| **3-tier resource handling** | Type Registry → Cloud-specific complex templates → Dynamic generation |
| **Problem anticipation** | Phase 3.5 scans for quota limits, naming conflicts, AZ availability, CIDR conflicts, and permission gaps — BEFORE code generation. No surprises in the pipeline. |
| **All questions upfront** | Single interaction to gather all config. No mid-execution follow-up questions. |
| **fmt + validate + plan** | Full local validation sequence before pushing |
| **Lock file committed** | `.terraform.lock.hcl` pinned for reproducible builds |
| **Sensitive variables** | Password/secret variables enforced with `sensitive = true` |
| **prevent_destroy** | Production databases and storage get lifecycle protection |
| **AWS: OIDC auth** | IAM role via GitHub OIDC — no long-lived credentials |
| **AWS: default_tags** | Tags applied to ALL resources via provider — never missed |
| **Least-privilege credentials** | Azure: per-resource-type SP roles. AWS: per-service IAM policies, not PowerUserAccess for prod. |
| **Automated environments** | ADO/GitHub deployment environments + approval gates created via API, no UI clicks |
| **Idempotent re-runs** | Environment creation checks for existing environments |
| **Pipeline dry run** | End-to-end pipeline triggered before declaring success |
| **Partial apply recovery** | Guidance for resuming after mid-apply failures |

---

## How it works

```
Phase 0  → Cloud & blueprint identification (Azure RG or AWS tag)
Phase 1  → Prerequisites & MCP server setup
Phase 2  → All questions upfront — project config, environments, CI/CD, state backend, credentials
Phase 3  → Resource discovery (Azure: az resource list | AWS: resourcegroupstaggingapi + supplemental)
Phase 3.5→ Problem anticipation — quota checks, naming conflicts, AZ availability, permission gaps
Phase 4  → Terraform code generation → fmt → validate → plan locally
Phase 5  → CI/CD pipeline generation (ADO | GitHub Actions | CodePipeline)
Phase 6  → State backend setup (Azure SA | S3 + DynamoDB)
Phase 7  → Credentials setup (Azure SP | AWS IAM OIDC role or IAM user)
Phase 8  → Repo creation + push + environment setup + dry run
Phase 9  → Deletion safety (never deletes outside target scope without explicit confirmation)
```

---

## Cloud & CI/CD support

| Cloud | Status |
|-------|--------|
| Azure | Supported — resource group scanning |
| AWS | Supported — tag-based discovery |

| CI/CD Platform | Cloud | Status |
|---------------|-------|--------|
| Azure DevOps | Azure | Supported |
| GitHub Actions | Azure | Supported (Service Principal) |
| GitHub Actions | AWS | Supported (OIDC or static keys) |
| AWS CodePipeline + CodeBuild | AWS | Supported |

---

## File structure

```
tf-snap/
├── SKILL.md                        # Main orchestrator — 10-phase workflow + immutable rules
├── README.md                       # This file
├── CONTRIBUTING.md                 # How to add resource types, platforms, and clouds
├── CHANGELOG.md                    # Version history
├── aws/
│   ├── resource-mappings.md        # 80+ AWS types → Terraform registry + IAM permission matrix
│   ├── hcl-templates.md            # Style guide, static templates, 10 complex resource patterns
│   └── README.md                   # AWS-specific notes
├── azure/
│   ├── resource-mappings.md        # 91 Azure types → Terraform registry + permission matrix
│   └── hcl-templates.md            # Style guide, static templates, 12 complex resource patterns
├── azurepipelines/
│   ├── templates.md                # ADO YAML + automated environment/approval setup
│   └── debugging.md                # REST API patterns for logs, SC auth, common failures
├── githubactions/
│   └── templates.md                # GH Actions YAML for Azure and AWS (OIDC + static keys)
└── codepipeline/
    └── templates.md                # AWS CodePipeline + CodeBuild YAML + IAM + debugging
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
