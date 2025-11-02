# Service Testing Patterns

Testing Angular services with dependency injection, async operations, HTTP calls, and Supabase integration.

---

## Basic Service Test

```typescript
// course.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { CourseService } from './course.service';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { SupabaseService } from '../core/supabase.service';

describe('CourseService', () => {
  let service: CourseService;
  let httpMock: HttpTestingController;
  let supabaseMock: any;

  beforeEach(() => {
    supabaseMock = {
      from: jest.fn().mockReturnThis(),
      select: jest.fn().mockReturnThis(),
      eq: jest.fn().mockReturnThis(),
      order: jest.fn().mockReturnThis(),
      single: jest.fn()
    };

    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [
        CourseService,
        { provide: SupabaseService, useValue: supabaseMock }
      ]
    });

    service = TestBed.inject(CourseService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });
});
```

---

## Testing Supabase Queries

### Simple Query

```typescript
describe('getPublishedCourses', () => {
  it('should fetch published courses', async () => {
    const mockCourses = [
      { id: '1', title: 'Angular Basics', status: 'published' },
      { id: '2', title: 'TypeScript', status: 'published' }
    ];

    supabaseMock.single.mockResolvedValue({ data: mockCourses, error: null });

    const result = await service.getPublishedCourses();

    expect(supabaseMock.from).toHaveBeenCalledWith('courses');
    expect(supabaseMock.select).toHaveBeenCalledWith('*');
    expect(supabaseMock.eq).toHaveBeenCalledWith('status', 'published');
    expect(result).toEqual(mockCourses);
  });

  it('should handle empty results', async () => {
    supabaseMock.single.mockResolvedValue({ data: [], error: null });

    const result = await service.getPublishedCourses();

    expect(result).toEqual([]);
  });

  it('should throw on database error', async () => {
    const error = new Error('Connection failed');
    supabaseMock.single.mockResolvedValue({ data: null, error });

    await expect(service.getPublishedCourses()).rejects.toThrow('Connection failed');
  });
});
```

### Query with Joins

```typescript
describe('getCourseDetails', () => {
  it('should fetch course with relations', async () => {
    const mockCourse = {
      id: '1',
      title: 'Angular Basics',
      instructor: {
        id: 'user-1',
        full_name: 'John Doe'
      },
      assignments: [
        { id: 'a1', title: 'Assignment 1' }
      ]
    };

    supabaseMock.single.mockResolvedValue({ data: mockCourse, error: null });

    const result = await service.getCourseDetails('1');

    expect(supabaseMock.select).toHaveBeenCalledWith(
      expect.stringContaining('instructor:profiles')
    );
    expect(result).toHaveProperty('instructor');
    expect(result.instructor.full_name).toBe('John Doe');
  });
});
```

---

## Testing CRUD Operations

### Create

```typescript
describe('createCourse', () => {
  it('should create new course', async () => {
    const newCourse = {
      title: 'New Course',
      description: 'Test',
      instructor_id: 'user-123'
    };

    const createdCourse = { id: '1', ...newCourse };
    supabaseMock.single.mockResolvedValue({ data: createdCourse, error: null });

    const result = await service.createCourse(newCourse);

    expect(supabaseMock.insert).toHaveBeenCalledWith(newCourse);
    expect(result).toHaveProperty('id');
    expect(result.title).toBe('New Course');
  });

  it('should validate input before create', async () => {
    const invalidCourse = { title: '' }; // Missing required fields

    await expect(service.createCourse(invalidCourse as any))
      .rejects
      .toThrow('Validation error');
  });
});
```

### Update

```typescript
describe('updateCourse', () => {
  it('should update existing course', async () => {
    const updates = { title: 'Updated Title' };
    const updated = { id: '1', title: 'Updated Title' };

    supabaseMock.single.mockResolvedValue({ data: updated, error: null });

    const result = await service.updateCourse('1', updates);

    expect(supabaseMock.update).toHaveBeenCalledWith(updates);
    expect(supabaseMock.eq).toHaveBeenCalledWith('id', '1');
    expect(result.title).toBe('Updated Title');
  });

  it('should handle not found error', async () => {
    const error = { code: 'PGRST116', message: 'Not found' };
    supabaseMock.single.mockResolvedValue({ data: null, error });

    await expect(service.updateCourse('invalid-id', {}))
      .rejects
      .toThrow('Not found');
  });
});
```

### Delete

```typescript
describe('deleteCourse', () => {
  it('should delete course', async () => {
    supabaseMock.eq = jest.fn().mockResolvedValue({ error: null });

    await service.deleteCourse('1');

    expect(supabaseMock.delete).toHaveBeenCalled();
    expect(supabaseMock.eq).toHaveBeenCalledWith('id', '1');
  });

  it('should handle constraint violations', async () => {
    const error = { code: '23503', message: 'Foreign key violation' };
    supabaseMock.eq = jest.fn().mockResolvedValue({ error });

    await expect(service.deleteCourse('1'))
      .rejects
      .toThrow('Cannot delete course with active enrollments');
  });
});
```

---

## Testing Signal Updates

```typescript
describe('Signal state management', () => {
  it('should update signal after fetch', async () => {
    const mockCourses = [{ id: '1', title: 'Test' }];
    supabaseMock.single.mockResolvedValue({ data: mockCourses, error: null });

    await service.loadCourses();

    expect(service.courses()).toEqual(mockCourses);
  });

  it('should set loading signal during fetch', async () => {
    let loadingDuringFetch = false;

    supabaseMock.single.mockImplementation(async () => {
      loadingDuringFetch = service.loading();
      return { data: [], error: null };
    });

    await service.loadCourses();

    expect(loadingDuringFetch).toBe(true);
    expect(service.loading()).toBe(false);
  });

  it('should set error signal on failure', async () => {
    const error = new Error('Load failed');
    supabaseMock.single.mockResolvedValue({ data: null, error });

    await service.loadCourses();

    expect(service.error()).toBe('Load failed');
    expect(service.courses()).toEqual([]);
  });
});
```

---

## Testing HTTP Calls

```typescript
describe('HTTP API calls', () => {
  it('should make GET request', async () => {
    const mockResponse = { data: [{ id: '1' }] };

    service.getCoursesViaAPI().subscribe(result => {
      expect(result).toEqual(mockResponse);
    });

    const req = httpMock.expectOne('/api/courses');
    expect(req.request.method).toBe('GET');
    req.flush(mockResponse);
  });

  it('should include auth header', async () => {
    service.getCoursesViaAPI().subscribe();

    const req = httpMock.expectOne('/api/courses');
    expect(req.request.headers.has('Authorization')).toBe(true);
    req.flush({ data: [] });
  });

  it('should handle HTTP errors', async () => {
    service.getCoursesViaAPI().subscribe({
      error: (error) => {
        expect(error.status).toBe(500);
      }
    });

    const req = httpMock.expectOne('/api/courses');
    req.flush('Error', { status: 500, statusText: 'Server Error' });
  });
});
```

---

## Testing Pagination

```typescript
describe('searchCourses with pagination', () => {
  it('should paginate results', async () => {
    const mockResult = {
      data: [{ id: '1' }, { id: '2' }],
      count: 100
    };

    supabaseMock.range = jest.fn().mockReturnThis();
    supabaseMock.order = jest.fn().mockResolvedValue({
      data: mockResult.data,
      error: null,
      count: mockResult.count
    });

    const result = await service.searchCourses('angular', 0, 12);

    expect(supabaseMock.range).toHaveBeenCalledWith(0, 11); // 0-based
    expect(result.data.length).toBe(2);
    expect(result.total).toBe(100);
    expect(result.page).toBe(0);
  });

  it('should handle page 2', async () => {
    supabaseMock.range = jest.fn().mockReturnThis();
    supabaseMock.order = jest.fn().mockResolvedValue({
      data: [],
      error: null,
      count: 100
    });

    await service.searchCourses('angular', 1, 12);

    expect(supabaseMock.range).toHaveBeenCalledWith(12, 23); // Page 1, size 12
  });
});
```

---

## Testing Caching

```typescript
describe('Course caching', () => {
  it('should cache results', async () => {
    const mockCourses = [{ id: '1', title: 'Test' }];
    supabaseMock.single.mockResolvedValue({ data: mockCourses, error: null });

    // First call
    await service.getCachedCourses();
    expect(supabaseMock.from).toHaveBeenCalledTimes(1);

    // Second call (should use cache)
    await service.getCachedCourses();
    expect(supabaseMock.from).toHaveBeenCalledTimes(1); // Still 1
  });

  it('should invalidate cache', async () => {
    supabaseMock.single.mockResolvedValue({ data: [], error: null });

    await service.getCachedCourses();
    service.clearCache();
    await service.getCachedCourses();

    expect(supabaseMock.from).toHaveBeenCalledTimes(2);
  });
});
```

---

## Testing Error Handling

```typescript
describe('Error handling', () => {
  it('should handle network errors', async () => {
    supabaseMock.single.mockRejectedValue(new Error('Network error'));

    await expect(service.loadCourses()).rejects.toThrow('Network error');
    expect(service.error()).toBeTruthy();
  });

  it('should handle Supabase error codes', async () => {
    const error = { code: 'PGRST116', message: 'Row not found' };
    supabaseMock.single.mockResolvedValue({ data: null, error });

    try {
      await service.getCourse('invalid-id');
    } catch (e: any) {
      expect(e.message).toContain('not found');
    }
  });

  it('should retry on transient errors', async () => {
    supabaseMock.single
      .mockResolvedValueOnce({ data: null, error: new Error('Timeout') })
      .mockResolvedValueOnce({ data: null, error: new Error('Timeout') })
      .mockResolvedValueOnce({ data: [{ id: '1' }], error: null });

    const result = await service.loadCoursesWithRetry();

    expect(result).toEqual([{ id: '1' }]);
    expect(supabaseMock.single).toHaveBeenCalledTimes(3);
  });
});
```

---

## Testing Performance

```typescript
describe('Performance', () => {
  it('should complete within time limit', async () => {
    supabaseMock.single.mockResolvedValue({ data: [], error: null });

    const start = performance.now();
    await service.loadCourses();
    const duration = performance.now() - start;

    expect(duration).toBeLessThan(100); // <100ms
  });

  it('should batch requests', async () => {
    supabaseMock.single.mockResolvedValue({ data: [], error: null });

    const promises = [
      service.getCourse('1'),
      service.getCourse('2'),
      service.getCourse('3')
    ];

    await Promise.all(promises);

    // Should batch into single request
    expect(supabaseMock.from).toHaveBeenCalledTimes(1);
  });
});
```

---

## Key Points

### Setup
- ✅ Mock all external dependencies
- ✅ Use HttpClientTestingModule for HTTP
- ✅ Reset mocks in afterEach
- ✅ Verify HTTP expectations

### Async Testing
- ✅ Always use async/await
- ✅ Test loading states
- ✅ Test error states
- ✅ Handle promise rejections

### Signal Testing
- ✅ Test signal updates after operations
- ✅ Verify loading signal toggling
- ✅ Check error signal on failures

### Best Practices
- ✅ Test all CRUD operations
- ✅ Test error scenarios
- ✅ Mock realistically
- ❌ Don't test third-party code
