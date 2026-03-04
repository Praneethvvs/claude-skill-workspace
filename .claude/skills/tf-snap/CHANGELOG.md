# Changelog

All notable changes to tf-snap are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [2.0.3] - 2026-03-04

### Added
- **Per-project `CLAUDE.md` generation** (`SKILL.md` Phase 8, Step 8a) — tf-snap now generates a `CLAUDE.md` in the project root before the initial git commit. The file is auto-loaded by Claude Code when the project directory is open, providing full context for delete/amend sessions in future conversations without any manual briefing. Contains: project identity, all artifact IDs (SP, state account/container/key, repo), cloud-specific delete sequence (including `prevent_destroy` gotcha), add-resource naming rules, credential rotation commands, and immutable properties. Removed sections (Azure/AWS) are stripped based on cloud provider. A State Log table tracks all significant changes with date and notes.

---

## [2.0.2] - 2026-03-03

### Added
- **AWS Non-Idempotent Resource Registry** (`aws/resource-mappings.md`) — 8 categories of AWS resources that cannot be directly replicated: (1) globally unique S3 bucket names (with bucket policy ARN updates), (2) Elastic IP / NAT Gateway IPs that cannot be reserved from a POC, (3) AWS-assigned DNS names that change with the resource (ALB/NLB hash-based DNS, CloudFront `{id}.cloudfront.net`, API Gateway stage URL, EKS OIDC issuer URL, RDS/Aurora/ElastiCache/OpenSearch/MSK endpoints, ECR registry URI, Cognito user pool endpoint), (4) ACM certificates requiring DNS re-validation on every new issuance, (5) Route 53 hosted zones getting new nameservers on creation, (6) Secrets Manager soft-delete recovery window (7–30 days blocks name reuse), (7) KMS key ARN changes with per-key encryption implications, (8) immutable post-creation properties (DynamoDB hash_key/range_key, SQS FIFO `.fifo` name suffix, ECS task definition network_mode, Cognito user pool alias_attributes, RDS engine, EKS service_ipv4_cidr, OpenSearch engine_version, Kinesis stream mode)
- **Phase 3 AWS Discovery Step 6** (`SKILL.md`) — during AWS discovery, flag all non-idempotent resources and capture POC values (bucket names, IPs, DNS hostnames, OIDC URLs, endpoints, key ARNs) using targeted `aws` commands.
- **Phase 3.5: AWS Non-Idempotent Resource Resolution** (`SKILL.md`) — new mandatory sub-section mirroring the Azure resolution phase. Surfaces all flagged resources in a findings table (BLOCKER/WARNING/INFO), uses `AskUserQuestion` for BLOCKER name conflicts (S3, Secrets Manager) and soft-delete windows, auto-fixes EKS OIDC via Terraform data references (never hardcodes POC OIDC URL), adds `POST_APPLY_CHECKLIST.md` with DNS updates, connection string changes, IP allowlist updates, ACM validation steps, and architecture constraints. Embeds immutable properties as hardcoded HCL with `# IMMUTABLE` comments.

---

## [2.0.1] - 2026-03-02

### Added
- **Non-Idempotent Resource Registry** (`azure/resource-mappings.md`) — 6 categories of Azure resources that cannot be directly replicated: (1) globally unique names (storage, Key Vault, App Service, SQL, ACR, Service Bus, Event Hub, CosmosDB, Redis, API Management, ACS, ADF, OpenAI, Log Analytics, AKS dns_prefix), (2) IP addresses that cannot be reserved from POC, (3) Azure-assigned DNS names that change with the resource name, (4) domain verification/certificates requiring re-verification, (5) managed identity client IDs that are per-resource, (6) immutable post-creation properties (AKS network plugin, Storage account kind, CosmosDB kind, etc.)
- **Phase 3 Step 5** (`SKILL.md`) — during Azure discovery, flag all non-idempotent resources and capture POC values (IPs, DNS names, endpoints) using targeted `az` commands.
- **Phase 3.5: Azure Non-Idempotent Resource Resolution** (`SKILL.md`) — new mandatory sub-section between quota checks and AWS checks. Surfaces all flagged resources in a findings table (BLOCKER/WARNING/INFO), uses `AskUserQuestion` for BLOCKER name conflicts, auto-generates new names for globally-unique resources, adds `POST_APPLY_CHECKLIST.md` to every repo with all manual post-deploy steps (DNS updates, connection string changes, IP allowlist updates, domain re-verification), embeds immutable properties as hardcoded HCL with `# IMMUTABLE` comments.
- `POST_APPLY_CHECKLIST.md` file — generated in every repo root, listing all post-apply manual actions arising from non-idempotent resource changes.

---

## [2.0.0] - 2026-02-27

### Added
- **AWS support** — tag-based resource discovery using `resourcegroupstaggingapi` (equivalent to Azure resource groups). Provide a tag key/value to identify all POC resources.
- `aws/resource-mappings.md` — 80+ AWS resource type registry: ARN pattern → Terraform resource mapping, IAM permission matrix per resource type, quota check commands, region short codes, noise filter, sub-resource discovery table, cross-account reference detection
- `aws/hcl-templates.md` — AWS HCL style guide, static file templates (provider with `default_tags`, S3 backend, `aws_caller_identity`/`aws_region`/`aws_availability_zones` data sources, `locals.tf` with region_short map), 10 complex resource templates: VPC+subnets+IGW+NAT, EKS+OIDC+IAM, RDS+subnet/parameter group, Aurora cluster+instances, ALB+TG+listeners, Lambda+IAM+log group, ECS Fargate+task def+service, S3+versioning+encryption+lifecycle, CloudFront+OAC, API Gateway v2+Lambda
- `codepipeline/templates.md` — AWS CodePipeline + CodeBuild CI/CD: buildspec files (plan/apply/destroy), CodePipeline pipeline with Manual Approval gates, IAM roles for CodeBuild and CodePipeline, S3 artifact bucket, GitHub CodeStar connection, DynamoDB lock management, debugging guide for CloudWatch logs
- **Phase 3.5: Problem Anticipation** — new mandatory phase between discovery and code generation. Proactively scans: EC2 vCPU quotas, VPC limits, EIP limits, ALB subnet AZ requirements, S3 name global uniqueness, RDS/Aurora AZ requirements, IAM role limits, EKS version availability, CloudFront ACM cert region, soft-deleted Secrets Manager names, service availability in target region. Presents a risk table (BLOCKER / WARNING / OK) and blocks code generation until all BLOCKERs are resolved.
- **Phase 0: Cloud & Blueprint Identification** — new first phase. Detects cloud provider from arguments or asks explicitly. Branches all subsequent phases by cloud.
- **All Questions Upfront (Phase 2 overhaul)** — 6 explicit question batches covering all config for both clouds. No follow-up questions during execution. AWS-specific batches: tag key/value, region, account ID, IAM auth method (OIDC vs static keys).
- **GitHub Actions AWS workflows** — OIDC (recommended) and static key variants. Added to `githubactions/templates.md` as Part B.
- **AWS OIDC IAM role creation** in Phase 7 — creates GitHub OIDC provider if missing, creates IAM role with trust policy scoped to the project repo, attaches per-resource-type policies.
- **AWS state backend bootstrap** in Phase 6 — CLI commands to create S3 bucket (versioned, encrypted, public-access-blocked) and DynamoDB lock table before first Terraform run.
- AWS region short code mapping in `locals.tf` — `use1`, `use2`, `usw1`, `usw2`, `euw1`, `euc1`, `apse1`, `apne1`, `cac1`, etc.
- `codepipeline/` directory with `templates.md`

### Changed
- `SKILL.md` — major refactor. Phase 0 added (cloud selection), Phase 3.5 added (problem anticipation), all phases now cloud-branched. Phase 2 reorganized into 6 explicit batches. All immutable rules preserved.
- `githubactions/templates.md` — split into Part A (Azure) and Part B (AWS). AWS section includes OIDC and static key variants, environment setup, debugging.
- `aws/README.md` — updated from placeholder to full documentation.
- `README.md` — AWS status changed from "Planned" to "Supported". CodePipeline added to CI/CD table. Phase list updated to 10 phases.

---

## [1.1.0] - 2026-02-26

### Added
- `terraform fmt -recursive -check` and `terraform validate` added to local validation step and all pipeline Plan stages
- Azure OpenAI model deployments (`Microsoft.CognitiveServices/accounts/deployments` → `azurerm_cognitive_deployment`) added to Type Registry and Sub-resource Discovery table
- TPM quota check for Azure OpenAI deployments added to Permission & Quota Matrix
- `sensitive = true` enforcement for password/secret variables documented explicitly
- `prevent_destroy` lifecycle block guidance for production-critical resources
- `.terraform-version` file added to generated static files for tfenv/tofuenv compatibility
- `CONTRIBUTING.md` — guide for adding resource types, CI/CD platforms, and AWS support
- `CHANGELOG.md` — this file

### Fixed
- `.terraform.lock.hcl` was incorrectly listed as gitignored — it must be committed for reproducible builds
- Pipeline environment names were missing `{prefix}` — added explicit warning and example in SKILL.md and pipeline templates

### Changed
- Restructured skill files into subdirectories: `azure/`, `azurepipelines/`, `githubactions/`, `aws/`
- `pipeline-templates.md` split into `azurepipelines/templates.md` and `githubactions/templates.md`
- `pipeline-debugging.md` moved to `azurepipelines/debugging.md`

---

## [1.0.0] - 2026-01-15

### Added
- 91 Azure resource types mapped across 15 categories (Compute, Networking, Storage, Databases, Containers, Web, Key Vault, Communication, Messaging, Data, AI, Monitoring, DNS, Logic, API Management)
- 12 complex resource templates: AKS, App Gateway, Firewall, Bastion, VPN Gateway, Private Endpoint, VNet Peering, PostgreSQL Flexible, MySQL Flexible, Data Factory, API Management, Front Door Standard/Premium
- Three-tier resource handling: Type Registry → Complex Templates → Dynamic Generation
- Azure DevOps pipeline generation (plan/apply/destroy) with plan artifact handoff
- GitHub Actions pipeline generation (plan/apply/destroy)
- Automated ADO environment creation with approval gates via REST API (no UI clicks)
- Central remote state backend: shared Azure Storage account, per-project containers, per-environment keys
- Least-privilege service principal creation with per-resource-type role mapping
- Permission pre-flight with ABAC condition detection
- Quota checking before code generation (vCPUs, Public IPs, Key Vault soft-delete conflicts)
- Cross-RG reference detection with user choice (create similar / reference existing)
- Partial apply recovery guidance
- Sub-resource discovery (storage containers, VNet subnets, SQL databases, CosmosDB, Service Bus, Event Hubs, AKS node pools)
- Noise filter (VM extensions, Network Watchers, auto-created alerts)
- Naming conventions: `{type}-{prefix}-{region_short}-{env}` (automatic) or manual
- Mandatory tagging: environment, project_name, author, created_date
- `pipeline-debugging.md` with ADO REST API patterns for log reading, approval lookup, SC authorization
- AWS support placeholder (`aws/README.md`)
