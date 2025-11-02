# Schema Migrations Complete

Complete guide to schema migrations for CompileForge.

---

## Creating Tables

### Basic Table Creation

```sql
-- supabase/migrations/20241101_create_assignments_table.sql

CREATE TABLE assignments (
  -- Primary key
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),

  -- Foreign keys
  course_id UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,

  -- Required fields
  title TEXT NOT NULL,
  description TEXT,
  instructions TEXT,

  -- Status
  published BOOLEAN NOT NULL DEFAULT FALSE,

  -- Dates
  due_date TIMESTAMPTZ NOT NULL,
  available_from TIMESTAMPTZ,
  available_until TIMESTAMPTZ,

  -- Points
  total_points INTEGER NOT NULL DEFAULT 100
    CHECK (total_points > 0),

  -- Settings
  allow_late_submission BOOLEAN DEFAULT FALSE,
  max_attempts INTEGER CHECK (max_attempts IS NULL OR max_attempts > 0),

  -- Timestamps
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  -- Constraints
  CONSTRAINT title_length CHECK (char_length(title) >= 3),
  CONSTRAINT valid_availability CHECK (
    available_until IS NULL OR
    available_from IS NULL OR
    available_until > available_from
  ),
  CONSTRAINT valid_due_date CHECK (
    due_date > created_at
  )
);

-- Indexes
CREATE INDEX idx_assignments_course ON assignments(course_id);
CREATE INDEX idx_assignments_due_date ON assignments(due_date);
CREATE INDEX idx_assignments_published ON assignments(published)
WHERE published = TRUE;

-- RLS
ALTER TABLE assignments ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Students can read published assignments in enrolled courses"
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

CREATE POLICY "Instructors can manage assignments in own courses"
  ON assignments FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM courses
      WHERE id = assignments.course_id
        AND instructor_id = auth.uid()
    )
  );

-- Trigger
CREATE TRIGGER update_assignments_updated_at
  BEFORE UPDATE ON assignments
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

-- Comments
COMMENT ON TABLE assignments IS 'Course assignments';
COMMENT ON COLUMN assignments.total_points IS 'Maximum points for this assignment';
```

---

## Modifying Tables

### Add Column

```sql
-- Add single column
ALTER TABLE courses
ADD COLUMN difficulty_level TEXT DEFAULT 'beginner'
  CHECK (difficulty_level IN ('beginner', 'intermediate', 'advanced'));

-- Add multiple columns
ALTER TABLE courses
ADD COLUMN prerequisites TEXT[],
ADD COLUMN learning_outcomes TEXT[],
ADD COLUMN estimated_hours INTEGER CHECK (estimated_hours > 0);
```

### Modify Column

```sql
-- Change column type
ALTER TABLE courses
ALTER COLUMN max_students TYPE BIGINT;

-- Add constraint
ALTER TABLE courses
ALTER COLUMN title SET NOT NULL;

-- Remove constraint
ALTER TABLE courses
ALTER COLUMN description DROP NOT NULL;

-- Set default
ALTER TABLE courses
ALTER COLUMN status SET DEFAULT 'draft';

-- Remove default
ALTER TABLE courses
ALTER COLUMN max_students DROP DEFAULT;

-- Rename column
ALTER TABLE courses
RENAME COLUMN max_students TO student_limit;
```

### Drop Column

```sql
-- Drop single column
ALTER TABLE courses
DROP COLUMN IF EXISTS old_field;

-- Drop multiple columns
ALTER TABLE courses
DROP COLUMN old_field1,
DROP COLUMN old_field2;
```

---

## Indexes

### Basic Indexes

```sql
-- Simple index
CREATE INDEX idx_courses_category ON courses(category);

-- Composite index
CREATE INDEX idx_courses_status_created
  ON courses(status, created_at DESC);

-- Partial index (only index subset)
CREATE INDEX idx_courses_published
  ON courses(status, created_at DESC)
  WHERE status = 'published';

-- Unique index
CREATE UNIQUE INDEX idx_profiles_email
  ON profiles(email);

-- Index on expression
CREATE INDEX idx_courses_title_lower
  ON courses(LOWER(title));
```

### Full-Text Search Index

```sql
-- GIN index for full-text search
CREATE INDEX idx_courses_fts
  ON courses USING gin(
    to_tsvector('english', title || ' ' || COALESCE(description, ''))
  );

-- Use in query
SELECT * FROM courses
WHERE to_tsvector('english', title || ' ' || COALESCE(description, ''))
  @@ to_tsquery('english', 'typescript & angular');
```

### Drop Index

```sql
DROP INDEX IF EXISTS idx_courses_old_field;
```

---

## Constraints

### Add Constraints

```sql
-- Check constraint
ALTER TABLE courses
ADD CONSTRAINT valid_dates
  CHECK (end_date IS NULL OR end_date > start_date);

-- Unique constraint
ALTER TABLE courses
ADD CONSTRAINT unique_title_instructor
  UNIQUE (title, instructor_id);

-- Foreign key constraint
ALTER TABLE enrollments
ADD CONSTRAINT fk_course
  FOREIGN KEY (course_id)
  REFERENCES courses(id)
  ON DELETE CASCADE;

-- Primary key (if not set)
ALTER TABLE some_table
ADD PRIMARY KEY (id);
```

### Drop Constraints

```sql
ALTER TABLE courses
DROP CONSTRAINT IF EXISTS old_constraint_name;
```

---

## Foreign Keys

### Add Foreign Keys

```sql
-- Basic foreign key
ALTER TABLE submissions
ADD CONSTRAINT fk_assignment
  FOREIGN KEY (assignment_id)
  REFERENCES assignments(id)
  ON DELETE CASCADE;

-- Foreign key with custom actions
ALTER TABLE enrollments
ADD CONSTRAINT fk_student
  FOREIGN KEY (student_id)
  REFERENCES profiles(id)
  ON DELETE CASCADE
  ON UPDATE CASCADE;

-- Foreign key to multiple columns
ALTER TABLE course_prerequisites
ADD CONSTRAINT fk_prerequisite
  FOREIGN KEY (prerequisite_course_id, prerequisite_version)
  REFERENCES courses(id, version)
  ON DELETE RESTRICT;
```

---

## Enums

### Create Enum

```sql
-- Create enum type
CREATE TYPE course_status AS ENUM ('draft', 'published', 'archived');

-- Use in table
CREATE TABLE courses (
  id UUID PRIMARY KEY,
  status course_status NOT NULL DEFAULT 'draft'
);
```

### Modify Enum

```sql
-- Add value
ALTER TYPE course_status ADD VALUE 'pending_review';

-- Add value at specific position
ALTER TYPE course_status ADD VALUE 'pending_review' BEFORE 'published';
```

### Drop Enum

```sql
-- Must drop all columns using the enum first
ALTER TABLE courses
ALTER COLUMN status TYPE TEXT;

-- Then drop enum
DROP TYPE course_status;
```

---

## Triggers

### Created/Updated Timestamps

```sql
-- Create function (once)
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to table
CREATE TRIGGER update_courses_updated_at
  BEFORE UPDATE ON courses
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

### Audit Trail Trigger

```sql
-- Create audit table
CREATE TABLE audit_log (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  table_name TEXT NOT NULL,
  record_id UUID NOT NULL,
  action TEXT NOT NULL,
  old_data JSONB,
  new_data JSONB,
  changed_by UUID REFERENCES profiles(id),
  changed_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create audit function
CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO audit_log (table_name, record_id, action, old_data, new_data, changed_by)
  VALUES (
    TG_TABLE_NAME,
    COALESCE(NEW.id, OLD.id),
    TG_OP,
    CASE WHEN TG_OP = 'DELETE' THEN row_to_json(OLD) ELSE NULL END,
    CASE WHEN TG_OP IN ('INSERT', 'UPDATE') THEN row_to_json(NEW) ELSE NULL END,
    auth.uid()
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to table
CREATE TRIGGER courses_audit_trigger
  AFTER INSERT OR UPDATE OR DELETE ON courses
  FOR EACH ROW
  EXECUTE FUNCTION audit_trigger();
```

---

## Validation

### Verify Migration

```bash
# After running migration, verify:

# 1. Table exists
psql -c "\d courses"

# 2. Columns correct
psql -c "\d+ courses"

# 3. Indexes created
psql -c "\di+ idx_courses*"

# 4. Constraints working
psql -c "
  INSERT INTO courses (title, instructor_id, category)
  VALUES ('AB', '<uuid>', 'frontend');
" # Should fail due to title_length constraint

# 5. RLS enabled
psql -c "SELECT tablename, rowsecurity FROM pg_tables WHERE tablename = 'courses';"
```

---

## Key Takeaways

✅ Always include indexes for foreign keys
✅ Use constraints for data integrity
✅ Enable RLS on all user-facing tables
✅ Add comments for documentation
✅ Use transactions for multiple changes
✅ Test constraints before deploying
✅ Create indexes for common queries
