# HCL Templates & Code Generation Guide

This file has three sections:
1. **Style Guide** — formatting rules for ALL generated HCL
2. **Static File Templates** — files every project gets (provider.tf, backend.tf, etc.)
3. **Complex Resource Templates** — pre-built patterns for resources that WILL fail dynamic generation
4. **Dynamic Generation** — how to generate HCL for everything NOT in the complex list

---

## Section 1: Style Guide

Follow these rules for ALL generated Terraform code.

### Attribute alignment
Pad attribute values with spaces so `=` signs align within a resource block:
```hcl
resource "azurerm_storage_account" "example" {
  name                     = var.example_storage_account_name
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  tags = local.common_tags
}
```

### Variable attribute order
`type` → `description` → `default` → `sensitive` → `validation`

### Section headers in variables.tf and tfvars
28-hash borders. 2 blank lines between sections:
```hcl
############################
# AZURE CORE
############################

variable "azure_subscription_id" {
  type        = string
  description = "Azure subscription ID"
}


############################
# STORAGE ACCOUNT
############################
```

### Resource separation
- Blank line between resources
- Blank line before nested blocks within a resource
- `tags = local.common_tags` as last attribute (before closing brace), separated by blank line

### Naming conventions
- **Variable names**: `{prefix}_{resource_short}_{property}` (e.g., `taxpred_vm_name`)
- **TF local names**: `{prefix}_{resource_short}` (e.g., `taxpred_vm`)
- **All resources get**: `resource_group_name = azurerm_resource_group.rg.name`
- **Most resources get**: `location = azurerm_resource_group.rg.location`
- **Exceptions** (NO location): subnet, storage_container, storage_share, storage_queue, storage_table, role_assignment, mssql_database, email_communication_service_domain, communication_service_email_domain_association, private_dns_zone (uses `"global"` concept)

### tfvars naming modes

**Automatic (recommended)** — generate names using convention:
- Standard resources: `{type}-{prefix}-{region_short}-{env}`
- Storage accounts (no hyphens, max 24 chars): `st{prefix}{region_short}{env}`
- Resource group (no region): `rg-{prefix}-{env}`
- Communication/email services (no region): `acs-{prefix}-{env}`, `ecs-{prefix}-{env}`

**Region short codes**: `Central US`→`cus`, `East US`→`eus`, `East US 2`→`eus2`, `West US`→`wus`, `West US 2`→`wus2`, `North Europe`→`neu`, `West Europe`→`weu`

**Manual** — dev env uses POC values, other envs get `# TODO: Set {env} value`

---

## Section 2: Static File Templates

These files are generated for EVERY project. Replace `{placeholders}` with actual values.

### versions.tf
```hcl
terraform {
  required_version = ">= {terraform_version}"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> {azurerm_major}.0"
    }
  }
}
```
**Version detection**: Check `terraform version -json` for local version. Ask user if they have preferences during Phase 2.

### provider.tf
```hcl
provider "azurerm" {
  features {
    key_vault {
      purge_soft_delete_on_destroy = false
    }
  }
  subscription_id = var.azure_subscription_id
}
```
Only include the `key_vault` block if Key Vault is present in discovered resources.

### backend.tf
```hcl
terraform {
   backend "azurerm" {
}
}
```
3-space indent on `backend`, empty body. Configuration via `.tfbackend` files.

### main.tf
```hcl
resource "azurerm_resource_group" "rg" {
  name     = var.{prefix}_resource_group_name
  location = var.location

  tags = local.common_tags
}
```
Terraform owns the RG lifecycle — no pre-flight manual creation needed. The SP needs Contributor at subscription scope to create the RG.

If Key Vault is present, also add:
```hcl
data "azurerm_client_config" "current" {}
```
If resources are small enough to merge (see merge rule in resource-mappings.md), append them after the RG resource.

### variables.tf
Always starts with AZURE CORE + TAGS sections:
```hcl
############################
# AZURE CORE
############################

variable "{prefix}_resource_group_name" {
  type        = string
  description = "Name of the resource group (managed by Terraform)"
}

variable "location" {
  type        = string
  description = "Azure region for all resources"
  default     = "centralus"
}


############################
# TAGS
############################

variable "environment" {
  type        = string
  description = "Environment name (dev, staging, prod)"
}

variable "project_name" {
  type        = string
  description = "Project name for tagging"
}

variable "author" {
  type        = string
  description = "Author email for tagging"
}

variable "created_date" {
  type        = string
  description = "Resource creation date for tagging"
}
```
Then add per-resource variable sections (one section per category).

### locals.tf
```hcl
locals {
  common_tags = {
    environment  = var.environment
    project_name = var.project_name
    author       = var.author
    created_date = var.created_date
  }
}
```
All resources that support tags use: `tags = local.common_tags`

### outputs.tf
```hcl
output "{prefix}_{resource_short}_id" {
  value       = azurerm_{type}.{prefix}_{resource_short}.id
  description = "ID of {resource description}"
}
```
One output per top-level resource (not sub-resources like containers/databases).

### tfbackend/{env}.tfbackend
```
resource_group_name  = "{central_state_rg}"
storage_account_name = "{central_state_sa}"
container_name       = "{prefix}-tfstate"
key                  = "{prefix}-{env}.tfstate"
subscription_id      = "{subscription_id}"
```

### tfvars/{env}.tfvars
Same section headers as variables.tf. All string values in double quotes. Tag values populated for every environment:
```hcl
############################
# TAGS
############################

environment  = "{env}"
project_name = "{project_name}"
author       = "{author_email}"
created_date = "{YYYY-MM-DD}"
```

### .gitignore
```
# Terraform working directory — never commit
.terraform/

# Crash logs
crash.log
crash.*.log

# Override files (local dev only)
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# tfplan files (contain sensitive data — only transfer via pipeline artifacts)
*.tfplan
```

**DO commit:**
- `.terraform.lock.hcl` — pins provider checksums for reproducible builds. Team members and CI use the same provider binary. Run `terraform providers lock` to update it.
- `tfbackend/` — backend config files are NOT secrets; pipelines need them.

**DO NOT commit:**
- `*.tfvars` files containing real secrets (passwords, keys). Use Key Vault references or pipeline variable groups instead.
- `.terraform/` — local provider cache, platform-specific binaries.

### .terraform-version
```
{terraform_version}
```
This file enables [tfenv](https://github.com/tfutils/tfenv) and [tofuenv](https://github.com/tofuwork/tofuenv) to auto-select the correct Terraform version. Value must match the lower bound in `versions.tf` `required_version`.

### Sensitive variables

Any variable holding a password, secret, key, or token MUST declare `sensitive = true`:

```hcl
variable "{prefix}_vm_admin_password" {
  type        = string
  description = "Administrator password for the VM"
  sensitive   = true
}

variable "{prefix}_sql_admin_password" {
  type        = string
  description = "Administrator password for the SQL server"
  sensitive   = true
}
```

Sensitive outputs must also be marked:
```hcl
output "{prefix}_connection_string" {
  value     = "..."
  sensitive = true
}
```

### Lifecycle blocks for production-critical resources

Add `prevent_destroy = true` to resources that would cause data loss or major downtime if accidentally destroyed. Typical candidates: databases, storage accounts holding data, Key Vaults.

```hcl
resource "azurerm_mssql_server" "{prefix}_sql" {
  # ...

  lifecycle {
    prevent_destroy = true
  }
}

resource "azurerm_storage_account" "{prefix}_storage" {
  # ...

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [tags["created_date"]]   # prevent drift on date tag
  }
}
```

**When to add `prevent_destroy`:**
- Production databases (SQL, PostgreSQL, MySQL, CosmosDB)
- Storage accounts holding application data
- Key Vaults (soft-delete provides some protection, but belt-and-suspenders)

**When NOT to add it:**
- Dev/staging resources that need to be torn down regularly
- Networking resources (VNet, NSG) — these rarely hold irreplaceable data

---

## Section 3: Complex Resource Templates

### What is a "complex resource"?

**This is a concrete list, NOT a set of criteria.** If a TF resource is on this list, use the template below. If it's NOT on this list, use dynamic generation (Section 4).

**COMPLEX RESOURCES LIST:**
1. `azurerm_kubernetes_cluster` + `azurerm_kubernetes_cluster_node_pool`
2. `azurerm_virtual_network_peering`
3. `azurerm_application_gateway`
4. `azurerm_private_endpoint` (+ `azurerm_private_dns_zone` + `azurerm_private_dns_zone_virtual_network_link`)
5. `azurerm_firewall`
6. `azurerm_bastion_host`
7. `azurerm_virtual_network_gateway`
8. `azurerm_postgresql_flexible_server` (when using private access)
9. `azurerm_mysql_flexible_server` (when using private access)
10. `azurerm_data_factory` (when linked services exist)
11. `azurerm_api_management`
12. `azurerm_cdn_frontdoor_profile` (Front Door Standard/Premium)

**Everything else uses dynamic generation (Section 4).**

---

### Template 1: AKS (azurerm_kubernetes_cluster)

**File**: `{prefix}_kubernetes.tf`

**Read from POC** (via `az aks show -n {name} -g {rg}`):
- `identity.type` → system-assigned or user-assigned
- `networkProfile.networkPlugin` → azure, kubenet, or none
- `networkProfile.networkPolicy` → azure, calico, or none
- `agentPoolProfiles[]` → node pool configs (vmSize, count, vnetSubnetId)
- `addonProfiles` → monitoring, policy, etc.
- `kubernetesVersion`

```hcl
# =============================================================================
# {PREFIX} Azure Kubernetes Service
# Resources: azurerm_kubernetes_cluster, azurerm_kubernetes_cluster_node_pool
# Reason:    AKS cluster with node pools. Identity and network config are
#            tightly coupled to the cluster lifecycle.
# =============================================================================

resource "azurerm_kubernetes_cluster" "{prefix}_aks" {
  name                = var.{prefix}_aks_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name
  dns_prefix          = var.{prefix}_aks_dns_prefix
  kubernetes_version  = var.{prefix}_aks_kubernetes_version

  default_node_pool {
    name                = "system"
    vm_size             = var.{prefix}_aks_system_vm_size
    node_count          = var.{prefix}_aks_system_node_count
    os_disk_size_gb     = 30
    vnet_subnet_id      = azurerm_subnet.{prefix}_aks_subnet.id        # if VNet-integrated
    # vnet_subnet_id    = null                                          # if kubenet without VNet
  }

  # IDENTITY: Use system-assigned unless POC shows user-assigned
  identity {
    type = "SystemAssigned"
  }
  # If user-assigned in POC:
  # identity {
  #   type         = "UserAssigned"
  #   identity_ids = [azurerm_user_assigned_identity.{prefix}_aks_identity.id]
  # }

  # NETWORK PROFILE: Match POC's network plugin
  network_profile {
    network_plugin    = "{azure|kubenet}"     # from POC networkProfile.networkPlugin
    network_policy    = "{azure|calico|null}" # from POC networkProfile.networkPolicy — omit if none
    service_cidr      = "10.1.0.0/16"         # from POC or default
    dns_service_ip    = "10.1.0.10"           # from POC or default
  }

  tags = local.common_tags
}

# ADDITIONAL NODE POOLS (one resource per non-default pool from POC)
resource "azurerm_kubernetes_cluster_node_pool" "{prefix}_aks_user_pool" {
  name                  = "user"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.{prefix}_aks.id
  vm_size               = var.{prefix}_aks_user_vm_size
  node_count            = var.{prefix}_aks_user_node_count
  vnet_subnet_id        = azurerm_subnet.{prefix}_aks_subnet.id

  tags = local.common_tags
}
```

**AKS networking resources** (add to same file if AKS has its own VNet, otherwise reference existing):
```hcl
# Dedicated subnet for AKS (if VNet-integrated)
resource "azurerm_subnet" "{prefix}_aks_subnet" {
  name                 = var.{prefix}_aks_subnet_name
  resource_group_name  = data.azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.{prefix}_vnet.name    # or existing VNet
  address_prefixes     = [var.{prefix}_aks_subnet_cidr]
}
```

**ACR integration** (if ACR exists in the same RG — add role assignment):
```hcl
# Grant AKS pull access to ACR
resource "azurerm_role_assignment" "{prefix}_aks_acr_pull" {
  scope                = azurerm_container_registry.{prefix}_acr.id
  role_definition_name = "AcrPull"
  principal_id         = azurerm_kubernetes_cluster.{prefix}_aks.kubelet_identity[0].object_id
}
```
**ABAC warning**: Check ABAC conditions before including role_assignment. If ABAC restricts, document as manual step.

**Gotchas**:
- `dns_prefix` must be globally unique
- `kubernetes_version` — use the POC version, not "latest" (avoids surprise upgrades)
- If `network_plugin = "azure"`, the subnet needs enough IPs for all pods (plan for /21 or larger)
- If `network_plugin = "kubenet"`, pod_cidr is required in network_profile

---

### Template 2: VNet Peering (azurerm_virtual_network_peering)

**File**: `{prefix}_networking.tf` (add to existing networking file)

**Key rule**: VNet peering is BIDIRECTIONAL. You need TWO resources — one in each direction. If the remote VNet is in a DIFFERENT resource group, use a data source.

**Read from POC** (via `az network vnet peering list --vnet-name {name} -g {rg}`):
- `remoteVirtualNetwork.id` → extract remote VNet name and RG
- `allowVirtualNetworkAccess`, `allowForwardedTraffic`, `allowGatewayTransit`, `useRemoteGateways`

```hcl
# =============================================================================
# {PREFIX} VNet Peering
# Resources: azurerm_virtual_network_peering (x2 per peering — bidirectional)
# Reason:    Peerings are always bidirectional. Both sides must be created.
# =============================================================================

# Data source for remote VNet (if in different RG)
data "azurerm_virtual_network" "{prefix}_remote_vnet" {
  name                = "{remote_vnet_name}"
  resource_group_name = "{remote_rg_name}"
}

# Local → Remote
resource "azurerm_virtual_network_peering" "{prefix}_peer_to_remote" {
  name                         = "peer-to-{remote_vnet_short_name}"
  resource_group_name          = data.azurerm_resource_group.rg.name
  virtual_network_name         = azurerm_virtual_network.{prefix}_vnet.name
  remote_virtual_network_id    = data.azurerm_virtual_network.{prefix}_remote_vnet.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = false    # from POC
  allow_gateway_transit        = false    # from POC
  use_remote_gateways          = false    # from POC
}

# Remote → Local (REQUIRED for peering to work)
resource "azurerm_virtual_network_peering" "{prefix}_peer_from_remote" {
  name                         = "peer-from-{local_vnet_short_name}"
  resource_group_name          = "{remote_rg_name}"
  virtual_network_name         = data.azurerm_virtual_network.{prefix}_remote_vnet.name
  remote_virtual_network_id    = azurerm_virtual_network.{prefix}_vnet.id
  allow_virtual_network_access = true
  allow_forwarded_traffic      = false
  allow_gateway_transit        = false
  use_remote_gateways          = false
}
```

**Gotchas**:
- SP needs `Network Contributor` on BOTH resource groups
- If remote VNet is in a different subscription, you need a second provider alias
- Cross-RG peering: ALWAYS ask user "Should I create the peering or reference existing?" (Phase 3 Step 4)
- No tags on peering resources
- No location on peering resources

---

### Template 3: Application Gateway (azurerm_application_gateway)

**File**: `{prefix}_app_gateway.tf`

**Read from POC** (via `az network application-gateway show -n {name} -g {rg}`):
- `sku` → name, tier, capacity
- `frontendIPConfigurations` → public/private
- `frontendPorts` → port numbers
- `backendAddressPools` → backend targets
- `backendHttpSettingsCollection` → protocol, port, path
- `httpListeners` → frontend IP + port + hostname
- `requestRoutingRules` → listener → backend pool + settings
- `sslCertificates` → if HTTPS is configured

```hcl
# =============================================================================
# {PREFIX} Application Gateway
# Resources: azurerm_application_gateway, azurerm_subnet (dedicated),
#            azurerm_public_ip (if public-facing)
# Reason:    App Gateway requires a dedicated subnet and has 6+ tightly
#            coupled nested configuration blocks.
# =============================================================================

# Dedicated subnet for Application Gateway (REQUIRED — cannot share with other resources)
resource "azurerm_subnet" "{prefix}_appgw_subnet" {
  name                 = var.{prefix}_appgw_subnet_name
  resource_group_name  = data.azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.{prefix}_vnet.name
  address_prefixes     = [var.{prefix}_appgw_subnet_cidr]
}

# Public IP for App Gateway frontend (if public-facing)
resource "azurerm_public_ip" "{prefix}_appgw_pip" {
  name                = var.{prefix}_appgw_pip_name
  resource_group_name = data.azurerm_resource_group.rg.name
  location            = data.azurerm_resource_group.rg.location
  allocation_method   = "Static"
  sku                 = "Standard"    # App Gateway v2 requires Standard SKU PIP

  tags = local.common_tags
}

resource "azurerm_application_gateway" "{prefix}_appgw" {
  name                = var.{prefix}_appgw_name
  resource_group_name = data.azurerm_resource_group.rg.name
  location            = data.azurerm_resource_group.rg.location

  sku {
    name     = var.{prefix}_appgw_sku_name      # "Standard_v2" or "WAF_v2"
    tier     = var.{prefix}_appgw_sku_tier      # "Standard_v2" or "WAF_v2"
    capacity = var.{prefix}_appgw_capacity       # 1-125
  }

  gateway_ip_configuration {
    name      = "gateway-ip-config"
    subnet_id = azurerm_subnet.{prefix}_appgw_subnet.id
  }

  frontend_ip_configuration {
    name                 = "frontend-ip-public"
    public_ip_address_id = azurerm_public_ip.{prefix}_appgw_pip.id
  }

  frontend_port {
    name = "http-port"
    port = 80
  }

  backend_address_pool {
    name = "default-backend-pool"
  }

  backend_http_settings {
    name                  = "default-http-settings"
    cookie_based_affinity = "Disabled"
    port                  = 80
    protocol              = "Http"
    request_timeout       = 30
  }

  http_listener {
    name                           = "default-listener"
    frontend_ip_configuration_name = "frontend-ip-public"
    frontend_port_name             = "http-port"
    protocol                       = "Http"
  }

  request_routing_rule {
    name                       = "default-routing-rule"
    priority                   = 100
    rule_type                  = "Basic"
    http_listener_name         = "default-listener"
    backend_address_pool_name  = "default-backend-pool"
    backend_http_settings_name = "default-http-settings"
  }

  tags = local.common_tags
}
```

**Gotchas**:
- Subnet MUST be dedicated — no other resources in it
- App Gateway v2 (Standard_v2/WAF_v2) requires Standard SKU Public IP
- All nested block names must be unique within the resource
- `priority` is required on routing rules for v2 SKUs
- If POC has SSL/HTTPS: you'll need `ssl_certificate` block and HTTPS listener — the cert data should be a variable (sensitive)

---

### Template 4: Private Endpoint (azurerm_private_endpoint)

**File**: Add to the file of the resource being connected (e.g., `{prefix}_sql.tf` for SQL private endpoint, `{prefix}_storage.tf` for storage private endpoint)

**Read from POC** (via `az network private-endpoint show -n {name} -g {rg}`):
- `privateLinkServiceConnections[0].privateLinkServiceId` → the target resource
- `privateLinkServiceConnections[0].groupIds` → the sub-resource type (e.g., "sqlServer", "blob", "vault")
- `customDnsConfigs` or `privateDnsZoneGroups` → DNS zone info

**Private endpoint requires THREE resources**:

```hcl
# Private DNS Zone for the service type
# Zone names are standardized per service:
#   SQL Server:    privatelink.database.windows.net
#   Storage Blob:  privatelink.blob.core.windows.net
#   Key Vault:     privatelink.vaultcore.azure.net
#   PostgreSQL:    privatelink.postgres.database.azure.com
#   CosmosDB:      privatelink.documents.azure.com
#   ACR:           privatelink.azurecr.io
resource "azurerm_private_dns_zone" "{prefix}_{service}_dns_zone" {
  name                = "{privatelink.xxx.xxx.net}"    # from table above
  resource_group_name = data.azurerm_resource_group.rg.name

  tags = local.common_tags
}

# Link the DNS zone to the VNet (required for DNS resolution)
resource "azurerm_private_dns_zone_virtual_network_link" "{prefix}_{service}_dns_link" {
  name                  = "link-to-{prefix}-vnet"
  resource_group_name   = data.azurerm_resource_group.rg.name
  private_dns_zone_name = azurerm_private_dns_zone.{prefix}_{service}_dns_zone.name
  virtual_network_id    = azurerm_virtual_network.{prefix}_vnet.id
  registration_enabled  = false

  tags = local.common_tags
}

# The private endpoint itself
resource "azurerm_private_endpoint" "{prefix}_{service}_pe" {
  name                = var.{prefix}_{service}_pe_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name
  subnet_id           = azurerm_subnet.{prefix}_{pe_subnet}.id

  private_service_connection {
    name                           = "{prefix}-{service}-psc"
    private_connection_resource_id = {target_resource}.id    # e.g., azurerm_mssql_server.{prefix}_sql_server.id
    subresource_names              = ["{group_id}"]          # e.g., "sqlServer", "blob", "vault"
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "default"
    private_dns_zone_ids = [azurerm_private_dns_zone.{prefix}_{service}_dns_zone.id]
  }

  tags = local.common_tags
}
```

**Private DNS zone names by service** (use these exact values):

| Service | Group ID | DNS Zone Name |
|---------|---------|---------------|
| SQL Server | `sqlServer` | `privatelink.database.windows.net` |
| PostgreSQL | `postgresqlServer` | `privatelink.postgres.database.azure.com` |
| MySQL | `mysqlServer` | `privatelink.mysql.database.azure.com` |
| Storage (blob) | `blob` | `privatelink.blob.core.windows.net` |
| Storage (file) | `file` | `privatelink.file.core.windows.net` |
| Storage (table) | `table` | `privatelink.table.core.windows.net` |
| Storage (queue) | `queue` | `privatelink.queue.core.windows.net` |
| Key Vault | `vault` | `privatelink.vaultcore.azure.net` |
| ACR | `registry` | `privatelink.azurecr.io` |
| CosmosDB (SQL) | `Sql` | `privatelink.documents.azure.com` |
| Event Hub | `namespace` | `privatelink.servicebus.windows.net` |
| Service Bus | `namespace` | `privatelink.servicebus.windows.net` |
| Cognitive Services | `account` | `privatelink.cognitiveservices.azure.com` |
| Search | `searchService` | `privatelink.search.windows.net` |

**Gotchas**:
- Private endpoint subnet does NOT need to be dedicated, but it must have `private_endpoint_network_policies = "Enabled"` (default in newer API versions)
- If multiple services use private endpoints, each needs its OWN DNS zone (but can share VNet link if same zone name)
- SP needs `Network Contributor` + `Private DNS Zone Contributor`

---

### Template 5: Azure Firewall (azurerm_firewall)

**File**: `{prefix}_firewall.tf`

```hcl
# =============================================================================
# {PREFIX} Azure Firewall
# Resources: azurerm_firewall, azurerm_subnet (AzureFirewallSubnet),
#            azurerm_public_ip, azurerm_firewall_policy (optional)
# Reason:    Firewall requires a dedicated subnet named exactly
#            "AzureFirewallSubnet" and a Standard SKU public IP.
# =============================================================================

# MUST be named exactly "AzureFirewallSubnet"
resource "azurerm_subnet" "{prefix}_firewall_subnet" {
  name                 = "AzureFirewallSubnet"
  resource_group_name  = data.azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.{prefix}_vnet.name
  address_prefixes     = [var.{prefix}_firewall_subnet_cidr]    # minimum /26
}

resource "azurerm_public_ip" "{prefix}_firewall_pip" {
  name                = var.{prefix}_firewall_pip_name
  resource_group_name = data.azurerm_resource_group.rg.name
  location            = data.azurerm_resource_group.rg.location
  allocation_method   = "Static"
  sku                 = "Standard"

  tags = local.common_tags
}

resource "azurerm_firewall" "{prefix}_firewall" {
  name                = var.{prefix}_firewall_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name
  sku_name            = "AZFW_VNet"
  sku_tier            = var.{prefix}_firewall_sku_tier    # "Standard" or "Premium"

  ip_configuration {
    name                 = "firewall-ip-config"
    subnet_id            = azurerm_subnet.{prefix}_firewall_subnet.id
    public_ip_address_id = azurerm_public_ip.{prefix}_firewall_pip.id
  }

  tags = local.common_tags
}
```

**Gotchas**:
- Subnet MUST be named `AzureFirewallSubnet` (exact string)
- Subnet minimum size is /26
- Requires Standard SKU Public IP
- If POC uses Firewall Policy, add `firewall_policy_id` and create `azurerm_firewall_policy` resource

---

### Template 6: Bastion Host (azurerm_bastion_host)

**File**: `{prefix}_bastion.tf`

```hcl
# =============================================================================
# {PREFIX} Azure Bastion
# Resources: azurerm_bastion_host, azurerm_subnet (AzureBastionSubnet),
#            azurerm_public_ip
# Reason:    Bastion requires a dedicated subnet named exactly
#            "AzureBastionSubnet" and a Standard SKU public IP.
# =============================================================================

# MUST be named exactly "AzureBastionSubnet"
resource "azurerm_subnet" "{prefix}_bastion_subnet" {
  name                 = "AzureBastionSubnet"
  resource_group_name  = data.azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.{prefix}_vnet.name
  address_prefixes     = [var.{prefix}_bastion_subnet_cidr]    # minimum /26
}

resource "azurerm_public_ip" "{prefix}_bastion_pip" {
  name                = var.{prefix}_bastion_pip_name
  resource_group_name = data.azurerm_resource_group.rg.name
  location            = data.azurerm_resource_group.rg.location
  allocation_method   = "Static"
  sku                 = "Standard"

  tags = local.common_tags
}

resource "azurerm_bastion_host" "{prefix}_bastion" {
  name                = var.{prefix}_bastion_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name
  sku                 = var.{prefix}_bastion_sku    # "Basic" or "Standard"

  ip_configuration {
    name                 = "bastion-ip-config"
    subnet_id            = azurerm_subnet.{prefix}_bastion_subnet.id
    public_ip_address_id = azurerm_public_ip.{prefix}_bastion_pip.id
  }

  tags = local.common_tags
}
```

**Gotchas**:
- Subnet MUST be named `AzureBastionSubnet` (exact string)
- Subnet minimum /26
- Standard SKU PIP required
- Check Public IP quota before including

---

### Template 7: VPN Gateway (azurerm_virtual_network_gateway)

**File**: `{prefix}_vpn_gateway.tf`

```hcl
# =============================================================================
# {PREFIX} VPN Gateway
# Resources: azurerm_virtual_network_gateway, azurerm_subnet (GatewaySubnet),
#            azurerm_public_ip
# Reason:    VPN Gateway requires a dedicated subnet named exactly
#            "GatewaySubnet". Deployment takes 30-45 minutes.
# =============================================================================

# MUST be named exactly "GatewaySubnet"
resource "azurerm_subnet" "{prefix}_gateway_subnet" {
  name                 = "GatewaySubnet"
  resource_group_name  = data.azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.{prefix}_vnet.name
  address_prefixes     = [var.{prefix}_gateway_subnet_cidr]    # minimum /27
}

resource "azurerm_public_ip" "{prefix}_vpngw_pip" {
  name                = var.{prefix}_vpngw_pip_name
  resource_group_name = data.azurerm_resource_group.rg.name
  location            = data.azurerm_resource_group.rg.location
  allocation_method   = "Static"
  sku                 = "Standard"

  tags = local.common_tags
}

resource "azurerm_virtual_network_gateway" "{prefix}_vpn_gateway" {
  name                = var.{prefix}_vpn_gateway_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name
  type                = "Vpn"                                   # or "ExpressRoute"
  vpn_type            = "RouteBased"                            # from POC
  sku                 = var.{prefix}_vpn_gateway_sku            # "VpnGw1", "VpnGw2", etc.
  active_active       = false                                   # from POC
  enable_bgp          = false                                   # from POC

  ip_configuration {
    name                          = "gateway-ip-config"
    public_ip_address_id          = azurerm_public_ip.{prefix}_vpngw_pip.id
    private_ip_address_allocation = "Dynamic"
    subnet_id                     = azurerm_subnet.{prefix}_gateway_subnet.id
  }

  tags = local.common_tags
}
```

**Gotchas**:
- Subnet MUST be named `GatewaySubnet`
- Deployment takes 30-45 minutes — warn user
- If `active_active = true`, needs TWO public IPs and TWO ip_configuration blocks

---

### Template 8: PostgreSQL Flexible Server (private access)

**File**: `{prefix}_postgresql.tf`

**Read from POC** (via `az postgres flexible-server show -n {name} -g {rg}`):
- `network.delegatedSubnetResourceId` → if set, server uses private access (VNet integration)
- `network.privateDnsZoneArmResourceId` → private DNS zone
- `version` → PostgreSQL version
- `sku` → tier and size
- `storage.storageSizeGb`

```hcl
# =============================================================================
# {PREFIX} PostgreSQL Flexible Server
# Resources: azurerm_postgresql_flexible_server, azurerm_subnet (delegated),
#            azurerm_private_dns_zone, azurerm_private_dns_zone_virtual_network_link,
#            azurerm_postgresql_flexible_server_database
# Reason:    Private access requires a delegated subnet and private DNS zone,
#            all tightly coupled to the server lifecycle.
# =============================================================================

# Delegated subnet for PostgreSQL (REQUIRED for private access)
resource "azurerm_subnet" "{prefix}_postgresql_subnet" {
  name                 = var.{prefix}_postgresql_subnet_name
  resource_group_name  = data.azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.{prefix}_vnet.name
  address_prefixes     = [var.{prefix}_postgresql_subnet_cidr]

  delegation {
    name = "postgresql-delegation"

    service_delegation {
      name = "Microsoft.DBforPostgreSQL/flexibleServers"
      actions = [
        "Microsoft.Network/virtualNetworks/subnets/join/action",
      ]
    }
  }
}

# Private DNS zone (REQUIRED for private access)
resource "azurerm_private_dns_zone" "{prefix}_postgresql_dns" {
  name                = "{prefix}.postgres.database.azure.com"
  resource_group_name = data.azurerm_resource_group.rg.name

  tags = local.common_tags
}

resource "azurerm_private_dns_zone_virtual_network_link" "{prefix}_postgresql_dns_link" {
  name                  = "link-to-{prefix}-vnet"
  resource_group_name   = data.azurerm_resource_group.rg.name
  private_dns_zone_name = azurerm_private_dns_zone.{prefix}_postgresql_dns.name
  virtual_network_id    = azurerm_virtual_network.{prefix}_vnet.id
  registration_enabled  = false

  tags = local.common_tags
}

resource "azurerm_postgresql_flexible_server" "{prefix}_postgresql" {
  name                          = var.{prefix}_postgresql_name
  resource_group_name           = data.azurerm_resource_group.rg.name
  location                      = data.azurerm_resource_group.rg.location
  version                       = var.{prefix}_postgresql_version       # "13", "14", "15", "16"
  administrator_login           = var.{prefix}_postgresql_admin_login
  administrator_password        = var.{prefix}_postgresql_admin_password
  storage_mb                    = var.{prefix}_postgresql_storage_mb    # 32768, 65536, etc.
  sku_name                      = var.{prefix}_postgresql_sku           # "B_Standard_B1ms", "GP_Standard_D2s_v3"
  delegated_subnet_id           = azurerm_subnet.{prefix}_postgresql_subnet.id
  private_dns_zone_id           = azurerm_private_dns_zone.{prefix}_postgresql_dns.id
  zone                          = "1"

  tags = local.common_tags

  depends_on = [azurerm_private_dns_zone_virtual_network_link.{prefix}_postgresql_dns_link]
}

# Databases (one per discovered database)
resource "azurerm_postgresql_flexible_server_database" "{prefix}_postgresql_db" {
  name      = var.{prefix}_postgresql_db_name
  server_id = azurerm_postgresql_flexible_server.{prefix}_postgresql.id
  charset   = "UTF8"
  collation = "en_US.utf8"
}
```

**For PUBLIC access** (no VNet integration): Remove the subnet, DNS zone, DNS link. Remove `delegated_subnet_id` and `private_dns_zone_id`. Add public_network_access_enabled = true and firewall rules.

**Gotchas**:
- `depends_on` on the DNS VNet link is REQUIRED — server creation fails without it
- Delegated subnet cannot have any other delegations
- `administrator_password` must be a variable with `sensitive = true`
- MySQL Flexible Server follows the SAME pattern — just replace `postgresql` with `mysql` and use `Microsoft.DBforMySQL/flexibleServers` delegation

---

### Template 9: Data Factory (azurerm_data_factory)

**File**: `{prefix}_data_factory.tf`

**Read from POC** (via `az datafactory show -n {name} -g {rg}` and `az datafactory linked-service list`):
- `identity` → managed identity config
- Linked services → type and connection info
- Integration runtimes → Azure, self-hosted, or SSIS

```hcl
# =============================================================================
# {PREFIX} Azure Data Factory
# Resources: azurerm_data_factory, azurerm_data_factory_linked_service_*,
#            azurerm_data_factory_integration_runtime_azure
# Reason:    Data Factory linked services and integration runtimes are
#            tightly coupled to the factory lifecycle.
# =============================================================================

resource "azurerm_data_factory" "{prefix}_adf" {
  name                = var.{prefix}_adf_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name

  identity {
    type = "SystemAssigned"
  }

  tags = local.common_tags
}

# Azure Integration Runtime (if POC has non-default IR)
resource "azurerm_data_factory_integration_runtime_azure" "{prefix}_adf_ir" {
  name            = var.{prefix}_adf_ir_name
  data_factory_id = azurerm_data_factory.{prefix}_adf.id
  location        = data.azurerm_resource_group.rg.location
}

# Linked Services — generate one per discovered linked service
# Common types:
#   azurerm_data_factory_linked_service_azure_blob_storage
#   azurerm_data_factory_linked_service_azure_sql_database
#   azurerm_data_factory_linked_service_cosmosdb
#   azurerm_data_factory_linked_service_key_vault
#   azurerm_data_factory_linked_service_data_lake_storage_gen2

# Example: Blob Storage linked service
resource "azurerm_data_factory_linked_service_azure_blob_storage" "{prefix}_adf_ls_blob" {
  name              = var.{prefix}_adf_ls_blob_name
  data_factory_id   = azurerm_data_factory.{prefix}_adf.id
  connection_string = "DefaultEndpointsProtocol=https;AccountName=${var.{prefix}_storage_account_name};AccountKey=${var.{prefix}_storage_account_key}"
  # OR use managed identity:
  # use_managed_identity = true
  # service_endpoint     = "https://${var.{prefix}_storage_account_name}.blob.core.windows.net"
}

# Example: SQL Database linked service
resource "azurerm_data_factory_linked_service_azure_sql_database" "{prefix}_adf_ls_sql" {
  name              = var.{prefix}_adf_ls_sql_name
  data_factory_id   = azurerm_data_factory.{prefix}_adf.id
  connection_string = "Integrated Security=False;Data Source=${var.{prefix}_sql_server_fqdn};Initial Catalog=${var.{prefix}_sql_db_name};User ID=${var.{prefix}_sql_admin_login};Password=${var.{prefix}_sql_admin_password}"
}
```

**Gotchas**:
- Linked service connection strings often contain secrets — use Key Vault references or sensitive variables
- Data Factory pipelines/datasets/dataflows are NOT managed via Terraform in most workflows — they're deployed via ADF's own CI/CD (ARM templates or ADF publish). Only create the factory + linked services + IRs in Terraform.
- If POC has a self-hosted integration runtime: use `azurerm_data_factory_integration_runtime_self_hosted` but note that the actual runtime software installation is a manual step

---

### Template 10: API Management (azurerm_api_management)

**File**: `{prefix}_apim.tf`

```hcl
# =============================================================================
# {PREFIX} API Management
# Resources: azurerm_api_management
# Reason:    APIM is a single complex resource with VNet integration options.
#            Deployment takes 30-60 minutes for Developer+ SKUs.
# =============================================================================

resource "azurerm_api_management" "{prefix}_apim" {
  name                = var.{prefix}_apim_name
  location            = data.azurerm_resource_group.rg.location
  resource_group_name = data.azurerm_resource_group.rg.name
  publisher_name      = var.{prefix}_apim_publisher_name
  publisher_email     = var.{prefix}_apim_publisher_email
  sku_name            = var.{prefix}_apim_sku    # "Consumption_0", "Developer_1", "Standard_1", "Premium_1"

  identity {
    type = "SystemAssigned"
  }

  tags = local.common_tags
}
```

**Gotchas**:
- Deployment takes 30-60 minutes for non-Consumption SKUs
- `sku_name` format is `{Tier}_{Capacity}` (e.g., `Developer_1`)
- VNet integration (if needed) requires `virtual_network_type` and `virtual_network_configuration` blocks — only add if POC has it
- APIs, operations, and policies are typically managed outside Terraform

---

### Template 11: Front Door Standard/Premium (azurerm_cdn_frontdoor_*)

**File**: `{prefix}_frontdoor.tf`

Front Door Standard/Premium requires 5+ linked resources:

```hcl
# =============================================================================
# {PREFIX} Azure Front Door
# Resources: azurerm_cdn_frontdoor_profile, azurerm_cdn_frontdoor_endpoint,
#            azurerm_cdn_frontdoor_origin_group, azurerm_cdn_frontdoor_origin,
#            azurerm_cdn_frontdoor_route
# Reason:    Front Door is a chain of 5 tightly linked resources that must
#            be created in dependency order.
# =============================================================================

resource "azurerm_cdn_frontdoor_profile" "{prefix}_fd_profile" {
  name                = var.{prefix}_fd_profile_name
  resource_group_name = data.azurerm_resource_group.rg.name
  sku_name            = var.{prefix}_fd_sku    # "Standard_AzureFrontDoor" or "Premium_AzureFrontDoor"

  tags = local.common_tags
}

resource "azurerm_cdn_frontdoor_endpoint" "{prefix}_fd_endpoint" {
  name                     = var.{prefix}_fd_endpoint_name
  cdn_frontdoor_profile_id = azurerm_cdn_frontdoor_profile.{prefix}_fd_profile.id

  tags = local.common_tags
}

resource "azurerm_cdn_frontdoor_origin_group" "{prefix}_fd_origin_group" {
  name                     = "default-origin-group"
  cdn_frontdoor_profile_id = azurerm_cdn_frontdoor_profile.{prefix}_fd_profile.id

  load_balancing {
    sample_size                 = 4
    successful_samples_required = 3
  }

  health_probe {
    path                = "/"
    protocol            = "Https"
    interval_in_seconds = 100
  }
}

resource "azurerm_cdn_frontdoor_origin" "{prefix}_fd_origin" {
  name                          = "default-origin"
  cdn_frontdoor_origin_group_id = azurerm_cdn_frontdoor_origin_group.{prefix}_fd_origin_group.id
  host_name                     = var.{prefix}_fd_origin_hostname
  http_port                     = 80
  https_port                    = 443
  certificate_name_check_enabled = true
}

resource "azurerm_cdn_frontdoor_route" "{prefix}_fd_route" {
  name                          = "default-route"
  cdn_frontdoor_endpoint_id     = azurerm_cdn_frontdoor_endpoint.{prefix}_fd_endpoint.id
  cdn_frontdoor_origin_group_id = azurerm_cdn_frontdoor_origin_group.{prefix}_fd_origin_group.id
  cdn_frontdoor_origin_ids      = [azurerm_cdn_frontdoor_origin.{prefix}_fd_origin.id]
  supported_protocols           = ["Http", "Https"]
  patterns_to_match             = ["/*"]
  forwarding_protocol           = "HttpsOnly"

  link_to_default_domain = true
}
```

**Gotchas**:
- Resources must be created in order: profile → endpoint → origin group → origin → route
- Endpoint name must be globally unique
- For WAF: add `azurerm_cdn_frontdoor_firewall_policy` + `azurerm_cdn_frontdoor_security_policy`

---

## Section 4: Dynamic Generation

For EVERY resource NOT in the Complex Resources List (Section 3), generate HCL dynamically.

### Steps

**Step 1: Read the Azure resource properties**
```bash
# Get full resource details
az resource show --ids "{resource_id}" --query "{name:name, type:type, location:location, sku:sku, kind:kind, properties:properties}" -o json
```

**Step 2: Look up TF resource type**
Use the Type Registry in [resource-mappings.md](resource-mappings.md). If not found, derive using the Unmapped Type Resolution pattern.

**Step 3: Generate HCL following these rules**

For each resource, generate a `resource` block with:
1. **name** → always a variable: `var.{prefix}_{resource_short}_name`
2. **resource_group_name** → `data.azurerm_resource_group.rg.name` (unless resource doesn't have this attribute)
3. **location** → `data.azurerm_resource_group.rg.location` (unless resource doesn't have this — check the exceptions list in Style Guide)
4. **SKU/tier/size** → make a variable if it's something the user would change per environment
5. **Properties** → map Azure properties to TF attributes using your knowledge of the azurerm provider
6. **References** → if the resource references another resource in the same RG, use TF references (e.g., `azurerm_storage_account.{prefix}_sa.id`)
7. **tags** → `tags = local.common_tags` (if the resource supports tags)

**Step 4: Add variables**
For each variable you created, add it to `variables.tf` under the appropriate section header.

**Step 5: Add outputs**
One output per top-level resource: `{prefix}_{resource_short}_id`.

**Step 6: Validate with terraform plan**
This catches any mistakes. If plan fails, read the error and fix. Common dynamic generation errors:
- Missing required attribute → add it
- Wrong attribute name → check provider docs
- Wrong attribute type (string vs list vs block) → fix type
- Attribute doesn't exist in this provider version → check version constraints

### Example: Dynamic generation for azurerm_redis_cache

Azure resource properties:
```json
{"name": "redis-myapp", "sku": {"name": "Standard", "family": "C", "capacity": 1}}
```

Generated HCL:
```hcl
resource "azurerm_redis_cache" "{prefix}_redis" {
  name                = var.{prefix}_redis_name
  resource_group_name = data.azurerm_resource_group.rg.name
  location            = data.azurerm_resource_group.rg.location
  capacity            = var.{prefix}_redis_capacity
  family              = "C"
  sku_name            = var.{prefix}_redis_sku
  enable_non_ssl_port = false
  minimum_tls_version = "1.2"

  tags = local.common_tags
}
```

This is straightforward — no deep template needed. The Azure properties map directly to TF attributes.
