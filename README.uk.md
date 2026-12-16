# tf-infra-modules

[English](README.md) · [Українська](README.uk.md)

Набір перевикористовуваних модулів **Terraform** для **AWS**, що охоплює мережу (`aws-vpc`), керований Kubernetes (`aws-eks`) та PostgreSQL (`aws-rds-postgres`).

---

## Структура репозиторію

```text
modules/
├── aws-vpc/           # VPC, публічні й приватні підмережі, IGW, один NAT Gateway, таблиці маршрутів
├── aws-eks/           # Кластер EKS, IAM-ролі, OIDC-провайдер, керована група вузлів
└── aws-rds-postgres/  # Шифрований інстанс PostgreSQL RDS, subnet group, security group
```

Усі модулі розраховані на **Terraform >= 1.7.0** та провайдер **hashicorp/aws >= 5.0** (зафіксовано у `versions.tf` кожного модуля).

## Огляд модулів

### `modules/aws-vpc`
- Створює `aws_vpc` із підтримкою DNS.
- Розгортає публічні та приватні підмережі у вказаних `availability_zones` (кількість зон має збігатися з довжиною `public_subnet_cidrs` та `private_subnet_cidrs`).
- Підключає Internet Gateway для публічних підмереж і один NAT Gateway у першій публічній підмережі для вихідного трафіку з приватних підмереж.

### `modules/aws-eks`
- Створює `aws_eks_cluster` з IAM-роллю кластера, мережевою конфігурацією та `aws_iam_openid_connect_provider` для IRSA.
- Налаштовує `aws_eks_node_group` із параметрами `instance_types`, `desired_size`, `min_size` та `max_size`.

### `modules/aws-rds-postgres`
- Створює шифрований `aws_db_instance` із PostgreSQL (за замовчуванням `engine_version = "16.1"`, `instance_class = "db.t4g.micro"`).
- За замовчуванням `multi_az = false` і `skip_final_snapshot = true` для економних dev/staging-середовищ; для production задайте `multi_az = true` та `skip_final_snapshot = false`.

## Швидкий старт

Підключіть потрібний модуль у кореневій конфігурації Terraform:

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

## Локальна перевірка

Перевірте форматування та синтаксис усіх модулів локально без звернення до хмарного стейту:

```bash
terraform fmt -check -recursive

for dir in modules/*; do
  terraform -chdir="$dir" init -backend=false -input=false
  terraform -chdir="$dir" validate
done
```

## Ліцензія

[MIT](LICENSE)
