# AWS → Terraform Type Registry

This file maps AWS resource types (discovered via tags) to Terraform resources (hashicorp/aws provider). It contains NO HCL — for code patterns see [hcl-templates.md](hcl-templates.md).

## How to use this file

```
For each discovered AWS resource (found via tag filter):
1. Parse the ARN pattern → determine service and resource type
2. Find the row in the TYPE REGISTRY below → get the TF resource name + category
3. Use CATEGORY to determine which .tf file it belongs to (FILE GROUPING section)
4. Check the IAM PERMISSION MATRIX for role requirements and quota checks
5. Go to hcl-templates.md for actual code generation
```

---

## Tag-Based Discovery

AWS has no "resource group" concept. Resources are identified by tags. The skill uses the Resource Groups Tagging API to discover all resources sharing a project tag, then supplements with service-specific APIs for resources not covered by the tagging API.

### Step 1: Discover tagged resources

```bash
# Primary discovery — works for most AWS resource types
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key={tag_key},Values={tag_value} \
  --query 'ResourceTagMappingList[].{ARN:ResourceARN, Tags:Tags}' \
  --output json

# Paginated version (use when you have many resources)
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key={tag_key},Values={tag_value} \
  --output json \
  --no-paginate
```

### Step 2: Parse ARNs to identify resource types

ARN format: `arn:partition:service:region:account-id:resource-type/resource-id`

Extract the `service` and `resource-type` fields to determine the Terraform resource type.

```python
# Parse ARN to extract service and resource type
import re

def parse_arn(arn):
    parts = arn.split(':')
    service = parts[2]
    region = parts[3]
    account = parts[4]
    resource = ':'.join(parts[5:])  # everything after account
    return {'service': service, 'region': region, 'account': account, 'resource': resource}
```

### Step 3: Supplement with service-specific APIs

Some resource types are not taggable via the Tagging API or require sub-resource discovery:

```bash
# VPC sub-resources (subnets, route tables, security groups)
aws ec2 describe-subnets --filters "Name=tag:{tag_key},Values={tag_value}" --query 'Subnets[].SubnetId'
aws ec2 describe-route-tables --filters "Name=tag:{tag_key},Values={tag_value}"
aws ec2 describe-security-groups --filters "Name=tag:{tag_key},Values={tag_value}"

# IAM roles (tag API coverage varies)
aws iam list-roles --query 'Roles[?Tags[?Key==`{tag_key}` && Value==`{tag_value}`]]'

# Lambda (supplemental — also returns layers, not just functions)
aws lambda list-functions --query 'Functions[?Tags.{tag_key}==`{tag_value}`]'

# S3 buckets (not in tagging API by default)
for bucket in $(aws s3api list-buckets --query 'Buckets[].Name' -o text); do
  tags=$(aws s3api get-bucket-tagging --bucket $bucket 2>/dev/null)
  if echo "$tags" | grep -q "{tag_value}"; then
    echo "$bucket"
  fi
done

# ECS services (require cluster name)
aws ecs list-clusters --query 'clusterArns'
# Then for each cluster: aws ecs list-services --cluster {cluster}

# Auto Scaling Groups (may not appear in tagging API results)
aws autoscaling describe-auto-scaling-groups \
  --query "AutoScalingGroups[?Tags[?Key=='{tag_key}' && Value=='{tag_value}']].[AutoScalingGroupName]"

# CloudFront (global service, no region filter)
aws cloudfront list-distributions --query 'DistributionList.Items[].Id'
# Then check tags per distribution ID

# Route 53 (global, no region)
aws route53 list-hosted-zones --query 'HostedZones[].Id'
```

### Step 4: Filter the default VPC (noise)

```bash
# Identify the default VPC — skip its resources
DEFAULT_VPC=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query 'Vpcs[0].VpcId' -o text)
# Exclude any subnet/route-table/igw attached to $DEFAULT_VPC
```

---

## Type Registry

Every row is one AWS resource type derived from an ARN. The `Deep Template` column tells you whether to use a pre-built template from hcl-templates.md (YES) or generate HCL dynamically (no).

### EC2 & Compute

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `ec2:instance/*` | `aws_instance` | compute | no — read AMI, instance type, key pair, subnet |
| `ec2:volume/*` | `aws_ebs_volume` | compute | no |
| `ec2:launch-template/*` | `aws_launch_template` | compute | no |
| `ec2:key-pair/*` | `aws_key_pair` | compute | no |
| `autoscaling:autoScalingGroup:*` | `aws_autoscaling_group` | compute | **YES** — launch template ref, scaling policies |
| `ec2:spot-fleet-request/*` | `aws_spot_fleet_request` | compute | no |
| `ec2:dedicated-host/*` | `aws_ec2_host` | compute | no |

### Networking

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `ec2:vpc/*` | `aws_vpc` | networking | **YES** — CIDR, DNS settings, paired with subnets+IGW+routes |
| `ec2:subnet/*` | `aws_subnet` | networking | no — no standalone resource (always inside VPC template) |
| `ec2:security-group/*` | `aws_security_group` | networking | no — ingress/egress rules as `aws_vpc_security_group_ingress_rule` |
| `ec2:route-table/*` | `aws_route_table` | networking | no — no standalone resource |
| `ec2:internet-gateway/*` | `aws_internet_gateway` | networking | no |
| `ec2:nat-gateway/*` | `aws_nat_gateway` | networking | no — depends on EIP + subnet |
| `ec2:elastic-ip/*` | `aws_eip` | networking | no |
| `ec2:network-acl/*` | `aws_network_acl` | networking | no |
| `ec2:vpc-peering-connection/*` | `aws_vpc_peering_connection` | networking | no — detect requester/accepter |
| `ec2:transit-gateway/*` | `aws_ec2_transit_gateway` | networking | no |
| `ec2:transit-gateway-attachment/*` | `aws_ec2_transit_gateway_vpc_attachment` | networking | no |
| `ec2:vpn-gateway/*` | `aws_vpn_gateway` | networking | no |
| `ec2:customer-gateway/*` | `aws_customer_gateway` | networking | no |
| `ec2:vpn-connection/*` | `aws_vpn_connection` | networking | no |
| `ec2:prefix-list/*` | `aws_ec2_managed_prefix_list` | networking | no |
| `directconnect:dxcon/*` | `aws_dx_connection` | networking | no |
| `directconnect:dxlag/*` | `aws_dx_lag` | networking | no |

### Load Balancing

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `elasticloadbalancing:loadbalancer/app/*` | `aws_lb` (type="application") | loadbalancing | **YES** — security groups, listeners, target groups |
| `elasticloadbalancing:loadbalancer/net/*` | `aws_lb` (type="network") | loadbalancing | no |
| `elasticloadbalancing:targetgroup/*` | `aws_lb_target_group` | loadbalancing | no — pairs with LB template |
| `elasticloadbalancing:listener/*` | `aws_lb_listener` | loadbalancing | no — pairs with LB template |

### CDN & DNS

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `cloudfront:distribution/*` | `aws_cloudfront_distribution` | cdn | **YES** — origin, cache behavior, OAC, S3 policy |
| `cloudfront:function/*` | `aws_cloudfront_function` | cdn | no |
| `route53:hostedzone/*` | `aws_route53_zone` | dns | no |
| `route53:healthcheck/*` | `aws_route53_health_check` | dns | no |
| `acm:certificate/*` | `aws_acm_certificate` | dns | no — NOTE: CloudFront certs must be in us-east-1 |

### Storage

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `s3:::*` | `aws_s3_bucket` | storage | **YES** — versioning, encryption, lifecycle, access control |
| (sub) bucket policy | `aws_s3_bucket_policy` | storage | no — pairs with bucket |
| (sub) bucket versioning | `aws_s3_bucket_versioning` | storage | no — pairs with bucket |
| (sub) bucket encryption | `aws_s3_bucket_server_side_encryption_configuration` | storage | no — pairs with bucket |
| (sub) lifecycle | `aws_s3_bucket_lifecycle_configuration` | storage | no — pairs with bucket |
| (sub) public access block | `aws_s3_bucket_public_access_block` | storage | no — always create |
| `elasticfilesystem:file-system/*` | `aws_efs_file_system` | storage | no |
| (sub) EFS mount target | `aws_efs_mount_target` | storage | no — one per AZ |
| (sub) EFS access point | `aws_efs_access_point` | storage | no |
| `fsx:file-system/*` | `aws_fsx_windows_file_system` or `aws_fsx_lustre_file_system` | storage | no — detect from FileSystemType |
| `backup:backup-vault:*` | `aws_backup_vault` | storage | no |

### Databases — Relational

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `rds:db:*` | `aws_db_instance` | rds | **YES** — parameter group, subnet group, security group |
| `rds:cluster:*` | `aws_rds_cluster` | aurora | **YES** — cluster + instances + parameter group + subnet group |
| (sub) cluster instance | `aws_rds_cluster_instance` | aurora | no — pairs with cluster template |
| `rds:subgrp:*` | `aws_db_subnet_group` | rds | no — pairs with DB template |
| `rds:pg:*` | `aws_db_parameter_group` | rds | no — pairs with DB template |
| `rds:cluster-pg:*` | `aws_rds_cluster_parameter_group` | aurora | no — pairs with cluster template |

### Databases — NoSQL & Cache

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `dynamodb:table/*` | `aws_dynamodb_table` | dynamodb | no — detect billing mode, GSIs, streams |
| `elasticache:cluster:*` | `aws_elasticache_cluster` | cache | no — detect engine (redis/memcached) |
| `elasticache:replicationgroup:*` | `aws_elasticache_replication_group` | cache | no — preferred over cluster for Redis |
| `elasticache:subnetgroup:*` | `aws_elasticache_subnet_group` | cache | no — pairs with cache resource |
| `dax:cluster:*` | `aws_dax_cluster` | cache | no |
| `docdb:cluster:*` | `aws_docdb_cluster` | documentdb | no |
| `neptune:cluster:*` | `aws_neptune_cluster` | neptune | no |
| `keyspaces:keyspace/*` | `aws_keyspaces_keyspace` | keyspaces | no |
| `redshift:cluster:*` | `aws_redshift_cluster` | redshift | no |

### Containers & Kubernetes

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `eks:cluster/*` | `aws_eks_cluster` | kubernetes | **YES** — IAM roles, OIDC provider, VPC config |
| (sub) node group | `aws_eks_node_group` | kubernetes | **YES** — pairs with cluster, IAM roles |
| (sub) Fargate profile | `aws_eks_fargate_profile` | kubernetes | no — pairs with cluster |
| `ecr:repository/*` | `aws_ecr_repository` | acr | no |
| (sub) ECR lifecycle policy | `aws_ecr_lifecycle_policy` | acr | no — pairs with repo |
| `ecs:cluster/*` | `aws_ecs_cluster` | ecs | **YES** — cluster + task definition + service + IAM |
| (sub) ECS service | `aws_ecs_service` | ecs | no — pairs with cluster template |
| (sub) ECS task definition | `aws_ecs_task_definition` | ecs | no — pairs with cluster template |
| `app-runner:service/*` | `aws_apprunner_service` | container | no |

### Serverless

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `lambda:function:*` | `aws_lambda_function` | lambda | **YES** — IAM role, log group, VPC config if present |
| (sub) Lambda alias | `aws_lambda_alias` | lambda | no |
| (sub) Lambda event source mapping | `aws_lambda_event_source_mapping` | lambda | no |
| `states:stateMachine:*` | `aws_sfn_state_machine` | stepfunctions | no |
| `execute-api:*/*/` | skip | — | API GW stages/routes are sub-resources |
| `apigateway:restapis/*` | `aws_api_gateway_rest_api` | apigw | no — complex; use dynamic generation |
| `apigateway:/apis/*` | `aws_apigatewayv2_api` | apigw | **YES** — stage, route, integration (HTTP API) |

### Messaging & Events

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `sqs:::*` | `aws_sqs_queue` | messaging | no — detect FIFO from name suffix `.fifo` |
| `sns:::*` | `aws_sns_topic` | messaging | no |
| (sub) SNS subscription | `aws_sns_topic_subscription` | messaging | no |
| `events:rule/*` | `aws_cloudwatch_event_rule` | messaging | no |
| `events:event-bus/*` | `aws_cloudwatch_event_bus` | messaging | no |
| `kinesis:stream/*` | `aws_kinesis_stream` | messaging | no |
| `firehose:deliverystream/*` | `aws_kinesis_firehose_delivery_stream` | messaging | no |
| `kafka:cluster/*` | `aws_msk_cluster` | messaging | no |
| `mq:broker:*` | `aws_mq_broker` | messaging | no |

### Identity & Security

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `iam:role/*` | `aws_iam_role` | identity | no — read trust policy; inline policies as `aws_iam_role_policy` |
| `iam:policy/*` | `aws_iam_policy` | identity | no — only for customer-managed policies |
| `iam:instance-profile/*` | `aws_iam_instance_profile` | identity | no — pairs with IAM role |
| `secretsmanager:secret:*` | `aws_secretsmanager_secret` | secrets | no — create secret shell; actual value is out-of-scope |
| `ssm:parameter/*` | `aws_ssm_parameter` | secrets | no — only non-sensitive values; SecureString = document as manual |
| `kms:key/*` | `aws_kms_key` | kms | no — detect multi-region, rotation |
| (sub) KMS alias | `aws_kms_alias` | kms | no — pairs with key |
| `wafv2:webacl/*` | `aws_wafv2_web_acl` | security | no |
| `shield:protection/*` | `aws_shield_protection` | security | no |
| `cognito-idp:userpool/*` | `aws_cognito_user_pool` | cognito | no |
| (sub) User pool client | `aws_cognito_user_pool_client` | cognito | no |
| `cognito-identity:identitypool/*` | `aws_cognito_identity_pool` | cognito | no |
| `acm-pca:certificate-authority/*` | `aws_acmpca_certificate_authority` | security | no |

### AI & ML

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `sagemaker:endpoint/*` | `aws_sagemaker_endpoint` | ml | no |
| `sagemaker:endpoint-config/*` | `aws_sagemaker_endpoint_configuration` | ml | no |
| `sagemaker:model/*` | `aws_sagemaker_model` | ml | no |
| `sagemaker:notebook-instance/*` | `aws_sagemaker_notebook_instance` | ml | no |
| `comprehend:document-classifier/*` | skip — managed | — | — |
| `rekognition:collection/*` | `aws_rekognition_collection` | ml | no |
| `bedrock:foundation-model/*` | skip — managed service | — | Not Terraform-managed |
| `bedrock:provisioned-model-throughput/*` | `aws_bedrockagent_agent` | ml | no — check region availability first |

### Analytics

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `redshift:cluster:*` | `aws_redshift_cluster` | analytics | no |
| `es:domain/*` | `aws_elasticsearch_domain` | analytics | no — legacy, prefer opensearch |
| `opensearch:domain/*` | `aws_opensearch_domain` | analytics | no |
| `glue:database:*` | `aws_glue_catalog_database` | analytics | no |
| `glue:crawler/*` | `aws_glue_crawler` | analytics | no |
| `glue:job/*` | `aws_glue_job` | analytics | no |
| `elasticmapreduce:cluster/*` | `aws_emr_cluster` | analytics | no |
| `athena:workgroup/*` | `aws_athena_workgroup` | analytics | no |
| `kinesis:stream/*` | `aws_kinesis_stream` | analytics | no — also in messaging |

### Monitoring & Observability

| ARN Pattern (`service:resource-type`) | TF Resource | Category | Deep Template |
|---|---|---|---|
| `logs:log-group:*` | `aws_cloudwatch_log_group` | monitoring | no |
| `cloudwatch:alarm:*` | `aws_cloudwatch_metric_alarm` | monitoring | no |
| `cloudwatch:dashboard:*` | `aws_cloudwatch_dashboard` | monitoring | no |
| `xray:group/*` | `aws_xray_group` | monitoring | no |
| `cloudtrail:trail/*` | `aws_cloudtrail` | monitoring | no |

---

## File Grouping Rules

Resources are grouped by category into .tf files. **ALL resource files MUST be prefixed with `{prefix}_`.**

| Category | Filename Pattern | Grouping Logic |
|----------|-----------------|----------------|
| compute | `{prefix}_{role}.tf` | Group each EC2/VMSS with its security group, key pair, launch template. Derive role from name: `web` → `{prefix}_web_server.tf`, `api` → `{prefix}_api_server.tf`. If no role hint: `{prefix}_compute.tf` |
| networking | `{prefix}_networking.tf` | VPC + all subnets + IGW + route tables + NAT GW + EIPs in ONE file (always together) |
| loadbalancing | `{prefix}_alb.tf` or `{prefix}_nlb.tf` | ALB/NLB + target groups + listeners together |
| cdn | `{prefix}_cloudfront.tf` | CloudFront distribution + associated S3 OAC policy |
| dns | `{prefix}_dns.tf` | Route 53 zones + records + health checks + ACM certs |
| storage | `{prefix}_storage.tf` | All S3 buckets + policies + lifecycle together |
| rds | `{prefix}_rds.tf` | RDS instance + parameter group + subnet group + security group |
| aurora | `{prefix}_aurora.tf` | Aurora cluster + instances + parameter groups + subnet group |
| dynamodb | `{prefix}_dynamodb.tf` | DynamoDB tables |
| cache | `{prefix}_cache.tf` | ElastiCache (Redis/Memcached) + subnet group |
| kubernetes | `{prefix}_eks.tf` | EKS cluster + node groups + OIDC provider + IAM roles |
| acr | `{prefix}_ecr.tf` | ECR repositories + lifecycle policies |
| ecs | `{prefix}_ecs.tf` | ECS cluster + task definitions + services + IAM roles |
| lambda | `{prefix}_lambda.tf` | Lambda functions + IAM roles + log groups. If multiple functions: one file each |
| apigw | `{prefix}_api_gateway.tf` | API Gateway + stages + integrations |
| stepfunctions | `{prefix}_step_functions.tf` | State machines + IAM roles |
| messaging | `{prefix}_messaging.tf` | SQS + SNS + EventBridge + Kinesis + MSK |
| identity | `{prefix}_iam.tf` | IAM roles + policies NOT paired with a specific service |
| secrets | `{prefix}_secrets.tf` | Secrets Manager + SSM Parameter Store |
| kms | `{prefix}_kms.tf` | KMS keys + aliases |
| security | `{prefix}_security.tf` | WAF + Shield + ACM PCA |
| cognito | `{prefix}_cognito.tf` | Cognito user pools + identity pools |
| ml | `{prefix}_ml.tf` | SageMaker endpoints + models + notebook instances |
| analytics | `{prefix}_analytics.tf` | Redshift + OpenSearch + Glue + Athena |
| monitoring | `{prefix}_monitoring.tf` | CloudWatch log groups + alarms + dashboards + CloudTrail |

### Merge rule (same as Azure)

If a category has only 1-2 simple resources AND is NOT one of {compute, networking, rds, aurora, kubernetes, ecs, lambda}, merge into `main.tf` instead of creating a separate file.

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

Derive meaningful names from EC2 instance tags:
- Instance Name tag contains `web` → `{prefix}_web_server.tf`
- Instance Name tag contains `api` → `{prefix}_api_server.tf`
- Instance Name tag contains `bastion` or `jump` → `{prefix}_bastion.tf`
- Instance Name tag contains `worker` → `{prefix}_worker.tf`
- No hint → `{prefix}_compute.tf`
- Multiple instances with different roles → each gets its own file

---

## Sub-resource Discovery

After listing top-level tagged resources, discover these sub-resources:

| Parent Resource | Sub-resource | Discovery Command |
|----------------|-------------|-------------------|
| VPC | Subnets | `aws ec2 describe-subnets --filters Name=vpc-id,Values={vpc_id}` |
| VPC | Route Tables | `aws ec2 describe-route-tables --filters Name=vpc-id,Values={vpc_id}` |
| VPC | Security Groups | `aws ec2 describe-security-groups --filters Name=vpc-id,Values={vpc_id}` |
| VPC | Internet Gateways | `aws ec2 describe-internet-gateways --filters Name=attachment.vpc-id,Values={vpc_id}` |
| VPC | NAT Gateways | `aws ec2 describe-nat-gateways --filter Name=vpc-id,Values={vpc_id}` |
| S3 Bucket | Versioning config | `aws s3api get-bucket-versioning --bucket {name}` |
| S3 Bucket | Encryption config | `aws s3api get-bucket-encryption --bucket {name}` |
| S3 Bucket | Lifecycle rules | `aws s3api get-bucket-lifecycle-configuration --bucket {name}` |
| S3 Bucket | Policy | `aws s3api get-bucket-policy --bucket {name}` |
| RDS Instance | Parameter group | `aws rds describe-db-instances --db-instance-identifier {id}` → `DBParameterGroups` |
| RDS Cluster | Cluster instances | `aws rds describe-db-clusters --db-cluster-identifier {id}` → `DBClusterMembers` |
| EKS Cluster | Node groups | `aws eks list-nodegroups --cluster-name {name}` |
| EKS Cluster | Fargate profiles | `aws eks list-fargate-profiles --cluster-name {name}` |
| EKS Cluster | OIDC provider | `aws eks describe-cluster --name {name}` → `identity.oidc.issuer` |
| ECS Cluster | Services | `aws ecs list-services --cluster {name}` |
| ECS Service | Task definition | From service describe → `taskDefinition` ARN |
| Lambda Function | Layers | `aws lambda get-function --function-name {name}` → `Layers` |
| Lambda Function | Event source mappings | `aws lambda list-event-source-mappings --function-name {name}` |
| ALB | Target Groups | `aws elbv2 describe-target-groups --load-balancer-arn {arn}` |
| ALB | Listeners | `aws elbv2 describe-listeners --load-balancer-arn {arn}` |
| ALB | Listener Rules | `aws elbv2 describe-rules --listener-arn {arn}` |
| ElastiCache Cluster | Replication Group | Check if `ReplicationGroupId` is set |
| SQS Queue | Queue attributes | `aws sqs get-queue-attributes --queue-url {url} --attribute-names All` |
| KMS Key | Key aliases | `aws kms list-aliases --key-id {key_id}` |
| ECR Repository | Lifecycle policy | `aws ecr get-lifecycle-policy --repository-name {name}` |

---

## Noise Filter

Skip these resource types — they are auto-managed or not infrastructure:

| ARN Pattern | Reason |
|------------|--------|
| `ec2:dhcp-options/*` | Auto-created with VPC, not infrastructure |
| `ec2:network-interface/*` | Attached to instances, generated by TF |
| `ec2:snapshot/*` | Point-in-time backup, not infrastructure |
| `ec2:image/*` (own AMIs) | Build artifacts, not infrastructure |
| `lambda:layer-version:*` | Lambda layers (keep function, skip layer ARNs unless authored) |
| `execute-api:*` | API Gateway stage ARNs — sub-resources of API |
| `cloudwatch:insight-rule/*` | Auto-created |
| `config:config-rule/*` | Org-level, skip unless user explicitly manages |
| `backup:backup-plan/*` | Skip unless backup strategy is part of scope |
| `guardduty:detector/*` | Org-level security, skip |
| Default VPC and its resources | Recognized by `isDefault=true`; never manage in Terraform |

**Conditional noise — keep if dependent resources exist:**
| Type | Keep if... |
|------|-----------|
| `logs:log-group:*` | Lambda, ECS, EKS, or API Gateway is present |
| `cloudwatch:alarm:*` | User explicitly wants monitoring (ask) |
| `iam:role/*` | Attached to a discovered compute/serverless resource |
| `cloudtrail:trail/*` | Org-level compliance — ask user |

---

## Cross-Account Reference Detection

For each discovered resource, check if it references resources in other AWS accounts or cross-region:

```bash
# VPC peering — check requester vs accepter account
aws ec2 describe-vpc-peering-connections --query 'VpcPeeringConnections[].{RequesterVpc:RequesterVpcInfo.VpcId, AccepterAccount:AccepterVpcInfo.OwnerId}'

# Cross-region replication (S3, RDS, etc.)
aws s3api get-bucket-replication --bucket {name}
```

If a cross-account reference is found, ask user:
- "Resource X references Y in account Z. Should I: (a) Create a similar resource in this account, or (b) Reference the existing one via data source?"

---

## Non-Idempotent Resource Registry

Resources in this section **cannot be identically replicated** when moving a POC to a new environment. During Phase 3 Step 6, flag all discovered resources that appear here. Surface them in Phase 3.5 AWS Non-Idempotent Resolution before generating any code.

### Category 1: Globally Unique Names (S3)

S3 bucket names are **globally unique across ALL AWS accounts and all regions**. A POC bucket name is almost certainly taken — by you, a colleague, or someone else on the internet.

| Resource | Constraint | Detection | Resolution |
|----------|-----------|-----------|------------|
| `aws_s3_bucket` | Unique across ALL accounts globally | `aws s3api head-bucket --bucket {name}` → 404 = available, 403 = taken by another account, 200 = taken by you | Auto-generate: `{name}-{env}` or `{prefix}-{short-uuid}`. BLOCKER if POC bucket is in same account (would conflict with state copy) |
| S3 bucket ARN in policies | Bucket policy ARNs hardcode the bucket name | `aws s3api get-bucket-policy --bucket {name}` | Update all `Resource` ARN references to new name in generated code |

### Category 2: Elastic IP Addresses

Elastic IPs are pool-assigned. You cannot reserve the same IP that was on the POC.

| Resource | What Changes | Detection | User Prompt |
|----------|-------------|-----------|-------------|
| `aws_eip` | POC's EIP (`{ip}`) cannot be reserved. New environment gets a different IP from the pool | `aws ec2 describe-addresses --filters "Name=tag:{tag_key},Values={tag_value}" --query 'Addresses[*].{IP:PublicIp,AllocationId:AllocationId}'` | WARNING: "EIP `{ip}` cannot be reused. A new IP will be allocated. If this IP is in any firewall allowlists or DNS A records, those must be updated after apply." Add to POST_APPLY_CHECKLIST.md |
| NAT Gateway EIP | Same constraint | Same detection via `describe-nat-gateways` | Same warning |

### Category 3: AWS-Assigned DNS Names

AWS auto-generates DNS names that embed resource IDs or hashes. These change every time a resource is created from scratch.

| Resource | DNS Pattern | Detection | User Impact |
|----------|------------|-----------|-------------|
| `aws_lb` (ALB/NLB) | `{name}-{hash}.{region}.elb.amazonaws.com` | `aws elbv2 describe-load-balancers --query 'LoadBalancers[*].DNSName'` | WARNING: DNS name changes. CNAME/Alias records pointing to this LB must be updated. |
| `aws_cloudfront_distribution` | `{distribution-id}.cloudfront.net` | `aws cloudfront list-distributions --query 'DistributionList.Items[*].DomainName'` | WARNING: CloudFront domain changes. All CNAME/Alias DNS records must be updated. |
| `aws_api_gateway_stage` | `{api-id}.execute-api.{region}.amazonaws.com/{stage}` | `aws apigatewayv2 get-apis --query 'Items[*].ApiEndpoint'` | WARNING: API Gateway URL changes. All client configurations pointing to this endpoint must be updated. |
| `aws_eks_cluster` OIDC URL | `oidc.eks.{region}.amazonaws.com/id/{cluster-hash}` | `aws eks describe-cluster --name {name} --query 'cluster.identity.oidc.issuer'` | BLOCKER: All IAM role trust policies using this OIDC issuer URL (IRSA) will break. New trust policies must use the new cluster OIDC URL. Auto-update in generated IAM role trust policies. |
| `aws_rds_instance` endpoint | `{id}.{hash}.{region}.rds.amazonaws.com` | `aws rds describe-db-instances --query 'DBInstances[*].Endpoint.Address'` | WARNING: RDS endpoint changes. All application connection strings must be updated. |
| `aws_rds_cluster` endpoint | `{id}.cluster-{hash}.{region}.rds.amazonaws.com` | `aws rds describe-db-clusters --query 'DBClusters[*].Endpoint'` | WARNING: Aurora cluster endpoint changes. Also update reader endpoint. |
| `aws_elasticache_replication_group` endpoint | `{id}.{hash}.{region}.cache.amazonaws.com` | `aws elasticache describe-replication-groups --query 'ReplicationGroups[*].NodeGroups[*].PrimaryEndpoint'` | WARNING: ElastiCache endpoint changes. All application cache connection strings must be updated. |
| `aws_opensearch_domain` endpoint | `{id}.{region}.es.amazonaws.com` | `aws opensearch describe-domain --domain-name {name} --query 'DomainStatus.Endpoints'` | WARNING: OpenSearch endpoint changes. All Kibana/application endpoints must be updated. |
| `aws_msk_cluster` bootstrap brokers | `b-{n}.{name}.{hash}.c{n}.kafka.{region}.amazonaws.com:9092` | `aws kafka get-bootstrap-brokers --cluster-arn {arn}` | WARNING: MSK broker addresses change. All Kafka producer/consumer configs must be updated. |
| `aws_ecr_repository` URI | `{account}.dkr.ecr.{region}.amazonaws.com/{name}` | `aws ecr describe-repositories --query 'repositories[*].repositoryUri'` | INFO: ECR URI is account+region specific. If replicating to same account+region, name conflict. If different account/region, URI changes — update all container image references. |
| `aws_cognito_user_pool` endpoint | `cognito-idp.{region}.amazonaws.com/{user-pool-id}` | `aws cognito-idp list-user-pools --max-results 20 --query 'UserPools[*].Id'` | WARNING: User Pool ID changes. All OAuth2 client configs, app integrations, and JWT issuer URLs must be updated. |

### Category 4: TLS Certificates (ACM)

ACM certificates require DNS or email validation. The validation CNAME/TXT records are unique per certificate — they must be re-added to your DNS provider every time a new cert is issued.

| Resource | What Changes | Detection | User Impact |
|----------|-------------|-----------|-------------|
| `aws_acm_certificate` | New cert = new validation CNAME record | `aws acm list-certificates --query 'CertificateSummaryList[*].{ARN:CertificateArn,Domain:DomainName}'` | BLOCKER if cert is for a domain you control: "ACM cert for `{domain}` requires re-validation. A new DNS CNAME record will be generated and must be added to your DNS provider." Add to POST_APPLY_CHECKLIST.md. |
| ACM cert ARN in resources | ALB listeners, CloudFront distributions hardcode the cert ARN | References in LB listeners, CF distributions | Auto-update: generated code must reference new cert ARN, not POC cert ARN |

### Category 5: Route 53

Route 53 hosted zones get new nameservers on creation. Any domain registered elsewhere must be re-delegated to the new NS records.

| Resource | What Changes | Detection | User Impact |
|----------|-------------|-----------|-------------|
| `aws_route53_zone` NS records | New hosted zone = different set of 4 NS servers | `aws route53 list-hosted-zones-by-name --query 'HostedZones[*].{Name:Name,Id:Id}'` | WARNING: "Hosted zone for `{domain}` will have new NS records. Update your domain registrar to delegate to the new nameservers after apply." Add to POST_APPLY_CHECKLIST.md |
| Route 53 record values | A/CNAME records pointing to ALB/CloudFront/API GW must reference new DNS names | `aws route53 list-resource-record-sets --hosted-zone-id {id}` | Auto-update: generated records should use `aws_lb.{name}.dns_name` references, not hardcoded values |

### Category 6: Secrets Manager (Soft-Delete Window)

Deleted secrets are retained for a 7–30 day recovery window. You **cannot create a new secret with the same name** while the old one is in the recovery window.

| Resource | Constraint | Detection | Resolution |
|----------|-----------|-----------|------------|
| `aws_secretsmanager_secret` | Name blocked for 7–30 days after deletion | `aws secretsmanager describe-secret --secret-id {name} 2>/dev/null \| jq .DeletedDate` | If blocked: auto-append `-{env}` suffix. Or user can force-delete with `aws secretsmanager delete-secret --secret-id {name} --force-delete-without-recovery`. Add warning to POST_APPLY_CHECKLIST.md if suffix used. |
| SSM Parameter Store | No soft-delete — names are immediately reusable | — | INFO only |

### Category 7: KMS Keys

KMS key aliases are account+region unique. Key IDs and ARNs change with every new key.

| Resource | What Changes | Detection | User Impact |
|----------|-------------|-----------|-------------|
| `aws_kms_key` ARN | New key = new ARN. All encrypted resources reference the key ARN. | `aws kms list-keys --query 'Keys[*].KeyArn'` | WARNING: Resources encrypted with the POC KMS key cannot be decrypted with the new key. Do NOT copy encrypted data without re-encrypting. |
| `aws_kms_alias` | Alias must be unique in account+region | `aws kms list-aliases --query 'Aliases[*].AliasName'` | If alias name conflicts: rename with `-{env}` suffix. |

### Category 8: Immutable Post-Creation Properties

These properties **cannot be changed after resource creation without destroy/recreate**. Capture the exact POC values and hardcode them in generated HCL with `# IMMUTABLE` comments.

| Resource | Immutable Property | Detection | In HCL |
|----------|-------------------|-----------|--------|
| `aws_dynamodb_table` | `hash_key`, `range_key`, `billing_mode` (PAY_PER_REQUEST↔PROVISIONED migration is limited) | `aws dynamodb describe-table --table-name {name} --query 'Table.{HashKey:KeySchema[?KeyType==HASH].AttributeName,RangeKey:KeySchema[?KeyType==RANGE].AttributeName}'` | Hardcode as `hash_key = "{value}" # IMMUTABLE` |
| `aws_sqs_queue` FIFO | FIFO queue names MUST end in `.fifo`. Cannot convert standard↔FIFO. | `aws sqs get-queue-attributes --queue-url {url} --attribute-names FifoQueue` | `name = "{name}.fifo" # IMMUTABLE — FIFO queues must end in .fifo` |
| `aws_ecs_task_definition` | `network_mode` is immutable per family. Cannot change from `awsvpc` to `bridge`. | `aws ecs describe-task-definition --task-definition {family} --query 'taskDefinition.networkMode'` | `network_mode = "{value}" # IMMUTABLE — changing requires new task definition family` |
| `aws_cognito_user_pool` | `alias_attributes`, `username_attributes` cannot be changed after creation | `aws cognito-idp describe-user-pool --user-pool-id {id} --query 'UserPool.{Alias:AliasAttributes,Username:UsernameAttributes}'` | Hardcode with `# IMMUTABLE` |
| `aws_rds_instance` | `engine`, `db_name` (for some engines), `port` (if changed from default during initial creation in a specific way) | `aws rds describe-db-instances --query 'DBInstances[*].{Engine:Engine,DBName:DBName,Port:Endpoint.Port}'` | Match POC exactly: `engine = "{value}" # match POC — version upgrades are separate operations` |
| `aws_eks_cluster` | `kubernetes_network_config.service_ipv4_cidr`, `encryption_config` (once enabled, cannot disable) | `aws eks describe-cluster --name {name} --query 'cluster.kubernetesNetworkConfig'` | `service_ipv4_cidr = "{value}" # IMMUTABLE` |
| `aws_opensearch_domain` | `engine_version` cannot be downgraded (only upgraded) | `aws opensearch describe-domain --domain-name {name} --query 'DomainStatus.EngineVersion'` | `engine_version = "{value}" # IMMUTABLE — upgrades only, no downgrade` |
| `aws_kinesis_stream` | `shard_count` can scale but the stream type (ON_DEMAND vs PROVISIONED) has constraints | `aws kinesis describe-stream-summary --stream-name {name} --query 'StreamDescriptionSummary.StreamModeDetails'` | Match POC: `stream_mode_details { stream_mode = "{value}" } # match POC mode` |

---

## IAM Permission Matrix

Check BEFORE code generation. Present as a table during pre-flight.

### Terraform IAM Role Requirements (per resource type)

The Terraform execution role (the IAM role or user running Terraform) needs these permissions. This is different from the resource's own IAM role.

| Resource Category | Minimum IAM Actions | Quota Check | Common Blockers |
|---|---|---|---|
| EC2 instance | `ec2:RunInstances`, `ec2:TerminateInstances`, `ec2:DescribeInstances` + full EC2 describe | vCPU On-Demand Standard limit | Instance type availability in AZ |
| VPC + Networking | `ec2:CreateVpc`, `ec2:CreateSubnet`, `ec2:CreateRouteTable`, `ec2:CreateInternetGateway`, `ec2:CreateNatGateway` | VPC per region (default 5), Elastic IPs (default 5) | CIDR conflicts with existing VPCs |
| Security Groups | `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress` | SG rules per group (default 60 inbound) | None typical |
| S3 Bucket | `s3:CreateBucket`, `s3:PutBucket*`, `s3:GetBucket*`, `s3:DeleteBucket` | 100 buckets per account (soft, requestable) | **Name globally unique** — check before generating |
| RDS | `rds:CreateDBInstance`, `rds:DescribeDBInstances`, `rds:DeleteDBInstance` | DB instances per region (default 40), vCPUs per instance class | Instance class not available in AZ |
| Aurora | `rds:CreateDBCluster`, `rds:CreateDBClusterParameterGroup` | Same as RDS | Multi-AZ requires 2+ subnets in different AZs |
| DynamoDB | `dynamodb:CreateTable`, `dynamodb:DescribeTable` | Table count (default 2500) | None typical |
| ElastiCache | `elasticache:CreateCacheCluster`, `elasticache:CreateReplicationGroup` | Nodes per cluster, node type availability | Multi-AZ requires subnet group with 2+ AZs |
| EKS cluster | `eks:CreateCluster`, `eks:DescribeCluster`, `iam:CreateRole`, `iam:AttachRolePolicy` | vCPU limits for node groups | Service-linked role may need creation |
| EKS node group | `ec2:RunInstances`, `autoscaling:CreateAutoScalingGroup` | EC2 vCPU per family | Node instance type availability in AZ |
| ECR | `ecr:CreateRepository`, `ecr:SetRepositoryPolicy` | Repositories per region (soft limit) | None typical |
| ECS | `ecs:CreateCluster`, `ecs:RegisterTaskDefinition`, `iam:PassRole` | Task count per cluster | Fargate CPU/memory combinations are fixed |
| Lambda | `lambda:CreateFunction`, `lambda:UpdateFunctionCode`, `iam:PassRole` | Concurrent executions (default 1000/region) | Package size (50MB zipped, 250MB unzipped) |
| ALB | `elasticloadbalancing:CreateLoadBalancer`, `ec2:DescribeSubnets` | ALBs per region (default 50) | Requires 2+ subnets in different AZs |
| API Gateway | `apigateway:*` | REST APIs per region (default 600), HTTP APIs per region (default 600) | None typical |
| CloudFront | `cloudfront:CreateDistribution` | Distributions per account (default 200) | ACM cert must be in us-east-1 |
| Route 53 | `route53:CreateHostedZone`, `route53:ChangeResourceRecordSets` | Hosted zones per account (default 500) | None typical |
| ACM certificate | `acm:RequestCertificate` | Certs per account per region (default 2500) | DNS validation requires Route 53 access |
| KMS key | `kms:CreateKey`, `kms:PutKeyPolicy` | Keys per region per account (default 10000) | None typical |
| Secrets Manager | `secretsmanager:CreateSecret`, `secretsmanager:PutSecretValue` | Secrets per account per region (default 500000) | **Soft-deleted secrets block name reuse** (7–30 day recovery window) |
| IAM role | `iam:CreateRole`, `iam:AttachRolePolicy`, `iam:PassRole` | Roles per account (default 1000) | IAM is global; check account-wide limit |
| SQS | `sqs:CreateQueue`, `sqs:SetQueueAttributes` | Queues per account per region (default 1,000,000 standard, 30 FIFO) | FIFO queue name must end in `.fifo` |
| SNS | `sns:CreateTopic`, `sns:SetTopicAttributes` | Topics per account per region (default 100,000) | None typical |
| Kinesis | `kinesis:CreateStream`, `kinesis:DescribeStream` | Shards per account per region (default 500) | Shard count affects cost significantly |
| MSK (Kafka) | `kafka:CreateCluster`, `ec2:CreateNetworkInterface` | Brokers per cluster, instance types | Requires 2–3 subnets in different AZs |
| EFS | `elasticfilesystem:CreateFileSystem`, `elasticfilesystem:CreateMountTarget` | File systems per region (default 1000) | None typical |
| SageMaker | `sagemaker:CreateNotebookInstance`, `sagemaker:CreateEndpoint` | ml.* instance type quotas (separate from EC2) | Instance type not available in region |
| Bedrock | `bedrock:CreateProvisionedModelThroughput` | Model availability per region | **Not all models in all regions** |
| CloudFront + S3 | Additionally: `s3:PutBucketPolicy` for OAC policy | See S3 + CloudFront | OAC requires bucket policy update |
| State S3 Bucket | `s3:*` on state bucket, `dynamodb:GetItem/PutItem/DeleteItem` on lock table | See S3 | Always create in the SAME region as resources |
| State DynamoDB | `dynamodb:CreateTable` on lock table | None | Table name must match backend config exactly |

### Quota Check Commands

```bash
# EC2 vCPU On-Demand Standard (most instance types)
aws service-quotas get-service-quota \
  --service-code ec2 \
  --quota-code L-1216C47A \
  --query 'Quota.{name:QuotaName, value:Value}' --output json

# EC2 current vCPU usage
aws ec2 describe-account-attributes \
  --attribute-names supported-platforms max-instances

# VPCs per region (default 5)
aws service-quotas get-service-quota --service-code vpc --quota-code L-F678F1CE
aws ec2 describe-vpcs --query 'length(Vpcs)'

# Elastic IPs per region (default 5)
aws service-quotas get-service-quota --service-code ec2 --quota-code L-0263D0A3
aws ec2 describe-addresses --query 'length(Addresses)'

# ALBs per region (default 50)
aws service-quotas get-service-quota --service-code elasticloadbalancing --quota-code L-53DA6B97
aws elbv2 describe-load-balancers --query 'length(LoadBalancers)'

# Lambda concurrent executions (default 1000)
aws service-quotas get-service-quota --service-code lambda --quota-code L-B99A9384
aws lambda get-account-settings --query 'ConcurrentExecutions'

# RDS instances per region (default 40)
aws service-quotas get-service-quota --service-code rds --quota-code L-7B6409FD
aws rds describe-account-attributes --query 'AccountQuotas[?AccountQuotaName==`DBInstances`]'

# IAM roles per account (default 1000)
aws service-quotas get-service-quota --service-code iam --quota-code L-FE177D64
aws iam get-account-summary --query 'SummaryMap.Roles'

# Secrets Manager secrets (soft-deleted name check)
aws secretsmanager list-secrets --include-planned-deletion \
  --query 'SecretList[?DeletedDate!=null].{Name:Name, DeletedDate:DeletedDate}'

# S3 bucket name check
aws s3api head-bucket --bucket {bucket_name} 2>&1
# 404 = name available, 403 = name taken by another account, 200 = taken by you

# Service availability in region
aws ssm get-parameters-by-path --path /aws/service/global-infrastructure/regions/{region}/services/ \
  --query 'Parameters[].Name'
```

---

## AWS Region Short Codes

| AWS Region | Short Code |
|-----------|-----------|
| us-east-1 | use1 |
| us-east-2 | use2 |
| us-west-1 | usw1 |
| us-west-2 | usw2 |
| eu-west-1 | euw1 |
| eu-west-2 | euw2 |
| eu-west-3 | euw3 |
| eu-central-1 | euc1 |
| eu-north-1 | eun1 |
| ap-southeast-1 | apse1 |
| ap-southeast-2 | apse2 |
| ap-northeast-1 | apne1 |
| ap-northeast-2 | apne2 |
| ap-south-1 | aps1 |
| ap-east-1 | ape1 |
| ca-central-1 | cac1 |
| sa-east-1 | sae1 |
| me-south-1 | mes1 |
| af-south-1 | afs1 |

---

## Naming Conventions

| Resource | Convention | Max Length | Restrictions |
|---------|-----------|-----------|-------------|
| S3 bucket | `{type}-{prefix}-{region_short}-{env}` | 63 | Lowercase, hyphens only, globally unique |
| EC2 instance | `{type}-{prefix}-{region_short}-{env}` | 255 (Name tag) | Via Name tag |
| RDS instance | `{type}-{prefix}-{region_short}-{env}` | 63 | Lowercase, hyphens only |
| Lambda function | `{type}-{prefix}-{region_short}-{env}` | 64 | Hyphens and underscores OK |
| EKS cluster | `{type}-{prefix}-{region_short}-{env}` | 100 | Alphanumeric and hyphens |
| KMS key | Named via alias: `alias/{prefix}-{resource}-{env}` | 256 | Must start with `alias/` |
| IAM role | `role-{prefix}-{service}-{env}` | 64 | No spaces |
| ECR repo | `{prefix}/{service}` | 256 | Lowercase, hyphens, underscores, slashes |
| SQS queue | `{type}-{prefix}-{region_short}-{env}` | 80 | FIFO must end in `.fifo` |
| State S3 bucket | `st-{prefix}-{region_short}-tfstate` | 63 | No underscores in bucket names |
| State DDB table | `ddb-{prefix}-tfstate-lock` | 255 | N/A |

---

## Unmapped Type Resolution

If an AWS resource type is NOT in the Type Registry above:

**Step 1: Parse the ARN service field**
- `arn:aws:{service}:{region}:{account}:{resource-type}/{id}` → service = AWS service name

**Step 2: Derive TF resource name**
Most AWS services follow: `aws_{service}_{resource_type}` in snake_case
- `s3` + `bucket` → `aws_s3_bucket`
- `elasticloadbalancing` + `loadbalancer` → `aws_lb`
- `sagemaker` + `endpoint` → `aws_sagemaker_endpoint`

**Step 3: Verify the TF resource exists**
```bash
terraform providers schema -json | python3 -c "
import json, sys
schema = json.load(sys.stdin)
resources = schema['provider_schemas']['registry.terraform.io/hashicorp/aws']['resource_schemas']
target = '{derived_tf_type}'
if target in resources:
    attrs = resources[target]['block']['attributes']
    print(f'Found {target} with {len(attrs)} attributes')
    for name, attr in sorted(attrs.items()):
        req = 'REQUIRED' if attr.get('required') else 'optional'
        print(f'  {name}: {attr.get(\"type\", \"complex\")} ({req})')
else:
    print(f'{target} NOT FOUND in provider')
    print('Partial matches:')
    for r in resources:
        if '{service}' in r:
            print(f'  {r}')
"
```

**Step 4: If TF resource does NOT exist**
Add to `unmapped_resources.tf`:
```hcl
# Resource: {name}
# ARN:      {arn}
# Service:  {aws_service}
# Status:   No Terraform aws provider resource exists for this type
```
