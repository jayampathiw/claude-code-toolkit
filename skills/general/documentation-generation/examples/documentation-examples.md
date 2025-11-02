# Complete Documentation Examples

Full documentation examples for CompileForge code.

---

## Example 1: Documented Service

```typescript
/**
 * Service for managing student enrollments in courses.
 *
 * @remarks
 * This service handles enrollment workflows, progress tracking, and real-time
 * updates via Supabase subscriptions. All operations respect Row Level Security policies.
 *
 * @example
 * Basic usage:
 * ```typescript
 * const service = inject(EnrollmentService);
 *
 * // Enroll in course
 * await service.enrollInCourse('course-123');
 *
 * // Check enrollment status
 * const isEnrolled = await service.isEnrolled('course-123');
 *
 * // Get all enrollments
 * await service.loadEnrollments();
 * const enrollments = service.enrollments();
 * ```
 *
 * @public
 * @see {@link CourseService} for course management
 * @see {@link https://docs.compileforge.com/api/enrollment | Enrollment API}
 */
@Injectable({
  providedIn: 'root'
})
export class EnrollmentService {
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  /**
   * Signal containing user's active enrollments.
   *
   * @remarks
   * This signal updates automatically via real-time subscriptions.
   * Use computed() or effect() to react to changes.
   *
   * @readonly
   * @public
   * @type {Signal<Enrollment[]>}
   *
   * @example
   * ```typescript
   * effect(() => {
   *   console.log('Enrollments changed:', service.enrollments());
   * });
   * ```
   */
  readonly enrollments = this._enrollments.asReadonly();

  /**
   * Signal indicating loading state.
   *
   * @readonly
   * @public
   * @type {Signal<boolean>}
   */
  readonly loading = this._loading.asReadonly();

  /**
   * Enroll current user in a course.
   *
   * @param courseId - Unique identifier for the course
   * @param options - Optional enrollment options
   * @returns Promise that resolves when enrollment is complete
   *
   * @throws {Error} If course is full
   * @throws {Error} If student is already enrolled
   * @throws {Error} If course requires prerequisites that haven't been met
   *
   * @example
   * Simple enrollment:
   * ```typescript
   * await service.enrollInCourse('course-123');
   * ```
   *
   * @example
   * Enrollment with waitlist:
   * ```typescript
   * await service.enrollInCourse('course-123', { waitlist: true });
   * ```
   *
   * @remarks
   * This method checks course capacity and prevents duplicate enrollments.
   * If the course is full and waitlist option is enabled, the student will
   * be added to the waitlist instead.
   *
   * @public
   */
  async enrollInCourse(
    courseId: string,
    options?: { waitlist?: boolean }
  ): Promise<void> {
    this._loading.set(true);
    this._error.set(null);

    try {
      const { data, error } = await this.supabase
        .from('enrollments')
        .insert({
          course_id: courseId,
          student_id: this.auth.user()?.id,
          status: options?.waitlist ? 'waitlist' : 'active'
        })
        .select()
        .single();

      if (error) {
        if (error.code === '23505') {
          throw new Error('Already enrolled in this course');
        } else if (error.code === '23514') {
          throw new Error('Course is full');
        }
        throw error;
      }

      // Update local state
      this._enrollments.update(e => [...e, data]);
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Enrollment failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Check if user is enrolled in a course.
   *
   * @param courseId - Course identifier to check
   * @returns Promise resolving to true if enrolled, false otherwise
   *
   * @example
   * ```typescript
   * const isEnrolled = await service.isEnrolled('course-123');
   * if (isEnrolled) {
   *   console.log('Already enrolled');
   * }
   * ```
   *
   * @public
   */
  async isEnrolled(courseId: string): Promise<boolean> {
    const { data, error } = await this.supabase
      .from('enrollments')
      .select('id')
      .eq('course_id', courseId)
      .eq('student_id', this.auth.user()?.id)
      .eq('status', 'active')
      .maybeSingle();

    return !error && data !== null;
  }
}
```

---

## Example 2: Documented Component

```typescript
/**
 * Displays detailed information about a course with enrollment options.
 *
 * @component
 *
 * @example
 * Basic usage:
 * ```html
 * <app-course-detail [courseId]="courseId"></app-course-detail>
 * ```
 *
 * @example
 * With event handling:
 * ```html
 * <app-course-detail
 *   [courseId]="courseId"
 *   (enrolled)="onEnrolled($event)"
 *   (error)="onError($event)">
 * </app-course-detail>
 * ```
 *
 * @usageNotes
 * This component fetches course data on initialization based on the provided
 * courseId. It requires authentication and automatically checks enrollment status.
 *
 * ## Features
 * - Displays course title, description, and instructor information
 * - Shows enrollment button (disabled if already enrolled)
 * - Real-time enrollment status updates
 * - Responsive design with Material Design components
 *
 * ## Permissions
 * - Students can view published courses and enrolled courses
 * - Instructors can view their own courses (including drafts)
 * - Admins can view all courses
 *
 * @security
 * Course visibility is controlled by Row Level Security policies.
 * Students cannot see draft courses unless enrolled.
 *
 * @accessibility
 * - Fully keyboard navigable
 * - Screen reader compatible
 * - WCAG 2.1 AA compliant
 * - Min touch target size: 44x44px
 *
 * @public
 * @see {@link CourseService} for data operations
 * @see {@link EnrollmentService} for enrollment logic
 */
@Component({
  selector: 'app-course-detail',
  standalone: true,
  imports: [CommonModule, MatButtonModule, MatCardModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="course-detail">
      @if (loading()) {
        <p>Loading course...</p>
      } @else if (error()) {
        <p class="error">{{ error() }}</p>
      } @else if (course()) {
        <mat-card>
          <mat-card-header>
            <mat-card-title>{{ course().title }}</mat-card-title>
            <mat-card-subtitle>{{ course().instructor.full_name }}</mat-card-subtitle>
          </mat-card-header>

          <mat-card-content>
            <p>{{ course().description }}</p>
          </mat-card-content>

          <mat-card-actions>
            <button
              mat-raised-button
              color="primary"
              (click)="enroll()"
              [disabled]="isEnrolled() || loading()"
              data-cy="enroll-button">
              {{ isEnrolled() ? 'Enrolled' : 'Enroll' }}
            </button>
          </mat-card-actions>
        </mat-card>
      }
    </div>
  `,
  styles: [`
    .course-detail {
      padding: var(--spacing-4);
    }

    .error {
      color: var(--color-error-600);
    }
  `]
})
export class CourseDetailComponent implements OnInit {
  private courseService = inject(CourseService);
  private enrollmentService = inject(EnrollmentService);

  /**
   * Course identifier to display.
   *
   * @input
   * @required
   * @type {string}
   *
   * @example
   * ```html
   * <app-course-detail [courseId]="'course-123'"></app-course-detail>
   * ```
   */
  @Input({ required: true }) courseId!: string;

  /**
   * Emitted when student successfully enrolls in the course.
   *
   * @output
   * @type {EventEmitter<Enrollment>}
   *
   * @example
   * ```html
   * <app-course-detail
   *   (enrolled)="handleEnrollment($event)">
   * </app-course-detail>
   * ```
   */
  @Output() enrolled = new EventEmitter<Enrollment>();

  /**
   * Signal containing course details.
   *
   * @readonly
   * @type {Signal<Course | null>}
   */
  readonly course = this.courseService.selectedCourse;

  /**
   * Signal indicating loading state.
   *
   * @readonly
   * @type {Signal<boolean>}
   */
  readonly loading = this.courseService.loading;

  /**
   * Signal containing enrollment status.
   *
   * @readonly
   * @type {Signal<boolean>}
   */
  readonly isEnrolled = signal(false);

  /**
   * Lifecycle hook: Initialize component and load course data.
   *
   * @returns {Promise<void>}
   */
  async ngOnInit(): Promise<void> {
    await this.courseService.loadCourse(this.courseId);
    const enrolled = await this.enrollmentService.isEnrolled(this.courseId);
    this.isEnrolled.set(enrolled);
  }

  /**
   * Enroll current user in the course.
   *
   * @returns {Promise<void>}
   *
   * @throws {Error} If enrollment fails
   */
  async enroll(): Promise<void> {
    try {
      await this.enrollmentService.enrollInCourse(this.courseId);
      this.isEnrolled.set(true);
      this.enrolled.emit(); // Notify parent
    } catch (error) {
      console.error('Enrollment failed:', error);
    }
  }
}
```

---

## Key Points

✅ Complete TSDoc comments on all public APIs
✅ @example blocks with real usage
✅ @remarks for additional context
✅ @throws for documented exceptions
✅ @see links to related items
✅ Accessibility and security notes for components
