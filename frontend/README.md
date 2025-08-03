# Task Report 365 - Frontend (Angular)

## Project Overview
Frontend application for Task Report 365 - a comprehensive project management daily report system with AI-powered analytics.

## Technology Stack
- **Framework**: Angular 17+ with TypeScript
- **UI Library**: Angular Material + Bootstrap
- **State Management**: NgRx
- **Charts**: Chart.js/D3.js
- **Testing**: Jasmine + Karma (unit), Cypress (E2E)
- **Build**: Angular CLI with Webpack

## Prerequisites
- Node.js 18+ LTS
- npm or yarn
- Angular CLI (`npm install -g @angular/cli`)

## Quick Start

### Installation
```bash
# Install dependencies
npm install

# Start development server
ng serve

# Open browser at http://localhost:4200
```

### Development Commands
```bash
# Development server
ng serve

# Build for production
ng build --configuration=production

# Run unit tests
ng test

# Run e2e tests
ng e2e

# Lint code
ng lint

# Generate component
ng generate component feature-name
```

## Project Structure
```
src/
├── app/
│   ├── core/                 # Singleton services, guards
│   ├── shared/               # Shared components, pipes, directives
│   ├── features/
│   │   ├── auth/             # Authentication module
│   │   ├── time-tracking/    # Member screens (1-2)
│   │   ├── task-management/  # Leader screen 4
│   │   ├── backlog-config/   # Leader screen 3
│   │   ├── report-templates/ # Leader screen 5
│   │   ├── kpi-analytics/    # Manager screen 6
│   │   └── dashboard/        # Main dashboard
│   ├── layout/               # App shell, navigation
│   └── models/               # TypeScript interfaces
├── assets/                   # Static assets
├── environments/             # Environment configurations
└── styles/                   # Global styles
```

## Available Scripts
- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run unit tests
- `npm run e2e` - Run end-to-end tests
- `npm run lint` - Lint TypeScript and SCSS files
- `npm run analyze` - Analyze bundle size

## Environment Configuration
```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  auth: {
    issuer: 'http://localhost:3000',
    clientId: 'task-report-frontend'
  }
};
```

## Key Features
- **Time Tracking**: Daily time entry with task association
- **Task Management**: Hierarchical task structure
- **Report Generation**: AI-powered monthly reports
- **KPI Analytics**: Performance insights and trends
- **Backlog Integration**: Sync with Jira, Azure DevOps
- **Role-based Access**: Member, Leader, Manager roles

## User Roles & Screens

### Member Role
- **Screen 1**: Daily Time Entry
- **Screen 2**: Monthly Report Review

### Leader Role
- **Screen 3**: Backlog Configuration
- **Screen 4**: Task Management
- **Screen 5**: Report Templates

### Manager Role
- **Screen 6**: KPI Analytics Dashboard

## Development Guidelines
- Use TypeScript strict mode
- Follow Angular style guide
- Implement lazy loading for feature modules
- Use OnPush change detection strategy
- Write unit tests for all components and services
- Use Angular Material design system

## Testing Strategy
- **Unit Tests**: 80%+ code coverage required
- **E2E Tests**: Critical user workflows
- **Performance Tests**: Core functionality performance
- **Accessibility**: WCAG 2.1 AA compliance

## Build & Deployment
- Development: `ng serve`
- Production: `ng build --configuration=production`
- Docker support included
- CI/CD pipeline with GitHub Actions

## Contributing
1. Follow conventional commits
2. Write tests for new features
3. Update documentation
4. Follow Angular coding standards

## Documentation
- [Angular Style Guide](https://angular.io/guide/styleguide)
- [Component Documentation](./docs/components.md)
- [API Integration](./docs/api.md)
- [State Management](./docs/state-management.md)
