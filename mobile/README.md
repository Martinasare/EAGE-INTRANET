# EAGE Intranet Mobile

A Flutter mobile application for EAGE Intranet, providing employees with access to company announcements, documents, profiles, and internal communications.

## Features

- **Okta Authentication** - Secure SSO integration with Okta
- **Announcements Feed** - Real-time company announcements
- **Document Management** - Access to internal documents and resources
- **User Directory** - Employee profiles and contact information
- **Push Notifications** - Real-time notifications via Supabase
- **Offline Support** - Local caching with Supabase

## Technology Stack

- **Flutter** - Cross-platform mobile framework
- **Material 3** - Material Design 3 components
- **Riverpod** - State management
- **GoRouter** - Navigation and deep linking
- **Dio** - HTTP client
- **Freezed** - Code generation for data classes
- **Flutter Secure Storage** - Secure credential storage

## Prerequisites

- Flutter SDK 3.13.0 or higher
- Dart 3.1.0 or higher
- iOS 12.0+ / Android 7.0+ (API 24+)

## Getting Started

```bash
git clone https://github.com/eage/eage-intranet-mobile.git
cd eage-intranet-mobile
flutter pub get
cp .env.example .env
flutter run
```

## Architecture

Clean Architecture with Feature-based structure:
- **Data Layer** - Repositories and data sources
- **Domain Layer** - Use cases and entities
- **Presentation Layer** - UI and state management

## Contributing

1. Create feature branch: `git checkout -b feature/JIRA-123-description`
2. Make changes and test locally
3. Push and create PR
4. Wait for code review approval
5. Merge to develop

## License

MIT License - see [LICENSE](LICENSE) file for details.
