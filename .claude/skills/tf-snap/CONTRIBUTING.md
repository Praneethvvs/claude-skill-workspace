# Contributing to tf-snap

Thank you for improving tf-snap. This guide covers how to contribute new resource types, CI/CD platforms, and cloud providers.

---

## How the skill is structured

```
tf-snap/
├── SKILL.md                    # Main orchestrator — do not modify lightly
├── azure/
│   ├── resource-mappings.md    # Add new Azure resource types here
│   └── hcl-templates.md        # Add new complex templates here
├── azurepipelines/
│   ├── templates.md            # ADO pipeline YAML
│   └── debugging.md            # ADO failure patterns
├── githubactions/
│   └── templates.md            # GH Actions YAML
└── aws/
    └── README.md               # AWS roadmap
```

---

## Adding a new Azure resource type

### Step 1: Add to the Type Registry (`azure/resource-mappings.md`)

Find the correct category table and add a row:

```markdown
| `Microsoft.{Provider}/{Type}` | `azurerm_{tf_resource}` | {category} | no |
```

Rules:
- `Deep Template` = **YES** only if the resource requires more than 3 nested blocks OR has mandatory cross-resource dependencies (e.g. dedicated subnet, paired DNS zone)
- `Deep Template` = **no** for everything else — dynamic generation handles it
- Follow alphabetical order within each category table

### Step 2: Add to File Grouping (`azure/resource-mappings.md`)

If you created a new category, add a row to the File Grouping table:

```markdown
| {category} | `{prefix}_{name}.tf` | {grouping logic} |
```

### Step 3: Add to Permission & Quota Matrix (`azure/resource-mappings.md`)

Add the SP minimum role and any quota checks:

```markdown
| {Resource Type} | `{Role Name}` | {quota check or None} | {common blockers} |
```

### Step 4: Add a complex template if needed (`azure/hcl-templates.md`)

If `Deep Template = YES`, add a new template to Section 3. Follow the existing template format:
- Read-from-POC block: which `az` commands to run and which properties to extract
- HCL block: complete, runnable resource definition with variables
- Pairing note: any resources that must be created alongside it

### Step 5: Test

The only test is `terraform plan` passing with the generated code. Run it locally against a real Azure subscription before submitting.

---

## Adding a new CI/CD platform

1. Create `{platform}/templates.md` — pipeline YAML + environment/approval setup
2. Add a row to the platform table in `SKILL.md` Phase 5
3. Follow the same patterns as `azurepipelines/templates.md`:
   - Manual trigger only (`trigger: none` or `workflow_dispatch`)
   - Environment naming: `tf-{stage}-{prefix}-{env}`
   - Approval gates on apply only (not plan or destroy)
   - Plan artifact published in plan stage, downloaded in apply/destroy stage
   - `terraform fmt -recursive -check` + `terraform validate` before `terraform plan`

---

## Adding AWS support

Create these files:
- `aws/resource-mappings.md` — AWS type → `hashicorp/aws` provider resource mapping
- `aws/hcl-templates.md` — HCL patterns for complex AWS resources (VPC, EKS, RDS)

Then update `SKILL.md`:
- Phase 1: Add `aws-api` MCP server detection
- Phase 2: Add cloud provider selection question (Azure / AWS)
- Phase 3: Branch on cloud provider for resource discovery commands
- Phase 4: Branch on cloud provider for resource-mappings.md and hcl-templates.md reference
- Phase 6: Replace Azure storage backend with S3 + DynamoDB lock table
- Phase 7: Replace SP creation with IAM role/user creation

Key AWS equivalents to document in `aws/resource-mappings.md`:
- Resource Group → no direct equivalent (use tags + account-level grouping)
- Storage account (state) → S3 bucket + DynamoDB table for locking
- Service Principal → IAM role (OIDC) or IAM user + access key
- Service Connection → GitHub OIDC or CodePipeline role

---

## Updating the SKILL.md orchestrator

SKILL.md changes require the most care. Rules:
- **Never change the phase numbering** — external docs and team wikis reference phases by number
- **Never remove an immutable rule** (Section: "Immutable rules") — these exist because someone hit a real failure
- **Prefer adding** over modifying existing rules
- If a phase changes significantly, add a note at the top of that phase: `> Changed in vX.Y.Z: ...`

---

## Pull request checklist

- [ ] New resource type tested with `terraform plan` (no errors)
- [ ] `resource-mappings.md` Type Registry row added
- [ ] `resource-mappings.md` Permission & Quota Matrix row added
- [ ] File Grouping table updated (if new category)
- [ ] Complex template added to `hcl-templates.md` (if `Deep Template = YES`)
- [ ] `CHANGELOG.md` updated under `[Unreleased]`
- [ ] No hardcoded org/subscription/tenant values anywhere in skill files

---

## Coding style

- All Terraform attributes aligned with `=` signs padded (see `azure/hcl-templates.md` Style Guide)
- All `{placeholders}` in templates use single curly braces
- All YAML pipeline placeholders use `{placeholder}` (not `{{}}` — those are for actual Terraform/GH expressions)
- File headers are mandatory on all resource `.tf` files
