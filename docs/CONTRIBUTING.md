# Contributing to EAGE Intranet

Thank you for your interest in contributing! This guide will help you get started.

## Code of Conduct

Be respectful and professional in all interactions.

## Getting Started

### 1. Fork & Clone
```bash
git clone https://github.com/Martinasare/EAGE-INTRANET.git
cd EAGE-INTRANET
```

### 2. Create Feature Branch
```bash
git checkout -b feature/JIRA-123-description
```

### 3. Set Up Environment
- **Mobile**: `cd mobile && flutter pub get`
- **API**: `cd api && npm install`
- **Infrastructure**: `cd infrastructure && terraform init`

## Development Workflow

### Before Coding
- Check existing issues and PRs
- Create an issue if one doesn't exist
- Link your PR to the issue

### While Coding
- Follow code style guidelines
- Write unit tests for new features
- Update documentation
- Commit frequently with clear messages

### Before Submitting PR
```bash
# Mobile
cd mobile
flutter analyze
flutter test

# API
cd api
npm run lint
npm run test

# Infrastructure
cd infrastructure
terraform validate
terraform plan
```

## Commit Message Format

```
<type>: <subject>

<body>

Fixes #<issue-number>
```

**Types**: feat, fix, docs, style, refactor, test, chore

**Example**:
```
feat: add announcement notifications

- Implement push notification service
- Add notification permissions UI
- Integrate with Supabase real-time

Fixes #123
```

## Pull Request Process

1. Update documentation
2. Add/update tests
3. Ensure all checks pass
4. Request review from team members
5. Address feedback
6. Merge when approved

## Coding Standards

### Mobile (Flutter/Dart)
- Follow [Dart Style Guide](https://dart.dev/guides/language/effective-dart/style)
- Run `dart format` before committing
- Use meaningful variable names
- Write widget tests for UI components

### API (TypeScript/NestJS)
- Follow [NestJS best practices](https://docs.nestjs.com)
- Use ESLint and Prettier
- Write unit tests for services
- Document API endpoints

### Infrastructure (Terraform)
- Use consistent formatting
- Comment complex configurations
- Test in dev environment first
- Document infrastructure changes

## Testing Requirements

- **Mobile**: 80%+ code coverage for critical features
- **API**: Unit + integration tests for all endpoints
- **Infrastructure**: `terraform plan` validation

## Documentation

- Update README.md if adding features
- Update API documentation in Swagger comments
- Add comments for complex logic
- Update ARCHITECTURE.md for major changes

## Review Process

- Minimum 1 approval required
- Code review checks:
  - Code quality
  - Test coverage
  - Documentation
  - Security
  - Performance

## Questions?

- Check existing issues
- Read documentation in `/docs`
- Ask in team discussions

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
