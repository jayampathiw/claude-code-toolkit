# Data Migrations Complete

Complete guide to data migrations for CompileForge.

---

## Backfilling Data

### Simple Backfill

```sql
-- supabase/migrations/20241102_backfill_course_defaults.sql

-- Set default values for NULL fields
UPDATE courses
SET max_students = 30
WHERE max_students IS NULL;

-- Set default based on other fields
UPDATE courses
SET difficulty_level = 'beginner'
WHERE difficulty_level IS NULL
  AND created_at > NOW() - INTERVAL '6 months';
```

### Conditional Backfill

```sql
-- Backfill based on conditions
UPDATE courses
SET category = CASE
  WHEN LOWER(title) LIKE '%angular%' OR LOWER(title) LIKE '%react%' THEN 'frontend'
  WHEN LOWER(title) LIKE '%node%' OR LOWER(title) LIKE '%nest%' THEN 'backend'
  WHEN LOWER(title) LIKE '%fullstack%' THEN 'fullstack'
  WHEN LOWER(title) LIKE '%docker%' OR LOWER(title) LIKE '%kubernetes%' THEN 'devops'
  ELSE 'general'
END
WHERE category IS NULL OR category = '';

-- Set status based on dates
UPDATE courses
SET status = CASE
  WHEN end_date < NOW() THEN 'archived'
  WHEN start_date > NOW() THEN 'upcoming'
  ELSE 'active'
END
WHERE status = 'draft';
```

---

## Data Transformations

### Normalize Data

```sql
-- Trim whitespace
UPDATE courses
SET
  title = TRIM(title),
  description = TRIM(description)
WHERE
  title != TRIM(title)
  OR description != TRIM(description);

-- Lowercase emails
UPDATE profiles
SET email = LOWER(email)
WHERE email != LOWER(email);

-- Format phone numbers
UPDATE profiles
SET phone = REGEXP_REPLACE(phone, '[^0-9]', '', 'g')
WHERE phone ~ '[^0-9]';
```

### Split/Merge Data

```sql
-- Split comma-separated values into array
UPDATE courses
SET prerequisites = string_to_array(prerequisites_csv, ',')
WHERE prerequisites_csv IS NOT NULL;

-- Merge arrays into single value
UPDATE courses
SET tags_csv = array_to_string(tags, ', ')
WHERE tags IS NOT NULL;
```

---

## Data Migration with Joins

### Update from Related Table

```sql
-- Update enrollment count in courses
UPDATE courses c
SET enrollment_count = (
  SELECT COUNT(*)
  FROM enrollments e
  WHERE e.course_id = c.id
    AND e.status = 'active'
);

-- Update student GPA from submissions
UPDATE profiles p
SET gpa = (
  SELECT AVG(s.grade)
  FROM submissions s
  WHERE s.student_id = p.id
    AND s.grade IS NOT NULL
)
WHERE p.role = 'student';
```

---

## Batch Processing

### Process in Batches

```sql
-- For large tables, process in batches
DO $$
DECLARE
  batch_size INTEGER := 1000;
  offset_val INTEGER := 0;
  rows_updated INTEGER;
BEGIN
  LOOP
    -- Update batch
    UPDATE courses
    SET updated_at = NOW()
    WHERE id IN (
      SELECT id FROM courses
      ORDER BY id
      LIMIT batch_size
      OFFSET offset_val
    );

    GET DIAGNOSTICS rows_updated = ROW_COUNT;

    -- Exit if no more rows
    EXIT WHEN rows_updated = 0;

    -- Increment offset
    offset_val := offset_val + batch_size;

    -- Log progress
    RAISE NOTICE 'Processed % rows', offset_val;

    -- Small delay to avoid overloading
    PERFORM pg_sleep(0.1);
  END LOOP;
END $$;
```

---

## Safe Data Migration Pattern

### Migration with Validation

```sql
-- supabase/migrations/20241103_migrate_course_pricing.sql

BEGIN;

-- 1. Add new column
ALTER TABLE courses
ADD COLUMN price_cents INTEGER CHECK (price_cents >= 0);

-- 2. Migrate data from old column
UPDATE courses
SET price_cents = ROUND(price * 100)::INTEGER
WHERE price IS NOT NULL;

-- 3. Verify migration
DO $$
DECLARE
  mismatch_count INTEGER;
BEGIN
  SELECT COUNT(*) INTO mismatch_count
  FROM courses
  WHERE price IS NOT NULL
    AND price_cents != ROUND(price * 100)::INTEGER;

  IF mismatch_count > 0 THEN
    RAISE EXCEPTION 'Data migration verification failed: % mismatches', mismatch_count;
  END IF;

  RAISE NOTICE 'Data migration verified successfully';
END $$;

-- 4. Make new column NOT NULL (after verifying)
ALTER TABLE courses
ALTER COLUMN price_cents SET NOT NULL;

-- 5. Drop old column (only after confirming in production)
-- ALTER TABLE courses DROP COLUMN price;

COMMIT;
```

---

## Archiving Old Data

### Archive to Separate Table

```sql
-- Create archive table
CREATE TABLE courses_archive (LIKE courses INCLUDING ALL);

-- Move old data
INSERT INTO courses_archive
SELECT * FROM courses
WHERE status = 'archived'
  AND updated_at < NOW() - INTERVAL '2 years';

-- Delete from main table
DELETE FROM courses
WHERE id IN (SELECT id FROM courses_archive);

-- Verify
SELECT
  'active' AS table_name,
  COUNT(*) AS count
FROM courses
UNION ALL
SELECT
  'archive' AS table_name,
  COUNT(*) AS count
FROM courses_archive;
```

---

## Data Cleanup

### Remove Duplicates

```sql
-- Find duplicates
SELECT email, COUNT(*) as count
FROM profiles
GROUP BY email
HAVING COUNT(*) > 1;

-- Keep only oldest record
DELETE FROM profiles p1
WHERE EXISTS (
  SELECT 1 FROM profiles p2
  WHERE p2.email = p1.email
    AND p2.created_at < p1.created_at
);

-- Or use window function
DELETE FROM profiles
WHERE id NOT IN (
  SELECT DISTINCT ON (email) id
  FROM profiles
  ORDER BY email, created_at
);
```

### Remove Orphaned Records

```sql
-- Find orphaned enrollments (no matching course)
SELECT e.id, e.course_id
FROM enrollments e
LEFT JOIN courses c ON e.course_id = c.id
WHERE c.id IS NULL;

-- Delete orphaned records
DELETE FROM enrollments
WHERE course_id NOT IN (SELECT id FROM courses);

-- Or use NOT EXISTS
DELETE FROM enrollments e
WHERE NOT EXISTS (
  SELECT 1 FROM courses c
  WHERE c.id = e.course_id
);
```

---

## Logging Data Changes

### Create Migration Log

```sql
-- Create log table
CREATE TABLE IF NOT EXISTS migration_logs (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  migration_name TEXT NOT NULL,
  operation TEXT NOT NULL,
  affected_rows INTEGER,
  details JSONB,
  executed_at TIMESTAMPTZ DEFAULT NOW()
);

-- Log changes in migration
DO $$
DECLARE
  affected INTEGER;
BEGIN
  -- Perform update
  UPDATE courses
  SET status = 'archived'
  WHERE created_at < NOW() - INTERVAL '2 years'
    AND status = 'draft';

  GET DIAGNOSTICS affected = ROW_COUNT;

  -- Log result
  INSERT INTO migration_logs (migration_name, operation, affected_rows, details)
  VALUES (
    'archive_old_drafts',
    'UPDATE',
    affected,
    jsonb_build_object(
      'condition', 'created_at < NOW() - INTERVAL 2 years',
      'old_status', 'draft',
      'new_status', 'archived'
    )
  );

  RAISE NOTICE 'Archived % courses', affected;
END $$;
```

---

## Rollback Data Migration

### Reversible Data Migration

```sql
-- Migration: supabase/migrations/20241104_update_enrollment_status.sql

-- Store original values before changing
CREATE TEMP TABLE enrollment_backup AS
SELECT id, status
FROM enrollments
WHERE status = 'pending';

-- Update data
UPDATE enrollments
SET status = 'active'
WHERE status = 'pending'
  AND created_at < NOW() - INTERVAL '7 days';

-- Rollback: supabase/migrations/20241104_rollback_enrollment_status.sql

-- Restore from backup (if exists in same transaction)
UPDATE enrollments e
SET status = b.status
FROM enrollment_backup b
WHERE e.id = b.id;
```

---

## Performance Considerations

### Optimize Large Updates

```sql
-- Create index before large update
CREATE INDEX CONCURRENTLY idx_temp_courses_category
  ON courses(category)
  WHERE category IS NULL;

-- Perform update
UPDATE courses
SET category = 'general'
WHERE category IS NULL;

-- Drop temporary index
DROP INDEX idx_temp_courses_category;

-- Or disable triggers temporarily
ALTER TABLE courses DISABLE TRIGGER ALL;

-- Perform bulk update
UPDATE courses SET updated_at = NOW();

-- Re-enable triggers
ALTER TABLE courses ENABLE TRIGGER ALL;
```

---

## Verification Queries

### Post-Migration Checks

```bash
# Count affected rows
psql -c "SELECT COUNT(*) FROM courses WHERE category = 'general';"

# Check for NULL values
psql -c "SELECT COUNT(*) FROM courses WHERE category IS NULL;"

# Verify constraints
psql -c "SELECT * FROM courses WHERE price_cents < 0 LIMIT 10;"

# Check data integrity
psql -c "
  SELECT COUNT(*) as orphaned
  FROM enrollments e
  LEFT JOIN courses c ON e.course_id = c.id
  WHERE c.id IS NULL;
"

# Compare before/after counts
psql -c "SELECT COUNT(*), status FROM courses GROUP BY status;"
```

---

## Key Takeaways

✅ Always use transactions for safety
✅ Validate data before and after migration
✅ Log changes for audit trail
✅ Process large datasets in batches
✅ Create backups before destructive changes
✅ Test on copy of production data first
✅ Monitor performance during migration
