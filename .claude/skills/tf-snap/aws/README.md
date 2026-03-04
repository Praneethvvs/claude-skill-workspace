# AWS Support

AWS resource discovery and Terraform code generation is fully supported using a tag-based approach.

## How AWS Discovery Works

AWS has no "resource group" concept. tf-snap identifies AWS resources using **tags**. You provide a tag key and value (e.g., `Project=tax-prediction`) and the skill discovers all resources bearing that tag using the AWS Resource Groups Tagging API, supplemented by service-specific APIs for resources that don't appear in the tagging API (VPC sub-resources, S3 buckets, IAM roles).

```bash
# Primary discovery command
aws resourcegroupstaggingapi get-resources \
  --tag-filters Key={tag_key},Values={tag_value} \
  --query 'ResourceTagMappingList[].ResourceARN'
```

## Supported Resource Types

See [resource-mappings.md](resource-mappings.md) for the full type registry.

### Compute
- EC2 instances, launch templates, Auto Scaling Groups

### Containers & Kubernetes
- EKS clusters + node groups + OIDC provider (IRSA)
- ECS Fargate clusters + task definitions + services
- ECR repositories

### Serverless
- Lambda functions + IAM roles + CloudWatch log groups
- API Gateway v2 (HTTP APIs) + Lambda integrations
- Step Functions state machines

### Networking
- VPC + subnets + internet gateways + NAT gateways + route tables
- Security groups, network ACLs
- ALB/NLB + target groups + listeners
- CloudFront distributions + OAC
- Route 53 hosted zones
- ACM certificates
- Transit Gateway, VPN, Direct Connect

### Storage
- S3 buckets (versioning, encryption, lifecycle, public access block, bucket policy)
- EFS file systems + mount targets + access points
- FSx file systems

### Databases
- RDS (PostgreSQL, MySQL, MSSQL, Oracle) + parameter groups + subnet groups
- Aurora clusters + instances
- DynamoDB tables
- ElastiCache (Redis/Memcached) + replication groups
- Redshift clusters
- OpenSearch domains

### Identity & Security
- IAM roles + policies
- Secrets Manager
- SSM Parameter Store
- KMS keys + aliases
- WAFv2 web ACLs
- Cognito user pools + identity pools

### Messaging & Events
- SQS queues (standard + FIFO)
- SNS topics + subscriptions
- EventBridge rules + event buses
- Kinesis streams + Firehose
- MSK (Kafka) clusters
- Amazon MQ brokers

### Monitoring
- CloudWatch log groups, alarms, dashboards
- CloudTrail trails

### AI & ML
- SageMaker endpoints, models, notebook instances
- Bedrock provisioned throughput

### Analytics
- Glue databases + crawlers + jobs
- Athena workgroups
- EMR clusters

## State Backend

S3 + DynamoDB lock table — equivalent to Azure Storage Account backend.

```
State S3 bucket:     st-{prefix}-{region_short}-tfstate
DynamoDB lock table: ddb-{prefix}-tfstate-lock
State key:           {prefix}/{env}.tfstate
```

## CI/CD

| Platform | Template |
|---------|---------|
| GitHub Actions (OIDC — recommended) | [githubactions/templates.md](../githubactions/templates.md) |
| GitHub Actions (static keys) | [githubactions/templates.md](../githubactions/templates.md) |
| AWS CodePipeline + CodeBuild | [codepipeline/templates.md](../codepipeline/templates.md) |

## Authentication

| Method | Description | Security |
|--------|-------------|---------|
| OIDC IAM Role | GitHub Actions assumes IAM role via OIDC. No long-lived credentials. | Best |
| CodePipeline IAM Role | CodeBuild uses IAM role. No credentials to manage. | Best (for CodePipeline) |
| IAM User + Access Keys | Long-lived keys stored as GitHub secrets. | Acceptable |

## Region Short Codes

| Region | Short | Region | Short |
|--------|-------|--------|-------|
| us-east-1 | use1 | eu-west-1 | euw1 |
| us-east-2 | use2 | eu-west-2 | euw2 |
| us-west-1 | usw1 | eu-central-1 | euc1 |
| us-west-2 | usw2 | ap-southeast-1 | apse1 |
| ca-central-1 | cac1 | ap-northeast-1 | apne1 |

## Files in This Directory

| File | Purpose |
|------|---------|
| `resource-mappings.md` | AWS ARN pattern → Terraform resource registry, IAM permission matrix, quota commands |
| `hcl-templates.md` | Style guide, static file templates (provider/backend/variables), 10 complex resource templates |
| `README.md` | This file |
