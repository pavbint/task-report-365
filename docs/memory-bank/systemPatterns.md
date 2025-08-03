# System Patterns - Task Report 365

## Architecture Overview

### System Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend API   │    │   Database      │
│   Angular SPA   │◄──►│   NestJS        │◄──►│   PostgreSQL    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │              ┌─────────────────┐              │
         │              │   Redis Cache   │              │
         │              └─────────────────┘              │
         │                       │                       │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   AI Services   │    │   External APIs │    │   File Storage  │
│   OpenAI/Azure  │    │   Jira/DevOps   │    │   Templates     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Key Technical Decisions

### Frontend Architecture Patterns
1. **Feature Module Structure**
   ```
   src/
   ├── app/
   │   ├── core/                 # Singleton services
   │   ├── shared/               # Shared components
   │   ├── features/
   │   │   ├── time-tracking/    # Member screens
   │   │   ├── reporting/        # Report management
   │   │   ├── task-management/  # Task CRUD
   │   │   ├── kpi-analytics/    # Manager dashboards
   │   │   └── admin/            # Admin features
   │   └── layout/               # App shell
   ```

2. **State Management Pattern**
   - NgRx for global state (user, tasks, reports)
   - Local component state for UI-specific data
   - Observable services for data sharing

3. **Authentication Guard Pattern**
   ```typescript
   @Injectable()
   export class RoleGuard implements CanActivate {
     canActivate(route: ActivatedRouteSnapshot): boolean {
       const requiredRoles = route.data.roles;
       return this.authService.hasAnyRole(requiredRoles);
     }
   }
   ```

### Key Design Patterns

#### 1. **Modular Architecture**
- **Feature Modules**: Each business domain (CA, CC, DM, EM, etc.) is isolated
- **Lazy Loading**: Modules loaded on-demand for performance
- **Shared Modules**: Common functionality extracted to reusable modules

#### 2. **Service-Oriented Pattern**
- **Business Logic Services**: Screen-specific services handle business operations
- **Infrastructure Services**: Cross-cutting concerns (auth, storage, logging)
- **API Services**: Swagger-generated services for backend communication

#### 3. **State Management Pattern**
- **Component State**: Local state using TypeScript classes
- **Service State**: Shared state through injectable services
- **Storage State**: Persistent state via localStorage/sessionStorage
- **Memory Management**: Automatic cleanup on navigation

#### 4. **Authentication & Authorization**
```
┌─────────────────────────────────────────────────────────┐
│                OIDC Flow                                │
│  User → Login → Identity Server → JWT → Application     │
└─────────────────────────────────────────────────────────┘
│
├── Guards: Route protection based on roles
├── Interceptors: Automatic token attachment
├── Services: Token refresh and validation
└── Storage: Secure token storage
```

#### 5. **Component Communication**
- **Parent-Child**: @Input/@Output properties
- **Service-based**: Shared services for cross-component communication
- **Event System**: Global event emitter for system-wide events
- **Storage**: Persistent communication via web storage

### Critical Implementation Paths

#### 1. **Dashboard Flow (CC000/S1001/CG10120)**
```
User Login → Authentication → Dashboard Load → 
Initialize Services → Fetch Dashboard Data → 
Display Widgets → Handle User Interactions
```

#### 2. **Manifest Processing Flow**
```
Create Manifest → Validate Data → Save Draft → 
Submit for Processing → Notify Stakeholders → 
Track Status → Generate Reports
```

#### 3. **Data Entry Pattern (Wijmo Integration)**
```
Initialize Spread Component → Configure Columns → 
Load Data → Enable Editing → Validate Changes → 
Save Data → Refresh UI
```

## Component Relationships

### Core Dependencies
```
AppModule (Root)
├── Shared Components (Global)
├── Core Services (Singleton)
├── Feature Modules (Lazy-loaded)
│   ├── Business Components
│   ├── Module Services
│   └── Local Shared Components
└── Infrastructure
    ├── HTTP Interceptors
    ├── Route Guards
    └── Error Handlers
```

### Data Flow Pattern
```
User Action → Component → Service → HTTP Client → 
Backend API → Response → Service → Component → UI Update
```

### Error Handling Chain
```
HTTP Error → Response Interceptor → Global Error Handler → 
User Notification → Error Logging → Recovery Action
```

## Technology Integration Patterns

### Wijmo Integration
- **Spread Components**: Excel-like data entry interfaces
- **Chart Components**: Data visualization
- **Input Components**: Form controls with validation
- **Culture Support**: Japanese localization

### Authentication Integration
- **OIDC Client**: Automatic token management
- **Silent Refresh**: Background token renewal
- **Multi-tab Support**: Synchronized authentication state
- **Logout Coordination**: Clean session termination

### API Integration
- **Swagger Codegen**: Automatic service generation
- **Factory Pattern**: Service instantiation with configuration
- **Interceptor Chain**: Request/response processing
- **Error Recovery**: Automatic retry and fallback mechanisms