# Task Report 365 - Project Setup Guide

## Tổng quan dự án
Task Report 365 là hệ thống quản lý báo cáo hàng ngày với tính năng AI, bao gồm:
- **Frontend**: Angular 17+ với TypeScript
- **Backend**: NestJS với PostgreSQL 
- **AI Integration**: OpenAI cho phân tích và tạo báo cáo
- **External APIs**: Tích hợp Jira, Azure DevOps

## Cấu trúc dự án đã thiết lập

### Frontend (Angular)
```
frontend/
├── .github/
│   └── copilot-instructions.md    # GitHub Copilot guidelines
├── docs/
│   └── memory-bank/
│       └── overview.md            # Frontend context
└── README.md                      # Frontend documentation
```

### Backend (NestJS)  
```
backend/
├── .github/
│   └── copilot-instructions.md    # GitHub Copilot guidelines
├── docs/
│   └── memory-bank/
│       └── overview.md            # Backend context
└── README.md                      # Backend documentation
```

### Root Documentation
```
docs/
└── memory-bank/                   # Project-wide memory bank
    ├── projectbrief.md           # Project requirements
    ├── productContext.md         # Business context
    ├── techContext.md            # Technology stack
    ├── systemPatterns.md         # Architecture patterns
    ├── activeContext.md          # Current work focus
    └── progress.md               # Development progress
```

## Các bước tiếp theo

### 1. Setup Frontend (Angular)
```bash
cd frontend
npx @angular/cli@latest new . --routing --style=scss --package-manager=npm
ng add @angular/material
ng add @ngrx/store
ng add @ngrx/effects
```

### 2. Setup Backend (NestJS)
```bash
cd backend
npx @nestjs/cli@latest new .
npm install @nestjs/typeorm typeorm pg
npm install @nestjs/passport passport passport-jwt
npm install @nestjs/swagger swagger-ui-express
```

### 3. Tạo Feature Modules

#### Frontend Modules
- `ng generate module features/time-tracking --routing`
- `ng generate module features/task-management --routing` 
- `ng generate module features/backlog-config --routing`
- `ng generate module features/report-templates --routing`
- `ng generate module features/kpi-analytics --routing`

#### Backend Modules
- `nest generate module auth`
- `nest generate module time-tracking`
- `nest generate module tasks`
- `nest generate module reports`
- `nest generate module integrations`
- `nest generate module ai-services`

## User Screens đã định nghĩa

### Member Role
1. **Screen 1**: Daily Time Entry - Nhập giờ làm việc, chọn task
2. **Screen 2**: Monthly Report Review - Xem báo cáo cá nhân

### Leader Role  
3. **Screen 3**: Backlog Configuration - Cấu hình tích hợp backlog
4. **Screen 4**: Task Management - Quản lý task parent/children
5. **Screen 5**: Report Templates - Upload template Excel

### Manager Role
6. **Screen 6**: KPI Analytics - Dashboard phân tích hiệu suất

## Technology Stack đã chọn

### Frontend
- **Angular 17+**: Framework chính
- **Angular Material**: UI components
- **NgRx**: State management
- **Chart.js**: Visualization
- **TypeScript**: Type safety

### Backend
- **NestJS**: Framework (đã chọn thay vì Express)
- **PostgreSQL**: Primary database
- **Redis**: Caching
- **TypeORM**: ORM
- **JWT + Passport**: Authentication
- **OpenAI**: AI integration

## Lý do chọn NestJS
1. **TypeScript-first**: Tương thích hoàn hảo với Angular
2. **Decorator-based**: Kiến trúc tương tự Angular
3. **Dependency Injection**: Built-in DI container
4. **Enterprise-ready**: Phù hợp cho ứng dụng lớn
5. **Microservices support**: Dễ mở rộng trong tương lai
6. **Swagger integration**: Auto-generate API docs
7. **Community & Documentation**: Excellent support

## Workflow phát triển

### Phase 1: Project Setup
- [x] Documentation và Memory Bank
- [ ] Initialize Angular project
- [ ] Initialize NestJS project  
- [ ] Setup development environment

### Phase 2: Core Features
- [ ] Authentication system
- [ ] Time tracking (Member Screen 1)
- [ ] Basic task management
- [ ] User roles và permissions

### Phase 3: Advanced Features
- [ ] Monthly reports (Member Screen 2)
- [ ] Task hierarchy (Leader Screen 4)
- [ ] Backlog integration (Leader Screen 3)
- [ ] Report templates (Leader Screen 5)

### Phase 4: AI Integration
- [ ] OpenAI integration
- [ ] KPI analytics (Manager Screen 6)
- [ ] AI-powered reports
- [ ] Performance insights

## Development Environment

### Tools cần thiết
- **Node.js 18+**: Runtime environment
- **VS Code**: IDE với Angular/TypeScript extensions
- **PostgreSQL**: Database
- **Redis**: Caching
- **Docker**: Containerization
- **Git**: Version control

### VS Code Extensions khuyến nghị
- Angular Language Service
- TypeScript Hero
- Prettier
- ESLint
- GitLens
- Docker

## Lưu ý quan trọng

### Memory Bank System
- Tất cả documentation được tổ chức trong Memory Bank
- Mỗi module có memory bank riêng
- GitHub Copilot instructions đã được thiết lập
- Response language: Vietnamese với technical terms bằng English

### Code Quality Standards
- TypeScript strict mode
- 80%+ test coverage
- ESLint + Prettier
- Conventional commits
- Pull request reviews

### Architecture Decisions
- Microservices-ready architecture
- Role-based access control
- AI-first design approach
- Mobile-responsive frontend
- RESTful API design

Dự án đã được thiết lập hoàn chỉnh về mặt documentation và architecture. Bước tiếp theo là initialize các Angular và NestJS projects theo hướng dẫn trên.
