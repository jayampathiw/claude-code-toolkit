# README Templates

README templates for projects, libraries, and features.

---

## Library README

```markdown
# @compileforge/shared-types

Shared TypeScript types and interfaces.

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

See [API Docs](../../docs/api/modules/_compileforge_shared_types.html)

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

## License

MIT
```

---

## Feature README

```markdown
# Course Management Feature

Complete course CRUD, enrollment, and management system.

## Features

- ✅ Course creation and editing
- ✅ Student enrollment
- ✅ Assignment management
- ✅ Real-time updates

## Architecture

```
apps/frontend/src/app/features/courses/
├── components/
│   ├── course-list/
│   ├── course-detail/
│   └── course-form/
├── services/
│   ├── course.service.ts
│   └── enrollment.service.ts
└── types/
    └── course.types.ts
```

## Components

### CourseListComponent
Displays paginated course list with search and filtering.

### CourseDetailComponent
Shows detailed course information with enrollment.

## Services

### CourseService
Handles course data operations.

### EnrollmentService
Manages student enrollments.

## Testing

```bash
nx test frontend --spec=course
```

## Documentation

- [Component Docs](../../../docs/compodoc)
- [API Docs](../../../docs/api)
```

---

## App README

```markdown
# CompileForge Frontend

Angular 18+ educational platform frontend.

## Tech Stack

- Angular 18 (standalone components, signals)
- Angular Material 18
- Nx monorepo
- TypeScript 5+
- Jest (testing)
- Cypress (E2E)

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm 8+

### Install

```bash
pnpm install
```

### Development

```bash
nx serve frontend
```

### Build

```bash
nx build frontend
```

### Test

```bash
# Unit tests
nx test frontend

# E2E tests
nx e2e frontend-e2e
```

## Project Structure

```
apps/frontend/src/
├── app/
│   ├── features/      # Feature modules
│   ├── core/          # Core services
│   └── shared/        # Shared components
├── assets/
└── environments/
```

## Documentation

- [Architecture](../../docs/architecture.md)
- [Component Docs](../../docs/compodoc)
- [API Docs](../../docs/api)

## License

MIT
```
