# Azure DevOps Pipeline Templates

Templates for Azure DevOps pipelines. Replace `{placeholders}` with actual values.

> **Substitution rule**: `{prefix}` MUST be replaced with the project prefix in ALL environment names.
> Environment format: `tf-{stage}-{prefix}-{env}` → e.g. `tf-plan-myapp-dev`, `tf-apply-myapp-prod`.
> Never generate bare names like `tf-plan-dev` — they collide across projects in the same ADO project.

---

## .azurepipelines/terraform_apply.yml

```yaml
trigger: none   # run manually with approvals

variables:
  terraformVersion: '{terraform_version}'

parameters:
  - name: environment
    displayName: "Environment"
    type: string
    default: {first_env}
    values:
{env_list_yaml}

stages:
  - stage: Plan
    displayName: "Terraform Plan"
    jobs:
      - deployment: plan_job
        environment: tf-plan-{prefix}-${{ parameters.environment }}
{pool_block}
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - task: TerraformInstaller@1
                  inputs:
                    terraformVersion: $(terraformVersion)

                - task: AzureCLI@2
                  displayName: "Terraform Format Check"
                  inputs:
                    azureSubscription: "{service_connection_name}"
                    scriptType: bash
                    scriptLocation: inlineScript
                    addSpnToEnvironment: true
                    workingDirectory: $(Pipeline.Workspace)/s
                    inlineScript: |
                      terraform fmt -recursive -check

                - task: AzureCLI@2
                  displayName: "Terraform Init + Validate + Plan"
                  inputs:
                    azureSubscription: "{service_connection_name}"
                    scriptType: bash
                    scriptLocation: inlineScript
                    addSpnToEnvironment: true
                    workingDirectory: $(Pipeline.Workspace)/s
                    inlineScript: |
                      export ARM_CLIENT_ID=$servicePrincipalId
                      export ARM_CLIENT_SECRET=$servicePrincipalKey
                      export ARM_TENANT_ID=$tenantId
                      export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
                      terraform init -reconfigure -backend-config="tfbackend/${{ parameters.environment }}.tfbackend"
                      terraform validate
                      terraform plan -var-file="tfvars/${{ parameters.environment }}.tfvars" -out=tfplan

                - task: PublishPipelineArtifact@1
                  inputs:
                    targetPath: $(Pipeline.Workspace)/s/tfplan
                    artifact: tfplan

  - stage: Apply
    displayName: "Terraform Apply"
    dependsOn: Plan
    condition: succeeded()
    jobs:
      - deployment: apply_job
        environment: tf-apply-{prefix}-${{ parameters.environment }}   # approval gate here
{pool_block}
        strategy:
          runOnce:
            deploy:
              steps:
                - checkout: self

                - task: TerraformInstaller@1
                  inputs:
                    terraformVersion: $(terraformVersion)

                - task: DownloadPipelineArtifact@2
                  inputs:
                    buildType: current
                    artifactName: tfplan
                    targetPath: $(Pipeline.Workspace)/s

                - task: AzureCLI@2
                  displayName: "Terraform Apply"
                  inputs:
                    azureSubscription: "{service_connection_name}"
                    scriptType: bash
                    scriptLocation: inlineScript
                    addSpnToEnvironment: true
                    workingDirectory: $(Pipeline.Workspace)/s
                    inlineScript: |
                      export ARM_CLIENT_ID=$servicePrincipalId
                      export ARM_CLIENT_SECRET=$servicePrincipalKey
                      export ARM_TENANT_ID=$tenantId
                      export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
                      terraform init -reconfigure -backend-config="tfbackend/${{ parameters.environment }}.tfbackend"
                      terraform apply -auto-approve tfplan
```

## .azurepipelines/terraform_destroy.yml

Same structure as apply but:
- Plan stage displayName: `"Terraform Plan (for Destroy)"`
- Plan inline script uses `terraform plan -destroy -var-file=... -out=tfplan`
- Second stage name: `Destroy` with displayName `"Terraform Destroy"`
- Environment: `tf-destroy-{prefix}-${{ parameters.environment }}`
- Destroy inline script: `terraform apply -auto-approve tfplan` (reuses the saved destroy plan for consistency)

## Pool block (insert at `{pool_block}`)

**Self-hosted:**
```yaml
        pool:
          name: '{pool_name}'
```

**Hosted:**
```yaml
        pool:
          vmImage: 'ubuntu-latest'
```

## Environment list (insert at `{env_list_yaml}`)

```yaml
      - dev
      - staging
      - prod
```

## Service connection name

`sc-terraform-{project_name}`

## Pipeline rules
- `scriptType` MUST be `bash` — Ubuntu agents don't have PowerShell
- `terraform init` MUST include `-reconfigure` — fresh CI/CD workspace each run
- Plan artifact is published in Plan stage and downloaded in Apply/Destroy stage for cross-stage consistency

---

## Environment Setup (Automated — no UI clicks)

### Environment naming

| Environment Name | Purpose | Approval Gate |
|-----------------|---------|---------------|
| `tf-plan-{prefix}-{env}` | Plan stage | None |
| `tf-apply-{prefix}-{env}` | Apply stage | **Yes** for staging/prod, **No** for dev |
| `tf-destroy-{prefix}-{env}` | Destroy stage | None |

**Approval gates on apply only.** Plan and destroy do NOT get approval gates.

### Check before creating

```bash
TOKEN=$(az account get-access-token --resource "499b84ac-1321-427f-aa17-267ca6975798" --query accessToken -o tsv)

curl -s "https://dev.azure.com/{org}/{project}/_apis/pipelines/environments?api-version=7.1" \
  -H "Authorization: Bearer $TOKEN" | python3 -c "
import json, sys
for e in json.load(sys.stdin).get('value', []):
    print(f\"{e['id']:4d} | {e['name']}\")
"
```

### Step 1: Create environment

```bash
curl -s -X POST "https://dev.azure.com/{org}/{project}/_apis/pipelines/environments?api-version=7.1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "tf-apply-{prefix}-{env}", "description": "Terraform apply for {prefix} {env}"}'
```

### Step 2: Add approval check (staging/prod apply only)

```bash
# Get approver ADO user IDs (NOT Azure AD object IDs — see debugging.md ADO User ID Lookup)
curl -s -X POST "https://dev.azure.com/{org}/{project}/_apis/pipelines/checks/configurations?api-version=7.1-preview.1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "type": {"id": "8C6F20A7-A545-4486-9777-F762FAFE0D4D", "name": "Approval"},
    "settings": {
      "approvers": [
        {"id": "{approver_id}", "displayName": "{approver_name}", "uniqueName": "{approver_email}"}
      ],
      "executionOrder": "anyOrder",
      "minRequiredApprovers": 1,
      "instructions": "Review the Terraform plan before approving."
    },
    "resource": {"type": "environment", "id": "{env_id}"},
    "timeout": 43200
  }'
```

### Step 3: Grant pipeline permission to environment

Do this for ALL environments (plan, apply, destroy × all envs) for BOTH apply and destroy pipelines.

```bash
# Grant BOTH pipelines access to ALL environments in one loop
for env_id in {space-separated list of all env IDs}; do
  curl -s -X PATCH "https://dev.azure.com/{org}/{project}/_apis/pipelines/pipelinepermissions/environment/$env_id?api-version=7.1-preview.1" \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    -d '{"pipelines": [{"id": {apply_pipeline_id}, "authorized": true}, {"id": {destroy_pipeline_id}, "authorized": true}]}'
done
```

### Step 4: Grant pipeline permission to service connection (MANDATORY)

**This is required — new pipelines cannot use a service connection without explicit authorization.**
Without this step the pipeline will show "Permission needed" and hang before any stage starts.

```bash
# Get service connection ID
SC_ID=$(az devops service-endpoint list \
  --org {ado_org} --project {project} \
  --query "[?name=='sc-terraform-{project_name}'].id" -o tsv)

# Authorize BOTH pipelines to use the service connection
curl -s -X PATCH \
  "https://dev.azure.com/{org}/{project}/_apis/pipelines/pipelinepermissions/endpoint/$SC_ID?api-version=7.1-preview.1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pipelines": [{"id": {apply_pipeline_id}, "authorized": true}, {"id": {destroy_pipeline_id}, "authorized": true}]}'
```

**Always run Steps 3 and 4 immediately after pipeline creation** — before triggering any run.

---

## Dry Run Validation

After environment setup, trigger the apply pipeline for dev to validate end-to-end:

```bash
az pipelines run --name "Terraform Apply" \
  --parameters "environment=dev" \
  --org {ado_org} --project {project}

az pipelines runs show --id {run_id} --org {ado_org} --project {project}
```

The Plan stage should complete successfully. The Apply stage will wait for approval (if configured) — that's expected and confirms the approval gate works.

If the Plan stage fails: read logs using [debugging.md](debugging.md), fix the issue, push, re-run. Repeat until green.
