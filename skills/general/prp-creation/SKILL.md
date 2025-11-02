---
name: prp-creation
description: |
  Automates creation of Project Requirements & Planning (PRP) documents following
  CompileForge conventions. Use when planning new features, bug fixes, or significant
  changes. Automatically determines template type (full vs quick), assigns PRP number,
  populates metadata, and validates structure. Triggers on: "create PRP", "new feature",
  "planning document", "requirements doc". Ensures all PRPs follow standardized format,
  include required sections, and are properly numbered and organized.
---

# PRP Creation Skill

## Purpose

Automate the creation of Project Requirements & Planning (PRP) documents following CompileForge's standardized conventions, ensuring consistency, proper numbering, and complete documentation.

## When to Use

This Skill activates when:
- Creating new feature documentation
- Planning significant changes or implementations
- User mentions: "create PRP", "new feature", "planning document", "requirements"
- Starting a new development initiative
- Need structured planning for any project change

## Prerequisites

- Access to `docs/prps/` directory
- Git configured with user name (`git config user.name`)
- Understanding of project requirements

---

## Quick Reference

### Template Selection

| Use Case | Template | When to Use |
|----------|----------|-------------|
| **Full Template** | `prp-template.md` | Complex features (>4h), architectural changes, security implications |
| **Quick Template** | `prp-quick-template.md` | Simple tasks (<2h), bug fixes, minor enhancements |

### PRP Workflow

```
1. Determine template type → 2. Scan for next number → 3. Create file
→ 4. Populate metadata → 5. Validate structure → 6. Save
```

---

## Core Patterns

### Pattern 1: Create Full PRP

**When to use**: Complex features requiring comprehensive planning

**Steps**:
1. Scan `docs/prps/in-progress/` for highest PRP number
2. Increment to get next number (e.g., PRP-007 → PRP-008)
3. Get author from `git config user.name`
4. Get current date in YYYY-MM-DD format
5. Create filename: `prp-{number}-{title-slug}.md`
6. Copy full template and populate metadata
7. Save to `docs/prps/in-progress/`

**Example**:
```bash
# User request: "Create PRP for implementing user authentication"

# 1. Scan existing PRPs
ls docs/prps/in-progress/ | grep -oP 'prp-\d+' | sort -V | tail -1
# Returns: prp-007

# 2. Next number: PRP-008

# 3. Create file
# Filename: prp-008-user-authentication-implementation.md
# Location: docs/prps/in-progress/

# 4. Populated metadata:
PRP ID: PRP-008
Created: 2025-11-01
Author: Jayampathy Banadara
Status: Draft
Priority: High  # (ask user)
Estimated Effort: 2-3 weeks  # (ask user or estimate)
```

**See**: [templates/full-template-guide.md](templates/full-template-guide.md)

---

### Pattern 2: Create Quick PRP

**When to use**: Simple tasks, bug fixes, minor enhancements

**Steps**:
1. Same numbering process as full PRP
2. Use quick template instead
3. Simpler metadata (Status, Effort, Priority)
4. Fewer required sections
5. Focus on essentials only

**Example**:
```markdown
# PRP-009: Fix Login Button Styling

**Status**: Draft | **Effort**: 1 hour | **Priority**: Low

## 🎯 Goal
Fix misaligned login button on mobile devices

## 🔍 Problem
Login button overflows container on screens <375px

## 🏗️ Solution
Update CSS with proper responsive breakpoints and flexbox

## ✅ Tasks
- [ ] Update button CSS with max-width
- [ ] Add mobile media query
- [ ] Test on mobile devices

## 🧪 Testing
- [ ] Visual regression tests
- [ ] Manual testing on iPhone SE, Galaxy S8

## 📋 Quality Gates
- [ ] Code review
- [ ] Tests passing
- [ ] Screenshot verification
```

**See**: [templates/quick-template-guide.md](templates/quick-template-guide.md)

---

### Pattern 3: Auto-Numbering Logic

**When to use**: Every PRP creation

**Logic**:
```typescript
// Pseudocode for auto-numbering
function getNextPRPNumber(): string {
  // 1. Scan directory
  const prpFiles = fs.readdirSync('docs/prps/in-progress/');

  // 2. Extract numbers
  const numbers = prpFiles
    .map(f => f.match(/prp-(\d+)/)?.[1])
    .filter(Boolean)
    .map(Number)
    .sort((a, b) => a - b);

  // 3. Get highest + 1
  const nextNumber = numbers.length > 0
    ? Math.max(...numbers) + 1
    : 1;

  // 4. Zero-pad to 3 digits
  return String(nextNumber).padStart(3, '0');
  // Returns: "008", "009", "010", etc.
}
```

**Edge Cases**:
- **Empty directory**: Start with `001`
- **Gaps in numbering**: Use highest + 1 (don't fill gaps)
- **Concurrent creation**: Check right before saving

---

### Pattern 4: Filename Generation

**When to use**: Creating PRP file

**Rules**:
```typescript
function generateFilename(prpNumber: string, title: string): string {
  // 1. Convert title to slug
  const slug = title
    .toLowerCase()
    .replace(/[^a-z0-9\s-]/g, '') // Remove special chars
    .replace(/\s+/g, '-')          // Spaces to hyphens
    .replace(/-+/g, '-')           // Dedupe hyphens
    .slice(0, 60);                 // Max 60 chars

  // 2. Format filename
  return `prp-${prpNumber}-${slug}.md`;
}

// Examples:
generateFilename('008', 'User Authentication Implementation')
// → "prp-008-user-authentication-implementation.md"

generateFilename('009', 'Fix Login Button (Mobile)')
// → "prp-009-fix-login-button-mobile.md"
```

---

## Decision Trees

### Which Template Should I Use?

```
What's the estimated effort?
├─ > 4 hours → Use Full Template
│              ├─ Architectural changes? → Full Template
│              ├─ Security implications? → Full Template
│              └─ Multiple system components? → Full Template
└─ < 4 hours → Consider Quick Template
               ├─ Single component change? → Quick Template
               ├─ Bug fix or minor enhancement? → Quick Template
               └─ Complex logic even if small? → Full Template

When in doubt → Use Full Template (can always simplify later)
```

### What Priority Should I Assign?

```
Impact vs Urgency Matrix:
├─ Critical: System down, security breach, data loss
├─ High: Major features, significant bugs, deadlines
├─ Medium: Important enhancements, non-blocking bugs
└─ Low: Nice-to-haves, minor improvements, cleanup
```

---

## Validation Checklist

After creating PRP, verify:

### File Validation
- [ ] File created in `docs/prps/in-progress/`
- [ ] Filename follows `prp-{number}-{slug}.md` pattern
- [ ] PRP number is unique (no duplicates)
- [ ] PRP number is zero-padded to 3 digits

### Metadata Validation
- [ ] PRP ID matches filename number
- [ ] Created date in YYYY-MM-DD format
- [ ] Author name populated (from git config)
- [ ] Status is one of: Draft, In Progress, Review, Completed
- [ ] Priority is one of: Low, Medium, High, Critical
- [ ] Estimated effort provided

### Content Validation
- [ ] Title is descriptive and clear
- [ ] All required sections present (template-dependent)
- [ ] No placeholder text left (or intentional)
- [ ] Markdown syntax valid
- [ ] Proper heading hierarchy (H1 → H2 → H3)

---

## Common Issues & Solutions

### Issue 1: "PRP number already exists"
**Problem**: Duplicate PRP number detected

**Solution**:
```bash
# Re-scan for latest number
ls docs/prps/in-progress/ | grep -oP 'prp-\d+' | sort -V | tail -1

# Use next available number
# If latest is prp-007, use prp-008
```

### Issue 2: "Git user not configured"
**Problem**: Can't get author name from git config

**Solution**:
```bash
# Option 1: Configure git
git config --global user.name "Your Name"

# Option 2: Manually provide author name
# Ask user: "What name should I use for the author?"
```

### Issue 3: "Title too long for filename"
**Problem**: Generated filename exceeds reasonable length

**Solution**:
```typescript
// Truncate to 60 characters max
const slug = title
  .toLowerCase()
  .replace(/[^a-z0-9\s-]/g, '')
  .replace(/\s+/g, '-')
  .slice(0, 60);  // Max length

// Example:
// "Implement Comprehensive User Authentication with OAuth2, JWT, and Multi-Factor Authentication"
// → "implement-comprehensive-user-authentication-with-oauth2-jwt"
```

### Issue 4: "Not sure which template to use"
**Problem**: Ambiguous feature complexity

**Solution**:
```
Ask clarifying questions:
1. "How long do you estimate this will take?" (hours/days/weeks)
2. "Does this involve architectural changes?"
3. "Are there security considerations?"
4. "How many system components are affected?"

If still unclear → Use Full Template (safer)
```

---

## Integration with Other Skills

### With `nx-monorepo-compliance` Skill
- PRPs reference correct project paths (apps/frontend, libs/types)
- Implementation tasks follow Nx conventions

### With `security-validation` Skill
- Security Considerations section populated
- Security checklist items included

### With `compileforge-code-generation` Skill
- Implementation tasks align with code generation patterns
- Technical architecture references generated code structure

---

## Metadata Templates

### Full PRP Metadata
```markdown
**PRP ID**: PRP-XXX
**Created**: YYYY-MM-DD
**Author**: [From git config]
**Status**: Draft | In Progress | Review | Completed
**Priority**: Low | Medium | High | Critical
**Estimated Effort**: [X hours/days/weeks]
```

### Quick PRP Metadata
```markdown
**Status**: Draft | **Effort**: [X hours] | **Priority**: [Level]
```

---

## Examples

### Example 1: Feature PRP
```markdown
# PRP-010: Real-time Collaboration Feature

**PRP ID**: PRP-010
**Created**: 2025-11-01
**Author**: Jayampathy Banadara
**Status**: Draft
**Priority**: High
**Estimated Effort**: 3 weeks

## 🎯 Objective

Enable real-time collaboration for students working on assignments together.

[... full template sections ...]
```

### Example 2: Bug Fix PRP
```markdown
# PRP-011: Fix Grade Calculation Rounding Error

**Status**: Draft | **Effort**: 2 hours | **Priority**: Medium

## 🎯 Goal
Fix rounding error in grade calculations causing incorrect final grades

[... quick template sections ...]
```

See [examples/](examples/) for more complete PRPs.

---

## Tips & Best Practices

### Writing Good PRP Titles
✅ **Good**: "Implement JWT Authentication System"
✅ **Good**: "Fix Assignment Submission Date Validation"
✅ **Good**: "Optimize Database Query Performance for Course Listings"

❌ **Bad**: "Auth" (too vague)
❌ **Bad**: "Fix bug" (not specific)
❌ **Bad**: "Do the thing we discussed" (no context)

### Estimating Effort
- **Hours**: Simple tasks, bug fixes, styling
- **Days**: Features, integrations, moderate complexity
- **Weeks**: Major features, architecture changes, multi-system

### Setting Priority
- **Critical**: Immediate action required (production down, security)
- **High**: Important for next release, significant impact
- **Medium**: Planned enhancements, non-urgent bugs
- **Low**: Nice-to-haves, future considerations

---

## Additional Resources

- [Full Template Guide](templates/full-template-guide.md)
- [Quick Template Guide](templates/quick-template-guide.md)
- [Validation Rules](validation-rules.md)
- [Example PRPs](examples/)
- [PRP Workflow Documentation](../../prps/README.md)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: nx-monorepo-compliance, security-validation, compileforge-code-generation
