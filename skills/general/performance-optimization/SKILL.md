---
name: performance-optimization
description: |
  Comprehensive performance optimization for CompileForge: frontend bundle optimization
  (<200KB main, <500KB total), runtime optimization (OnPush + signals, @defer, virtual
  scrolling), database optimization (indexes, query plans, <100ms queries), HTTP caching,
  Core Web Vitals optimization (>90 Lighthouse, <2s load). Includes profiling tools and
  measurement techniques. Triggers on: "performance", "optimize", "slow", "Lighthouse".
---

# Performance Optimization Skill

## Purpose

Systematically optimize CompileForge for exceptional performance across frontend, backend, and database layers. Achieve <2s initial load, >90 Lighthouse score, and <100ms database queries through bundle optimization, runtime improvements, strategic caching, and database indexing.

## When to Use

This Skill activates when:
- Optimizing application performance
- User mentions: "performance", "optimize", "slow", "Lighthouse", "bundle size"
- Addressing slow page loads or API responses
- Improving Core Web Vitals scores
- Reducing bundle sizes
- Optimizing database queries
- Implementing caching strategies

## Prerequisites

- Angular 18+ with standalone components
- NestJS backend with Fastify
- Supabase PostgreSQL database
- Chrome DevTools familiarity
- Understanding of Web Vitals
- Access to Lighthouse CI

---

## Quick Reference

### Performance Targets

| Metric | Target | Critical | How to Achieve |
|--------|--------|----------|----------------|
| **Initial Load** | <2s | <3s | Bundle splitting, lazy loading, CDN |
| **Lighthouse** | >90 | >80 | All optimizations combined |
| **FCP** | <1.8s | <3s | Critical CSS, preload fonts |
| **LCP** | <2.5s | <4s | Image optimization, CDN |
| **CLS** | <0.1 | <0.25 | Reserve space, no dynamic content |
| **TTI** | <3.8s | <5s | Code splitting, defer heavy JS |
| **DB Query** | <100ms | <200ms | Indexes, query optimization |
| **Main Bundle** | <200KB | <300KB | Tree shaking, lazy loading |
| **Total Initial** | <500KB | <800KB | Aggressive code splitting |

**Full Details**: [measurement/profiling-tools.md](measurement/profiling-tools.md)

### Optimization Areas

| Area | Technique | Impact | Difficulty |
|------|-----------|--------|------------|
| **Bundle Size** | Lazy loading | High | Low |
| **Bundle Size** | @defer blocks | High | Low |
| **Bundle Size** | Tree shaking | Medium | Low |
| **Runtime** | OnPush + Signals | High | Low |
| **Runtime** | Virtual scrolling | High | Medium |
| **Runtime** | Computed signals | Medium | Low |
| **Database** | Proper indexes | Very High | Low |
| **Database** | Query optimization | High | Medium |
| **Caching** | HTTP caching | High | Low |
| **Caching** | Signal memoization | Medium | Low |
| **Images** | Lazy loading | Medium | Low |
| **Images** | Responsive images | Medium | Medium |

---

## Core Patterns

### Pattern 1: Bundle Optimization with Lazy Loading

**When**: Reducing initial bundle size

**Routes with Lazy Loading**:
```typescript
// apps/frontend/src/app/app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  // Eager load: Critical routes only
  {
    path: '',
    loadComponent: () => import('./home/home.component')
      .then(m => m.HomeComponent)
  },
  {
    path: 'login',
    loadComponent: () => import('./auth/login.component')
      .then(m => m.LoginComponent)
  },

  // Lazy load: Feature modules
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard/dashboard.component')
      .then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },
  {
    path: 'courses',
    loadChildren: () => import('./courses/courses.routes')
      .then(m => m.COURSES_ROUTES)
  },
  {
    path: 'admin',
    loadComponent: () => import('./admin/admin.component')
      .then(m => m.AdminComponent),
    canActivate: [adminGuard]  // Lazy load admin only when needed
  }
];
```

**@defer for Heavy Components**:
```typescript
// apps/frontend/src/app/dashboard/dashboard.component.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-dashboard',
  standalone: true,
  template: `
    <div class="dashboard">
      <h1>Dashboard</h1>

      <!-- Defer chart library until viewport -->
      @defer (on viewport; prefetch on idle) {
        <app-analytics-chart [data]="chartData()"></app-analytics-chart>
      } @placeholder {
        <div class="chart-skeleton">
          <mat-progress-spinner mode="indeterminate"></mat-progress-spinner>
        </div>
      } @loading (minimum 500ms) {
        <div class="chart-loading">Loading chart...</div>
      } @error {
        <div class="chart-error">Failed to load chart</div>
      }

      <!-- Defer rich text editor until interaction -->
      @defer (on interaction(editorTrigger)) {
        <app-rich-text-editor [(content)]="content"></app-rich-text-editor>
      } @placeholder {
        <button mat-raised-button #editorTrigger color="primary">
          Open Editor
        </button>
      }

      <!-- Defer heavy tables until immediate (after initial render) -->
      @defer (on immediate) {
        <app-submission-table [submissions]="submissions()"></app-submission-table>
      } @placeholder {
        <div class="table-skeleton"></div>
      }
    </div>
  `
})
export class DashboardComponent {
  chartData = signal<ChartData>([]);
  submissions = signal<Submission[]>([]);
  content = signal('');
}
```

**Bundle Analysis**:
```bash
# Build with stats
pnpm nx build frontend --configuration=production --stats-json

# Analyze bundle size
npx webpack-bundle-analyzer dist/apps/frontend/stats.json

# Check bundle sizes
ls -lh dist/apps/frontend/*.js
```

**Key Benefits**:
- ✅ Reduces main bundle by 40-60%
- ✅ Faster initial page load
- ✅ Loads features on-demand
- ✅ Better Core Web Vitals

**Full Guide**: [frontend/bundle-optimization.md](frontend/bundle-optimization.md)

---

### Pattern 2: Runtime Optimization with OnPush + Signals

**When**: Optimizing component rendering performance

**OnPush Change Detection**:
```typescript
// apps/frontend/src/app/courses/course-list.component.ts
import { Component, ChangeDetectionStrategy, computed, signal } from '@angular/core';

@Component({
  selector: 'app-course-list',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush,  // Critical!
  template: `
    <div class="course-list">
      <!-- Search input updates signal -->
      <mat-form-field>
        <input matInput
          [value]="searchTerm()"
          (input)="searchTerm.set($any($event.target).value)"
          placeholder="Search courses">
      </mat-form-field>

      <!-- Computed signal auto-updates, OnPush detects it -->
      <div class="results-count">
        {{ filteredCourses().length }} courses found
      </div>

      <!-- @for with track for optimal rendering -->
      @for (course of filteredCourses(); track course.id) {
        <app-course-card [course]="course"></app-course-card>
      } @empty {
        <div class="no-results">No courses found</div>
      }
    </div>
  `
})
export class CourseListComponent {
  private courseService = inject(CourseService);

  // Signals work perfectly with OnPush
  courses = signal<Course[]>([]);
  searchTerm = signal('');
  selectedCategory = signal<string | null>(null);

  // Computed signals are memoized and efficient
  filteredCourses = computed(() => {
    const search = this.searchTerm().toLowerCase();
    const category = this.selectedCategory();

    return this.courses().filter(course => {
      const matchesSearch = course.title.toLowerCase().includes(search);
      const matchesCategory = !category || course.category === category;
      return matchesSearch && matchesCategory;
    });
  });

  async ngOnInit() {
    // Load data once
    const courses = await this.courseService.getCourses();
    this.courses.set(courses);
  }
}
```

**Virtual Scrolling for Long Lists**:
```typescript
// apps/frontend/src/app/students/student-list.component.ts
import { Component, signal } from '@angular/core';
import { CdkVirtualScrollViewport, ScrollingModule } from '@angular/cdk/scrolling';

@Component({
  selector: 'app-student-list',
  standalone: true,
  imports: [ScrollingModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <!-- Virtual scrolling renders only visible items -->
    <cdk-virtual-scroll-viewport itemSize="80" class="viewport">
      @for (student of students(); track student.id) {
        <div class="student-item">
          <div class="student-name">{{ student.name }}</div>
          <div class="student-email">{{ student.email }}</div>
          <div class="student-courses">{{ student.enrollmentCount }} courses</div>
        </div>
      }
    </cdk-virtual-scroll-viewport>
  `,
  styles: [`
    .viewport {
      height: 600px;
      width: 100%;
      border: 1px solid #ddd;
    }
    .student-item {
      height: 80px;
      padding: 16px;
      border-bottom: 1px solid #eee;
    }
  `]
})
export class StudentListComponent {
  students = signal<Student[]>([]);

  async ngOnInit() {
    // Can efficiently handle 10,000+ students!
    const students = await this.studentService.getAll();
    this.students.set(students);
  }
}
```

**Performance Impact**:
- ✅ 50-70% reduction in change detection cycles
- ✅ Eliminates unnecessary re-renders
- ✅ Virtual scrolling handles 10,000+ items smoothly
- ✅ Computed signals memoize expensive calculations

**Full Guide**: [frontend/runtime-optimization.md](frontend/runtime-optimization.md)

---

### Pattern 3: Database Optimization with Indexes

**When**: Optimizing slow database queries

**Strategic Indexing**:
```sql
-- apps/backend/prisma/migrations/XXX_add_performance_indexes/migration.sql

-- Critical indexes for CompileForge

-- 1. Courses: Common filters
CREATE INDEX idx_courses_status_created
  ON courses(status, created_at DESC);

CREATE INDEX idx_courses_instructor_status
  ON courses(instructor_id, status, created_at DESC);

-- 2. Enrollments: Student dashboard queries
CREATE INDEX idx_enrollments_student_status
  ON enrollments(student_id, status);

CREATE INDEX idx_enrollments_course
  ON enrollments(course_id);

-- 3. Submissions: Grading workflows
CREATE INDEX idx_submissions_assignment_submitted
  ON submissions(assignment_id, submitted_at DESC);

CREATE INDEX idx_submissions_student
  ON submissions(student_id, status);

-- 4. Full-text search on courses
CREATE INDEX idx_courses_search
  ON courses USING gin(to_tsvector('english', title || ' ' || description));

-- 5. Composite index for common query pattern
CREATE INDEX idx_courses_instructor_category_status
  ON courses(instructor_id, category, status, created_at DESC);
```

**Query Optimization (Avoid N+1)**:
```typescript
// apps/backend/src/courses/courses.service.ts
import { Injectable } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class CoursesService {
  constructor(private prisma: PrismaService) {}

  // ❌ BAD - N+1 query problem
  async getCoursesWithInstructorsBad() {
    const courses = await this.prisma.course.findMany();

    // This creates N additional queries!
    for (const course of courses) {
      const instructor = await this.prisma.profile.findUnique({
        where: { id: course.instructorId }
      });
      (course as any).instructor = instructor;
    }

    return courses;
  }

  // ✅ GOOD - Single query with include
  async getCoursesWithInstructors() {
    return this.prisma.course.findMany({
      include: {
        instructor: {
          select: {
            id: true,
            name: true,
            email: true,
            avatar: true
          }
        },
        _count: {
          select: {
            enrollments: true,
            assignments: true
          }
        }
      },
      orderBy: {
        createdAt: 'desc'
      }
    });
  }

  // ✅ EXCELLENT - Optimized with pagination and filtering
  async getCoursesOptimized(params: {
    page: number;
    pageSize: number;
    instructorId?: string;
    category?: string;
    status?: CourseStatus;
  }) {
    const { page, pageSize, instructorId, category, status } = params;

    const where = {
      ...(instructorId && { instructorId }),
      ...(category && { category }),
      ...(status && { status })
    };

    const [courses, total] = await Promise.all([
      this.prisma.course.findMany({
        where,
        include: {
          instructor: {
            select: { id: true, name: true, avatar: true }
          },
          _count: {
            select: { enrollments: true }
          }
        },
        orderBy: { createdAt: 'desc' },
        skip: (page - 1) * pageSize,
        take: pageSize
      }),
      this.prisma.course.count({ where })
    ]);

    return {
      data: courses,
      meta: {
        page,
        pageSize,
        total,
        totalPages: Math.ceil(total / pageSize)
      }
    };
  }
}
```

**Query Performance Monitoring**:
```typescript
// apps/backend/src/common/prisma-logger.middleware.ts
import { Injectable, NestMiddleware, Logger } from '@nestjs/common';

@Injectable()
export class PrismaLoggerMiddleware implements NestMiddleware {
  private readonly logger = new Logger('PrismaQuery');

  use(req: any, res: any, next: () => void) {
    // Log slow queries
    const originalQuery = req.db?.query;
    if (originalQuery) {
      req.db.query = async (...args: any[]) => {
        const start = Date.now();
        const result = await originalQuery.apply(req.db, args);
        const duration = Date.now() - start;

        if (duration > 100) {
          this.logger.warn(`Slow query detected: ${duration}ms`);
        }

        return result;
      };
    }
    next();
  }
}
```

**Key Benefits**:
- ✅ 10-100x query speedup with proper indexes
- ✅ Eliminates N+1 query problems
- ✅ Reduces database load
- ✅ Improves API response times

**Full Guide**: [database/database-optimization.md](database/database-optimization.md)

---

### Pattern 4: HTTP Caching Strategy

**When**: Reducing redundant API calls

**Cache Interceptor**:
```typescript
// apps/frontend/src/app/core/interceptors/http-cache.interceptor.ts
import { HttpInterceptorFn, HttpResponse } from '@angular/common/http';
import { inject } from '@angular/core';
import { of } from 'rxjs';
import { tap } from 'rxjs/operators';

interface CacheEntry {
  response: HttpResponse<any>;
  timestamp: number;
}

class HttpCacheService {
  private cache = new Map<string, CacheEntry>();
  private readonly DEFAULT_TTL = 5 * 60 * 1000; // 5 minutes

  get(url: string): HttpResponse<any> | null {
    const entry = this.cache.get(url);
    if (!entry) return null;

    // Check if expired
    if (Date.now() - entry.timestamp > this.DEFAULT_TTL) {
      this.cache.delete(url);
      return null;
    }

    return entry.response;
  }

  set(url: string, response: HttpResponse<any>): void {
    this.cache.set(url, {
      response,
      timestamp: Date.now()
    });
  }

  clear(): void {
    this.cache.clear();
  }

  clearPattern(pattern: RegExp): void {
    for (const key of this.cache.keys()) {
      if (pattern.test(key)) {
        this.cache.delete(key);
      }
    }
  }
}

export const httpCacheInterceptor: HttpInterceptorFn = (req, next) => {
  const cache = inject(HttpCacheService);

  // Only cache GET requests
  if (req.method !== 'GET') {
    return next(req);
  }

  // Skip caching for real-time data
  if (req.url.includes('/realtime/') || req.url.includes('/live/')) {
    return next(req);
  }

  // Check cache
  const cached = cache.get(req.url);
  if (cached) {
    return of(cached.clone());
  }

  // Fetch and cache
  return next(req).pipe(
    tap(event => {
      if (event instanceof HttpResponse && event.status === 200) {
        cache.set(req.url, event.clone());
      }
    })
  );
};

// Register in app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(
      withInterceptors([httpCacheInterceptor])
    )
  ]
};
```

**Backend Response Caching**:
```typescript
// apps/backend/src/common/decorators/cache.decorator.ts
import { UseInterceptors } from '@nestjs/common';
import { CacheInterceptor, CacheTTL } from '@nestjs/cache-manager';

// Usage in controller
@Controller('courses')
export class CoursesController {
  // Cache for 5 minutes
  @Get()
  @UseInterceptors(CacheInterceptor)
  @CacheTTL(300)
  async getCourses() {
    return this.coursesService.getCourses();
  }

  // Don't cache user-specific data
  @Get('my-courses')
  async getMyCourses(@CurrentUser() user: User) {
    return this.coursesService.getCoursesForUser(user.id);
  }
}
```

**Key Benefits**:
- ✅ Reduces API calls by 50-80%
- ✅ Faster page loads
- ✅ Reduces server load
- ✅ Better user experience

**Full Guide**: [backend/backend-optimization.md](backend/backend-optimization.md)

---

### Pattern 5: Core Web Vitals Optimization

**When**: Improving Lighthouse scores and user experience

**Image Optimization**:
```typescript
// apps/frontend/src/app/courses/course-card.component.ts
import { Component, input } from '@angular/core';
import { NgOptimizedImage } from '@angular/common';

@Component({
  selector: 'app-course-card',
  standalone: true,
  imports: [NgOptimizedImage],
  template: `
    <mat-card class="course-card">
      <!-- Use NgOptimizedImage for automatic optimization -->
      <img
        [ngSrc]="course().thumbnail"
        width="400"
        height="300"
        [alt]="course().title"
        priority="auto">

      <!-- Or manual responsive images -->
      <img
        [src]="course().thumbnail"
        [srcset]="course().thumbnailSrcset"
        sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 400px"
        [alt]="course().title"
        loading="lazy"
        width="400"
        height="300">

      <mat-card-content>
        <h3>{{ course().title }}</h3>
        <p>{{ course().description }}</p>
      </mat-card-content>
    </mat-card>
  `,
  styles: [`
    .course-card {
      /* Reserve space to prevent CLS */
      img {
        aspect-ratio: 4 / 3;
        width: 100%;
        height: auto;
        object-fit: cover;
      }
    }
  `]
})
export class CourseCardComponent {
  course = input.required<Course>();
}
```

**Font Loading Optimization**:
```html
<!-- apps/frontend/src/index.html -->
<head>
  <!-- Preconnect to font providers -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

  <!-- Preload critical fonts -->
  <link rel="preload" as="font" type="font/woff2"
    href="/assets/fonts/inter-regular.woff2" crossorigin>

  <!-- Load fonts with font-display: swap -->
  <style>
    @font-face {
      font-family: 'Inter';
      src: url('/assets/fonts/inter-regular.woff2') format('woff2');
      font-display: swap;
      font-weight: 400;
    }
  </style>
</head>
```

**CLS Prevention**:
```scss
// apps/frontend/src/styles.scss

// Reserve space for images
.course-image {
  aspect-ratio: 16 / 9;
  width: 100%;
  height: auto;
}

// Reserve space for skeleton loaders
.skeleton {
  width: 100%;
  height: 200px;
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: loading 1.5s infinite;
}

@keyframes loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

**Key Metrics**:
- ✅ LCP <2.5s (image optimization, CDN)
- ✅ CLS <0.1 (reserve space, no layout shifts)
- ✅ FCP <1.8s (critical CSS, preload fonts)
- ✅ TTI <3.8s (code splitting, defer JS)

**Full Guide**: [measurement/profiling-tools.md](measurement/profiling-tools.md)

---

## Decision Trees

### Which Optimization to Apply?

```
Performance issue?
├─ Initial load slow → Bundle optimization (lazy loading, @defer)
├─ Runtime slow → OnPush + signals, virtual scrolling
├─ API slow → Database indexes, query optimization, caching
├─ Images slow → Lazy loading, NgOptimizedImage, CDN
└─ Low Lighthouse → All of the above + Core Web Vitals
```

### Bundle Size Too Large?

```
Main bundle >300KB?
├─ Lazy load feature modules → ✅
├─ Use @defer for heavy components → ✅
├─ Check for duplicate dependencies → Use source-map-explorer
├─ Tree shake unused code → Check imports
└─ Consider code splitting → Split vendor bundles
```

---

## Validation Checklist

After optimization:

### Frontend
- [ ] Main bundle <200KB
- [ ] Total initial bundle <500KB
- [ ] OnPush enabled on all components
- [ ] Lazy loading configured for routes
- [ ] @defer used for heavy components
- [ ] Virtual scrolling for long lists
- [ ] Lighthouse score >90

### Backend
- [ ] All queries <100ms
- [ ] HTTP caching configured
- [ ] No N+1 query problems
- [ ] Proper pagination implemented
- [ ] Response compression enabled

### Database
- [ ] Indexes on all foreign keys
- [ ] Indexes on commonly filtered columns
- [ ] Query plans reviewed (EXPLAIN ANALYZE)
- [ ] Connection pooling configured

### Core Web Vitals
- [ ] LCP <2.5s
- [ ] CLS <0.1
- [ ] FCP <1.8s
- [ ] TTI <3.8s

---

## Common Issues & Solutions

### Issue 1: "Bundle size increased after adding library"

**Problem**: New dependency added 500KB to bundle

**Solution**:
```typescript
// Use dynamic imports for heavy libraries
async loadHeavyLibrary() {
  const { HeavyLib } = await import('heavy-library');
  return new HeavyLib();
}

// Or use @defer
@defer (on interaction) {
  <app-component-using-heavy-lib></app-component-using-heavy-lib>
}
```

---

### Issue 2: "OnPush not detecting changes"

**Problem**: Component not updating with OnPush

**Solution**:
```typescript
// Use signals - they work automatically with OnPush
data = signal<Data>([]);

// Or manually trigger change detection
constructor(private cdr: ChangeDetectorRef) {}

updateData(newData: Data[]) {
  this.data = newData;
  this.cdr.markForCheck(); // Trigger change detection
}
```

---

## Integration with Other Skills

### With testing-generation (Skill 10)
- Performance tests in test suites
- Load testing with Cypress
- Bundle size regression tests

### With docker-deployment (Skill 13)
- Production build optimization
- Gzip compression in nginx
- CDN configuration

---

## Tips & Best Practices

### Frontend
✅ Always use OnPush with signals
✅ Lazy load routes aggressively
✅ Use @defer for heavy components
✅ Implement virtual scrolling for >100 items
✅ Optimize images with NgOptimizedImage
❌ Don't use Default change detection
❌ Don't load all data upfront
❌ Don't skip track in @for loops

### Backend
✅ Add indexes for foreign keys
✅ Use pagination for all lists
✅ Implement HTTP caching
✅ Monitor slow queries
❌ Don't create N+1 queries
❌ Don't fetch unnecessary data
❌ Don't skip query optimization

### Measurement
✅ Monitor Lighthouse scores
✅ Track Core Web Vitals
✅ Use bundle analyzer
✅ Profile with Chrome DevTools
✅ Set up performance budgets

---

## Additional Resources

### Frontend Optimization
- [Bundle Optimization](frontend/bundle-optimization.md) - Complete bundle reduction guide
- [Runtime Optimization](frontend/runtime-optimization.md) - OnPush, signals, virtual scrolling

### Backend Optimization
- [Backend Optimization](backend/backend-optimization.md) - Caching, compression, profiling

### Database Optimization
- [Database Optimization](database/database-optimization.md) - Indexes, query plans, monitoring

### Measurement
- [Profiling Tools](measurement/profiling-tools.md) - Lighthouse, DevTools, monitoring

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: testing-generation, docker-deployment, supabase-integration
