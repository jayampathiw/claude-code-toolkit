---
name: auto-fix-engine
description: |
  V3.0 Learning Agent for automated code fixes. Safely auto-fixes console statements,
  ESLint violations, formatting, import organization, file permissions, and whitespace.
  Provides intelligent suggestions for TODO comments, TypeScript errors, missing tests,
  and RLS policies. Includes safety protocols (git stash backup, rollback), learning
  system to improve accuracy, and integration with /validate-autofix. Triggers on:
  "auto-fix", "fix code", "/validate-autofix", "clean up code".
---

# Auto-Fix Engine Skill (V3.0)

## Purpose

Intelligent automated code fixing system with learning capabilities. Safely fixes common code quality issues, suggests solutions for complex problems, and learns from successful fixes to improve accuracy over time.

## When to Use

This Skill activates when:
- Running `/validate-autofix` command
- Before committing code with fixable issues
- During CI/CD for automated cleanup
- User mentions: "auto-fix", "fix code", "clean up"
- After validation reports fixable issues
- Preparing code for review

## Prerequisites

- Git configured with clean working directory
- Node.js, pnpm, ESLint, Prettier configured
- Access to CompileForge workspace

---

## Quick Reference

### Auto-Fix Categories

| Category | Auto-Fix | Time | Risk |
|----------|----------|------|------|
| **Console Statements** | ✅ Full | 1s | Low |
| **ESLint Violations** | ✅ Full | 5-10s | Low |
| **Prettier Formatting** | ✅ Full | 3-5s | Low |
| **Import Organization** | ✅ Full | 2-5s | Low |
| **File Permissions** | ✅ Full | 1s | Low |
| **Trailing Whitespace** | ✅ Full | 1s | Low |
| **TODO Comments** | ⚠️ Suggest | - | - |
| **TypeScript Errors** | ⚠️ Suggest | - | - |
| **Missing Tests** | ⚠️ Suggest | - | - |

**Full Details**: [categories/safe-fixes.md](categories/safe-fixes.md)

### Safety Protocol

```
1. Create git stash backup
2. Apply safe auto-fixes
3. Re-run validation
4. Rollback if critical failure
5. Report results
```

**Full Details**: [learning/protocols.md](learning/protocols.md)

---

## Core Patterns

### Pattern 1: Safe Auto-Fixes

**When**: Low-risk, reversible fixes

**What Gets Fixed**:
1. **Console Statements**: Remove `console.log/warn/error`
2. **ESLint**: Unused imports, formatting, quotes
3. **Prettier**: Code formatting
4. **Imports**: Sort, dedupe, organize
5. **Whitespace**: Trailing spaces
6. **Permissions**: File chmod

**Quick Command**:
```bash
# Run all safe fixes
./scripts/auto-fix.sh

# Or via /validate-autofix
```

**Example**:
```typescript
// Before
import {Component} from "@angular/core";
console.log("Debug");
let  x=1;

// After (auto-fixed)
import { Component } from '@angular/core';

const x = 1;
```

**Full Details**: [categories/safe-fixes.md](categories/safe-fixes.md)

---

### Pattern 2: Suggested Fixes

**When**: Medium-risk, requires review

**What Gets Suggested**:
1. **TODO Comments**: Convert to GitHub issues
2. **TypeScript Errors**: Type annotations needed
3. **Missing Tests**: Test skeleton templates
4. **Missing RLS**: Policy templates

**Example**:
```typescript
// Detected: TODO comment
// TODO: Add validation

// Suggested fix:
// Option 1: Implement validation
const validated = schema.parse(data);

// Option 2: Create GitHub issue #123
// See issue #123 for validation implementation
```

**Decision**: Review suggested fixes, apply manually

---

### Pattern 3: Safety Protocols

**When**: Every auto-fix operation

**Steps**:
1. **Backup**: `git stash push` before changes
2. **Fix**: Apply safe fixes
3. **Validate**: Re-run validation
4. **Rollback**: If critical failure, restore from stash

**Example**:
```bash
# Backup
git stash push -m "auto-fix-backup"

# Fix
pnpm nx run-many --target=lint --all --fix

# Validate
./scripts/secure-commit.sh

# Rollback (if needed)
git reset --hard && git stash pop
```

**Full Details**: [learning/protocols.md](learning/protocols.md)

---

### Pattern 4: Console Statement Removal

**When**: Remove debug logs from production code

**Quick Command**:
```bash
find apps libs -name "*.ts" \
  -not -path "*.spec.ts" \
  -exec sed -i '/console\.log/d' {} \;
```

**Exclusions**: Keep in tests, error handlers, dev mode

**Example**:
```typescript
// Before
console.log('Loading...');
const data = await fetch('/api');
console.log('Data:', data);

// After
const data = await fetch('/api');
```

---

### Pattern 5: ESLint Auto-Fix

**When**: Fix auto-fixable violations

**Quick Command**:
```bash
pnpm nx run-many --target=lint --all --fix
```

**Fixes**:
- Unused imports
- Semicolons
- Quotes (single/double)
- Spacing
- Prefer const over let

**Example**:
```typescript
// Before: violations
import { Component } from "@angular/core"
let x = 1

// After: fixed
import { Component } from '@angular/core';
const x = 1;
```

---

## Decision Trees

### Should I Auto-Fix?

```
Issue type?
├─ Console logs → ✅ Auto-fix
├─ ESLint violations → ✅ Auto-fix
├─ Formatting → ✅ Auto-fix
├─ Whitespace → ✅ Auto-fix
├─ TODO comments → ⚠️ Suggest
├─ Type errors → ⚠️ Suggest
└─ Logic errors → ❌ Manual
```

### Risk Assessment

```
Risk level?
├─ LOW (reversible) → Auto-fix with backup
├─ MEDIUM (needs review) → Suggest fix
└─ HIGH (breaking) → Report only
```

---

## Validation Checklist

After auto-fix:

### Verify Fixes Applied
- [ ] Console statements removed
- [ ] ESLint passing
- [ ] Prettier formatted
- [ ] Imports organized
- [ ] Whitespace cleaned

### Verify No Breakage
- [ ] Tests still passing
- [ ] Build succeeds
- [ ] Linting passes
- [ ] TypeScript compiles

### Safety Checks
- [ ] Git stash backup exists
- [ ] Changes are reversible
- [ ] Validation re-run successful

---

## Common Issues & Solutions

### Issue 1: "Auto-fix broke tests"

**Problem**: Aggressive fix removed needed code

**Solution**:
```bash
# Rollback immediately
git reset --hard HEAD
git stash pop

# Review what was removed, fix manually
```

---

### Issue 2: "ESLint fix not working"

**Problem**: Configuration issue

**Solution**:
```bash
# Verify ESLint config
cat .eslintrc.json

# Try project-specific fix
pnpm nx lint frontend --fix
```

---

### Issue 3: "Prettier conflicts with ESLint"

**Problem**: Different formatting rules

**Solution**:
```bash
# Run in correct order
pnpm nx lint --fix  # First
pnpm nx format:write  # Then
```

---

## Integration with Other Skills

### With security-validation (Skill 4)
- Runs after validation detects fixable issues
- Auto-fixes LOW priority issues
- Suggests fixes for MEDIUM issues

### With compileforge-code-generation (Skill 3)
- Cleans up generated code
- Formats new components
- Organizes imports

### With /validate-autofix Command
- Primary integration point
- Runs all safe fixes
- Reports suggestions

---

## Tips & Best Practices

### Auto-Fixing
✅ Always create backup before fixing
✅ Run validation after fixes
✅ Review changes before committing
✅ Use for repetitive fixes
❌ Don't auto-fix without backup
❌ Don't skip validation
❌ Don't auto-fix logic errors

### Safety
✅ Git stash before every fix
✅ Test after fixes applied
✅ Rollback on critical failure
❌ Never fix without backup
❌ Never commit unvalidated fixes

---

## Additional Resources

### Detailed Guides
- [Safe Fixes](categories/safe-fixes.md) - All auto-fixable issues
- [Safety Protocols](learning/protocols.md) - Backup and rollback

### Commands
- [/validate-autofix](../../.claude/commands/validate-autofix.md) - Primary command
- [Auto-fix Script](../../scripts/auto-fix.sh) - Standalone script

---

**Skill Version**: 3.0
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: security-validation, compileforge-code-generation
