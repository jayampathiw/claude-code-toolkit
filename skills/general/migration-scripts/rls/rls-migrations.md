# RLS Migrations Complete

Complete guide to Row Level Security policy migrations.

---

## Enable RLS

```sql
-- Enable RLS on table
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;

-- Disable RLS (not recommended for user-facing tables)
ALTER TABLE courses DISABLE ROW LEVEL SECURITY;

-- Check if RLS is enabled
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';
```

---

## Basic RLS Policies

### Public Read, Authenticated Write

```sql
-- Everyone can read published courses
CREATE POLICY "Public can read published courses"
  ON courses FOR SELECT
  USING (status = 'published');

-- Only authenticated users can insert
CREATE POLICY "Authenticated users can create courses"
  ON courses FOR INSERT
  WITH CHECK (auth.uid() IS NOT NULL);
```

### User Owns Record

```sql
-- Users can only see their own enrollments
CREATE POLICY "Users can read own enrollments"
  ON enrollments FOR SELECT
  USING (student_id = auth.uid());

-- Users can only update their own profile
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (id = auth.uid())
  WITH CHECK (id = auth.uid());
```

---

## Role-Based Policies

### Instructor Policies

```sql
-- Instructors can manage own courses
CREATE POLICY "Instructors can insert courses"
  ON courses FOR INSERT
  WITH CHECK (
    instructor_id = auth.uid()
    AND EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
        AND role = 'instructor'
    )
  );

CREATE POLICY "Instructors can update own courses"
  ON courses FOR UPDATE
  USING (instructor_id = auth.uid())
  WITH CHECK (instructor_id = auth.uid());

CREATE POLICY "Instructors can delete own courses"
  ON courses FOR DELETE
  USING (instructor_id = auth.uid());
```

### Admin Override

```sql
-- Admins can do anything
CREATE POLICY "Admins have full access to courses"
  ON courses FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
        AND role = 'admin'
    )
  );
```

---

## Complex RLS Policies

### Multi-Condition Policies

```sql
-- Students can read courses if:
-- 1. Course is published (public), OR
-- 2. They are enrolled, OR
-- 3. They are the instructor
CREATE POLICY "Students can read accessible courses"
  ON courses FOR SELECT
  USING (
    status = 'published'
    OR instructor_id = auth.uid()
    OR EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = courses.id
        AND student_id = auth.uid()
        AND status = 'active'
    )
  );
```

### Enrollment-Based Access

```sql
-- Students can read assignments in enrolled courses
CREATE POLICY "Students can read assignments in enrolled courses"
  ON assignments FOR SELECT
  USING (
    published = TRUE
    AND EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = assignments.course_id
        AND student_id = auth.uid()
        AND status = 'active'
    )
  );

-- Students can submit assignments in enrolled courses
CREATE POLICY "Students can submit assignments"
  ON submissions FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN enrollments e ON e.course_id = a.course_id
      WHERE a.id = assignment_id
        AND e.student_id = auth.uid()
        AND e.status = 'active'
        AND a.published = TRUE
    )
  );
```

---

## Time-Based Policies

### Date Range Access

```sql
-- Assignments only accessible during availability window
CREATE POLICY "Students can access assignments during availability"
  ON assignments FOR SELECT
  USING (
    published = TRUE
    AND (available_from IS NULL OR available_from <= NOW())
    AND (available_until IS NULL OR available_until >= NOW())
    AND EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = assignments.course_id
        AND student_id = auth.uid()
        AND status = 'active'
    )
  );
```

---

## Update Policies with CHECK

### Restrict Field Updates

```sql
-- Students can update own submissions, but not the grade
CREATE POLICY "Students can update own submissions"
  ON submissions FOR UPDATE
  USING (student_id = auth.uid())
  WITH CHECK (
    student_id = auth.uid()
    AND grade IS NULL -- Cannot set grade
    AND status != 'graded' -- Cannot modify graded submissions
  );

-- Instructors can grade submissions
CREATE POLICY "Instructors can grade submissions"
  ON submissions FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = submissions.assignment_id
        AND c.instructor_id = auth.uid()
    )
  )
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = submissions.assignment_id
        AND c.instructor_id = auth.uid()
    )
  );
```

---

## Delete Policies with Restrictions

### Conditional Deletes

```sql
-- Instructors can only delete courses without active enrollments
CREATE POLICY "Instructors can delete courses without enrollments"
  ON courses FOR DELETE
  USING (
    instructor_id = auth.uid()
    AND NOT EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = courses.id
        AND status = 'active'
    )
  );

-- Students can delete own submissions before grading
CREATE POLICY "Students can delete ungraded submissions"
  ON submissions FOR DELETE
  USING (
    student_id = auth.uid()
    AND status != 'graded'
    AND submitted_at > NOW() - INTERVAL '1 hour'
  );
```

---

## Updating RLS Policies

### Drop and Recreate Pattern

```sql
-- supabase/migrations/20241105_update_course_rls.sql

-- Drop old policies
DROP POLICY IF EXISTS "Old policy name" ON courses;

-- Create new improved policy
CREATE POLICY "New policy name"
  ON courses FOR SELECT
  USING (
    -- New logic
    status = 'published'
    OR instructor_id = auth.uid()
  );
```

### Rename Policy

```sql
-- Drop old
DROP POLICY "old_name" ON courses;

-- Create with new name
CREATE POLICY "new_better_name" ON courses FOR SELECT
USING (status = 'published');
```

---

## Testing RLS Policies

### Test with SET LOCAL

```sql
BEGIN;

-- Simulate user
SET LOCAL request.jwt.claims.sub = '<user-uuid>';

-- Test SELECT
SELECT * FROM courses;

-- Test INSERT
INSERT INTO courses (title, instructor_id, category)
VALUES ('Test Course', '<user-uuid>', 'frontend');

-- Test UPDATE
UPDATE courses SET title = 'Updated' WHERE id = '<course-uuid>';

-- Test DELETE
DELETE FROM courses WHERE id = '<course-uuid>';

ROLLBACK;
```

### Test Different Roles

```sql
-- Test as instructor
BEGIN;
SET LOCAL request.jwt.claims.sub = '<instructor-uuid>';
SELECT COUNT(*) FROM courses; -- Should see own courses + published
ROLLBACK;

-- Test as student
BEGIN;
SET LOCAL request.jwt.claims.sub = '<student-uuid>';
SELECT COUNT(*) FROM courses; -- Should see only published + enrolled
ROLLBACK;

-- Test as admin
BEGIN;
SET LOCAL request.jwt.claims.sub = '<admin-uuid>';
SELECT COUNT(*) FROM courses; -- Should see all
ROLLBACK;
```

---

## Common RLS Patterns

### Pattern 1: Hierarchical Access

```sql
-- Students → Enrollments → Courses → Assignments

-- Students can read assignments in enrolled courses
CREATE POLICY "assignment_access"
  ON assignments FOR SELECT
  USING (
    EXISTS (
      SELECT 1
      FROM enrollments e
      JOIN courses c ON c.id = e.course_id
      WHERE c.id = assignments.course_id
        AND e.student_id = auth.uid()
        AND e.status = 'active'
    )
  );
```

### Pattern 2: Multi-Tenant Isolation

```sql
-- Each organization is isolated
CREATE POLICY "org_isolation"
  ON courses FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
        AND organization_id = courses.organization_id
    )
  );
```

### Pattern 3: Draft vs Published

```sql
-- Public can see published, owners can see all
CREATE POLICY "draft_published_access"
  ON courses FOR SELECT
  USING (
    status = 'published'
    OR instructor_id = auth.uid()
  );
```

---

## Performance Optimization

### Add Indexes for RLS Queries

```sql
-- If RLS policy uses EXISTS with enrollments
CREATE INDEX idx_enrollments_student_course
  ON enrollments(student_id, course_id, status);

-- If RLS policy checks instructor
CREATE INDEX idx_courses_instructor
  ON courses(instructor_id);

-- If RLS policy checks role
CREATE INDEX idx_profiles_role
  ON profiles(id, role);
```

---

## Debugging RLS

### Check Active Policies

```sql
-- View all policies for a table
SELECT * FROM pg_policies WHERE tablename = 'courses';

-- See which policies apply
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT * FROM courses WHERE id = '<course-uuid>';
```

### Common RLS Issues

**Issue**: Policy too restrictive

```sql
-- Before: Too restrictive
CREATE POLICY "restrictive" ON courses FOR SELECT
USING (instructor_id = auth.uid()); -- Only instructors see own

-- After: Less restrictive
CREATE POLICY "permissive" ON courses FOR SELECT
USING (
  status = 'published'  -- Public can see published
  OR instructor_id = auth.uid()  -- Instructors see own
);
```

**Issue**: Policy too permissive

```sql
-- Before: Too permissive
CREATE POLICY "permissive" ON submissions FOR UPDATE
USING (TRUE); -- Everyone can update!

-- After: Proper restrictions
CREATE POLICY "restricted" ON submissions FOR UPDATE
USING (student_id = auth.uid())
WITH CHECK (student_id = auth.uid() AND status != 'graded');
```

---

## Key Takeaways

✅ Always enable RLS on user-facing tables
✅ Test policies with different user roles
✅ Use USING for read checks, WITH CHECK for writes
✅ Add indexes for policy conditions
✅ Start restrictive, then loosen if needed
✅ Document complex policies
✅ Use admin override for support access
