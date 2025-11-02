# Angular Error Handling Complete

Complete guide to error handling in Angular 18+.

---

## Global Error Handler

```typescript
// apps/frontend/src/app/core/error-handler.service.ts
import { ErrorHandler, Injectable, inject, NgZone } from '@angular/core';
import { HttpErrorResponse } from '@angular/common/http';
import { Router } from '@angular/router';
import { NotificationService } from './services/notification.service';

interface ErrorLogEntry {
  timestamp: Date;
  message: string;
  stack?: string;
  url?: string;
  statusCode?: number;
}

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  private notification = inject(NotificationService);
  private router = inject(Router);
  private zone = inject(NgZone);

  private errorLog: ErrorLogEntry[] = [];

  handleError(error: Error | HttpErrorResponse): void {
    // Run inside Angular zone to ensure change detection
    this.zone.run(() => {
      console.error('Error caught by global handler:', error);

      if (error instanceof HttpErrorResponse) {
        this.handleHttpError(error);
      } else {
        this.handleClientError(error);
      }

      // Log error
      this.logError(error);

      // Send to monitoring service
      this.sendToMonitoring(error);
    });
  }

  private handleHttpError(error: HttpErrorResponse): void {
    const message = this.getHttpErrorMessage(error);

    switch (error.status) {
      case 0:
        // Network error
        this.notification.error('Network error. Please check your connection.');
        break;

      case 400:
        this.notification.error('Invalid request. Please check your input.');
        break;

      case 401:
        this.notification.error('Your session has expired. Please log in again.');
        localStorage.removeItem('token');
        this.router.navigate(['/login'], {
          queryParams: { returnUrl: this.router.url }
        });
        break;

      case 403:
        this.notification.error('You do not have permission to perform this action.');
        break;

      case 404:
        this.notification.error('The requested resource was not found.');
        break;

      case 422:
        // Validation errors - typically handled by form
        if (error.error?.errors) {
          const errors = Object.values(error.error.errors).join(', ');
          this.notification.error(errors);
        } else {
          this.notification.error('Validation failed. Please check your input.');
        }
        break;

      case 429:
        this.notification.error('Too many requests. Please try again later.');
        break;

      case 500:
        this.notification.error('Server error. We\'re working on it!');
        break;

      case 503:
        this.notification.error('Service temporarily unavailable. Please try again later.');
        break;

      default:
        this.notification.error(message);
    }
  }

  private handleClientError(error: Error): void {
    // User-friendly message
    this.notification.error('An unexpected error occurred. Please refresh the page.');

    // Log technical details for debugging
    console.error('Client error details:', {
      message: error.message,
      stack: error.stack,
      url: window.location.href
    });
  }

  private getHttpErrorMessage(error: HttpErrorResponse): string {
    // Try to extract message from error response
    if (error.error?.message) {
      return error.error.message;
    }

    if (typeof error.error === 'string') {
      return error.error;
    }

    // Fallback message
    return 'An error occurred. Please try again.';
  }

  private logError(error: Error | HttpErrorResponse): void {
    const entry: ErrorLogEntry = {
      timestamp: new Date(),
      message: error.message
    };

    if (error instanceof HttpErrorResponse) {
      entry.url = error.url || undefined;
      entry.statusCode = error.status;
    } else {
      entry.stack = error.stack;
    }

    this.errorLog.push(entry);

    // Keep only last 50 errors
    if (this.errorLog.length > 50) {
      this.errorLog.shift();
    }
  }

  private sendToMonitoring(error: Error | HttpErrorResponse): void {
    if (environment.production) {
      // Send to Sentry or other monitoring service
      try {
        // Example with Sentry:
        // Sentry.captureException(error);
      } catch (monitoringError) {
        console.error('Failed to send error to monitoring:', monitoringError);
      }
    }
  }

  // Public method to get error log (for debugging)
  getErrorLog(): ErrorLogEntry[] {
    return [...this.errorLog];
  }

  clearErrorLog(): void {
    this.errorLog = [];
  }
}

// Register in app.config.ts
import { ApplicationConfig, ErrorHandler } from '@angular/core';

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: ErrorHandler, useClass: GlobalErrorHandler },
    // ... other providers
  ]
};
```

---

## HTTP Error Interceptor

```typescript
// apps/frontend/src/app/core/interceptors/http-error.interceptor.ts
import {
  HttpInterceptorFn,
  HttpErrorResponse,
  HttpEvent
} from '@angular/common/http';
import { inject } from '@angular/core';
import { Router } from '@angular/router';
import {
  catchError,
  retry,
  timer,
  throwError,
  Observable
} from 'rxjs';
import { NotificationService } from '../services/notification.service';

export const httpErrorInterceptor: HttpInterceptorFn = (req, next) => {
  const notification = inject(NotificationService);
  const router = inject(Router);

  return next(req).pipe(
    // Retry logic for transient errors
    retry({
      count: 2,
      delay: (error: HttpErrorResponse, retryCount: number): Observable<number> => {
        // Don't retry client errors (4xx)
        if (error.status >= 400 && error.status < 500) {
          return throwError(() => error);
        }

        // Don't retry authentication errors
        if (error.status === 401 || error.status === 403) {
          return throwError(() => error);
        }

        // Exponential backoff: 1s, 2s
        const delayMs = 1000 * retryCount;
        console.log(`Retrying request (attempt ${retryCount}) after ${delayMs}ms...`);

        return timer(delayMs);
      }
    }),

    catchError((error: HttpErrorResponse) => {
      // Handle specific status codes
      if (error.status === 401) {
        // Clear authentication
        localStorage.removeItem('token');
        localStorage.removeItem('user');

        // Redirect to login with return URL
        const currentUrl = router.url;
        router.navigate(['/login'], {
          queryParams: { returnUrl: currentUrl }
        });
      }

      if (error.status === 0) {
        // Network error - no internet or server unreachable
        notification.error('Network error. Please check your internet connection.');
      }

      if (error.status === 429) {
        // Rate limiting
        const retryAfter = error.headers.get('Retry-After');
        if (retryAfter) {
          notification.error(`Too many requests. Try again in ${retryAfter} seconds.`);
        } else {
          notification.error('Too many requests. Please try again later.');
        }
      }

      // Log error details
      console.error('HTTP Error:', {
        url: req.url,
        method: req.method,
        status: error.status,
        message: error.message
      });

      // Re-throw error for global error handler
      return throwError(() => error);
    })
  );
};

// Register in app.config.ts
import { provideHttpClient, withInterceptors } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([httpErrorInterceptor])
    )
  ]
};
```

---

## Service-Level Error Handling

```typescript
// apps/frontend/src/app/courses/services/course.service.ts
import { Injectable, inject, signal } from '@angular/core';
import { HttpClient, HttpErrorResponse } from '@angular/common/http';
import { NotificationService } from '../../core/services/notification.service';

@Injectable({ providedIn: 'root' })
export class CourseService {
  private http = inject(HttpClient);
  private notification = inject(NotificationService);

  error = signal<string | null>(null);
  loading = signal(false);

  async getCourses(): Promise<Course[]> {
    this.loading.set(true);
    this.error.set(null);

    try {
      const response = await fetch('/api/courses');

      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }

      const data = await response.json();
      return data;
    } catch (error) {
      const message = 'Failed to load courses. Please try again.';
      this.error.set(message);
      this.notification.error(message);
      throw error;
    } finally {
      this.loading.set(false);
    }
  }

  async getCourse(id: string): Promise<Course> {
    this.loading.set(true);
    this.error.set(null);

    try {
      const course = await firstValueFrom(
        this.http.get<Course>(`/api/courses/${id}`)
      );

      return course;
    } catch (error: any) {
      if (error instanceof HttpErrorResponse) {
        if (error.status === 404) {
          const message = 'Course not found';
          this.error.set(message);
          this.notification.error(message);
        } else if (error.status === 403) {
          const message = 'You do not have access to this course';
          this.error.set(message);
          this.notification.error(message);
        }
      }

      throw error;
    } finally {
      this.loading.set(false);
    }
  }

  async createCourse(data: CreateCourseDto): Promise<Course> {
    this.loading.set(true);
    this.error.set(null);

    try {
      const course = await firstValueFrom(
        this.http.post<Course>('/api/courses', data)
      );

      this.notification.success('Course created successfully!');
      return course;
    } catch (error: any) {
      if (error instanceof HttpErrorResponse) {
        if (error.status === 422) {
          // Validation errors
          const errors = error.error?.errors;
          if (errors) {
            const message = Object.values(errors).join(', ');
            this.error.set(message);
            this.notification.error(message);
          }
        }
      }

      throw error;
    } finally {
      this.loading.set(false);
    }
  }

  clearError(): void {
    this.error.set(null);
  }
}
```

---

## Component Error Handling

```typescript
// apps/frontend/src/app/courses/course-list.component.ts
import { Component, signal, computed, inject } from '@angular/core';
import { CourseService } from './services/course.service';

@Component({
  selector: 'app-course-list',
  template: `
    <div class="course-list">
      <h2>Courses</h2>

      @if (loading()) {
        <mat-progress-bar mode="indeterminate"></mat-progress-bar>
      }

      @if (error()) {
        <app-error-message
          [message]="error()!"
          [retry]="retry">
        </app-error-message>
      } @else if (courses()) {
        @for (course of courses(); track course.id) {
          <app-course-card [course]="course"></app-course-card>
        } @empty {
          <p>No courses available</p>
        }
      }
    </div>
  `
})
export class CourseListComponent {
  private courseService = inject(CourseService);

  courses = signal<Course[] | null>(null);
  loading = signal(false);
  error = signal<string | null>(null);

  async ngOnInit() {
    await this.loadCourses();
  }

  async loadCourses() {
    this.loading.set(true);
    this.error.set(null);

    try {
      const courses = await this.courseService.getCourses();
      this.courses.set(courses);
    } catch (error: any) {
      this.error.set('Failed to load courses. Please try again.');
    } finally {
      this.loading.set(false);
    }
  }

  // Retry function for error component
  retry = () => {
    this.loadCourses();
  };
}
```

---

## Error Boundary for Route

```typescript
// apps/frontend/src/app/courses/course-detail.component.ts
import { Component, inject, signal } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({
  selector: 'app-course-detail',
  template: `
    @if (loading()) {
      <mat-spinner></mat-spinner>
    } @else if (notFound()) {
      <app-error-page
        title="Course Not Found"
        message="The course you're looking for doesn't exist or has been removed."
        [retry]="retry">
      </app-error-page>
    } @else if (accessDenied()) {
      <app-error-page
        title="Access Denied"
        message="You do not have permission to view this course."
        [retry]="null">
      </app-error-page>
    } @else if (error()) {
      <app-error-page
        [message]="error()!"
        [retry]="retry">
      </app-error-page>
    } @else if (course()) {
      <!-- Course content -->
      <h1>{{ course()!.title }}</h1>
      <p>{{ course()!.description }}</p>
    }
  `
})
export class CourseDetailComponent {
  private route = inject(ActivatedRoute);
  private router = inject(Router);
  private courseService = inject(CourseService);

  course = signal<Course | null>(null);
  loading = signal(false);
  notFound = signal(false);
  accessDenied = signal(false);
  error = signal<string | null>(null);

  async ngOnInit() {
    await this.loadCourse();
  }

  async loadCourse() {
    this.loading.set(true);
    this.notFound.set(false);
    this.accessDenied.set(false);
    this.error.set(null);

    try {
      const id = this.route.snapshot.paramMap.get('id');
      if (!id) {
        this.router.navigate(['/courses']);
        return;
      }

      const course = await this.courseService.getCourse(id);
      this.course.set(course);
    } catch (error: any) {
      if (error.status === 404) {
        this.notFound.set(true);
      } else if (error.status === 403) {
        this.accessDenied.set(true);
      } else {
        this.error.set('Failed to load course. Please try again.');
      }
    } finally {
      this.loading.set(false);
    }
  }

  retry = () => {
    this.loadCourse();
  };
}
```

---

## Form Validation Error Handling

```typescript
// apps/frontend/src/app/courses/course-form.component.ts
import { Component, inject, signal } from '@angular/core';
import { FormBuilder, Validators, FormGroup } from '@angular/forms';
import { HttpErrorResponse } from '@angular/common/http';

@Component({
  selector: 'app-course-form',
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <!-- Title field -->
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
            @if (form.controls.title.errors?.['maxlength']) {
              Title must not exceed 100 characters
            }
          </mat-error>
        }
      </mat-form-field>

      <!-- Description field -->
      <mat-form-field>
        <textarea matInput formControlName="description"
          placeholder="Description" rows="4"></textarea>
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

      <!-- Submit button -->
      <button mat-raised-button color="primary"
        type="submit"
        [disabled]="form.invalid || submitting()">
        @if (submitting()) {
          <mat-spinner diameter="20"></mat-spinner>
        } @else {
          Create Course
        }
      </button>
    </form>
  `
})
export class CourseFormComponent {
  private fb = inject(FormBuilder);
  private courseService = inject(CourseService);
  private notification = inject(NotificationService);

  serverErrors = signal<string | null>(null);
  submitting = signal(false);

  form = this.fb.group({
    title: ['', [
      Validators.required,
      Validators.minLength(3),
      Validators.maxLength(100)
    ]],
    description: ['', [
      Validators.required,
      Validators.minLength(10),
      Validators.maxLength(1000)
    ]],
    category: ['', Validators.required]
  });

  async onSubmit() {
    if (this.form.invalid) {
      // Mark all fields as touched to show validation errors
      this.form.markAllAsTouched();
      return;
    }

    this.submitting.set(true);
    this.serverErrors.set(null);

    try {
      await this.courseService.createCourse(this.form.value);
      this.notification.success('Course created successfully!');
      this.form.reset();
    } catch (error: any) {
      if (error instanceof HttpErrorResponse) {
        if (error.status === 422 && error.error?.errors) {
          // Display server validation errors
          const errors = error.error.errors;
          const errorMessages = Object.entries(errors)
            .map(([field, messages]) => `${field}: ${messages}`)
            .join(', ');
          this.serverErrors.set(errorMessages);
        } else {
          this.serverErrors.set('Failed to create course. Please try again.');
        }
      }
    } finally {
      this.submitting.set(false);
    }
  }
}
```

---

## Key Takeaways

✅ Global error handler catches all unhandled errors
✅ HTTP interceptor handles auth and network errors
✅ Service-level error handling for specific cases
✅ Component error handling with retry mechanism
✅ Form validation with client and server errors
✅ User-friendly error messages
✅ Error logging for debugging
✅ Accessibility support (role="alert")
