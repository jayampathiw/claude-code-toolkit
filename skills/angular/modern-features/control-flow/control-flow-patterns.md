# Control Flow - Complete Reference

## Overview

Angular 17+ introduces new built-in control flow syntax that replaces structural directives (*ngIf, *ngFor, *ngSwitch) with more intuitive `@` syntax. This provides better performance, improved type safety, and cleaner templates.

---

## Why New Control Flow?

### Problems with Old Syntax

**1. Verbose and Complex**:
```html
<!-- Old: Complex nested conditions -->
<div *ngIf="isLoading; else notLoading">Loading...</div>
<ng-template #notLoading>
  <div *ngIf="error; else content">Error: {{ error }}</div>
  <ng-template #content>
    <div *ngFor="let item of items">{{ item }}</div>
  </ng-template>
</ng-template>
```

**2. Performance Issues**:
- *ngFor creates unnecessary wrapper elements
- No built-in tracking optimization
- Eagerly creates all structural directive instances

**3. Type Safety Gaps**:
- Template variables not always type-safe
- Hard to narrow types in conditions

### Benefits of New Syntax

**1. Cleaner and More Readable**:
```html
<!-- New: Simple and clear -->
@if (isLoading()) {
  <div>Loading...</div>
} @else if (error()) {
  <div>Error: {{ error() }}</div>
} @else {
  @for (item of items(); track item.id) {
    <div>{{ item }}</div>
  }
}
```

**2. Better Performance**:
- Built-in tracking for @for
- Lazy evaluation
- No wrapper elements

**3. Improved Type Safety**:
- Better type narrowing in conditions
- Compile-time checks

---

## @if Conditionals

### Basic @if

```html
@if (isLoggedIn()) {
  <app-user-menu />
}
```

### @if with @else

```html
@if (hasPermission()) {
  <button (click)="delete()">Delete</button>
} @else {
  <p>You don't have permission</p>
}
```

### @if with @else if

```html
@if (status() === 'loading') {
  <mat-spinner />
} @else if (status() === 'error') {
  <app-error-message [error]="error()" />
} @else if (status() === 'empty') {
  <p>No data available</p>
} @else {
  <app-data-display [data]="data()" />
}
```

### Complex Conditions

```html
@if (user() && user()!.role === 'admin' && !isDisabled()) {
  <button mat-raised-button color="primary">
    Admin Action
  </button>
}

@if (course() && course()!.status === 'published' && !isEnrolled()) {
  <button (click)="enroll()">Enroll Now</button>
}
```

### Type Narrowing

```html
<!-- user() is User | null -->
@if (user(); as u) {
  <!-- Inside this block, 'u' is guaranteed to be User -->
  <p>Welcome, {{ u.name }}</p>
  <p>Email: {{ u.email }}</p>
}
```

---

## @for Loops

### Basic @for (with Required track)

```html
<!-- track is REQUIRED -->
@for (course of courses(); track course.id) {
  <app-course-card [course]="course" />
}
```

### Track Expressions

**Track by ID (Best)**:
```html
@for (course of courses(); track course.id) {
  <div>{{ course.title }}</div>
}
```

**Track by Index (Only if no ID)**:
```html
@for (item of items(); track $index) {
  <div>{{ $index }}: {{ item }}</div>
}
```

**Track by Object Identity (Rarely used)**:
```html
@for (item of items(); track item) {
  <div>{{ item }}</div>
}
```

### Loop Variables

Angular provides context variables:

```html
@for (student of students(); track student.id; let idx = $index) {
  <div class="student-row" [class.even]="$even" [class.odd]="$odd">
    <span>{{ idx + 1 }}.</span>
    <span>{{ student.name }}</span>

    @if ($first) {
      <span class="badge">Top Student</span>
    }

    @if ($last) {
      <span class="badge">Last Entry</span>
    }
  </div>
}
```

**Available Variables**:
- `$index` - Current index (0-based)
- `$first` - True if first item
- `$last` - True if last item
- `$even` - True if even index
- `$odd` - True if odd index
- `$count` - Total number of items

### @empty Block

Handle empty arrays gracefully:

```html
@for (course of courses(); track course.id) {
  <app-course-card [course]="course" />
} @empty {
  <div class="empty-state">
    <mat-icon>school</mat-icon>
    <p>No courses available</p>
    <button mat-raised-button (click)="refresh()">Refresh</button>
  </div>
}
```

### Nested @for

```html
@for (category of categories(); track category.id) {
  <div class="category">
    <h3>{{ category.name }}</h3>

    @for (course of category.courses; track course.id) {
      <app-course-card [course]="course" />
    } @empty {
      <p>No courses in this category</p>
    }
  </div>
}
```

---

## @switch Statement

### Basic @switch

```html
@switch (userRole()) {
  @case ('student') {
    <app-student-dashboard />
  }
  @case ('instructor') {
    <app-instructor-dashboard />
  }
  @case ('admin') {
    <app-admin-panel />
  }
  @default {
    <app-guest-view />
  }
}
```

### With Complex Values

```html
@switch (course()?.status) {
  @case ('draft') {
    <div class="status-badge draft">
      <mat-icon>edit</mat-icon>
      <span>Draft</span>
    </div>
  }
  @case ('published') {
    <div class="status-badge published">
      <mat-icon>check_circle</mat-icon>
      <span>Published</span>
    </div>
  }
  @case ('archived') {
    <div class="status-badge archived">
      <mat-icon>archive</mat-icon>
      <span>Archived</span>
    </div>
  }
  @default {
    <div class="status-badge unknown">
      <mat-icon>help</mat-icon>
      <span>Unknown</span>
    </div>
  }
}
```

---

## Real-World Patterns

### Pattern 1: Loading States

```typescript
@Component({
  template: `
    @switch (loadingState()) {
      @case ('idle') {
        <button (click)="load()">Load Data</button>
      }
      @case ('loading') {
        <mat-spinner />
      }
      @case ('success') {
        @for (item of data(); track item.id) {
          <app-item-card [item]="item" />
        } @empty {
          <p>No items found</p>
        }
      }
      @case ('error') {
        <app-error-message [error]="error()" />
        <button (click)="retry()">Retry</button>
      }
    }
  `
})
export class DataListComponent {
  loadingState = signal<'idle' | 'loading' | 'success' | 'error'>('idle');
  data = signal<Item[]>([]);
  error = signal<string | null>(null);
}
```

### Pattern 2: Permission-Based UI

```html
<div class="course-actions">
  @if (canEdit()) {
    <button mat-icon-button (click)="edit()">
      <mat-icon>edit</mat-icon>
    </button>
  }

  @if (canDelete()) {
    <button mat-icon-button (click)="delete()">
      <mat-icon>delete</mat-icon>
    </button>
  }

  @if (canPublish()) {
    <button mat-raised-button color="primary" (click)="publish()">
      Publish
    </button>
  } @else if (canUnpublish()) {
    <button mat-raised-button (click)="unpublish()">
      Unpublish
    </button>
  }
</div>
```

### Pattern 3: Multi-Step Form

```typescript
@Component({
  template: `
    <mat-stepper [linear]="true" [(selectedIndex)]="currentStep">
      <mat-step [completed]="isStep1Complete()">
        <ng-template matStepLabel>Personal Info</ng-template>
        <app-personal-info-form />
      </mat-step>

      <mat-step [completed]="isStep2Complete()">
        <ng-template matStepLabel>Course Selection</ng-template>
        @for (course of availableCourses(); track course.id) {
          <mat-checkbox
            [checked]="isSelected(course.id)"
            (change)="toggleCourse(course.id)">
            {{ course.title }}
          </mat-checkbox>
        }
      </mat-step>

      <mat-step>
        <ng-template matStepLabel>Review</ng-template>
        @if (selectedCourses().length > 0) {
          <h3>Selected Courses:</h3>
          @for (course of selectedCourses(); track course.id) {
            <div>{{ course.title }}</div>
          }
        } @else {
          <p>No courses selected</p>
        }
      </mat-step>
    </mat-stepper>
  `
})
export class EnrollmentWizardComponent {
  currentStep = signal(0);
  availableCourses = signal<Course[]>([]);
  selectedCourseIds = signal<Set<string>>(new Set());

  selectedCourses = computed(() =>
    this.availableCourses().filter(c =>
      this.selectedCourseIds().has(c.id)
    )
  );
}
```

### Pattern 4: Data Grid with Sorting

```html
<table mat-table [dataSource]="paginatedData()">
  @for (column of displayedColumns; track column) {
    <ng-container [matColumnDef]="column">
      <th mat-header-cell *matHeaderCellDef>
        <button (click)="sortBy(column)">
          {{ column }}
          @if (sortColumn() === column) {
            <mat-icon>
              {{ sortDirection() === 'asc' ? 'arrow_upward' : 'arrow_downward' }}
            </mat-icon>
          }
        </button>
      </th>
      <td mat-cell *matCellDef="let row">{{ row[column] }}</td>
    </ng-container>
  }

  <tr mat-header-row *matHeaderRowDef="displayedColumns"></tr>
  <tr mat-row *matRowDef="let row; columns: displayedColumns;"></tr>
</table>

@if (paginatedData().length === 0) {
  <div class="empty-state">No data available</div>
}
```

### Pattern 5: Conditional Form Fields

```html
<form [formGroup]="form">
  <mat-form-field>
    <mat-label>User Type</mat-label>
    <mat-select formControlName="userType">
      <mat-option value="student">Student</mat-option>
      <mat-option value="instructor">Instructor</mat-option>
      <mat-option value="admin">Admin</mat-option>
    </mat-select>
  </mat-form-field>

  @switch (userType()) {
    @case ('student') {
      <mat-form-field>
        <mat-label>Student ID</mat-label>
        <input matInput formControlName="studentId" />
      </mat-form-field>

      <mat-form-field>
        <mat-label>Expected Graduation</mat-label>
        <input matInput type="date" formControlName="graduationDate" />
      </mat-form-field>
    }

    @case ('instructor') {
      <mat-form-field>
        <mat-label>Department</mat-label>
        <mat-select formControlName="department">
          @for (dept of departments(); track dept.id) {
            <mat-option [value]="dept.id">{{ dept.name }}</mat-option>
          }
        </mat-select>
      </mat-form-field>

      <mat-form-field>
        <mat-label>Office Number</mat-label>
        <input matInput formControlName="officeNumber" />
      </mat-form-field>
    }

    @case ('admin') {
      <mat-form-field>
        <mat-label>Admin Level</mat-label>
        <mat-select formControlName="adminLevel">
          <mat-option value="super">Super Admin</mat-option>
          <mat-option value="regular">Regular Admin</mat-option>
        </mat-select>
      </mat-form-field>
    }
  }
</form>
```

---

## Migration Guide

### Migrating from *ngIf

**Before**:
```html
<div *ngIf="isVisible">Content</div>

<div *ngIf="condition; else elseBlock">True</div>
<ng-template #elseBlock>False</ng-template>

<div *ngIf="user$ | async as user">{{ user.name }}</div>
```

**After**:
```html
@if (isVisible()) {
  <div>Content</div>
}

@if (condition()) {
  <div>True</div>
} @else {
  <div>False</div>
}

@if (user(); as u) {
  <div>{{ u.name }}</div>
}
```

### Migrating from *ngFor

**Before**:
```html
<div *ngFor="let item of items; let i = index">
  {{ i }}: {{ item }}
</div>

<div *ngFor="let item of items; trackBy: trackByFn">
  {{ item.name }}
</div>
```

**After**:
```html
@for (item of items(); track item; let i = $index) {
  <div>{{ i }}: {{ item }}</div>
}

@for (item of items(); track item.id) {
  <div>{{ item.name }}</div>
}
```

### Migrating from *ngSwitch

**Before**:
```html
<div [ngSwitch]="status">
  <div *ngSwitchCase="'active'">Active</div>
  <div *ngSwitchCase="'inactive'">Inactive</div>
  <div *ngSwitchDefault>Unknown</div>
</div>
```

**After**:
```html
@switch (status()) {
  @case ('active') {
    <div>Active</div>
  }
  @case ('inactive') {
    <div>Inactive</div>
  }
  @default {
    <div>Unknown</div>
  }
}
```

---

## Best Practices

### ✅ DO

1. **Always use track in @for**:
   ```html
   @for (item of items(); track item.id) {
     <div>{{ item }}</div>
   }
   ```

2. **Use @empty for better UX**:
   ```html
   @for (item of items(); track item.id) {
     <div>{{ item }}</div>
   } @empty {
     <p>No items yet</p>
   }
   ```

3. **Leverage type narrowing**:
   ```html
   @if (user(); as u) {
     <!-- u is guaranteed non-null here -->
     <p>{{ u.name }}</p>
   }
   ```

4. **Use @switch for multiple conditions**:
   ```html
   @switch (status()) {
     @case ('loading') { <mat-spinner /> }
     @case ('error') { <app-error /> }
     @case ('success') { <app-data /> }
   }
   ```

### ❌ DON'T

1. **Don't forget track**:
   ```html
   <!-- ❌ Will cause error -->
   @for (item of items()) {
     <div>{{ item }}</div>
   }
   ```

2. **Don't use $index as track when IDs available**:
   ```html
   <!-- ❌ Bad: Less efficient -->
   @for (item of items(); track $index) {
     <div>{{ item.name }}</div>
   }

   <!-- ✅ Good: More efficient -->
   @for (item of items(); track item.id) {
     <div>{{ item.name }}</div>
   }
   ```

3. **Don't nest too deeply**:
   ```html
   <!-- ❌ Hard to read -->
   @if (a()) {
     @if (b()) {
       @if (c()) {
         @if (d()) {
           <div>Content</div>
         }
       }
     }
   }

   <!-- ✅ Better: Use computed signal -->
   @if (shouldShowContent()) {
     <div>Content</div>
   }
   ```

---

## Performance Tips

1. **Track by unique ID**: Always prefer unique IDs over $index
2. **Use @empty**: Provides better performance than separate @if checks
3. **Computed signals for complex conditions**: Move logic out of templates
4. **@switch over multiple @if**: More efficient for multiple conditions

---

**See Also**:
- [../signals/signal-basics.md](../signals/signal-basics.md) - Using signals with control flow
- [../defer/defer-patterns.md](../defer/defer-patterns.md) - Combining with @defer
- [../examples/complete-components.md](../examples/complete-components.md) - Complete examples
