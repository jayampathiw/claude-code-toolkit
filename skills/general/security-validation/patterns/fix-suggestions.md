# Security Fix Suggestions

Quick fixes for common security issues detected by validation.

## Critical Fixes

### 1. Exposed API Key

**Detection**: `STRIPE_SECRET_KEY_HERE found in code (example)

**Immediate Actions**:
```bash
# 1. Remove from git history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/file.ts" HEAD

# 2. Force push (if not pushed publicly yet)
git push origin --force --all

# 3. Rotate the key immediately
# Go to provider dashboard and generate new key

# 4. Add to .env
echo "STRIPE_SECRET_KEY=STRIPE_SECRET_KEY_HERE" >> .env
echo ".env" >> .gitignore

# 5. Update code
```

**Code Fix**:
```typescript
// Before
const apiKey = 'STRIPE_SECRET_KEY_HERE'; // Never hardcode!

// After
const apiKey = process.env.STRIPE_SECRET_KEY;
if (!apiKey) {
  throw new Error('STRIPE_SECRET_KEY not configured');
}
```

---

### 2. SQL Injection

**Detection**: String interpolation in SQL query

**Fix**:
```typescript
// Before (VULNERABLE)
async getUserByEmail(email: string) {
  const query = `SELECT * FROM users WHERE email = '${email}'`;
  return this.db.query(query);
}

// After (SAFE) - Option 1: Parameterized query
async getUserByEmail(email: string) {
  return this.db.query(
    'SELECT * FROM users WHERE email = $1',
    [email]
  );
}

// After (SAFE) - Option 2: Supabase client
async getUserByEmail(email: string) {
  return supabase
    .from('users')
    .select('*')
    .eq('email', email)
    .single();
}
```

---

### 3. XSS Vulnerability

**Detection**: `[innerHTML]` without sanitization

**Fix**:
```typescript
// Before (VULNERABLE)
@Component({
  template: `<div [innerHTML]="userContent"></div>`
})
export class Component {
  userContent = this.getUserInput();
}

// After (SAFE) - Option 1: DOMPurify
import DOMPurify from 'isomorphic-dompurify';

@Component({
  template: `<div [innerHTML]="sanitizedContent"></div>`
})
export class Component {
  private rawContent = this.getUserInput();
  sanitizedContent = DOMPurify.sanitize(this.rawContent);
}

// After (SAFER) - Option 2: Text interpolation
@Component({
  template: `<div>{{ userContent }}</div>`
})
export class Component {
  userContent = this.getUserInput(); // Auto-escaped
}
```

---

### 4. Missing Authentication

**Detection**: Controller without `@UseGuards`

**Fix**:
```typescript
// Before (VULNERABLE)
@Controller('api/grades')
export class GradesController {
  @Get(':studentId')
  getGrades(@Param('studentId') id: string) {
    return this.gradesService.find(id);
  }
}

// After (PROTECTED)
import { JwtAuthGuard } from '@/guards';

@Controller('api/grades')
@UseGuards(JwtAuthGuard) // Protect all endpoints
export class GradesController {
  @Get(':studentId')
  getGrades(@Param('studentId') id: string) {
    return this.gradesService.find(id);
  }
}
```

---

### 5. Missing RLS Policy

**Detection**: Table without Row Level Security

**Fix**:
```sql
-- Before (VULNERABLE)
CREATE TABLE courses (
  id UUID PRIMARY KEY,
  title TEXT,
  instructor_id UUID
);

-- After (PROTECTED)
CREATE TABLE courses (
  id UUID PRIMARY KEY,
  title TEXT,
  instructor_id UUID
);

-- Enable RLS
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;

-- Add policies
CREATE POLICY "Users can view published courses"
  ON courses FOR SELECT
  USING (status = 'published' OR instructor_id = auth.uid());

CREATE POLICY "Instructors manage own courses"
  ON courses FOR ALL
  USING (instructor_id = auth.uid());

-- Verify
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public' AND tablename = 'courses';
```

---

## High Priority Fixes

### 6. Missing Input Validation

**Detection**: `@Body() data: any`

**Fix**:
```typescript
// Before
@Post('create')
create(@Body() data: any) {
  return this.service.create(data);
}

// After - Zod validation
import { z } from 'zod';

const CreateSchema = z.object({
  title: z.string().min(3).max(100),
  credits: z.number().int().min(1).max(10),
});

@Post('create')
create(@Body() data: unknown) {
  const validated = CreateSchema.parse(data);
  return this.service.create(validated);
}
```

---

### 7. Missing CSRF Protection

**Detection**: POST/PUT/DELETE without CSRF guard

**Fix**:
```typescript
// Before
@Controller('api/users')
export class UserController {
  @Post()
  create(@Body() data: CreateUserDto) {
    return this.service.create(data);
  }
}

// After
import { CsrfGuard } from '@nestjs/common';

@Controller('api/users')
@UseGuards(CsrfGuard)
export class UserController {
  @Post()
  create(@Body() data: CreateUserDto) {
    return this.service.create(data);
  }
}
```

---

### 8. Wrong Tech Stack

**Detection**: `import React from 'react'`

**Fix**:
```typescript
// Before (WRONG)
import React from 'react';
import { useState } from 'react';

export function Component() {
  const [count, setCount] = useState(0);
  return <div>{count}</div>;
}

// After (CORRECT)
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-component',
  standalone: true,
  template: `<div>{{ count() }}</div>`
})
export class AppComponent {
  count = signal(0);
}
```

---

## Medium Priority Fixes

### 9. Hardcoded Password

**Detection**: `password = 'MyPassword123'`

**Fix**:
```typescript
// Before
const dbConfig = {
  host: 'localhost',
  password: 'MyPassword123',
};

// After
const dbConfig = {
  host: process.env.DB_HOST || 'localhost',
  password: process.env.DB_PASSWORD,
};

// Validate environment variables
if (!dbConfig.password) {
  throw new Error('DB_PASSWORD environment variable required');
}
```

---

### 10. No Change Detection Strategy

**Detection**: Component without `changeDetection`

**Fix**:
```typescript
// Before
@Component({
  selector: 'app-list',
  template: `...`
})
export class ListComponent {}

// After
@Component({
  selector: 'app-list',
  changeDetection: ChangeDetectionStrategy.OnPush,
  standalone: true,
  template: `...`
})
export class ListComponent {
  items = signal<Item[]>([]);
}
```

---

## Low Priority Fixes (Auto-Fixable)

### 11. Console.log Statements

**Detection**: `console.log(...)`

**Auto-Fix**:
```bash
# Remove all console statements
pnpm nx run-many --target=lint --all --fix
# Or manually:
# Find: console\.(log|warn|error|info)\(.*\);?
# Replace: (empty)
```

**Manual Fix**:
```typescript
// Before
console.log('Loading data...');

// After - NestJS logger
import { Logger } from '@nestjs/common';

export class Service {
  private readonly logger = new Logger(Service.name);

  loadData() {
    this.logger.log('Loading data');
  }
}

// After - Angular (development only)
if (!environment.production) {
  console.log('Debug info');
}
```

---

### 12. TODO Comments

**Detection**: `// TODO: ...`

**Fix**:
```typescript
// Before
// TODO: Add validation

// After - Option 1: Implement
const validated = schema.parse(data);

// After - Option 2: Create GitHub issue
// See issue #123 for planned validation improvements
```

---

### 13. Missing Foreign Key Index

**Detection**: Foreign key without index

**Auto-Fix**:
```sql
-- Add index for all foreign keys
CREATE INDEX idx_table_column_id ON table_name(column_id);

-- Script to find missing indexes:
SELECT
  tc.table_name,
  kcu.column_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
  ON tc.constraint_name = kcu.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY'
  AND NOT EXISTS (
    SELECT 1 FROM pg_indexes
    WHERE tablename = tc.table_name
      AND indexdef LIKE '%' || kcu.column_name || '%'
  );
```

---

## Automated Fix Script

```bash
#!/bin/bash
# Auto-fix safe issues

echo "Running automated security fixes..."

# 1. Remove console statements
echo "Removing console.log statements..."
pnpm nx run-many --target=lint --all --fix

# 2. Format code
echo "Formatting code..."
pnpm nx format:write --all

# 3. Fix imports
echo "Organizing imports..."
pnpm nx run-many --target=lint --all --fix

# 4. Remove trailing whitespace
find apps libs -name "*.ts" -exec sed -i 's/[[:space:]]*$//' {} \;

# 5. Re-validate
echo "Re-validating..."
./scripts/secure-commit.sh

echo "Automated fixes complete!"
```

---

**Last Updated**: 2025-11-01
**Priority**: Follow severity levels
**Related**: ../checks/
