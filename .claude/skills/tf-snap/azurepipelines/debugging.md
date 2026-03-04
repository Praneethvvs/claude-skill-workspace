# Pipeline Debugging Guide

Cached patterns for monitoring and debugging Azure DevOps pipeline runs. Use these instead of figuring them out each time.

---

## Authentication

All ADO REST API calls need a Bearer token scoped to the ADO resource:
```bash
TOKEN=$(az account get-access-token --resource "499b84ac-1321-427f-aa17-267ca6975798" --query accessToken -o tsv)
```

---

## Triggering Pipeline Runs

```bash
# By pipeline ID (preferred — avoids name ambiguity)
az pipelines run --id {pipeline_id} --parameters "environment=dev" --org {ado_org} --project {project} --query "{id:id}" -o json

# By pipeline name
az pipelines run --name "Terraform Apply" --parameters "environment=dev" --org {ado_org} --project {project}
```

---

## Monitoring Pipeline Status

### Quick status check
```bash
az pipelines runs show --id {run_id} --org {ado_org} --project {project} --query "{id:id, status:status, result:result}" -o json
```
- `status`: `notStarted`, `inProgress`, `completed`
- `result`: `succeeded`, `failed`, `canceled` (only set when `status=completed`)

### Detailed timeline (stage/job/task breakdown)
```bash
curl -s "https://dev.azure.com/{org}/{project}/_apis/build/builds/{run_id}/timeline?api-version=7.1" \
  -H "Authorization: Bearer $TOKEN" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for r in data.get('records', []):
    if r.get('type') in ['Stage', 'Job', 'Task']:
        state = r.get('state', '')
        result = r.get('result') or ''
        name = r.get('name', '')
        log_id = r.get('log', {}).get('id', '') if r.get('log') else ''
        print(f'{r[\"type\"]:6s} | {state:12s} | {result:12s} | {name} (log:{log_id})')
"
```

### Reading task logs
```bash
# Get log ID from timeline output above, then:
curl -s "https://dev.azure.com/{org}/{project}/_apis/build/builds/{run_id}/logs/{log_id}?api-version=7.1" \
  -H "Authorization: Bearer $TOKEN" | tail -40
```

---

## Service Connection Management

### Authorize SC for pipeline (first-run requirement)
```bash
# Get SC ID
SC_ID=$(az devops service-endpoint list --org {ado_org} --project {project} --query "[?name=='{sc_name}'].id" -o tsv)

# Authorize for specific pipeline
curl -s -X PATCH "https://dev.azure.com/{org}/{project}/_apis/pipelines/pipelinepermissions/endpoint/$SC_ID?api-version=7.1-preview.1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pipelines": [{"id": {pipeline_id}, "authorized": true}]}'
```

### Grant SC to all pipelines at once
```bash
curl -s -X PATCH "https://dev.azure.com/{org}/{project}/_apis/pipelines/pipelinepermissions/endpoint/$SC_ID?api-version=7.1-preview.1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"allPipelines": {"authorized": true}}'
```

---

## Environment Permissions

### Grant pipeline access to environment
```bash
curl -s -X PATCH "https://dev.azure.com/{org}/{project}/_apis/pipelines/pipelinepermissions/environment/{env_id}?api-version=7.1-preview.1" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pipelines": [{"id": {pipeline_id}, "authorized": true}]}'
```

---

## ADO User ID Lookup (for approval gates)

**Important**: ADO approval APIs need ADO user entitlement IDs, NOT Azure AD object IDs.

```bash
# Look up ADO user ID by email
curl -s "https://vsaex.dev.azure.com/{org}/_apis/userentitlements?api-version=7.1-preview.3&\$filter=name eq '{user_email}'" \
  -H "Authorization: Bearer $TOKEN" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for m in data.get('members', []):
    print(f\"ID: {m['id']}, Name: {m['user']['displayName']}, Email: {m['user']['mailAddress']}\")
"
```

---

## Common Pipeline Failures & Fixes

### 1. Pipeline stuck at `notStarted`
**Cause**: Service connection not authorized for the pipeline.
**Fix**: Authorize SC for the pipeline (see above).

### 2. 403 on storage account `listKeys`
**Cause**: SP lacks permission to list storage account keys on the state storage.
**Fix**: Grant SP `Contributor` on the state storage **resource group** (not just the container).
```bash
az role assignment create --assignee {sp_app_id} --role "Contributor" --scope "/subscriptions/{sub_id}/resourceGroups/{state_rg}"
```
**DO NOT**: Add `use_azuread_auth=true` to backend config or export ARM_* env vars in the pipeline.

### 3. 403 on resource creation
**Cause**: SP lacks permission on target RG.
**Fix**: Check what role is missing and assign it.
```bash
az role assignment create --assignee {sp_app_id} --role "{role}" --scope "/subscriptions/{sub_id}/resourceGroups/{target_rg}"
```

### 4. Quota exceeded (PublicIPCountLimitReached, vCPU limit, etc.)
**Cause**: Subscription quota hit for the resource type.
**Fix**: NEVER request quota increase. Present options to user:
- Downsize (e.g. B2ms → B1ms for vCPU)
- Remove resource (e.g. skip public IP, VM is private-only)
- Different region
- User requests quota increase themselves

### 5. ABAC blocking role assignment
**Cause**: User has restricted User Access Administrator with ABAC conditions.
**Fix**: Remove `azurerm_role_assignment` from Terraform code. Document as manual step in file header:
```hcl
# MANUAL STEP: Assign "{role}" to {identity}.
# SP lacks unrestricted User Access Administrator due to ABAC conditions.
# Run after apply:
#   az role assignment create --assignee $(terraform output -raw {identity_output}) \
#     --role "{role}" --scope $(terraform output -raw {resource_output})
```

### 6. Key Vault name conflict (soft-deleted vault)
**Cause**: A soft-deleted Key Vault with the same name exists.
**Fix**: Either purge the deleted vault or use a different name.
```bash
az keyvault purge --name {kv_name} --location {region}
```

### 7. Terraform init fails with backend error
**Cause**: State container doesn't exist, or SP can't access it.
**Fix**: Verify container exists and SP has Contributor on state RG.
```bash
az storage container list --account-name {state_account} --auth-mode login --query "[?name=='{container}']" -o table
```

### 8. Environment approval waiting unexpectedly
**Cause**: Dev apply environment has an approval gate (it shouldn't).
**Fix**: This is expected for staging/prod. For dev, verify no approval check exists on `tf-apply-dev`.

---

## Polling Pattern

When waiting for pipeline completion, use progressive polling:
```bash
# Initial wait (pipeline needs ~30s to start)
sleep 30

# Then poll every 30-60s
while true; do
    RESULT=$(az pipelines runs show --id {run_id} --org {ado_org} --project {project} --query "result" -o tsv)
    if [ "$RESULT" != "None" ] && [ -n "$RESULT" ]; then
        echo "Pipeline finished: $RESULT"
        break
    fi
    sleep 30
done
```

For Plan-only validation: check the Plan **stage** result, not the overall run (run stays `inProgress` if Apply stage is waiting for approval).
