---
name: error-handling
description: |
  Comprehensive error handling for CompileForge: Angular global error handler, HTTP
  error interceptor, NestJS exception filters, user-friendly error messages, error
  logging and monitoring, graceful degradation, retry mechanisms, validation errors,
  and Supabase error handling. Includes error display components and Sentry integration.
  Triggers on: "error", "exception", "error handling", "error message", "try-catch".
---

# Error Handling Skill

## Purpose

Implement comprehensive, user-friendly error handling across CompileForge frontend and backend. Catch all errors gracefully, display helpful messages to users, log errors for debugging, and ensure the application remains stable even when things go wrong.

## When to Use

This Skill activates when:
- Implementing error handling
- User mentions: "error", "exception", "error handling", "try-catch", "error message"
- Setting up global error handlers
- Creating custom exceptions
- Adding error logging/monitoring
- Improving error user experience
- Handling validation errors
- Managing API error responses

## Prerequisites

- Angular 18+ with standalone components
- NestJS backend with exception filters
- Understanding of HTTP status codes
- Material Design for error UI
- Optional: Sentry for error monitoring
- Supabase error handling

---

## Quick Reference

### Error Types

| Type | Where | Example | Handler |
|------|-------|---------|---------|
| **HTTP 4xx** | API calls | 401, 403, 404 | HTTP interceptor |
| **HTTP 5xx** | Server errors | 500, 503 | Global error handler |
| **Client errors** | JS runtime | TypeError, ReferenceError | Global error handler |
| **Validation** | Forms, DTOs | Invalid input | Validation pipes |
| **Supabase** | Database | RLS violation | Service layer |
| **Network** | Connectivity | Timeout, offline | HTTP interceptor |

### Error Status Codes

| Code | Meaning | User Message | Action |
|------|---------|--------------|--------|
| **400** | Bad Request | "Invalid input. Please check your data" | Show validation errors |
| **401** | Unauthorized | "Please log in to continue" | Redirect to login |
| **403** | Forbidden | "You don't have permission" | Show error, disable action |
| **404** | Not Found | "Item not found" | Redirect or show 404 page |
| **422** | Validation Error | Show field-specific errors | Highlight fields |
| **429** | Too Many Requests | "Too many attempts. Try again later" | Show cooldown timer |
| **500** | Server Error | "Server error. We're working on it" | Log error, retry option |
| **503** | Service Unavailable | "Service temporarily unavailable" | Show maintenance page |

**Full Guide**: [messages/error-messages.md](messages/error-messages.md)

---

## Core Patterns

### Pattern 1: Global Error Handler (Angular)

**When**: Catching all unhandled errors in Angular app

**Global Error Handler**:
```typescript
// apps/frontend/src/app/core/error-handler.service.ts
import { ErrorHandler, Injectable, inject } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { Router } from '@angular/router';
import { NotificationService } from './notification.service';

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  private notification = inject(NotificationService);
  private router = inject(Router);

  handleError(error: Error | HttpErrorResponse): void {
    console.error('Error caught by global handler:', error);

    if (error instanceof HttpErrorResponse) {
      this.handleHttpError(error);
    } else {
      this.handleClientError(error);
    }

    // Log to error monitoring service
    this.logError(error);
  }

  private handleHttpError(error: HttpErrorResponse): void {
    const message = this.getHttpErrorMessage(error);

    // Handle specific status codes
    switch (error.status) {
      case 401:
        this.notification.error('Your session has expired. Please log in again.');
        this.router.navigate(['/login']);
        break;

      case 403:
        this.notification.error('You do not have permission to perform this action.');
        break;

      case 404:
        this.notification.error('The requested resource was not found.');
        break;

      case 422:
        // Validation errors - handled by form
        break;

      case 429:
        this.notification.error('Too many requests. Please try again later.');
        break;

      case 500:
      case 503:
        this.notification.error('Server error. Please try again later.');
        break;

      default:
        this.notification.error(message);
    }
  }

  private handleClientError(error: Error): void {
    // User-friendly message
    this.notification.error('An unexpected error occurred. Please refresh the page.');

    // Log technical details
    console.error('Client error:', error);
  }

  private getHttpErrorMessage(error: HttpErrorResponse): string {
    // Try to extract message from error response
    if (error.error?.message) {
      return error.error.message;
    }

    // Fallback messages
    switch (error.status) {
      case 0:
        return 'Network error. Please check your internet connection.';
      case 400:
        return 'Invalid request. Please check your input.';
      case 401:
        return 'Authentication required. Please log in.';
      case 403:
        return 'Access denied.';
      case 404:
        return 'Resource not found.';
      case 500:
        return 'Server error. Please try again later.';
      default:
        return 'An error occurred. Please try again.';
    }
  }

  private logError(error: Error | HttpErrorResponse): void {
    if (environment.production) {
      // Send to Sentry or other monitoring service
      // Sentry.captureException(error);
    }
  }
}

// Register in app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    { provide: ErrorHandler, useClass: GlobalErrorHandler },
    // ... other providers
  ]
};
```

**Notification Service**:
```typescript
// apps/frontend/src/app/core/services/notification.service.ts
import { Injectable, inject } from '@angular/core';
import { MatSnackBar } from '@angular/material/snack-bar';

@Injectable({ providedIn: 'root' })
export class NotificationService {
  private snackBar = inject(MatSnackBar);

  success(message: string) {
    this.snackBar.open(message, 'Close', {
      duration: 3000,
      panelClass: ['success-snackbar']
    });
  }

  error(message: string) {
    this.snackBar.open(message, 'Close', {
      duration: 5000,
      panelClass: ['error-snackbar']
    });
  }

  info(message: string) {
    this.snackBar.open(message, 'Close', {
      duration: 3000,
      panelClass: ['info-snackbar']
    });
  }

  warning(message: string) {
    this.snackBar.open(message, 'Close', {
      duration: 4000,
      panelClass: ['warning-snackbar']
    });
  }
}
```

**Key Benefits**:
- ✅ Catches all unhandled errors
- ✅ User-friendly error messages
- ✅ Automatic redirect on 401
- ✅ Error logging to monitoring
- ✅ Consistent error handling

**Full Guide**: [frontend/angular-error-handling.md](frontend/angular-error-handling.md)

---

### Pattern 2: HTTP Error Interceptor

**When**: Handling HTTP errors before they reach components

**HTTP Error Interceptor**:
```typescript
// apps/frontend/src/app/core/interceptors/http-error.interceptor.ts
import { HttpInterceptorFn, HttpErrorResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import { catchError, retry, timer } from 'rxjs';
import { NotificationService } from '../services/notification.service';

export const httpErrorInterceptor: HttpInterceptorFn = (req, next) => {
  const notification = inject(NotificationService);
  const router = inject(Router);

  return next(req).pipe(
    // Retry failed requests (except 4xx errors)
    retry({
      count: 2,
      delay: (error, retryCount) => {
        // Don't retry client errors (4xx)
        if (error instanceof HttpErrorResponse && error.status >= 400 && error.status < 500) {
          throw error;
        }

        // Exponential backoff: 1s, 2s
        return timer(1000 * retryCount);
      }
    }),

    catchError((error: HttpErrorResponse) => {
      // Handle specific errors
      if (error.status === 401) {
        // Clear auth state
        localStorage.removeItem('token');

        // Redirect to login
        router.navigate(['/login'], {
          queryParams: { returnUrl: router.url }
        });
      }

      if (error.status === 0) {
        // Network error
        notification.error('Network error. Please check your connection.');
      }

      // Re-throw to let global error handler manage it
      throw error;
    })
  );
};

// Register in app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([httpErrorInterceptor])
    )
  ]
};
```

**Key Benefits**:
- ✅ Automatic retry for transient errors
- ✅ Centralized 401 handling
- ✅ Network error detection
- ✅ Exponential backoff

---

### Pattern 3: NestJS Exception Filters

**When**: Handling errors in NestJS backend

**Global Exception Filter**:
```typescript
// apps/backend/src/common/filters/all-exceptions.filter.ts
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
  Logger
} from '@nestjs/common';
import { FastifyReply, FastifyRequest } from 'fastify';

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<FastifyReply>();
    const request = ctx.getRequest<FastifyRequest>();

    const status = exception instanceof HttpException
      ? exception.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    const message = exception instanceof HttpException
      ? exception.message
      : 'Internal server error';

    // Get validation errors if available
    const errors = exception instanceof HttpException
      ? (exception.getResponse() as any).errors
      : undefined;

    // Log error
    this.logger.error(
      `${request.method} ${request.url} - Status: ${status} - ${exception}`
    );

    // Send response
    response.status(status).send({
      statusCode: status,
      message,
      errors,
      timestamp: new Date().toISOString(),
      path: request.url
    });
  }
}

// Register in main.ts
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter } from '@nestjs/platform-fastify';

async function bootstrap() {
  const app = await NestFactory.create(AppModule, new FastifyAdapter());

  app.useGlobalFilters(new AllExceptionsFilter());

  await app.listen(3000);
}
bootstrap();
```

**Custom Exceptions**:
```typescript
// apps/backend/src/common/exceptions/business.exceptions.ts
import { HttpException, HttpStatus } from '@nestjs/common';

export class CourseNotFoundException extends HttpException {
  constructor(courseId: string) {
    super(`Course with ID ${courseId} not found`, HttpStatus.NOT_FOUND);
  }
}

export class EnrollmentFullException extends HttpException {
  constructor() {
    super('This course is full', HttpStatus.CONFLICT);
  }
}

export class AlreadyEnrolledException extends HttpException {
  constructor() {
    super('You are already enrolled in this course', HttpStatus.CONFLICT);
  }
}

export class AssignmentLateException extends HttpException {
  constructor() {
    super('This assignment is past the due date', HttpStatus.FORBIDDEN);
  }
}

export class InsufficientPermissionsException extends HttpException {
  constructor(action: string) {
    super(`You do not have permission to ${action}`, HttpStatus.FORBIDDEN);
  }
}
```

**Usage in Services**:
```typescript
// apps/backend/src/courses/courses.service.ts
import { Injectable } from '@nestjs/common';
import { CourseNotFoundException } from '../common/exceptions/business.exceptions';

@Injectable()
export class CoursesService {
  async getCourse(id: string) {
    const course = await this.prisma.course.findUnique({ where: { id } });

    if (!course) {
      throw new CourseNotFoundException(id);
    }

    return course;
  }

  async enrollInCourse(courseId: string, studentId: string) {
    const course = await this.getCourse(courseId);

    // Check enrollment limit
    const currentEnrollments = await this.prisma.enrollment.count({
      where: { courseId }
    });

    if (course.maxStudents && currentEnrollments >= course.maxStudents) {
      throw new EnrollmentFullException();
    }

    // Check if already enrolled
    const existing = await this.prisma.enrollment.findUnique({
      where: {
        studentId_courseId: { studentId, courseId }
      }
    });

    if (existing) {
      throw new AlreadyEnrolledException();
    }

    // Create enrollment
    return this.prisma.enrollment.create({
      data: { studentId, courseId, status: 'active' }
    });
  }
}
```

**Key Benefits**:
- ✅ Consistent error format
- ✅ Descriptive custom exceptions
- ✅ Automatic error logging
- ✅ User-friendly error messages

**Full Guide**: [backend/nestjs-error-handling.md](backend/nestjs-error-handling.md)

---

### Pattern 4: Validation Error Handling

**When**: Handling form validation errors

**Backend Validation**:
```typescript
// apps/backend/src/courses/dto/create-course.dto.ts
import { z } from 'zod';
import { createZodDto } from 'nestjs-zod';

const CreateCourseSchema = z.object({
  title: z.string().min(3).max(100),
  description: z.string().min(10).max(1000),
  category: z.enum(['frontend', 'backend', 'fullstack', 'devops']),
  maxStudents: z.number().int().positive().optional()
});

export class CreateCourseDto extends createZodDto(CreateCourseSchema) {}

// Controller with automatic validation
@Controller('courses')
export class CoursesController {
  @Post()
  @UsePipes(ZodValidationPipe)
  async createCourse(@Body() dto: CreateCourseDto) {
    return this.coursesService.create(dto);
  }
}
```

**Frontend Validation Display**:
```typescript
// apps/frontend/src/app/courses/course-form.component.ts
import { Component, signal } from '@angular/core';
import { FormBuilder, Validators } from '@angular/forms';

@Component({
  selector: 'app-course-form',
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <mat-form-field>
        <input matInput formControlName="title" placeholder="Course Title">
        @if (form.controls.title.invalid && form.controls.title.touched) {
          <mat-error>
            @if (form.controls.title.errors?.['required']) {
              Title is required
            }
            @if (form.controls.title.errors?.['minlength']) {
              Title must be at least 3 characters
            }
          </mat-error>
        }
      </mat-form-field>

      <mat-form-field>
        <textarea matInput formControlName="description"
          placeholder="Description"></textarea>
        @if (form.controls.description.invalid && form.controls.description.touched) {
          <mat-error>
            @if (form.controls.description.errors?.['required']) {
              Description is required
            }
            @if (form.controls.description.errors?.['minlength']) {
              Description must be at least 10 characters
            }
          </mat-error>
        }
      </mat-form-field>

      <!-- Server validation errors -->
      @if (serverErrors()) {
        <app-error-message [message]="serverErrors()!"></app-error-message>
      }

      <button mat-raised-button color="primary"
        [disabled]="form.invalid || submitting()">
        Create Course
      </button>
    </form>
  `
})
export class CourseFormComponent {
  private fb = inject(FormBuilder);
  private courseService = inject(CourseService);

  serverErrors = signal<string | null>(null);
  submitting = signal(false);

  form = this.fb.group({
    title: ['', [Validators.required, Validators.minLength(3)]],
    description: ['', [Validators.required, Validators.minLength(10)]],
    category: ['', Validators.required]
  });

  async onSubmit() {
    if (this.form.invalid) return;

    this.submitting.set(true);
    this.serverErrors.set(null);

    try {
      await this.courseService.create(this.form.value);
      // Success
    } catch (error: any) {
      // Display server validation errors
      if (error.status === 422 && error.error?.errors) {
        const errors = error.error.errors;
        this.serverErrors.set(Object.values(errors).join(', '));
      }
    } finally {
      this.submitting.set(false);
    }
  }
}
```

---

### Pattern 5: Error Display Components

**When**: Showing errors to users

**Error Message Component**:
```typescript
// apps/frontend/src/app/shared/error-message.component.ts
import { Component, input, output } from '@angular/core';
import { MatIconModule } from '@angular/material/icon';
import { MatButtonModule } from '@angular/material/button';

@Component({
  selector: 'app-error-message',
  standalone: true,
  imports: [MatIconModule, MatButtonModule],
  template: `
    <div class="error-message" role="alert">
      <mat-icon class="error-icon">error</mat-icon>
      <div class="error-content">
        <strong>{{ title() }}</strong>
        <p>{{ message() }}</p>
      </div>
      @if (retry()) {
        <button mat-button (click)="retry()!()" class="retry-button">
          Retry
        </button>
      }
    </div>
  `,
  styles: [`
    .error-message {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      padding: 16px;
      background: #fee2e2;
      border-left: 4px solid #dc2626;
      border-radius: 4px;
      margin: 16px 0;

      .error-icon {
        color: #dc2626;
        flex-shrink: 0;
      }

      .error-content {
        flex: 1;

        strong {
          color: #7f1d1d;
          display: block;
          margin-bottom: 4px;
        }

        p {
          color: #991b1b;
          margin: 0;
        }
      }

      .retry-button {
        flex-shrink: 0;
      }
    }
  `]
})
export class ErrorMessageComponent {
  title = input('Error');
  message = input.required<string>();
  retry = input<() => void>();
}
```

**Full Page Error Component**:
```typescript
// apps/frontend/src/app/shared/error-page.component.ts
@Component({
  selector: 'app-error-page',
  standalone: true,
  template: `
    <div class="error-page">
      <mat-icon class="error-icon-large">error_outline</mat-icon>
      <h1>{{ title() }}</h1>
      <p>{{ message() }}</p>
      <div class="actions">
        <button mat-raised-button color="primary" (click)="goHome()">
          Go Home
        </button>
        @if (retry()) {
          <button mat-button (click)="retry()!()">
            Try Again
          </button>
        }
      </div>
    </div>
  `,
  styles: [`
    .error-page {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 60vh;
      text-align: center;
      padding: 24px;

      .error-icon-large {
        font-size: 96px;
        width: 96px;
        height: 96px;
        color: #dc2626;
        margin-bottom: 24px;
      }

      h1 {
        margin: 0 0 16px 0;
        color: #1f2937;
      }

      p {
        color: #6b7280;
        max-width: 500px;
        margin: 0 0 32px 0;
      }

      .actions {
        display: flex;
        gap: 12px;
      }
    }
  `]
})
export class ErrorPageComponent {
  private router = inject(Router);

  title = input('Something went wrong');
  message = input('We encountered an error. Please try again.');
  retry = input<() => void>();

  goHome() {
    this.router.navigate(['/']);
  }
}
```

**Key Benefits**:
- ✅ Consistent error UI
- ✅ User-friendly messages
- ✅ Retry mechanism
- ✅ Accessibility support
- ✅ Reusable components

---

## Decision Trees

### Which Error Handler?

```
Error type?
├─ HTTP error → HTTP interceptor + Global error handler
├─ Validation error → Form validation + Backend DTO validation
├─ Business logic error → Custom exception in service
├─ Client JS error → Global error handler
└─ Supabase error → Service layer try-catch
```

---

## Validation Checklist

After implementing error handling:

### Frontend
- [ ] Global error handler registered
- [ ] HTTP error interceptor configured
- [ ] Error display components created
- [ ] 401 redirects to login
- [ ] User-friendly error messages
- [ ] Retry mechanism for transient errors

### Backend
- [ ] Global exception filter registered
- [ ] Custom exceptions created
- [ ] Validation pipes configured
- [ ] Consistent error response format
- [ ] Error logging enabled
- [ ] HTTP status codes correct

### Monitoring
- [ ] Sentry or logging service integrated
- [ ] Errors logged in production
- [ ] Error alerts configured
- [ ] Error tracking dashboard set up

---

## Common Issues & Solutions

### Issue 1: "Errors not caught by global handler"

**Problem**: Some errors bypass global error handler

**Solution**:
```typescript
// Ensure error handler is registered
export const appConfig: ApplicationConfig = {
  providers: [
    { provide: ErrorHandler, useClass: GlobalErrorHandler }
  ]
};

// For async errors, wrap in zone
import { NgZone } from '@angular/core';

constructor(private zone: NgZone) {}

async someAsyncOperation() {
  try {
    // ...
  } catch (error) {
    this.zone.run(() => {
      throw error; // Will be caught by global handler
    });
  }
}
```

---

## Integration with Other Skills

### With supabase-integration (Skill 9)
- Handle RLS policy violations
- Handle auth errors
- Handle database errors

### With validation (multiple skills)
- Form validation errors
- DTO validation errors
- Business rule violations

---

## Tips & Best Practices

### Frontend
✅ Never expose technical details to users
✅ Always log errors in production
✅ Provide retry for transient errors
✅ Redirect to login on 401
✅ Show field-specific validation errors
❌ Don't show stack traces to users
❌ Don't ignore errors silently

### Backend
✅ Use custom exceptions for business logic
✅ Return consistent error format
✅ Use correct HTTP status codes
✅ Log all errors with context
✅ Validate input with Zod
❌ Don't expose internal errors
❌ Don't use generic "Error" messages

---

## Additional Resources

### Frontend Error Handling
- [Angular Error Handling](frontend/angular-error-handling.md) - Complete Angular patterns

### Backend Error Handling
- [NestJS Error Handling](backend/nestjs-error-handling.md) - Exception filters and custom exceptions

### Error Messages
- [Error Messages](messages/error-messages.md) - User-friendly messages catalog

### Monitoring
- [Error Monitoring](monitoring/error-monitoring.md) - Sentry integration and logging

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: supabase-integration, angular-modern-features, validation
