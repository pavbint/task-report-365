---
applyTo: 'frontend/**'
---
# Frontend GitHub Copilot Instructions - Task Report 365

## Project Context
Task Report 365 is a project management daily report system with AI-powered analytics. This frontend is built with Angular 17+ and TypeScript.

## Response Language Rules
- **All response messages**: ALWAYS in Vietnamese
- **Technical keywords**: Keep in English (component, function, variable names, API, etc.)
- **Code comments**: English
- **File notes and documentation**: English
- **Explanations**: Vietnamese with English technical terms when needed

## Architecture Guidelines

### Component Structure
```typescript
// Follow this component structure
@Component({
  selector: 'app-feature-name',
  templateUrl: './feature-name.component.html',
  styleUrls: ['./feature-name.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class FeatureNameComponent implements OnInit {
  // Use reactive forms
  form = this.fb.group({
    field: ['', [Validators.required]]
  });

  constructor(
    private fb: FormBuilder,
    private cdr: ChangeDetectorRef
  ) {}

  ngOnInit(): void {
    // Initialize component
  }
}
```

### Service Patterns
```typescript
@Injectable({
  providedIn: 'root'
})
export class FeatureService {
  private readonly apiUrl = `${environment.apiUrl}/feature`;

  constructor(private http: HttpClient) {}

  getItems(): Observable<Item[]> {
    return this.http.get<Item[]>(this.apiUrl);
  }

  createItem(item: CreateItemDto): Observable<Item> {
    return this.http.post<Item>(this.apiUrl, item);
  }
}
```

## Project Structure

### Angular Application Structure
```
src/
├── app/
│   ├── core/                         # Singleton services (use once in app)
│   │   ├── services/
│   │   │   ├── auth.service.ts       # Authentication service
│   │   │   ├── api.service.ts        # Base API service
│   │   │   └── notification.service.ts
│   │   ├── guards/
│   │   │   ├── auth.guard.ts         # Authentication guard
│   │   │   └── role.guard.ts         # Role-based guard
│   │   ├── interceptors/
│   │   │   ├── auth.interceptor.ts   # JWT token interceptor
│   │   │   └── error.interceptor.ts  # Error handling
│   │   └── core.module.ts
│   │
│   ├── shared/                       # Shared across features
│   │   ├── components/
│   │   │   ├── loading/              # Loading spinner
│   │   │   ├── confirm-dialog/       # Confirmation dialogs
│   │   │   └── page-header/          # Page headers
│   │   ├── pipes/
│   │   │   ├── duration.pipe.ts      # Time duration formatting
│   │   │   └── task-status.pipe.ts   # Task status display
│   │   ├── directives/
│   │   └── shared.module.ts
│   │
│   ├── features/                     # Feature modules (lazy loaded)
│   │   ├── auth/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   └── auth-routing.module.ts
│   │   │
│   │   ├── time-tracking/            # Member Screens 1-2
│   │   │   ├── components/
│   │   │   │   ├── time-entry/       # Screen 1: Daily time entry
│   │   │   │   └── monthly-report/   # Screen 2: Monthly reports
│   │   │   ├── services/
│   │   │   ├── store/                # NgRx feature store
│   │   │   └── time-tracking.module.ts
│   │   │
│   │   ├── task-management/          # Leader Screen 4
│   │   │   ├── components/
│   │   │   │   ├── task-list/
│   │   │   │   ├── task-form/
│   │   │   │   └── task-hierarchy/
│   │   │   ├── services/
│   │   │   └── task-management.module.ts
│   │   │
│   │   ├── backlog-config/           # Leader Screen 3
│   │   │   ├── components/
│   │   │   │   ├── integration-setup/
│   │   │   │   └── connection-test/
│   │   │   └── backlog-config.module.ts
│   │   │
│   │   ├── report-templates/         # Leader Screen 5
│   │   │   ├── components/
│   │   │   │   ├── template-upload/
│   │   │   │   └── template-config/
│   │   │   └── report-templates.module.ts
│   │   │
│   │   ├── kpi-analytics/            # Manager Screen 6
│   │   │   ├── components/
│   │   │   │   ├── dashboard/
│   │   │   │   ├── performance-charts/
│   │   │   │   └── team-insights/
│   │   │   └── kpi-analytics.module.ts
│   │   │
│   │   └── dashboard/                # Main dashboard
│   │       ├── components/
│   │       └── dashboard.module.ts
│   │
│   ├── layout/                       # App shell components
│   │   ├── header/
│   │   ├── sidebar/
│   │   ├── footer/
│   │   └── layout.module.ts
│   │
│   ├── models/                       # TypeScript interfaces
│   │   ├── user.model.ts
│   │   ├── task.model.ts
│   │   ├── time-entry.model.ts
│   │   └── report.model.ts
│   │
│   ├── app-routing.module.ts         # Root routing
│   ├── app.component.ts              # Root component
│   └── app.module.ts                 # Root module
│
├── assets/                           # Static assets
│   ├── images/
│   ├── icons/
│   └── i18n/                         # Internationalization
│
├── environments/                     # Environment configs
│   ├── environment.ts                # Development
│   ├── environment.prod.ts           # Production
│   └── environment.staging.ts        # Staging
│
└── styles/                           # Global styles
    ├── _variables.scss               # SCSS variables
    ├── _mixins.scss                  # SCSS mixins
    ├── material-theme.scss           # Angular Material theme
    └── styles.scss                   # Global styles
```

### Module Organization Guidelines
- **Feature Modules**: One feature per module with lazy loading
- **Shared Module**: Import in feature modules, NOT in app.module
- **Core Module**: Import ONLY in app.module (singleton services)
- **Routing**: Feature-based routing with guards
- **State Management**: Feature stores with NgRx

## Feature Modules

### Time Tracking Module (Member Screens)
- **Screen 1**: Daily time entry with task selection
- **Screen 2**: Monthly report review
- Use reactive forms for time entry
- Implement real-time validation
- Add loading states and error handling

### Task Management Module (Leader Screen 4)
- CRUD operations for tasks
- Parent/child task relationships
- Task status management
- Search and filtering capabilities

### Backlog Configuration Module (Leader Screen 3)
- External system integration setup
- API configuration forms
- Connection testing functionality
- Settings persistence

### Report Templates Module (Leader Screen 5)
- Excel file upload functionality
- Template configuration UI
- Preview capabilities
- Validation and error handling

### KPI Analytics Module (Manager Screen 6)
- Dashboard with charts and metrics
- Real-time data updates
- Interactive filtering
- Export functionality

## UI/UX Guidelines

### Angular Material Usage
- Use Material Design components consistently
- Implement responsive design with flex layout
- Follow Material Design guidelines for spacing and typography
- Use Angular Material theming

### Form Handling
```typescript
// Use reactive forms with validation
this.timeEntryForm = this.fb.group({
  hours: ['', [Validators.required, Validators.min(0.25), Validators.max(24)]],
  taskId: ['', Validators.required],
  description: ['']
});

// Handle form submission
onSubmit(): void {
  if (this.timeEntryForm.valid) {
    const timeEntry = this.timeEntryForm.value;
    this.timeTrackingService.createEntry(timeEntry).subscribe({
      next: (result) => {
        this.snackBar.open('Đã lưu thời gian làm việc thành công', 'Đóng', {
          duration: 3000
        });
      },
      error: (error) => {
        this.snackBar.open('Lỗi khi lưu thời gian làm việc', 'Đóng', {
          duration: 3000
        });
      }
    });
  }
}
```

### State Management with NgRx
```typescript
// Use NgRx for complex state management
@Injectable()
export class TimeTrackingEffects {
  loadTimeEntries$ = createEffect(() =>
    this.actions$.pipe(
      ofType(TimeTrackingActions.loadTimeEntries),
      switchMap(() =>
        this.timeTrackingService.getEntries().pipe(
          map(entries => TimeTrackingActions.loadTimeEntriesSuccess({ entries })),
          catchError(error => of(TimeTrackingActions.loadTimeEntriesFailure({ error })))
        )
      )
    )
  );
}
```

## Error Handling

### HTTP Error Interceptor
```typescript
@Injectable()
export class ErrorInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    return next.handle(req).pipe(
      catchError((error: HttpErrorResponse) => {
        let errorMessage = 'Đã xảy ra lỗi không xác định';
        
        if (error.error instanceof ErrorEvent) {
          errorMessage = `Lỗi: ${error.error.message}`;
        } else {
          errorMessage = `Mã lỗi: ${error.status}, Thông báo: ${error.message}`;
        }
        
        this.snackBar.open(errorMessage, 'Đóng', { duration: 5000 });
        return throwError(() => error);
      })
    );
  }
}
```

## Authentication & Authorization

### Role-based Guards
```typescript
@Injectable()
export class RoleGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot): boolean {
    const requiredRoles = route.data['roles'] as UserRole[];
    const userRole = this.authService.getCurrentUserRole();

    if (requiredRoles.includes(userRole)) {
      return true;
    }

    this.router.navigate(['/unauthorized']);
    return false;
  }
}
```

## Performance Optimization

### Lazy Loading
```typescript
// Use lazy loading for feature modules
const routes: Routes = [
  {
    path: 'time-tracking',
    loadChildren: () => import('./features/time-tracking/time-tracking.module').then(m => m.TimeTrackingModule),
    canActivate: [AuthGuard],
    data: { roles: [UserRole.Member, UserRole.Leader, UserRole.Manager] }
  }
];
```

### Change Detection Optimization
```typescript
// Use OnPush strategy and manual change detection
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class OptimizedComponent {
  constructor(private cdr: ChangeDetectorRef) {}

  updateData(): void {
    // Update data
    this.cdr.markForCheck();
  }
}
```

## Testing Guidelines

### Component Testing
```typescript
describe('TimeEntryComponent', () => {
  let component: TimeEntryComponent;
  let fixture: ComponentFixture<TimeEntryComponent>;

  beforeEach(() => {
    TestBed.configureTestingModule({
      declarations: [TimeEntryComponent],
      imports: [ReactiveFormsModule, MaterialModule],
      providers: [
        { provide: TimeTrackingService, useValue: mockTimeTrackingService }
      ]
    });

    fixture = TestBed.createComponent(TimeEntryComponent);
    component = fixture.componentInstance;
  });

  it('should create time entry when form is valid', () => {
    component.timeEntryForm.patchValue({
      hours: 8,
      taskId: 'task-123',
      description: 'Work description'
    });

    component.onSubmit();

    expect(mockTimeTrackingService.createEntry).toHaveBeenCalled();
  });
});
```

## Code Quality Standards
- Use TypeScript strict mode
- Implement proper error handling
- Write unit tests for all components and services
- Follow Angular style guide
- Use ESLint and Prettier for code formatting
- Document complex business logic
- Use meaningful variable and function names

## Accessibility
- Implement ARIA labels for screen readers
- Ensure keyboard navigation works properly
- Use semantic HTML elements
- Provide alternative text for images
- Test with accessibility tools

## Build and Deployment
- Use environment-specific configurations
- Implement build optimization for production
- Use source maps for debugging
- Configure service workers for offline capability
- Implement proper caching strategies
