# tf-infra-modules

[English](README.md) · [Українська](README.uk.md)

Reusable **Terraform** infrastructure modules for **AWS**, covering networking (`aws-vpc`), managed Kubernetes (`aws-eks`), and PostgreSQL (`aws-rds-postgres`).

---

## Repository structure

```text
modules/
├── aws-vpc/           # VPC, public/private subnets, IGW, single NAT Gateway, route tables
├── aws-eks/           # EKS cluster, IAM roles, OIDC provider, managed node group
└── aws-rds-postgres/  # Encrypted PostgreSQL RDS instance, subnet group, security group
```

Each module targets **Terraform >= 1.7.0** and **hashicorp/aws >= 5.0** (declared in each module's `versions.tf`).

## Modules overview

### `modules/aws-vpc`
- Provisions an `aws_vpc` with DNS support/hostnames enabled.
- Creates public and private subnets across the provided `availability_zones` (ensure `length(availability_zones)` matches `length(public_subnet_cidrs)` and `length(private_subnet_cidrs)`).
- Attaches an Internet Gateway for public subnets and a single NAT Gateway in the first public subnet for private egress.

### `modules/aws-eks`
- Creates an `aws_eks_cluster` with cluster IAM role, VPC config, and an `aws_iam_openid_connect_provider` for IRSA.
- Provisions an `aws_eks_node_group` with configurable `instance_types`, `desired_size`, `min_size`, and `max_size`.

### `modules/aws-rds-postgres`
- Creates an encrypted `aws_db_instance` running PostgreSQL (default `engine_version = "16.1"`, `instance_class = "db.t4g.micro"`).
- Defaults to `multi_az = false` and `skip_final_snapshot = true` for cost-effective staging/dev setups; set `multi_az = true` and `skip_final_snapshot = false` in production.

## Quick Start

Reference any module from your root Terraform configuration:

```hcl
module "vpc" {
  source = "./modules/aws-vpc"

  environment          = "staging"
  vpc_cidr             = "10.0.0.0/16"
  availability_zones   = ["eu-central-1a", "eu-central-1b"]
  public_subnet_cidrs  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs = ["10.0.10.0/24", "10.0.20.0/24"]
}

module "postgres" {
  source = "./modules/aws-rds-postgres"

  identifier              = "app-staging-pg"
  vpc_id                  = module.vpc.vpc_id
  subnet_ids              = module.vpc.private_subnet_ids
  master_password         = var.db_password
  multi_az                = false
  skip_final_snapshot     = true
}
```

## Local Validation

Format and validate all modules locally without touching cloud state:

```bash
terraform fmt -check -recursive

for dir in modules/*; do
  terraform -chdir="$dir" init -backend=false -input=false
  terraform -chdir="$dir" validate
done
```

## License

[MIT](LICENSE)
