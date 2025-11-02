# Database Query Patterns

Type-safe database queries for CompileForge using Supabase, including CRUD operations, joins, pagination, full-text search, and performance optimization.

---

## Type Generation

```bash
# Generate TypeScript types from Supabase schema
npx supabase gen types typescript --project-id YOUR_PROJECT_ID > src/types/database.types.ts

# Or using project reference
npx supabase gen types typescript --project-id abcdefghijklmnop > database.types.ts

# Add to package.json scripts
{
  "scripts": {
    "types:generate": "supabase gen types typescript --project-id YOUR_PROJECT_ID > src/types/database.types.ts"
  }
}
```

---

## Type-Safe Service Pattern

```typescript
// services/course.service.ts
import { Injectable, inject, signal } from '@angular/core';
import { SupabaseService } from '../core/supabase.service';
import type { Database } from '../types/database.types';

// Extract types from generated Database type
type Course = Database['public']['Tables']['courses']['Row'];
type CourseInsert = Database['public']['Tables']['courses']['Insert'];
type CourseUpdate = Database['public']['Tables']['courses']['Update'];

type Enrollment = Database['public']['Tables']['enrollments']['Row'];
type Assignment = Database['public']['Tables']['assignments']['Row'];

@Injectable({
  providedIn: 'root'
})
export class CourseService {
  private supabase = inject(SupabaseService);

  // State
  private _courses = signal<Course[]>([]);
  readonly courses = this._courses.asReadonly();

  /**
   * Get all published courses
   */
  async getPublishedCourses(): Promise<Course[]> {
    const { data, error } = await this.supabase
      .from('courses')
      .select('*')
      .eq('status', 'published')
      .order('created_at', { ascending: false });

    if (error) throw error;
    this._courses.set(data || []);
    return data || [];
  }

  /**
   * Get course by ID with relations
   */
  async getCourseDetails(courseId: string) {
    const { data, error } = await this.supabase
      .from('courses')
      .select(`
        *,
        instructor:profiles!instructor_id (
          id,
          full_name,
          avatar_url
        ),
        assignments (
          id,
          title,
          due_date,
          max_score
        ),
        enrollments (count)
      `)
      .eq('id', courseId)
      .single();

    if (error) throw error;
    return data;
  }

  /**
   * Create new course
   */
  async createCourse(course: CourseInsert): Promise<Course> {
    const { data, error } = await this.supabase
      .from('courses')
      .insert(course)
      .select()
      .single();

    if (error) throw error;
    return data;
  }

  /**
   * Update course
   */
  async updateCourse(courseId: string, updates: CourseUpdate): Promise<Course> {
    const { data, error } = await this.supabase
      .from('courses')
      .update(updates)
      .eq('id', courseId)
      .select()
      .single();

    if (error) throw error;
    return data;
  }

  /**
   * Delete course
   */
  async deleteCourse(courseId: string): Promise<void> {
    const { error } = await this.supabase
      .from('courses')
      .delete()
      .eq('id', courseId);

    if (error) throw error;
  }
}
```

---

## Pagination Pattern

```typescript
/**
 * Paginated query with count
 */
async searchCourses(
  searchTerm: string,
  page = 0,
  pageSize = 12
): Promise<{ data: Course[]; total: number; page: number; pageSize: number }> {
  const start = page * pageSize;
  const end = start + pageSize - 1;

  const { data, error, count } = await this.supabase
    .from('courses')
    .select('*, instructor:profiles!instructor_id(full_name)', { count: 'exact' })
    .eq('status', 'published')
    .or(`title.ilike.%${searchTerm}%,description.ilike.%${searchTerm}%`)
    .range(start, end)
    .order('created_at', { ascending: false });

  if (error) throw error;

  return {
    data: data || [],
    total: count || 0,
    page,
    pageSize
  };
}

/**
 * Cursor-based pagination (better for large datasets)
 */
async getCoursesCursor(
  lastCourseId?: string,
  limit = 20
): Promise<Course[]> {
  let query = this.supabase
    .from('courses')
    .select('*')
    .eq('status', 'published')
    .order('created_at', { ascending: false })
    .limit(limit);

  if (lastCourseId) {
    // Get courses created before the last fetched course
    const { data: lastCourse } = await this.supabase
      .from('courses')
      .select('created_at')
      .eq('id', lastCourseId)
      .single();

    if (lastCourse) {
      query = query.lt('created_at', lastCourse.created_at);
    }
  }

  const { data, error } = await query;

  if (error) throw error;
  return data || [];
}
```

---

## Complex Joins

```typescript
/**
 * Get student's enrolled courses with progress
 */
async getMyEnrolledCoursesWithProgress(studentId: string) {
  const { data, error } = await this.supabase
    .from('enrollments')
    .select(`
      id,
      enrolled_at,
      status,
      course:courses (
        id,
        title,
        description,
        instructor:profiles!instructor_id (
          full_name,
          avatar_url
        ),
        assignments (
          id,
          title,
          due_date
        )
      ),
      submissions:submissions (
        id,
        assignment_id,
        status,
        grade
      )
    `)
    .eq('student_id', studentId)
    .eq('status', 'active')
    .order('enrolled_at', { ascending: false });

  if (error) throw error;

  // Calculate progress for each course
  return data?.map(enrollment => {
    const totalAssignments = enrollment.course.assignments?.length || 0;
    const completedAssignments = enrollment.submissions?.filter(
      s => s.status === 'graded'
    ).length || 0;

    const progress = totalAssignments > 0
      ? (completedAssignments / totalAssignments) * 100
      : 0;

    return {
      ...enrollment,
      progress: Math.round(progress)
    };
  });
}

/**
 * Get instructor's courses with statistics
 */
async getInstructorCoursesWithStats(instructorId: string) {
  const { data, error } = await this.supabase
    .from('courses')
    .select(`
      *,
      enrollments (
        id,
        student_id,
        status
      ),
      assignments (
        id,
        submissions (
          id,
          status
        )
      )
    `)
    .eq('instructor_id', instructorId)
    .order('created_at', { ascending: false });

  if (error) throw error;

  return data?.map(course => {
    const activeEnrollments = course.enrollments?.filter(
      e => e.status === 'active'
    ).length || 0;

    const totalSubmissions = course.assignments?.reduce(
      (sum, assignment) => sum + (assignment.submissions?.length || 0),
      0
    ) || 0;

    const pendingGrading = course.assignments?.reduce(
      (sum, assignment) =>
        sum + (assignment.submissions?.filter(s => s.status === 'submitted').length || 0),
      0
    ) || 0;

    return {
      ...course,
      stats: {
        activeStudents: activeEnrollments,
        totalSubmissions,
        pendingGrading
      }
    };
  });
}
```

---

## Full-Text Search

```typescript
/**
 * Setup full-text search index (SQL migration)
 */
// CREATE INDEX idx_courses_search
//   ON courses USING gin(to_tsvector('english', title || ' ' || description));

/**
 * Full-text search query
 */
async fullTextSearch(searchTerm: string): Promise<Course[]> {
  const { data, error } = await this.supabase
    .from('courses')
    .select('*')
    .textSearch('fts', searchTerm, {
      type: 'websearch',
      config: 'english'
    })
    .eq('status', 'published')
    .limit(50);

  if (error) throw error;
  return data || [];
}

/**
 * Advanced search with filters
 */
async advancedSearch(params: {
  query?: string;
  category?: string;
  difficulty?: string;
  minCredits?: number;
  maxCredits?: number;
}) {
  let query = this.supabase
    .from('courses')
    .select('*, instructor:profiles!instructor_id(full_name)')
    .eq('status', 'published');

  if (params.query) {
    query = query.or(
      `title.ilike.%${params.query}%,description.ilike.%${params.query}%`
    );
  }

  if (params.category) {
    query = query.eq('category', params.category);
  }

  if (params.difficulty) {
    query = query.eq('difficulty', params.difficulty);
  }

  if (params.minCredits !== undefined) {
    query = query.gte('credits', params.minCredits);
  }

  if (params.maxCredits !== undefined) {
    query = query.lte('credits', params.maxCredits);
  }

  const { data, error } = await query.order('created_at', { ascending: false });

  if (error) throw error;
  return data || [];
}
```

---

## Aggregations & Analytics

```typescript
/**
 * Get course statistics
 */
async getCourseStats(courseId: string) {
  // Get enrollment count
  const { count: enrollmentCount, error: enrollError } = await this.supabase
    .from('enrollments')
    .select('*', { count: 'exact', head: true })
    .eq('course_id', courseId)
    .eq('status', 'active');

  if (enrollError) throw enrollError;

  // Get average grade
  const { data: grades, error: gradeError } = await this.supabase
    .from('grades')
    .select('score')
    .eq('course_id', courseId);

  if (gradeError) throw gradeError;

  const avgGrade = grades && grades.length > 0
    ? grades.reduce((sum, g) => sum + (g.score || 0), 0) / grades.length
    : 0;

  // Get completion rate
  const { data: submissions, error: submissionError } = await this.supabase
    .from('submissions')
    .select('status')
    .eq('course_id', courseId);

  if (submissionError) throw submissionError;

  const completionRate = submissions && submissions.length > 0
    ? (submissions.filter(s => s.status === 'graded').length / submissions.length) * 100
    : 0;

  return {
    enrollmentCount: enrollmentCount || 0,
    averageGrade: Math.round(avgGrade * 10) / 10,
    completionRate: Math.round(completionRate)
  };
}
```

---

## Optimized Indexes (SQL)

```sql
-- Courses
CREATE INDEX idx_courses_status_created ON courses(status, created_at DESC);
CREATE INDEX idx_courses_instructor ON courses(instructor_id, status);
CREATE INDEX idx_courses_category ON courses(category, status);

-- Enrollments
CREATE INDEX idx_enrollments_student ON enrollments(student_id, status);
CREATE INDEX idx_enrollments_course ON enrollments(course_id, status);
CREATE INDEX idx_enrollments_student_course ON enrollments(student_id, course_id);

-- Assignments
CREATE INDEX idx_assignments_course_due ON assignments(course_id, due_date DESC);
CREATE INDEX idx_assignments_due_date ON assignments(due_date) WHERE status = 'published';

-- Submissions
CREATE INDEX idx_submissions_student ON submissions(student_id, submitted_at DESC);
CREATE INDEX idx_submissions_assignment ON submissions(assignment_id, status);
CREATE INDEX idx_submissions_assignment_student ON submissions(assignment_id, student_id);

-- Grades
CREATE INDEX idx_grades_student ON grades(student_id, course_id);
CREATE INDEX idx_grades_assignment ON grades(assignment_id, student_id);

-- Full-text search
CREATE INDEX idx_courses_search
  ON courses USING gin(to_tsvector('english', title || ' ' || description));
```

---

## Performance Monitoring

```typescript
/**
 * Query with performance timing
 */
async getCoursesWithTiming(category?: string) {
  const start = performance.now();

  let query = this.supabase
    .from('courses')
    .select('*')
    .eq('status', 'published');

  if (category) {
    query = query.eq('category', category);
  }

  const { data, error } = await query;
  const duration = performance.now() - start;

  console.log(`Query took ${duration.toFixed(2)}ms`);

  if (duration > 100) {
    console.warn('Slow query detected:', { category, duration });
  }

  if (error) throw error;
  return data || [];
}

/**
 * Use EXPLAIN ANALYZE (via RPC)
 */
async analyzeQuery() {
  const { data, error } = await this.supabase.rpc('analyze_courses_query', {
    p_status: 'published'
  });

  if (error) throw error;
  console.log('Query plan:', data);
  return data;
}

// SQL function for EXPLAIN ANALYZE
/*
CREATE OR REPLACE FUNCTION analyze_courses_query(p_status TEXT)
RETURNS TABLE (query_plan TEXT) AS $$
BEGIN
  RETURN QUERY
  EXECUTE 'EXPLAIN ANALYZE SELECT * FROM courses WHERE status = $1'
  USING p_status;
END;
$$ LANGUAGE plpgsql;
*/
```

---

## Error Handling

```typescript
/**
 * Robust error handling pattern
 */
async safeQuery<T>(
  queryFn: () => Promise<{ data: T | null; error: any }>
): Promise<T> {
  try {
    const { data, error } = await queryFn();

    if (error) {
      console.error('Supabase error:', error);

      // Handle specific error codes
      if (error.code === 'PGRST116') {
        throw new Error('Resource not found');
      } else if (error.code === '23505') {
        throw new Error('Duplicate entry');
      } else if (error.message.includes('JWT')) {
        throw new Error('Authentication required');
      }

      throw new Error(error.message || 'Database error');
    }

    if (!data) {
      throw new Error('No data returned');
    }

    return data;
  } catch (error) {
    console.error('Query failed:', error);
    throw error;
  }
}

// Usage
const course = await this.safeQuery(() =>
  this.supabase.from('courses').select('*').eq('id', courseId).single()
);
```

---

## Key Points

### Type Safety
- ✅ Generate types from schema after every change
- ✅ Use Row, Insert, Update types
- ✅ Type all service methods
- ❌ Don't use `any` for database types

### Performance
- ✅ Create indexes for common queries
- ✅ Select only needed columns
- ✅ Use pagination for large datasets
- ✅ Monitor query performance
- ❌ Don't fetch all columns with `SELECT *` unnecessarily
- ❌ Don't skip indexes

### Best Practices
- ✅ Handle errors gracefully
- ✅ Use signals for reactive state
- ✅ Cache results when appropriate
- ✅ Use RLS for security
