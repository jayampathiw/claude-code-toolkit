# Component Patterns (Atomic Design)

## Button Components

### Primary Button

```typescript
@Component({
  selector: 'app-button',
  standalone: true,
  template: `
    <button
      [type]="type()"
      [disabled]="disabled()"
      [class]="buttonClasses()">
      <ng-content></ng-content>
    </button>
  `,
  styles: [`
    button {
      font-weight: 500;
      padding: var(--spacing-2) var(--spacing-4);
      border-radius: var(--border-radius-md);
      transition: all 200ms ease;
      cursor: pointer;
      border: none;
      font-size: var(--font-size-base);
      min-height: 44px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--spacing-2);

      &:focus-visible {
        outline: 2px solid var(--color-primary-500);
        outline-offset: 2px;
      }
    }

    .btn-primary {
      background: var(--color-primary-500);
      color: white;

      &:hover:not(:disabled) {
        background: var(--color-primary-600);
      }

      &:active {
        background: var(--color-primary-700);
      }
    }

    .btn-secondary {
      background: transparent;
      color: var(--color-primary-700);
      border: 1px solid var(--color-primary-300);

      &:hover:not(:disabled) {
        background: var(--color-primary-50);
        border-color: var(--color-primary-500);
      }
    }

    .btn-ghost {
      background: transparent;
      color: var(--color-primary-600);

      &:hover:not(:disabled) {
        background: var(--color-primary-50);
      }
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    .btn-sm {
      padding: var(--spacing-1.5) var(--spacing-3);
      font-size: var(--font-size-sm);
      min-height: 36px;
    }

    .btn-lg {
      padding: var(--spacing-3) var(--spacing-6);
      font-size: var(--font-size-lg);
      min-height: 52px;
    }
  `]
})
export class ButtonComponent {
  type = input<'button' | 'submit' | 'reset'>('button');
  variant = input<'primary' | 'secondary' | 'ghost'>('primary');
  size = input<'sm' | 'md' | 'lg'>('md');
  disabled = input(false);

  buttonClasses = computed(() =>
    `btn-${this.variant()} btn-${this.size()}`
  );
}
```

## Card Components

### Course Card

```typescript
@Component({
  selector: 'app-course-card',
  standalone: true,
  imports: [ButtonComponent, MatIconModule],
  template: `
    <article class="course-card">
      <img
        [src]="course().thumbnail"
        [alt]="course().title + ' thumbnail'"
        loading="lazy">

      <div class="content">
        <span class="overline">{{ course().code }}</span>
        <h3>{{ course().title }}</h3>
        <p class="description">{{ course().description }}</p>

        <div class="meta">
          <span class="instructor">
            <mat-icon>person</mat-icon>
            {{ course().instructor.name }}
          </span>
          <span class="enrollment">
            <mat-icon>people</mat-icon>
            {{ course().enrollmentCount }} students
          </span>
        </div>

        <app-button variant="primary" (click)="viewCourse.emit()">
          View Course
        </app-button>
      </div>
    </article>
  `,
  styles: [`
    .course-card {
      background: white;
      border-radius: var(--border-radius-lg);
      overflow: hidden;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
      transition: all 200ms ease;
      display: flex;
      flex-direction: column;
      height: 100%;

      &:hover {
        transform: translateY(-4px);
        box-shadow: 0 8px 16px rgba(139, 92, 246, 0.15);
      }

      img {
        width: 100%;
        height: 200px;
        object-fit: cover;
      }

      .content {
        padding: var(--spacing-4);
        display: flex;
        flex-direction: column;
        gap: var(--spacing-2);
        flex: 1;
      }

      .overline {
        font-size: var(--font-size-xs);
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.1em;
        color: var(--color-primary-600);
      }

      h3 {
        font-size: var(--font-size-lg);
        font-weight: 600;
        color: var(--color-primary-900);
        margin: 0;
      }

      .description {
        font-size: var(--font-size-sm);
        color: var(--color-text-secondary);
        line-height: 1.5;
        display: -webkit-box;
        -webkit-line-clamp: 3;
        -webkit-box-orient: vertical;
        overflow: hidden;
        flex: 1;
      }

      .meta {
        display: flex;
        justify-content: space-between;
        font-size: var(--font-size-sm);
        color: var(--color-text-secondary);
        gap: var(--spacing-2);
        flex-wrap: wrap;
        margin-top: auto;
        padding-top: var(--spacing-2);

        span {
          display: flex;
          align-items: center;
          gap: var(--spacing-1);

          mat-icon {
            font-size: 16px;
            width: 16px;
            height: 16px;
          }
        }
      }
    }
  `]
})
export class CourseCardComponent {
  course = input.required<Course>();
  viewCourse = output<void>();
}
```

## Form Components

### Form Field

```typescript
@Component({
  selector: 'app-form-field',
  standalone: true,
  template: `
    <div class="form-field">
      <label
        [for]="inputId()"
        [class.required]="required()">
        {{ label() }}
      </label>

      <ng-content></ng-content>

      @if (hint()) {
        <span class="hint">{{ hint() }}</span>
      }

      @if (error()) {
        <span class="error" role="alert" aria-live="polite">
          <mat-icon>error</mat-icon>
          {{ error() }}
        </span>
      }
    </div>
  `,
  styles: [`
    .form-field {
      display: flex;
      flex-direction: column;
      gap: var(--spacing-2);
      margin-bottom: var(--spacing-4);
    }

    label {
      font-size: var(--font-size-sm);
      font-weight: 500;
      color: var(--color-text-primary);

      &.required::after {
        content: ' *';
        color: var(--color-error-dark);
      }
    }

    .hint {
      font-size: var(--font-size-sm);
      color: var(--color-text-secondary);
    }

    .error {
      font-size: var(--font-size-sm);
      color: var(--color-error-dark);
      display: flex;
      align-items: center;
      gap: var(--spacing-1);

      mat-icon {
        font-size: 16px;
        width: 16px;
        height: 16px;
      }
    }
  `]
})
export class FormFieldComponent {
  label = input.required<string>();
  inputId = input.required<string>();
  hint = input<string>();
  error = input<string>();
  required = input(false);
}
```

## Complete Component Example

```typescript
// Course enrollment form with all design system patterns
@Component({
  selector: 'app-course-enrollment',
  standalone: true,
  imports: [
    ReactiveFormsModule,
    FormFieldComponent,
    ButtonComponent,
    MatIconModule
  ],
  template: `
    <form [formGroup]="form" (ngSubmit)="submit()" class="enrollment-form">
      <h2>Enroll in {{ course().title }}</h2>

      <app-form-field
        label="Full Name"
        inputId="fullName"
        [required]="true"
        [error]="getError('fullName')">
        <input
          id="fullName"
          type="text"
          formControlName="fullName"
          [attr.aria-invalid]="isInvalid('fullName')"
          placeholder="John Doe">
      </app-form-field>

      <app-form-field
        label="Email Address"
        inputId="email"
        hint="Use your university email"
        [required]="true"
        [error]="getError('email')">
        <input
          id="email"
          type="email"
          formControlName="email"
          [attr.aria-invalid]="isInvalid('email')"
          placeholder="you@university.edu">
      </app-form-field>

      <app-form-field
        label="Student ID"
        inputId="studentId"
        [required]="true"
        [error]="getError('studentId')">
        <input
          id="studentId"
          type="text"
          formControlName="studentId"
          [attr.aria-invalid]="isInvalid('studentId')"
          placeholder="123456789">
      </app-form-field>

      <div class="actions">
        <app-button
          variant="secondary"
          type="button"
          (click)="cancel()">
          Cancel
        </app-button>
        <app-button
          variant="primary"
          type="submit"
          [disabled]="form.invalid">
          Enroll Now
        </app-button>
      </div>
    </form>
  `,
  styles: [`
    .enrollment-form {
      max-width: 500px;
      padding: var(--spacing-6);
      background: white;
      border-radius: var(--border-radius-lg);
      box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    }

    h2 {
      font-size: var(--font-size-2xl);
      font-weight: 600;
      color: var(--color-primary-900);
      margin-bottom: var(--spacing-6);
    }

    input {
      width: 100%;
      padding: var(--spacing-2.5) var(--spacing-3);
      border: 1px solid var(--color-border);
      border-radius: var(--border-radius-md);
      font-size: var(--font-size-base);
      transition: all 200ms ease;

      &:focus {
        outline: none;
        border-color: var(--color-primary-500);
        box-shadow: 0 0 0 3px rgba(139, 92, 246, 0.1);
      }

      &[aria-invalid="true"] {
        border-color: var(--color-error);
      }
    }

    .actions {
      display: flex;
      justify-content: flex-end;
      gap: var(--spacing-3);
      margin-top: var(--spacing-6);
    }
  `]
})
export class CourseEnrollmentComponent {
  course = input.required<Course>();
  form = inject(FormBuilder).group({
    fullName: ['', Validators.required],
    email: ['', [Validators.required, Validators.email]],
    studentId: ['', Validators.required]
  });

  getError(field: string): string | undefined {
    const control = this.form.get(field);
    if (!control?.errors || !control.touched) return undefined;

    if (control.errors['required']) return 'This field is required';
    if (control.errors['email']) return 'Please enter a valid email address';
    return undefined;
  }

  isInvalid(field: string): boolean {
    const control = this.form.get(field);
    return !!(control?.invalid && control?.touched);
  }

  submit() {
    if (this.form.valid) {
      // Handle enrollment
    }
  }

  cancel() {
    // Handle cancel
  }
}
```

---

**Last Updated**: 2025-11-01
**Pattern**: Atomic Design
**Related**: ../tokens/colors.md, ../tokens/spacing.md
