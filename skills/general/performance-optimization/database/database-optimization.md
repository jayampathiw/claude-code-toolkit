# Database Optimization Complete

Complete guide to optimizing PostgreSQL database performance.

---

## Strategic Indexing

### Index Strategy for CompileForge

```sql
-- apps/backend/prisma/migrations/XXX_add_performance_indexes/migration.sql

-- 1. Courses Table
-- ================

-- Index for course list page (filter by status, sort by date)
CREATE INDEX idx_courses_status_created
  ON courses(status, created_at DESC);

-- Index for instructor's course list
CREATE INDEX idx_courses_instructor_status
  ON courses(instructor_id, status, created_at DESC);

-- Composite index for common query pattern
CREATE INDEX idx_courses_instructor_category_status
  ON courses(instructor_id, category, status, created_at DESC);

-- Full-text search index
CREATE INDEX idx_courses_search
  ON courses USING gin(to_tsvector('english', title || ' ' || description));

-- 2. Enrollments Table
-- ====================

-- Index for student dashboard
CREATE INDEX idx_enrollments_student_status
  ON enrollments(student_id, status);

-- Index for course enrollments
CREATE INDEX idx_enrollments_course
  ON enrollments(course_id);

-- Composite index for enrollment queries
CREATE INDEX idx_enrollments_student_course
  ON enrollments(student_id, course_id);

-- 3. Assignments Table
-- ====================

-- Index for course assignments
CREATE INDEX idx_assignments_course_due
  ON assignments(course_id, due_date DESC);

-- Index for published assignments
CREATE INDEX idx_assignments_course_published
  ON assignments(course_id, published) WHERE published = true;

-- 4. Submissions Table
-- ====================

-- Index for assignment submissions (grading page)
CREATE INDEX idx_submissions_assignment_submitted
  ON submissions(assignment_id, submitted_at DESC);

-- Index for student submissions
CREATE INDEX idx_submissions_student_status
  ON submissions(student_id, status);

-- Index for grading queue
CREATE INDEX idx_submissions_status_submitted
  ON submissions(status, submitted_at DESC) WHERE status = 'submitted';

-- 5. Profiles Table
-- =================

-- Index for user lookup by email
CREATE UNIQUE INDEX idx_profiles_email
  ON profiles(email);

-- Index for role-based queries
CREATE INDEX idx_profiles_role
  ON profiles(role);

-- 6. Messages Table (if chat feature exists)
-- ==========================================

-- Index for conversation messages
CREATE INDEX idx_messages_conversation_created
  ON messages(conversation_id, created_at DESC);

-- Index for unread messages
CREATE INDEX idx_messages_recipient_unread
  ON messages(recipient_id, read) WHERE read = false;
```

### Prisma Schema with Indexes

```prisma
// apps/backend/prisma/schema.prisma

model Course {
  id           String   @id @default(uuid())
  title        String
  description  String
  category     String
  status       String
  instructorId String
  createdAt    DateTime @default(now())

  instructor   Profile  @relation(fields: [instructorId], references: [id])

  @@index([status, createdAt(sort: Desc)])
  @@index([instructorId, status, createdAt(sort: Desc)])
  @@index([instructorId, category, status, createdAt(sort: Desc)])
}

model Enrollment {
  id        String   @id @default(uuid())
  studentId String
  courseId  String
  status    String
  createdAt DateTime @default(now())

  student   Profile  @relation(fields: [studentId], references: [id])
  course    Course   @relation(fields: [courseId], references: [id])

  @@unique([studentId, courseId])
  @@index([studentId, status])
  @@index([courseId])
}

model Submission {
  id           String    @id @default(uuid())
  assignmentId String
  studentId    String
  status       String
  submittedAt  DateTime?
  createdAt    DateTime  @default(now())

  assignment   Assignment @relation(fields: [assignmentId], references: [id])
  student      Profile    @relation(fields: [studentId], references: [id])

  @@index([assignmentId, submittedAt(sort: Desc)])
  @@index([studentId, status])
  @@index([status, submittedAt(sort: Desc)], where: "status = 'submitted'")
}
```

---

## Query Optimization

### Analyze Query Performance

```sql
-- Check query execution plan
EXPLAIN ANALYZE
SELECT c.*, p.name as instructor_name
FROM courses c
JOIN profiles p ON c.instructor_id = p.id
WHERE c.status = 'published'
  AND c.category = 'frontend'
ORDER BY c.created_at DESC
LIMIT 20;

-- Look for:
-- - "Seq Scan" (bad - needs index)
-- - "Index Scan" (good)
-- - "Bitmap Index Scan" (good for multiple conditions)
-- - Execution time <100ms
```

### Example Query Plans

```sql
-- ❌ BAD - Sequential scan (no index)
Seq Scan on courses  (cost=0.00..1500.00 rows=100 width=...)
  Filter: (status = 'published')
Planning Time: 0.5ms
Execution Time: 250ms  -- Too slow!

-- ✅ GOOD - Index scan
Index Scan using idx_courses_status_created on courses
  (cost=0.29..8.45 rows=100 width=...)
  Index Cond: (status = 'published')
Planning Time: 0.2ms
Execution Time: 15ms  -- Fast!
```

---

## Optimized Queries

### Efficient Pagination

```typescript
// apps/backend/src/courses/courses.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class CoursesService {
  // ✅ GOOD - Cursor-based pagination (better for large datasets)
  async getCoursesCursor(params: {
    cursor?: string;
    limit: number;
  }) {
    const { cursor, limit } = params;

    const courses = await this.prisma.course.findMany({
      take: limit + 1,  // Fetch one extra to check if there's more
      ...(cursor && {
        cursor: { id: cursor },
        skip: 1  // Skip the cursor
      }),
      where: { status: 'published' },
      include: {
        instructor: {
          select: { id: true, name: true, avatar: true }
        },
        _count: {
          select: { enrollments: true }
        }
      },
      orderBy: { createdAt: 'desc' }
    });

    const hasMore = courses.length > limit;
    const data = hasMore ? courses.slice(0, -1) : courses;

    return {
      data,
      nextCursor: hasMore ? data[data.length - 1].id : null
    };
  }

  // ✅ GOOD - Offset-based pagination (simpler, good for small datasets)
  async getCoursesOffset(params: {
    page: number;
    pageSize: number;
  }) {
    const { page, pageSize } = params;

    // Use Promise.all to run count and fetch in parallel
    const [courses, total] = await Promise.all([
      this.prisma.course.findMany({
        where: { status: 'published' },
        include: {
          instructor: {
            select: { id: true, name: true }
          }
        },
        orderBy: { createdAt: 'desc' },
        skip: (page - 1) * pageSize,
        take: pageSize
      }),
      this.prisma.course.count({
        where: { status: 'published' }
      })
    ]);

    return {
      data: courses,
      meta: {
        page,
        pageSize,
        total,
        totalPages: Math.ceil(total / pageSize)
      }
    };
  }
}
```

### Efficient Filtering

```typescript
// apps/backend/src/courses/courses.service.ts
async searchCourses(params: {
  query?: string;
  category?: string;
  instructorId?: string;
  status?: string;
  page: number;
  pageSize: number;
}) {
  const { query, category, instructorId, status, page, pageSize } = params;

  // Build where clause dynamically
  const where = {
    ...(status && { status }),
    ...(category && { category }),
    ...(instructorId && { instructorId }),
    ...(query && {
      OR: [
        { title: { contains: query, mode: 'insensitive' } },
        { description: { contains: query, mode: 'insensitive' } }
      ]
    })
  };

  // Single efficient query with parallel count
  const [courses, total] = await Promise.all([
    this.prisma.course.findMany({
      where,
      include: {
        instructor: { select: { id: true, name: true } },
        _count: { select: { enrollments: true } }
      },
      orderBy: { createdAt: 'desc' },
      skip: (page - 1) * pageSize,
      take: pageSize
    }),
    this.prisma.course.count({ where })
  ]);

  return {
    data: courses,
    meta: { page, pageSize, total, totalPages: Math.ceil(total / pageSize) }
  };
}
```

---

## Full-Text Search

### PostgreSQL Full-Text Search

```sql
-- Create full-text search index
CREATE INDEX idx_courses_search
  ON courses USING gin(to_tsvector('english', title || ' ' || description));

-- Query with full-text search
SELECT c.*, ts_rank(to_tsvector('english', c.title || ' ' || c.description), query) as rank
FROM courses c, to_tsquery('english', 'angular & typescript') query
WHERE to_tsvector('english', c.title || ' ' || c.description) @@ query
ORDER BY rank DESC
LIMIT 20;
```

### Prisma Raw Query for Full-Text Search

```typescript
// apps/backend/src/courses/courses.service.ts
async fullTextSearch(searchQuery: string) {
  // Convert search query to tsquery format
  const tsquery = searchQuery
    .split(' ')
    .filter(word => word.length > 2)
    .join(' & ');

  return this.prisma.$queryRaw`
    SELECT
      c.*,
      p.name as instructor_name,
      ts_rank(
        to_tsvector('english', c.title || ' ' || c.description),
        to_tsquery('english', ${tsquery})
      ) as rank
    FROM courses c
    JOIN profiles p ON c.instructor_id = p.id
    WHERE to_tsvector('english', c.title || ' ' || c.description) @@ to_tsquery('english', ${tsquery})
      AND c.status = 'published'
    ORDER BY rank DESC
    LIMIT 20
  `;
}
```

---

## Connection Pooling

### Optimal Pool Settings

```env
# .env
# PostgreSQL connection string with pool settings
DATABASE_URL="postgresql://user:pass@localhost:5432/compileforge?connection_limit=20&pool_timeout=10&connect_timeout=10"

# Recommended settings:
# - connection_limit: 10-20 per app instance
# - pool_timeout: 10 seconds (time to acquire connection)
# - connect_timeout: 10 seconds (time to establish connection)

# Calculate total connections:
# Max connections = connection_limit × number_of_app_instances
# Example: 20 × 3 instances = 60 total connections
# Ensure PostgreSQL max_connections > 60
```

### Monitor Connection Pool

```typescript
// apps/backend/src/prisma/prisma.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient {
  private readonly logger = new Logger('Prisma');

  constructor() {
    super({
      log: [
        { level: 'query', emit: 'event' },
        { level: 'error', emit: 'event' },
        { level: 'warn', emit: 'event' }
      ]
    });

    // Log slow queries
    this.$on('query' as any, (e: any) => {
      if (e.duration > 100) {
        this.logger.warn(`Slow query (${e.duration}ms): ${e.query}`);
      }
    });

    // Log errors
    this.$on('error' as any, (e: any) => {
      this.logger.error(`Database error: ${e.message}`);
    });
  }
}
```

---

## Query Monitoring

### Enable Query Logging

```typescript
// apps/backend/src/main.ts
const prisma = new PrismaClient({
  log: [
    { level: 'query', emit: 'event' },
    { level: 'info', emit: 'stdout' },
    { level: 'warn', emit: 'stdout' },
    { level: 'error', emit: 'stdout' }
  ]
});

// Log all queries in development
if (process.env.NODE_ENV === 'development') {
  prisma.$on('query', (e) => {
    console.log('Query: ' + e.query);
    console.log('Duration: ' + e.duration + 'ms');
  });
}
```

### Identify Slow Queries

```sql
-- Enable slow query logging in PostgreSQL
-- postgresql.conf:
log_min_duration_statement = 100  -- Log queries >100ms

-- View slow queries
SELECT
  query,
  calls,
  total_time,
  mean_time,
  max_time
FROM pg_stat_statements
WHERE mean_time > 100
ORDER BY total_time DESC
LIMIT 20;
```

---

## Database Maintenance

### Regular Maintenance Tasks

```sql
-- 1. Update statistics (helps query planner)
ANALYZE courses;
ANALYZE enrollments;
ANALYZE submissions;

-- 2. Vacuum tables (reclaim space)
VACUUM ANALYZE courses;

-- 3. Reindex if needed
REINDEX TABLE courses;

-- 4. Check for unused indexes
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
  AND indexname NOT LIKE '%pkey';

-- 5. Check table bloat
SELECT
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename) -
    pg_relation_size(schemaname||'.'||tablename)) AS external_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

---

## Verification

```bash
# 1. Check if indexes are being used
psql -U user -d compileforge -c "
  SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read
  FROM pg_stat_user_indexes
  ORDER BY idx_scan DESC;
"

# 2. Check table sizes
psql -U user -d compileforge -c "
  SELECT tablename,
    pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
  FROM pg_tables
  WHERE schemaname = 'public'
  ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
"

# 3. Check query performance
psql -U user -d compileforge -c "
  SELECT query, calls, mean_time, max_time
  FROM pg_stat_statements
  WHERE mean_time > 100
  ORDER BY mean_time DESC
  LIMIT 10;
"

# 4. Check connection pool usage
psql -U user -d compileforge -c "
  SELECT count(*) as total_connections,
    count(*) FILTER (WHERE state = 'active') as active,
    count(*) FILTER (WHERE state = 'idle') as idle
  FROM pg_stat_activity;
"
```

---

## Key Takeaways

✅ Index all foreign keys
✅ Index commonly filtered columns
✅ Create composite indexes for common query patterns
✅ Use full-text search indexes for text search
✅ Configure connection pooling (10-20 connections)
✅ Monitor slow queries (>100ms)
✅ Use EXPLAIN ANALYZE to verify index usage
✅ Run ANALYZE regularly to update statistics
✅ Target: All queries <100ms
