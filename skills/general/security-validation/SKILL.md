---
name: security-validation
description: |
  Performs comprehensive security validation with 22+ checks including secret detection,
  code security analysis, architecture compliance, dependency scanning, and code quality.
  Use before commits, in CI/CD pipelines, and during code reviews. Validates against
  SQL injection, XSS, CSRF, exposed secrets, missing authentication, and tech stack
  violations. Integrates with /validate and /validate-autofix commands. Triggers on:
  "validate", "security check", "pre-commit", "code review".
---

# Security Validation Skill

## Purpose

Perform comprehensive security validation across CompileForge codebase with 22+ automated checks covering secret detection, code security, architecture compliance, dependency vulnerabilities, and code quality standards.

## When to Use

This Skill activates when:
- Before committing code (pre-commit hook)
- Running `/validate` or `/validate-autofix` commands
- During code reviews and pull requests
- In CI/CD pipeline validation
- User mentions: "validate", "security", "check code", "pre-commit"
- Before deploying to production
- Investigating potential security issues

## Prerequisites

- Understanding of security best practices (OWASP Top 10)
- Access to CompileForge workspace
- Node.js and pnpm installed
- Git configured
- ESLint and Prettier configured

---

## Quick Reference

### 22+ Security Checks Overview

| Category | Checks | Auto-Fix | Severity |
|----------|--------|----------|----------|
| **Secret Detection** | API keys, tokens, passwords (12+) | ❌ Manual | Critical |
| **Code Security** | SQL injection, XSS, CSRF (5) | ⚠️ Semi | Critical |
| **Architecture** | Guards, RLS, OnPush (5) | ❌ Manual | High |
| **Tech Stack** | No React/Express/MongoDB (4) | ❌ Manual | High |
| **Code Quality** | console.log, TODO, tests (6+) | ✅ Auto | Low |

**Full Details**: [checks/secret-detection.md](checks/secret-detection.md), [checks/code-security.md](checks/code-security.md)

### Validation Workflow

```
Pre-Commit → Secrets → Code Security → Architecture → Tech Stack → Quality → Pass/Fail
```

---

## Core Patterns

### Pattern 1: Secret Detection (Critical)

**When**: Before every commit, all files

**What to Detect** (12+ types):
- API keys & tokens (Stripe, GitHub, AWS, Supabase)
- Passwords & credentials
- Private keys & certificates
- Connection strings
- JWT tokens
- OAuth secrets

**Quick Example**:
```typescript
// ❌ CRITICAL - Exposed
const apiKey = 'STRIPE_SECRET_KEY_HERE'; // Never hardcode real keys!

// ✅ CORRECT - Environment variable
const apiKey = process.env.STRIPE_SECRET_KEY;
```

**Full Details**: [checks/secret-detection.md](checks/secret-detection.md) - All 12 patterns, detection regex, remediation

---

### Pattern 2: Code Security (Critical)

**When**: All TypeScript/JavaScript files

**What to Check**:
1. **SQL Injection**: No string interpolation in queries
2. **XSS Protection**: DOMPurify for [innerHTML]
3. **CSRF**: Guards on POST/PUT/DELETE
4. **Input Validation**: Zod schemas required
5. **Authentication**: Guards on all endpoints

**Quick Examples**:
```typescript
// ❌ SQL Injection
const query = `SELECT * FROM users WHERE email = '${email}'`;

// ✅ Parameterized
const result = await db.query('SELECT * FROM users WHERE email = $1', [email]);

// ❌ XSS
<div [innerHTML]="userContent"></div>

// ✅ Sanitized
sanitizedContent = DOMPurify.sanitize(userContent);

// ❌ No auth
@Controller('api/grades')
export class GradesController {}

// ✅ Protected
@Controller('api/grades')
@UseGuards(JwtAuthGuard)
export class GradesController {}
```

**Full Details**: [checks/code-security.md](checks/code-security.md) - All 10 security checks

---

### Pattern 3: Architecture Security

**When**: Validating application architecture

**What to Check**:
1. **Standalone Components**: No NgModules
2. **OnPush**: All components use OnPush + signals
3. **RLS Policies**: All tables have Row Level Security
4. **Foreign Key Indexes**: Performance + security
5. **Guards**: All endpoints protected

**Quick Examples**:
```typescript
// ❌ NgModule
@NgModule({ declarations: [Component] })

// ✅ Standalone
@Component({ standalone: true })

// ❌ No OnPush
@Component({ template: `...` })

// ✅ OnPush + Signals
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush,
  standalone: true
})
export class Component {
  items = signal<Item[]>([]);
}
```

```sql
-- ❌ No RLS
CREATE TABLE courses (id UUID, title TEXT);

-- ✅ RLS Enabled
CREATE TABLE courses (id UUID, title TEXT);
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;
CREATE POLICY "policy" ON courses FOR SELECT USING (...);
```

**Decision**: RLS required on all user-facing tables

---

### Pattern 4: Tech Stack Compliance

**When**: Preventing wrong technology usage

**Prohibited** (Auto-detect & block):
```typescript
// ❌ CRITICAL - Wrong stack
import React from 'react';              // Must use Angular
import express from 'express';          // Must use Fastify
import mongoose from 'mongoose';        // Must use PostgreSQL/Supabase
localStorage.setItem('token', ...);     // Security risk

// ✅ CORRECT - CompileForge stack
import { Component } from '@angular/core';
import { FastifyInstance } from 'fastify';
import { createClient } from '@supabase/supabase-js';
// In-memory or httpOnly cookies only
```

**Decision**: Block all non-approved technologies

---

### Pattern 5: Code Quality

**When**: All code files

**What to Check**:
1. **Console Statements**: Remove `console.log`
2. **TODO Comments**: Convert to issues or implement
3. **Test Coverage**: ≥ 85%
4. **TypeScript Strict**: Must be enabled
5. **Error Handling**: try/catch required
6. **ESLint/Prettier**: Must pass

**Quick Example**:
```typescript
// ❌ LOW priority
console.log('Debug info'); // Remove
// TODO: Add validation      // Implement or create issue

// ✅ CORRECT
this.logger.log('Info');    // Use proper logger
const validated = schema.parse(data); // Implemented
```

**Auto-Fix**: Run `/validate-autofix` to fix automatically

---

## Decision Trees

### Which Checks to Run?

```
Purpose?
├─ Before commit → All 22+ checks (Pattern 1-5)
├─ Code review → Security only (Pattern 1-3)
├─ CI/CD → All + performance
└─ Quick check → Critical only (Pattern 1-2)
```

### Should This Block Commit?

```
Severity?
├─ CRITICAL → Always block
│   ├─ Exposed secrets
│   ├─ SQL injection
│   ├─ Missing authentication
│   └─ Wrong tech stack
├─ HIGH → Block in CI, warn locally
│   ├─ XSS vulnerabilities
│   ├─ Missing CSRF
│   └─ No RLS policies
├─ MEDIUM → Warn and track
│   ├─ TODO comments
│   └─ Missing tests
└─ LOW → Auto-fix
    ├─ console.log
    └─ Formatting
```

---

## Validation Checklist

Before committing, verify:

### Critical (Block Commit)
- [ ] No exposed API keys or tokens
- [ ] No hardcoded passwords
- [ ] No SQL injection vulnerabilities
- [ ] No XSS vulnerabilities
- [ ] All endpoints have guards
- [ ] No wrong tech stack imports
- [ ] No localStorage for tokens

### High Priority (CI/CD)
- [ ] CSRF protection enabled
- [ ] Input validation with Zod
- [ ] RLS policies on all tables
- [ ] Standalone components only
- [ ] OnPush change detection

### Medium (Warn)
- [ ] No TODO/FIXME comments
- [ ] Test coverage ≥ 85%
- [ ] Proper error handling
- [ ] TypeScript strict mode

### Low (Auto-Fix)
- [ ] No console.log statements
- [ ] ESLint passing
- [ ] Prettier formatted

**Complete Checklist**: See full file for all 22+ checks

---

## Common Issues & Solutions

### Issue 1: "Exposed API key detected"

**Problem**: Hardcoded secret

**Solution**:
```bash
# 1. Remove from history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch path/to/file" HEAD

# 2. Rotate key immediately
# 3. Add to .env
echo "API_KEY=new_key" >> .env

# 4. Update code
- const key = 'STRIPE_SECRET_KEY_HERE'; // exposed key
+ const key = process.env.API_KEY;
```

**Full Details**: [patterns/fix-suggestions.md](patterns/fix-suggestions.md#exposed-api-key)

---

### Issue 2: "SQL injection vulnerability"

**Problem**: String concatenation in queries

**Quick Fix**:
```typescript
// Replace:
const query = `SELECT * FROM users WHERE id = '${id}'`;

// With:
const query = await db.query('SELECT * FROM users WHERE id = $1', [id]);
```

**Full Details**: [patterns/fix-suggestions.md](patterns/fix-suggestions.md#sql-injection)

---

### Issue 3: "Missing authentication guard"

**Quick Fix**:
```typescript
// Add:
@Controller('api/protected')
@UseGuards(JwtAuthGuard)  // <-- Add this
export class Controller {}
```

**Full Details**: [patterns/fix-suggestions.md](patterns/fix-suggestions.md#missing-authentication)

---

### Issue 4: "RLS policy missing"

**Quick Fix**:
```sql
ALTER TABLE your_table ENABLE ROW LEVEL SECURITY;

CREATE POLICY "policy_name"
  ON your_table FOR SELECT
  USING (auth.uid() = user_id);
```

**Full Details**: [patterns/fix-suggestions.md](patterns/fix-suggestions.md#missing-rls)

---

## Integration with Other Skills

### With auto-fix-engine (Skill 5)
- Low priority issues auto-fixed
- Medium issues get suggestions
- Critical issues reported for manual fix

### With compileforge-code-generation (Skill 3)
- Generated code passes all security checks
- Templates include security patterns
- Auto-generates guards and validation

### With /validate Command
- Runs all 22+ checks
- Returns exit code 0 (pass) or 1 (fail)
- Detailed security report

### With /validate-autofix Command
- Auto-fixes safe issues
- Creates git stash backup
- Re-validates after fixes

---

## Security Check Categories

### All 22+ Checks

**Secret Detection (12+)**:
1-6. API keys, passwords, private keys, connection strings, JWT, env leaks
**Full List**: [checks/secret-detection.md](checks/secret-detection.md)

**Code Security (10)**:
7-11. SQL injection, XSS, CSRF, validation, auth
12-16. Logging, file uploads, command injection, ReDoS, sessions
**Full List**: [checks/code-security.md](checks/code-security.md)

**Architecture (5)**:
17-21. Standalone, OnPush, RLS, indexes, guards

**Tech Stack (4)**:
22-25. No React, Express, MongoDB, Mantine

**Quality (6+)**:
26-31. Console, TODO, tests, strict mode, errors, ESLint

---

## Tips & Best Practices

### Secret Management
✅ All secrets in environment variables
✅ `.env` files in `.gitignore`
✅ Rotate keys if exposed
❌ Never hardcode credentials
❌ Never commit `.env` files

### Security Patterns
✅ Parameterized queries always
✅ DOMPurify for user content
✅ Guards on all protected routes
✅ RLS on all tables
❌ Never trust client-side only
❌ Never skip validation

### Validation Workflow
✅ Run `/validate` before every commit
✅ Fix CRITICAL issues immediately
✅ Use `/validate-autofix` for quick fixes
❌ Never skip validation
❌ Never commit with known vulnerabilities

---

## Additional Resources

### Detailed Checks
- [Secret Detection Patterns](checks/secret-detection.md) - All 12+ secret types
- [Code Security Checks](checks/code-security.md) - All 10 security checks
- [Fix Suggestions](patterns/fix-suggestions.md) - How to fix each issue

### External Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CompileForge Security Policy](../../docs/SECURITY.md)
- [/validate Command](../../.claude/commands/validate.md)
- [/validate-autofix Command](../../.claude/commands/validate-autofix.md)

---

**Skill Version**: 1.1
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: auto-fix-engine, compileforge-code-generation, nx-monorepo-compliance
