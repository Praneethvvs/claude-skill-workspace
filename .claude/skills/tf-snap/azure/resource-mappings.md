# Azure → Terraform Type Registry

This file maps Azure resource types to Terraform resources. It contains NO HCL — for code patterns see [hcl-templates.md](hcl-templates.md).

## How to use this file

```
For each discovered Azure resource:
1. Find its Azure type in the TYPE REGISTRY below → get the TF resource name + category
2. Use the CATEGORY to determine which .tf file it belongs to (FILE GROUPING section)
3. Check the PERMISSION & QUOTA MATRIX for SP roles and quota checks
4. Go to hcl-templates.md for actual code generation
```

---

## Type Registry

Every row is one Azure resource type. The `Deep Template` column tells you whether to use a pre-built template from hcl-templates.md (YES) or generate HCL dynamically (no).

### Compute

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Compute/virtualMachines` | `azurerm_windows_virtual_machine` or `azurerm_linux_virtual_machine` | compute | no — detect OS from `storageProfile.imageReference` |
| `Microsoft.Compute/virtualMachineScaleSets` | `azurerm_windows_virtual_machine_scale_set` or `azurerm_linux_virtual_machine_scale_set` | compute | no |
| `Microsoft.Compute/disks` | `azurerm_managed_disk` | compute | no |
| `Microsoft.Compute/availabilitySets` | `azurerm_availability_set` | compute | no |
| `Microsoft.Compute/proximityPlacementGroups` | `azurerm_proximity_placement_group` | compute | no |

### Networking

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Network/virtualNetworks` | `azurerm_virtual_network` | networking | no |
| `Microsoft.Network/virtualNetworks/subnets` | `azurerm_subnet` | networking | no — no location attribute |
| `Microsoft.Network/networkSecurityGroups` | `azurerm_network_security_group` | networking | no |
| `Microsoft.Network/networkSecurityGroups/securityRules` | `azurerm_network_security_rule` | networking | no — no location attribute |
| `Microsoft.Network/publicIPAddresses` | `azurerm_public_ip` | networking | no |
| `Microsoft.Network/networkInterfaces` | `azurerm_network_interface` | networking | no |
| `Microsoft.Network/loadBalancers` | `azurerm_lb` | networking | no |
| `Microsoft.Network/routeTables` | `azurerm_route_table` | networking | no |
| `Microsoft.Network/natGateways` | `azurerm_nat_gateway` | networking | no |
| `Microsoft.Network/applicationSecurityGroups` | `azurerm_application_security_group` | networking | no |
| `Microsoft.Network/virtualNetworks/virtualNetworkPeerings` | `azurerm_virtual_network_peering` | networking | **YES** — bidirectional, cross-RG |
| `Microsoft.Network/applicationGateways` | `azurerm_application_gateway` | networking | **YES** — 6+ nested blocks, dedicated subnet |
| `Microsoft.Network/azureFirewalls` | `azurerm_firewall` | networking | **YES** — dedicated subnet, rule collections |
| `Microsoft.Network/firewallPolicies` | `azurerm_firewall_policy` | networking | no — pairs with Firewall template |
| `Microsoft.Network/bastionHosts` | `azurerm_bastion_host` | networking | **YES** — dedicated subnet, PIP |
| `Microsoft.Network/virtualNetworkGateways` | `azurerm_virtual_network_gateway` | networking | **YES** — dedicated GatewaySubnet |
| `Microsoft.Network/localNetworkGateways` | `azurerm_local_network_gateway` | networking | no |
| `Microsoft.Network/connections` | `azurerm_virtual_network_gateway_connection` | networking | no |
| `Microsoft.Network/privateEndpoints` | `azurerm_private_endpoint` | networking | **YES** — DNS zone group, private DNS zone |
| `Microsoft.Network/privateDnsZones` | `azurerm_private_dns_zone` | dns | no — no location attribute (global) |
| `Microsoft.Network/privateDnsZones/virtualNetworkLinks` | `azurerm_private_dns_zone_virtual_network_link` | dns | no |
| `Microsoft.Network/dnszones` | `azurerm_dns_zone` | dns | no |
| `Microsoft.Network/frontDoors` | `azurerm_frontdoor` | networking | no (classic, being deprecated) |
| `Microsoft.Cdn/profiles` (Front Door Standard/Premium) | `azurerm_cdn_frontdoor_profile` | networking | **YES** — 5+ linked resources |
| `Microsoft.Network/trafficManagerProfiles` | `azurerm_traffic_manager_profile` | networking | no |
| `Microsoft.Network/expressRouteCircuits` | `azurerm_express_route_circuit` | networking | no |

### Storage

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Storage/storageAccounts` | `azurerm_storage_account` | storage | no |
| (sub) `blobServices/containers` | `azurerm_storage_container` | storage | no — no location/RG attributes |
| (sub) `fileServices/shares` | `azurerm_storage_share` | storage | no — no location/RG attributes |
| (sub) `queueServices/queues` | `azurerm_storage_queue` | storage | no — no location/RG attributes |
| (sub) `tableServices/tables` | `azurerm_storage_table` | storage | no — no location/RG attributes |

### Databases

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Sql/servers` | `azurerm_mssql_server` | sql | no |
| `Microsoft.Sql/servers/databases` | `azurerm_mssql_database` | sql | no — no location attribute |
| `Microsoft.Sql/servers/elasticPools` | `azurerm_mssql_elasticpool` | sql | no |
| `Microsoft.Sql/servers/firewallRules` | `azurerm_mssql_firewall_rule` | sql | no |
| `Microsoft.DBforPostgreSQL/flexibleServers` | `azurerm_postgresql_flexible_server` | postgresql | **YES** — VNet integration, private DNS, delegated subnet |
| `Microsoft.DBforPostgreSQL/flexibleServers/databases` | `azurerm_postgresql_flexible_server_database` | postgresql | no — pairs with server template |
| `Microsoft.DBforMySQL/flexibleServers` | `azurerm_mysql_flexible_server` | mysql | **YES** — same pattern as PostgreSQL |
| `Microsoft.DBforMySQL/flexibleServers/databases` | `azurerm_mysql_flexible_server_database` | mysql | no |
| `Microsoft.DocumentDB/databaseAccounts` | `azurerm_cosmosdb_account` | cosmosdb | no |
| `Microsoft.DocumentDB/databaseAccounts/sqlDatabases` | `azurerm_cosmosdb_sql_database` | cosmosdb | no |
| `Microsoft.DocumentDB/databaseAccounts/sqlDatabases/containers` | `azurerm_cosmosdb_sql_container` | cosmosdb | no |
| `Microsoft.DocumentDB/databaseAccounts/mongodbDatabases` | `azurerm_cosmosdb_mongo_database` | cosmosdb | no |
| `Microsoft.Cache/Redis` | `azurerm_redis_cache` | cache | no |

### Containers & Kubernetes

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.ContainerService/managedClusters` | `azurerm_kubernetes_cluster` | kubernetes | **YES** — identity, network_profile, node pools |
| (additional node pools) | `azurerm_kubernetes_cluster_node_pool` | kubernetes | **YES** — pairs with AKS template |
| `Microsoft.ContainerRegistry/registries` | `azurerm_container_registry` | acr | no |
| `Microsoft.ContainerInstance/containerGroups` | `azurerm_container_group` | container | no |
| `Microsoft.App/managedEnvironments` | `azurerm_container_app_environment` | container_apps | no |
| `Microsoft.App/containerApps` | `azurerm_container_app` | container_apps | no |

### Web & Functions

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Web/serverFarms` | `azurerm_service_plan` | web | no |
| `Microsoft.Web/sites` (kind=app) | `azurerm_linux_web_app` or `azurerm_windows_web_app` | web | no — detect OS from plan |
| `Microsoft.Web/sites` (kind=functionapp) | `azurerm_linux_function_app` or `azurerm_windows_function_app` | function | no — detect OS from plan |
| `Microsoft.Web/staticSites` | `azurerm_static_web_app` | web | no |

### Key Vault & Identity

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.KeyVault/vaults` | `azurerm_key_vault` | keyvault | no |
| `Microsoft.ManagedIdentity/userAssignedIdentities` | `azurerm_user_assigned_identity` | identity | no |
| `Microsoft.Authorization/roleAssignments` | `azurerm_role_assignment` | identity | no — check ABAC first |

### Communication & Email

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Communication/communicationServices` | `azurerm_communication_service` | communication | no |
| `Microsoft.Communication/emailServices` | `azurerm_email_communication_service` | communication | no |
| `Microsoft.Communication/emailServices/domains` | `azurerm_email_communication_service_domain` | communication | no |
| (link) | `azurerm_communication_service_email_domain_association` | communication | no — always create when both ACS + email domain exist |

### Messaging

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.ServiceBus/namespaces` | `azurerm_servicebus_namespace` | messaging | no |
| `Microsoft.ServiceBus/namespaces/queues` | `azurerm_servicebus_queue` | messaging | no |
| `Microsoft.ServiceBus/namespaces/topics` | `azurerm_servicebus_topic` | messaging | no |
| `Microsoft.EventHub/namespaces` | `azurerm_eventhub_namespace` | messaging | no |
| `Microsoft.EventHub/namespaces/eventhubs` | `azurerm_eventhub` | messaging | no |
| `Microsoft.EventGrid/topics` | `azurerm_eventgrid_topic` | messaging | no |
| `Microsoft.SignalRService/signalR` | `azurerm_signalr_service` | messaging | no |

### Data & Analytics

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.DataFactory/factories` | `azurerm_data_factory` | data_factory | **YES** — linked services, integration runtimes |
| `Microsoft.Databricks/workspaces` | `azurerm_databricks_workspace` | databricks | no |
| `Microsoft.Synapse/workspaces` | `azurerm_synapse_workspace` | synapse | no |
| `Microsoft.StreamAnalytics/streamingjobs` | `azurerm_stream_analytics_job` | analytics | no |
| `Microsoft.Kusto/clusters` | `azurerm_kusto_cluster` | analytics | no |

### AI & Cognitive

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.CognitiveServices/accounts` | `azurerm_cognitive_account` | ai | no — detect `kind` from resource: `OpenAI`, `TextAnalytics`, `ComputerVision`, etc. |
| `Microsoft.CognitiveServices/accounts/deployments` | `azurerm_cognitive_deployment` | ai | no — sub-resource of OpenAI accounts only; discovered separately |
| `Microsoft.MachineLearningServices/workspaces` | `azurerm_machine_learning_workspace` | ai | no |
| `Microsoft.Search/searchServices` | `azurerm_search_service` | ai | no |

### Monitoring

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Insights/components` | `azurerm_application_insights` | monitoring | no |
| `Microsoft.OperationalInsights/workspaces` | `azurerm_log_analytics_workspace` | monitoring | no |
| `Microsoft.Insights/actionGroups` | `azurerm_monitor_action_group` | monitoring | no |

### Other

| Azure Type | TF Resource | Category | Deep Template |
|---|---|---|---|
| `Microsoft.Logic/workflows` | `azurerm_logic_app_workflow` | logic | no |
| `Microsoft.ApiManagement/service` | `azurerm_api_management` | apim | **YES** — VNet integration, complex blocks |

---

## File Grouping Rules

Resources are grouped by category into .tf files. **ALL resource files MUST be prefixed with `{prefix}_`.**

| Category | Filename Pattern | Grouping Logic |
|----------|-----------------|----------------|
| compute | `{prefix}_{role}.tf` | Group each VM/VMSS with its NIC/PIP/NSG. Derive role from VM name (e.g., `vm-web` → `{prefix}_web_server.tf`). If no role hint: `{prefix}_compute.tf` |
| networking (standalone) | `{prefix}_networking.tf` | VNet, subnets, NSGs, route tables when NOT tied to a specific VM |
| networking (gateway/firewall) | `{prefix}_firewall.tf`, `{prefix}_app_gateway.tf`, `{prefix}_vpn_gateway.tf`, `{prefix}_bastion.tf` | Each complex networking resource gets its own file |
| storage | `{prefix}_storage.tf` | All storage accounts + containers together |
| keyvault | `{prefix}_keyvault.tf` | Key Vault + paired managed identity + role assignment |
| identity (standalone) | `{prefix}_identity.tf` | Managed identities NOT paired with Key Vault |
| sql | `{prefix}_sql.tf` | SQL Server + databases + elastic pools + firewall rules |
| postgresql | `{prefix}_postgresql.tf` | PostgreSQL Flexible Server + databases + networking |
| mysql | `{prefix}_mysql.tf` | MySQL Flexible Server + databases + networking |
| cosmosdb | `{prefix}_cosmosdb.tf` | CosmosDB account + databases + containers |
| cache | `{prefix}_cache.tf` | Redis cache |
| kubernetes | `{prefix}_kubernetes.tf` | AKS cluster + node pools |
| acr | `{prefix}_acr.tf` | Container registry |
| container_apps | `{prefix}_container_apps.tf` | Container App Environment + Container Apps |
| web | `{prefix}_web.tf` | App Service Plan + Web Apps |
| function | `{prefix}_function_app.tf` | App Service Plan (consumption) + Function Apps |
| communication | `{prefix}_email_services.tf` | Communication Service + Email Service + Domain + Association |
| messaging | `{prefix}_messaging.tf` | Service Bus / Event Hub / Event Grid / SignalR |
| data_factory | `{prefix}_data_factory.tf` | Data Factory + linked services + integration runtimes |
| databricks | `{prefix}_databricks.tf` | Databricks workspace |
| synapse | `{prefix}_synapse.tf` | Synapse workspace |
| analytics | `{prefix}_analytics.tf` | Stream Analytics / Kusto |
| ai | `{prefix}_ai.tf` | Cognitive Services / ML Workspace / Search |
| monitoring | `{prefix}_monitoring.tf` | Application Insights + Log Analytics + Action Groups |
| dns | `{prefix}_dns.tf` | DNS zones + private DNS zones + VNet links |
| logic | `{prefix}_logic_app.tf` | Logic App workflows |
| apim | `{prefix}_apim.tf` | API Management |

### Merge rule

If a category has only 1-2 simple resources AND is NOT one of {compute, keyvault, kubernetes, sql, postgresql, mysql, data_factory, networking gateways}, merge into `main.tf` instead of creating a separate file.

### File header comments (MANDATORY)

Every resource file MUST start with:
```
# =============================================================================
# {PREFIX} {Description}
# Resources: {list of terraform resource types}
# Reason:    {why these resources are grouped together}
# =============================================================================
```

### Compute file naming

Derive meaningful names from VM resources:
- VM name contains `web` → `{prefix}_web_server.tf`
- VM name contains `api` → `{prefix}_api_server.tf`
- VM name contains `jumpbox` or `bastion` → `{prefix}_jumpbox.tf`
- VM name contains `worker` → `{prefix}_worker.tf`
- No hint → `{prefix}_compute.tf`
- Multiple VMs → each gets its own file with its NIC/PIP/NSG

### Resource ordering within files

Compute+networking: VNet → Subnet → NSG → Route Table → PIP → NIC → VM
Database: Server → Firewall Rules → Database
AKS: Cluster → Node Pools

---

## Sub-resource Discovery

After listing top-level resources, discover these sub-resources:

| Parent Type | Sub-resource | Discovery Command |
|------------|-------------|-------------------|
| Storage Account | Blob containers | `az storage container list --account-name {name} --auth-mode login` |
| Storage Account | File shares | `az storage share list --account-name {name} --auth-mode login` |
| VNet | Subnets | `az network vnet subnet list --vnet-name {name} -g {rg}` |
| SQL Server | Databases | `az sql db list --server {name} -g {rg}` |
| SQL Server | Firewall rules | `az sql server firewall-rule list --server {name} -g {rg}` |
| CosmosDB Account | SQL databases | `az cosmosdb sql database list --account-name {name} -g {rg}` |
| Service Bus | Queues/Topics | `az servicebus queue list --namespace-name {name} -g {rg}` |
| Event Hub Namespace | Event Hubs | `az eventhubs eventhub list --namespace-name {name} -g {rg}` |
| AKS | Node pools | `az aks nodepool list --cluster-name {name} -g {rg}` |
| Cognitive Services account (kind=OpenAI) | Model deployments | `az cognitiveservices account deployment list --name {name} -g {rg}` |
| Key Vault | Does NOT discover secrets/keys | Secrets are data, not infrastructure |

---

## Noise Filter

Skip these resource types during discovery — they are auto-managed or not infrastructure:

- `Microsoft.Compute/virtualMachines/extensions`
- `Microsoft.Network/networkWatchers`
- `Microsoft.AlertsManagement/smartDetectorAlertRules`
- `Microsoft.Insights/actiongroups` (auto-created)
- `Microsoft.Insights/webtests`
- `Microsoft.Portal/dashboards`
- `Microsoft.Security/*`
- `Microsoft.Advisor/*`

**Conditional noise**: These are normally filtered BUT should be kept if dependent resources exist:
| Type | Keep if... |
|------|-----------|
| `Microsoft.Insights/components` (Application Insights) | AKS, Function App, or Web App is present |
| `Microsoft.OperationalInsights/workspaces` (Log Analytics) | AKS, Application Insights, or Firewall is present |

---

## Non-Idempotent Resource Registry

These are Azure resources where the POC value **cannot be directly carried over** to a new environment. Detect these during Phase 3 discovery and surface them in Phase 3.5 for explicit user resolution before code generation.

**Rule**: Never silently reuse POC values for non-idempotent resources. Always prompt the user with the POC value, the conflict reason, and the resolution options.

### Category 1: Globally Unique Names

These names must be globally (or regionally) unique across all of Azure. A new resource CANNOT use the same name as the POC unless the POC resource is deleted first.

| Resource Type | TF Resource | Why Non-Idempotent | Scope of Uniqueness | Resolution |
|---|---|---|---|---|
| Storage Account | `azurerm_storage_account` | Part of `{name}.blob.core.windows.net` | Global | Auto-name: `st{prefix}{region}{env}` (no hyphens, ≤24 chars) |
| Key Vault | `azurerm_key_vault` | Part of `{name}.vault.azure.net`; soft-deleted names block reuse | Global | Auto-name: `kv-{prefix}-{region_short}-{env}`; also check soft-delete list |
| App Service / Web App | `azurerm_linux_web_app` / `azurerm_windows_web_app` | Becomes `{name}.azurewebsites.net` | Global | Auto-name: `app-{prefix}-{region_short}-{env}` |
| Function App | `azurerm_linux_function_app` / `azurerm_windows_function_app` | Becomes `{name}.azurewebsites.net` | Global | Auto-name: `func-{prefix}-{region_short}-{env}` |
| SQL Server (logical) | `azurerm_mssql_server` | Becomes `{name}.database.windows.net` | Global | Auto-name: `sql-{prefix}-{region_short}-{env}` |
| PostgreSQL Flexible Server | `azurerm_postgresql_flexible_server` | Becomes `{name}.postgres.database.azure.com` | Global | Auto-name: `psql-{prefix}-{region_short}-{env}` |
| MySQL Flexible Server | `azurerm_mysql_flexible_server` | Becomes `{name}.mysql.database.azure.com` | Global | Auto-name: `mysql-{prefix}-{region_short}-{env}` |
| Container Registry (ACR) | `azurerm_container_registry` | Becomes `{name}.azurecr.io`; alphanumeric only | Global | Auto-name: `cr{prefix}{region_short}{env}` (no hyphens) |
| Service Bus Namespace | `azurerm_servicebus_namespace` | Becomes `{name}.servicebus.windows.net` | Global | Auto-name: `sb-{prefix}-{region_short}-{env}` |
| Event Hub Namespace | `azurerm_eventhub_namespace` | Becomes `{name}.servicebus.windows.net` | Global | Auto-name: `evhns-{prefix}-{region_short}-{env}` |
| CosmosDB Account | `azurerm_cosmosdb_account` | Becomes `{name}.documents.azure.com` | Global | Auto-name: `cosmos-{prefix}-{region_short}-{env}` |
| Redis Cache | `azurerm_redis_cache` | Becomes `{name}.redis.cache.windows.net` | Global | Auto-name: `redis-{prefix}-{region_short}-{env}` |
| API Management | `azurerm_api_management` | Becomes `{name}.azure-api.net` | Global | Auto-name: `apim-{prefix}-{region_short}-{env}` |
| Communication Services | `azurerm_communication_service` | Endpoint globally unique | Global | Auto-name: `acs-{prefix}-{env}` (no region) |
| Email Service | `azurerm_email_communication_service` | Data-residency name unique | Global | Auto-name: `email-{prefix}-{env}` |
| Data Factory | `azurerm_data_factory` | Becomes `{name}.datafactory.azure.net` | Global | Auto-name: `adf-{prefix}-{region_short}-{env}` |
| Cognitive Services / OpenAI | `azurerm_cognitive_account` | Endpoint unique per kind+region | Regional | Auto-name: `oai-{prefix}-{region_short}-{env}` |
| Log Analytics Workspace | `azurerm_log_analytics_workspace` | Workspace name globally unique | Global | Auto-name: `log-{prefix}-{region_short}-{env}` |
| AKS cluster (dns_prefix) | `azurerm_kubernetes_cluster` | `dns_prefix` forms cluster FQDN | Regional | Auto-generate unique `dns_prefix`; don't reuse POC value |

### Category 2: IP Addresses (Cannot Be Reserved From POC)

The specific IP address used by the POC resource **will not transfer**. Azure dynamically assigns a new IP to every new Public IP resource. Any DNS records, firewall rules, allow-lists, or app configs pointing to the POC's IP must be updated after deployment.

| Resource | What Cannot Be Reused | User Impact | Prompt |
|---|---|---|---|
| Public IP address | The actual IP (`x.x.x.x`) | Firewall rules, DNS A records, app configs that whitelist the IP | "POC IP `{ip}` cannot be reserved. New environment will get a different IP. Any DNS A-records or IP allowlists pointing to `{ip}` will need updating after first apply." |
| Application Gateway PIP | Frontend IP | Same as above | Same prompt |
| Azure Firewall PIP | Outbound/inbound IP | Firewall allow-lists, NAT rules | "Firewall IP will change. External systems allowlisting `{ip}` must be updated." |
| Bastion Host PIP | N/A (management only) | None — no user-facing traffic | No prompt needed |
| NAT Gateway PIP | Outbound IP | External services that allowlist outbound IP | "NAT Gateway outbound IP `{ip}` will change. Any external service allow-lists must be updated." |
| Load Balancer frontend IP | Frontend IP | DNS, app clients | "Load Balancer IP will change. Update DNS and any clients pointing to `{ip}`." |

**Detection command:**
```bash
# Get all Public IPs in the RG with their actual IPs and associated resources
az network public-ip list --resource-group {rg_name} \
  --query "[].{name:name, ip:ipAddress, dns:dnsSettings.fqdn, association:ipConfiguration.id}" \
  -o table
```

### Category 3: Azure-Assigned DNS Names

Azure assigns default hostnames to certain resources. These hostnames are tied to the resource name and are globally unique. A new resource with a different name gets a different hostname.

| Resource | POC DNS Format | Impact | Prompt |
|---|---|---|---|
| App Service / Web App | `{name}.azurewebsites.net` | External links, CNAME records, OAuth redirect URIs, API base URLs | "POC uses `{poc_name}.azurewebsites.net`. New environment will use `{new_name}.azurewebsites.net`. Update any external references (CNAME, OAuth redirect URIs, API clients)." |
| Function App | `{name}.azurewebsites.net` | Same as Web App | Same as Web App |
| AKS cluster | `{dns_prefix}.{region}.azmk8s.io` | kubeconfig, any automation targeting this FQDN | "AKS FQDN will change from `{poc_fqdn}` to a new value. Update kubeconfig and any automation." |
| Storage account endpoints | `{name}.blob/table/queue/file.core.windows.net` | Connection strings in app configs | "Storage endpoints will change from `{poc_name}.blob.core.windows.net` to `{new_name}.blob.core.windows.net`. Update all connection strings and app configurations." |
| SQL Server FQDN | `{name}.database.windows.net` | DB connection strings | "SQL FQDN will change. Update all database connection strings." |
| PostgreSQL FQDN | `{name}.postgres.database.azure.com` | DB connection strings | Same |
| Redis FQDN | `{name}.redis.cache.windows.net` | Cache connection strings | Same |
| CosmosDB endpoint | `https://{name}.documents.azure.com:443/` | SDK connection strings | Same |
| Public IP DNS label | `{label}.{region}.cloudapp.azure.com` | DNS A records pointing to this label | "DNS label `{label}.{region}.cloudapp.azure.com` will not transfer. New PIP will get a different FQDN." |
| API Management gateway URL | `{name}.azure-api.net` | API clients | "API gateway URL will change. Update API clients." |

**Detection command:**
```bash
# Get App Service / Function App default hostname
az webapp list --resource-group {rg_name} --query "[].{name:name, defaultHostName:defaultHostName}" -o table

# Get Public IP DNS labels
az network public-ip list --resource-group {rg_name} --query "[?dnsSettings!=null].{name:name, fqdn:dnsSettings.fqdn}" -o table
```

### Category 4: Domain Verification & Certificates (Require Re-Verification)

These resources involve domain ownership verification or certificate issuance that must be repeated in the new environment. They cannot be cloned.

| Resource | Why Non-Idempotent | Action Required |
|---|---|---|
| Email Communication Service domain | Domain verification (TXT/CNAME records) must be re-done for each service instance | "Email domain `{domain}` must be re-verified in the new environment. After apply, add new TXT/CNAME records from the new email service to your DNS." |
| App Service custom domain binding | Domain ownership TXT record is tied to the App Service instance | "Custom domain `{domain}` binding must be re-verified. After apply, update TXT record for new App Service." |
| App Service managed certificate | Issued against the specific App Service instance | "Managed certificate will be reissued automatically but requires custom domain to be bound first." |
| Application Gateway SSL cert (user-uploaded) | Certificate is uploaded, not re-issued | "SSL certificate is uploaded to App Gateway. The same certificate file can be re-uploaded in the new environment — no re-issuance needed, but the cert must be available." |

### Category 5: Identity — New Object/Client IDs

Managed identities get a new object ID and client ID in each new environment. Any Entra ID app registrations, Key Vault access policies, or other systems that reference the POC identity's specific ID must be updated.

| Resource | What Changes | Impact | Prompt |
|---|---|---|---|
| User-Assigned Managed Identity | New `client_id` and `principal_id` | Key Vault access policies, `azurerm_role_assignment` that reference old client_id | "New managed identity will have a different client ID. Key Vault access policies and role assignments referencing `{poc_client_id}` will reference the new ID automatically via TF references — but verify no external systems (e.g., Entra ID app registrations) reference the old ID." |
| System-Assigned Identity (on VM/AKS) | New object ID per resource | Same as above | Same prompt |

### Category 6: Immutable Post-Creation Properties

These properties CANNOT be changed after the resource is created. If the new environment needs a different value, a new resource must be created (and the old one deleted). Document these prominently in the generated `.tf` file header.

| Resource | Immutable Property | Consequence if Wrong | Detection |
|---|---|---|---|
| Storage Account | `account_kind` (StorageV2, BlobStorage, etc.) | Must destroy and recreate | `az storage account show --name {name} --query kind` |
| Storage Account | `account_tier` (Standard vs Premium) | Must destroy and recreate | Same |
| Key Vault | `sku_name` (standard vs premium) | Must destroy and recreate | `az keyvault show --name {name} --query properties.sku.name` |
| AKS | `network_plugin` (azure vs kubenet) | Must destroy and recreate the cluster | `az aks show --name {name} -g {rg} --query networkProfile.networkPlugin` |
| AKS | `dns_service_ip` and `service_cidr` | Must destroy and recreate | Same |
| CosmosDB | `kind` (GlobalDocumentDB, MongoDB, Parse, etc.) | Must destroy and recreate | `az cosmosdb show --name {name} --query kind` |
| SQL Server | `version` | Must destroy and recreate | `az sql server show --name {name} --query version` |
| PostgreSQL / MySQL | `version` | Must destroy and recreate | Resource show |
| Event Hub Namespace | `sku` (Basic, Standard, Premium) | Must destroy and recreate | Resource show |
| Service Bus Namespace | `sku` (Basic, Standard, Premium) | Must destroy and recreate | Resource show |

**Read all immutable properties during discovery** and write them verbatim into the generated `variables.tf` with an inline comment: `# IMMUTABLE — cannot be changed after creation without destroy/recreate`.

---

## Permission & Quota Matrix

Check these BEFORE code generation. Present as a table to the user during permission pre-flight.

### SP Role Requirements (per resource type on target RG)

| Resource Type | SP Minimum Role | Quota Check | Common Blockers |
|---|---|---|---|
| VM (Windows/Linux) | `Virtual Machine Contributor` | vCPU family quota | vCPU limit, OS disk size |
| VMSS | `Virtual Machine Contributor` + `Network Contributor` | vCPU quota * instance count | Same as VM |
| VNet/Subnet/NSG/Route Table | `Network Contributor` | None | Overlapping address spaces |
| Public IP | `Network Contributor` | Public IP quota (default 20) | **Often at limit** |
| NIC | `Network Contributor` | None | None |
| Load Balancer | `Network Contributor` | None | SKU mismatch with PIP |
| Application Gateway | `Network Contributor` | None | Requires dedicated subnet |
| Firewall | `Network Contributor` | None | Requires AzureFirewallSubnet |
| Bastion | `Network Contributor` | None | Requires AzureBastionSubnet + PIP |
| VPN Gateway | `Network Contributor` | None | Requires GatewaySubnet |
| NAT Gateway | `Network Contributor` | Public IP quota (if PIP attached) | None |
| Private Endpoint | `Network Contributor` | None | Requires private DNS zone |
| Storage Account | `Storage Account Contributor` | 250 per subscription | Name globally unique, max 24 chars |
| Key Vault | `Key Vault Contributor` | None | **Soft-deleted name conflicts** |
| Key Vault role assignments | `User Access Administrator` (unrestricted) | None | **ABAC conditions block this** |
| Managed Identity | `Managed Identity Contributor` | None | None |
| Communication Service | `Contributor` | None | No specific role exists |
| Email Service | `Contributor` | None | None |
| App Service Plan | `Website Contributor` | None | SKU availability in region |
| App Service / Web App | `Website Contributor` | None | Name globally unique |
| Function App | `Website Contributor` | None | Requires storage account |
| SQL Server | `SQL Server Contributor` | None | Name globally unique |
| SQL Database | `SQL Server Contributor` | DTU/vCore quota | None |
| SQL Elastic Pool | `SQL Server Contributor` | DTU/vCore quota | None |
| PostgreSQL Flexible Server | `Contributor` | vCore quota | VNet delegation required for private access |
| MySQL Flexible Server | `Contributor` | vCore quota | VNet delegation required for private access |
| AKS | `Azure Kubernetes Service Contributor` + `Network Contributor` | vCPU quota for node pool | Requires identity (system or user-assigned) |
| ACR | `Contributor` | None | Name globally unique |
| CosmosDB | `Contributor` | None | Name globally unique |
| Redis | `Contributor` | None | SKU availability in region |
| Service Bus | `Contributor` | None | Name globally unique |
| Event Hub | `Contributor` | None | Name globally unique |
| Data Factory | `Data Factory Contributor` | None | Name globally unique |
| Databricks | `Contributor` | None | Requires managed RG |
| Cognitive Services (all kinds) | `Cognitive Services Contributor` | None | Some SKUs region-restricted |
| Azure OpenAI model deployments | `Cognitive Services Contributor` | TPM quota per model/region | Check quota: `az cognitiveservices usage list --location {region}` |
| DNS Zone | `DNS Zone Contributor` | None | None |
| Private DNS Zone | `Private DNS Zone Contributor` | None | None |
| Managed Disk | `Virtual Machine Contributor` | Disk quota | None |
| API Management | `API Management Service Contributor` | None | Deployment can take 30+ min |
| State Storage RG | `Contributor` (on state RG) | N/A | **SP needs listKeys for backend** |

### Quota Check Commands

```bash
# Public IPs
az network list-usages --location "{region}" --query "[?name.value=='PublicIPAddresses'].{name:name.localizedValue, used:currentValue, limit:limit}" -o table

# VM vCPUs — map VM size to family first:
# Standard_B1ms/B2ms/B4ms → standardBSFamily
# Standard_D2s_v3/D4s_v3 → standardDSv3Family
# Standard_D2s_v4/D4s_v4 → standardDSv4Family
# Standard_D2s_v5/D4s_v5 → standardDSv5Family
# Standard_E2s_v3/E4s_v3 → standardESv3Family
# Standard_E2s_v5/E4s_v5 → standardESv5Family
# Standard_F2s_v2/F4s_v2 → standardFSv2Family
# Standard_NC6s_v3 → standardNCSv3Family (GPU)
az vm list-usage --location "{region}" --query "[?contains(name.value, '{family}')].{name:name.localizedValue, used:currentValue, limit:limit}" -o table

# Storage accounts (250 limit per subscription)
az storage account list --subscription {sub_id} --query "length(@)"

# Soft-deleted Key Vaults
az keyvault list-deleted --query "[].{name:name, location:properties.location}" -o table
```

### ABAC Detection

```bash
# Check if current user has ABAC-restricted User Access Administrator
az role assignment list \
  --assignee $(az ad signed-in-user show --query id -o tsv) \
  --all \
  --query "[?roleDefinitionName=='User Access Administrator'].{scope:scope, condition:condition}" \
  -o json

# If condition is non-null → RESTRICTED
# Impact: Cannot create azurerm_role_assignment in Terraform
# Action: Document role assignments as manual steps in file header
```

---

## Unmapped Type Resolution

If an Azure resource type is NOT in the Type Registry above:

**Step 1: Derive TF resource name**
Most Azure types follow a predictable pattern:
- `Microsoft.{Provider}/{ResourceType}` → `azurerm_{resource_type_snake_case}`
- Example: `Microsoft.DataFactory/factories` → `azurerm_data_factory`
- Example: `Microsoft.Network/bastionHosts` → `azurerm_bastion_host`

**Step 2: Verify the TF resource exists**
```bash
# Check if terraform knows about this resource
terraform providers schema -json | python3 -c "
import json, sys
schema = json.load(sys.stdin)
resources = schema['provider_schemas']['registry.terraform.io/hashicorp/azurerm']['resource_schemas']
target = '{derived_tf_type}'
if target in resources:
    attrs = resources[target]['block']['attributes']
    print(f'Found {target} with {len(attrs)} attributes')
    for name, attr in sorted(attrs.items()):
        req = 'REQUIRED' if attr.get('required') else 'optional'
        print(f'  {name}: {attr.get(\"type\", \"complex\")} ({req})')
else:
    print(f'{target} NOT FOUND in provider')
"
```

**Step 3: If TF resource does NOT exist**
Add to `unmapped_resources.tf`:
```hcl
# Resource: {name}
# Type:     {azure_type}
# Location: {location}
# Status:   No Terraform azurerm resource exists for this type
```

**Step 4: If TF resource exists but is not in the registry**
Use dynamic generation (see hcl-templates.md "Dynamic Generation" section) to generate the HCL. Then add the type to this registry for future runs.
