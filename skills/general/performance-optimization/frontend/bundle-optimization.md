# Bundle Optimization Complete

Complete guide to reducing bundle size for faster initial loads.

---

## Strategy Overview

| Technique | Savings | Difficulty | Priority |
|-----------|---------|------------|----------|
| Lazy loading routes | 40-60% | Low | High |
| @defer blocks | 20-40% | Low | High |
| Tree shaking | 10-20% | Low | Medium |
| Dynamic imports | 15-30% | Medium | Medium |

**Target**: Main bundle <200KB, total initial <500KB

---

## Lazy Loading Routes

### Complete Route Configuration

```typescript
// apps/frontend/src/app/app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './core/guards/auth.guard';
import { adminGuard } from './core/guards/admin.guard';

export const routes: Routes = [
  // Eager load: Only critical routes (auth, home)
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
  {
    path: 'register',
    loadComponent: () => import('./auth/register.component')
      .then(m => m.RegisterComponent)
  },

  // Lazy load: Dashboard (only for authenticated users)
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard/dashboard.component')
      .then(m => m.DashboardComponent),
    canActivate: [authGuard]
  },

  // Lazy load: Courses feature module
  {
    path: 'courses',
    loadChildren: () => import('./courses/courses.routes')
      .then(m => m.COURSES_ROUTES),
    canActivate: [authGuard]
  },

  // Lazy load: Assignments feature
  {
    path: 'assignments',
    loadChildren: () => import('./assignments/assignments.routes')
      .then(m => m.ASSIGNMENTS_ROUTES),
    canActivate: [authGuard]
  },

  // Lazy load: Admin (smallest user group)
  {
    path: 'admin',
    loadChildren: () => import('./admin/admin.routes')
      .then(m => m.ADMIN_ROUTES),
    canActivate: [adminGuard]
  }
];
```

### Feature Module Routes

```typescript
// apps/frontend/src/app/courses/courses.routes.ts
import { Routes } from '@angular/router';

export const COURSES_ROUTES: Routes = [
  {
    path: '',
    loadComponent: () => import('./course-list/course-list.component')
      .then(m => m.CourseListComponent)
  },
  {
    path: ':id',
    loadComponent: () => import('./course-detail/course-detail.component')
      .then(m => m.CourseDetailComponent)
  },
  {
    path: ':id/edit',
    loadComponent: () => import('./course-edit/course-edit.component')
      .then(m => m.CourseEditComponent)
  }
];
```

---

## @defer Blocks

### Heavy Component Deferring

```typescript
// apps/frontend/src/app/dashboard/dashboard.component.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-dashboard',
  standalone: true,
  template: `
    <div class="dashboard">
      <h1>Dashboard</h1>

      <!-- Defer chart library (large dependency) -->
      @defer (on viewport; prefetch on idle) {
        <app-analytics-chart
          [data]="chartData()"
          [options]="chartOptions()">
        </app-analytics-chart>
      } @placeholder (minimum 500ms) {
        <div class="chart-skeleton">
          <mat-progress-spinner mode="indeterminate"></mat-progress-spinner>
          <p>Loading chart...</p>
        </div>
      } @loading (after 100ms; minimum 500ms) {
        <div class="chart-loading">
          <mat-spinner diameter="40"></mat-spinner>
        </div>
      } @error {
        <div class="chart-error">
          <mat-icon>error</mat-icon>
          <p>Failed to load chart</p>
          <button mat-button (click)="retryChart()">Retry</button>
        </div>
      }

      <!-- Defer rich text editor until needed -->
      @defer (on interaction(editorTrigger)) {
        <app-rich-text-editor
          [(content)]="announcement"
          [options]="editorOptions">
        </app-rich-text-editor>
      } @placeholder {
        <button mat-raised-button #editorTrigger color="primary">
          Create Announcement
        </button>
      }

      <!-- Defer submission table until immediate (after initial render) -->
      @defer (on immediate) {
        <app-submission-table
          [submissions]="submissions()"
          (grade)="onGrade($event)">
        </app-submission-table>
      } @placeholder {
        <div class="table-skeleton">
          @for (i of [1,2,3,4,5]; track i) {
            <div class="skeleton-row"></div>
          }
        </div>
      }

      <!-- Defer file uploader until interaction -->
      @defer (on interaction(uploadTrigger); prefetch on idle) {
        <app-file-uploader
          [accept]="'.pdf,.docx,.zip'"
          (upload)="onUpload($event)">
        </app-file-uploader>
      } @placeholder {
        <button mat-button #uploadTrigger>
          <mat-icon>upload</mat-icon>
          Upload Files
        </button>
      }
    </div>
  `,
  styles: [`
    .chart-skeleton {
      height: 400px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #f5f5f5;
      border-radius: 8px;
    }

    .skeleton-row {
      height: 60px;
      margin: 8px 0;
      background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
      background-size: 200% 100%;
      animation: loading 1.5s infinite;
    }

    @keyframes loading {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }
  `]
})
export class DashboardComponent {
  chartData = signal<ChartData>([]);
  chartOptions = signal<ChartOptions>({});
  submissions = signal<Submission[]>([]);
  announcement = signal('');

  editorOptions = {
    toolbar: ['bold', 'italic', 'link'],
    placeholder: 'Write your announcement...'
  };

  retryChart() {
    // Retry loading chart
  }

  onGrade(submission: Submission) {
    // Handle grading
  }

  onUpload(files: File[]) {
    // Handle file upload
  }
}
```

### @defer Trigger Options

```typescript
// 1. on viewport - Load when visible
@defer (on viewport) {
  <app-heavy-component></app-heavy-component>
}

// 2. on idle - Load when browser idle
@defer (on idle) {
  <app-background-component></app-background-component>
}

// 3. on immediate - Load right after initial render
@defer (on immediate) {
  <app-below-fold-component></app-below-fold-component>
}

// 4. on timer - Load after delay
@defer (on timer(5000ms)) {
  <app-delayed-component></app-delayed-component>
}

// 5. on interaction - Load on click/focus
@defer (on interaction(trigger)) {
  <app-interactive-component></app-interactive-component>
} @placeholder {
  <button #trigger>Load Component</button>
}

// 6. on hover - Load on mouse enter
@defer (on hover(trigger)) {
  <app-tooltip-content></app-tooltip-content>
} @placeholder {
  <div #trigger>Hover me</div>
}

// 7. Combine triggers
@defer (on viewport; prefetch on idle) {
  <app-component></app-component>
}
```

---

## Bundle Analysis

### Generate and Analyze

```bash
# Build with stats
pnpm nx build frontend --configuration=production --stats-json

# Analyze with webpack-bundle-analyzer
npx webpack-bundle-analyzer dist/apps/frontend/stats.json

# Alternative: source-map-explorer
npm install -g source-map-explorer
source-map-explorer dist/apps/frontend/*.js

# Check gzipped sizes
find dist/apps/frontend -name "*.js" -exec gzip -c {} \; | wc -c
```

### Bundle Size Targets

```bash
# Check bundle sizes
ls -lh dist/apps/frontend/*.js

# Expected output:
# main.js          150-200 KB  (Critical: <300KB)
# polyfills.js     30-50 KB
# Feature chunks:
#   courses.js     80-100 KB
#   admin.js       60-80 KB
#   dashboard.js   70-90 KB

# Total initial load: <500KB
```

---

## Tree Shaking

### Optimize Imports

```typescript
// ❌ BAD - Imports entire lodash
import _ from 'lodash';
_.debounce(fn, 300);

// ✅ GOOD - Import specific function
import { debounce } from 'lodash-es';
debounce(fn, 300);

// ❌ BAD - Imports all Material icons
import * as MatIcons from '@angular/material/icons';

// ✅ GOOD - Import only used icons (handled by Angular automatically)
import { MatIconModule } from '@angular/material/icon';

// ❌ BAD - Barrel imports can prevent tree shaking
import { ComponentA, ComponentB, ComponentC } from './components';

// ✅ GOOD - Direct imports
import { ComponentA } from './components/component-a';
```

### Configure Tree Shaking

```json
// tsconfig.json
{
  "compilerOptions": {
    "module": "ES2022",
    "moduleResolution": "node",
    "target": "ES2022",
    "lib": ["ES2022", "dom"]
  }
}
```

```typescript
// angular.json - Production optimizations
{
  "projects": {
    "frontend": {
      "architect": {
        "build": {
          "configurations": {
            "production": {
              "optimization": true,
              "buildOptimizer": true,
              "sourceMap": false,
              "namedChunks": false,
              "extractLicenses": true,
              "vendorChunk": false
            }
          }
        }
      }
    }
  }
}
```

---

## Dynamic Imports

### Conditional Heavy Libraries

```typescript
// apps/frontend/src/app/courses/course-content.component.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-course-content',
  template: `
    <button mat-button (click)="loadPdfViewer()">View PDF</button>

    @if (pdfViewer()) {
      <div id="pdf-container"></div>
    }
  `
})
export class CourseContentComponent {
  pdfViewer = signal<any>(null);

  async loadPdfViewer() {
    // Only load PDF.js when needed
    const pdfjs = await import('pdfjs-dist');

    pdfjs.GlobalWorkerOptions.workerSrc =
      'https://cdn.jsdelivr.net/npm/pdfjs-dist@3.11.174/build/pdf.worker.min.js';

    this.pdfViewer.set(pdfjs);
    this.renderPdf();
  }

  async renderPdf() {
    const pdf = await this.pdfViewer().getDocument('/path/to/file.pdf');
    // Render PDF...
  }
}
```

---

## Performance Budget

### Configure in angular.json

```json
{
  "projects": {
    "frontend": {
      "architect": {
        "build": {
          "configurations": {
            "production": {
              "budgets": [
                {
                  "type": "initial",
                  "maximumWarning": "500kb",
                  "maximumError": "800kb"
                },
                {
                  "type": "anyComponentStyle",
                  "maximumWarning": "6kb",
                  "maximumError": "10kb"
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

---

## Verification

```bash
# 1. Build for production
pnpm nx build frontend --configuration=production

# 2. Check bundle sizes
ls -lh dist/apps/frontend/*.js

# 3. Verify main bundle <200KB
du -h dist/apps/frontend/main.*.js

# 4. Check total initial load
find dist/apps/frontend -name "main.*.js" -o -name "polyfills.*.js" | xargs du -ch

# 5. Generate stats
pnpm nx build frontend --stats-json
npx webpack-bundle-analyzer dist/apps/frontend/stats.json
```

---

## Key Takeaways

✅ Lazy load all feature modules
✅ Use @defer for heavy components (charts, editors)
✅ Analyze bundle with webpack-bundle-analyzer
✅ Set performance budgets in angular.json
✅ Use specific imports (not barrel imports)
✅ Dynamic import heavy libraries
✅ Target: <200KB main, <500KB total initial
