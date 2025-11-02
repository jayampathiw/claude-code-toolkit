# Complete Migration Examples

End-to-end migration workflows for CompileForge.

---

## Example 1: Add New Feature (Course Prerequisites)

### Step 1: Create Migration

```bash
supabase migration new add_course_prerequisites
```

### Step 2: Write SQL

```sql
-- supabase/migrations/20241106_add_course_prerequisites.sql

BEGIN;

-- 1. Add prerequisites column
ALTER TABLE courses
ADD COLUMN prerequisites UUID[] DEFAULT '{}';

-- 2. Create prerequisite constraints
ALTER TABLE courses
ADD CONSTRAINT valid_prerequisites
  CHECK (
    prerequisites IS NULL
    OR array_length(prerequisites, 1) <= 5
  );

-- 3. Create index
CREATE INDEX idx_courses_prerequisites
  ON courses USING gin(prerequisites);

-- 4. Add RLS policy for prerequisite checking
CREATE OR REPLACE FUNCTION check_prerequisites(course_uuid UUID, student_uuid UUID)
RETURNS BOOLEAN AS $$
DECLARE
  prereq UUID;
  has_prereq BOOLEAN;
BEGIN
  -- Get all prerequisites
  FOR prereq IN
    SELECT unnest(prerequisites)
    FROM courses
    WHERE id = course_uuid
  LOOP
    -- Check if student completed prerequisite
    SELECT EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = prereq
        AND student_id = student_uuid
        AND status = 'completed'
    ) INTO has_prereq;

    -- Return false if any prerequisite not met
    IF NOT has_prereq THEN
      RETURN FALSE;
    END IF;
  END LOOP;

  -- All prerequisites met
  RETURN TRUE;
END;
$$ LANGUAGE plpgsql;

-- 5. Update enrollment policy
DROP POLICY IF EXISTS "Students can enroll in courses" ON enrollments;

CREATE POLICY "Students can enroll in courses"
  ON enrollments FOR INSERT
  WITH CHECK (
    student_id = auth.uid()
    AND EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND status = 'published'
        AND (
          max_students IS NULL
          OR (
            SELECT COUNT(*)
            FROM enrollments
            WHERE course_id = courses.id
              AND status = 'active'
          ) < max_students
        )
        AND check_prerequisites(course_id, auth.uid())
    )
  );

-- 6. Verify
DO $$
DECLARE
  courses_count INTEGER;
BEGIN
  SELECT COUNT(*) INTO courses_count
  FROM information_schema.columns
  WHERE table_name = 'courses'
    AND column_name = 'prerequisites';

  IF courses_count = 0 THEN
    RAISE EXCEPTION 'Migration failed: prerequisites column not created';
  END IF;

  RAISE NOTICE 'Migration successful';
END $$;

COMMIT;
```

### Step 3: Test Locally

```bash
# Apply migration
supabase db reset

# Test insert
psql -h localhost -p 54322 -U postgres -d postgres -c "
  INSERT INTO courses (title, instructor_id, category, prerequisites)
  VALUES (
    'Advanced Angular',
    (SELECT id FROM profiles WHERE role = 'instructor' LIMIT 1),
    'frontend',
    ARRAY[
      (SELECT id FROM courses WHERE title = 'Angular Basics' LIMIT 1)
    ]::UUID[]
  );
"

# Test prerequisite check
psql -h localhost -p 54322 -U postgres -d postgres -c "
  SELECT check_prerequisites(
    (SELECT id FROM courses WHERE title = 'Advanced Angular'),
    (SELECT id FROM profiles WHERE role = 'student' LIMIT 1)
  );
"
```

### Step 4: Create Rollback

```bash
supabase migration new rollback_course_prerequisites
```

```sql
-- supabase/migrations/20241106_rollback_course_prerequisites.sql

BEGIN;

-- Drop function
DROP FUNCTION IF EXISTS check_prerequisites(UUID, UUID);

-- Restore old policy
DROP POLICY IF EXISTS "Students can enroll in courses" ON enrollments;

CREATE POLICY "Students can enroll in courses"
  ON enrollments FOR INSERT
  WITH CHECK (
    student_id = auth.uid()
    AND EXISTS (
      SELECT 1 FROM courses
      WHERE id = course_id
        AND status = 'published'
    )
  );

-- Drop index
DROP INDEX IF EXISTS idx_courses_prerequisites;

-- Remove constraint
ALTER TABLE courses
DROP CONSTRAINT IF EXISTS valid_prerequisites;

-- Drop column
ALTER TABLE courses
DROP COLUMN IF EXISTS prerequisites;

COMMIT;
```

---

## Example 2: Refactor Table Structure

### Migration: Split Name Field

```bash
supabase migration new split_profile_name_fields
```

```sql
-- supabase/migrations/20241107_split_profile_name_fields.sql

BEGIN;

-- 1. Add new columns
ALTER TABLE profiles
ADD COLUMN first_name TEXT,
ADD COLUMN last_name TEXT;

-- 2. Migrate data from full name
UPDATE profiles
SET
  first_name = split_part(name, ' ', 1),
  last_name = CASE
    WHEN array_length(string_to_array(name, ' '), 1) > 1
    THEN substring(name from position(' ' in name) + 1)
    ELSE ''
  END
WHERE name IS NOT NULL;

-- 3. Verify migration
DO $$
DECLARE
  null_count INTEGER;
BEGIN
  SELECT COUNT(*) INTO null_count
  FROM profiles
  WHERE name IS NOT NULL
    AND (first_name IS NULL OR last_name IS NULL);

  IF null_count > 0 THEN
    RAISE EXCEPTION 'Migration failed: % profiles have NULL names', null_count;
  END IF;
END $$;

-- 4. Add constraints
ALTER TABLE profiles
ALTER COLUMN first_name SET NOT NULL,
ADD CONSTRAINT first_name_length CHECK (char_length(first_name) >= 1);

-- 5. Create computed column for full name
ALTER TABLE profiles
ADD COLUMN full_name TEXT
GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED;

-- 6. Create index
CREATE INDEX idx_profiles_full_name ON profiles(full_name);

-- 7. Drop old column (after verifying in production)
-- ALTER TABLE profiles DROP COLUMN name;

COMMIT;
```

---

## Example 3: Add Soft Delete

### Migration

```bash
supabase migration new add_soft_delete_to_courses
```

```sql
-- supabase/migrations/20241108_add_soft_delete_to_courses.sql

BEGIN;

-- 1. Add deleted_at column
ALTER TABLE courses
ADD COLUMN deleted_at TIMESTAMPTZ;

-- 2. Create index for non-deleted records
CREATE INDEX idx_courses_not_deleted
  ON courses(id)
  WHERE deleted_at IS NULL;

-- 3. Update policies to exclude deleted
DROP POLICY IF EXISTS "Published courses are public" ON courses;

CREATE POLICY "Published courses are public"
  ON courses FOR SELECT
  USING (
    status = 'published'
    AND deleted_at IS NULL
  );

DROP POLICY IF EXISTS "Instructors can manage own courses" ON courses;

CREATE POLICY "Instructors can see own courses including deleted"
  ON courses FOR SELECT
  USING (instructor_id = auth.uid());

CREATE POLICY "Instructors can update own courses"
  ON courses FOR UPDATE
  USING (
    instructor_id = auth.uid()
    AND deleted_at IS NULL
  );

-- 4. Create soft delete function
CREATE OR REPLACE FUNCTION soft_delete_course(course_uuid UUID)
RETURNS VOID AS $$
BEGIN
  UPDATE courses
  SET deleted_at = NOW()
  WHERE id = course_uuid
    AND instructor_id = auth.uid()
    AND deleted_at IS NULL;

  IF NOT FOUND THEN
    RAISE EXCEPTION 'Course not found or already deleted';
  END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- 5. Create restore function
CREATE OR REPLACE FUNCTION restore_course(course_uuid UUID)
RETURNS VOID AS $$
BEGIN
  UPDATE courses
  SET deleted_at = NULL
  WHERE id = course_uuid
    AND instructor_id = auth.uid()
    AND deleted_at IS NOT NULL;

  IF NOT FOUND THEN
    RAISE EXCEPTION 'Course not found or not deleted';
  END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

COMMIT;
```

---

## Example 4: Complex Multi-Table Migration

### Migration: Add Grading Rubric System

```bash
supabase migration new add_grading_rubric_system
```

```sql
-- supabase/migrations/20241109_add_grading_rubric_system.sql

BEGIN;

-- 1. Create rubric table
CREATE TABLE rubrics (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  assignment_id UUID NOT NULL REFERENCES assignments(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  total_points INTEGER NOT NULL CHECK (total_points > 0),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 2. Create rubric criteria table
CREATE TABLE rubric_criteria (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  rubric_id UUID NOT NULL REFERENCES rubrics(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  description TEXT,
  max_points INTEGER NOT NULL CHECK (max_points > 0),
  order_index INTEGER NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 3. Create criteria grades table
CREATE TABLE criteria_grades (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  submission_id UUID NOT NULL REFERENCES submissions(id) ON DELETE CASCADE,
  criteria_id UUID NOT NULL REFERENCES rubric_criteria(id) ON DELETE CASCADE,
  points_earned INTEGER NOT NULL CHECK (points_earned >= 0),
  feedback TEXT,
  graded_by UUID REFERENCES profiles(id),
  graded_at TIMESTAMPTZ DEFAULT NOW(),

  UNIQUE(submission_id, criteria_id)
);

-- 4. Create indexes
CREATE INDEX idx_rubrics_assignment ON rubrics(assignment_id);
CREATE INDEX idx_rubric_criteria_rubric ON rubric_criteria(rubric_id);
CREATE INDEX idx_criteria_grades_submission ON criteria_grades(submission_id);

-- 5. Enable RLS
ALTER TABLE rubrics ENABLE ROW LEVEL SECURITY;
ALTER TABLE rubric_criteria ENABLE ROW LEVEL SECURITY;
ALTER TABLE criteria_grades ENABLE ROW LEVEL SECURITY;

-- 6. Create RLS policies
CREATE POLICY "Students can read rubrics for enrolled courses"
  ON rubrics FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN enrollments e ON e.course_id = a.course_id
      WHERE a.id = rubrics.assignment_id
        AND e.student_id = auth.uid()
    )
  );

CREATE POLICY "Instructors can manage rubrics"
  ON rubrics FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = rubrics.assignment_id
        AND c.instructor_id = auth.uid()
    )
  );

-- Similar policies for rubric_criteria and criteria_grades...

-- 7. Create function to calculate total grade
CREATE OR REPLACE FUNCTION calculate_submission_grade(submission_uuid UUID)
RETURNS INTEGER AS $$
DECLARE
  total INTEGER;
BEGIN
  SELECT SUM(points_earned) INTO total
  FROM criteria_grades
  WHERE submission_id = submission_uuid;

  RETURN COALESCE(total, 0);
END;
$$ LANGUAGE plpgsql;

-- 8. Create trigger to update submission grade
CREATE OR REPLACE FUNCTION update_submission_grade()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE submissions
  SET
    grade = calculate_submission_grade(NEW.submission_id),
    updated_at = NOW()
  WHERE id = NEW.submission_id;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER criteria_grade_update
  AFTER INSERT OR UPDATE OR DELETE ON criteria_grades
  FOR EACH ROW
  EXECUTE FUNCTION update_submission_grade();

COMMIT;
```

---

## Deployment Checklist

```bash
# 1. Test locally
supabase db reset
# Run tests
# Verify schema
# Check RLS policies

# 2. Deploy to staging
supabase db push --db-url $STAGING_DATABASE_URL
# Run integration tests
# Verify with staging data

# 3. Backup production
pg_dump -h $PROD_HOST -U $PROD_USER -d $PROD_DB > backup_$(date +%Y%m%d_%H%M%S).sql

# 4. Deploy to production
supabase db push --db-url $PRODUCTION_DATABASE_URL

# 5. Verify production
psql $PRODUCTION_DATABASE_URL -c "\d courses"
psql $PRODUCTION_DATABASE_URL -c "SELECT COUNT(*) FROM courses;"

# 6. Monitor logs
# Check for errors
# Monitor performance
```

---

## Key Takeaways

✅ Test migrations thoroughly locally
✅ Always create rollback migrations
✅ Use transactions for atomicity
✅ Verify data after migration
✅ Backup before production deploy
✅ Monitor after deployment
✅ Document complex migrations
