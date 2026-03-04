# AWS HCL Templates & Code Generation Guide

This file has four sections:
1. **Style Guide** — formatting rules for ALL generated AWS HCL
2. **Static File Templates** — files every AWS project gets (provider.tf, backend.tf, etc.)
3. **Complex Resource Templates** — pre-built patterns for resources that WILL fail dynamic generation
4. **Dynamic Generation** — how to generate HCL for everything NOT in the complex list

---

## Section 1: Style Guide

Follow these rules for ALL generated Terraform code targeting AWS.

### Attribute alignment
Pad attribute values with spaces so `=` signs align within a resource block:
```hcl
resource "aws_s3_bucket" "example" {
  bucket = var.example_bucket_name

  tags = local.common_tags
}

resource "aws_s3_bucket_versioning" "example" {
  bucket = aws_s3_bucket.example.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

### Variable attribute order
`type` → `description` → `default` → `sensitive` → `validation`

### Section headers in variables.tf and tfvars
28-hash borders. 2 blank lines between sections:
```hcl
############################
# AWS CORE
############################

variable "aws_region" {
  type        = string
  description = "AWS region to deploy resources"
}


############################
# PROJECT
############################
```

### Resource separation
- Blank line between resources
- Blank line before nested blocks within a resource
- `tags = local.common_tags` as last attribute (before closing brace), separated by blank line
- Exception: resources using `default_tags` in provider do NOT need explicit `tags` on each resource; use explicit `tags` only for resource-specific tags that differ from defaults

### AWS-specific: `default_tags` in provider
The AWS provider supports `default_tags` which applies tags to ALL resources automatically. Use this instead of `tags = local.common_tags` on every resource:

```hcl
# In provider.tf — tags applied to ALL resources automatically
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = local.common_tags
  }
}
```

Resources that need ADDITIONAL tags (beyond common_tags) can still use:
```hcl
tags = {
  Role = "primary"   # merged with default_tags automatically
}
```

Resources that DON'T support tags (IAM inline policies, Lambda layers) — skip tags silently.

### Sensitive variables
Password and secret variables MUST use `sensitive = true`:
```hcl
variable "db_password" {
  type        = string
  description = "RDS master password"
  sensitive   = true
}
```

### Lifecycle blocks on production resources
Production databases, S3 buckets, and KMS keys MUST have:
```hcl
lifecycle {
  prevent_destroy = true
}
```
Apply ONLY to `prod` environment variables based on `var.environment == "prod"` — use `count` or `dynamic` to conditionally include.

---

## Section 2: Static File Templates

These files are created for EVERY AWS project.

### versions.tf

```hcl
terraform {
  required_version = "~> {terraform_version}"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> {aws_provider_version}"
    }
  }
}
```

Default: latest stable Terraform (`~> 1.9`) and AWS provider (`~> 5.0`).

### provider.tf

```hcl
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = local.common_tags
  }
}

# Additional provider alias for us-east-1 (required for CloudFront ACM certs)
# Uncomment ONLY if CloudFront is present
# provider "aws" {
#   alias  = "us_east_1"
#   region = "us-east-1"
# }
```

### backend.tf

Always an empty S3 backend block. Configuration is injected per-environment via `.tfbackend` files:

```hcl
terraform {
  backend "s3" {}
}
```

### {env}.tfbackend

One file per environment in `tfbackend/` directory:

```hcl
bucket         = "{state_bucket_name}"
key            = "{prefix}/{env}.tfstate"
region         = "{aws_region}"
dynamodb_table = "{state_lock_table_name}"
encrypt        = true
```

- `state_bucket_name`: `st-{prefix}-{region_short}-tfstate`
- `state_lock_table_name`: `ddb-{prefix}-tfstate-lock`
- `key`: e.g., `taxpred/dev.tfstate` — unique per project + env

### main.tf

```hcl
# =============================================================================
# Data Sources
# =============================================================================

data "aws_caller_identity" "current" {}

data "aws_region" "current" {}

data "aws_availability_zones" "available" {
  state = "available"
}
```

Add additional data sources as needed during code generation (e.g., `aws_ami` for EC2, `aws_iam_policy_document` for IAM).

### variables.tf

```hcl
############################
# AWS CORE
############################

variable "aws_region" {
  type        = string
  description = "AWS region to deploy resources"
}

variable "aws_account_id" {
  type        = string
  description = "AWS account ID"
}


############################
# PROJECT
############################

variable "project_name" {
  type        = string
  description = "Full project name (used in tags and descriptions)"
}

variable "prefix" {
  type        = string
  description = "Short project prefix for resource naming (e.g., taxpred)"
}

variable "environment" {
  type        = string
  description = "Deployment environment (dev, staging, prod)"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}


############################
# TAGS
############################

variable "author" {
  type        = string
  description = "Author or team responsible for this infrastructure"
}

variable "created_date" {
  type        = string
  description = "Date infrastructure was created (YYYY-MM-DD)"
}
```

Add resource-specific variables in their own section blocks (e.g., `# COMPUTE`, `# DATABASE`).

### locals.tf

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Project     = var.project_name
    Author      = var.author
    CreatedDate = var.created_date
    ManagedBy   = "terraform"
  }

  # Region short code — used in resource names
  region_short = {
    "us-east-1"      = "use1"
    "us-east-2"      = "use2"
    "us-west-1"      = "usw1"
    "us-west-2"      = "usw2"
    "eu-west-1"      = "euw1"
    "eu-west-2"      = "euw2"
    "eu-central-1"   = "euc1"
    "ap-southeast-1" = "apse1"
    "ap-northeast-1" = "apne1"
    "ap-south-1"     = "aps1"
    "ca-central-1"   = "cac1"
  }[var.aws_region]

  # Resource name prefix: {prefix}-{region_short}-{env}
  name_prefix = "${var.prefix}-${local.region_short}-${var.environment}"
}
```

### outputs.tf

```hcl
output "aws_account_id" {
  description = "AWS account ID"
  value       = data.aws_caller_identity.current.account_id
}

output "aws_region" {
  description = "AWS region"
  value       = data.aws_region.current.name
}
```

Add one output per top-level resource. Mark sensitive outputs with `sensitive = true`.

### .terraform-version

```
{terraform_version}
```

Pin to the same version as `required_version` lower bound (e.g., `1.9.0`).

### .gitignore

```
.terraform/
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
.terraformrc
terraform.rc
*.tfvars.json
```

**Commit these** (DO NOT gitignore):
- `.terraform.lock.hcl` — pins provider checksums for reproducible builds
- `tfbackend/` — pipeline needs backend config files

### {env}.tfvars

One file per environment in `tfvars/` directory:

```hcl
############################
# AWS CORE
############################

aws_region     = "{aws_region}"
aws_account_id = "{account_id}"


############################
# PROJECT
############################

project_name = "{project_name}"
prefix       = "{prefix}"
environment  = "{env}"


############################
# TAGS
############################

author       = "{author_email}"
created_date = "{YYYY-MM-DD}"


############################
# {RESOURCE_CATEGORY}
############################

# Resource-specific variables populated based on naming choice:
# Automatic: {type}-{prefix}-{region_short}-{env}
# Manual: # TODO: set {resource_name}
```

---

## Section 3: Complex Resource Templates

These resources require pre-built templates because dynamic generation will miss mandatory nested blocks, cross-resource dependencies, or AWS-specific quirks.

---

### Template 1: VPC + Subnets + IGW + Route Tables + NAT Gateway

**Read from POC (tag-based):**
```bash
# Get VPC details
aws ec2 describe-vpcs --filters "Name=tag:{tag_key},Values={tag_value}" \
  --query 'Vpcs[].{VpcId:VpcId, Cidr:CidrBlock, DnsHostnames:EnableDnsHostnames, DnsSupport:EnableDnsSupport}'

# Get subnets
aws ec2 describe-subnets --filters "Name=vpc-id,Values={vpc_id}" \
  --query 'Subnets[].{SubnetId:SubnetId, Cidr:CidrBlock, Az:AvailabilityZone, Public:MapPublicIpOnLaunch}'

# Classify: if MapPublicIpOnLaunch = true → public subnet, else → private

# Get NAT Gateway
aws ec2 describe-nat-gateways --filter "Name=vpc-id,Values={vpc_id}" \
  --query 'NatGateways[].{Id:NatGatewayId, SubnetId:SubnetId, AllocationId:NatGatewayAddresses[0].AllocationId}'

# Get Internet Gateway
aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values={vpc_id}" \
  --query 'InternetGateways[].InternetGatewayId'
```

**HCL template ({prefix}_networking.tf):**
```hcl
# =============================================================================
# {PREFIX} VPC + Networking
# Resources: aws_vpc, aws_subnet (public + private), aws_internet_gateway,
#            aws_eip, aws_nat_gateway, aws_route_table, aws_route_table_association
# Reason:    Core networking layer — all networking resources belong together.
#            VPC must exist before subnets, IGW, and NAT GW.
# =============================================================================

resource "aws_vpc" "{prefix}_vpc" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true
}

# Public subnets — one per AZ
resource "aws_subnet" "{prefix}_public" {
  count = length(var.public_subnet_cidrs)

  vpc_id                  = aws_vpc.{prefix}_vpc.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  map_public_ip_on_launch = true
}

# Private subnets — one per AZ
resource "aws_subnet" "{prefix}_private" {
  count = length(var.private_subnet_cidrs)

  vpc_id            = aws_vpc.{prefix}_vpc.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = data.aws_availability_zones.available.names[count.index]
}

resource "aws_internet_gateway" "{prefix}_igw" {
  vpc_id = aws_vpc.{prefix}_vpc.id
}

# EIP for NAT Gateway — one per NAT GW
resource "aws_eip" "{prefix}_nat" {
  count  = var.enable_nat_gateway ? 1 : 0
  domain = "vpc"

  depends_on = [aws_internet_gateway.{prefix}_igw]
}

resource "aws_nat_gateway" "{prefix}_nat" {
  count = var.enable_nat_gateway ? 1 : 0

  allocation_id = aws_eip.{prefix}_nat[0].id
  subnet_id     = aws_subnet.{prefix}_public[0].id

  depends_on = [aws_internet_gateway.{prefix}_igw]
}

# Public route table
resource "aws_route_table" "{prefix}_public" {
  vpc_id = aws_vpc.{prefix}_vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.{prefix}_igw.id
  }
}

resource "aws_route_table_association" "{prefix}_public" {
  count = length(aws_subnet.{prefix}_public)

  subnet_id      = aws_subnet.{prefix}_public[count.index].id
  route_table_id = aws_route_table.{prefix}_public.id
}

# Private route table (with NAT GW if enabled)
resource "aws_route_table" "{prefix}_private" {
  vpc_id = aws_vpc.{prefix}_vpc.id

  dynamic "route" {
    for_each = var.enable_nat_gateway ? [1] : []
    content {
      cidr_block     = "0.0.0.0/0"
      nat_gateway_id = aws_nat_gateway.{prefix}_nat[0].id
    }
  }
}

resource "aws_route_table_association" "{prefix}_private" {
  count = length(aws_subnet.{prefix}_private)

  subnet_id      = aws_subnet.{prefix}_private[count.index].id
  route_table_id = aws_route_table.{prefix}_private.id
}
```

**Variables to add:**
```hcl
variable "vpc_cidr"             { type = string; description = "VPC CIDR block" }
variable "public_subnet_cidrs"  { type = list(string); description = "CIDR blocks for public subnets" }
variable "private_subnet_cidrs" { type = list(string); description = "CIDR blocks for private subnets" }
variable "enable_nat_gateway"   { type = bool; default = true; description = "Create NAT Gateway for private subnets" }
```

---

### Template 2: EKS Cluster + Node Groups + OIDC Provider

**Read from POC:**
```bash
aws eks describe-cluster --name {cluster_name} \
  --query 'cluster.{version:version, roleArn:roleArn, vpcConfig:resourcesVpcConfig, logging:logging}'
aws eks list-nodegroups --cluster-name {cluster_name}
aws eks describe-nodegroup --cluster-name {cluster_name} --nodegroup-name {ng_name} \
  --query 'nodegroup.{instanceTypes:instanceTypes, scalingConfig:scalingConfig, diskSize:diskSize, amiType:amiType}'
```

**HCL template ({prefix}_eks.tf):**
```hcl
# =============================================================================
# {PREFIX} EKS Cluster + Node Groups
# Resources: aws_eks_cluster, aws_eks_node_group, aws_iam_role (cluster + node),
#            aws_iam_role_policy_attachment, aws_iam_openid_connect_provider
# Reason:    EKS IAM roles are mandatory prerequisites; OIDC provider enables
#            IRSA (IAM Roles for Service Accounts).
# =============================================================================

# IAM Role for EKS Control Plane
resource "aws_iam_role" "{prefix}_eks_cluster" {
  name = "role-{prefix}-eks-cluster-{env}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "eks.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "{prefix}_eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.{prefix}_eks_cluster.name
}

# EKS Cluster
resource "aws_eks_cluster" "{prefix}" {
  name     = var.eks_cluster_name
  version  = var.eks_version
  role_arn = aws_iam_role.{prefix}_eks_cluster.arn

  vpc_config {
    subnet_ids              = concat(aws_subnet.{prefix}_public[*].id, aws_subnet.{prefix}_private[*].id)
    endpoint_private_access = true
    endpoint_public_access  = true
  }

  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]

  depends_on = [aws_iam_role_policy_attachment.{prefix}_eks_cluster_policy]
}

# OIDC Provider for IRSA
data "tls_certificate" "{prefix}_eks" {
  url = aws_eks_cluster.{prefix}.identity[0].oidc[0].issuer
}

resource "aws_iam_openid_connect_provider" "{prefix}_eks" {
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = [data.tls_certificate.{prefix}_eks.certificates[0].sha1_fingerprint]
  url             = aws_eks_cluster.{prefix}.identity[0].oidc[0].issuer
}

# IAM Role for EKS Node Groups
resource "aws_iam_role" "{prefix}_eks_nodes" {
  name = "role-{prefix}-eks-nodes-{env}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ec2.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "{prefix}_eks_worker_node" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.{prefix}_eks_nodes.name
}

resource "aws_iam_role_policy_attachment" "{prefix}_eks_cni" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.{prefix}_eks_nodes.name
}

resource "aws_iam_role_policy_attachment" "{prefix}_eks_ecr_readonly" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.{prefix}_eks_nodes.name
}

# Node Group (one per node group discovered in POC)
resource "aws_eks_node_group" "{prefix}_default" {
  cluster_name    = aws_eks_cluster.{prefix}.name
  node_group_name = var.eks_node_group_name
  node_role_arn   = aws_iam_role.{prefix}_eks_nodes.arn
  subnet_ids      = aws_subnet.{prefix}_private[*].id

  instance_types = var.eks_node_instance_types
  disk_size      = var.eks_node_disk_size
  ami_type       = var.eks_node_ami_type

  scaling_config {
    desired_size = var.eks_node_desired
    max_size     = var.eks_node_max
    min_size     = var.eks_node_min
  }

  update_config {
    max_unavailable = 1
  }

  depends_on = [
    aws_iam_role_policy_attachment.{prefix}_eks_worker_node,
    aws_iam_role_policy_attachment.{prefix}_eks_cni,
    aws_iam_role_policy_attachment.{prefix}_eks_ecr_readonly,
  ]
}
```

**Additional provider required:** Add `tls` provider to `versions.tf`:
```hcl
tls = {
  source  = "hashicorp/tls"
  version = "~> 4.0"
}
```

---

### Template 3: RDS (PostgreSQL or MySQL) + Subnet Group + Parameter Group

**Read from POC:**
```bash
aws rds describe-db-instances --db-instance-identifier {id} \
  --query 'DBInstances[0].{engine:Engine, engineVersion:EngineVersion, instanceClass:DBInstanceClass,
           multiAZ:MultiAZ, storage:AllocatedStorage, storageType:StorageType,
           encrypted:StorageEncrypted, port:Endpoint.Port, backupRetention:BackupRetentionPeriod}'
```

**HCL template ({prefix}_rds.tf):**
```hcl
# =============================================================================
# {PREFIX} RDS {Engine} Database
# Resources: aws_db_instance, aws_db_subnet_group, aws_db_parameter_group,
#            aws_security_group (db)
# Reason:    Subnet group and parameter group are prerequisites for the DB instance.
#            Security group scopes access from compute layer.
# =============================================================================

resource "aws_security_group" "{prefix}_rds" {
  name        = "sg-{prefix}-rds-{env}"
  description = "Security group for {prefix} RDS {engine} instance"
  vpc_id      = aws_vpc.{prefix}_vpc.id

  ingress {
    description = "Allow DB port from app layer"
    from_port   = var.db_port
    to_port     = var.db_port
    protocol    = "tcp"
    # Scope to specific SG or CIDR — adjust per POC
    cidr_blocks = [var.vpc_cidr]
  }
}

resource "aws_db_subnet_group" "{prefix}" {
  name        = "subgrp-{prefix}-rds-{env}"
  description = "{prefix} RDS subnet group"
  subnet_ids  = aws_subnet.{prefix}_private[*].id
}

resource "aws_db_parameter_group" "{prefix}" {
  name        = "pg-{prefix}-{engine}-{env}"
  family      = var.db_parameter_family  # e.g. "postgres16" or "mysql8.0"
  description = "{prefix} {engine} parameter group"
}

resource "aws_db_instance" "{prefix}" {
  identifier = var.db_instance_identifier

  engine         = var.db_engine          # "postgres" or "mysql"
  engine_version = var.db_engine_version  # e.g. "16.2"
  instance_class = var.db_instance_class  # e.g. "db.t3.medium"

  username = var.db_username
  password = var.db_password

  allocated_storage     = var.db_allocated_storage
  max_allocated_storage = var.db_max_allocated_storage
  storage_type          = "gp3"
  storage_encrypted     = true

  db_subnet_group_name   = aws_db_subnet_group.{prefix}.name
  parameter_group_name   = aws_db_parameter_group.{prefix}.name
  vpc_security_group_ids = [aws_security_group.{prefix}_rds.id]

  multi_az               = var.db_multi_az
  backup_retention_period = var.db_backup_retention
  deletion_protection    = var.environment == "prod" ? true : false
  skip_final_snapshot    = var.environment == "prod" ? false : true
  final_snapshot_identifier = var.environment == "prod" ? "${var.db_instance_identifier}-final-snapshot" : null

  apply_immediately = var.environment != "prod"
}
```

---

### Template 4: Aurora Cluster + Instances

**Read from POC:**
```bash
aws rds describe-db-clusters --db-cluster-identifier {id} \
  --query 'DBClusters[0].{engine:Engine, engineVersion:EngineVersion,
           members:DBClusterMembers[].DBInstanceIdentifier}'
```

**HCL template ({prefix}_aurora.tf):**
```hcl
# =============================================================================
# {PREFIX} Aurora {Engine} Cluster
# Resources: aws_rds_cluster, aws_rds_cluster_instance (×N),
#            aws_db_subnet_group, aws_rds_cluster_parameter_group, aws_security_group
# Reason:    Aurora cluster and instances are interdependent; subnet and
#            parameter groups are required prerequisites.
# =============================================================================

resource "aws_security_group" "{prefix}_aurora" {
  name        = "sg-{prefix}-aurora-{env}"
  description = "Security group for {prefix} Aurora cluster"
  vpc_id      = aws_vpc.{prefix}_vpc.id

  ingress {
    from_port   = var.aurora_port
    to_port     = var.aurora_port
    protocol    = "tcp"
    cidr_blocks = [var.vpc_cidr]
  }
}

resource "aws_db_subnet_group" "{prefix}_aurora" {
  name       = "subgrp-{prefix}-aurora-{env}"
  subnet_ids = aws_subnet.{prefix}_private[*].id
}

resource "aws_rds_cluster_parameter_group" "{prefix}" {
  name   = "cpg-{prefix}-aurora-{env}"
  family = var.aurora_parameter_family  # e.g. "aurora-postgresql16"
}

resource "aws_rds_cluster" "{prefix}" {
  cluster_identifier = var.aurora_cluster_identifier

  engine         = var.aurora_engine          # "aurora-postgresql" or "aurora-mysql"
  engine_version = var.aurora_engine_version

  master_username = var.aurora_master_username
  master_password = var.aurora_master_password

  db_subnet_group_name            = aws_db_subnet_group.{prefix}_aurora.name
  db_cluster_parameter_group_name = aws_rds_cluster_parameter_group.{prefix}.name
  vpc_security_group_ids          = [aws_security_group.{prefix}_aurora.id]

  backup_retention_period = var.aurora_backup_retention
  deletion_protection     = var.environment == "prod" ? true : false
  skip_final_snapshot     = var.environment == "prod" ? false : true
  storage_encrypted       = true

  lifecycle {
    ignore_changes = [master_password]
  }
}

resource "aws_rds_cluster_instance" "{prefix}" {
  count = var.aurora_instance_count

  identifier         = "${var.aurora_cluster_identifier}-${count.index + 1}"
  cluster_identifier = aws_rds_cluster.{prefix}.id
  instance_class     = var.aurora_instance_class
  engine             = aws_rds_cluster.{prefix}.engine
  engine_version     = aws_rds_cluster.{prefix}.engine_version
}
```

---

### Template 5: ALB + Target Groups + Listeners + Security Group

**Read from POC:**
```bash
aws elbv2 describe-load-balancers --names {alb_name} \
  --query 'LoadBalancers[0].{scheme:Scheme, type:Type, subnets:AvailabilityZones[].SubnetId}'
aws elbv2 describe-listeners --load-balancer-arn {alb_arn}
aws elbv2 describe-target-groups --load-balancer-arn {alb_arn}
```

**HCL template ({prefix}_alb.tf):**
```hcl
# =============================================================================
# {PREFIX} Application Load Balancer
# Resources: aws_lb, aws_lb_target_group, aws_lb_listener, aws_security_group (alb)
# Reason:    ALB and its target groups and listeners must be provisioned together.
# =============================================================================

resource "aws_security_group" "{prefix}_alb" {
  name        = "sg-{prefix}-alb-{env}"
  description = "Security group for {prefix} ALB"
  vpc_id      = aws_vpc.{prefix}_vpc.id

  ingress {
    description = "HTTPS from internet"
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "HTTP redirect"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_lb" "{prefix}" {
  name               = var.alb_name
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.{prefix}_alb.id]
  subnets            = aws_subnet.{prefix}_public[*].id

  enable_deletion_protection = var.environment == "prod" ? true : false
}

resource "aws_lb_target_group" "{prefix}_app" {
  name        = "tg-{prefix}-app-{env}"
  port        = var.app_port
  protocol    = "HTTP"
  vpc_id      = aws_vpc.{prefix}_vpc.id
  target_type = "ip"  # "ip" for Fargate, "instance" for EC2

  health_check {
    enabled             = true
    healthy_threshold   = 2
    unhealthy_threshold = 3
    timeout             = 5
    interval            = 30
    path                = var.health_check_path
    matcher             = "200"
  }
}

# HTTP → HTTPS redirect
resource "aws_lb_listener" "{prefix}_http" {
  load_balancer_arn = aws_lb.{prefix}.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type = "redirect"

    redirect {
      port        = "443"
      protocol    = "HTTPS"
      status_code = "HTTP_301"
    }
  }
}

# HTTPS listener → target group
resource "aws_lb_listener" "{prefix}_https" {
  load_balancer_arn = aws_lb.{prefix}.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-2021-06"
  certificate_arn   = var.acm_certificate_arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.{prefix}_app.arn
  }
}
```

---

### Template 6: Lambda Function + IAM Role + CloudWatch Log Group

**Read from POC:**
```bash
aws lambda get-function --function-name {name} \
  --query 'Configuration.{runtime:Runtime, handler:Handler, memory:MemorySize,
           timeout:Timeout, role:Role, vpcConfig:VpcConfig, envVars:Environment}'
```

**HCL template ({prefix}_lambda.tf):**
```hcl
# =============================================================================
# {PREFIX} Lambda Function: {function_name}
# Resources: aws_lambda_function, aws_iam_role, aws_iam_role_policy_attachment,
#            aws_cloudwatch_log_group
# Reason:    IAM role and log group are required before Lambda can execute.
# =============================================================================

resource "aws_cloudwatch_log_group" "{prefix}_{function_slug}" {
  name              = "/aws/lambda/${var.{prefix}_lambda_function_name}"
  retention_in_days = var.log_retention_days
}

resource "aws_iam_role" "{prefix}_{function_slug}_lambda" {
  name = "role-{prefix}-{function_slug}-lambda-{env}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "{prefix}_{function_slug}_basic" {
  role       = aws_iam_role.{prefix}_{function_slug}_lambda.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
}

# Add VPC execution policy if Lambda is in VPC:
# resource "aws_iam_role_policy_attachment" "{prefix}_{function_slug}_vpc" {
#   role       = aws_iam_role.{prefix}_{function_slug}_lambda.name
#   policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaVPCAccessExecutionRole"
# }

resource "aws_lambda_function" "{prefix}_{function_slug}" {
  function_name = var.{prefix}_lambda_function_name
  role          = aws_iam_role.{prefix}_{function_slug}_lambda.arn

  runtime  = var.{prefix}_lambda_runtime   # e.g. "python3.12", "nodejs20.x"
  handler  = var.{prefix}_lambda_handler   # e.g. "index.handler"
  filename = var.{prefix}_lambda_filename  # or use s3_bucket + s3_key

  memory_size = var.{prefix}_lambda_memory
  timeout     = var.{prefix}_lambda_timeout

  # Uncomment if Lambda is in VPC:
  # vpc_config {
  #   subnet_ids         = aws_subnet.{prefix}_private[*].id
  #   security_group_ids = [aws_security_group.{prefix}_lambda.id]
  # }

  environment {
    variables = {
      ENVIRONMENT = var.environment
      # Add additional environment variables from POC
    }
  }

  depends_on = [
    aws_cloudwatch_log_group.{prefix}_{function_slug},
    aws_iam_role_policy_attachment.{prefix}_{function_slug}_basic,
  ]
}
```

---

### Template 7: ECS Fargate Cluster + Task Definition + Service

**Read from POC:**
```bash
aws ecs describe-clusters --clusters {cluster_name}
aws ecs list-services --cluster {cluster_name}
aws ecs describe-services --cluster {cluster_name} --services {service_name} \
  --query 'services[0].{taskDef:taskDefinition, desiredCount:desiredCount, launchType:launchType}'
aws ecs describe-task-definition --task-definition {task_def_arn} \
  --query 'taskDefinition.{family:family, cpu:cpu, memory:memory, containers:containerDefinitions}'
```

**HCL template ({prefix}_ecs.tf):**
```hcl
# =============================================================================
# {PREFIX} ECS Fargate Cluster + Service
# Resources: aws_ecs_cluster, aws_ecs_task_definition, aws_ecs_service,
#            aws_iam_role (task execution + task), aws_cloudwatch_log_group,
#            aws_security_group (ecs tasks)
# Reason:    ECS IAM roles are mandatory prerequisites for Fargate task execution.
# =============================================================================

resource "aws_ecs_cluster" "{prefix}" {
  name = var.ecs_cluster_name

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# Task execution role (allows ECS to pull images + write logs)
resource "aws_iam_role" "{prefix}_ecs_execution" {
  name = "role-{prefix}-ecs-execution-{env}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "{prefix}_ecs_execution" {
  role       = aws_iam_role.{prefix}_ecs_execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

# Task role (permissions the container app uses)
resource "aws_iam_role" "{prefix}_ecs_task" {
  name = "role-{prefix}-ecs-task-{env}"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_cloudwatch_log_group" "{prefix}_ecs" {
  name              = "/ecs/{prefix}-{env}"
  retention_in_days = var.log_retention_days
}

resource "aws_ecs_task_definition" "{prefix}" {
  family                   = "{prefix}-{env}"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = var.ecs_task_cpu     # e.g. "256", "512", "1024"
  memory                   = var.ecs_task_memory  # e.g. "512", "1024", "2048"

  execution_role_arn = aws_iam_role.{prefix}_ecs_execution.arn
  task_role_arn      = aws_iam_role.{prefix}_ecs_task.arn

  container_definitions = jsonencode([{
    name      = "{prefix}-app"
    image     = var.ecs_container_image
    essential = true

    portMappings = [{
      containerPort = var.app_port
      protocol      = "tcp"
    }]

    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.{prefix}_ecs.name
        "awslogs-region"        = var.aws_region
        "awslogs-stream-prefix" = "ecs"
      }
    }

    environment = [
      { name = "ENVIRONMENT", value = var.environment }
      # Add more environment variables from POC
    ]
  }])
}

resource "aws_security_group" "{prefix}_ecs_tasks" {
  name        = "sg-{prefix}-ecs-tasks-{env}"
  description = "Security group for {prefix} ECS Fargate tasks"
  vpc_id      = aws_vpc.{prefix}_vpc.id

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port       = var.app_port
    to_port         = var.app_port
    protocol        = "tcp"
    security_groups = [aws_security_group.{prefix}_alb.id]  # Only allow traffic from ALB
  }
}

resource "aws_ecs_service" "{prefix}" {
  name            = var.ecs_service_name
  cluster         = aws_ecs_cluster.{prefix}.id
  task_definition = aws_ecs_task_definition.{prefix}.arn
  desired_count   = var.ecs_desired_count
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = aws_subnet.{prefix}_private[*].id
    security_groups  = [aws_security_group.{prefix}_ecs_tasks.id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.{prefix}_app.arn
    container_name   = "{prefix}-app"
    container_port   = var.app_port
  }

  depends_on = [aws_lb_listener.{prefix}_https]
}
```

---

### Template 8: S3 Bucket + Policy + Versioning + Encryption + Lifecycle

**Read from POC:**
```bash
aws s3api get-bucket-versioning --bucket {name}
aws s3api get-bucket-encryption --bucket {name}
aws s3api get-bucket-lifecycle-configuration --bucket {name}
aws s3api get-bucket-policy --bucket {name}
aws s3api get-public-access-block --bucket {name}
```

**HCL template ({prefix}_storage.tf):**
```hcl
# =============================================================================
# {PREFIX} S3 Storage
# Resources: aws_s3_bucket, aws_s3_bucket_versioning,
#            aws_s3_bucket_server_side_encryption_configuration,
#            aws_s3_bucket_lifecycle_configuration, aws_s3_bucket_public_access_block,
#            aws_s3_bucket_policy
# Reason:    S3 bucket configuration is split across multiple resources in AWS
#            provider v4+; all must be managed together.
# =============================================================================

resource "aws_s3_bucket" "{prefix}_{bucket_slug}" {
  bucket = var.{prefix}_{bucket_slug}_bucket_name

  lifecycle {
    prevent_destroy = var.environment == "prod" ? true : false
  }
}

resource "aws_s3_bucket_versioning" "{prefix}_{bucket_slug}" {
  bucket = aws_s3_bucket.{prefix}_{bucket_slug}.id

  versioning_configuration {
    status = var.s3_versioning_enabled ? "Enabled" : "Suspended"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "{prefix}_{bucket_slug}" {
  bucket = aws_s3_bucket.{prefix}_{bucket_slug}.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"  # or "aws:kms" if KMS key is present
      # kms_master_key_id = aws_kms_key.{prefix}.arn  # uncomment for KMS
    }
    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_public_access_block" "{prefix}_{bucket_slug}" {
  bucket = aws_s3_bucket.{prefix}_{bucket_slug}.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "{prefix}_{bucket_slug}" {
  bucket = aws_s3_bucket.{prefix}_{bucket_slug}.id

  rule {
    id     = "expire-old-versions"
    status = "Enabled"

    noncurrent_version_expiration {
      noncurrent_days = 90
    }

    abort_incomplete_multipart_upload {
      days_after_initiation = 7
    }
  }
}
```

---

### Template 9: CloudFront Distribution + S3 Origin + OAC

**Read from POC:**
```bash
aws cloudfront get-distribution --id {distribution_id} \
  --query 'Distribution.DistributionConfig.{origins:Origins, behaviors:CacheBehaviors, defaultBehavior:DefaultCacheBehavior, priceClass:PriceClass}'
```

**HCL template ({prefix}_cloudfront.tf):**
```hcl
# =============================================================================
# {PREFIX} CloudFront Distribution
# Resources: aws_cloudfront_distribution, aws_cloudfront_origin_access_control,
#            aws_s3_bucket_policy (OAC policy)
# Reason:    CloudFront requires S3 OAC and the bucket policy must be updated
#            after distribution is created.
# =============================================================================

resource "aws_cloudfront_origin_access_control" "{prefix}" {
  name                              = "{prefix}-{env}-oac"
  description                       = "OAC for {prefix} CloudFront"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

resource "aws_cloudfront_distribution" "{prefix}" {
  enabled             = true
  default_root_object = var.cloudfront_default_root_object
  price_class         = var.cloudfront_price_class  # PriceClass_100, PriceClass_200, PriceClass_All

  origin {
    domain_name              = aws_s3_bucket.{prefix}_{origin_bucket_slug}.bucket_regional_domain_name
    origin_id                = "s3-{prefix}-origin"
    origin_access_control_id = aws_cloudfront_origin_access_control.{prefix}.id
  }

  default_cache_behavior {
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    target_origin_id       = "s3-{prefix}-origin"
    viewer_protocol_policy = "redirect-to-https"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }

    min_ttl     = 0
    default_ttl = 3600
    max_ttl     = 86400
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    # Use ACM cert (must be in us-east-1) or CloudFront default
    acm_certificate_arn      = var.cloudfront_acm_cert_arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
    # Or use CloudFront default:
    # cloudfront_default_certificate = true
  }
}

# Bucket policy to allow CloudFront OAC
data "aws_iam_policy_document" "{prefix}_cloudfront_oac" {
  statement {
    sid    = "AllowCloudFrontOAC"
    effect = "Allow"

    principals {
      type        = "Service"
      identifiers = ["cloudfront.amazonaws.com"]
    }

    actions   = ["s3:GetObject"]
    resources = ["${aws_s3_bucket.{prefix}_{origin_bucket_slug}.arn}/*"]

    condition {
      test     = "StringEquals"
      variable = "AWS:SourceArn"
      values   = [aws_cloudfront_distribution.{prefix}.arn]
    }
  }
}

resource "aws_s3_bucket_policy" "{prefix}_cloudfront" {
  bucket = aws_s3_bucket.{prefix}_{origin_bucket_slug}.id
  policy = data.aws_iam_policy_document.{prefix}_cloudfront_oac.json
}
```

---

### Template 10: API Gateway v2 (HTTP API) + Lambda Integration

**Read from POC:**
```bash
aws apigatewayv2 get-apis --query 'Items[?ProtocolType==`HTTP`]'
aws apigatewayv2 get-integrations --api-id {api_id}
aws apigatewayv2 get-routes --api-id {api_id}
aws apigatewayv2 get-stages --api-id {api_id}
```

**HCL template ({prefix}_api_gateway.tf):**
```hcl
# =============================================================================
# {PREFIX} API Gateway v2 (HTTP API)
# Resources: aws_apigatewayv2_api, aws_apigatewayv2_stage,
#            aws_apigatewayv2_integration, aws_apigatewayv2_route,
#            aws_lambda_permission (API GW invocation)
# Reason:    API GW integration and routes reference the Lambda function ARN;
#            Lambda permission allows API GW to invoke the function.
# =============================================================================

resource "aws_apigatewayv2_api" "{prefix}" {
  name          = var.api_name
  protocol_type = "HTTP"

  cors_configuration {
    allow_headers = ["content-type", "x-amz-date", "authorization", "x-api-key"]
    allow_methods = ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
    allow_origins = var.cors_allow_origins  # e.g. ["https://app.example.com"]
    max_age       = 300
  }
}

resource "aws_apigatewayv2_stage" "{prefix}" {
  api_id      = aws_apigatewayv2_api.{prefix}.id
  name        = "$default"
  auto_deploy = true

  access_log_settings {
    destination_arn = aws_cloudwatch_log_group.{prefix}_apigw.arn
    format = jsonencode({
      requestId      = "$context.requestId"
      sourceIp       = "$context.identity.sourceIp"
      requestTime    = "$context.requestTime"
      protocol       = "$context.protocol"
      httpMethod     = "$context.httpMethod"
      resourcePath   = "$context.resourcePath"
      routeKey       = "$context.routeKey"
      status         = "$context.status"
      responseLength = "$context.responseLength"
      integrationErrorMessage = "$context.integrationErrorMessage"
    })
  }
}

resource "aws_cloudwatch_log_group" "{prefix}_apigw" {
  name              = "/aws/apigateway/{prefix}-{env}"
  retention_in_days = var.log_retention_days
}

resource "aws_apigatewayv2_integration" "{prefix}" {
  api_id             = aws_apigatewayv2_api.{prefix}.id
  integration_type   = "AWS_PROXY"
  integration_uri    = aws_lambda_function.{prefix}_{function_slug}.invoke_arn
  integration_method = "POST"
}

resource "aws_apigatewayv2_route" "{prefix}_default" {
  api_id    = aws_apigatewayv2_api.{prefix}.id
  route_key = "$default"
  target    = "integrations/${aws_apigatewayv2_integration.{prefix}.id}"
}

resource "aws_lambda_permission" "{prefix}_apigw" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.{prefix}_{function_slug}.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.{prefix}.execution_arn}/*/*"
}
```

---

## Section 4: Dynamic Generation

For resources NOT in Section 3, generate HCL dynamically by reading resource properties from AWS CLI.

### Dynamic Generation Rules

```
1. Read resource properties:
   aws {service} describe-{resource-type}s --{resource-type}-id {id}
   # OR the service-specific equivalent (e.g., aws elbv2 describe-load-balancers)

2. Map AWS API fields → Terraform attributes:
   - Use snake_case for Terraform attribute names
   - Drop read-only fields (ARN, CreatedAt, status fields)
   - Drop fields that reference sub-resources (handle them separately)
   - AWS "Tags" array → use default_tags (already applied via provider)

3. Required-vs-optional fields:
   - Run: terraform providers schema -json | python3 -c "..." to list required attrs
   - Always include all REQUIRED attributes
   - Include OPTIONAL attributes that differ from defaults or are security-relevant

4. Nested blocks:
   - AWS API nested objects → Terraform nested blocks
   - Example: AWS SecurityGroupIds list → security_group_ids attribute (for most)
     or ingress/egress blocks (for aws_security_group itself)

5. References:
   - Resources in the same project → use TF references (e.g., aws_vpc.{prefix}_vpc.id)
   - Shared/external resources → use data sources (e.g., data "aws_vpc" "shared")
   - AMI IDs → always use data "aws_ami" ... to look up by name, NOT hardcoded IDs
   - Account IDs → use data.aws_caller_identity.current.account_id
   - Region → use data.aws_region.current.name or var.aws_region

6. AMI lookup pattern (always use data source, never hardcode):
   data "aws_ami" "{prefix}_app" {
     most_recent = true
     owners      = ["amazon"]  # or specific owner ID
     filter {
       name   = "name"
       values = ["{ami_name_pattern}"]
     }
     filter {
       name   = "virtualization-type"
       values = ["hvm"]
     }
   }

7. IAM policy documents (always use data source):
   data "aws_iam_policy_document" "{prefix}_{role}" {
     statement {
       effect  = "Allow"
       actions = [...]
       resources = [...]
     }
   }
   # Then reference: policy = data.aws_iam_policy_document.{prefix}_{role}.json

8. terraform plan is the safety net — iterate until zero errors
```

### Common Dynamic Generation Pitfalls (AWS-specific)

| Issue | Fix |
|-------|-----|
| Hardcoded AMI ID | Always replace with `data "aws_ami"` lookup |
| Hardcoded account ID | Replace with `data.aws_caller_identity.current.account_id` |
| Hardcoded AZ like `us-east-1a` | Replace with `data.aws_availability_zones.available.names[0]` |
| SQS queue URL in code | Replace with `aws_sqs_queue.{name}.url` |
| Lambda ZIP path | Use local `filename` for POC; document that CI/CD should use S3 |
| Security group self-referencing rule | Use `aws_vpc_security_group_ingress_rule` with `referenced_security_group_id` |
| S3 bucket region constraint | For state bucket: set `bucket_key_enabled = true`; create in same region as resources |
| ElastiCache cluster vs replication group | Always use `aws_elasticache_replication_group` for Redis, even single-node |
| KMS key deletion window | Set `deletion_window_in_days = 30` always; never 7 (too short for prod) |
| RDS snapshot on destroy | `skip_final_snapshot = false` and set `final_snapshot_identifier` for prod |
