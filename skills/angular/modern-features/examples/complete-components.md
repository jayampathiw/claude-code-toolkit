# Complete Component Examples

Complete, production-ready components demonstrating Angular 17+ modern features.

---

## Example 1: Course List with Filters

**Scenario**: Display courses with search, filtering, and pagination using Signals, new control flow, and @defer.

### Component Code

```typescript
// course-list.component.ts
import { Component, signal, computed, effect, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import { MatCardModule } from '@angular/material/card';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatSelectModule } from '@angular/material/select';
import { MatPaginatorModule, PageEvent } from '@angular/material/paginator';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { CourseService } from '@compileforge/frontend/services';
import { Course } from '@compileforge/types';

@Component({
  selector: 'app-course-list',
  standalone: true,
  imports: [
    CommonModule,
    MatCardModule,
    MatButtonModule,
    MatInputModule,
    MatSelectModule,
    MatPaginatorModule,
    MatProgressSpinnerModule
  ],
  templateUrl: './course-list.component.html',
  styleUrl: './course-list.component.scss'
})
export class CourseListComponent {
  private courseService = inject(CourseService);

  // State signals
  allCourses = signal<Course[]>([]);
  searchTerm = signal('');
  selectedCategory = signal<string | null>(null);
  selectedStatus = signal<'all' | 'published' | 'draft'>('all');
  isLoading = signal(true);
  error = signal<string | null>(null);

  // Pagination signals
  pageIndex = signal(0);
  pageSize = signal(12);

  // Categories computed from courses
  categories = computed(() => {
    const cats = new Set(this.allCourses().map(c => c.category));
    return Array.from(cats).sort();
  });

  // Filtered courses
  filteredCourses = computed(() => {
    const courses = this.allCourses();
    const term = this.searchTerm().toLowerCase();
    const category = this.selectedCategory();
    const status = this.selectedStatus();

    return courses.filter(course => {
      // Search filter
      const matchesSearch = !term ||
        course.title.toLowerCase().includes(term) ||
        course.description.toLowerCase().includes(term);

      // Category filter
      const matchesCategory = !category || course.category === category;

      // Status filter
      const matchesStatus = status === 'all' || course.status === status;

      return matchesSearch && matchesCategory && matchesStatus;
    });
  });

  // Paginated courses
  paginatedCourses = computed(() => {
    const filtered = this.filteredCourses();
    const start = this.pageIndex() * this.pageSize();
    const end = start + this.pageSize();
    return filtered.slice(start, end);
  });

  // Pagination metadata
  totalCount = computed(() => this.filteredCourses().length);
  totalPages = computed(() => Math.ceil(this.totalCount() / this.pageSize()));
  hasResults = computed(() => this.totalCount() > 0);

  // Effect for analytics
  constructor() {
    effect(() => {
      const term = this.searchTerm();
      const category = this.selectedCategory();

      if (term || category) {
        console.log('Search:', { term, category });
        // analytics.track('course_search', { term, category });
      }
    });
  }

  async ngOnInit() {
    await this.loadCourses();
  }

  async loadCourses() {
    this.isLoading.set(true);
    this.error.set(null);

    try {
      const courses = await this.courseService.getAllCourses();
      this.allCourses.set(courses);
    } catch (err: any) {
      this.error.set(err.message || 'Failed to load courses');
    } finally {
      this.isLoading.set(false);
    }
  }

  // Filter methods
  updateSearch(term: string) {
    this.searchTerm.set(term);
    this.pageIndex.set(0); // Reset to first page
  }

  selectCategory(category: string | null) {
    this.selectedCategory.set(category);
    this.pageIndex.set(0);
  }

  selectStatus(status: 'all' | 'published' | 'draft') {
    this.selectedStatus.set(status);
    this.pageIndex.set(0);
  }

  clearFilters() {
    this.searchTerm.set('');
    this.selectedCategory.set(null);
    this.selectedStatus.set('all');
    this.pageIndex.set(0);
  }

  // Pagination
  onPageChange(event: PageEvent) {
    this.pageIndex.set(event.pageIndex);
    this.pageSize.set(event.pageSize);
  }
}
```

### Template

```html
<!-- course-list.component.html -->
<div class="course-list-container">
  <header class="header">
    <h1>Courses</h1>
    <button mat-raised-button color="primary" (click)="loadCourses()">
      Refresh
    </button>
  </header>

  <!-- Loading State -->
  @if (isLoading()) {
    <div class="loading-state">
      <mat-spinner />
      <p>Loading courses...</p>
    </div>
  } @else if (error()) {
    <!-- Error State -->
    <div class="error-state">
      <mat-icon>error</mat-icon>
      <p>{{ error() }}</p>
      <button mat-raised-button (click)="loadCourses()">Retry</button>
    </div>
  } @else {
    <!-- Filters -->
    <div class="filters">
      <mat-form-field>
        <mat-label>Search</mat-label>
        <input
          matInput
          [value]="searchTerm()"
          (input)="updateSearch($any($event.target).value)"
          placeholder="Search courses..." />
      </mat-form-field>

      <mat-form-field>
        <mat-label>Category</mat-label>
        <mat-select
          [value]="selectedCategory()"
          (selectionChange)="selectCategory($event.value)">
          <mat-option [value]="null">All Categories</mat-option>
          @for (category of categories(); track category) {
            <mat-option [value]="category">{{ category }}</mat-option>
          }
        </mat-select>
      </mat-form-field>

      <mat-form-field>
        <mat-label>Status</mat-label>
        <mat-select
          [value]="selectedStatus()"
          (selectionChange)="selectStatus($event.value)">
          <mat-option value="all">All</mat-option>
          <mat-option value="published">Published</mat-option>
          <mat-option value="draft">Draft</mat-option>
        </mat-select>
      </mat-form-field>

      @if (searchTerm() || selectedCategory() || selectedStatus() !== 'all') {
        <button mat-button (click)="clearFilters()">Clear Filters</button>
      }
    </div>

    <!-- Results Info -->
    <div class="results-info">
      <p>Showing {{ paginatedCourses().length }} of {{ totalCount() }} courses</p>
    </div>

    <!-- Course Grid -->
    <div class="course-grid">
      @for (course of paginatedCourses(); track course.id) {
        <mat-card class="course-card">
          <mat-card-header>
            <mat-card-title>{{ course.title }}</mat-card-title>
            <mat-card-subtitle>{{ course.instructor }}</mat-card-subtitle>
          </mat-card-header>

          <!-- Defer course image loading -->
          @defer (on viewport; prefetch on idle) {
            <img
              mat-card-image
              [src]="course.imageUrl"
              [alt]="course.title" />
          } @placeholder {
            <div class="image-placeholder"></div>
          }

          <mat-card-content>
            <p>{{ course.description | slice:0:120 }}...</p>

            <div class="course-meta">
              <span class="category">{{ course.category }}</span>
              <span class="status" [class]="course.status">
                {{ course.status }}
              </span>
            </div>
          </mat-card-content>

          <mat-card-actions>
            <button mat-button [routerLink]="['/courses', course.id]">
              View Details
            </button>
            @if (course.status === 'published') {
              <button mat-raised-button color="primary">
                Enroll
              </button>
            }
          </mat-card-actions>
        </mat-card>
      } @empty {
        <div class="empty-state">
          <mat-icon>school</mat-icon>
          <h3>No courses found</h3>
          <p>Try adjusting your filters</p>
        </div>
      }
    </div>

    <!-- Pagination -->
    @if (hasResults()) {
      <mat-paginator
        [length]="totalCount()"
        [pageSize]="pageSize()"
        [pageIndex]="pageIndex()"
        [pageSizeOptions]="[6, 12, 24, 48]"
        (page)="onPageChange($event)"
        aria-label="Select page">
      </mat-paginator>
    }
  }
</div>
```

### Styles

```scss
// course-list.component.scss
.course-list-container {
  padding: 24px;
  max-width: 1400px;
  margin: 0 auto;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;

  h1 {
    margin: 0;
    color: var(--primary-color);
  }
}

.loading-state,
.error-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 48px;
  text-align: center;

  mat-icon {
    font-size: 48px;
    width: 48px;
    height: 48px;
    margin-bottom: 16px;
  }
}

.filters {
  display: flex;
  gap: 16px;
  margin-bottom: 24px;
  flex-wrap: wrap;

  mat-form-field {
    flex: 1;
    min-width: 200px;
  }
}

.results-info {
  margin-bottom: 16px;
  color: var(--text-secondary);
}

.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 24px;
  margin-bottom: 24px;
}

.course-card {
  .image-placeholder {
    height: 200px;
    background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
    background-size: 200% 100%;
    animation: loading 1.5s ease-in-out infinite;
  }

  .course-meta {
    display: flex;
    gap: 8px;
    margin-top: 12px;

    .category {
      padding: 4px 8px;
      background: var(--accent-color);
      border-radius: 4px;
      font-size: 12px;
    }

    .status {
      padding: 4px 8px;
      border-radius: 4px;
      font-size: 12px;

      &.published {
        background: #4caf50;
        color: white;
      }

      &.draft {
        background: #ff9800;
        color: white;
      }
    }
  }
}

.empty-state {
  grid-column: 1 / -1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 48px;
  text-align: center;

  mat-icon {
    font-size: 64px;
    width: 64px;
    height: 64px;
    color: var(--text-disabled);
    margin-bottom: 16px;
  }

  h3 {
    margin: 0 0 8px 0;
  }

  p {
    color: var(--text-secondary);
  }
}

@keyframes loading {
  0% {
    background-position: 200% 0;
  }
  100% {
    background-position: -200% 0;
  }
}

@media (max-width: 768px) {
  .course-grid {
    grid-template-columns: 1fr;
  }

  .filters {
    flex-direction: column;

    mat-form-field {
      width: 100%;
    }
  }
}
```

---

## Example 2: Student Enrollment Form

**Scenario**: Multi-step form with validation using Signals and reactive forms.

```typescript
// enrollment-form.component.ts
import { Component, signal, computed, inject } from '@angular/core';
import { FormBuilder, FormGroup, Validators, ReactiveFormsModule } from '@angular/forms';
import { MatStepperModule } from '@angular/material/stepper';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { MatSelectModule } from '@angular/material/select';
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatButtonModule } from '@angular/material/button';
import { EnrollmentService } from '@compileforge/frontend/services';

@Component({
  selector: 'app-enrollment-form',
  standalone: true,
  imports: [
    ReactiveFormsModule,
    MatStepperModule,
    MatFormFieldModule,
    MatInputModule,
    MatSelectModule,
    MatCheckboxModule,
    MatButtonModule
  ],
  template: `
    <mat-stepper [linear]="true" #stepper>
      <!-- Step 1: Personal Info -->
      <mat-step [stepControl]="personalInfoForm">
        <ng-template matStepLabel>Personal Information</ng-template>
        <form [formGroup]="personalInfoForm">
          <mat-form-field>
            <mat-label>Full Name</mat-label>
            <input matInput formControlName="name" required />
            @if (personalInfoForm.get('name')?.hasError('required')) {
              <mat-error>Name is required</mat-error>
            }
          </mat-form-field>

          <mat-form-field>
            <mat-label>Email</mat-label>
            <input matInput type="email" formControlName="email" required />
            @if (personalInfoForm.get('email')?.hasError('email')) {
              <mat-error>Invalid email address</mat-error>
            }
          </mat-form-field>

          <mat-form-field>
            <mat-label>Phone</mat-label>
            <input matInput formControlName="phone" />
          </mat-form-field>

          <div class="step-actions">
            <button mat-raised-button color="primary" matStepperNext
              [disabled]="!personalInfoForm.valid">
              Next
            </button>
          </div>
        </form>
      </mat-step>

      <!-- Step 2: Course Selection -->
      <mat-step>
        <ng-template matStepLabel>Select Courses</ng-template>
        <div class="course-selection">
          @for (course of availableCourses(); track course.id) {
            <mat-checkbox
              [checked]="selectedCourseIds().has(course.id)"
              (change)="toggleCourse(course.id)">
              <div class="course-option">
                <strong>{{ course.title }}</strong>
                <span class="course-price">{{ course.price | currency }}</span>
              </div>
            </mat-checkbox>
          }

          @if (selectedCourses().length === 0) {
            <p class="warning">Please select at least one course</p>
          }

          <div class="summary">
            <h4>Selected: {{ selectedCourses().length }} courses</h4>
            <p><strong>Total: {{ totalPrice() | currency }}</strong></p>
          </div>

          <div class="step-actions">
            <button mat-button matStepperPrevious>Back</button>
            <button mat-raised-button color="primary" matStepperNext
              [disabled]="selectedCourses().length === 0">
              Next
            </button>
          </div>
        </div>
      </mat-step>

      <!-- Step 3: Review & Submit -->
      <mat-step>
        <ng-template matStepLabel>Review & Submit</ng-template>
        <div class="review">
          <h3>Personal Information</h3>
          <dl>
            <dt>Name:</dt>
            <dd>{{ personalInfoForm.get('name')?.value }}</dd>
            <dt>Email:</dt>
            <dd>{{ personalInfoForm.get('email')?.value }}</dd>
          </dl>

          <h3>Selected Courses</h3>
          @for (course of selectedCourses(); track course.id) {
            <div class="course-item">
              <span>{{ course.title }}</span>
              <span>{{ course.price | currency }}</span>
            </div>
          }

          <div class="total">
            <strong>Total Amount: {{ totalPrice() | currency }}</strong>
          </div>

          <mat-checkbox [(ngModel)]="agreedToTerms">
            I agree to the terms and conditions
          </mat-checkbox>

          @if (isSubmitting()) {
            <mat-spinner diameter="40" />
          }

          @if (submitError()) {
            <div class="error">{{ submitError() }}</div>
          }

          <div class="step-actions">
            <button mat-button matStepperPrevious [disabled]="isSubmitting()">
              Back
            </button>
            <button mat-raised-button color="primary"
              (click)="submit()"
              [disabled]="!agreedToTerms || isSubmitting()">
              Submit Enrollment
            </button>
          </div>
        </div>
      </mat-step>
    </mat-stepper>
  `,
  styles: [`
    mat-form-field {
      width: 100%;
      margin-bottom: 16px;
    }

    .step-actions {
      display: flex;
      gap: 8px;
      margin-top: 24px;
    }

    .course-selection mat-checkbox {
      display: block;
      margin-bottom: 12px;
    }

    .course-option {
      display: flex;
      justify-content: space-between;
      width: 100%;
    }

    .summary {
      margin-top: 24px;
      padding: 16px;
      background: #f5f5f5;
      border-radius: 4px;
    }

    .review dl {
      display: grid;
      grid-template-columns: 120px 1fr;
      gap: 8px;
    }

    .course-item {
      display: flex;
      justify-content: space-between;
      padding: 8px 0;
      border-bottom: 1px solid #eee;
    }

    .total {
      margin-top: 16px;
      padding-top: 16px;
      border-top: 2px solid #333;
      text-align: right;
      font-size: 1.2em;
    }

    .error {
      color: #f44336;
      margin: 16px 0;
    }

    .warning {
      color: #ff9800;
    }
  `]
})
export class EnrollmentFormComponent {
  private fb = inject(FormBuilder);
  private enrollmentService = inject(EnrollmentService);

  // Forms
  personalInfoForm: FormGroup;

  // State
  availableCourses = signal<Course[]>([]);
  selectedCourseIds = signal<Set<string>>(new Set());
  isSubmitting = signal(false);
  submitError = signal<string | null>(null);
  agreedToTerms = false;

  // Computed
  selectedCourses = computed(() =>
    this.availableCourses().filter(c =>
      this.selectedCourseIds().has(c.id)
    )
  );

  totalPrice = computed(() =>
    this.selectedCourses().reduce((sum, course) => sum + course.price, 0)
  );

  constructor() {
    this.personalInfoForm = this.fb.group({
      name: ['', Validators.required],
      email: ['', [Validators.required, Validators.email]],
      phone: ['']
    });

    this.loadCourses();
  }

  async loadCourses() {
    const courses = await this.enrollmentService.getAvailableCourses();
    this.availableCourses.set(courses);
  }

  toggleCourse(courseId: string) {
    this.selectedCourseIds.update(current => {
      const newSet = new Set(current);
      if (newSet.has(courseId)) {
        newSet.delete(courseId);
      } else {
        newSet.add(courseId);
      }
      return newSet;
    });
  }

  async submit() {
    if (!this.personalInfoForm.valid || !this.agreedToTerms) return;

    this.isSubmitting.set(true);
    this.submitError.set(null);

    try {
      await this.enrollmentService.submit({
        ...this.personalInfoForm.value,
        courseIds: Array.from(this.selectedCourseIds())
      });

      // Success - navigate or show confirmation
    } catch (error: any) {
      this.submitError.set(error.message || 'Enrollment failed');
    } finally {
      this.isSubmitting.set(false);
    }
  }
}
```

---

## Key Takeaways

1. **Signals everywhere**: All component state uses signals
2. **Computed values**: Derived data uses computed signals
3. **New control flow**: Templates use @if, @for, @switch
4. **@defer for heavy content**: Images, charts, heavy components
5. **No RxJS in components**: Signals handle reactive state
6. **OnPush compatible**: Signals work perfectly with OnPush
7. **Type safety**: Full TypeScript typing throughout
8. **Accessibility**: Proper ARIA labels and semantic HTML

---

**See Also**:
- [../SKILL.md](../SKILL.md) - Main Skill documentation
- [../signals/signal-basics.md](../signals/signal-basics.md) - Signals reference
- [../control-flow/control-flow-patterns.md](../control-flow/control-flow-patterns.md) - Control flow reference
- [../defer/defer-patterns.md](../defer/defer-patterns.md) - @defer reference
