# GitHub Actions Pipeline Templates

Templates for GitHub Actions workflows for both Azure and AWS. Replace `{placeholders}` with actual values.

> **Substitution rule**: `{prefix}` MUST be replaced with the project prefix in ALL environment names.
> Environment format: `tf-{stage}-{prefix}-{env}` → e.g. `tf-plan-myapp-dev`, `tf-apply-myapp-prod`.
> Never generate bare names like `tf-plan-dev` — they collide across repos in the same org.

---

## PART A: Azure Workflows

---

## .github/workflows/terraform_apply.yml (Azure)

```yaml
name: "Terraform Apply"

on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment"
        required: true
        type: choice
        options:
{env_list_yaml}

env:
  TERRAFORM_VERSION: "{terraform_version}"

jobs:
  plan:
    name: "Terraform Plan"
    runs-on: ubuntu-latest
    environment: tf-plan-{prefix}-${{ github.event.inputs.environment }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TERRAFORM_VERSION }}

      - name: Terraform Format Check
        run: terraform fmt -recursive -check

      - name: Terraform Init
        run: terraform init -reconfigure -backend-config="tfbackend/${{ github.event.inputs.environment }}.tfbackend"
        env:
          ARM_CLIENT_ID:       ${{ secrets.ARM_CLIENT_ID }}
          ARM_CLIENT_SECRET:   ${{ secrets.ARM_CLIENT_SECRET }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
          ARM_TENANT_ID:       ${{ secrets.ARM_TENANT_ID }}

      - name: Terraform Validate
        run: terraform validate

      - name: Terraform Plan
        run: terraform plan -var-file="tfvars/${{ github.event.inputs.environment }}.tfvars" -out=tfplan
        env:
          ARM_CLIENT_ID:       ${{ secrets.ARM_CLIENT_ID }}
          ARM_CLIENT_SECRET:   ${{ secrets.ARM_CLIENT_SECRET }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
          ARM_TENANT_ID:       ${{ secrets.ARM_TENANT_ID }}

      - name: Upload Plan
        uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: tfplan

  apply:
    name: "Terraform Apply"
    needs: plan
    runs-on: ubuntu-latest
    environment: tf-apply-{prefix}-${{ github.event.inputs.environment }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TERRAFORM_VERSION }}

      - name: Download Plan
        uses: actions/download-artifact@v4
        with:
          name: tfplan

      - name: Terraform Init
        run: terraform init -reconfigure -backend-config="tfbackend/${{ github.event.inputs.environment }}.tfbackend"
        env:
          ARM_CLIENT_ID:       ${{ secrets.ARM_CLIENT_ID }}
          ARM_CLIENT_SECRET:   ${{ secrets.ARM_CLIENT_SECRET }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
          ARM_TENANT_ID:       ${{ secrets.ARM_TENANT_ID }}

      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
        env:
          ARM_CLIENT_ID:       ${{ secrets.ARM_CLIENT_ID }}
          ARM_CLIENT_SECRET:   ${{ secrets.ARM_CLIENT_SECRET }}
          ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}
          ARM_TENANT_ID:       ${{ secrets.ARM_TENANT_ID }}
```

## .github/workflows/terraform_destroy.yml (Azure)

Same structure as apply but:
- Name: `"Terraform Destroy"`
- Plan step: `terraform plan -destroy -var-file=... -out=tfplan`
- Second job name: `destroy` with environment `tf-destroy-{prefix}-${{ github.event.inputs.environment }}`
- Destroy step: `terraform apply -auto-approve tfplan`

---

## PART B: AWS Workflows

Two authentication methods are supported. OIDC is preferred.

---

## .github/workflows/terraform_apply.yml (AWS — OIDC)

```yaml
name: "Terraform Apply"

on:
  workflow_dispatch:
    inputs:
      environment:
        description: "Target environment"
        required: true
        type: choice
        options:
{env_list_yaml}

permissions:
  id-token: write   # Required for OIDC
  contents: read

env:
  TERRAFORM_VERSION: "{terraform_version}"
  AWS_REGION:        "{aws_region}"

jobs:
  plan:
    name: "Terraform Plan"
    runs-on: ubuntu-latest
    environment: tf-plan-{prefix}-${{ github.event.inputs.environment }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region:     ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TERRAFORM_VERSION }}

      - name: Terraform Format Check
        run: terraform fmt -recursive -check

      - name: Terraform Init
        run: terraform init -reconfigure -backend-config="tfbackend/${{ github.event.inputs.environment }}.tfbackend"

      - name: Terraform Validate
        run: terraform validate

      - name: Terraform Plan
        run: terraform plan -var-file="tfvars/${{ github.event.inputs.environment }}.tfvars" -out=tfplan

      - name: Upload Plan
        uses: actions/upload-artifact@v4
        with:
          name: tfplan
          path: tfplan
          retention-days: 1

  apply:
    name: "Terraform Apply"
    needs: plan
    runs-on: ubuntu-latest
    environment: tf-apply-{prefix}-${{ github.event.inputs.environment }}

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region:     ${{ env.AWS_REGION }}

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: ${{ env.TERRAFORM_VERSION }}

      - name: Download Plan
        uses: actions/download-artifact@v4
        with:
          name: tfplan

      - name: Terraform Init
        run: terraform init -reconfigure -backend-config="tfbackend/${{ github.event.inputs.environment }}.tfbackend"

      - name: Terraform Apply
        run: terraform apply -auto-approve tfplan
```

## .github/workflows/terraform_apply.yml (AWS — Static Access Keys)

Use this ONLY if OIDC is not possible. Replace the `Configure AWS Credentials` step:

```yaml
      - name: Configure AWS Credentials (Access Key)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id:     ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region:            ${{ env.AWS_REGION }}
```

The `permissions: id-token: write` block is NOT needed for static key auth.

## .github/workflows/terraform_destroy.yml (AWS)

Same structure as AWS apply but:
- Name: `"Terraform Destroy"`
- Plan step: `terraform plan -destroy -var-file=... -out=tfplan`
- Second job name: `destroy` with environment `tf-destroy-{prefix}-${{ github.event.inputs.environment }}`
- Destroy step: `terraform apply -auto-approve tfplan`
- Always keep the `Configure AWS Credentials` step (same as apply)

---

## Environment List (insert at `{env_list_yaml}`)

```yaml
          - dev
          - staging
          - prod
```

---

## Environment Setup (Automated — no UI clicks)

### Environment naming

| Environment Name | Purpose | Approval Gate |
|-----------------|---------|---------------|
| `tf-plan-{prefix}-{env}` | Plan stage | None |
| `tf-apply-{prefix}-{env}` | Apply stage | **Yes** for staging/prod, **No** for dev |
| `tf-destroy-{prefix}-{env}` | Destroy stage | None |

**Approval gates on apply only.** Plan and destroy do NOT get approval gates.

### Create environment

```bash
# Plan and destroy environments — no reviewers ever
gh api --method PUT /repos/{org}/{repo}/environments/tf-plan-{prefix}-{env}
gh api --method PUT /repos/{org}/{repo}/environments/tf-destroy-{prefix}-{env}

# Apply environment — reviewers for staging/prod
# First, look up GitHub user IDs for approvers
gh api /users/{approver_github_username} --jq '.id'

gh api --method PUT /repos/{org}/{repo}/environments/tf-apply-{prefix}-staging \
  --input - <<< '{"reviewers":[{"type":"User","id":{user_id}}], "prevent_self_review": true}'

gh api --method PUT /repos/{org}/{repo}/environments/tf-apply-{prefix}-prod \
  --input - <<< '{"reviewers":[{"type":"User","id":{user_id}}], "prevent_self_review": true}'

# Dev apply — no reviewers
gh api --method PUT /repos/{org}/{repo}/environments/tf-apply-{prefix}-dev
```

### Set repository secrets

**Azure:**
```bash
gh secret set ARM_CLIENT_ID       --body "{sp_app_id}"       --repo {org}/{repo}
gh secret set ARM_CLIENT_SECRET   --body "{sp_secret}"       --repo {org}/{repo}
gh secret set ARM_SUBSCRIPTION_ID --body "{subscription_id}" --repo {org}/{repo}
gh secret set ARM_TENANT_ID       --body "{tenant_id}"       --repo {org}/{repo}
```

**AWS — OIDC (recommended):**
```bash
gh secret set AWS_ROLE_ARN --body "arn:aws:iam::{account_id}:role/role-{prefix}-terraform-{env}" --repo {org}/{repo}
gh variable set AWS_REGION --body "{aws_region}" --repo {org}/{repo}
```

Note: `AWS_REGION` can be a variable (not a secret) — it's not sensitive.

**AWS — Static keys (if OIDC not possible):**
```bash
gh secret set AWS_ACCESS_KEY_ID     --body "{access_key_id}"     --repo {org}/{repo}
gh secret set AWS_SECRET_ACCESS_KEY --body "{secret_access_key}" --repo {org}/{repo}
gh variable set AWS_REGION          --body "{aws_region}"        --repo {org}/{repo}
```

### Dry Run Validation

After environment and secret setup, trigger the apply workflow for dev:

```bash
gh workflow run terraform_apply.yml \
  --ref main \
  --field environment=dev \
  --repo {org}/{repo}

# Monitor
gh run list --workflow=terraform_apply.yml --repo {org}/{repo}
gh run view {run_id} --repo {org}/{repo}

# View logs
gh run view {run_id} --log --repo {org}/{repo}
```

The Plan job should complete successfully. The Apply job will wait for approval (if configured) — that's expected and confirms the approval gate works.

---

## AWS OIDC Setup Reference

### When to set up OIDC

OIDC is set up in Phase 7 (Credentials) using the AWS CLI. The GitHub Actions workflow uses it automatically if `permissions: id-token: write` is set and `AWS_ROLE_ARN` secret is present.

### Verify OIDC is working

```bash
# After first successful workflow run, verify the role was assumed
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=AssumeRoleWithWebIdentity \
  --query 'Events[0].{time:EventTime, actor:Username}' \
  --output json
```

### Multiple environments with OIDC

If using separate IAM roles per environment (recommended for strong isolation):

```bash
# Create role for each env, adjust trust policy condition:
# "token.actions.githubusercontent.com:sub": "repo:{org}/{repo}:environment:tf-apply-{prefix}-prod"

gh secret set AWS_ROLE_ARN_DEV     --body "arn:aws:iam::{account}:role/role-{prefix}-terraform-dev"
gh secret set AWS_ROLE_ARN_STAGING --body "arn:aws:iam::{account}:role/role-{prefix}-terraform-staging"
gh secret set AWS_ROLE_ARN_PROD    --body "arn:aws:iam::{account}:role/role-{prefix}-terraform-prod"
```

Then in the workflow, use `secrets[format('AWS_ROLE_ARN_{0}', upper(github.event.inputs.environment))]` to dynamically select the role.

For simplicity with a single role, use `repo:{org}/{repo}:*` as the sub condition (allows any ref).

---

## Common Failures & Fixes

### Azure

| Failure | Fix |
|---------|-----|
| `AuthenticationFailed: ARM_CLIENT_ID` | Verify `ARM_CLIENT_ID` secret is set correctly |
| `403 on storage listKeys` | SP lacks Contributor on state storage RG (not just container) |
| `The subscription is not registered` | Register the resource provider: `az provider register` |

### AWS

| Failure | Fix |
|---------|-----|
| `Error: configuring Terraform AWS Provider: no valid credential sources` | OIDC not configured correctly — check `permissions: id-token: write` and role trust policy |
| `403 AccessDenied` on state S3 | IAM role missing S3 permissions on state bucket |
| `ConditionalCheckFailedException` on DynamoDB | State lock from previous run not released — delete lock item manually |
| `Error: Failed to assume role` | GitHub OIDC trust condition doesn't match repo/env name — verify `sub` condition in trust policy |
| `No OpenID Connect provider found` | Create OIDC provider: `aws iam create-open-id-connect-provider` |
| `Resource not accessible by integration` | `permissions: id-token: write` is missing from job or workflow |
