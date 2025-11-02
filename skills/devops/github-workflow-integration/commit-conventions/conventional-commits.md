# Conventional Commits Guide

Complete guide to writing conventional commits for CompileForge.

---

## Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

---

## Types

| Type | Description | When to Use |
|------|-------------|-------------|
| `feat` | New feature | Adding new functionality |
| `fix` | Bug fix | Fixing a bug |
| `docs` | Documentation | Updating documentation only |
| `style` | Code style | Formatting, missing semi-colons, etc. |
| `refactor` | Code refactor | Restructuring code without changing behavior |
| `perf` | Performance | Improving performance |
| `test` | Tests | Adding or updating tests |
| `chore` | Maintenance | Updating build scripts, dependencies, etc. |
| `ci` | CI/CD | CI configuration changes |
| `build` | Build system | Build system or dependencies changes |
| `revert` | Revert | Reverting a previous commit |

---

## Scopes

Project-specific scopes for CompileForge:

- `courses` - Course management
- `auth` - Authentication
- `grading` - Grading system
- `enrollment` - Student enrollment
- `api` - Backend API
- `frontend` - Frontend app
- `backend` - Backend app
- `shared` - Shared libraries
- `docs` - Documentation
- `tests` - Test infrastructure

---

## Examples

### Feature

```
feat(courses): add course enrollment with waitlist

Implement enrollment system with waitlist functionality.
Students can now enroll in full courses and automatically
be added to the waitlist.

Features:
- Automatic waitlist placement when course is full
- Email notifications when spot becomes available
- Instructor dashboard for managing waitlist

Closes #123
```

### Bug Fix

```
fix(auth): resolve token refresh infinite loop

Fix bug where token refresh was triggering itself,
causing an infinite loop and exhausting API rate limits.

The issue was caused by the refresh interceptor not
properly checking if the request was already a refresh request.

Fixes #456
```

### Documentation

```
docs(api): add comprehensive enrollment API documentation

Add TSDoc comments and usage examples for all
EnrollmentService public methods.

Updated:
- enrollInCourse() documentation
- isEnrolled() documentation
- getMyEnrollments() documentation
- Added code examples for each method
```

### Breaking Change

```
feat(api)!: change enrollment endpoint response format

BREAKING CHANGE: Enrollment endpoint now returns full
enrollment object instead of just enrollment ID.

Before:
POST /api/enrollments
Response: { id: "enrollment-123" }

After:
POST /api/enrollments
Response: {
  id: "enrollment-123",
  course_id: "course-456",
  student_id: "user-789",
  status: "active",
  enrolled_at: "2025-11-02T10:00:00Z"
}

Migration Guide:
Update client code to use response.id instead of
response directly.

Closes #789
```

### Multiple Changes

```
feat(courses): implement course search and filtering

Add comprehensive search and filtering functionality:
- Full-text search by title and description
- Filter by category, difficulty, and instructor
- Sort by date, popularity, and rating
- Pagination with 12 items per page

Includes:
- CourseSearchComponent
- Search service with debouncing
- URL query parameter sync
- Loading and empty states

Closes #234, #235, #236
```

---

## Rules

### Subject Line

✅ Use imperative mood: "add feature" not "added feature"
✅ Don't capitalize first letter
✅ No period at the end
✅ Keep under 72 characters
✅ Be descriptive but concise

❌ Don't use past tense
❌ Don't be vague ("fix bug")
❌ Don't write essays

### Body

✅ Explain what and why, not how
✅ Use bullet points for multiple changes
✅ Reference issues and PRs
✅ Include breaking changes

❌ Don't just repeat the subject
❌ Don't include code diffs (that's what git diff is for)

### Footer

✅ Reference issues: `Closes #123`
✅ Note breaking changes: `BREAKING CHANGE:`
✅ Credit co-authors: `Co-authored-by:`

---

## Tooling

### Commitlint Configuration

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      [
        'feat',
        'fix',
        'docs',
        'style',
        'refactor',
        'perf',
        'test',
        'chore',
        'ci',
        'build',
        'revert'
      ]
    ],
    'scope-enum': [
      2,
      'always',
      [
        'courses',
        'auth',
        'grading',
        'enrollment',
        'api',
        'frontend',
        'backend',
        'shared',
        'docs',
        'tests'
      ]
    ],
    'subject-case': [2, 'never', ['upper-case']],
    'subject-full-stop': [2, 'never', '.'],
    'body-max-line-length': [2, 'always', 100]
  }
};
```

### Husky Pre-commit Hook

```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Validate commit message
npx commitlint --edit $1
```

---

## Benefits

- ✅ Automatic changelog generation
- ✅ Semantic versioning automation
- ✅ Easy to search commit history
- ✅ Consistent commit messages
- ✅ Clear communication
