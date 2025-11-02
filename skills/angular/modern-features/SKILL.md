---
name: angular-modern-features
description: |
  Implements Angular 17+ modern features including Signals (reactive state),
  new control flow syntax (@if, @for, @switch), deferrable views (@defer),
  and enhanced dependency injection (inject()). Use when creating components,
  services, or any Angular code in CompileForge. Replaces RxJS-heavy patterns
  with Signal-based reactivity, old structural directives (*ngIf, *ngFor) with
  new control flow, and eager loading with smart deferring. Ensures all
  Angular code follows modern best practices for performance and readability.
---

# Angular Modern Features Skill

## Purpose

Transform Angular development in CompileForge using Angular 17+ features: Signals for reactive state, new control flow syntax for templates, deferrable views for lazy loading, and enhanced dependency injection for cleaner code.

## When to Use

This Skill activates when:
- Creating new Angular components or services
- Refactoring existing Angular code
- User mentions: "signals", "reactive", "@if", "@for", "@defer", "control flow"
- Working with state management or data binding
- Optimizing component performance
- Need lazy loading for heavy components

## Prerequisites

- Angular 17+ installed in CompileForge
- Standalone components architecture (default)
- Understanding of TypeScript basics
- Access to `@angular/core` package

---

## Quick Reference

### 🎯 Core Features Overview

| Feature | Use Case | Old Way | New Way |
|---------|----------|---------|---------|
| **Signals** | Reactive state | `BehaviorSubject` + RxJS | `signal()` + `computed()` |
| **Control Flow** | Conditionals | `*ngIf`, `*ngFor` | `@if`, `@for`, `@switch` |
| **Defer** | Lazy loading | Route lazy loading only | `@defer` for components |
| **DI** | Inject services | Constructor injection | `inject()` function |

### 🚀 When to Use What

**Use Signals When:**
- Managing component state (form values, UI state)
- Computed/derived values needed
- Simple reactive data flow
- Performance is critical (OnPush change detection)

**Use Control Flow When:**
- All template conditionals (replace *ngIf)
- All loops (replace *ngFor)
- Switch statements (replace *ngSwitch)
- Need @empty blocks for empty states

**Use @defer When:**
- Heavy components (charts, editors, large tables)
- Below-the-fold content
- On-demand features (modals, panels)
- Reducing initial bundle size

**Use inject() When:**
- Standalone components
- Cleaner code without constructor bloat
- Functional approach preferred
- Conditional injection needed

---

## Core Patterns

### Pattern 1: Signal-Based Component State

**When to use**: All new components with reactive state

**Steps**:
1. Import signal, computed, effect from @angular/core
2. Declare state as signals using `signal(initialValue)`
3. Use `computed()` for derived values
4. Use `effect()` for side effects (logging, subscriptions)
5. Access signals with `()` syntax in template

**Example**:
```typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'app-course-list',
  standalone: true,
  template: `
    <h2>{{ title() }} ({{ courseCount() }} courses)</h2>

    @for (course of filteredCourses(); track course.id) {
      <div>{{ course.title }}</div>
    }
  `
})
export class CourseListComponent {
  // Signals for reactive state
  courses = signal<Course[]>([]);
  searchTerm = signal('');

  // Computed signal (auto-updates when dependencies change)
  filteredCourses = computed(() =>
    this.courses().filter(c =>
      c.title.toLowerCase().includes(this.searchTerm().toLowerCase())
    )
  );

  courseCount = computed(() => this.filteredCourses().length);
  title = computed(() =>
    this.searchTerm() ? 'Search Results' : 'All Courses'
  );

  // Update signal
  addCourse(course: Course) {
    this.courses.update(current => [...current, course]);
  }
}
```

**See**: [signals/signal-basics.md](signals/signal-basics.md) for complete details

---

### Pattern 2: New Control Flow Syntax

**When to use**: All template conditionals and loops (replace *ngIf, *ngFor, *ngSwitch)

**Steps**:
1. Replace `*ngIf` with `@if` / `@else if` / `@else`
2. Replace `*ngFor` with `@for` (always use `track`)
3. Replace `*ngSwitch` with `@switch` / `@case` / `@default`
4. Add `@empty` blocks for empty state handling

**Example**:
```typescript
@Component({
  template: `
    <!-- Conditionals -->
    @if (isLoading()) {
      <app-loading-spinner />
    } @else if (error()) {
      <app-error-message [error]="error()" />
    } @else {
      <!-- Loops -->
      @for (course of courses(); track course.id) {
        <app-course-card
          [course]="course"
          (enroll)="handleEnroll(course.id)" />
      } @empty {
        <p>No courses available</p>
      }
    }

    <!-- Switch -->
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
  `
})
```

**Key Points**:
- **Always use `track`** in @for loops (required for performance)
- Use `track $index` only if items have no unique ID
- `@empty` blocks are optional but recommended for UX
- No more `*ngIf="condition; else elseBlock"` syntax

**See**: [control-flow/control-flow-patterns.md](control-flow/control-flow-patterns.md)

---

### Pattern 3: Deferrable Views (@defer)

**When to use**: Lazy load heavy components or below-the-fold content

**Steps**:
1. Wrap component in `@defer` block
2. Choose trigger: `on viewport`, `on idle`, `on interaction`, `on immediate`
3. Add `@placeholder` for before-load state
4. Add `@loading` for during-load state (optional)
5. Add `@error` for error handling (optional)

**Example**:
```typescript
@Component({
  template: `
    <!-- Lazy load on viewport (when scrolled into view) -->
    @defer (on viewport; prefetch on idle) {
      <app-analytics-chart [data]="chartData()" />
    } @placeholder (minimum 500ms) {
      <div class="chart-skeleton"></div>
    } @loading (after 100ms; minimum 1s) {
      <mat-spinner diameter="40" />
    } @error {
      <p>Failed to load chart</p>
    }

    <!-- Lazy load on interaction -->
    @defer (on interaction) {
      <app-advanced-filters />
    } @placeholder {
      <button>Show Advanced Filters</button>
    }

    <!-- Lazy load on idle -->
    @defer (on idle) {
      <app-notifications-panel />
    }
  `
})
```

**Triggers**:
- `on viewport`: When element enters viewport (most common)
- `on idle`: When browser is idle
- `on interaction`: When user clicks/hovers
- `on immediate`: Immediately (useful with prefetch)
- `on timer(Xms)`: After X milliseconds
- `on hover`: On mouse hover
- `when condition`: Custom condition

**See**: [defer/defer-patterns.md](defer/defer-patterns.md)

---

### Pattern 4: Enhanced Dependency Injection

**When to use**: All standalone components and services

**Steps**:
1. Import `inject` from @angular/core
2. Declare services as class properties using `inject()`
3. Use optional/self injection modifiers if needed
4. Avoid constructor injection in new code

**Example**:
```typescript
import { Component, inject } from '@angular/core';
import { CourseService } from '@compileforge/frontend/services';
import { Router, ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-course-detail',
  standalone: true
})
export class CourseDetailComponent {
  // Inject services directly (no constructor needed)
  private courseService = inject(CourseService);
  private router = inject(Router);
  private route = inject(ActivatedRoute);

  // Optional injection (won't fail if not provided)
  private analyticsService = inject(AnalyticsService, { optional: true });

  // Self injection (only from this component's injector)
  private localConfig = inject(LocalConfig, { self: true });

  course = signal<Course | null>(null);

  async ngOnInit() {
    const id = this.route.snapshot.params['id'];
    const course = await this.courseService.getCourse(id);
    this.course.set(course);

    // Optional service usage
    this.analyticsService?.trackView('course-detail', id);
  }
}
```

**See**: [dependency-injection.md](dependency-injection.md)

---

## Integration with Other Skills

### With `compileforge-code-generation` Skill
- **Code generation** uses these patterns by default
- All generated components use Signals
- All templates use new control flow
- Heavy components get @defer blocks automatically

### With `compileforge-design-system` Skill
- Signal-based components work seamlessly with design system
- Computed signals for responsive breakpoints
- @defer for below-the-fold themed components

### With `testing-generation` Skill
- Signal testing patterns provided
- Control flow testing strategies
- @defer testing with loading states

### With `nx-monorepo-compliance` Skill
- Standalone components follow Nx conventions
- Import paths use @compileforge/* aliases
- Project structure maintained

---

## Decision Trees

### Should I Use Signals or RxJS?

```
Is the data coming from HTTP/WebSocket/external source?
├─ Yes → Use RxJS Observable initially, then convert to Signal
│         with toSignal() if needed in component
└─ No → Is it component state or computed values?
    ├─ Yes → Use Signals (signal() + computed())
    └─ No → Is it complex async flow (debounce, switchMap, etc.)?
        ├─ Yes → Use RxJS Observables
        └─ No → Use Signals (simpler and more performant)
```

### When to Use @defer?

```
Is the component >50KB or has heavy dependencies?
├─ Yes → Use @defer with "on viewport" or "on idle"
└─ No → Is it below the fold or rarely used?
    ├─ Yes → Use @defer with "on viewport" or "on interaction"
    └─ No → Is it a modal/dialog/panel?
        ├─ Yes → Use @defer with "on interaction"
        └─ No → Load immediately (no @defer needed)
```

---

## Validation Checklist

After using this Skill, verify:

- [ ] All components use `signal()` for state (no BehaviorSubject)
- [ ] All computed values use `computed()` (no manual subscriptions)
- [ ] All templates use `@if`, `@for`, `@switch` (no *ngIf, *ngFor)
- [ ] All `@for` loops have `track` (performance requirement)
- [ ] Heavy components use `@defer` blocks
- [ ] All components use `inject()` (no constructor injection)
- [ ] Components are standalone (no NgModule)
- [ ] ChangeDetection is OnPush (default with signals)
- [ ] No memory leaks (signals auto-cleanup, check RxJS subscriptions)
- [ ] TypeScript types are explicit (no `any`)

---

## Common Issues & Solutions

### Issue 1: "Cannot read signal value"
**Problem**: Trying to use signal without `()` syntax
```typescript
// ❌ Wrong
const value = mySignal;

// ✅ Correct
const value = mySignal();
```

### Issue 2: "Track is required in @for"
**Problem**: Missing track expression in @for loop
```typescript
// ❌ Wrong
@for (item of items()) {
  <div>{{ item }}</div>
}

// ✅ Correct
@for (item of items(); track item.id) {
  <div>{{ item }}</div>
}
```

### Issue 3: "@defer not triggering"
**Problem**: Using wrong trigger or missing prefetch
```typescript
// ❌ Wrong (heavy component, no prefetch)
@defer (on viewport) {
  <app-heavy-chart />
}

// ✅ Correct (prefetch on idle)
@defer (on viewport; prefetch on idle) {
  <app-heavy-chart />
}
```

### Issue 4: "inject() can only be used during construction"
**Problem**: Using inject() outside injection context
```typescript
// ❌ Wrong
async loadData() {
  const service = inject(DataService); // Error!
}

// ✅ Correct
private dataService = inject(DataService); // At class level

async loadData() {
  await this.dataService.load();
}
```

---

## Migration Guide

### From RxJS BehaviorSubject to Signals

**Before (RxJS)**:
```typescript
export class OldComponent {
  private coursesSubject = new BehaviorSubject<Course[]>([]);
  courses$ = this.coursesSubject.asObservable();

  addCourse(course: Course) {
    this.coursesSubject.next([...this.coursesSubject.value, course]);
  }
}

// Template
<div *ngFor="let course of courses$ | async">
```

**After (Signals)**:
```typescript
export class NewComponent {
  courses = signal<Course[]>([]);

  addCourse(course: Course) {
    this.courses.update(current => [...current, course]);
  }
}

// Template
@for (course of courses(); track course.id) {
  <div>{{ course.title }}</div>
}
```

### From *ngIf to @if

**Before**:
```html
<div *ngIf="isLoading; else content">Loading...</div>
<ng-template #content>
  <div *ngIf="courses.length > 0; else empty">
    <div *ngFor="let course of courses">{{ course.title }}</div>
  </div>
  <ng-template #empty>No courses</ng-template>
</ng-template>
```

**After**:
```html
@if (isLoading()) {
  <div>Loading...</div>
} @else {
  @for (course of courses(); track course.id) {
    <div>{{ course.title }}</div>
  } @empty {
    <p>No courses</p>
  }
}
```

---

## Performance Tips

1. **Use OnPush with Signals**: Signals automatically trigger OnPush change detection
2. **Always track in @for**: Use unique IDs, not `$index` when possible
3. **Batch signal updates**: Use `update()` method for multiple changes
4. **Defer heavy components**: Use @defer for charts, editors, large tables
5. **Prefetch wisely**: Use `prefetch on idle` for @defer blocks
6. **Avoid effects for computed values**: Use `computed()` instead of `effect()`
7. **Minimize effect dependencies**: Keep effects simple and focused

---

## Additional Resources

- [Signals Deep Dive](signals/signal-basics.md)
- [Computed Signals & Effects](signals/computed-and-effects.md)
- [Control Flow Complete Guide](control-flow/control-flow-patterns.md)
- [Deferrable Views Strategies](defer/defer-patterns.md)
- [Complete Component Examples](examples/complete-components.md)
- [Migration Strategies](migration-guide.md)

---

## Examples

See [examples/](examples/) directory for:
- Complete course list component with signals
- Student dashboard with control flow
- Analytics component with @defer
- Form component with signal-based validation
- Real-time data with Supabase + signals

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: compileforge-code-generation, compileforge-design-system, testing-generation
