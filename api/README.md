# EAGE Intranet API

A NestJS REST API powering the EAGE Intranet mobile application and WordPress integration.

## Features

- **REST API** - Comprehensive REST endpoints
- **Okta Integration** - OAuth 2.0 authentication via Okta
- **PostgreSQL Database** - Reliable data persistence
- **Supabase Integration** - Real-time features and notifications
- **Role-Based Access Control** - Fine-grained permission management
- **API Documentation** - Swagger/OpenAPI documentation

## Technology Stack

- **NestJS 10.x** - Progressive Node.js framework
- **TypeScript** - Type-safe development
- **PostgreSQL 14+** - Relational database
- **TypeORM** - ORM for database management
- **Supabase** - Backend-as-a-Service platform
- **Passport.js** - Authentication middleware
- **Swagger** - API documentation

## Prerequisites

- Node.js 18.x or higher
- npm 9.x or higher
- PostgreSQL 14+
- Supabase account
- Okta organization

## Getting Started

```bash
git clone https://github.com/eage/eage-intranet-api.git
cd eage-intranet-api
npm install
cp .env.example .env
npm run typeorm migration:run
npm run start:dev
```

## API Endpoints

### Authentication
- `POST /auth/login` - Okta SSO login
- `POST /auth/refresh` - Refresh access token
- `POST /auth/logout` - Logout
- `GET /auth/profile` - Get current user profile

### Users
- `GET /users` - List all users
- `GET /users/:id` - Get user by ID
- `PUT /users/:id` - Update user profile

### Announcements
- `GET /announcements` - List announcements
- `GET /announcements/:id` - Get announcement by ID
- `POST /announcements` - Create announcement (admin)

## Documentation

- [API Documentation](docs/api.md)
- [Database Schema](docs/database.md)
- [Authentication](docs/authentication.md)
- [Setup Guide](docs/setup.md)

## Contributing

1. Create feature branch: `git checkout -b feature/JIRA-123-description`
2. Make changes and test locally
3. Push and create PR
4. Wait for code review approval
5. Merge to develop

## License

MIT License - see [LICENSE](LICENSE) file for details.
