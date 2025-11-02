# Complete Test Suite Examples

Full test suites demonstrating comprehensive testing for CompileForge features, combining unit tests, integration tests, and E2E tests.

---

## Example 1: Course Enrollment Feature

Complete test coverage for the course enrollment feature.

### Component Test

```typescript
// course-detail.component.spec.ts
import { TestBed, ComponentFixture } from '@angular/core/testing';
import { CourseDetailComponent } from './course-detail.component';
import { CourseService } from './course.service';
import { EnrollmentService } from './enrollment.service';
import { ActivatedRoute } from '@angular/router';
import { of, throwError } from 'rxjs';

describe('CourseDetailComponent', () => {
  let component: CourseDetailComponent;
  let fixture: ComponentFixture<CourseDetailComponent>;
  let mockCourseService: jest.Mocked<CourseService>;
  let mockEnrollmentService: jest.Mocked<EnrollmentService>;

  beforeEach(async () => {
    mockCourseService = {
      getCourseDetails: jest.fn()
    } as any;

    mockEnrollmentService = {
      enrollInCourse: jest.fn(),
      isEnrolled: jest.fn()
    } as any;

    await TestBed.configureTestingModule({
      imports: [CourseDetailComponent],
      providers: [
        { provide: CourseService, useValue: mockCourseService },
        { provide: EnrollmentService, useValue: mockEnrollmentService },
        {
          provide: ActivatedRoute,
          useValue: { params: of({ id: 'course-123' }) }
        }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(CourseDetailComponent);
    component = fixture.componentInstance;
  });

  describe('Initialization', () => {
    it('should load course details on init', async () => {
      const mockCourse = {
        id: 'course-123',
        title: 'Angular Basics',
        description: 'Learn Angular',
        instructor: { full_name: 'John Doe' }
      };

      mockCourseService.getCourseDetails.mockResolvedValue(mockCourse);

      await component.ngOnInit();

      expect(mockCourseService.getCourseDetails).toHaveBeenCalledWith('course-123');
      expect(component.course()).toEqual(mockCourse);
    });

    it('should check enrollment status', async () => {
      mockCourseService.getCourseDetails.mockResolvedValue({} as any);
      mockEnrollmentService.isEnrolled.mockResolvedValue(true);

      await component.ngOnInit();

      expect(mockEnrollmentService.isEnrolled).toHaveBeenCalledWith('course-123');
      expect(component.isEnrolled()).toBe(true);
    });

    it('should handle course not found', async () => {
      mockCourseService.getCourseDetails.mockRejectedValue(new Error('Not found'));

      await component.ngOnInit();

      expect(component.error()).toContain('Not found');
      expect(component.course()).toBeNull();
    });
  });

  describe('Enrollment', () => {
    beforeEach(async () => {
      mockCourseService.getCourseDetails.mockResolvedValue({
        id: 'course-123',
        title: 'Test Course'
      } as any);
      mockEnrollmentService.isEnrolled.mockResolvedValue(false);
      await component.ngOnInit();
    });

    it('should enroll in course', async () => {
      mockEnrollmentService.enrollInCourse.mockResolvedValue(undefined);

      await component.enrollInCourse();

      expect(mockEnrollmentService.enrollInCourse).toHaveBeenCalledWith('course-123');
      expect(component.isEnrolled()).toBe(true);
    });

    it('should handle enrollment error', async () => {
      mockEnrollmentService.enrollInCourse.mockRejectedValue(
        new Error('Course is full')
      );

      await component.enrollInCourse();

      expect(component.error()).toContain('Course is full');
      expect(component.isEnrolled()).toBe(false);
    });

    it('should disable button when enrolled', async () => {
      mockEnrollmentService.isEnrolled.mockResolvedValue(true);
      await component.ngOnInit();
      fixture.detectChanges();

      const button = fixture.nativeElement.querySelector('[data-cy=enroll-button]');
      expect(button.disabled).toBe(true);
    });
  });

  describe('UI Rendering', () => {
    it('should display course information', async () => {
      mockCourseService.getCourseDetails.mockResolvedValue({
        id: 'course-123',
        title: 'Angular Basics',
        description: 'Learn Angular fundamentals',
        instructor: { full_name: 'John Doe' }
      } as any);

      await component.ngOnInit();
      fixture.detectChanges();

      const title = fixture.nativeElement.querySelector('[data-cy=course-title]');
      expect(title.textContent).toBe('Angular Basics');

      const instructor = fixture.nativeElement.querySelector('[data-cy=instructor-name]');
      expect(instructor.textContent).toContain('John Doe');
    });

    it('should show loading state', () => {
      component.loading.set(true);
      fixture.detectChanges();

      const loading = fixture.nativeElement.querySelector('[data-cy=loading]');
      expect(loading).toBeTruthy();
    });

    it('should show error message', () => {
      component.error.set('Failed to load course');
      fixture.detectChanges();

      const error = fixture.nativeElement.querySelector('[data-cy=error-message]');
      expect(error.textContent).toContain('Failed to load course');
    });
  });
});
```

### Service Test

```typescript
// enrollment.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { EnrollmentService } from './enrollment.service';
import { SupabaseService } from '../core/supabase.service';
import { createSupabaseMock } from '../test/mocks/supabase.mock';

describe('EnrollmentService', () => {
  let service: EnrollmentService;
  let supabaseMock: any;

  beforeEach(() => {
    supabaseMock = createSupabaseMock();

    TestBed.configureTestingModule({
      providers: [
        EnrollmentService,
        { provide: SupabaseService, useValue: supabaseMock }
      ]
    });

    service = TestBed.inject(EnrollmentService);
  });

  describe('enrollInCourse', () => {
    it('should create enrollment', async () => {
      const enrollment = {
        id: '1',
        course_id: 'course-123',
        student_id: 'user-123',
        status: 'active'
      };

      supabaseMock.single.mockResolvedValue({ data: enrollment, error: null });

      await service.enrollInCourse('course-123');

      expect(supabaseMock.insert).toHaveBeenCalledWith(
        expect.objectContaining({ course_id: 'course-123' })
      );
    });

    it('should handle duplicate enrollment', async () => {
      const error = { code: '23505', message: 'Duplicate key' };
      supabaseMock.single.mockResolvedValue({ data: null, error });

      await expect(service.enrollInCourse('course-123'))
        .rejects
        .toThrow('Already enrolled');
    });

    it('should handle course full error', async () => {
      const error = { code: '23514', message: 'Check constraint violated' };
      supabaseMock.single.mockResolvedValue({ data: null, error });

      await expect(service.enrollInCourse('course-123'))
        .rejects
        .toThrow('Course is full');
    });
  });

  describe('isEnrolled', () => {
    it('should return true when enrolled', async () => {
      supabaseMock.single.mockResolvedValue({
        data: { id: '1', status: 'active' },
        error: null
      });

      const result = await service.isEnrolled('course-123');

      expect(result).toBe(true);
    });

    it('should return false when not enrolled', async () => {
      supabaseMock.single.mockResolvedValue({
        data: null,
        error: { code: 'PGRST116' }
      });

      const result = await service.isEnrolled('course-123');

      expect(result).toBe(false);
    });
  });

  describe('getMyEnrollments', () => {
    it('should fetch user enrollments', async () => {
      const enrollments = [
        { id: '1', course: { title: 'Course 1' } },
        { id: '2', course: { title: 'Course 2' } }
      ];

      supabaseMock.single.mockResolvedValue({ data: enrollments, error: null });

      const result = await service.getMyEnrollments();

      expect(result.length).toBe(2);
      expect(result[0].course.title).toBe('Course 1');
    });

    it('should update signal', async () => {
      const enrollments = [{ id: '1', course: { title: 'Course 1' } }];
      supabaseMock.single.mockResolvedValue({ data: enrollments, error: null });

      await service.getMyEnrollments();

      expect(service.enrollments()).toEqual(enrollments);
    });
  });
});
```

### E2E Test

```typescript
// cypress/e2e/course-enrollment.cy.ts
describe('Course Enrollment Flow', () => {
  beforeEach(() => {
    cy.login('student@example.com', 'password123');
  });

  it('should complete full enrollment flow', () => {
    // Step 1: Browse courses
    cy.visit('/courses');
    cy.dataCy('course-card').should('have.length.greaterThan', 0);

    // Step 2: Click on course
    cy.dataCy('course-card').first().within(() => {
      cy.dataCy('course-title').invoke('text').as('courseTitle');
      cy.dataCy('view-details-button').click();
    });

    // Step 3: View course details
    cy.url().should('include', '/courses/');
    cy.dataCy('course-title').should('be.visible');
    cy.dataCy('instructor-name').should('be.visible');
    cy.dataCy('enroll-button').should('be.visible').and('not.be.disabled');

    // Step 4: Enroll in course
    cy.dataCy('enroll-button').click();

    // Step 5: Verify success
    cy.dataCy('success-toast').should('contain', 'Successfully enrolled');
    cy.dataCy('enrollment-status').should('contain', 'Enrolled');
    cy.dataCy('enroll-button').should('be.disabled');

    // Step 6: Verify in "My Courses"
    cy.visit('/dashboard');
    cy.get('@courseTitle').then(title => {
      cy.dataCy('my-courses-section').should('contain', title);
    });
  });

  it('should handle concurrent enrollment attempts', () => {
    cy.intercept('POST', '/api/enrollments', req => {
      // Simulate slow response
      req.reply({
        statusCode: 201,
        body: { id: '1', status: 'active' },
        delay: 2000
      });
    }).as('enrollment');

    cy.visit('/courses/123');

    // Click enroll button multiple times
    cy.dataCy('enroll-button').click();
    cy.dataCy('enroll-button').should('be.disabled'); // Should disable immediately

    cy.wait('@enrollment');

    cy.dataCy('enrollment-status').should('contain', 'Enrolled');
  });

  it('should show error when course is full', () => {
    cy.intercept('POST', '/api/enrollments', {
      statusCode: 400,
      body: { error: 'Course has reached maximum enrollment' }
    }).as('enrollmentError');

    cy.visit('/courses/full-course-123');
    cy.dataCy('enroll-button').click();

    cy.wait('@enrollmentError');
    cy.dataCy('error-toast').should('contain', 'Course is full');
  });
});
```

---

## Example 2: Grading System

Complete test coverage for instructor grading functionality.

### Real-time Service Test

```typescript
// grading.service.spec.ts
describe('GradingService', () => {
  let service: GradingService;
  let mockChannel: any;

  beforeEach(() => {
    mockChannel = {
      on: jest.fn().mockReturnThis(),
      subscribe: jest.fn(),
      unsubscribe: jest.fn()
    };

    const supabaseMock = {
      channel: jest.fn().mockReturnValue(mockChannel),
      from: jest.fn().mockReturnThis(),
      select: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      single: jest.fn()
    };

    TestBed.configureTestingModule({
      providers: [
        GradingService,
        { provide: SupabaseService, useValue: supabaseMock }
      ]
    });

    service = TestBed.inject(GradingService);
  });

  describe('Real-time subscriptions', () => {
    it('should subscribe to new submissions', () => {
      service.subscribeToSubmissions('assignment-123');

      expect(mockChannel.on).toHaveBeenCalledWith(
        'postgres_changes',
        expect.objectContaining({
          event: 'INSERT',
          table: 'submissions',
          filter: 'assignment_id=eq.assignment-123'
        }),
        expect.any(Function)
      );
    });

    it('should handle new submission event', () => {
      let insertCallback: any;

      mockChannel.on.mockImplementation((type, config, callback) => {
        if (config.event === 'INSERT') {
          insertCallback = callback;
        }
        return mockChannel;
      });

      service.subscribeToSubmissions('assignment-123');

      const newSubmission = {
        id: 'sub-1',
        student_name: 'Jane Doe',
        submitted_at: new Date().toISOString()
      };

      insertCallback({ new: newSubmission });

      expect(service.pendingSubmissions()).toContainEqual(newSubmission);
    });

    it('should unsubscribe on destroy', () => {
      service.subscribeToSubmissions('assignment-123');
      service.ngOnDestroy();

      expect(mockChannel.unsubscribe).toHaveBeenCalled();
    });
  });

  describe('Submit grade', () => {
    it('should create grade and update submission', async () => {
      const gradeData = {
        submission_id: 'sub-1',
        score: 95,
        feedback: 'Excellent work!'
      };

      supabaseMock.single
        .mockResolvedValueOnce({ data: { id: 'grade-1', ...gradeData }, error: null })
        .mockResolvedValueOnce({ data: {}, error: null });

      await service.submitGrade(gradeData);

      expect(supabaseMock.insert).toHaveBeenCalledWith(
        expect.objectContaining({ score: 95 })
      );
      expect(supabaseMock.update).toHaveBeenCalledWith({ status: 'graded' });
    });
  });
});
```

### Integration Test (NestJS)

```typescript
// grading.controller.integration.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { GradingController } from './grading.controller';
import { GradingService } from './grading.service';
import { SupabaseService } from '../supabase/supabase.service';

describe('GradingController (integration)', () => {
  let app: INestApplication;
  let supabaseMock: any;

  beforeAll(async () => {
    supabaseMock = {
      getClientForUser: jest.fn(),
      admin: {
        from: jest.fn().mockReturnThis(),
        select: jest.fn().mockReturnThis(),
        eq: jest.fn().mockReturnThis()
      }
    };

    const moduleFixture: TestingModule = await Test.createTestingModule({
      controllers: [GradingController],
      providers: [
        GradingService,
        { provide: SupabaseService, useValue: supabaseMock }
      ]
    }).compile();

    app = moduleFixture.createNestApplication();
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('/api/grading/pending (GET)', () => {
    const mockSubmissions = [
      { id: '1', student_name: 'John Doe', submitted_at: new Date() }
    ];

    supabaseMock.admin.eq = jest.fn().mockResolvedValue({
      data: mockSubmissions,
      error: null
    });

    return request(app.getHttpServer())
      .get('/api/grading/pending')
      .set('Authorization', 'Bearer valid-token')
      .expect(200)
      .expect(mockSubmissions);
  });

  it('/api/grading (POST)', () => {
    const gradeData = {
      submission_id: 'sub-1',
      score: 95,
      feedback: 'Great work!'
    };

    return request(app.getHttpServer())
      .post('/api/grading')
      .set('Authorization', 'Bearer valid-token')
      .send(gradeData)
      .expect(201)
      .expect(res => {
        expect(res.body).toHaveProperty('id');
        expect(res.body.score).toBe(95);
      });
  });
});
```

---

## Key Points

### Test Organization
- ✅ Group related tests in describe blocks
- ✅ Use beforeEach for common setup
- ✅ Test happy path first, then errors
- ✅ Include integration and E2E tests

### Coverage Goals
- ✅ Unit tests: >90% for services
- ✅ Component tests: >80%
- ✅ E2E tests: All critical flows
- ✅ Integration tests: API endpoints

### Best Practices
- ✅ Test behavior, not implementation
- ✅ Use realistic mock data
- ✅ Test error scenarios
- ✅ Keep tests maintainable
