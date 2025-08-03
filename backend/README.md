# Task Report 365 - Backend (NestJS)

## Project Overview
Backend API for Task Report 365 - a comprehensive project management daily report system with AI-powered analytics.

## Technology Stack
- **Framework**: NestJS with Express
- **Language**: TypeScript
- **Database**: PostgreSQL with TypeORM
- **Cache**: Redis
- **Authentication**: JWT with Passport.js
- **Documentation**: Swagger/OpenAPI
- **Testing**: Jest

## Prerequisites
- Node.js 18+ LTS
- PostgreSQL 12+
- Redis 6+
- npm or yarn

## Quick Start

### Installation
```bash
# Install dependencies
npm install

# Copy environment file
cp .env.example .env

# Start development server
npm run start:dev

# API available at http://localhost:3000
# Swagger docs at http://localhost:3000/api
```

### Database Setup
```bash
# Start PostgreSQL and Redis (using Docker)
docker-compose up -d postgres redis

# Run database migrations
npm run migration:run

# Seed initial data
npm run seed
```

### Development Commands
```bash
# Development mode (watch)
npm run start:dev

# Production mode
npm run start:prod

# Build application
npm run build

# Run tests
npm run test

# Run e2e tests
npm run test:e2e

# Run test coverage
npm run test:cov

# Generate migration
npm run migration:generate -- migration-name

# Run migrations
npm run migration:run
```

## Project Structure
```
src/
├── auth/                     # Authentication module
├── users/                    # User management
├── tasks/                    # Task CRUD operations
├── time-tracking/            # Time entry handling
├── reports/                  # Report generation
├── integrations/
│   ├── jira/                 # Jira integration
│   ├── azure-devops/         # Azure DevOps integration
│   └── generic/              # Generic backlog API
├── ai-services/              # AI integration
├── files/                    # File upload/processing
├── common/
│   ├── decorators/           # Custom decorators
│   ├── filters/              # Exception filters
│   ├── guards/               # Authentication guards
│   ├── interceptors/         # HTTP interceptors
│   └── pipes/                # Validation pipes
├── config/                   # Configuration
└── database/
    ├── entities/             # TypeORM entities
    ├── migrations/           # Database migrations
    └── seeds/                # Initial data
```

## Environment Configuration
```bash
# .env file
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=task_report_365
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=password

REDIS_HOST=localhost
REDIS_PORT=6379

JWT_SECRET=your-jwt-secret
JWT_EXPIRATION=3600

OPENAI_API_KEY=your-openai-key
```

## API Endpoints

### Authentication
- `POST /auth/login` - User login
- `POST /auth/register` - User registration
- `POST /auth/refresh` - Refresh token
- `POST /auth/logout` - User logout

### Time Tracking
- `GET /time-entries` - Get user time entries
- `POST /time-entries` - Create time entry
- `PUT /time-entries/:id` - Update time entry
- `DELETE /time-entries/:id` - Delete time entry

### Tasks
- `GET /tasks` - Get tasks with filtering
- `POST /tasks` - Create new task
- `PUT /tasks/:id` - Update task
- `DELETE /tasks/:id` - Delete task
- `GET /tasks/:id/children` - Get child tasks

### Reports
- `POST /reports/generate` - Generate monthly report
- `GET /reports/:id` - Get report by ID
- `POST /reports/templates` - Upload report template

### AI Services
- `POST /ai/analyze-kpi` - Generate KPI insights
- `POST /ai/generate-report` - AI report generation

## Database Schema

### Core Entities
```typescript
// User entity
User {
  id: string (UUID)
  email: string
  name: string
  role: UserRole (Member, Leader, Manager)
  createdAt: Date
  updatedAt: Date
}

// Task entity
Task {
  id: string (UUID)
  title: string
  description: string
  parentId: string (nullable)
  projectId: string
  status: TaskStatus
  createdBy: string
  createdAt: Date
  updatedAt: Date
}

// TimeEntry entity
TimeEntry {
  id: string (UUID)
  userId: string
  taskId: string
  hours: number
  description: string (nullable)
  date: Date
  createdAt: Date
  updatedAt: Date
}
```

## Features

### Authentication & Authorization
- JWT-based authentication
- Role-based access control (RBAC)
- Password hashing with bcrypt
- Refresh token mechanism

### Time Tracking
- Daily time entry management
- Task association
- Time validation and aggregation
- Personal time tracking reports

### Task Management
- Hierarchical task structure
- CRUD operations
- Task status management
- Project association

### AI Integration
- OpenAI GPT-4 integration
- Automated report generation
- KPI analysis and insights
- Performance trend analysis

### External Integrations
- Jira REST API integration
- Azure DevOps API integration
- Generic REST API adapter
- Webhook support for real-time sync

### File Processing
- Excel template upload
- Report generation
- CSV export functionality
- File validation and security

## Testing Strategy
- **Unit Tests**: 80%+ code coverage
- **Integration Tests**: API endpoint testing
- **E2E Tests**: Complete workflow testing
- **Load Tests**: Performance under load

## Security Features
- Input validation with class-validator
- SQL injection prevention
- Rate limiting
- CORS configuration
- Request sanitization
- Audit logging

## Performance Optimization
- Database query optimization
- Redis caching
- Background job processing
- Pagination for large datasets
- Connection pooling

## Deployment
```bash
# Build application
npm run build

# Start production server
npm run start:prod

# Using Docker
docker build -t task-report-backend .
docker run -p 3000:3000 task-report-backend
```

## Development Guidelines
- Use TypeScript strict mode
- Follow NestJS best practices
- Write comprehensive tests
- Document all API endpoints
- Use dependency injection
- Implement proper error handling

## Contributing
1. Follow conventional commits
2. Write tests for new features
3. Update API documentation
4. Follow TypeScript coding standards

## Documentation
- [API Documentation](http://localhost:3000/api) (Swagger)
- [Database Schema](./docs/database.md)
- [Integration Guide](./docs/integrations.md)
- [AI Services](./docs/ai-services.md)
