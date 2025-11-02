# Error Monitoring Complete

Complete guide to error logging and monitoring with Sentry.

---

## Sentry Setup (Frontend)

### Install Sentry

```bash
# Install Sentry SDK
pnpm add @sentry/angular @sentry/tracing
```

### Configure Sentry

```typescript
// apps/frontend/src/app/core/sentry.config.ts
import * as Sentry from '@sentry/angular';
import { environment } from '../../environments/environment';

export function initSentry() {
  if (!environment.production) {
    return; // Don't initialize in development
  }

  Sentry.init({
    dsn: environment.sentryDsn,
    environment: environment.name,
    release: environment.version,

    // Performance monitoring
    integrations: [
      new Sentry.BrowserTracing({
        tracingOrigins: ['localhost', environment.apiUrl],
        routingInstrumentation: Sentry.routingInstrumentation
      })
    ],

    // Sample rate for performance monitoring
    tracesSampleRate: 0.1, // 10% of transactions

    // Filter sensitive data
    beforeSend(event, hint) {
      // Remove sensitive data
      if (event.request) {
        delete event.request.cookies;
        delete event.request.headers;
      }

      // Don't send errors from browser extensions
      if (event.exception) {
        const values = event.exception.values || [];
        for (const value of values) {
          if (value.stacktrace) {
            const frames = value.stacktrace.frames || [];
            for (const frame of frames) {
              if (frame.filename?.startsWith('chrome-extension://')) {
                return null; // Don't send
              }
            }
          }
        }
      }

      return event;
    },

    // Ignore specific errors
    ignoreErrors: [
      // Browser extensions
      'top.GLOBALS',
      // Random plugins/extensions
      'originalCreateNotification',
      'canvas.contentDocument',
      'MyApp_RemoveAllHighlights',
      // Network errors
      'NetworkError',
      'Network request failed',
      // Aborted requests
      'AbortError'
    ]
  });
}

// Register error handler in app.config.ts
import { ApplicationConfig, ErrorHandler } from '@angular/core';
import * as Sentry from '@sentry/angular';
import { initSentry } from './core/sentry.config';

// Initialize Sentry before app
initSentry();

export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: ErrorHandler,
      useValue: Sentry.createErrorHandler({
        showDialog: false, // Don't show Sentry dialog
        logErrors: true     // Log to console
      })
    },
    {
      provide: Sentry.TraceService,
      deps: [Router]
    }
  ]
};
```

### Environment Configuration

```typescript
// apps/frontend/src/environments/environment.prod.ts
export const environment = {
  production: true,
  name: 'production',
  version: '1.0.0', // From package.json
  apiUrl: 'https://api.compileforge.com',
  sentryDsn: 'https://your-sentry-dsn@sentry.io/project-id'
};
```

---

## Sentry Setup (Backend)

### Install Sentry

```bash
# Install Sentry SDK
pnpm add @sentry/node @sentry/tracing
```

### Configure Sentry

```typescript
// apps/backend/src/common/sentry/sentry.service.ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import * as Sentry from '@sentry/node';
import { ProfilingIntegration } from '@sentry/profiling-node';

@Injectable()
export class SentryService implements OnModuleInit {
  constructor(private config: ConfigService) {}

  onModuleInit() {
    const environment = this.config.get('NODE_ENV');

    if (environment === 'production') {
      this.initSentry();
    }
  }

  private initSentry() {
    Sentry.init({
      dsn: this.config.get('SENTRY_DSN'),
      environment: this.config.get('NODE_ENV'),
      release: this.config.get('APP_VERSION'),

      // Performance monitoring
      tracesSampleRate: 0.1, // 10% of transactions

      // Profiling
      profilesSampleRate: 0.1,
      integrations: [new ProfilingIntegration()],

      // Filter sensitive data
      beforeSend(event, hint) {
        // Remove passwords and tokens from request data
        if (event.request?.data) {
          const data = event.request.data;
          if (typeof data === 'object') {
            delete data.password;
            delete data.token;
            delete data.accessToken;
            delete data.refreshToken;
          }
        }

        return event;
      }
    });
  }

  captureException(error: Error, context?: Record<string, any>) {
    Sentry.captureException(error, {
      extra: context
    });
  }

  captureMessage(message: string, level: Sentry.SeverityLevel = 'info') {
    Sentry.captureMessage(message, level);
  }

  setUser(user: { id: string; email: string; role: string }) {
    Sentry.setUser({
      id: user.id,
      email: user.email,
      role: user.role
    });
  }

  clearUser() {
    Sentry.setUser(null);
  }
}
```

### Sentry Module

```typescript
// apps/backend/src/common/sentry/sentry.module.ts
import { Module, Global } from '@nestjs/common';
import { SentryService } from './sentry.service';

@Global()
@Module({
  providers: [SentryService],
  exports: [SentryService]
})
export class SentryModule {}

// Register in app.module.ts
@Module({
  imports: [SentryModule, /* other modules */]
})
export class AppModule {}
```

### Update Exception Filter

```typescript
// apps/backend/src/common/filters/all-exceptions.filter.ts
import { ExceptionFilter, Catch, ArgumentsHost, Logger } from '@nestjs/common';
import { SentryService } from '../sentry/sentry.service';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  constructor(private sentry: SentryService) {}

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const request = ctx.getRequest();
    const response = ctx.getResponse();

    // ... build error response ...

    // Log to Sentry (only for 5xx errors)
    if (errorResponse.statusCode >= 500) {
      this.sentry.captureException(exception as Error, {
        request: {
          method: request.method,
          url: request.url,
          headers: this.sanitizeHeaders(request.headers)
        },
        user: request.user ? {
          id: request.user.id,
          email: request.user.email
        } : undefined
      });
    }

    response.status(errorResponse.statusCode).send(errorResponse);
  }

  private sanitizeHeaders(headers: Record<string, any>) {
    const sanitized = { ...headers };
    delete sanitized.authorization;
    delete sanitized.cookie;
    return sanitized;
  }
}
```

---

## Custom Logging Service

```typescript
// apps/backend/src/common/logging/logger.service.ts
import { Injectable, LoggerService as NestLoggerService } from '@nestjs/common';
import { SentryService } from '../sentry/sentry.service';
import * as fs from 'fs';
import * as path from 'path';

export enum LogLevel {
  ERROR = 'error',
  WARN = 'warn',
  INFO = 'info',
  DEBUG = 'debug'
}

interface LogEntry {
  timestamp: string;
  level: LogLevel;
  message: string;
  context?: string;
  trace?: string;
  metadata?: Record<string, any>;
}

@Injectable()
export class LoggerService implements NestLoggerService {
  private logDir = path.join(process.cwd(), 'logs');

  constructor(private sentry: SentryService) {
    // Create logs directory
    if (!fs.existsSync(this.logDir)) {
      fs.mkdirSync(this.logDir, { recursive: true });
    }
  }

  log(message: string, context?: string) {
    this.writeLog(LogLevel.INFO, message, context);
  }

  error(message: string, trace?: string, context?: string) {
    this.writeLog(LogLevel.ERROR, message, context, trace);

    // Send to Sentry
    this.sentry.captureMessage(message, 'error');
  }

  warn(message: string, context?: string) {
    this.writeLog(LogLevel.WARN, message, context);
  }

  debug(message: string, context?: string) {
    this.writeLog(LogLevel.DEBUG, message, context);
  }

  private writeLog(
    level: LogLevel,
    message: string,
    context?: string,
    trace?: string
  ) {
    const entry: LogEntry = {
      timestamp: new Date().toISOString(),
      level,
      message,
      context,
      trace
    };

    // Console output
    const formatted = this.formatLogEntry(entry);
    console.log(formatted);

    // File output (production only)
    if (process.env.NODE_ENV === 'production') {
      this.writeToFile(entry);
    }
  }

  private formatLogEntry(entry: LogEntry): string {
    const { timestamp, level, message, context } = entry;
    const contextStr = context ? `[${context}]` : '';
    const levelStr = level.toUpperCase().padEnd(5);

    return `${timestamp} ${levelStr} ${contextStr} ${message}`;
  }

  private writeToFile(entry: LogEntry) {
    const date = new Date().toISOString().split('T')[0];
    const filename = `${date}.log`;
    const filepath = path.join(this.logDir, filename);

    const logLine = JSON.stringify(entry) + '\n';

    fs.appendFile(filepath, logLine, (err) => {
      if (err) {
        console.error('Failed to write log:', err);
      }
    });
  }

  // Log with metadata
  logWithMetadata(
    level: LogLevel,
    message: string,
    metadata: Record<string, any>,
    context?: string
  ) {
    const entry: LogEntry = {
      timestamp: new Date().toISOString(),
      level,
      message,
      context,
      metadata
    };

    console.log(this.formatLogEntry(entry), metadata);

    if (process.env.NODE_ENV === 'production') {
      this.writeToFile(entry);
    }

    // Send to Sentry for errors
    if (level === LogLevel.ERROR) {
      this.sentry.captureMessage(message, 'error');
    }
  }
}
```

---

## Usage Examples

### Frontend Error Tracking

```typescript
// apps/frontend/src/app/core/error-handler.service.ts
import * as Sentry from '@sentry/angular';

export class GlobalErrorHandler implements ErrorHandler {
  handleError(error: Error | HttpErrorResponse): void {
    // ... handle error display ...

    // Send to Sentry
    if (environment.production) {
      if (error instanceof HttpErrorResponse) {
        Sentry.captureException(error, {
          tags: {
            type: 'http_error',
            status: error.status
          },
          extra: {
            url: error.url,
            statusText: error.statusText
          }
        });
      } else {
        Sentry.captureException(error, {
          tags: {
            type: 'client_error'
          }
        });
      }
    }
  }
}
```

### Backend Error Tracking

```typescript
// apps/backend/src/courses/courses.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { SentryService } from '../common/sentry/sentry.service';

@Injectable()
export class CoursesService {
  private readonly logger = new Logger(CoursesService.name);

  constructor(
    private prisma: PrismaService,
    private sentry: SentryService
  ) {}

  async enrollInCourse(courseId: string, studentId: string) {
    try {
      // Business logic...
      return await this.prisma.enrollment.create({
        data: { courseId, studentId, status: 'active' }
      });
    } catch (error) {
      // Log error
      this.logger.error(
        `Failed to enroll student ${studentId} in course ${courseId}`,
        error.stack
      );

      // Send to Sentry with context
      this.sentry.captureException(error, {
        courseId,
        studentId,
        operation: 'enrollInCourse'
      });

      throw error;
    }
  }
}
```

### Custom Event Tracking

```typescript
// Track custom events in Sentry
import * as Sentry from '@sentry/angular';

// Frontend
export class CourseService {
  async createCourse(data: CreateCourseDto) {
    const transaction = Sentry.startTransaction({
      name: 'Create Course',
      op: 'course.create'
    });

    try {
      const course = await this.http.post('/courses', data).toPromise();

      // Track success
      Sentry.captureMessage('Course created', {
        level: 'info',
        tags: { courseId: course.id }
      });

      transaction.setStatus('ok');
      return course;
    } catch (error) {
      transaction.setStatus('error');
      throw error;
    } finally {
      transaction.finish();
    }
  }
}
```

---

## Performance Monitoring

```typescript
// apps/backend/src/common/interceptors/performance.interceptor.ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';
import * as Sentry from '@sentry/node';

@Injectable()
export class PerformanceInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const { method, url } = request;

    // Start Sentry transaction
    const transaction = Sentry.startTransaction({
      op: 'http.server',
      name: `${method} ${url}`,
      data: {
        method,
        url
      }
    });

    Sentry.getCurrentHub().configureScope((scope) => {
      scope.setSpan(transaction);
    });

    const start = Date.now();

    return next.handle().pipe(
      tap({
        next: () => {
          const duration = Date.now() - start;

          // Log slow requests
          if (duration > 1000) {
            Sentry.captureMessage(`Slow request: ${method} ${url}`, {
              level: 'warning',
              extra: { duration }
            });
          }

          transaction.setStatus('ok');
          transaction.finish();
        },
        error: (error) => {
          transaction.setStatus('error');
          transaction.finish();
        }
      })
    );
  }
}
```

---

## Log Rotation

```typescript
// apps/backend/src/common/logging/log-rotation.service.ts
import { Injectable } from '@nestjs/common';
import { Cron, CronExpression } from '@nestjs/schedule';
import * as fs from 'fs';
import * as path from 'path';

@Injectable()
export class LogRotationService {
  private logDir = path.join(process.cwd(), 'logs');

  // Run daily at midnight
  @Cron(CronExpression.EVERY_DAY_AT_MIDNIGHT)
  async rotateLogs() {
    try {
      const files = fs.readdirSync(this.logDir);
      const thirtyDaysAgo = Date.now() - 30 * 24 * 60 * 60 * 1000;

      for (const file of files) {
        const filepath = path.join(this.logDir, file);
        const stats = fs.statSync(filepath);

        // Delete logs older than 30 days
        if (stats.mtimeMs < thirtyDaysAgo) {
          fs.unlinkSync(filepath);
          console.log(`Deleted old log file: ${file}`);
        }
      }
    } catch (error) {
      console.error('Failed to rotate logs:', error);
    }
  }
}
```

---

## Error Dashboard

```typescript
// apps/frontend/src/app/admin/error-dashboard.component.ts
import { Component, signal } from '@angular/core';

interface ErrorSummary {
  total: number;
  byType: Record<string, number>;
  byStatus: Record<number, number>;
  recent: ErrorLog[];
}

@Component({
  selector: 'app-error-dashboard',
  template: `
    <div class="error-dashboard">
      <h2>Error Monitoring</h2>

      <div class="stats">
        <mat-card>
          <h3>Total Errors (24h)</h3>
          <p class="stat-value">{{ summary().total }}</p>
        </mat-card>

        <mat-card>
          <h3>By Type</h3>
          @for (type of objectKeys(summary().byType); track type) {
            <div class="stat-row">
              <span>{{ type }}</span>
              <span>{{ summary().byType[type] }}</span>
            </div>
          }
        </mat-card>

        <mat-card>
          <h3>By Status Code</h3>
          @for (status of objectKeys(summary().byStatus); track status) {
            <div class="stat-row">
              <span>{{ status }}</span>
              <span>{{ summary().byStatus[status] }}</span>
            </div>
          }
        </mat-card>
      </div>

      <div class="recent-errors">
        <h3>Recent Errors</h3>
        <table mat-table [dataSource]="summary().recent">
          <ng-container matColumnDef="timestamp">
            <th mat-header-cell *matHeaderCellDef>Time</th>
            <td mat-cell *matCellDef="let error">
              {{ error.timestamp | date:'short' }}
            </td>
          </ng-container>

          <ng-container matColumnDef="message">
            <th mat-header-cell *matHeaderCellDef>Message</th>
            <td mat-cell *matCellDef="let error">{{ error.message }}</td>
          </ng-container>

          <ng-container matColumnDef="status">
            <th mat-header-cell *matHeaderCellDef>Status</th>
            <td mat-cell *matCellDef="let error">{{ error.statusCode }}</td>
          </ng-container>

          <tr mat-header-row *matHeaderRowDef="columns"></tr>
          <tr mat-row *matRowDef="let row; columns: columns;"></tr>
        </table>
      </div>
    </div>
  `
})
export class ErrorDashboardComponent {
  summary = signal<ErrorSummary>({
    total: 0,
    byType: {},
    byStatus: {},
    recent: []
  });

  columns = ['timestamp', 'message', 'status'];

  objectKeys = Object.keys;

  async ngOnInit() {
    await this.loadErrorSummary();
  }

  async loadErrorSummary() {
    // Fetch from API
    const summary = await this.errorService.getSummary();
    this.summary.set(summary);
  }
}
```

---

## Key Takeaways

✅ Set up Sentry for production error tracking
✅ Filter sensitive data before sending
✅ Log all errors with context
✅ Monitor performance with transactions
✅ Rotate logs regularly (30-day retention)
✅ Create error dashboard for admins
✅ Track custom events
✅ Set up alerts for critical errors
