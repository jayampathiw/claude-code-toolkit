# Angular Component Testing Patterns

Complete testing patterns for Angular 18+ components using signals, new control flow syntax (@if/@for), OnPush change detection, and standalone components.

---

## Basic Component Test Setup

```typescript
// course-list.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { CourseListComponent } from './course-list.component';
import { CourseService } from './course.service';
import { NoopAnimationsModule } from '@angular/platform-browser/animations';

describe('CourseListComponent', () => {
  let component: CourseListComponent;
  let fixture: ComponentFixture<CourseListComponent>;
  let mockCourseService: jest.Mocked<CourseService>;

  beforeEach(async () => {
    // Create mock service
    mockCourseService = {
      courses: jest.fn().mockReturnValue([]),
      loading: jest.fn().mockReturnValue(false),
      loadCourses: jest.fn().mockResolvedValue(undefined)
    } as any;

    await TestBed.configureTestingModule({
      imports: [
        CourseListComponent, // Standalone component
        NoopAnimationsModule
      ],
      providers: [
        { provide: CourseService, useValue: mockCourseService }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CourseListComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

---

## Testing Signals

### Basic Signal Operations

```typescript
describe('Signal mutations', () => {
  it('should set signal value', () => {
    component.searchTerm.set('angular');
    expect(component.searchTerm()).toBe('angular');
  });

  it('should update signal value', () => {
    component.courses.set([{ id: '1', title: 'Course 1' }]);

    component.courses.update(courses => [
      ...courses,
      { id: '2', title: 'Course 2' }
    ]);

    expect(component.courses().length).toBe(2);
  });

  it('should handle signal with complex objects', () => {
    const course = {
      id: '1',
      title: 'Angular Basics',
      instructor: { name: 'John Doe' },
      students: []
    };

    component.selectedCourse.set(course);

    expect(component.selectedCourse()).toEqual(course);
    expect(component.selectedCourse()?.instructor.name).toBe('John Doe');
  });
});
```

### Testing Computed Signals

```typescript
describe('Computed signals', () => {
  it('should calculate derived values', () => {
    component.courses.set([
      { id: '1', enrollments: 100 },
      { id: '2', enrollments: 150 }
    ]);

    expect(component.totalEnrollments()).toBe(250);
  });

  it('should recalculate when dependencies change', () => {
    component.courses.set([{ id: '1', enrollments: 100 }]);
    expect(component.totalEnrollments()).toBe(100);

    component.courses.update(c => [...c, { id: '2', enrollments: 50 }]);
    expect(component.totalEnrollments()).toBe(150);
  });

  it('should filter based on search term', () => {
    component.courses.set([
      { id: '1', title: 'Angular Basics', category: 'Frontend' },
      { id: '2', title: 'TypeScript Deep Dive', category: 'Language' },
      { id: '3', title: 'Angular Advanced', category: 'Frontend' }
    ]);

    component.searchTerm.set('angular');

    const filtered = component.filteredCourses();
    expect(filtered.length).toBe(2);
    expect(filtered.every(c => c.title.toLowerCase().includes('angular'))).toBe(true);
  });

  it('should handle empty computed results', () => {
    component.courses.set([]);
    expect(component.totalEnrollments()).toBe(0);
  });
});
```

---

## Testing Control Flow Syntax

### @if Directive

```typescript
describe('@if control flow', () => {
  it('should show loading state', () => {
    component.loading.set(true);
    fixture.detectChanges();

    const loadingElement = fixture.nativeElement.querySelector('.loading');
    expect(loadingElement).toBeTruthy();
    expect(loadingElement.textContent).toContain('Loading');
  });

  it('should show content when loaded', () => {
    component.loading.set(false);
    component.courses.set([{ id: '1', title: 'Test' }]);
    fixture.detectChanges();

    const contentElement = fixture.nativeElement.querySelector('.content');
    expect(contentElement).toBeTruthy();
  });

  it('should toggle between states', () => {
    // Initially loading
    component.loading.set(true);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.loading')).toBeTruthy();

    // Load complete
    component.loading.set(false);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.loading')).toBeFalsy();
    expect(fixture.nativeElement.querySelector('.content')).toBeTruthy();
  });
});
```

### @for Directive

```typescript
describe('@for control flow', () => {
  it('should render list items', () => {
    component.courses.set([
      { id: '1', title: 'Course 1' },
      { id: '2', title: 'Course 2' },
      { id: '3', title: 'Course 3' }
    ]);
    fixture.detectChanges();

    const courseCards = fixture.nativeElement.querySelectorAll('.course-card');
    expect(courseCards.length).toBe(3);
  });

  it('should track items by id', () => {
    component.courses.set([
      { id: '1', title: 'Course 1' },
      { id: '2', title: 'Course 2' }
    ]);
    fixture.detectChanges();

    const firstCard = fixture.nativeElement.querySelector('.course-card');
    const firstCardTitle = firstCard.querySelector('.title').textContent;

    // Update courses but keep IDs
    component.courses.set([
      { id: '1', title: 'Updated Course 1' },
      { id: '2', title: 'Course 2' }
    ]);
    fixture.detectChanges();

    // First card should be same DOM element (tracked by ID)
    const updatedFirstCard = fixture.nativeElement.querySelector('.course-card');
    expect(updatedFirstCard).toBe(firstCard);
    expect(updatedFirstCard.querySelector('.title').textContent).toBe('Updated Course 1');
  });

  it('should handle dynamic list updates', () => {
    component.courses.set([{ id: '1', title: 'Course 1' }]);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelectorAll('.course-card').length).toBe(1);

    // Add course
    component.courses.update(c => [...c, { id: '2', title: 'Course 2' }]);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelectorAll('.course-card').length).toBe(2);

    // Remove course
    component.courses.set([{ id: '2', title: 'Course 2' }]);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelectorAll('.course-card').length).toBe(1);
  });
});
```

### @empty Directive

```typescript
describe('@empty control flow', () => {
  it('should show empty state when no items', () => {
    component.courses.set([]);
    fixture.detectChanges();

    const emptyState = fixture.nativeElement.querySelector('.empty-state');
    expect(emptyState).toBeTruthy();
    expect(emptyState.textContent).toContain('No courses available');
  });

  it('should hide empty state when items exist', () => {
    component.courses.set([{ id: '1', title: 'Course 1' }]);
    fixture.detectChanges();

    const emptyState = fixture.nativeElement.querySelector('.empty-state');
    expect(emptyState).toBeFalsy();
  });

  it('should toggle between content and empty state', () => {
    // Start with courses
    component.courses.set([{ id: '1', title: 'Course 1' }]);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.course-card')).toBeTruthy();
    expect(fixture.nativeElement.querySelector('.empty-state')).toBeFalsy();

    // Clear courses
    component.courses.set([]);
    fixture.detectChanges();
    expect(fixture.nativeElement.querySelector('.course-card')).toBeFalsy();
    expect(fixture.nativeElement.querySelector('.empty-state')).toBeTruthy();
  });
});
```

---

## Testing User Interactions

### Click Events

```typescript
describe('User interactions', () => {
  it('should handle button click', () => {
    jest.spyOn(component, 'enrollInCourse');

    const button = fixture.nativeElement.querySelector('[data-cy=enroll-button]');
    button.click();

    expect(component.enrollInCourse).toHaveBeenCalled();
  });

  it('should update state on click', () => {
    component.selectedCourse.set(null);

    const courseCard = fixture.nativeElement.querySelector('.course-card');
    courseCard.click();

    expect(component.selectedCourse()).toBeTruthy();
  });

  it('should disable button when loading', () => {
    component.loading.set(true);
    fixture.detectChanges();

    const button = fixture.nativeElement.querySelector('[data-cy=submit-button]');
    expect(button.disabled).toBe(true);
  });
});
```

### Input Changes

```typescript
describe('Input changes', () => {
  it('should update search term on input', () => {
    const input = fixture.nativeElement.querySelector('[data-cy=search-input]');

    input.value = 'angular';
    input.dispatchEvent(new Event('input'));
    fixture.detectChanges();

    expect(component.searchTerm()).toBe('angular');
  });

  it('should debounce search input', fakeAsync(() => {
    const input = fixture.nativeElement.querySelector('[data-cy=search-input]');

    input.value = 'test';
    input.dispatchEvent(new Event('input'));

    // Should not trigger immediately
    expect(mockCourseService.searchCourses).not.toHaveBeenCalled();

    // After debounce time (e.g., 300ms)
    tick(300);

    expect(mockCourseService.searchCourses).toHaveBeenCalledWith('test');
  }));
});
```

---

## Testing with Material Components

```typescript
import { HarnessLoader } from '@angular/cdk/testing';
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';
import { MatButtonHarness } from '@angular/material/button/testing';
import { MatInputHarness } from '@angular/material/input/testing';

describe('Material components', () => {
  let loader: HarnessLoader;

  beforeEach(() => {
    loader = TestbedHarnessEnvironment.loader(fixture);
  });

  it('should interact with Material button', async () => {
    const button = await loader.getHarness(MatButtonHarness.with({ text: 'Enroll' }));

    expect(await button.isDisabled()).toBe(false);

    await button.click();

    expect(component.enrollInCourse).toHaveBeenCalled();
  });

  it('should get input value from Material input', async () => {
    const input = await loader.getHarness(MatInputHarness);

    await input.setValue('test search');

    expect(await input.getValue()).toBe('test search');
    expect(component.searchTerm()).toBe('test search');
  });
});
```

---

## Testing Async Operations

```typescript
describe('Async operations', () => {
  it('should load courses on init', async () => {
    mockCourseService.loadCourses.mockResolvedValue([
      { id: '1', title: 'Course 1' }
    ]);

    await component.ngOnInit();

    expect(mockCourseService.loadCourses).toHaveBeenCalled();
    expect(component.courses().length).toBe(1);
  });

  it('should handle loading state', fakeAsync(() => {
    component.loading.set(false);

    component.loadData();

    expect(component.loading()).toBe(true);

    tick();

    expect(component.loading()).toBe(false);
  }));

  it('should handle errors', async () => {
    const error = new Error('Failed to load');
    mockCourseService.loadCourses.mockRejectedValue(error);

    await component.loadCourses();

    expect(component.error()).toBe('Failed to load');
    expect(component.loading()).toBe(false);
  });
});
```

---

## OnPush Change Detection

```typescript
describe('OnPush change detection', () => {
  it('should detect signal changes', () => {
    component.courses.set([{ id: '1', title: 'Test' }]);
    fixture.detectChanges();

    const courseCard = fixture.nativeElement.querySelector('.course-card');
    expect(courseCard).toBeTruthy();
  });

  it('should not detect object mutation', () => {
    const courses = [{ id: '1', title: 'Test' }];
    component.courses.set(courses);
    fixture.detectChanges();

    // Mutate (won't trigger OnPush)
    courses[0].title = 'Updated';
    fixture.detectChanges();

    // DOM not updated
    const title = fixture.nativeElement.querySelector('.title').textContent;
    expect(title).toBe('Test');
  });

  it('should detect with immutable update', () => {
    const courses = [{ id: '1', title: 'Test' }];
    component.courses.set(courses);
    fixture.detectChanges();

    // Immutable update (triggers OnPush)
    component.courses.set([{ id: '1', title: 'Updated' }]);
    fixture.detectChanges();

    // DOM updated
    const title = fixture.nativeElement.querySelector('.title').textContent;
    expect(title).toBe('Updated');
  });
});
```

---

## Key Points

### Setup
- ✅ Import standalone components
- ✅ Use NoopAnimationsModule for tests
- ✅ Mock injected services
- ✅ Call detectChanges() after state changes

### Signal Testing
- ✅ Test signal read with `signal()`
- ✅ Test signal write with `signal.set()`
- ✅ Test computed recalculation
- ✅ Test signal effects

### Control Flow
- ✅ Test @if shows/hides elements
- ✅ Test @for renders correct count
- ✅ Test @empty shows when needed
- ✅ Use querySelector to check DOM

### Best Practices
- ✅ Test behavior, not implementation
- ✅ Use data-cy attributes for selectors
- ✅ Keep tests focused and simple
- ❌ Don't test Angular framework code
