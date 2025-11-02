---
name: migration-scripts
description: |
  Database migration management for CompileForge: schema migrations (tables, indexes,
  constraints), data migrations (backfilling, transformations), RLS policy migrations,
  rollback strategies, Supabase migration CLI, migration testing, and validation. Includes
  complete workflows for local testing, staging deployment, and production rollout.
  Triggers on: "migration", "database", "schema", "Supabase migration", "db migration".
---

# Migration Scripts Skill

## Purpose

Manage database schema and data changes safely through version-controlled migrations. Create, test, and deploy migrations for tables, indexes, RLS policies, and data transformations while maintaining the ability to roll back changes if needed.

## When to Use

This Skill activates when:
- Creating database migrations
- User mentions: "migration", "database", "schema", "Supabase migration", "alter table"
- Modifying database schema
- Adding or updating RLS policies
- Backfilling or transforming data
- Rolling back database changes
- Setting up new tables or indexes

## Prerequisites

- Supabase project set up
- Supabase CLI installed
- Understanding of SQL and PostgreSQL
- Knowledge of RLS (Row Level Security)
- Access to database (local, staging, production)

---

## Quick Reference

### Migration Workflow

| Step | Command | Purpose |
|------|---------|---------|
| **1. Create** | `supabase migration new <name>` | Create new migration file |
| **2. Write SQL** | Edit `migrations/xxx_name.sql` | Write migration logic |
| **3. Test Locally** | `supabase db reset` | Apply all migrations locally |
| **4. Verify** | Run queries to check | Validate changes |
| **5. Deploy Staging** | `supabase db push` | Apply to staging |
| **6. Deploy Production** | `supabase db push --db-url <prod>` | Apply to production |

### Migration Types

| Type | Example | When to Use |
|------|---------|-------------|
| **Schema** | CREATE TABLE, ALTER TABLE | Adding/modifying tables |
| **Index** | CREATE INDEX | Performance optimization |
| **RLS** | CREATE POLICY | Security policies |
| **Data** | UPDATE, INSERT | Backfilling, transformations |
| **Function** | CREATE FUNCTION | Stored procedures |
| **Trigger** | CREATE TRIGGER | Automated actions |

**Full Guide**: [examples/complete-migrations.md](examples/complete-migrations.md)

---

## Core Patterns

### Pattern 1: Schema Migration (Create Table)

**When**: Adding a new table to the database

**Create Migration**:
```bash
# Create migration file
supabase migration new create_courses_table

# File created: supabase/migrations/20241101120000_create_courses_table.sql
```

**Migration SQL**:
```sql
-- supabase/migrations/20241101120000_create_courses_table.sql

-- Create courses table
CREATE TABLE courses (
  -- Primary key
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),

  -- Required fields
  title TEXT NOT NULL,
  description TEXT,
  category TEXT NOT NULL,

  -- Foreign keys
  instructor_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,

  -- Status with constraint
  status TEXT NOT NULL DEFAULT 'draft'
    CHECK (status IN ('draft', 'published', 'archived')),

  -- Optional fields
  max_students INTEGER CHECK (max_students > 0),
  start_date TIMESTAMPTZ,
  end_date TIMESTAMPTZ,

  -- Timestamps
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  -- Constraints
  CONSTRAINT title_length CHECK (char_length(title) >= 3 AND char_length(title) <= 100),
  CONSTRAINT valid_dates CHECK (end_date IS NULL OR end_date > start_date)
);

-- Create indexes for common queries
CREATE INDEX idx_courses_instructor ON courses(instructor_id);
CREATE INDEX idx_courses_status_created ON courses(status, created_at DESC);
CREATE INDEX idx_courses_category ON courses(category);

-- Full-text search index
CREATE INDEX idx_courses_search ON courses USING gin(
  to_tsvector('english', title || ' ' || COALESCE(description, ''))
);

-- Enable Row Level Security
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;

-- Create RLS policies
CREATE POLICY "Published courses are public"
  ON courses FOR SELECT
  USING (status = 'published');

CREATE POLICY "Instructors can manage own courses"
  ON courses FOR ALL
  USING (auth.uid() = instructor_id);

-- Create updated_at trigger
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_courses_updated_at
  BEFORE UPDATE ON courses
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

-- Add comment for documentation
COMMENT ON TABLE courses IS 'Stores course information for CompileForge LMS';
```

**Test Migration**:
```bash
# Reset local database (applies all migrations)
supabase db reset

# Verify table created
psql -h localhost -p 54322 -U postgres -d postgres -c "\d courses"

# Test insert
psql -h localhost -p 54322 -U postgres -d postgres -c "
  INSERT INTO courses (title, description, category, instructor_id)
  VALUES ('Test Course', 'Test Description', 'frontend', (SELECT id FROM profiles LIMIT 1));
"

# Test RLS policies
# (need to test with actual auth context)
```

**Key Benefits**:
- ✅ Version controlled schema changes
- ✅ Automatic rollback capability
- ✅ RLS policies included
- ✅ Indexes for performance
- ✅ Constraints for data integrity

**Full Guide**: [schema/schema-migrations.md](schema/schema-migrations.md)

---

### Pattern 2: Modify Existing Table

**When**: Adding columns or modifying existing schema

**Create Migration**:
```bash
supabase migration new add_course_thumbnail
```

**Migration SQL**:
```sql
-- supabase/migrations/20241102120000_add_course_thumbnail.sql

-- Add new column
ALTER TABLE courses
ADD COLUMN thumbnail_url TEXT;

-- Add constraint
ALTER TABLE courses
ADD CONSTRAINT thumbnail_url_format
  CHECK (thumbnail_url IS NULL OR thumbnail_url ~* '^https?://');

-- Create index if needed
CREATE INDEX idx_courses_thumbnail ON courses(thumbnail_url)
WHERE thumbnail_url IS NOT NULL;

-- Backfill default values (if needed)
UPDATE courses
SET thumbnail_url = 'https://placeholder.com/default-course.jpg'
WHERE thumbnail_url IS NULL AND status = 'published';

-- Add comment
COMMENT ON COLUMN courses.thumbnail_url IS 'URL to course thumbnail image';
```

**Rollback Migration** (separate file):
```bash
supabase migration new rollback_add_course_thumbnail
```

```sql
-- supabase/migrations/20241102120001_rollback_add_course_thumbnail.sql

-- Drop index
DROP INDEX IF EXISTS idx_courses_thumbnail;

-- Remove constraint
ALTER TABLE courses
DROP CONSTRAINT IF EXISTS thumbnail_url_format;

-- Drop column
ALTER TABLE courses
DROP COLUMN IF EXISTS thumbnail_url;
```

---

### Pattern 3: Data Migration

**When**: Backfilling, transforming, or cleaning data

**Create Migration**:
```bash
supabase migration new backfill_course_categories
```

**Migration SQL**:
```sql
-- supabase/migrations/20241103120000_backfill_course_categories.sql

-- Backfill missing categories based on course title
UPDATE courses
SET category = CASE
  WHEN LOWER(title) LIKE '%angular%' OR LOWER(title) LIKE '%react%' THEN 'frontend'
  WHEN LOWER(title) LIKE '%node%' OR LOWER(title) LIKE '%nest%' THEN 'backend'
  WHEN LOWER(title) LIKE '%fullstack%' OR LOWER(title) LIKE '%full stack%' THEN 'fullstack'
  WHEN LOWER(title) LIKE '%docker%' OR LOWER(title) LIKE '%kubernetes%' THEN 'devops'
  ELSE 'other'
END
WHERE category IS NULL OR category = '';

-- Archive old draft courses
UPDATE courses
SET status = 'archived'
WHERE status = 'draft'
  AND created_at < NOW() - INTERVAL '1 year';

-- Normalize data
UPDATE courses
SET title = TRIM(title),
    description = TRIM(description)
WHERE title != TRIM(title)
   OR description != TRIM(description);

-- Log changes (create log table if needed)
INSERT INTO migration_logs (migration_name, affected_rows, completed_at)
SELECT
  'backfill_course_categories',
  COUNT(*),
  NOW()
FROM courses
WHERE category IN ('frontend', 'backend', 'fullstack', 'devops', 'other');
```

**Key Considerations**:
- ✅ Use transactions for safety
- ✅ Log changes for audit
- ✅ Test on copy of production data
- ✅ Run during low-traffic periods
- ✅ Monitor for performance impact

**Full Guide**: [data/data-migrations.md](data/data-migrations.md)

---

### Pattern 4: RLS Policy Migration

**When**: Adding or modifying Row Level Security policies

**Create Migration**:
```bash
supabase migration new update_courses_rls
```

**Migration SQL**:
```sql
-- supabase/migrations/20241104120000_update_courses_rls.sql

-- Drop old policies
DROP POLICY IF EXISTS "Published courses are public" ON courses;
DROP POLICY IF EXISTS "Instructors can manage own courses" ON courses;

-- Create improved policies

-- 1. SELECT policy: Students can read enrolled courses
CREATE POLICY "Students can read enrolled or published courses"
  ON courses FOR SELECT
  USING (
    -- Published courses are public
    status = 'published'
    OR
    -- Instructor can see own courses
    instructor_id = auth.uid()
    OR
    -- Students can see enrolled courses
    EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = courses.id
        AND student_id = auth.uid()
        AND status = 'active'
    )
  );

-- 2. INSERT policy: Only instructors can create courses
CREATE POLICY "Instructors can create courses"
  ON courses FOR INSERT
  WITH CHECK (
    instructor_id = auth.uid()
    AND EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
        AND role = 'instructor'
    )
  );

-- 3. UPDATE policy: Instructors can update own courses
CREATE POLICY "Instructors can update own courses"
  ON courses FOR UPDATE
  USING (instructor_id = auth.uid())
  WITH CHECK (instructor_id = auth.uid());

-- 4. DELETE policy: Instructors can delete own courses (if no enrollments)
CREATE POLICY "Instructors can delete own courses without enrollments"
  ON courses FOR DELETE
  USING (
    instructor_id = auth.uid()
    AND NOT EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = courses.id
        AND status = 'active'
    )
  );

-- 5. Admin override: Admins can do anything
CREATE POLICY "Admins have full access"
  ON courses FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM profiles
      WHERE id = auth.uid()
        AND role = 'admin'
    )
  );
```

**Test RLS Policies**:
```sql
-- Test as instructor
SET request.jwt.claims.sub = '<instructor-uuid>';
SELECT * FROM courses WHERE instructor_id = auth.uid();

-- Test as student
SET request.jwt.claims.sub = '<student-uuid>';
SELECT * FROM courses; -- Should only see published + enrolled

-- Test as admin
SET request.jwt.claims.sub = '<admin-uuid>';
SELECT * FROM courses; -- Should see all
```

**Full Guide**: [rls/rls-migrations.md](rls/rls-migrations.md)

---

### Pattern 5: Complex Migration with Transactions

**When**: Multiple related changes that must succeed together

**Create Migration**:
```bash
supabase migration new refactor_enrollment_system
```

**Migration SQL**:
```sql
-- supabase/migrations/20241105120000_refactor_enrollment_system.sql

BEGIN;

-- 1. Add new columns
ALTER TABLE enrollments
ADD COLUMN enrolled_at TIMESTAMPTZ DEFAULT NOW(),
ADD COLUMN completed_at TIMESTAMPTZ,
ADD COLUMN progress INTEGER DEFAULT 0 CHECK (progress >= 0 AND progress <= 100);

-- 2. Backfill enrolled_at from created_at
UPDATE enrollments
SET enrolled_at = created_at
WHERE enrolled_at IS NULL;

-- 3. Create index
CREATE INDEX idx_enrollments_progress ON enrollments(progress);

-- 4. Update RLS policies
DROP POLICY IF EXISTS "Students can read own enrollments" ON enrollments;

CREATE POLICY "Students can read own enrollments"
  ON enrollments FOR SELECT
  USING (student_id = auth.uid());

-- 5. Create trigger for progress updates
CREATE OR REPLACE FUNCTION update_enrollment_completion()
RETURNS TRIGGER AS $$
BEGIN
  IF NEW.progress = 100 AND OLD.progress < 100 THEN
    NEW.completed_at = NOW();
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER enrollment_completion_trigger
  BEFORE UPDATE ON enrollments
  FOR EACH ROW
  EXECUTE FUNCTION update_enrollment_completion();

-- 6. Verify changes
DO $$
DECLARE
  enrollment_count INTEGER;
BEGIN
  SELECT COUNT(*) INTO enrollment_count
  FROM enrollments
  WHERE enrolled_at IS NOT NULL;

  IF enrollment_count = 0 THEN
    RAISE EXCEPTION 'Migration failed: No enrollments have enrolled_at set';
  END IF;

  RAISE NOTICE 'Migration successful: % enrollments updated', enrollment_count;
END;
$$;

COMMIT;
```

**Key Benefits**:
- ✅ All changes succeed or fail together
- ✅ Validation before commit
- ✅ Clear rollback point
- ✅ Safe for production

---

## Decision Trees

### What Type of Migration?

```
What are you changing?
├─ Table structure → Schema migration (CREATE/ALTER TABLE)
├─ Existing data → Data migration (UPDATE/INSERT)
├─ Access control → RLS migration (CREATE/DROP POLICY)
├─ Performance → Index migration (CREATE INDEX)
└─ Multiple related changes → Transaction migration (BEGIN/COMMIT)
```

---

## Validation Checklist

Before deploying migration:

### Pre-Deployment
- [ ] Migration tested locally
- [ ] Rollback script created
- [ ] Data backed up
- [ ] Low-traffic time scheduled
- [ ] Team notified
- [ ] Validation queries prepared

### Post-Deployment
- [ ] All tables exist
- [ ] Indexes created
- [ ] RLS policies working
- [ ] Data integrity maintained
- [ ] Application still works
- [ ] Performance acceptable

---

## Common Issues & Solutions

### Issue 1: "Migration fails on production but works locally"

**Problem**: Different data in production causes migration to fail

**Solution**:
```sql
-- Add conditional logic
UPDATE courses
SET category = 'other'
WHERE category IS NULL OR category = '';

-- Use WHERE clause to avoid errors
ALTER TABLE courses
ALTER COLUMN category SET NOT NULL;
-- Only after ensuring no NULL values exist
```

---

### Issue 2: "RLS policy blocking legitimate access"

**Problem**: Too restrictive RLS policy

**Solution**:
```sql
-- Test policies before dropping old ones
CREATE POLICY "new_policy_name" ...;

-- Compare results
SELECT * FROM courses; -- Test with old policy
-- vs
SELECT * FROM courses; -- Test with new policy

-- Only drop old policy if new one works
DROP POLICY "old_policy_name" ON courses;
```

---

## Integration with Other Skills

### With supabase-integration (Skill 9)
- RLS policies for multi-tenant security
- Database schema for Supabase features

### With security-validation (Skill 4)
- RLS policies as security layer
- Data validation constraints

---

## Tips & Best Practices

### Migration Writing
✅ One logical change per migration
✅ Use descriptive migration names
✅ Include comments in SQL
✅ Add validation checks
✅ Use transactions for safety
❌ Don't mix schema and data migrations
❌ Don't skip testing locally

### Deployment
✅ Always test locally first
✅ Deploy to staging before production
✅ Schedule during low-traffic times
✅ Have rollback plan ready
✅ Monitor after deployment
❌ Don't deploy on Friday afternoons
❌ Don't skip backups

### Rollback
✅ Create rollback migration
✅ Test rollback locally
✅ Document rollback steps
✅ Keep rollback simple
❌ Don't delete rollback migrations
❌ Don't assume rollback is automatic

---

## Additional Resources

### Schema Migrations
- [Schema Migrations](schema/schema-migrations.md) - Tables, indexes, constraints

### Data Migrations
- [Data Migrations](data/data-migrations.md) - Backfilling, transformations

### RLS Migrations
- [RLS Migrations](rls/rls-migrations.md) - Security policies

### Examples
- [Complete Migrations](examples/complete-migrations.md) - End-to-end examples

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: supabase-integration, security-validation, nx-monorepo-compliance
