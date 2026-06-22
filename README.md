# EAGE Intranet - Monorepo

A complete employee engagement platform with Flutter mobile app, NestJS REST API, and Terraform infrastructure.

## 📁 Repository Structure

```
EAGE-INTRANET/
├── mobile/                 # Flutter mobile application
│   ├── lib/               # Flutter source code
│   ├── assets/            # Images, fonts, translations
│   ├── test/              # Unit and widget tests
│   ├── pubspec.yaml       # Flutter dependencies
│   └── README.md          # Mobile app documentation
│
├── api/                    # NestJS REST API
│   ├── src/               # TypeScript source code
│   ├── test/              # Unit and integration tests
│   ├── package.json       # Node.js dependencies
│   └── README.md          # API documentation
│
├── infrastructure/         # Terraform & Supabase
│   ├── terraform/         # Infrastructure as Code
│   ├── supabase/          # Database migrations & functions
│   ├── scripts/           # Deployment scripts
│   └── README.md          # Infrastructure documentation
│
└── docs/                   # Shared documentation
    ├── ARCHITECTURE.md    # System architecture
    ├── SETUP.md           # Project setup guide
    └── CONTRIBUTING.md    # Contribution guidelines
```

## 🚀 Quick Start

### Prerequisites
- **Mobile**: Flutter 3.13+, Dart 3.1+
- **API**: Node.js 18+, npm 9+
- **Infrastructure**: Terraform 1.5+, AWS CLI

### Setup

**1. Clone Repository**
```bash
git clone https://github.com/Martinasare/EAGE-INTRANET.git
cd EAGE-INTRANET
```

**2. Mobile App**
```bash
cd mobile
flutter pub get
cp .env.example .env
flutter run
```

**3. API Server**
```bash
cd api
npm install
cp .env.example .env
npm run start:dev
```

**4. Infrastructure**
```bash
cd infrastructure
terraform -v
# See infrastructure/README.md for setup
```

## 📱 Mobile App (Flutter)

**Technology**: Flutter, Material 3, Riverpod, GoRouter, Dio

**Features**:
- Okta SSO authentication
- Real-time announcements
- Document management
- User directory
- Push notifications
- Offline support

[→ Mobile Documentation](./mobile/README.md)

## 🔌 API (NestJS)

**Technology**: NestJS, TypeScript, PostgreSQL, Supabase

**Features**:
- REST API endpoints
- OAuth 2.0 (Okta) integration
- Role-based access control
- Swagger documentation
- Real-time capabilities

[→ API Documentation](./api/README.md)

## 🏗️ Infrastructure (Terraform)

**Technology**: Terraform, Supabase, AWS, GitHub Actions

**Features**:
- Managed PostgreSQL database
- Infrastructure as Code
- CI/CD pipelines
- Multi-environment setup (dev, staging, prod)

[→ Infrastructure Documentation](./infrastructure/README.md)

## 🌿 Git Workflow

### Branches
- `main` - Production-ready code
- `develop` - Development branch
- `staging` - Staging environment
- `feature/*` - Feature branches

### Development Workflow
```bash
# Create feature branch
git checkout -b feature/JIRA-123-description

# Make changes, commit
git add .
git commit -m "feat: add new feature"

# Push to remote
git push origin feature/JIRA-123-description

# Create pull request on GitHub
# Wait for review and approval
# Merge to develop
```

## 📋 Project Structure

### Mobile App
```
mobile/
├── lib/
│   ├── config/          # App configuration
│   ├── core/            # Shared services & utilities
│   ├── features/        # Feature modules
│   ├── providers/       # Riverpod state management
│   └── routing/         # GoRouter navigation
├── assets/              # Images, fonts, translations
├── test/                # Tests
└── pubspec.yaml         # Dependencies
```

### API
```
api/
├── src/
│   ├── config/          # Configuration
│   ├── common/          # Shared utilities
│   ├── auth/            # Authentication module
│   ├── users/           # User management
│   ├── announcements/   # Announcements module
│   ├── documents/       # Document management
│   ├── notifications/   # Notifications
│   └── database/        # Database config
├── test/                # Tests
└── package.json         # Dependencies
```

### Infrastructure
```
infrastructure/
├── terraform/
│   ├── environments/    # dev, staging, production
│   └── modules/         # Reusable modules
├── supabase/
│   ├── migrations/      # Database migrations
│   ├── functions/       # Edge Functions
│   └── policies/        # RLS policies
└── scripts/             # Helper scripts
```

## 🔑 Environment Setup

Copy environment files from examples:

```bash
# Mobile
cp mobile/.env.example mobile/.env

# API
cp api/.env.example api/.env

# Infrastructure
cp infrastructure/.env.example infrastructure/.env
```

Edit each `.env` file with your credentials:
- Okta configuration
- Supabase credentials
- Database connection strings
- AWS credentials
- API endpoints

## 🧪 Testing

### Mobile App
```bash
cd mobile
flutter test                 # Run all tests
flutter test --coverage     # Generate coverage report
```

### API
```bash
cd api
npm run test               # Run tests
npm run test:cov          # Coverage report
npm run test:e2e          # E2E tests
```

## 🚢 Deployment

### Development
```bash
cd infrastructure
terraform apply -var-file=environments/dev/terraform.tfvars
```

### Staging
```bash
cd infrastructure
terraform apply -var-file=environments/staging/terraform.tfvars
```

### Production
```bash
cd infrastructure
terraform apply -var-file=environments/prod/terraform.tfvars
```

## 📚 Documentation

- [Architecture Overview](./docs/ARCHITECTURE.md)
- [Setup Guide](./docs/SETUP.md)
- [Contributing Guidelines](./docs/CONTRIBUTING.md)
- [Mobile App Guide](./mobile/README.md)
- [API Guide](./api/README.md)
- [Infrastructure Guide](./infrastructure/README.md)

## 🛠️ CI/CD Pipelines

Automated workflows run on:
- **Pull Requests**: Lint, test, analyze
- **Merge to Main**: Build, test coverage, deploy to production
- **Merge to Staging**: Deploy to staging environment

See `.github/workflows/` for configuration.

## 📞 Support

For issues and questions:
1. Check relevant README in each folder
2. Review [Contributing Guidelines](./docs/CONTRIBUTING.md)
3. Create GitHub issue with detailed description

## 📄 License

MIT License - see [LICENSE](./LICENSE) file

## 👥 Team

- **Mobile**: Flutter development team
- **API**: Backend development team
- **Infrastructure**: DevOps team

---

## Next Steps

1. ✅ Clone repository
2. ✅ Set up environment files
3. ✅ Install dependencies
4. ✅ Start development!

**Happy coding!** 🚀
