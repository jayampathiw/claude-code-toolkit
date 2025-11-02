# Signals - Complete Reference

## Overview

Signals provide a reactive programming model for Angular that automatically tracks dependencies and efficiently updates the view. They replace the need for complex RxJS patterns in components while offering better performance through fine-grained reactivity.

---

## Core Concepts

### What is a Signal?

A Signal is a wrapper around a value that notifies interested consumers when that value changes. Unlike Observables, Signals are:
- **Synchronous**: Values are immediately available
- **Pull-based**: Consumers read values on demand
- **Auto-tracked**: Dependencies automatically discovered
- **Glitch-free**: Updates are batched and consistent

---

## Creating Signals

### Basic Signal

```typescript
import { signal } from '@angular/core';

export class CourseComponent {
  // String signal
  title = signal('Angular Fundamentals');

  // Number signal
  enrolledCount = signal(0);

  // Object signal
  course = signal<Course>({
    id: '1',
    title: 'Angular Basics',
    instructor: 'John Doe'
  });

  // Array signal
  students = signal<Student[]>([]);

  // Nullable signal
  selectedCourse = signal<Course | null>(null);
}
```

---

## Reading Signal Values

Always use `()` syntax to read signal values:

```typescript
export class ExampleComponent {
  count = signal(0);

  logCount() {
    // ✅ Correct: Call the signal
    console.log(this.count());

    // ❌ Wrong: Don't forget ()
    console.log(this.count); // This logs the signal object
  }
}
```

**In Templates**:
```html
<!-- ✅ Correct -->
<p>Count: {{ count() }}</p>

<!-- ❌ Wrong -->
<p>Count: {{ count }}</p>
```

---

## Updating Signals

### Method 1: set() - Replace Value

Use when replacing the entire value:

```typescript
export class CounterComponent {
  count = signal(0);

  reset() {
    this.count.set(0);
  }

  setSpecificValue(value: number) {
    this.count.set(value);
  }
}
```

**For Objects**:
```typescript
export class CourseComponent {
  course = signal<Course>({ id: '1', title: 'Old' });

  updateCourse(newCourse: Course) {
    // Replace entire object
    this.course.set(newCourse);
  }
}
```

### Method 2: update() - Transform Current Value

Use when updating based on current value:

```typescript
export class CounterComponent {
  count = signal(0);

  increment() {
    // Update based on current value
    this.count.update(current => current + 1);
  }

  decrement() {
    this.count.update(current => current - 1);
  }

  multiplyBy(factor: number) {
    this.count.update(current => current * factor);
  }
}
```

**For Arrays**:
```typescript
export class CourseListComponent {
  courses = signal<Course[]>([]);

  addCourse(course: Course) {
    // Add to array (immutable update)
    this.courses.update(current => [...current, course]);
  }

  removeCourse(id: string) {
    this.courses.update(current =>
      current.filter(c => c.id !== id)
    );
  }

  updateCourse(id: string, updates: Partial<Course>) {
    this.courses.update(current =>
      current.map(c =>
        c.id === id ? { ...c, ...updates } : c
      )
    );
  }
}
```

**For Objects**:
```typescript
export class UserProfileComponent {
  user = signal({
    name: 'John',
    email: 'john@example.com',
    preferences: { theme: 'light' }
  });

  updateName(name: string) {
    // Update specific property (immutable)
    this.user.update(current => ({
      ...current,
      name
    }));
  }

  updatePreferences(prefs: Partial<typeof this.user()['preferences']>) {
    this.user.update(current => ({
      ...current,
      preferences: { ...current.preferences, ...prefs }
    }));
  }
}
```

---

## Readonly Signals

Create readonly versions for encapsulation:

```typescript
export class CourseService {
  // Private writable signal
  private _courses = signal<Course[]>([]);

  // Public readonly signal
  readonly courses = this._courses.asReadonly();

  // Only the service can modify
  async loadCourses() {
    const data = await this.http.get<Course[]>('/api/courses');
    this._courses.set(data);
  }
}
```

**Usage**:
```typescript
export class CourseListComponent {
  private courseService = inject(CourseService);

  // Can read but not modify
  courses = this.courseService.courses;

  // ❌ This would fail:
  // this.courses.set([...]); // Error: readonly signal
}
```

---

## Computed Signals

Create derived values that auto-update:

```typescript
import { signal, computed } from '@angular/core';

export class ShoppingCartComponent {
  // Base signals
  items = signal<CartItem[]>([]);
  taxRate = signal(0.08);

  // Computed signals (auto-update when dependencies change)
  itemCount = computed(() => this.items().length);

  subtotal = computed(() =>
    this.items().reduce((sum, item) => sum + item.price * item.quantity, 0)
  );

  tax = computed(() => this.subtotal() * this.taxRate());

  total = computed(() => this.subtotal() + this.tax());

  isEmpty = computed(() => this.items().length === 0);

  // Complex computed
  summary = computed(() => ({
    items: this.itemCount(),
    subtotal: this.subtotal(),
    tax: this.tax(),
    total: this.total()
  }));
}
```

**Template Usage**:
```html
<div class="cart-summary">
  <p>Items: {{ itemCount() }}</p>
  <p>Subtotal: {{ subtotal() | currency }}</p>
  <p>Tax ({{ taxRate() * 100 }}%): {{ tax() | currency }}</p>
  <p><strong>Total: {{ total() | currency }}</strong></p>

  @if (isEmpty()) {
    <p>Your cart is empty</p>
  }
</div>
```

---

## Effects

Run side effects when signals change:

```typescript
import { effect } from '@angular/core';

export class AnalyticsComponent {
  currentPage = signal('home');
  userId = signal<string | null>(null);

  constructor() {
    // Effect runs when dependencies change
    effect(() => {
      const page = this.currentPage();
      const user = this.userId();

      // Track page view
      console.log(`Page view: ${page} by user ${user}`);

      // Send to analytics
      if (user) {
        analytics.track('page_view', { page, user });
      }
    });
  }
}
```

**Use Cases for Effects**:
1. **Logging/Analytics**: Track state changes
2. **LocalStorage Sync**: Persist data automatically
3. **External API Calls**: Sync with backend
4. **DOM Manipulation**: Update non-Angular libraries

**Best Practices**:
- Use `computed()` for derived values, not `effect()`
- Keep effects simple and focused
- Avoid creating new signals inside effects
- Clean up subscriptions in effects when needed

---

## Practical Examples

### Example 1: Search Filter

```typescript
export class CourseSearchComponent {
  allCourses = signal<Course[]>([]);
  searchTerm = signal('');
  selectedCategory = signal<string | null>(null);
  minRating = signal(0);

  // Filtered results (computed)
  filteredCourses = computed(() => {
    const courses = this.allCourses();
    const term = this.searchTerm().toLowerCase();
    const category = this.selectedCategory();
    const rating = this.minRating();

    return courses.filter(course => {
      const matchesTerm = course.title.toLowerCase().includes(term) ||
                         course.description.toLowerCase().includes(term);
      const matchesCategory = !category || course.category === category;
      const matchesRating = course.rating >= rating;

      return matchesTerm && matchesCategory && matchesRating;
    });
  });

  resultCount = computed(() => this.filteredCourses().length);

  // Update filters
  updateSearch(term: string) {
    this.searchTerm.set(term);
  }

  selectCategory(category: string | null) {
    this.selectedCategory.set(category);
  }

  setMinRating(rating: number) {
    this.minRating.set(rating);
  }

  clearFilters() {
    this.searchTerm.set('');
    this.selectedCategory.set(null);
    this.minRating.set(0);
  }
}
```

### Example 2: Form State

```typescript
export class EnrollmentFormComponent {
  // Form field signals
  studentName = signal('');
  email = signal('');
  courseId = signal('');
  agreedToTerms = signal(false);

  // Validation
  isNameValid = computed(() => this.studentName().length >= 2);
  isEmailValid = computed(() => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(this.email()));
  isCourseSelected = computed(() => this.courseId().length > 0);

  // Form state
  isFormValid = computed(() =>
    this.isNameValid() &&
    this.isEmailValid() &&
    this.isCourseSelected() &&
    this.agreedToTerms()
  );

  isSubmitting = signal(false);
  submitError = signal<string | null>(null);

  async submit() {
    if (!this.isFormValid()) return;

    this.isSubmitting.set(true);
    this.submitError.set(null);

    try {
      await this.enrollmentService.enroll({
        studentName: this.studentName(),
        email: this.email(),
        courseId: this.courseId()
      });

      // Success - reset form
      this.reset();
    } catch (error) {
      this.submitError.set(error.message);
    } finally {
      this.isSubmitting.set(false);
    }
  }

  reset() {
    this.studentName.set('');
    this.email.set('');
    this.courseId.set('');
    this.agreedToTerms.set(false);
  }
}
```

### Example 3: Pagination

```typescript
export class StudentListComponent {
  allStudents = signal<Student[]>([]);
  pageSize = signal(10);
  currentPage = signal(0);

  // Computed pagination
  totalPages = computed(() =>
    Math.ceil(this.allStudents().length / this.pageSize())
  );

  paginatedStudents = computed(() => {
    const start = this.currentPage() * this.pageSize();
    const end = start + this.pageSize();
    return this.allStudents().slice(start, end);
  });

  canGoNext = computed(() =>
    this.currentPage() < this.totalPages() - 1
  );

  canGoPrevious = computed(() =>
    this.currentPage() > 0
  );

  // Navigation
  nextPage() {
    if (this.canGoNext()) {
      this.currentPage.update(page => page + 1);
    }
  }

  previousPage() {
    if (this.canGoPrevious()) {
      this.currentPage.update(page => page - 1);
    }
  }

  goToPage(page: number) {
    if (page >= 0 && page < this.totalPages()) {
      this.currentPage.set(page);
    }
  }

  setPageSize(size: number) {
    this.pageSize.set(size);
    this.currentPage.set(0); // Reset to first page
  }
}
```

---

## Integration with RxJS

### Converting Observable to Signal

Use `toSignal()` for HTTP requests:

```typescript
import { toSignal } from '@angular/core/rxjs-interop';

export class CourseComponent {
  private courseService = inject(CourseService);
  private route = inject(ActivatedRoute);

  // Convert Observable to Signal
  course = toSignal(
    this.courseService.getCourse$(this.route.snapshot.params['id']),
    { initialValue: null }
  );

  isLoading = computed(() => this.course() === null);
}
```

### Converting Signal to Observable

Use `toObservable()` when needed:

```typescript
import { toObservable } from '@angular/core/rxjs-interop';

export class SearchComponent {
  searchTerm = signal('');

  // Convert signal to observable for RxJS operators
  searchTerm$ = toObservable(this.searchTerm);

  results$ = this.searchTerm$.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap(term => this.searchService.search(term))
  );

  // Convert back to signal
  results = toSignal(this.results$, { initialValue: [] });
}
```

---

## Best Practices

### ✅ DO

1. **Use signals for component state**
   ```typescript
   count = signal(0);
   user = signal<User | null>(null);
   ```

2. **Use computed for derived values**
   ```typescript
   total = computed(() => this.price() * this.quantity());
   ```

3. **Update immutably for objects/arrays**
   ```typescript
   items.update(current => [...current, newItem]);
   ```

4. **Use readonly for encapsulation**
   ```typescript
   private _data = signal([]);
   readonly data = this._data.asReadonly();
   ```

### ❌ DON'T

1. **Don't forget () syntax**
   ```typescript
   // ❌ Wrong
   const value = mySignal;
   // ✅ Correct
   const value = mySignal();
   ```

2. **Don't mutate objects/arrays directly**
   ```typescript
   // ❌ Wrong
   this.items().push(newItem);
   // ✅ Correct
   this.items.update(current => [...current, newItem]);
   ```

3. **Don't use effects for computed values**
   ```typescript
   // ❌ Wrong
   total = signal(0);
   effect(() => this.total.set(this.price() * this.qty()));
   // ✅ Correct
   total = computed(() => this.price() * this.qty());
   ```

---

## Performance Optimization

1. **OnPush Change Detection**: Signals work perfectly with OnPush
2. **Batched Updates**: Multiple signal updates are batched automatically
3. **Fine-grained Updates**: Only components reading changed signals update
4. **No Zone.js Needed**: Signals work without Zone.js (future Angular)

---

## Common Pitfalls

### Pitfall 1: Forgetting to Call Signal

```typescript
// ❌ Won't work
@if (isLoading) {
  <p>Loading...</p>
}

// ✅ Correct
@if (isLoading()) {
  <p>Loading...</p>
}
```

### Pitfall 2: Direct Mutation

```typescript
// ❌ Won't trigger updates
this.items().push(newItem);

// ✅ Triggers updates
this.items.update(current => [...current, newItem]);
```

### Pitfall 3: Complex Effects

```typescript
// ❌ Too complex, hard to debug
effect(() => {
  const a = this.signalA();
  const b = this.signalB();
  const c = this.signalC();
  // 50 lines of logic...
});

// ✅ Split into multiple simple effects
effect(() => this.handleA(this.signalA()));
effect(() => this.handleB(this.signalB()));
effect(() => this.handleC(this.signalC()));
```

---

**See Also**:
- [computed-and-effects.md](computed-and-effects.md) - Deep dive into computed signals
- [signal-patterns.md](signal-patterns.md) - Common patterns and recipes
- [../examples/complete-components.md](../examples/complete-components.md) - Complete examples
