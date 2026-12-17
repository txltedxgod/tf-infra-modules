# tf-infra-modules

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/tf-infra-modules/actions/workflows/terraform-lint.yml/badge.svg)](https://github.com/txltedxgod/tf-infra-modules/actions/workflows/terraform-lint.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Набір перевикористовуваних модулів **Terraform** для **AWS**, що охоплює мережу (`aws-vpc`), керований Kubernetes (`aws-eks`) та PostgreSQL (`aws-rds-postgres`).

## Ключові особливості

- **Чітка структура на HCL** — основні компоненти зосереджені в `modules/ (aws-eks, aws-rds-postgres, aws-vpc)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CFG[Шаблони та змінні] --> TOOL[IaC / Валідація CLI]
    TOOL --> INFRA[Цільове середовище]
```

## Структура проєкту

```text
modules/ (aws-eks, aws-rds-postgres, aws-vpc)
```

## Швидкий старт

```bash
terraform fmt -check -recursive
```

## Тестування

```bash
for d in modules/*; do terraform -chdir="$d" init -backend=false && terraform -chdir="$d" validate; done
```

## Ліцензія

[MIT](LICENSE)
