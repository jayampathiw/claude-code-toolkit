---
name: compileforge-code-generation
description: |
  Code generation templates for Angular 18+ (standalone components, signals, @if/@for),
  NestJS (Fastify, Zod validation), and shared TypeScript types. All generated code uses
  modern patterns, design system tokens, and passes security validation. Includes component,
  service, controller, guard, and type templates. Triggers on: "generate component", "create
  service", "scaffold controller", "new component".
---

# CompileForge Code Generation Skill

## Purpose

Generate production-ready code following CompileForge standards: Angular 18+ standalone components with signals, NestJS controllers with Zod validation, and TypeScript types. All code uses design system tokens and passes security checks.

## When to Use

This Skill activates when:
- Creating new Angular components or services
- Generating NestJS controllers or services
- Scaffolding complete features
- User mentions: "generate", "create", "scaffold", "new component"
- Need code templates that follow standards

## Prerequisites

- Understanding of Angular 18+ and NestJS patterns
- Familiarity with CompileForge tech stack
- Access to workspace

---

## Quick Reference

### Generation Templates

| Type | Framework | Pattern | Output |
|------|-----------|---------|--------|
| **Component** | Angular 18+ | Standalone + Signals + OnPush | `.component.ts` |
| **Service** | Angular 18+ | Injectable + Signals | `.service.ts` |
| **Controller** | NestJS | Fastify + Zod | `.controller.ts` |
| **Service** | NestJS | Injectable + Supabase | `.service.ts` |
| **Guard** | NestJS | CanActivate | `.guard.ts` |
| **Types** | Shared | Zod schemas | `.types.ts` |

**Full Templates**: [frontend/component-template.md](frontend/component-template.md), [backend/controller-template.md](backend/controller-template.md)

### Key Patterns

```typescript
// Angular: Standalone + Signals + OnPush
@Component({
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,
})

// Angular: inject() not constructor
private readonly service = inject(ServiceName);

// Angular: @if/@for not *ngIf/*ngFor
@if (loading()) { ... }
@for (item of items(); track item.id) { ... }

// NestJS: Zod validation
const Schema = z.object({ ... });
const validated = Schema.parse(data);

// All: Design system tokens
color: var(--color-primary-500);
padding: var(--spacing-4);
```

---

## Core Patterns

### Pattern 1: Angular Standalone Component

**When**: Creating any Angular component

**Template**:
```typescript
import { Component, signal, inject, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { MatButtonModule } from '@angular/material/button';

@Component({
  selector: 'app-course-list',
  standalone: true,
  imports: [CommonModule, MatButtonModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="container">
      @if (loading()) {
        <p>Loading...</p>
      } @else {
        @for (course of courses(); track course.id) {
          <div>{{ course.title }}</div>
        }
      }
    </div>
  `,
  styles: [`
    .container {
      padding: var(--spacing-4);
      background: var(--color-primary-50);
    }
  `]
})
export class CourseListComponent {
  private readonly service = inject(CourseService);

  courses = signal<Course[]>([]);
  loading = signal(false);
}
```

**Key Points**:
- ✅ `standalone: true`
- ✅ `ChangeDetectionStrategy.OnPush`
- ✅ `inject()` not constructor injection
- ✅ `signal()` for state
- ✅ `@if/@for` control flow
- ✅ Design system tokens

**Full Template**: [frontend/component-template.md](frontend/component-template.md)

---

### Pattern 2: Angular Service

**When**: Creating data services

**Template**:
```typescript
import { Injectable, signal, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class CourseService {
  private readonly http = inject(HttpClient);

  private readonly _courses = signal<Course[]>([]);
  public readonly courses = this._courses.asReadonly();

  async loadCourses(): Promise<void> {
    try {
      const data = await this.http.get<Course[]>('/api/courses').toPromise();
      this._courses.set(data || []);
    } catch (error) {
      // Handle error
      throw error;
    }
  }
}
```

**Key Points**:
- ✅ `providedIn: 'root'`
- ✅ Private `_signal`, public readonly accessor
- ✅ `inject()` for dependencies
- ✅ Async/await with proper error handling

**Full Template**: [frontend/component-template.md](frontend/component-template.md#service-template)

---

### Pattern 3: NestJS Controller

**When**: Creating API endpoints

**Template**:
```typescript
import { Controller, Get, Post, Body, UseGuards } from '@nestjs/common';
import { JwtAuthGuard } from '@/guards';
import { z } from 'zod';

const CreateCourseSchema = z.object({
  title: z.string().min(3).max(100),
  credits: z.number().int().min(1).max(10),
});

@Controller('api/courses')
@UseGuards(JwtAuthGuard)
export class CoursesController {
  constructor(private readonly service: CoursesService) {}

  @Get()
  async findAll() {
    return this.service.findAll();
  }

  @Post()
  async create(@Body() data: unknown) {
    const validated = CreateCourseSchema.parse(data);
    return this.service.create(validated);
  }
}
```

**Key Points**:
- ✅ `@UseGuards(JwtAuthGuard)` for auth
- ✅ Zod schema validation
- ✅ Constructor injection
- ✅ Proper HTTP decorators

**Full Template**: [backend/controller-template.md](backend/controller-template.md)

---

### Pattern 4: Nx File Placement

**When**: Deciding where to put generated files

**Decision Tree**:
```
What type of code?
├─ Feature component
│   └─ apps/frontend/src/app/features/{feature}/components/
├─ Shared component
│   └─ libs/shared/ui-components/src/lib/
├─ Feature service
│   └─ apps/frontend/src/app/features/{feature}/services/
├─ Core service (app-wide)
│   └─ apps/frontend/src/app/core/services/
├─ Backend controller
│   └─ apps/backend/src/modules/{module}/controllers/
└─ Shared types
    └─ libs/shared/types/src/lib/
```

**Integration**: Works with nx-monorepo-compliance (Skill 2)

---

### Pattern 5: Design System Integration

**When**: All generated UI components

**Always Include**:
```scss
// Use design tokens, not hardcoded values
.component {
  // Colors
  background: var(--color-primary-50);
  color: var(--color-primary-900);

  // Spacing
  padding: var(--spacing-4);
  gap: var(--spacing-3);

  // Typography
  font-size: var(--font-size-base);

  // Accessibility
  min-height: 44px;  // Touch target
}
```

**Integration**: Works with compileforge-design-system (Skill 7)

---

## Decision Trees

### Which Template to Use?

```
What are you creating?
├─ UI Component → Pattern 1 (Angular Component)
├─ Data Service → Pattern 2 (Angular Service)
├─ API Endpoint → Pattern 3 (NestJS Controller)
├─ Database Service → NestJS Service + Supabase
└─ Shared Types → Zod schemas
```

### Where to Place File?

```
Scope?
├─ Single feature → apps/{app}/src/app/features/{feature}/
├─ Shared across features → apps/{app}/src/app/shared/
├─ Shared across apps → libs/shared/{type}/
└─ Core (app-wide) → apps/{app}/src/app/core/
```

---

## Validation Checklist

After generating code:

### Angular Checklist
- [ ] Component is `standalone: true`
- [ ] Uses `ChangeDetectionStrategy.OnPush`
- [ ] Uses `inject()` not constructor
- [ ] Uses `signal()` for state
- [ ] Uses `@if/@for` control flow
- [ ] Uses design system tokens
- [ ] Imports Material components
- [ ] Has JSDoc comment

### NestJS Checklist
- [ ] Controller has `@UseGuards(JwtAuthGuard)`
- [ ] Uses Zod for validation
- [ ] Constructor injection
- [ ] Proper HTTP status codes
- [ ] Error handling
- [ ] Uses Supabase client

### General Checklist
- [ ] File in correct Nx location
- [ ] Follows naming conventions
- [ ] Passes ESLint
- [ ] Passes security validation
- [ ] Has tests (or test skeleton)

---

## Common Issues & Solutions

### Issue 1: "Generated code has ESLint errors"

**Solution**:
```bash
# Auto-fix after generation
pnpm nx lint {project} --fix
```

---

### Issue 2: "Component not using standalone"

**Solution**: Always include in template:
```typescript
@Component({
  standalone: true,  // Must include
  imports: [...]     // Declare all dependencies
})
```

---

### Issue 3: "Missing design tokens"

**Solution**: Replace hardcoded values:
```typescript
// Replace
padding: '16px',

// With
padding: 'var(--spacing-4)',
```

---

## Integration with Other Skills

### With compileforge-design-system (Skill 7)
- All generated UI uses design tokens
- Components follow Academic Purple palette
- Accessible by default

### With security-validation (Skill 4)
- Generated code passes all security checks
- Guards included on protected endpoints
- Input validation with Zod

### With nx-monorepo-compliance (Skill 2)
- Files placed in correct Nx locations
- Uses `@compileforge/*` imports
- Follows naming conventions

---

## Tips & Best Practices

### Angular
✅ Always use standalone components
✅ Always use OnPush + signals
✅ Use inject() not constructor
✅ Use @if/@for control flow
❌ Don't use NgModules
❌ Don't use *ngIf/*ngFor
❌ Don't use constructor injection

### NestJS
✅ Always add guards to controllers
✅ Always validate with Zod
✅ Use Supabase client for database
❌ Don't use string SQL
❌ Don't skip validation
❌ Don't forget auth guards

### General
✅ Use design system tokens
✅ Follow Nx structure
✅ Add JSDoc comments
❌ Don't hardcode values
❌ Don't skip tests

---

## Additional Resources

### Templates
- [Angular Component Template](frontend/component-template.md) - Complete component & service
- [NestJS Controller Template](backend/controller-template.md) - Complete controller & service

### Related Skills
- **Skill 2**: nx-monorepo-compliance - File placement
- **Skill 7**: compileforge-design-system - UI styling
- **Skill 4**: security-validation - Code security

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: nx-monorepo-compliance, compileforge-design-system, security-validation
