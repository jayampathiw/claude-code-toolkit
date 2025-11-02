---
name: testing-generation
description: |
  Comprehensive testing for CompileForge: Angular 18+ unit tests (signals, @if/@for),
  NestJS service tests, Supabase mocks, Cypress E2E, and coverage reporting. Includes
  testing patterns for components, services, forms, real-time features, and authentication.
  Targets >90% service coverage, >80% component coverage. Triggers on: "write tests",
  "test coverage", "unit test", "E2E test", "testing".
---

# Testing Generation Skill

## Purpose

Generate comprehensive, maintainable tests for CompileForge using Jest (unit/integration) and Cypress (E2E). Covers Angular 18+ patterns (signals, control flow), NestJS services, Supabase integration, and real-time features with >90% coverage for critical code.

## When to Use

This Skill activates when:
- Writing tests for new components or services
- Need to mock Supabase client
- Creating E2E test scenarios
- User mentions: "test", "spec", "coverage", "E2E", "Cypress"
- Improving test coverage
- Debugging failing tests
- Setting up CI/CD testing

## Prerequisites

- Jest configured for Angular + NestJS
- Cypress installed for E2E tests
- Understanding of testing patterns
- Access to CompileForge codebase

---

## Quick Reference

### Test Types

| Type | Framework | Target Coverage | Files |
|------|-----------|-----------------|-------|
| **Unit Tests** | Jest | >90% services | `*.spec.ts` |
| **Component Tests** | Jest | >80% components | `*.component.spec.ts` |
| **E2E Tests** | Cypress | Critical flows | `*.cy.ts` |
| **Integration Tests** | Jest | API endpoints | `*.integration.spec.ts` |

**Full Templates**: [unit-testing/component-testing.md](unit-testing/component-testing.md)

### Testing Angular 18+ Features

| Feature | Test Pattern | Example |
|---------|--------------|---------|
| **Signals** | Direct access | `component.signal()` |
| **Computed** | Test reactivity | `expect(computed()).toBe(value)` |
| **@if/@for** | Check DOM | `fixture.nativeElement.querySelector()` |
| **inject()** | Mock providers | `TestBed.configureTestingModule({ providers })` |

**Full Patterns**: [unit-testing/component-testing.md](unit-testing/component-testing.md)

### Supabase Mocking

```typescript
const supabaseMock = {
  from: jest.fn().mockReturnThis(),
  select: jest.fn().mockReturnThis(),
  eq: jest.fn().mockReturnThis(),
  single: jest.fn().mockResolvedValue({ data: mockData, error: null })
};
```

**Full Mocks**: [mocking/supabase-mocks.md](mocking/supabase-mocks.md)

---

## Core Patterns

### Pattern 1: Testing Angular Components with Signals

**When**: Testing Angular 18+ components

**Component Test Template**:
```typescript
// course-list.component.spec.ts
import { TestBed } from '@angular/core/testing';
import { CourseListComponent } from './course-list.component';
import { CourseService } from './course.service';

describe('CourseListComponent', () => {
  let component: CourseListComponent;
  let fixture: ComponentFixture<CourseListComponent>;
  let mockCourseService: jest.Mocked<CourseService>;

  beforeEach(() => {
    // Create mock service
    mockCourseService = {
      courses: jest.fn().mockReturnValue([]),
      loading: jest.fn().mockReturnValue(false),
      loadCourses: jest.fn()
    } as any;

    TestBed.configureTestingModule({
      imports: [CourseListComponent], // Standalone component
      providers: [
        { provide: CourseService, useValue: mockCourseService }
      ]
    });

    fixture = TestBed.createComponent(CourseListComponent);
    component = fixture.componentInstance;
  });

  describe('Signal mutations', () => {
    it('should update search term signal', () => {
      component.searchTerm.set('angular');
      expect(component.searchTerm()).toBe('angular');
    });

    it('should filter courses based on search', () => {
      component.courses.set([
        { id: '1', title: 'Angular Basics', category: 'Frontend' },
        { id: '2', title: 'TypeScript Deep Dive', category: 'Language' }
      ]);

      component.searchTerm.set('angular');

      expect(component.filteredCourses()).toEqual([
        { id: '1', title: 'Angular Basics', category: 'Frontend' }
      ]);
    });
  });

  describe('Computed signals', () => {
    it('should recalculate when dependencies change', () => {
      component.courses.set([
        { id: '1', enrollments: 100 },
        { id: '2', enrollments: 150 }
      ]);

      expect(component.totalEnrollments()).toBe(250);

      component.courses.update(c => [...c, { id: '3', enrollments: 50 }]);
      expect(component.totalEnrollments()).toBe(300);
    });
  });

  describe('@if/@for control flow', () => {
    it('should render courses with @for', () => {
      component.courses.set([
        { id: '1', title: 'Course 1' },
        { id: '2', title: 'Course 2' }
      ]);
      fixture.detectChanges();

      const courseCards = fixture.nativeElement.querySelectorAll('.course-card');
      expect(courseCards.length).toBe(2);
    });

    it('should show empty state with @empty', () => {
      component.courses.set([]);
      fixture.detectChanges();

      const emptyState = fixture.nativeElement.querySelector('.empty-state');
      expect(emptyState).toBeTruthy();
      expect(emptyState.textContent).toContain('No courses');
    });

    it('should show loading with @if', () => {
      component.loading.set(true);
      fixture.detectChanges();

      expect(fixture.nativeElement.textContent).toContain('Loading');
    });
  });
});
```

**Full Template**: [unit-testing/component-testing.md](unit-testing/component-testing.md)

---

### Pattern 2: Testing Services with Supabase

**When**: Testing data services

**Service Test Template**:
```typescript
// course.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { CourseService } from './course.service';
import { SupabaseService } from '../core/supabase.service';

describe('CourseService', () => {
  let service: CourseService;
  let supabaseMock: any;

  beforeEach(() => {
    // Mock Supabase client
    supabaseMock = {
      from: jest.fn().mockReturnThis(),
      select: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      order: jest.fn().mockReturnThis(),
      insert: jest.fn().mockReturnThis(),
      update: jest.fn().mockReturnThis(),
      delete: jest.fn().mockReturnThis(),
      single: jest.fn()
    };

    TestBed.configureTestingModule({
      providers: [
        CourseService,
        { provide: SupabaseService, useValue: supabaseMock }
      ]
    });

    service = TestBed.inject(CourseService);
  });

  describe('getPublishedCourses', () => {
    it('should fetch published courses', async () => {
      const mockCourses = [
        { id: '1', title: 'Angular Basics', status: 'published' }
      ];

      supabaseMock.single.mockResolvedValue({ data: mockCourses, error: null });

      const result = await service.getPublishedCourses();

      expect(supabaseMock.from).toHaveBeenCalledWith('courses');
      expect(supabaseMock.eq).toHaveBeenCalledWith('status', 'published');
      expect(result).toEqual(mockCourses);
    });

    it('should handle database errors', async () => {
      const mockError = new Error('Connection failed');
      supabaseMock.single.mockResolvedValue({ data: null, error: mockError });

      await expect(service.getPublishedCourses()).rejects.toThrow('Connection failed');
    });

    it('should update signal after fetch', async () => {
      const mockCourses = [{ id: '1', title: 'Test' }];
      supabaseMock.single.mockResolvedValue({ data: mockCourses, error: null });

      await service.getPublishedCourses();

      expect(service.courses()).toEqual(mockCourses);
    });
  });

  describe('createCourse', () => {
    it('should create course with valid data', async () => {
      const newCourse = {
        title: 'New Course',
        description: 'Test',
        instructor_id: 'user-123'
      };

      supabaseMock.single.mockResolvedValue({
        data: { id: '1', ...newCourse },
        error: null
      });

      const result = await service.createCourse(newCourse);

      expect(supabaseMock.insert).toHaveBeenCalledWith(newCourse);
      expect(result).toHaveProperty('id');
    });
  });
});
```

**Full Template**: [unit-testing/service-testing.md](unit-testing/service-testing.md)

---

### Pattern 3: E2E Testing with Cypress

**When**: Testing complete user workflows

**Cypress Test Template**:
```typescript
// cypress/e2e/course-enrollment.cy.ts
describe('Course Enrollment Flow', () => {
  beforeEach(() => {
    // Login before each test
    cy.visit('/login');
    cy.get('[data-cy=email-input]').type('student@example.com');
    cy.get('[data-cy=password-input]').type('password123');
    cy.get('[data-cy=login-button]').click();
    cy.url().should('include', '/dashboard');
  });

  it('should complete full enrollment flow', () => {
    // Browse courses
    cy.visit('/courses');
    cy.get('[data-cy=course-card]').should('have.length.greaterThan', 0);

    // Click on first course
    cy.get('[data-cy=course-card]').first().click();

    // Verify course details
    cy.url().should('include', '/courses/');
    cy.get('[data-cy=course-title]').should('exist');
    cy.get('[data-cy=course-description]').should('exist');

    // Enroll in course
    cy.get('[data-cy=enroll-button]').click();

    // Verify enrollment success
    cy.get('[data-cy=enrollment-status]').should('contain', 'Enrolled');

    // Check "My Courses"
    cy.visit('/dashboard');
    cy.get('[data-cy=my-courses]').should('contain', 'Angular Basics');
  });

  it('should handle enrollment errors gracefully', () => {
    // Intercept API call
    cy.intercept('POST', '/api/enrollments', {
      statusCode: 400,
      body: { error: 'Course is full' }
    }).as('enrollmentError');

    cy.visit('/courses/full-course-123');
    cy.get('[data-cy=enroll-button]').click();
    cy.wait('@enrollmentError');

    // Verify error message
    cy.get('[data-cy=error-message]').should('contain', 'Course is full');
  });

  it('should prevent duplicate enrollments', () => {
    cy.visit('/courses/already-enrolled-123');

    // Button should show "Enrolled" and be disabled
    cy.get('[data-cy=enroll-button]')
      .should('contain', 'Enrolled')
      .should('be.disabled');
  });
});
```

**Full Patterns**: [e2e-testing/cypress-patterns.md](e2e-testing/cypress-patterns.md)

---

### Pattern 4: Form Testing

**When**: Testing reactive forms

**Form Test Template**:
```typescript
describe('CourseFormComponent', () => {
  let component: CourseFormComponent;
  let fixture: ComponentFixture<CourseFormComponent>;

  beforeEach(() => {
    fixture = TestBed.createComponent(CourseFormComponent);
    component = fixture.componentInstance;
  });

  describe('Form validation', () => {
    it('should be invalid when empty', () => {
      expect(component.form.valid).toBe(false);
    });

    it('should validate required fields', () => {
      const form = component.form;

      form.patchValue({
        title: 'Angular Basics',
        description: 'Learn Angular',
        credits: 3
      });

      expect(form.valid).toBe(true);
    });

    it('should validate field constraints', () => {
      const creditsControl = component.form.get('credits');

      // Negative credits invalid
      creditsControl?.setValue(-1);
      expect(creditsControl?.hasError('min')).toBe(true);

      // Valid credits
      creditsControl?.setValue(3);
      expect(creditsControl?.valid).toBe(true);
    });
  });

  describe('Error display', () => {
    it('should show validation errors when touched', () => {
      const titleControl = component.form.get('title');
      titleControl?.markAsTouched();
      fixture.detectChanges();

      const errorElement = fixture.nativeElement.querySelector('.title-error');
      expect(errorElement).toBeTruthy();
      expect(errorElement.textContent).toContain('Title is required');
    });
  });

  describe('Form submission', () => {
    it('should call service on valid submit', async () => {
      const mockService = TestBed.inject(CourseService);
      jest.spyOn(mockService, 'createCourse');

      component.form.patchValue({
        title: 'Test Course',
        description: 'Description',
        credits: 3
      });

      await component.onSubmit();

      expect(mockService.createCourse).toHaveBeenCalledWith(
        expect.objectContaining({ title: 'Test Course' })
      );
    });

    it('should not submit invalid form', async () => {
      const mockService = TestBed.inject(CourseService);
      jest.spyOn(mockService, 'createCourse');

      await component.onSubmit();

      expect(mockService.createCourse).not.toHaveBeenCalled();
    });
  });
});
```

---

### Pattern 5: Testing Real-time Features

**When**: Testing Supabase real-time subscriptions

**Real-time Test Template**:
```typescript
describe('GradingService Real-time', () => {
  let service: GradingService;
  let mockChannel: any;

  beforeEach(() => {
    mockChannel = {
      on: jest.fn().mockReturnThis(),
      subscribe: jest.fn(),
      unsubscribe: jest.fn()
    };

    const supabaseMock = {
      channel: jest.fn().mockReturnValue(mockChannel)
    };

    TestBed.configureTestingModule({
      providers: [
        GradingService,
        { provide: SupabaseService, useValue: supabaseMock }
      ]
    });

    service = TestBed.inject(GradingService);
  });

  it('should subscribe to grade updates', () => {
    service.subscribeToGrades();

    expect(mockChannel.on).toHaveBeenCalledWith(
      'postgres_changes',
      expect.objectContaining({ event: 'INSERT' }),
      expect.any(Function)
    );
    expect(mockChannel.subscribe).toHaveBeenCalled();
  });

  it('should handle INSERT events', () => {
    const callback = mockChannel.on.mock.calls.find(
      call => call[1].event === 'INSERT'
    )[2];

    const newGrade = { id: '1', score: 95, feedback: 'Great!' };
    callback({ new: newGrade });

    expect(service.grades()).toContainEqual(newGrade);
  });

  it('should unsubscribe on destroy', () => {
    service.subscribeToGrades();
    service.ngOnDestroy();

    expect(mockChannel.unsubscribe).toHaveBeenCalled();
  });
});
```

---

### Pattern 6: Coverage & CI Integration

**When**: Setting up coverage reports

**Jest Configuration**:
```typescript
// jest.config.ts
export default {
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 90,
      lines: 90,
      statements: 90
    }
  },
  coveragePathIgnorePatterns: [
    '/node_modules/',
    '.spec.ts',
    '.module.ts'
  ],
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/**/*.spec.ts',
    '!src/**/*.module.ts',
    '!src/main.ts'
  ]
};
```

**Run Coverage**:
```bash
# Run tests with coverage
pnpm test --coverage

# View coverage report
open coverage/lcov-report/index.html

# CI: Fail if below threshold
pnpm test --coverage --ci
```

---

## Decision Trees

### Which Test Type to Use?

```
What are you testing?
├─ UI behavior → Component test (Jest)
├─ Business logic → Service test (Jest)
├─ Data fetching → Service test with Supabase mock
├─ User workflow → E2E test (Cypress)
├─ Form validation → Component test
└─ Real-time updates → Service test with channel mock
```

### Mock Strategy

```
What to mock?
├─ External APIs → Always mock (HTTP, Supabase)
├─ Services → Mock in component tests
├─ Components → Don't mock (use real ones)
├─ Pipes → Don't mock (lightweight)
└─ Router → Mock for navigation tests
```

---

## Validation Checklist

After writing tests:

### Coverage
- [ ] Services have >90% coverage
- [ ] Components have >80% coverage
- [ ] Critical paths have E2E tests
- [ ] Edge cases tested

### Quality
- [ ] Tests are isolated (no side effects)
- [ ] Mock data is realistic
- [ ] Tests have clear descriptions
- [ ] Setup/teardown properly handled

### CI/CD
- [ ] Tests pass locally
- [ ] Tests pass in CI
- [ ] Coverage thresholds met
- [ ] No flaky tests

---

## Common Issues & Solutions

### Issue 1: "Cannot read property of undefined"

**Problem**: Accessing signal before initialization

**Solution**:
```typescript
// ❌ Wrong
it('should have courses', () => {
  expect(component.courses()).toBeDefined();
});

// ✅ Correct
it('should initialize courses signal', () => {
  component.ngOnInit();
  expect(component.courses()).toBeDefined();
});
```

---

### Issue 2: "Timeout exceeded"

**Problem**: Async operation not resolved

**Solution**:
```typescript
// ❌ Wrong
it('should load courses', () => {
  component.loadCourses(); // Async!
  expect(component.courses().length).toBeGreaterThan(0);
});

// ✅ Correct
it('should load courses', async () => {
  await component.loadCourses();
  expect(component.courses().length).toBeGreaterThan(0);
});
```

---

### Issue 3: "Fixture.detectChanges() not triggering @if"

**Problem**: OnPush change detection

**Solution**:
```typescript
// ✅ Correct approach
it('should show content when loaded', () => {
  component.loading.set(false);
  component.courses.set([{ id: '1', title: 'Test' }]);
  fixture.detectChanges(); // Trigger change detection

  const content = fixture.nativeElement.querySelector('.content');
  expect(content).toBeTruthy();
});
```

---

## Integration with Other Skills

### With compileforge-code-generation (Skill 3)
- Generate tests alongside components
- Test templates match code templates
- Consistent patterns

### With supabase-integration (Skill 9)
- Mock Supabase client in tests
- Test RLS policies work correctly
- Test real-time subscriptions

### With security-validation (Skill 4)
- Test auth guards work
- Test input validation
- Test error handling

---

## Tips & Best Practices

### Test Writing
✅ Write tests alongside code (TDD)
✅ Test behavior, not implementation
✅ Use descriptive test names
✅ Keep tests simple and focused
❌ Don't test framework code
❌ Don't duplicate tests
❌ Don't skip edge cases

### Mocking
✅ Mock external dependencies
✅ Use realistic mock data
✅ Reset mocks between tests
❌ Don't mock everything
❌ Don't use real APIs in tests

### Coverage
✅ Aim for >90% on services
✅ Focus on critical code paths
✅ Track coverage in CI
❌ Don't chase 100% coverage
❌ Don't test trivial code

---

## Additional Resources

### Testing Guides
- [Component Testing](unit-testing/component-testing.md) - Angular 18+ patterns
- [Service Testing](unit-testing/service-testing.md) - Services with mocks
- [Cypress E2E](e2e-testing/cypress-patterns.md) - E2E testing patterns

### Mocking
- [Supabase Mocks](mocking/supabase-mocks.md) - Complete mock patterns

### Examples
- [Test Suites](examples/test-suites.md) - Complete test examples

### External Resources
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [Cypress Documentation](https://docs.cypress.io/)
- [Testing Research](../../docs/skills-research-results/05-testing-generation-results.md)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: compileforge-code-generation, supabase-integration, security-validation
