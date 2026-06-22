# EAGE Intranet Infrastructure

Infrastructure-as-Code (IaC) configuration for EAGE Intranet using Terraform and Supabase.

## Overview

This repository manages cloud infrastructure, database setup, authentication, and deployment pipelines for the EAGE Intranet ecosystem.

## Technology Stack

- **Terraform 1.5+** - Infrastructure provisioning
- **Supabase** - Managed PostgreSQL & backend services
- **GitHub Actions** - CI/CD pipelines
- **Okta** - Identity and access management

## Prerequisites

- Terraform 1.5+ installed
- AWS Account
- Supabase Project
- GitHub account
- `terraform` CLI configured with AWS credentials

## Directory Structure

```
terraform/
├── environments/
│   ├── dev/       # Development environment
│   ├── staging/   # Staging environment
│   └── prod/      # Production environment
└── modules/
    ├── supabase/  # Supabase configuration
    ├── auth/      # Authentication setup
    └── networking/ # VPC and networking

supabase/
├── migrations/    # Database migrations
├── functions/     # Edge Functions
├── policies/      # RLS policies
└── config.toml    # Supabase configuration

scripts/
├── deploy.sh      # Deployment script
├── validate.sh    # Infrastructure validation
├── backup.sh      # Database backup
└── rollback.sh    # Rollback script
```

## Environment Setup

### Development
```bash
cd terraform/environments/dev
terraform init
terraform plan
terraform apply
```

### Staging
```bash
cd terraform/environments/staging
terraform plan
terraform apply
```

### Production
```bash
cd terraform/environments/prod
terraform plan -out=tfplan
terraform apply tfplan
```

## Supabase Setup

```bash
# Install Supabase CLI
npm install -g supabase

# Link project
supabase link --project-ref your-project-ref

# Run migrations
supabase migration up

# Deploy functions
supabase functions deploy
```

## Contributing

1. Create feature branch: `git checkout -b feature/infra-123`
2. Make infrastructure changes
3. Run `terraform plan` and review output
4. Commit changes with clear messages
5. Create PR with detailed description
6. Wait for CI/CD checks to pass
7. Get approval from infrastructure team
8. Merge to develop

## Documentation

- [Deployment Guide](docs/deployment.md)
- [Infrastructure Details](docs/infrastructure.md)
- [Disaster Recovery](docs/disaster-recovery.md)

## License

MIT License - see [LICENSE](LICENSE) file for details.
