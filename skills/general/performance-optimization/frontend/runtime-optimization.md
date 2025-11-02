# Runtime Optimization Complete

Complete guide to optimizing Angular runtime performance.

---

## OnPush Change Detection with Signals

### Why OnPush?

**Default Change Detection**:
- Checks EVERY component on EVERY event
- Expensive for large component trees
- Unnecessary re-renders

**OnPush Change Detection**:
- Only checks when inputs change or events fire
- 50-70% reduction in change detection cycles
- Signals automatically work with OnPush

---

## Complete OnPush Pattern

```typescript
// apps/frontend/src/app/courses/course-list.component.ts
import {
  Component,
  ChangeDetectionStrategy,
  computed,
  signal,
  inject
} from '@angular/core';
import { CourseService } from '../services/course.service';

@Component({
  selector: 'app-course-list',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,  // Enable OnPush
  template: `
    <div class="course-list">
      <!-- Search updates signal automatically -->
      <mat-form-field class="search-field">
        <input matInput
          [value]="searchTerm()"
          (input)="searchTerm.set($any($event.target).value)"
          placeholder="Search courses">
      </mat-form-field>

      <!-- Category filter -->
      <mat-button-toggle-group [value]="selectedCategory()"
        (change)="selectedCategory.set($event.value)">
        <mat-button-toggle value="">All</mat-button-toggle>
        <mat-button-toggle value="frontend">Frontend</mat-button-toggle>
        <mat-button-toggle value="backend">Backend</mat-button-toggle>
        <mat-button-toggle value="fullstack">Full Stack</mat-button-toggle>
      </mat-button-toggle-group>

      <!-- Status filter -->
      <mat-chip-listbox [value]="selectedStatus()"
        (change)="selectedStatus.set($event.value)">
        <mat-chip-option value="">All</mat-chip-option>
        <mat-chip-option value="published">Published</mat-chip-option>
        <mat-chip-option value="draft">Draft</mat-chip-option>
      </mat-chip-listbox>

      <!-- Results count (computed automatically) -->
      <div class="results-info">
        {{ filteredCourses().length }} courses found
      </div>

      <!-- Course list with track for optimal rendering -->
      <div class="courses-grid">
        @for (course of filteredCourses(); track course.id) {
          <app-course-card
            [course]="course"
            (enroll)="onEnroll(course.id)">
          </app-course-card>
        } @empty {
          <div class="no-results">
            <mat-icon>search_off</mat-icon>
            <p>No courses found matching your criteria</p>
          </div>
        }
      </div>

      <!-- Loading state -->
      @if (loading()) {
        <mat-progress-bar mode="indeterminate"></mat-progress-bar>
      }
    </div>
  `,
  styles: [`
    .course-list {
      padding: 24px;
    }

    .courses-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 24px;
      margin-top: 24px;
    }

    .no-results {
      grid-column: 1 / -1;
      text-align: center;
      padding: 48px;
      color: #666;
    }
  `]
})
export class CourseListComponent {
  private courseService = inject(CourseService);

  // Signals automatically trigger OnPush change detection
  courses = signal<Course[]>([]);
  searchTerm = signal('');
  selectedCategory = signal<string>('');
  selectedStatus = signal<string>('');
  loading = signal(false);

  // Computed signals are memoized - recalculate only when dependencies change
  filteredCourses = computed(() => {
    const search = this.searchTerm().toLowerCase();
    const category = this.selectedCategory();
    const status = this.selectedStatus();

    return this.courses().filter(course => {
      // Search filter
      const matchesSearch = !search ||
        course.title.toLowerCase().includes(search) ||
        course.description.toLowerCase().includes(search);

      // Category filter
      const matchesCategory = !category || course.category === category;

      // Status filter
      const matchesStatus = !status || course.status === status;

      return matchesSearch && matchesCategory && matchesStatus;
    });
  });

  // Derived state
  hasFilters = computed(() =>
    !!this.searchTerm() || !!this.selectedCategory() || !!this.selectedStatus()
  );

  async ngOnInit() {
    await this.loadCourses();
  }

  async loadCourses() {
    this.loading.set(true);
    try {
      const courses = await this.courseService.getCourses();
      this.courses.set(courses);
    } finally {
      this.loading.set(false);
    }
  }

  async onEnroll(courseId: string) {
    await this.courseService.enroll(courseId);
    await this.loadCourses(); // Refresh
  }

  clearFilters() {
    this.searchTerm.set('');
    this.selectedCategory.set('');
    this.selectedStatus.set('');
  }
}
```

### Course Card with OnPush

```typescript
// apps/frontend/src/app/courses/course-card.component.ts
import { Component, ChangeDetectionStrategy, input, output } from '@angular/core';

@Component({
  selector: 'app-course-card',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,  // OnPush for card too
  template: `
    <mat-card class="course-card">
      <img mat-card-image
        [src]="course().thumbnail"
        [alt]="course().title"
        loading="lazy">

      <mat-card-header>
        <mat-card-title>{{ course().title }}</mat-card-title>
        <mat-card-subtitle>
          {{ course().instructor.name }}
        </mat-card-subtitle>
      </mat-card-header>

      <mat-card-content>
        <p>{{ course().description }}</p>

        <div class="course-meta">
          <span class="students">
            <mat-icon>people</mat-icon>
            {{ course().enrollmentCount }} students
          </span>
          <span class="duration">
            <mat-icon>schedule</mat-icon>
            {{ course().duration }}
          </span>
        </div>
      </mat-card-content>

      <mat-card-actions>
        <button mat-raised-button color="primary"
          (click)="enroll.emit()">
          Enroll Now
        </button>
      </mat-card-actions>
    </mat-card>
  `
})
export class CourseCardComponent {
  course = input.required<Course>();
  enroll = output<void>();
}
```

---

## Virtual Scrolling

### Large Lists (1000+ Items)

```typescript
// apps/frontend/src/app/students/student-list.component.ts
import { Component, ChangeDetectionStrategy, signal } from '@angular/core';
import { CdkVirtualScrollViewport, ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  selector: 'app-student-list',
  standalone: true,
  imports: [ScrollingModule, CommonModule, MatCardModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="student-list">
      <div class="list-header">
        <h2>Students ({{ students().length }})</h2>
        <mat-form-field>
          <input matInput
            [value]="searchTerm()"
            (input)="searchTerm.set($any($event.target).value)"
            placeholder="Search students">
        </mat-form-field>
      </div>

      <!-- Virtual scrolling viewport -->
      <cdk-virtual-scroll-viewport
        itemSize="80"
        class="viewport"
        [minBufferPx]="400"
        [maxBufferPx]="800">

        @for (student of filteredStudents(); track student.id) {
          <div class="student-item">
            <img [src]="student.avatar"
              [alt]="student.name"
              class="avatar">

            <div class="student-info">
              <div class="student-name">{{ student.name }}</div>
              <div class="student-email">{{ student.email }}</div>
            </div>

            <div class="student-stats">
              <span class="courses">
                {{ student.enrollmentCount }} courses
              </span>
              <span class="gpa">
                GPA: {{ student.gpa | number:'1.2-2' }}
              </span>
            </div>

            <button mat-icon-button (click)="viewDetails(student.id)">
              <mat-icon>arrow_forward</mat-icon>
            </button>
          </div>
        }
      </cdk-virtual-scroll-viewport>
    </div>
  `,
  styles: [`
    .viewport {
      height: 600px;
      width: 100%;
      border: 1px solid #ddd;
      border-radius: 8px;
    }

    .student-item {
      height: 80px;
      display: flex;
      align-items: center;
      padding: 0 16px;
      border-bottom: 1px solid #eee;
      gap: 16px;
    }

    .avatar {
      width: 48px;
      height: 48px;
      border-radius: 50%;
    }

    .student-info {
      flex: 1;
    }

    .student-name {
      font-weight: 500;
      font-size: 16px;
    }

    .student-email {
      color: #666;
      font-size: 14px;
    }

    .student-stats {
      display: flex;
      gap: 16px;
      font-size: 14px;
    }
  `]
})
export class StudentListComponent {
  students = signal<Student[]>([]);
  searchTerm = signal('');

  filteredStudents = computed(() => {
    const search = this.searchTerm().toLowerCase();
    if (!search) return this.students();

    return this.students().filter(s =>
      s.name.toLowerCase().includes(search) ||
      s.email.toLowerCase().includes(search)
    );
  });

  async ngOnInit() {
    // Can handle 10,000+ students efficiently!
    const students = await this.studentService.getAll();
    this.students.set(students);
  }

  viewDetails(studentId: string) {
    this.router.navigate(['/students', studentId]);
  }
}
```

---

## Memoization with Computed Signals

```typescript
// apps/frontend/src/app/analytics/analytics.component.ts
import { Component, computed, signal } from '@angular/core';

@Component({
  selector: 'app-analytics',
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="analytics">
      <!-- Expensive calculation cached automatically -->
      <div class="summary">
        <div class="stat">
          <h3>Total Revenue</h3>
          <p>{{ totalRevenue() | currency }}</p>
        </div>
        <div class="stat">
          <h3>Average Order</h3>
          <p>{{ averageOrder() | currency }}</p>
        </div>
        <div class="stat">
          <h3>Conversion Rate</h3>
          <p>{{ conversionRate() | percent:'1.2' }}</p>
        </div>
      </div>
    </div>
  `
})
export class AnalyticsComponent {
  orders = signal<Order[]>([]);
  visitors = signal<number>(0);

  // Expensive calculation - only runs when orders() changes
  totalRevenue = computed(() => {
    console.log('Calculating total revenue...');  // Logs only when orders change
    return this.orders().reduce((sum, order) => sum + order.total, 0);
  });

  // Depends on totalRevenue - recalculates only when orders change
  averageOrder = computed(() => {
    const orders = this.orders();
    if (orders.length === 0) return 0;
    return this.totalRevenue() / orders.length;
  });

  // Depends on orders and visitors
  conversionRate = computed(() => {
    const visitors = this.visitors();
    if (visitors === 0) return 0;
    return this.orders().length / visitors;
  });
}
```

---

## trackBy for @for loops

```typescript
// Without track (BAD - recreates all DOM on update)
@for (item of items(); track $index) {
  <div>{{ item.name }}</div>
}

// With proper track (GOOD - only updates changed items)
@for (item of items(); track item.id) {
  <div>{{ item.name }}</div>
}

// Complex track expression
@for (enrollment of enrollments(); track enrollment.courseId + '-' + enrollment.studentId) {
  <app-enrollment-card [enrollment]="enrollment"></app-enrollment-card>
}
```

---

## Performance Comparison

### Before Optimization

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.Default,  // ❌
  template: `
    <!-- No track - recreates all DOM -->
    <div *ngFor="let course of courses">  <!-- ❌ -->
      {{ course.title }}
    </div>
  `
})
export class CourseListComponent {
  courses: Course[] = [];

  get filteredCourses() {  // ❌ Runs on every change detection
    return this.courses.filter(c => c.status === 'published');
  }
}
```

**Performance**: 100+ change detection cycles per second

### After Optimization

```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,  // ✅
  template: `
    <!-- With track - updates only changed items -->
    @for (course of filteredCourses(); track course.id) {  <!-- ✅ -->
      {{ course.title }}
    }
  `
})
export class CourseListComponent {
  courses = signal<Course[]>([]);

  filteredCourses = computed(() =>  // ✅ Memoized
    this.courses().filter(c => c.status === 'published')
  );
}
```

**Performance**: 5-10 change detection cycles per second (10-20x improvement!)

---

## Verification

```typescript
// Enable profiling in Chrome DevTools
// 1. Open DevTools → Performance tab
// 2. Click "Record"
// 3. Interact with app
// 4. Stop recording
// 5. Look for:
//    - Long tasks (>50ms)
//    - Excessive change detection
//    - Layout thrashing

// Check change detection cycles
import { ApplicationRef } from '@angular/core';

constructor(private appRef: ApplicationRef) {
  let ticks = 0;
  this.appRef.isStable.subscribe(stable => {
    if (!stable) ticks++;
    console.log('Change detection ticks:', ticks);
  });
}
```

---

## Key Takeaways

✅ Always use OnPush with signals
✅ Use computed() for derived state
✅ Always use track in @for loops
✅ Use virtual scrolling for >100 items
✅ Memoize expensive calculations
✅ Target: <10 change detection cycles per second
