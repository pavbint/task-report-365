---
applyTo: 'backend/**'
---
# Backend GitHub Copilot Instructions - Task Report 365

## Project Context
Task Report 365 is a project management daily report system with AI-powered analytics. This backend is built with NestJS, TypeScript, and PostgreSQL.

## Response Language Rules
- **All response messages**: ALWAYS in Vietnamese
- **Technical keywords**: Keep in English (component, function, variable names, API, etc.)
- **Code comments**: English
- **File notes and documentation**: English
- **Explanations**: Vietnamese with English technical terms when needed

## Architecture Guidelines

### Module Structure
```typescript
// Follow NestJS module pattern
@Module({
  imports: [TypeOrmModule.forFeature([Entity])],
  controllers: [FeatureController],
  providers: [FeatureService, FeatureRepository],
  exports: [FeatureService]
})
export class FeatureModule {}
```

### Controller Patterns
```typescript
@Controller('api/feature')
@ApiTags('Feature')
@UseGuards(JwtAuthGuard)
export class FeatureController {
  constructor(private readonly featureService: FeatureService) {}

  @Get()
  @ApiOperation({ summary: 'Get all features' })
  @ApiResponse({ status: 200, type: [FeatureDto] })
  async findAll(): Promise<FeatureDto[]> {
    return this.featureService.findAll();
  }

  @Post()
  @ApiOperation({ summary: 'Create feature' })
  @UsePipes(ValidationPipe)
  async create(@Body() createDto: CreateFeatureDto): Promise<FeatureDto> {
    return this.featureService.create(createDto);
  }
}
```

### Service Patterns
```typescript
@Injectable()
export class FeatureService {
  constructor(
    @InjectRepository(Feature)
    private featureRepository: Repository<Feature>
  ) {}

  async findAll(): Promise<Feature[]> {
    return this.featureRepository.find({
      relations: ['relatedEntity']
    });
  }

  async create(createDto: CreateFeatureDto): Promise<Feature> {
    const feature = this.featureRepository.create(createDto);
    return this.featureRepository.save(feature);
  }
}
```

## Core Modules

### Authentication Module
- JWT-based authentication with refresh tokens
- Role-based access control (Member, Leader, Manager)
- Password hashing with bcrypt
- Session management with Redis

### Time Tracking Module
- Daily time entry CRUD operations
- Task association and validation
- Time aggregation and reporting
- User-specific time tracking

### Task Management Module
- Hierarchical task structure (parent/child)
- Task CRUD operations with validation
- Project association
- Status management and tracking

### Reports Module
- AI-powered report generation
- Excel template processing
- Monthly report automation
- Custom report formatting

### Integrations Module
- Jira API integration
- Azure DevOps API integration
- Generic REST API adapter
- Webhook support for real-time sync

### AI Services Module
- OpenAI GPT-4 integration
- KPI analysis and insights
- Performance trend analysis
- Natural language report generation

## Database Guidelines

### Entity Definitions
```typescript
@Entity('time_entries')
export class TimeEntry {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column('decimal', { precision: 5, scale: 2 })
  hours: number;

  @Column({ type: 'date' })
  date: Date;

  @Column({ nullable: true })
  description: string;

  @ManyToOne(() => User, user => user.timeEntries)
  @JoinColumn({ name: 'user_id' })
  user: User;

  @ManyToOne(() => Task, task => task.timeEntries)
  @JoinColumn({ name: 'task_id' })
  task: Task;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;
}
```

### Repository Patterns
```typescript
@Injectable()
export class TimeEntryRepository {
  constructor(
    @InjectRepository(TimeEntry)
    private repository: Repository<TimeEntry>
  ) {}

  async findByUserAndDateRange(userId: string, startDate: Date, endDate: Date): Promise<TimeEntry[]> {
    return this.repository.find({
      where: {
        user: { id: userId },
        date: Between(startDate, endDate)
      },
      relations: ['task', 'task.project']
    });
  }

  async getTotalHoursByUser(userId: string, month: number, year: number): Promise<number> {
    const result = await this.repository
      .createQueryBuilder('te')
      .select('SUM(te.hours)', 'total')
      .where('te.user_id = :userId', { userId })
      .andWhere('EXTRACT(MONTH FROM te.date) = :month', { month })
      .andWhere('EXTRACT(YEAR FROM te.date) = :year', { year })
      .getRawOne();

    return parseFloat(result.total) || 0;
  }
}
```

## API Design

### DTOs and Validation
```typescript
export class CreateTimeEntryDto {
  @IsNotEmpty()
  @IsNumber()
  @Min(0.25)
  @Max(24)
  @ApiProperty({ description: 'Number of hours worked', minimum: 0.25, maximum: 24 })
  hours: number;

  @IsNotEmpty()
  @IsUUID()
  @ApiProperty({ description: 'Task ID' })
  taskId: string;

  @IsOptional()
  @IsString()
  @MaxLength(500)
  @ApiProperty({ description: 'Work description', required: false })
  description?: string;

  @IsDateString()
  @ApiProperty({ description: 'Work date in ISO format' })
  date: string;
}
```

### Response DTOs
```typescript
export class TimeEntryResponseDto {
  @ApiProperty()
  id: string;

  @ApiProperty()
  hours: number;

  @ApiProperty()
  date: Date;

  @ApiProperty({ required: false })
  description?: string;

  @ApiProperty()
  task: TaskSummaryDto;

  @ApiProperty()
  createdAt: Date;

  @ApiProperty()
  updatedAt: Date;
}
```

## Authentication & Authorization

### JWT Strategy
```typescript
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    private userService: UserService,
    private configService: ConfigService
  ) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: configService.get<string>('JWT_SECRET')
    });
  }

  async validate(payload: JwtPayload): Promise<User> {
    const user = await this.userService.findById(payload.sub);
    if (!user) {
      throw new UnauthorizedException('User not found');
    }
    return user;
  }
}
```

### Role Guards
```typescript
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<UserRole[]>('roles', [
      context.getHandler(),
      context.getClass()
    ]);

    if (!requiredRoles) {
      return true;
    }

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    return requiredRoles.some(role => user.role === role);
  }
}

// Usage in controllers
@Post()
@Roles(UserRole.Leader, UserRole.Manager)
@UseGuards(JwtAuthGuard, RolesGuard)
async createTask(@Body() createTaskDto: CreateTaskDto) {
  return this.taskService.create(createTaskDto);
}
```

## Error Handling

### Custom Exception Filters
```typescript
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost): void {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let message = 'Internal server error';

    if (exception instanceof HttpException) {
      status = exception.getStatus();
      message = exception.message;
    }

    this.logger.error(`${request.method} ${request.url}`, exception);

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message
    });
  }
}
```

### Validation Pipes
```typescript
@Injectable()
export class ValidationPipe implements PipeTransform {
  async transform(value: any, metadata: ArgumentMetadata): Promise<any> {
    if (!metadata.metatype || !this.toValidate(metadata.metatype)) {
      return value;
    }

    const object = plainToClass(metadata.metatype, value);
    const errors = await validate(object);

    if (errors.length > 0) {
      throw new BadRequestException('Validation failed');
    }

    return value;
  }

  private toValidate(metatype: Function): boolean {
    const types: Function[] = [String, Boolean, Number, Array, Object];
    return !types.includes(metatype);
  }
}
```

## AI Integration

### OpenAI Service
```typescript
@Injectable()
export class OpenAIService {
  private openai: OpenAI;

  constructor(private configService: ConfigService) {
    this.openai = new OpenAI({
      apiKey: this.configService.get<string>('OPENAI_API_KEY')
    });
  }

  async generateMonthlyReport(timeEntries: TimeEntry[]): Promise<string> {
    const prompt = this.buildReportPrompt(timeEntries);
    
    try {
      const completion = await this.openai.chat.completions.create({
        model: 'gpt-4',
        messages: [
          { role: 'system', content: 'You are a professional report generator.' },
          { role: 'user', content: prompt }
        ],
        temperature: 0.3
      });

      return completion.choices[0].message.content;
    } catch (error) {
      throw new InternalServerErrorException('Failed to generate AI report');
    }
  }

  private buildReportPrompt(timeEntries: TimeEntry[]): string {
    // Build detailed prompt for AI report generation
    return `Generate a professional monthly report based on the following time entries...`;
  }
}
```

## External Integrations

### Jira Integration
```typescript
@Injectable()
export class JiraService {
  private jiraClient: JiraApi;

  constructor(private configService: ConfigService) {
    this.jiraClient = new JiraApi({
      protocol: 'https',
      host: this.configService.get<string>('JIRA_HOST'),
      username: this.configService.get<string>('JIRA_USERNAME'),
      password: this.configService.get<string>('JIRA_API_TOKEN'),
      apiVersion: '2',
      strictSSL: true
    });
  }

  async syncTasks(projectKey: string): Promise<Task[]> {
    try {
      const issues = await this.jiraClient.searchJira(`project = ${projectKey}`, {
        fields: ['summary', 'description', 'status', 'parent']
      });

      return issues.issues.map(issue => this.mapJiraIssueToTask(issue));
    } catch (error) {
      throw new BadRequestException('Failed to sync tasks from Jira');
    }
  }

  private mapJiraIssueToTask(issue: any): Partial<Task> {
    return {
      externalId: issue.key,
      title: issue.fields.summary,
      description: issue.fields.description,
      status: this.mapJiraStatus(issue.fields.status.name),
      parentExternalId: issue.fields.parent?.key
    };
  }
}
```

## Testing Guidelines

### Unit Testing
```typescript
describe('TimeTrackingService', () => {
  let service: TimeTrackingService;
  let repository: Repository<TimeEntry>;

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        TimeTrackingService,
        {
          provide: getRepositoryToken(TimeEntry),
          useClass: Repository
        }
      ]
    }).compile();

    service = module.get<TimeTrackingService>(TimeTrackingService);
    repository = module.get<Repository<TimeEntry>>(getRepositoryToken(TimeEntry));
  });

  it('should create time entry', async () => {
    const createDto: CreateTimeEntryDto = {
      hours: 8,
      taskId: 'task-123',
      date: '2023-08-01'
    };

    jest.spyOn(repository, 'save').mockResolvedValue(mockTimeEntry);

    const result = await service.create(createDto, 'user-123');

    expect(repository.save).toHaveBeenCalled();
    expect(result).toEqual(mockTimeEntry);
  });
});
```

### Integration Testing
```typescript
describe('TimeTrackingController (e2e)', () => {
  let app: INestApplication;

  beforeEach(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule]
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  it('POST /time-entries should create time entry', () => {
    return request(app.getHttpServer())
      .post('/api/time-entries')
      .send({
        hours: 8,
        taskId: 'task-123',
        date: '2023-08-01'
      })
      .expect(201)
      .expect((res) => {
        expect(res.body.hours).toBe(8);
      });
  });
});
```

## Performance Optimization

### Database Optimization
```typescript
// Use database indexing
@Entity('time_entries')
@Index(['user', 'date'])
@Index(['task', 'date'])
export class TimeEntry {
  // Entity definition
}

// Use query optimization
async findTimeEntriesOptimized(userId: string): Promise<TimeEntry[]> {
  return this.repository
    .createQueryBuilder('te')
    .leftJoinAndSelect('te.task', 'task')
    .leftJoinAndSelect('task.project', 'project')
    .where('te.user_id = :userId', { userId })
    .orderBy('te.date', 'DESC')
    .limit(100)
    .getMany();
}
```

### Caching with Redis
```typescript
@Injectable()
export class CacheService {
  constructor(@Inject('REDIS_CLIENT') private redis: Redis) {}

  async get<T>(key: string): Promise<T | null> {
    const value = await this.redis.get(key);
    return value ? JSON.parse(value) : null;
  }

  async set(key: string, value: any, ttl = 3600): Promise<void> {
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async del(key: string): Promise<void> {
    await this.redis.del(key);
  }
}
```

## Security Guidelines
- Always validate input data with DTOs
- Use parameterized queries to prevent SQL injection
- Implement rate limiting for API endpoints
- Sanitize user input
- Use HTTPS in production
- Implement proper CORS configuration
- Store sensitive data in environment variables
- Implement audit logging for sensitive operations

## Code Quality Standards
- Use TypeScript strict mode
- Write comprehensive unit and integration tests
- Follow NestJS best practices
- Use meaningful naming conventions
- Document complex business logic
- Implement proper error handling
- Use dependency injection consistently
- Follow SOLID principles
