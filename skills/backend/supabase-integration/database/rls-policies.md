# Row Level Security (RLS) Policies

Complete RLS policy examples for CompileForge multi-tenant educational platform. Ensures students can only access their own data, instructors can access their courses, and proper data isolation.

---

## Enable RLS (Required)

```sql
-- Enable RLS on ALL tables (required first step)
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE enrollments ENABLE ROW LEVEL SECURITY;
ALTER TABLE assignments ENABLE ROW LEVEL SECURITY;
ALTER TABLE submissions ENABLE ROW LEVEL SECURITY;
ALTER TABLE grades ENABLE ROW LEVEL SECURITY;
ALTER TABLE announcements ENABLE ROW LEVEL SECURITY;
ALTER TABLE course_materials ENABLE ROW LEVEL SECURITY;
```

---

## Profiles Table

```sql
-- Users can read their own profile
CREATE POLICY "Users can read own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = id);

-- Users can update their own profile
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id)
  WITH CHECK (auth.uid() = id);

-- Instructors can read profiles of students in their courses
CREATE POLICY "Instructors can read enrolled students"
  ON profiles FOR SELECT
  USING (
    EXISTS (
      SELECT 1
      FROM enrollments e
      JOIN courses c ON c.id = e.course_id
      WHERE e.student_id = profiles.id
        AND c.instructor_id = auth.uid()
    )
  );

-- Students can read instructor profiles for enrolled courses
CREATE POLICY "Students can read course instructors"
  ON profiles FOR SELECT
  USING (
    EXISTS (
      SELECT 1
      FROM courses c
      JOIN enrollments e ON e.course_id = c.id
      WHERE c.instructor_id = profiles.id
        AND e.student_id = auth.uid()
    )
  );

-- Admins can read all profiles
CREATE POLICY "Admins can read all profiles"
  ON profiles FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid() AND role = 'admin'
    )
  );
```

---

## Courses Table

```sql
-- Anyone (authenticated) can read published courses
CREATE POLICY "Published courses are public"
  ON courses FOR SELECT
  USING (status = 'published');

-- Instructors can read their own courses (including drafts)
CREATE POLICY "Instructors can read own courses"
  ON courses FOR SELECT
  USING (instructor_id = auth.uid());

-- Students can read courses they're enrolled in
CREATE POLICY "Students can read enrolled courses"
  ON courses FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = courses.id
        AND student_id = auth.uid()
        AND status = 'active'
    )
  );

-- Instructors can create courses
CREATE POLICY "Instructors can create courses"
  ON courses FOR INSERT
  WITH CHECK (
    instructor_id = auth.uid() AND
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
        AND role IN ('instructor', 'admin')
    )
  );

-- Instructors can update their own courses
CREATE POLICY "Instructors can update own courses"
  ON courses FOR UPDATE
  USING (instructor_id = auth.uid())
  WITH CHECK (instructor_id = auth.uid());

-- Instructors can delete their own courses (if no enrollments)
CREATE POLICY "Instructors can delete own courses"
  ON courses FOR DELETE
  USING (
    instructor_id = auth.uid() AND
    NOT EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = courses.id
    )
  );

-- Admins can do everything
CREATE POLICY "Admins can manage all courses"
  ON courses FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid() AND role = 'admin'
    )
  );
```

---

## Enrollments Table

```sql
-- Students can read their own enrollments
CREATE POLICY "Students can read own enrollments"
  ON enrollments FOR SELECT
  USING (student_id = auth.uid());

-- Instructors can read enrollments for their courses
CREATE POLICY "Instructors can read course enrollments"
  ON enrollments FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    )
  );

-- Students can enroll in published courses
CREATE POLICY "Students can enroll in courses"
  ON enrollments FOR INSERT
  WITH CHECK (
    student_id = auth.uid() AND
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND status = 'published'
        AND (max_students IS NULL OR
             (SELECT COUNT(*) FROM enrollments WHERE course_id = courses.id) < max_students)
    )
  );

-- Students can withdraw from courses
CREATE POLICY "Students can withdraw"
  ON enrollments FOR UPDATE
  USING (student_id = auth.uid())
  WITH CHECK (
    student_id = auth.uid() AND
    status IN ('withdrawn', 'active')
  );

-- Instructors can approve/reject enrollments
CREATE POLICY "Instructors can update enrollments"
  ON enrollments FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    )
  );

-- Instructors can remove students from their courses
CREATE POLICY "Instructors can remove students"
  ON enrollments FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    )
  );
```

---

## Assignments Table

```sql
-- Students can read assignments for enrolled courses
CREATE POLICY "Students can read course assignments"
  ON assignments FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = assignments.course_id
        AND student_id = auth.uid()
        AND status = 'active'
    )
  );

-- Instructors can manage assignments for their courses
CREATE POLICY "Instructors can create assignments"
  ON assignments FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    )
  );

CREATE POLICY "Instructors can read course assignments"
  ON assignments FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    )
  );

CREATE POLICY "Instructors can update course assignments"
  ON assignments FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    )
  );

CREATE POLICY "Instructors can delete course assignments"
  ON assignments FOR DELETE
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND instructor_id = auth.uid()
    ) AND
    NOT EXISTS (
      SELECT 1 FROM submissions
      WHERE assignment_id = assignments.id
    )
  );
```

---

## Submissions Table

```sql
-- Students can read their own submissions
CREATE POLICY "Students can read own submissions"
  ON submissions FOR SELECT
  USING (student_id = auth.uid());

-- Students can create submissions for enrolled courses
CREATE POLICY "Students can submit assignments"
  ON submissions FOR INSERT
  WITH CHECK (
    student_id = auth.uid() AND
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN enrollments e ON e.course_id = a.course_id
      WHERE a.id = assignment_id
        AND e.student_id = auth.uid()
        AND e.status = 'active'
        AND a.due_date > NOW()
    )
  );

-- Students can update their own submissions (before grading)
CREATE POLICY "Students can update own submissions"
  ON submissions FOR UPDATE
  USING (
    student_id = auth.uid() AND
    status IN ('draft', 'submitted')
  )
  WITH CHECK (
    student_id = auth.uid() AND
    status IN ('draft', 'submitted')
  );

-- Instructors can read submissions for their courses
CREATE POLICY "Instructors can read course submissions"
  ON submissions FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id
        AND c.instructor_id = auth.uid()
    )
  );

-- Instructors can update submission status (grading)
CREATE POLICY "Instructors can update submission status"
  ON submissions FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id
        AND c.instructor_id = auth.uid()
    )
  );
```

---

## Grades Table

```sql
-- Students can read their own grades
CREATE POLICY "Students can read own grades"
  ON grades FOR SELECT
  USING (student_id = auth.uid());

-- Instructors can read grades for their courses
CREATE POLICY "Instructors can read course grades"
  ON grades FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id
        AND c.instructor_id = auth.uid()
    )
  );

-- Instructors can create grades for their courses
CREATE POLICY "Instructors can create grades"
  ON grades FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id
        AND c.instructor_id = auth.uid()
    )
  );

-- Instructors can update grades for their courses
CREATE POLICY "Instructors can update grades"
  ON grades FOR UPDATE
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id
        AND c.instructor_id = auth.uid()
    )
  );
```

---

## Helper Functions

```sql
-- Check if user is instructor of a course
CREATE OR REPLACE FUNCTION is_course_instructor(course_id_param UUID)
RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM courses
    WHERE id = course_id_param
      AND instructor_id = auth.uid()
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Check if user is enrolled in a course
CREATE OR REPLACE FUNCTION is_enrolled(course_id_param UUID)
RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM enrollments
    WHERE course_id = course_id_param
      AND student_id = auth.uid()
      AND status = 'active'
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Check user role
CREATE OR REPLACE FUNCTION has_role(role_param TEXT)
RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM profiles
    WHERE id = auth.uid()
      AND role = role_param
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Check if user can grade (instructor or admin)
CREATE OR REPLACE FUNCTION can_grade()
RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM profiles
    WHERE id = auth.uid()
      AND role IN ('instructor', 'admin')
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Usage in policies (simplified)
CREATE POLICY "Simplified instructor policy"
  ON assignments FOR ALL
  USING (is_course_instructor(course_id));

CREATE POLICY "Simplified enrollment check"
  ON assignments FOR SELECT
  USING (is_enrolled(course_id));

CREATE POLICY "Simplified role check"
  ON courses FOR INSERT
  WITH CHECK (has_role('instructor') OR has_role('admin'));
```

---

## Testing RLS Policies

```sql
-- Test as different user roles

-- 1. Test as student
SET ROLE authenticated;
SET request.jwt.claim.sub = 'student-user-id';

-- Try to read courses (should only see published + enrolled)
SELECT * FROM courses;

-- Try to create course (should fail)
INSERT INTO courses (title, instructor_id) VALUES ('Test', auth.uid());
-- Expected: Error - RLS policy violation

-- 2. Test as instructor
SET request.jwt.claim.sub = 'instructor-user-id';

-- Try to read other instructor's courses (should fail for drafts)
SELECT * FROM courses WHERE instructor_id != auth.uid() AND status = 'draft';
-- Expected: Empty result

-- Try to create course (should succeed)
INSERT INTO courses (title, instructor_id) VALUES ('Test', auth.uid());
-- Expected: Success

-- 3. Test as admin
SET request.jwt.claim.sub = 'admin-user-id';

-- Try to read all courses (should succeed)
SELECT * FROM courses;
-- Expected: All courses

-- Reset
RESET ROLE;
```

---

## Debugging RLS Policies

```sql
-- View all policies for a table
SELECT * FROM pg_policies WHERE tablename = 'courses';

-- Temporarily disable RLS for testing (TESTING ONLY!)
ALTER TABLE courses DISABLE ROW LEVEL SECURITY;

-- Re-enable after testing
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;

-- Check if RLS is enabled
SELECT schemaname, tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';

-- See which policies apply to current user
SELECT
  schemaname,
  tablename,
  policyname,
  permissive,
  roles,
  cmd,
  qual,
  with_check
FROM pg_policies
WHERE schemaname = 'public'
ORDER BY tablename, policyname;
```

---

## Common RLS Patterns

### Pattern 1: User Owns Row
```sql
-- Direct ownership
USING (auth.uid() = user_id)

-- Usage: profiles, submissions, user settings
```

### Pattern 2: Public Read
```sql
-- Anyone can read
USING (status = 'published')

-- Usage: published courses, public announcements
```

### Pattern 3: Relationship-Based
```sql
-- Through JOIN
USING (
  EXISTS (
    SELECT 1 FROM related_table
    WHERE related_table.id = this_table.related_id
      AND related_table.user_id = auth.uid()
  )
)

-- Usage: course materials, assignment submissions
```

### Pattern 4: Role-Based
```sql
-- Check user role
USING (
  EXISTS (
    SELECT 1 FROM profiles
    WHERE id = auth.uid() AND role = 'admin'
  )
)

-- Usage: admin features, instructor tools
```

---

## Key Points

### Security
- ✅ Enable RLS on EVERY table
- ✅ Test policies with different user roles
- ✅ Use helper functions for complex logic
- ✅ Audit policies regularly
- ❌ Never disable RLS in production
- ❌ Don't trust client-side checks

### Performance
- ✅ Keep policies simple
- ✅ Index columns used in policies
- ✅ Use helper functions to avoid duplication
- ❌ Don't create overly complex EXISTS clauses

### Best Practices
- ✅ Write policies for each operation (SELECT, INSERT, UPDATE, DELETE)
- ✅ Use `USING` for row visibility
- ✅ Use `WITH CHECK` for insert/update validation
- ✅ Document policy logic
