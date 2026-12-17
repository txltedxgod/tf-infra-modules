# tf-infra-modules

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/tf-infra-modules/actions/workflows/terraform-lint.yml/badge.svg)](https://github.com/txltedxgod/tf-infra-modules/actions/workflows/terraform-lint.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Reusable **Terraform** infrastructure modules for **AWS**, covering networking (`aws-vpc`), managed Kubernetes (`aws-eks`), and PostgreSQL (`aws-rds-postgres`).

## Highlights

- **Focused HCL codebase** — structured around `modules/ (aws-eks, aws-rds-postgres, aws-vpc)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CFG[Templates & Variables] --> TOOL[IaC / Validation CLI]
    TOOL --> INFRA[Target Environment]
```

## Project layout

```text
modules/ (aws-eks, aws-rds-postgres, aws-vpc)
```

## Quick start

```bash
terraform fmt -check -recursive
```

## Testing

```bash
for d in modules/*; do terraform -chdir="$d" init -backend=false && terraform -chdir="$d" validate; done
```

## License

[MIT](LICENSE)
