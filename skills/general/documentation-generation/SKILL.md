---
name: documentation-generation
description: |
  Comprehensive documentation generation for CompileForge: TSDoc/JSDoc comments,
  TypeDoc API docs, Compodoc Angular docs, README templates, and architecture diagrams.
  Ensures >80% documentation coverage for public APIs. Includes patterns for components,
  services, controllers, and shared libraries. Triggers on: "document code", "generate
  docs", "TSDoc", "TypeDoc", "Compodoc", "README".
---

# Documentation Generation Skill

## Purpose

Generate and maintain comprehensive documentation for CompileForge using TSDoc comments, TypeDoc (API docs), Compodoc (Angular components), README templates, and architecture diagrams. Ensures code is self-documenting and >80% of public APIs are documented.

## When to Use

This Skill activates when:
- Documenting new components or services
- Generating API documentation
- Creating or updating READMEs
- User mentions: "document", "docs", "TSDoc", "TypeDoc", "Compodoc"
- Setting up documentation automation
- Improving code documentation coverage
- Creating architecture diagrams

## Prerequisites

- TypeDoc installed for API docs
- Compodoc installed for Angular docs
- Understanding of TSDoc syntax
- Access to CompileForge codebase

---

## Quick Reference

### Documentation Tools

| Tool | Purpose | Output | Coverage Target |
|------|---------|--------|-----------------|
| **TSDoc** | Code comments | Inline docs | >80% public APIs |
| **TypeDoc** | API docs | HTML/JSON | All exports |
| **Compodoc** | Angular docs | HTML | All components |
| **Markdown** | READMEs | `.md` files | All projects |

**Full Setup**: [api-docs/typedoc-patterns.md](api-docs/typedoc-patterns.md)

### TSDoc Comment Patterns

| Element | Pattern | Example |
|---------|---------|---------|
| **Class** | `/** @description */` | `/** Course service */` |
| **Method** | `/** @param @returns */` | `/** @param id Course ID */` |
| **Property** | `/** @type */` | `/** @readonly */` |
| **Type** | `/** @typedef */` | `/** User profile type */` |

**Full Patterns**: [comments/tsdoc-patterns.md](comments/tsdoc-patterns.md)

### Documentation Commands

```bash
# Generate TypeDoc API docs
pnpm nx run shared:docs

# Generate Compodoc Angular docs
pnpm nx run frontend:compodoc

# Generate all documentation
pnpm docs:generate
```

---

## Core Patterns

### Pattern 1: TSDoc Comments for Code

**When**: Documenting classes, methods, and properties

**Class Documentation**:
```typescript
/**
 * Service for managing course data and operations.
 *
 * @remarks
 * This service provides CRUD operations for courses, enrollment management,
 * and integration with Supabase for data persistence.
 *
 * @example
 * ```typescript
 * const courseService = inject(CourseService);
 * await courseService.loadCourses();
 * ```
 *
 * @public
 */
@Injectable({
  providedIn: 'root'
})
export class CourseService {
  /**
   * Signal containing all loaded courses.
   *
   * @readonly
   * @public
   */
  readonly courses = this._courses.asReadonly();

  /**
   * Load all published courses from the database.
   *
   * @returns Promise that resolves when courses are loaded
   * @throws {Error} If database query fails
   *
   * @example
   * ```typescript
   * await courseService.loadCourses();
   * console.log(courseService.courses()); // Array of courses
   * ```
   */
  async loadCourses(): Promise<void> {
    // Implementation
  }

  /**
   * Get course details by ID.
   *
   * @param courseId - Unique identifier for the course
   * @returns Promise resolving to course details with instructor and assignments
   * @throws {Error} If course not found or query fails
   *
   * @example
   * ```typescript
   * const course = await courseService.getCourseDetails('course-123');
   * console.log(course.instructor.full_name);
   * ```
   */
  async getCourseDetails(courseId: string): Promise<CourseDetails> {
    // Implementation
  }
}
```

**Interface Documentation**:
```typescript
/**
 * Represents a course in the CompileForge system.
 *
 * @interface
 * @public
 */
export interface Course {
  /**
   * Unique identifier for the course.
   *
   * @type {string}
   */
  id: string;

  /**
   * Course title displayed to users.
   *
   * @type {string}
   * @minLength 3
   * @maxLength 100
   */
  title: string;

  /**
   * Detailed description of course content.
   *
   * @type {string}
   * @optional
   */
  description?: string;

  /**
   * Current status of the course.
   *
   * @type {'draft' | 'published' | 'archived'}
   * @default 'draft'
   */
  status: 'draft' | 'published' | 'archived';
}
```

**Full Patterns**: [comments/tsdoc-patterns.md](comments/tsdoc-patterns.md)

---

### Pattern 2: TypeDoc API Documentation

**When**: Generating API documentation for libraries

**TypeDoc Configuration**:
```json
// typedoc.json
{
  "entryPoints": ["libs/shared/types/src/index.ts"],
  "out": "docs/api",
  "exclude": [
    "**/*+(index|.spec|.e2e).ts",
    "node_modules/**"
  ],
  "theme": "default",
  "name": "CompileForge API Documentation",
  "includeVersion": true,
  "excludePrivate": true,
  "excludeProtected": false,
  "excludeInternal": true,
  "readme": "README.md",
  "plugin": ["typedoc-plugin-markdown"],
  "githubPages": true,
  "categorizeByGroup": true,
  "categoryOrder": [
    "Services",
    "Components",
    "Interfaces",
    "Types",
    "*"
  ]
}
```

**Package.json Scripts**:
```json
{
  "scripts": {
    "docs:generate": "typedoc",
    "docs:serve": "npx http-server docs/api -p 8080",
    "docs:watch": "typedoc --watch"
  }
}
```

**Full Configuration**: [api-docs/typedoc-patterns.md](api-docs/typedoc-patterns.md)

---

### Pattern 3: Compodoc for Angular

**When**: Documenting Angular components and modules

**Compodoc Configuration**:
```json
// .compodocrc.json
{
  "tsconfig": "apps/frontend/tsconfig.app.json",
  "output": "docs/compodoc",
  "theme": "material",
  "name": "CompileForge Frontend Documentation",
  "language": "en-US",
  "includes": "apps/frontend/src/**/*.md",
  "includesName": "Additional Documentation",
  "customFavicon": "apps/frontend/src/favicon.ico",
  "coverageTest": 80,
  "coverageMinimumPerFile": 70,
  "disablePrivate": true,
  "disableInternal": true,
  "disableGraph": false
}
```

**Component Documentation**:
```typescript
/**
 * Displays a list of available courses with search and filtering.
 *
 * @component
 * @example
 * <app-course-list
 *   [searchTerm]="searchTerm"
 *   (courseSelected)="onCourseSelected($event)">
 * </app-course-list>
 *
 * @usageNotes
 * This component supports both grid and list view modes. Use the `viewMode`
 * input to switch between display modes.
 *
 * @security
 * This component is accessible to all authenticated users. Course visibility
 * is controlled by Row Level Security policies.
 */
@Component({
  selector: 'app-course-list',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `...`
})
export class CourseListComponent {
  /**
   * Search term for filtering courses.
   *
   * @input
   * @type {string}
   */
  @Input() searchTerm = '';

  /**
   * Emitted when a course is selected.
   *
   * @output
   * @type {EventEmitter<Course>}
   */
  @Output() courseSelected = new EventEmitter<Course>();
}
```

**Full Patterns**: [component-docs/compodoc-patterns.md](component-docs/compodoc-patterns.md)

---

### Pattern 4: README Templates

**When**: Creating or updating project READMEs

**Library README Template**:
```markdown
# @compileforge/shared-types

Shared TypeScript types and interfaces for CompileForge monorepo.

## Installation

```bash
npm install @compileforge/shared-types
```

## Usage

```typescript
import { Course, Assignment } from '@compileforge/shared-types';

const course: Course = {
  id: '1',
  title: 'Angular Basics',
  status: 'published'
};
```

## API Documentation

Full API documentation available at [docs/api](../../docs/api).

## Key Types

### Course
Represents a course with instructor and assignment information.

### Assignment
Represents an assignment with due dates and grading criteria.

### Enrollment
Represents a student's enrollment in a course.

## Development

### Build
```bash
nx build shared-types
```

### Test
```bash
nx test shared-types
```

### Lint
```bash
nx lint shared-types
```

## Contributing

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for guidelines.

## License

MIT
```

**Feature README Template**:
```markdown
# Course Management Feature

Complete course creation, management, and enrollment system.

## Features

- ✅ Course CRUD operations
- ✅ Instructor dashboard
- ✅ Student enrollment
- ✅ Assignment management
- ✅ Real-time grade updates

## Architecture

```
apps/frontend/src/app/features/courses/
├── components/          # UI components
│   ├── course-list/
│   ├── course-detail/
│   └── course-form/
├── services/           # Business logic
│   ├── course.service.ts
│   └── enrollment.service.ts
└── types/              # Local types
    └── course.types.ts
```

## Key Components

### CourseListComponent
Displays paginated list of courses with search and filtering.

### CourseDetailComponent
Shows detailed course information with enrollment button.

### CourseFormComponent
Form for creating/editing courses (instructors only).

## Services

### CourseService
Handles all course-related data operations.

### EnrollmentService
Manages student enrollments in courses.

## Testing

```bash
# Unit tests
nx test frontend

# E2E tests
nx e2e frontend-e2e --spec=courses.cy.ts
```

## Documentation

- [Component Docs](../../../docs/compodoc)
- [API Docs](../../../docs/api)
```

**Full Templates**: [readme/readme-templates.md](readme/readme-templates.md)

---

### Pattern 5: Architecture Diagrams

**When**: Documenting system architecture

**Mermaid Diagrams in Markdown**:
```markdown
## System Architecture

```mermaid
graph TB
    subgraph Frontend
        A[Angular App] --> B[Course Components]
        A --> C[Grading Components]
        A --> D[Auth Components]
    end

    subgraph Backend
        E[NestJS API] --> F[Course Controllers]
        E --> G[Grading Controllers]
        E --> H[Auth Controllers]
    end

    subgraph Database
        I[(Supabase PostgreSQL)]
        J[Row Level Security]
    end

    B --> E
    C --> E
    D --> E

    F --> I
    G --> I
    H --> I

    I --> J
```

## Data Flow

```mermaid
sequenceDiagram
    participant Student
    participant Frontend
    participant NestJS
    participant Supabase

    Student->>Frontend: Browse Courses
    Frontend->>Supabase: Query published courses
    Supabase-->>Frontend: Return courses (RLS filtered)
    Frontend-->>Student: Display courses

    Student->>Frontend: Enroll in course
    Frontend->>NestJS: POST /api/enrollments
    NestJS->>Supabase: Create enrollment
    Supabase-->>NestJS: Enrollment created
    NestJS-->>Frontend: Success response
    Frontend-->>Student: Show success message
```
```

---

### Pattern 6: Documentation Automation

**When**: Setting up automated documentation generation

**GitHub Actions Workflow**:
```yaml
# .github/workflows/docs.yml
name: Generate Documentation

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  docs:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Generate TypeDoc docs
        run: pnpm nx run shared-types:docs

      - name: Generate Compodoc docs
        run: pnpm nx run frontend:compodoc

      - name: Check documentation coverage
        run: |
          pnpm nx run shared-types:docs -- --validation
          if [ $? -ne 0 ]; then
            echo "Documentation coverage below 80%"
            exit 1
          fi

      - name: Deploy to GitHub Pages
        if: github.ref == 'refs/heads/main'
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs
```

**Pre-commit Hook**:
```bash
#!/bin/bash
# .husky/pre-commit

# Check documentation coverage
echo "Checking documentation coverage..."

# Run TypeDoc with validation
pnpm typedoc --validation

if [ $? -ne 0 ]; then
  echo "❌ Documentation coverage below threshold"
  echo "Please add TSDoc comments to undocumented code"
  exit 1
fi

echo "✅ Documentation coverage OK"
```

---

## Decision Trees

### Which Documentation Tool?

```
What are you documenting?
├─ Public API types → TypeDoc
├─ Angular components → Compodoc
├─ Code behavior → TSDoc comments
├─ Project setup → README
├─ Architecture → Mermaid diagrams
└─ User guides → Markdown docs
```

### Documentation Priority

```
Code element visibility?
├─ Public API → Must document (TSDoc + TypeDoc)
├─ Protected → Should document (TSDoc)
├─ Private → Optional (helpful TSDoc)
└─ Internal → No doc needed
```

---

## Validation Checklist

After generating documentation:

### Coverage
- [ ] >80% of public APIs documented
- [ ] All exported types have TSDoc
- [ ] Components have @component tags
- [ ] Services have @Injectable tags

### Quality
- [ ] Examples provided for complex APIs
- [ ] Parameters documented with types
- [ ] Return values documented
- [ ] Exceptions documented with @throws

### Build
- [ ] TypeDoc builds without errors
- [ ] Compodoc builds without warnings
- [ ] Links in docs are valid
- [ ] Code examples compile

---

## Common Issues & Solutions

### Issue 1: "TypeDoc: Cannot find entry point"

**Problem**: Incorrect entryPoints configuration

**Solution**:
```json
// typedoc.json
{
  "entryPoints": [
    "libs/shared/types/src/index.ts"  // Must be index.ts, not lib
  ]
}
```

---

### Issue 2: "Compodoc: Coverage test failed"

**Problem**: Documentation coverage below threshold

**Solution**:
```typescript
// Add missing TSDoc comments to components

/**
 * Component description
 * @component
 */
@Component({...})
export class MyComponent {}
```

---

### Issue 3: "TSDoc warnings about malformed tags"

**Problem**: Incorrect TSDoc syntax

**Solution**:
```typescript
// ❌ Wrong
/** @param courseId The course ID */

// ✅ Correct
/**
 * @param courseId - The course ID
 */
```

---

## Integration with Other Skills

### With compileforge-code-generation (Skill 3)
- Generated code includes TSDoc comments
- Templates have documentation examples
- Components documented by default

### With testing-generation (Skill 10)
- Test files excluded from docs
- Examples in docs are tested
- Coverage reports include docs

### With nx-monorepo-compliance (Skill 2)
- Docs organized by Nx structure
- Library docs in correct locations
- Follows naming conventions

---

## Tips & Best Practices

### TSDoc Comments
✅ Document all public APIs
✅ Include examples for complex code
✅ Document parameters and return types
✅ Use @remarks for additional context
❌ Don't document obvious code
❌ Don't duplicate type information

### Generated Docs
✅ Automate generation in CI/CD
✅ Version documentation with code
✅ Keep examples up to date
✅ Test code examples
❌ Don't manually edit generated docs
❌ Don't skip validation checks

### READMEs
✅ Include quick start examples
✅ Document all features
✅ Link to detailed docs
✅ Keep installation steps updated
❌ Don't let READMEs get stale
❌ Don't duplicate API docs in README

---

## Additional Resources

### Documentation Guides
- [TSDoc Patterns](comments/tsdoc-patterns.md) - Complete comment syntax
- [TypeDoc Configuration](api-docs/typedoc-patterns.md) - API doc setup
- [Compodoc Setup](component-docs/compodoc-patterns.md) - Angular docs

### Templates
- [README Templates](readme/readme-templates.md) - Project and library READMEs

### Examples
- [Documentation Examples](examples/documentation-examples.md) - Complete examples

### External Resources
- [TSDoc Specification](https://tsdoc.org/)
- [TypeDoc Documentation](https://typedoc.org/)
- [Compodoc Documentation](https://compodoc.app/)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: compileforge-code-generation, testing-generation, nx-monorepo-compliance
