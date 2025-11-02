# TSDoc Comment Patterns

Complete TSDoc/JSDoc patterns for documenting TypeScript code in CompileForge.

---

## Class Documentation

```typescript
/**
 * Service for managing course enrollments and student progress.
 *
 * @remarks
 * This service handles enrollment workflows, progress tracking, and integrates
 * with Supabase for data persistence. It provides real-time updates via signals.
 *
 * @example
 * ```typescript
 * const service = inject(EnrollmentService);
 * await service.enrollInCourse('course-123');
 * ```
 *
 * @public
 * @see {@link CourseService} for course management
 */
@Injectable({
  providedIn: 'root'
})
export class EnrollmentService {
  // Implementation
}
```

---

## Method Documentation

```typescript
/**
 * Enroll a student in a course.
 *
 * @param courseId - Unique identifier for the course
 * @param studentId - Optional student ID (defaults to current user)
 * @returns Promise that resolves when enrollment is complete
 * @throws {Error} If course is full or student already enrolled
 *
 * @example
 * ```typescript
 * await service.enrollInCourse('course-123');
 * ```
 *
 * @remarks
 * This method checks course capacity and prevents duplicate enrollments.
 * Row Level Security policies ensure students can only enroll themselves.
 *
 * @beta - This API may change in future versions
 */
async enrollInCourse(courseId: string, studentId?: string): Promise<void> {
  // Implementation
}
```

---

## Property Documentation

```typescript
/**
 * Signal containing user's enrolled courses.
 *
 * @readonly
 * @public
 * @type {Signal<Enrollment[]>}
 *
 * @remarks
 * This signal updates automatically via real-time subscriptions.
 * Subscribe to changes using computed() or effect().
 */
readonly enrollments = this._enrollments.asReadonly();

/**
 * Loading state indicator.
 *
 * @internal
 * @type {WritableSignal<boolean>}
 */
private _loading = signal(false);
```

---

## Interface Documentation

```typescript
/**
 * Represents a student's enrollment in a course.
 *
 * @interface
 * @public
 */
export interface Enrollment {
  /**
   * Unique identifier for the enrollment.
   */
  id: string;

  /**
   * Course identifier.
   *
   * @type {string}
   */
  course_id: string;

  /**
   * Student identifier.
   *
   * @type {string}
   */
  student_id: string;

  /**
   * Enrollment status.
   *
   * @type {'active' | 'withdrawn' | 'completed'}
   * @default 'active'
   */
  status: 'active' | 'withdrawn' | 'completed';

  /**
   * Date when student enrolled.
   *
   * @type {string}
   * @format ISO 8601 datetime
   */
  enrolled_at: string;
}
```

---

## Type Alias Documentation

```typescript
/**
 * Course status types.
 *
 * @typedef {('draft' | 'published' | 'archived')} CourseStatus
 * @public
 */
export type CourseStatus = 'draft' | 'published' | 'archived';

/**
 * Function type for enrollment callback.
 *
 * @callback EnrollmentCallback
 * @param {Enrollment} enrollment - The enrollment object
 * @returns {void | Promise<void>}
 */
export type EnrollmentCallback = (enrollment: Enrollment) => void | Promise<void>;
```

---

## Generic Type Documentation

```typescript
/**
 * Paginated response wrapper.
 *
 * @template T - Type of items in the response
 * @interface
 * @public
 */
export interface PaginatedResponse<T> {
  /**
   * Array of items for current page.
   *
   * @type {T[]}
   */
  data: T[];

  /**
   * Total number of items across all pages.
   *
   * @type {number}
   */
  total: number;

  /**
   * Current page number (0-indexed).
   *
   * @type {number}
   */
  page: number;

  /**
   * Number of items per page.
   *
   * @type {number}
   */
  pageSize: number;
}
```

---

## Enum Documentation

```typescript
/**
 * User roles in the CompileForge system.
 *
 * @enum {string}
 * @public
 */
export enum UserRole {
  /**
   * Student role - can enroll in courses and submit assignments.
   */
  STUDENT = 'student',

  /**
   * Instructor role - can create courses and grade assignments.
   */
  INSTRUCTOR = 'instructor',

  /**
   * Admin role - full system access.
   */
  ADMIN = 'admin'
}
```

---

## Component Documentation

```typescript
/**
 * Displays detailed information about a course.
 *
 * @component
 * @example
 * ```html
 * <app-course-detail
 *   [courseId]="courseId"
 *   (enrolled)="onEnrolled($event)">
 * </app-course-detail>
 * ```
 *
 * @usageNotes
 * This component fetches course data on initialization. It requires authentication
 * and respects Row Level Security policies.
 *
 * @security
 * - Students can view published courses and enrolled courses
 * - Instructors can view their own courses including drafts
 * - Admins can view all courses
 *
 * @accessibility
 * - Keyboard navigable
 * - Screen reader compatible
 * - WCAG 2.1 AA compliant
 */
@Component({
  selector: 'app-course-detail',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `...`
})
export class CourseDetailComponent {}
```

---

## Decorator Documentation

```typescript
/**
 * Extracts the current user from the request context.
 *
 * @decorator
 * @param {ExecutionContext} context - The execution context
 * @returns {User} The authenticated user
 *
 * @example
 * ```typescript
 * @Get()
 * async getProfile(@CurrentUser() user: User) {
 *   return user;
 * }
 * ```
 */
export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext): User => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  }
);
```

---

## Const Documentation

```typescript
/**
 * Default pagination size for course listings.
 *
 * @const {number}
 * @default 12
 * @public
 */
export const DEFAULT_PAGE_SIZE = 12;

/**
 * Maximum file upload size in bytes (10MB).
 *
 * @const {number}
 * @default 10485760
 * @public
 */
export const MAX_UPLOAD_SIZE = 10 * 1024 * 1024;
```

---

## Deprecated APIs

```typescript
/**
 * Get courses using legacy API.
 *
 * @deprecated Since v2.0.0. Use {@link CourseService.loadCourses} instead.
 *
 * @param page - Page number
 * @returns Promise resolving to courses
 *
 * @example
 * ```typescript
 * // Old way (deprecated)
 * const courses = await getLegacyCourses(0);
 *
 * // New way
 * await courseService.loadCourses();
 * const courses = courseService.courses();
 * ```
 */
export async function getLegacyCourses(page: number): Promise<Course[]> {
  // Legacy implementation
}
```

---

## Links and References

```typescript
/**
 * Process course enrollment with payment.
 *
 * @param courseId - Course to enroll in
 * @param paymentMethod - Payment method to use
 * @returns Promise resolving to enrollment and payment confirmation
 *
 * @see {@link EnrollmentService} for enrollment logic
 * @see {@link PaymentService} for payment processing
 * @see {@link https://docs.compileforge.com/api/enrollment | Enrollment API Docs}
 *
 * @throws {PaymentError} If payment processing fails
 * @throws {EnrollmentError} If enrollment fails
 */
async processEnrollmentWithPayment(
  courseId: string,
  paymentMethod: string
): Promise<{enrollment: Enrollment; payment: Payment}> {
  // Implementation
}
```

---

## Tags Reference

| Tag | Purpose | Example |
|-----|---------|---------|
| `@param` | Document parameter | `@param courseId - Course ID` |
| `@returns` | Document return value | `@returns Promise<Course>` |
| `@throws` | Document exceptions | `@throws {Error} If not found` |
| `@example` | Provide code example | `@example const x = fn()` |
| `@remarks` | Additional notes | `@remarks Use with caution` |
| `@see` | Link to related items | `@see {@link OtherClass}` |
| `@deprecated` | Mark as deprecated | `@deprecated Use newFn()` |
| `@public` | Public API | `@public` |
| `@internal` | Internal use only | `@internal` |
| `@beta` | Beta/experimental | `@beta` |
| `@readonly` | Read-only property | `@readonly` |
| `@default` | Default value | `@default 10` |

---

## Best Practices

✅ Document all public APIs
✅ Include @example for complex code
✅ Use @remarks for important notes
✅ Link related items with @see
✅ Specify @throws for exceptions
✅ Mark @deprecated APIs
❌ Don't document self-explanatory code
❌ Don't duplicate type information
❌ Don't use @param without description
