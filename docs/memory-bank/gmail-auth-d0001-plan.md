# Gmail Authentication & Screen D0001 Implementation Plan

## Current Requirement
1. **Gmail OAuth Login**: User can login using Google account
2. **Post-login Redirect**: Automatically navigate to Screen D0001 
3. **Screen D0001**: Daily Time Entry screen (Member Role - Screen 1)

## Implementation Steps

### Phase 1: Gmail OAuth Authentication

#### 1. Google Console Setup
```bash
# Required setup in Google Cloud Console:
# 1. Create new project or use existing
# 2. Enable Google+ API
# 3. Create OAuth 2.0 credentials
# 4. Add authorized domains (localhost for dev)
# 5. Get Client ID for Angular app
```

#### 2. Angular Dependencies
```bash
npm install @angular/google-signin
# or
npm install gapi-script
npm install google-auth-library
```

#### 3. Environment Configuration
```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  googleAuth: {
    clientId: 'your-google-client-id.googleusercontent.com'
  }
};
```

#### 4. Authentication Service Implementation
```typescript
// src/app/core/services/auth.service.ts
@Injectable({ providedIn: 'root' })
export class AuthService {
  private currentUserSubject = new BehaviorSubject<User | null>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor(private router: Router) {}

  async loginWithGoogle(): Promise<void> {
    // Google OAuth implementation
    // Store JWT token
    // Navigate to D0001
    this.router.navigate(['/time-entry']);
  }

  logout(): void {
    // Clear tokens and navigate to login
  }

  isAuthenticated(): boolean {
    // Check token validity
  }
}
```

#### 5. Authentication Guard
```typescript
// src/app/core/guards/auth.guard.ts
@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}
```

### Phase 2: Screen D0001 - Daily Time Entry

#### 1. Feature Module Structure
```typescript
// src/app/features/time-tracking/time-tracking.module.ts
@NgModule({
  declarations: [
    TimeEntryComponent,
    TimeListComponent
  ],
  imports: [
    CommonModule,
    ReactiveFormsModule,
    MaterialModule,
    TimeTrackingRoutingModule
  ]
})
export class TimeTrackingModule {}
```

#### 2. Screen D0001 Component
```typescript
// src/app/features/time-tracking/components/time-entry/time-entry.component.ts
@Component({
  selector: 'app-time-entry',
  templateUrl: './time-entry.component.html',
  styleUrls: ['./time-entry.component.scss'],
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class TimeEntryComponent implements OnInit {
  screenId = 'D0001';
  timeEntryForm: FormGroup;
  tasks$ = this.taskService.getTasks();
  totalHours = 0;

  constructor(
    private fb: FormBuilder,
    private timeTrackingService: TimeTrackingService,
    private taskService: TaskService,
    private snackBar: MatSnackBar,
    private cdr: ChangeDetectorRef
  ) {
    this.initializeForm();
  }

  private initializeForm(): void {
    this.timeEntryForm = this.fb.group({
      hours: ['', [Validators.required, Validators.min(0.25), Validators.max(24)]],
      taskId: ['', Validators.required],
      description: ['', Validators.maxLength(500)],
      date: [new Date(), Validators.required]
    });
  }

  onSubmit(): void {
    if (this.timeEntryForm.valid) {
      const timeEntry = this.timeEntryForm.value;
      this.timeTrackingService.createEntry(timeEntry).subscribe({
        next: () => {
          this.snackBar.open('Đã lưu thời gian làm việc thành công', 'Đóng', {
            duration: 3000
          });
          this.timeEntryForm.reset();
          this.calculateTotal();
        },
        error: () => {
          this.snackBar.open('Lỗi khi lưu thời gian làm việc', 'Đóng', {
            duration: 3000
          });
        }
      });
    }
  }

  private calculateTotal(): void {
    // Calculate total hours for today
    this.timeTrackingService.getTodayTotal().subscribe(total => {
      this.totalHours = total;
      this.cdr.markForCheck();
    });
  }
}
```

#### 3. Routing Configuration
```typescript
// src/app/app-routing.module.ts
const routes: Routes = [
  { path: '', redirectTo: '/login', pathMatch: 'full' },
  { path: 'login', component: LoginComponent },
  {
    path: 'time-entry',
    loadChildren: () => import('./features/time-tracking/time-tracking.module').then(m => m.TimeTrackingModule),
    canActivate: [AuthGuard],
    data: { screenId: 'D0001' }
  },
  { path: '**', redirectTo: '/login' }
];

// src/app/features/time-tracking/time-tracking-routing.module.ts
const routes: Routes = [
  { path: '', component: TimeEntryComponent, data: { screenId: 'D0001' } }
];
```

### Phase 3: Services & Models

#### 1. Time Tracking Service
```typescript
// src/app/features/time-tracking/services/time-tracking.service.ts
@Injectable({ providedIn: 'root' })
export class TimeTrackingService {
  private readonly apiUrl = `${environment.apiUrl}/time-entries`;

  constructor(private http: HttpClient) {}

  createEntry(entry: CreateTimeEntryDto): Observable<TimeEntry> {
    return this.http.post<TimeEntry>(this.apiUrl, entry);
  }

  getTodayEntries(): Observable<TimeEntry[]> {
    const today = new Date().toISOString().split('T')[0];
    return this.http.get<TimeEntry[]>(`${this.apiUrl}?date=${today}`);
  }

  getTodayTotal(): Observable<number> {
    return this.getTodayEntries().pipe(
      map(entries => entries.reduce((total, entry) => total + entry.hours, 0))
    );
  }
}
```

#### 2. Task Service
```typescript
// src/app/features/task-management/services/task.service.ts
@Injectable({ providedIn: 'root' })
export class TaskService {
  private readonly apiUrl = `${environment.apiUrl}/tasks`;

  constructor(private http: HttpClient) {}

  getTasks(): Observable<Task[]> {
    return this.http.get<Task[]>(this.apiUrl);
  }

  getTaskById(id: string): Observable<Task> {
    return this.http.get<Task>(`${this.apiUrl}/${id}`);
  }
}
```

#### 3. Models
```typescript
// src/app/models/user.model.ts
export interface User {
  id: string;
  email: string;
  name: string;
  picture: string;
  role: UserRole;
}

export enum UserRole {
  Member = 'member',
  Leader = 'leader',
  Manager = 'manager'
}

// src/app/models/time-entry.model.ts
export interface TimeEntry {
  id: string;
  userId: string;
  taskId: string;
  hours: number;
  description?: string;
  date: Date;
  createdAt: Date;
  updatedAt: Date;
}

export interface CreateTimeEntryDto {
  taskId: string;
  hours: number;
  description?: string;
  date: Date;
}

// src/app/models/task.model.ts
export interface Task {
  id: string;
  title: string;
  description?: string;
  status: TaskStatus;
  projectId?: string;
  parentId?: string;
}

export enum TaskStatus {
  Todo = 'todo',
  InProgress = 'in-progress',
  Done = 'done'
}
```

## Development Workflow

### Step 1: Setup Angular Project
```bash
cd frontend
ng new task-report-365 --routing --style=scss
cd task-report-365
ng add @angular/material
ng add @ngrx/store
```

### Step 2: Create Project Structure
```bash
ng generate module core
ng generate module shared
ng generate module features/auth --routing
ng generate module features/time-tracking --routing
ng generate module layout
```

### Step 3: Implement Authentication
1. Setup Google OAuth credentials
2. Create AuthService with Google integration
3. Implement LoginComponent
4. Configure AuthGuard

### Step 4: Implement Screen D0001
1. Create TimeEntryComponent (waiting for design)
2. Implement time entry form
3. Add task selection dropdown
4. Add real-time total calculation

### Step 5: Integration & Testing
1. Test Gmail login flow
2. Test navigation to D0001
3. Test time entry functionality
4. Add unit tests for components and services

## Next Actions Required

1. **Google Console Setup**: Get OAuth2 client ID
2. **Design for D0001**: UI/UX design for Daily Time Entry screen
3. **Backend API**: Corresponding NestJS endpoints for authentication and time tracking
4. **Task Data**: Initial task list for dropdown selection

Đây là plan chi tiết cho việc implement Gmail authentication và Screen D0001. Chúng ta đã sẵn sàng bắt đầu development khi có design cho D0001!
