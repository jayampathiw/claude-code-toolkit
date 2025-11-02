# Cypress E2E Testing Patterns

End-to-end testing patterns for CompileForge using Cypress, covering user workflows, authentication, forms, and real-time features.

---

## Basic Setup

```typescript
// cypress/support/commands.ts
declare global {
  namespace Cypress {
    interface Chainable {
      login(email: string, password: string): Chainable<void>;
      logout(): Chainable<void>;
      dataCy(value: string): Chainable<JQuery<HTMLElement>>;
    }
  }
}

Cypress.Commands.add('login', (email: string, password: string) => {
  cy.visit('/login');
  cy.get('[data-cy=email-input]').type(email);
  cy.get('[data-cy=password-input]').type(password);
  cy.get('[data-cy=login-button]').click();
  cy.url().should('include', '/dashboard');
});

Cypress.Commands.add('logout', () => {
  cy.get('[data-cy=user-menu]').click();
  cy.get('[data-cy=logout-button]').click();
  cy.url().should('include', '/login');
});

Cypress.Commands.add('dataCy', (value: string) => {
  return cy.get(`[data-cy=${value}]`);
});
```

---

## Authentication Flows

```typescript
// cypress/e2e/auth.cy.ts
describe('Authentication', () => {
  beforeEach(() => {
    cy.visit('/');
  });

  describe('Login', () => {
    it('should login with valid credentials', () => {
      cy.login('student@example.com', 'password123');

      cy.url().should('include', '/dashboard');
      cy.dataCy('user-name').should('contain', 'John Doe');
    });

    it('should show error with invalid credentials', () => {
      cy.visit('/login');
      cy.dataCy('email-input').type('invalid@example.com');
      cy.dataCy('password-input').type('wrongpassword');
      cy.dataCy('login-button').click();

      cy.dataCy('error-message').should('contain', 'Invalid credentials');
      cy.url().should('include', '/login');
    });

    it('should redirect to original URL after login', () => {
      cy.visit('/courses/123');
      cy.url().should('include', '/login');

      cy.login('student@example.com', 'password123');

      cy.url().should('include', '/courses/123');
    });
  });

  describe('Sign Up', () => {
    it('should register new student', () => {
      cy.visit('/signup');
      cy.dataCy('email-input').type('newstudent@example.com');
      cy.dataCy('password-input').type('password123');
      cy.dataCy('confirm-password-input').type('password123');
      cy.dataCy('role-select').select('student');
      cy.dataCy('signup-button').click();

      cy.dataCy('success-message').should('contain', 'Check your email');
    });

    it('should validate password strength', () => {
      cy.visit('/signup');
      cy.dataCy('email-input').type('test@example.com');
      cy.dataCy('password-input').type('weak');

      cy.dataCy('password-error').should('contain', 'Password too weak');
      cy.dataCy('signup-button').should('be.disabled');
    });
  });

  describe('Logout', () => {
    it('should logout successfully', () => {
      cy.login('student@example.com', 'password123');
      cy.logout();

      cy.url().should('include', '/login');
    });

    it('should clear session after logout', () => {
      cy.login('student@example.com', 'password123');
      cy.logout();

      cy.visit('/dashboard');
      cy.url().should('include', '/login');
    });
  });
});
```

---

## Course Management

```typescript
// cypress/e2e/courses.cy.ts
describe('Course Management', () => {
  beforeEach(() => {
    cy.login('student@example.com', 'password123');
  });

  describe('Course Listing', () => {
    it('should display available courses', () => {
      cy.visit('/courses');

      cy.dataCy('course-card').should('have.length.greaterThan', 0);
      cy.dataCy('course-card').first().should('contain', 'Angular Basics');
    });

    it('should filter courses by category', () => {
      cy.visit('/courses');

      cy.dataCy('category-filter').select('Frontend');

      cy.dataCy('course-card').each($card => {
        cy.wrap($card).dataCy('course-category').should('contain', 'Frontend');
      });
    });

    it('should search courses', () => {
      cy.visit('/courses');

      cy.dataCy('search-input').type('angular');

      cy.dataCy('course-card').each($card => {
        cy.wrap($card)
          .dataCy('course-title')
          .invoke('text')
          .should('match', /angular/i);
      });
    });
  });

  describe('Course Enrollment', () => {
    it('should enroll in a course', () => {
      cy.visit('/courses');
      cy.dataCy('course-card').first().click();

      cy.dataCy('enroll-button').click();

      cy.dataCy('enrollment-status').should('contain', 'Enrolled');
      cy.dataCy('success-toast').should('contain', 'Successfully enrolled');
    });

    it('should handle full course error', () => {
      cy.intercept('POST', '/api/enrollments', {
        statusCode: 400,
        body: { error: 'Course is full' }
      }).as('enrollmentError');

      cy.visit('/courses/full-course-123');
      cy.dataCy('enroll-button').click();
      cy.wait('@enrollmentError');

      cy.dataCy('error-message').should('contain', 'Course is full');
    });

    it('should prevent duplicate enrollments', () => {
      cy.visit('/courses/enrolled-course-123');

      cy.dataCy('enroll-button')
        .should('contain', 'Enrolled')
        .should('be.disabled');
    });
  });

  describe('My Courses', () => {
    it('should display enrolled courses', () => {
      cy.visit('/dashboard');

      cy.dataCy('my-courses-section').should('exist');
      cy.dataCy('enrolled-course').should('have.length.greaterThan', 0);
    });

    it('should show course progress', () => {
      cy.visit('/dashboard');

      cy.dataCy('enrolled-course').first().within(() => {
        cy.dataCy('progress-bar').should('exist');
        cy.dataCy('progress-percentage').should('match', /\d+%/);
      });
    });
  });
});
```

---

## Assignment Submission

```typescript
// cypress/e2e/assignments.cy.ts
describe('Assignment Submission', () => {
  beforeEach(() => {
    cy.login('student@example.com', 'password123');
  });

  describe('View Assignments', () => {
    it('should display course assignments', () => {
      cy.visit('/courses/123/assignments');

      cy.dataCy('assignment-card').should('have.length.greaterThan', 0);
      cy.dataCy('assignment-title').first().should('be.visible');
      cy.dataCy('due-date').first().should('contain', 'Due:');
    });

    it('should show submission status', () => {
      cy.visit('/courses/123/assignments');

      cy.dataCy('assignment-card').each($card => {
        cy.wrap($card)
          .dataCy('submission-status')
          .should('match', /(Not Submitted|Submitted|Graded)/);
      });
    });
  });

  describe('Submit Assignment', () => {
    it('should submit text assignment', () => {
      cy.visit('/assignments/456');

      cy.dataCy('submission-text').type('My assignment solution');
      cy.dataCy('submit-button').click();

      cy.dataCy('success-message').should('contain', 'Submitted successfully');
      cy.dataCy('submission-status').should('contain', 'Submitted');
    });

    it('should upload file', () => {
      cy.visit('/assignments/456');

      cy.dataCy('file-input').selectFile('cypress/fixtures/assignment.pdf');
      cy.dataCy('file-name').should('contain', 'assignment.pdf');

      cy.dataCy('submit-button').click();

      cy.dataCy('success-message').should('contain', 'Submitted successfully');
    });

    it('should validate required fields', () => {
      cy.visit('/assignments/456');

      cy.dataCy('submit-button').click();

      cy.dataCy('error-message').should('contain', 'Please provide a submission');
      cy.dataCy('submission-status').should('not.contain', 'Submitted');
    });

    it('should prevent submission after deadline', () => {
      cy.visit('/assignments/past-due-789');

      cy.dataCy('submit-button').should('be.disabled');
      cy.dataCy('deadline-message').should('contain', 'Past due date');
    });
  });

  describe('View Grades', () => {
    it('should display grade when available', () => {
      cy.visit('/assignments/graded-123');

      cy.dataCy('grade-score').should('contain', '95');
      cy.dataCy('grade-feedback').should('be.visible');
    });
  });
});
```

---

## Instructor Grading

```typescript
// cypress/e2e/grading.cy.ts
describe('Instructor Grading', () => {
  beforeEach(() => {
    cy.login('instructor@example.com', 'password123');
  });

  describe('Grading Dashboard', () => {
    it('should display pending submissions', () => {
      cy.visit('/grading');

      cy.dataCy('pending-submissions').should('exist');
      cy.dataCy('submission-card').should('have.length.greaterThan', 0);
    });

    it('should grade submission', () => {
      cy.visit('/grading');

      cy.dataCy('submission-card').first().within(() => {
        cy.dataCy('grade-button').click();
      });

      cy.dataCy('score-input').type('95');
      cy.dataCy('feedback-input').type('Excellent work!');
      cy.dataCy('submit-grade-button').click();

      cy.dataCy('success-toast').should('contain', 'Grade submitted');
    });

    it('should validate score range', () => {
      cy.visit('/grading');

      cy.dataCy('submission-card').first().dataCy('grade-button').click();
      cy.dataCy('score-input').type('150'); // Invalid: >100

      cy.dataCy('score-error').should('contain', 'Score must be between 0 and 100');
      cy.dataCy('submit-grade-button').should('be.disabled');
    });
  });

  describe('Real-time Updates', () => {
    it('should show new submissions in real-time', () => {
      cy.visit('/grading');

      // Simulate new submission via API
      cy.intercept('POST', '/api/submissions', {
        statusCode: 201,
        body: { id: 'new-123', status: 'submitted' }
      });

      // Trigger Supabase real-time event (mock)
      cy.window().then(win => {
        (win as any).supabaseClient._channel.trigger('INSERT', {
          new: { id: 'new-123', student_name: 'Jane Doe' }
        });
      });

      cy.dataCy('submission-card').should('contain', 'Jane Doe');
      cy.dataCy('new-badge').should('be.visible');
    });
  });
});
```

---

## Intercepting API Calls

```typescript
describe('API Mocking', () => {
  it('should mock successful API response', () => {
    cy.intercept('GET', '/api/courses', {
      statusCode: 200,
      body: {
        data: [
          { id: '1', title: 'Test Course' }
        ]
      }
    }).as('getCourses');

    cy.visit('/courses');
    cy.wait('@getCourses');

    cy.dataCy('course-card').should('have.length', 1);
  });

  it('should mock API error', () => {
    cy.intercept('GET', '/api/courses', {
      statusCode: 500,
      body: { error: 'Server error' }
    }).as('getCoursesError');

    cy.visit('/courses');
    cy.wait('@getCoursesError');

    cy.dataCy('error-message').should('contain', 'Failed to load courses');
  });

  it('should test slow network', () => {
    cy.intercept('GET', '/api/courses', req => {
      req.reply({
        statusCode: 200,
        body: { data: [] },
        delay: 3000 // 3 second delay
      });
    }).as('slowCourses');

    cy.visit('/courses');

    // Should show loading state
    cy.dataCy('loading-spinner').should('be.visible');

    cy.wait('@slowCourses');

    cy.dataCy('loading-spinner').should('not.exist');
  });
});
```

---

## Visual Testing

```typescript
describe('Visual Regression', () => {
  it('should match course list snapshot', () => {
    cy.login('student@example.com', 'password123');
    cy.visit('/courses');

    cy.dataCy('course-list').screenshot('course-list');
    // Compare with baseline in CI
  });

  it('should match mobile view', () => {
    cy.viewport('iphone-x');
    cy.visit('/courses');

    cy.dataCy('mobile-menu').should('be.visible');
    cy.screenshot('mobile-courses');
  });
});
```

---

## Accessibility Testing

```typescript
describe('Accessibility', () => {
  beforeEach(() => {
    cy.injectAxe();
  });

  it('should have no accessibility violations', () => {
    cy.visit('/courses');
    cy.checkA11y();
  });

  it('should be keyboard navigable', () => {
    cy.visit('/courses');

    cy.dataCy('course-card').first().focus();
    cy.focused().type('{enter}');

    cy.url().should('include', '/courses/');
  });
});
```

---

## Key Points

### Setup
- ✅ Use custom commands for common actions
- ✅ Use data-cy attributes for selectors
- ✅ Set up test data in beforeEach
- ✅ Clean up after tests

### Best Practices
- ✅ Test user workflows, not implementation
- ✅ Use cy.intercept() to mock APIs
- ✅ Wait for API calls with cy.wait()
- ✅ Test error scenarios
- ❌ Don't use brittle selectors (classes, IDs)
- ❌ Don't test third-party code

### Performance
- ✅ Use beforeEach for common setup
- ✅ Limit network waits
- ✅ Run critical tests first
- ❌ Don't create slow tests
