# EAGE Intranet - System Architecture

## Overview

EAGE Intranet is a complete employee engagement platform with three main components:
- **Flutter Mobile Application** - Cross-platform iOS/Android client
- **NestJS REST API** - Backend services and business logic
- **Supabase Infrastructure** - Database, real-time features, and Edge Functions

## System Diagram

```
┌─────────────────────────────────────────────────────┐
│         EAGE Intranet Ecosystem                      │
├─────────────────────────────────────────────────────┤
│                                                       │
│  ┌──────────────────────────────────────┐           │
│  │   Flutter Mobile App                  │           │
│  │  (iOS/Android)                        │           │
│  └────────┬─────────────────────────────┘           │
│           │                                          │
│           ↓                                          │
│  ┌──────────────────────────────────────┐           │
│  │   NestJS REST API                    │           │
│  │  (Port 3000)                         │           │
│  │  - Auth (Okta)                       │           │
│  │  - Users                             │           │
│  │  - Announcements                     │           │
│  │  - Documents                         │           │
│  │  - Notifications                     │           │
│  └────────┬─────────────────────────────┘           │
│           │                                          │
│  ┌────────┴────────────────────────────┐           │
│  │                                      │            │
│  ↓                                      ↓            │
│ ┌──────────────┐         ┌──────────────────┐       │
│ │ PostgreSQL   │         │ Okta SSO         │       │
│ │ Database     │         │ Authentication   │       │
│ │ (Supabase)   │         │                  │       │
│ └──────────────┘         └──────────────────┘       │
│                                                       │
│ Supabase Features:                                   │
│ - Real-time subscriptions                           │
│ - Storage (documents, avatars)                      │
│ - Edge Functions (serverless)                       │
│ - Row-level security (RLS)                          │
│                                                       │
└─────────────────────────────────────────────────────┘
```

## Component Responsibilities

### Flutter Mobile App
**Purpose**: Cross-platform employee engagement client

**Key Responsibilities**:
- User authentication via Okta SSO
- Offline-first architecture with local caching
- UI rendering and user interaction
- Secure credential storage
- Real-time notifications
- Deep linking and push notifications

**Technology Stack**:
- Flutter 3.13+ - Cross-platform framework
- Riverpod - State management
- GoRouter - Navigation and deep linking
- Dio - HTTP client
- Flutter Secure Storage - Credential storage
- Material 3 - UI components

**Folder Structure**:
```
lib/
├── config/           # App configuration
├── core/             # Shared services
├── features/         # Feature modules (auth, home, announcements, etc.)
├── providers/        # Riverpod state management
└── routing/          # GoRouter setup
```

### NestJS REST API
**Purpose**: Backend business logic and data management

**Key Responsibilities**:
- Request validation and error handling
- Authentication via Okta OAuth 2.0
- Authorization and role-based access control
- Database operations (CRUD)
- Business logic implementation
- API documentation and logging

**Technology Stack**:
- NestJS 10.x - Progressive Node.js framework
- TypeScript - Type safety
- TypeORM - Object-relational mapping
- PostgreSQL - Data persistence
- Passport.js - OAuth 2.0 integration
- Swagger - API documentation

**Folder Structure**:
```
src/
├── config/           # Configuration management
├── common/           # Shared decorators, filters, guards
├── auth/             # Authentication module
├── users/            # User management
├── announcements/    # Announcements CRUD
├── documents/        # Document management
├── notifications/    # Notification service
└── database/         # Database entities and migrations
```

**API Endpoints**:
- `POST /auth/login` - Okta SSO login
- `GET /users` - List users
- `GET /announcements` - Get announcements
- `GET /documents` - Get documents
- `GET /notifications` - User notifications

### Supabase Infrastructure
**Purpose**: Managed PostgreSQL database and backend services

**Key Components**:
- **PostgreSQL Database** - Primary data store with ACID compliance
- **Authentication** - SSO integration with Okta
- **Real-time Subscriptions** - WebSocket-based live updates
- **Storage** - File uploads (documents, avatars)
- **Edge Functions** - Serverless compute
- **Row-level Security (RLS)** - Data protection policies

**Folder Structure**:
```
supabase/
├── migrations/       # Database schema changes
├── functions/        # Serverless functions
├── policies/         # RLS policies
└── config.toml       # Supabase config
```

## Authentication Flow

```
User (Mobile App)
    ↓
[1] Tap "Sign in with Okta"
    ↓
Mobile App → Okta Authorization Server
    ↓
[2] User authenticates with credentials
    ↓
Okta → Mobile App (with authorization code)
    ↓
[3] Mobile App → NestJS API (/auth/login)
       Sends: authorization code
    ↓
[4] NestJS API → Okta Token Endpoint
       Exchanges code for access token
    ↓
[5] Okta → NestJS API (access token + user info)
    ↓
[6] NestJS creates JWT and returns to Mobile App
    ↓
Mobile App stores JWT in Secure Storage
    ↓
[7] Mobile App includes JWT in all API requests
    ↓
NestJS validates JWT and proceeds
```

## Data Flow Example: Announcements

```
1. Admin creates announcement in WordPress/Dashboard
   ↓
2. Webhook triggers NestJS API
   ↓
3. NestJS fetches from WordPress API
   ↓
4. Stores in Supabase PostgreSQL
   ↓
5. Broadcasts via Supabase Real-time
   ↓
6. Mobile app receives update via WebSocket
   ↓
7. UI updates with new announcement
   ↓
8. User sees real-time update
```

## Database Schema Overview

**Key Tables**:
- `users` - Employee accounts
- `announcements` - Company announcements
- `documents` - Document metadata and storage
- `notifications` - User notifications
- `user_roles` - Role assignments
- `audit_logs` - System audit trail

## Deployment Architecture

### Development Environment
- Local machine setup
- Local PostgreSQL or Supabase local instance
- API running on localhost:3000
- Mobile app on emulator

### Staging Environment
- AWS VPC with RDS PostgreSQL
- NestJS API on ECS Fargate
- Supabase staging project
- GitHub Actions CI/CD

### Production Environment
- AWS Production VPC with Multi-AZ RDS
- NestJS API on ECS Fargate with auto-scaling
- Supabase production project
- CloudFront CDN for static assets
- Route 53 DNS management

## CI/CD Pipeline

```
Developer Pushes Code
    ↓
GitHub Actions Triggered
    ↓
┌─────────────────────┐
│ Stage: Validate     │
├─────────────────────┤
│ • Lint              │
│ • Format check      │
│ • Type checking     │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Stage: Test         │
├─────────────────────┤
│ • Unit tests        │
│ • Integration tests │
│ • Coverage report   │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Stage: Build        │
├─────────────────────┤
│ • Docker build      │
│ • APK/IPA build     │
│ • Artifact push     │
└──────────┬──────────┘
           ↓
┌─────────────────────┐
│ Stage: Deploy       │
├─────────────────────┤
│ • Dev (automatic)   │
│ • Staging (auto)    │
│ • Prod (manual)     │
└─────────────────────┘
```

## Security Architecture

### Authentication & Authorization
- **Okta SSO** - Single sign-on for all employees
- **JWT Tokens** - Stateless authentication
- **Role-Based Access Control (RBAC)** - Permission management
- **Row-Level Security (RLS)** - Database-level data protection

### Data Protection
**In Transit**:
- HTTPS/TLS 1.3 encryption
- Signed JWT tokens
- Secure WebSocket (WSS) for real-time

**At Rest**:
- PostgreSQL encryption
- Supabase Storage encryption
- Encrypted backups
- Secure key management

## Scalability Considerations

### Horizontal Scaling
- Load balancer (AWS ALB)
- Multiple NestJS instances (ECS Fargate auto-scaling)
- Read replicas for database
- CDN for static content

### Optimization
- Database query optimization
- Redis caching layer
- Connection pooling (PgBouncer)
- Image compression and lazy loading

## Monitoring & Observability

### Metrics
- API response times
- Error rates and types
- Database performance
- User authentication success rate
- Notification delivery rate

### Logging
- Centralized log aggregation (CloudWatch/ELK)
- Structured logging (JSON format)
- Audit trail for compliance
- PII masking in logs

### Alerting
- Critical alerts (API down, DB connection errors)
- Warning alerts (high error rate, slow response times)
- Performance degradation alerts
- Automated escalation to on-call

## Technologies Rationale

### Why Flutter?
- Single codebase for iOS/Android
- Strong community and ecosystem
- Material Design 3 support
- Excellent performance
- Hot reload for development

### Why NestJS?
- TypeScript-first (type safety)
- Excellent DI and modularity
- Mature ecosystem
- Enterprise-ready
- Strong CLI tooling

### Why Supabase?
- Open-source Postgres
- Real-time features built-in
- Row-level security
- Managed infrastructure
- Cost-effective

### Why Okta?
- Enterprise SSO standard
- Multi-factor authentication
- Compliance and audit trails
- API-first design
- Mature and reliable

## Future Enhancements

### Phase 2
- Admin dashboard for content management
- Advanced search and filtering
- User-generated content
- Mobile offline sync improvements
- Analytics dashboard

### Phase 3
- AI-powered recommendations
- Multi-language support
- Advanced notifications (groups, scheduled)
- Mobile app performance optimization
- Voice/video capabilities
