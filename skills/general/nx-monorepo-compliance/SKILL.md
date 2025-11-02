---
name: nx-monorepo-compliance
description: |
  Ensures all code follows Nx monorepo conventions for CompileForge workspace.
  Enforces proper project structure (apps/ vs libs/), naming conventions (kebab-case),
  import path patterns (@compileforge/*), and Nx project configuration. Use when
  creating components, services, modules, or any code files. Triggers on: "create",
  "new component", "add service", "generate". Validates file placement, naming,
  and ensures Nx can detect and build all projects correctly.
---

# Nx Monorepo Compliance Skill

## Purpose

Enforce Nx monorepo conventions in CompileForge to ensure consistent project structure, proper file placement, correct naming patterns, and valid import paths.

## When to Use

This Skill activates when:
- Creating new components, services, or modules
- Adding features or libraries
- User mentions: "create", "new", "add", "generate"
- File placement decisions needed
- Import path questions arise
- Project structure validation required

## Prerequisites

- Understanding of Nx monorepo concepts
- Access to `apps/` and `libs/` directories
- Nx CLI available (`npx nx`)

---

## Quick Reference

### Apps vs Libs

| Type | Location | Purpose | Examples |
|------|----------|---------|----------|
| **Apps** | `apps/` | Deployable applications | `frontend`, `backend`, `admin-portal` |
| **Libs** | `libs/` | Shared, reusable code | `types`, `utils`, `ui-components` |

### Naming Conventions

| Item | Pattern | Example |
|------|---------|---------|
| **Files** | kebab-case | `user-profile.component.ts` |
| **Directories** | kebab-case | `course-management/` |
| **Classes** | PascalCase | `UserProfileComponent` |
| **Imports** | @compileforge/* | `@compileforge/types` |

---

## Core Patterns

### Pattern 1: File Placement (Apps)

**When to use**: Creating application-specific code

**Apps Structure**:
```
apps/
├── frontend/              # Angular application
│   ├── src/
│   │   ├── app/
│   │   │   ├── features/     # Feature modules
│   │   │   │   ├── courses/
│   │   │   │   ├── assignments/
│   │   │   │   └── grading/
│   │   │   ├── core/         # Core services (auth, api)
│   │   │   ├── shared/       # Shared UI components
│   │   │   └── app.ts        # App root
│   │   └── main.ts
│   └── project.json
│
├── backend/               # NestJS application
│   ├── src/
│   │   ├── modules/          # Feature modules
│   │   │   ├── courses/
│   │   │   ├── users/
│   │   │   └── auth/
│   │   ├── common/           # Shared backend code
│   │   └── main.ts
│   └── project.json
│
├── frontend-e2e/          # E2E tests for frontend
└── backend-e2e/           # E2E tests for backend
```

**Rules**:
- ✅ Application-specific features go in `apps/{app-name}/`
- ✅ Not shared across apps
- ✅ Can import from `libs/`
- ❌ Apps cannot import from other apps

---

### Pattern 2: File Placement (Libs)

**When to use**: Creating shared, reusable code

**Libs Structure**:
```
libs/
├── shared/
│   ├── types/                # Shared TypeScript interfaces
│   │   ├── src/
│   │   │   ├── lib/
│   │   │   │   ├── user.types.ts
│   │   │   │   ├── course.types.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   └── project.json
│   │
│   ├── utils/                # Shared utilities
│   │   ├── src/
│   │   │   ├── lib/
│   │   │   │   ├── date-utils.ts
│   │   │   │   ├── validators.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   └── project.json
│   │
│   └── ui-components/        # Shared UI components
│       ├── src/
│       │   ├── lib/
│       │   │   ├── button/
│       │   │   ├── card/
│       │   │   └── index.ts
│       │   └── index.ts
│       └── project.json
```

**Rules**:
- ✅ Shared code goes in `libs/shared/`
- ✅ Can be imported by multiple apps
- ✅ Must have clear, single responsibility
- ❌ Libs cannot import from apps

---

### Pattern 3: Import Path Patterns

**When to use**: All imports

**Correct Import Paths**:
```typescript
// ✅ Correct: Use @compileforge/* path aliases

// Importing from libs
import { User, Course } from '@compileforge/types';
import { formatDate } from '@compileforge/utils';
import { ButtonComponent } from '@compileforge/ui-components';

// Importing within same app (relative)
import { CourseService } from './course.service';
import { CourseListComponent } from '../course-list/course-list.component';

// Angular core
import { Component, signal } from '@angular/core';
```

**Incorrect Import Paths**:
```typescript
// ❌ Wrong: Direct file paths across projects
import { User } from '../../../libs/shared/types/src/lib/user.types';

// ❌ Wrong: Importing from apps
import { SomeComponent } from '../../apps/frontend/src/app/features/courses';

// ❌ Wrong: Missing @compileforge alias
import { User } from 'libs/shared/types';
```

**Path Alias Configuration** (`tsconfig.base.json`):
```json
{
  "compilerOptions": {
    "paths": {
      "@compileforge/types": ["libs/shared/types/src/index.ts"],
      "@compileforge/utils": ["libs/shared/utils/src/index.ts"],
      "@compileforge/ui-components": ["libs/shared/ui-components/src/index.ts"]
    }
  }
}
```

---

### Pattern 4: Naming Conventions

**When to use**: Creating any file or directory

**File Naming**:
```
# Components
user-profile.component.ts      # Component file
user-profile.component.html    # Template
user-profile.component.scss    # Styles
user-profile.component.spec.ts # Test

# Services
course.service.ts
course.service.spec.ts

# Modules
course.module.ts

# Interfaces/Types
user.types.ts
course.interface.ts

# Utilities
date-utils.ts
string-helpers.ts
```

**Directory Naming**:
```
apps/frontend/src/app/features/
├── course-management/      # ✅ kebab-case
├── user-profile/          # ✅ kebab-case
└── assignment-submission/ # ✅ kebab-case

❌ courseManagement/       # Wrong: camelCase
❌ UserProfile/            # Wrong: PascalCase
❌ assignment_submission/  # Wrong: snake_case
```

**Class Naming**:
```typescript
// ✅ Correct: PascalCase
export class UserProfileComponent {}
export class CourseService {}
export interface CourseInterface {}

// ❌ Wrong
export class userProfileComponent {}  // camelCase
export class user_profile_component {} // snake_case
```

---

### Pattern 5: Creating New Features

**When to use**: Adding new feature to an app

**Steps**:
1. Determine if app-specific or shared
2. Choose correct location (apps/ or libs/)
3. Follow naming conventions
4. Create proper directory structure
5. Update imports to use @compileforge/*
6. Verify Nx can detect the project

**Example: New Course Feature**
```bash
# 1. Create feature directory
apps/frontend/src/app/features/courses/

# 2. Create components
apps/frontend/src/app/features/courses/
├── components/
│   ├── course-list/
│   │   ├── course-list.component.ts
│   │   ├── course-list.component.html
│   │   ├── course-list.component.scss
│   │   └── course-list.component.spec.ts
│   └── course-detail/
│       └── ...
├── services/
│   ├── course.service.ts
│   └── course.service.spec.ts
└── index.ts

# 3. Use proper imports
import { Course } from '@compileforge/types';  # From libs
import { CourseService } from './services/course.service';  # Relative
```

---

### Pattern 6: Creating Shared Libraries

**When to use**: Code needs to be shared across apps

**Steps**:
1. Create library in `libs/shared/`
2. Add project.json configuration
3. Export public API through index.ts
4. Update tsconfig.base.json with path alias
5. Import using @compileforge/* in apps

**Example: Shared Types Library**
```bash
# 1. Create library
nx g @nx/js:library types --directory=shared --importPath=@compileforge/types

# 2. Add types
libs/shared/types/src/lib/
├── user.types.ts
├── course.types.ts
├── assignment.types.ts
└── index.ts

# 3. Export in index.ts
export * from './lib/user.types';
export * from './lib/course.types';
export * from './lib/assignment.types';

# 4. Import in apps
import { User, Course } from '@compileforge/types';
```

---

## Decision Trees

### Where Should This Code Go?

```
Is this code specific to ONE application?
├─ Yes → Put in apps/{app-name}/
│        ├─ Is it a feature? → apps/{app}/src/app/features/
│        ├─ Is it core/shared for app? → apps/{app}/src/app/shared/
│        └─ Is it a service? → apps/{app}/src/app/core/ or features/{feature}/services/
└─ No → Will this be shared across apps?
         └─ Yes → Put in libs/shared/
                  ├─ Is it types/interfaces? → libs/shared/types/
                  ├─ Is it utilities? → libs/shared/utils/
                  └─ Is it UI components? → libs/shared/ui-components/
```

### Should I Use Relative or Alias Imports?

```
Where am I importing from?
├─ Same feature/module → Use relative (./ or ../)
│                        import { X } from './x.service';
├─ Different app → ❌ NEVER (apps can't import from apps)
└─ Shared library → Use @compileforge/* alias
                     import { X } from '@compileforge/types';
```

---

## Validation Checklist

After creating files, verify:

### Structure Validation
- [ ] Files in correct location (apps/ or libs/)
- [ ] Proper directory nesting (features/, components/, services/)
- [ ] No apps importing from other apps
- [ ] Libs properly separated by concern

### Naming Validation
- [ ] All files use kebab-case
- [ ] All directories use kebab-case
- [ ] All classes use PascalCase
- [ ] Consistent suffix (.component.ts, .service.ts, etc.)

### Import Validation
- [ ] Shared code uses @compileforge/* imports
- [ ] No deep relative imports (../../../)
- [ ] No imports from apps/ in libs/
- [ ] tsconfig.base.json has correct path aliases

### Nx Validation
- [ ] Run `nx graph` to see project dependencies
- [ ] Run `nx show projects` to list all projects
- [ ] Verify project.json exists for libs
- [ ] Check Nx can build: `nx build {project-name}`

---

## Common Issues & Solutions

### Issue 1: "Cannot find module '@compileforge/types'"
**Problem**: Path alias not configured

**Solution**:
```json
// tsconfig.base.json
{
  "compilerOptions": {
    "paths": {
      "@compileforge/types": ["libs/shared/types/src/index.ts"]
    }
  }
}
```

### Issue 2: "Circular dependency detected"
**Problem**: Libs importing from each other incorrectly

**Solution**:
```
Check dependency direction:
- Apps can import from Libs ✅
- Libs can import from other Libs ✅ (with care)
- Libs cannot import from Apps ❌

Use: nx graph
To visualize and fix circular dependencies
```

### Issue 3: "Project not found"
**Problem**: Nx doesn't detect the project

**Solution**:
```bash
# 1. Ensure project.json exists
libs/shared/my-lib/project.json

# 2. Verify Nx can see it
nx show projects | grep my-lib

# 3. If missing, regenerate Nx cache
nx reset
```

### Issue 4: "Wrong file naming"
**Problem**: Files don't follow kebab-case convention

**Solution**:
```bash
# ❌ Wrong
UserProfile.component.ts
user_profile.component.ts

# ✅ Correct
user-profile.component.ts

# Rename file
mv UserProfile.component.ts user-profile.component.ts

# Update all imports
```

---

## Nx Commands Reference

### Project Management
```bash
# List all projects
nx show projects

# Show project details
nx show project frontend

# View dependency graph
nx graph

# Run affected projects
nx affected:build
nx affected:test
```

### Generation
```bash
# Generate Angular component
nx g @nx/angular:component course-list --project=frontend

# Generate NestJS module
nx g @nx/nest:module courses --project=backend

# Generate shared library
nx g @nx/js:library utils --directory=shared
```

### Build & Test
```bash
# Build specific project
nx build frontend
nx build backend

# Test specific project
nx test frontend

# Lint specific project
nx lint frontend
```

---

## Integration with Other Skills

### With `prp-creation` Skill
- PRPs reference correct Nx project paths
- Implementation tasks respect apps/ vs libs/ structure

### With `compileforge-code-generation` Skill
- Generated code placed in correct Nx locations
- Uses proper @compileforge/* imports
- Follows naming conventions

### With `angular-modern-features` Skill
- Standalone components work with Nx structure
- Lazy loading respects Nx project boundaries

---

## Tips & Best Practices

### Organizing Features
```
✅ Good:
apps/frontend/src/app/features/
├── courses/          # One feature per directory
│   ├── components/
│   ├── services/
│   └── index.ts
└── assignments/

❌ Bad:
apps/frontend/src/app/
├── all-components/   # Mixing features
├── all-services/
```

### Barrel Exports
```typescript
// features/courses/index.ts
export * from './components/course-list/course-list.component';
export * from './services/course.service';

// Then import
import { CourseListComponent, CourseService } from '../courses';
```

### Path Alias Naming
```
✅ Good: @compileforge/types
✅ Good: @compileforge/utils
✅ Good: @compileforge/ui-components

❌ Bad: @lib/types (not descriptive)
❌ Bad: @shared (too generic)
```

---

## Additional Resources

- [Nx Documentation](https://nx.dev)
- [CompileForge Project Structure](../../docs/project-structure.md)
- [Path Aliases Configuration](tsconfig.base.json)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: compileforge-code-generation, prp-creation, angular-modern-features
