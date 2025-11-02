# Deferrable Views (@defer) - Complete Reference

## Overview

Deferrable views (`@defer`) allow you to lazy load components, directives, and pipes only when needed. This dramatically reduces initial bundle size and improves application performance by deferring non-critical content.

---

## Why Use @defer?

### Problems It Solves

1. **Large Initial Bundle**: Heavy components loaded eagerly
2. **Poor Performance**: Unnecessary JavaScript execution on load
3. **Slow First Paint**: Too much content rendered immediately
4. **Wasted Resources**: Loading features users might not need

### Benefits

- **Smaller Bundles**: 20-40% reduction in initial bundle size
- **Faster Load Times**: Improved LCP (Largest Contentful Paint)
- **Better UX**: Progressive loading with proper states
- **Automatic Code Splitting**: No manual webpack configuration needed

---

## Basic Syntax

### Minimal @defer

```html
@defer {
  <app-heavy-component />
}
```

**Note**: By default, defers immediately. Use triggers for better control.

---

## Defer Triggers

### 1. on viewport (Most Common)

Load when element enters viewport:

```html
@defer (on viewport) {
  <app-analytics-chart [data]="chartData()" />
}
```

**Use for**:
- Below-the-fold content
- Charts and visualizations
- Large tables or lists
- Non-critical sections

### 2. on idle

Load when browser is idle:

```html
@defer (on idle) {
  <app-notifications-panel />
}
```

**Use for**:
- Background features
- Non-urgent updates
- Prefetching content
- Analytics or tracking

### 3. on interaction

Load when user interacts (click, mouseenter, focus, etc.):

```html
@defer (on interaction) {
  <app-advanced-filters />
} @placeholder {
  <button>Show Advanced Filters</button>
}
```

**Use for**:
- Modals and dialogs
- Expandable panels
- Dropdowns and popovers
- Advanced features

### 4. on immediate

Load immediately (useful with prefetch):

```html
@defer (on immediate; prefetch on idle) {
  <app-feature />
}
```

**Use for**:
- Critical content that should prefetch
- A/B testing scenarios

### 5. on timer(X)

Load after X milliseconds:

```html
@defer (on timer(5000ms)) {
  <app-promotional-banner />
}
```

**Use for**:
- Delayed promotions
- Time-based features
- Staggered loading

### 6. on hover

Load on mouse hover:

```html
@defer (on hover) {
  <app-tooltip-content />
} @placeholder {
  <span class="tooltip-trigger">Hover me</span>
}
```

**Use for**:
- Tooltips
- Preview cards
- Hover menus

### 7. when (condition)

Load when condition becomes true:

```html
@defer (when isAdvancedMode()) {
  <app-advanced-editor />
}
```

**Use for**:
- Feature flags
- Permission-based features
- Dynamic conditions

---

## Combining Triggers

Use multiple triggers with `or`:

```html
@defer (on viewport; on timer(10s)) {
  <app-feature />
}
```

Loads when **either** condition is met.

---

## Defer Blocks

### @placeholder

Shown before loading starts:

```html
@defer (on viewport) {
  <app-chart />
} @placeholder {
  <div class="chart-skeleton">
    <!-- Skeleton loader UI -->
  </div>
}
```

**Options**:
- `minimum Xms`: Show for at least X milliseconds

```html
@defer (on viewport) {
  <app-chart />
} @placeholder (minimum 500ms) {
  <div class="skeleton"></div>
}
```

### @loading

Shown while loading (after trigger):

```html
@defer (on viewport) {
  <app-heavy-table />
} @placeholder {
  <div class="table-skeleton"></div>
} @loading (after 100ms; minimum 1s) {
  <mat-spinner />
}
```

**Options**:
- `after Xms`: Show only if loading takes longer than X ms
- `minimum Xms`: Show for at least X ms (prevents flash)

### @error

Shown if loading fails:

```html
@defer (on viewport) {
  <app-external-widget />
} @error {
  <div class="error-state">
    <mat-icon>error</mat-icon>
    <p>Failed to load widget</p>
    <button (click)="retry()">Retry</button>
  </div>
}
```

---

## Prefetching

### What is Prefetching?

Prefetching downloads the component code **before** it's needed, but doesn't render it yet.

### Prefetch Triggers

```html
@defer (on viewport; prefetch on idle) {
  <app-chart />
}
```

**Common Patterns**:
- `prefetch on idle`: Download when browser is idle
- `prefetch on viewport`: Download when nearby element enters viewport
- `prefetch on hover`: Download on mouse hover (for fast interactions)
- `prefetch on immediate`: Download immediately

### When to Prefetch

**DO prefetch when**:
- Component is likely to be needed soon
- User is on fast connection
- Component is medium-sized (not tiny, not huge)

**DON'T prefetch when**:
- Component is rarely used
- Component is extremely large
- User is on slow connection (respect data limits)

---

## Real-World Patterns

### Pattern 1: Analytics Dashboard

```typescript
@Component({
  template: `
    <!-- Critical content loads immediately -->
    <app-dashboard-header />
    <app-key-metrics [data]="metrics()" />

    <!-- Charts defer on viewport, prefetch on idle -->
    @defer (on viewport; prefetch on idle) {
      <app-revenue-chart [data]="revenueData()" />
    } @placeholder (minimum 500ms) {
      <div class="chart-skeleton"></div>
    } @loading (after 100ms; minimum 1s) {
      <mat-spinner diameter="40" />
    }

    @defer (on viewport; prefetch on idle) {
      <app-enrollment-trends [data]="enrollmentData()" />
    } @placeholder (minimum 500ms) {
      <div class="chart-skeleton"></div>
    }

    <!-- Heavy data table defers on viewport -->
    @defer (on viewport) {
      <app-student-table [students]="students()" />
    } @placeholder {
      <div class="table-skeleton"></div>
    }
  `
})
export class DashboardComponent {
  metrics = signal<Metrics>({});
  revenueData = signal<ChartData>([]);
  enrollmentData = signal<ChartData>([]);
  students = signal<Student[]>([]);
}
```

### Pattern 2: Course Detail Page

```html
<div class="course-detail">
  <!-- Above the fold - loads immediately -->
  <app-course-header [course]="course()" />
  <app-course-description [description]="course()?.description" />
  <app-enrollment-button [courseId]="course()?.id" />

  <!-- Below the fold - defer on viewport -->
  @defer (on viewport; prefetch on idle) {
    <app-course-curriculum [modules]="course()?.modules" />
  } @placeholder {
    <div class="curriculum-skeleton"></div>
  }

  @defer (on viewport) {
    <app-instructor-bio [instructor]="course()?.instructor" />
  } @placeholder {
    <div class="bio-skeleton"></div>
  }

  @defer (on viewport) {
    <app-student-reviews [courseId]="course()?.id" />
  } @placeholder {
    <div class="reviews-skeleton"></div>
  }

  <!-- Heavy interactive editor - defer on interaction -->
  @defer (on interaction) {
    <app-code-playground />
  } @placeholder {
    <button class="show-playground">Try Code Playground</button>
  }
</div>
```

### Pattern 3: Modal/Dialog

```typescript
@Component({
  template: `
    <button (click)="showDialog.set(true)">Open Settings</button>

    @defer (when showDialog()) {
      <app-settings-dialog (close)="showDialog.set(false)" />
    }
  `
})
export class FeatureComponent {
  showDialog = signal(false);
}
```

### Pattern 4: Feature Flag

```typescript
@Component({
  template: `
    @defer (when hasFeatureAccess() && isEnabled()) {
      <app-experimental-feature />
    } @placeholder {
      <p>Feature not available</p>
    }
  `
})
export class AppComponent {
  private featureFlags = inject(FeatureFlagService);

  hasFeatureAccess = this.featureFlags.has('advanced-analytics');
  isEnabled = signal(false);

  ngOnInit() {
    // Enable after checking permissions
    this.permissionService.check('analytics').then(result => {
      this.isEnabled.set(result);
    });
  }
}
```

### Pattern 5: Progressive Enhancement

```html
<div class="article">
  <!-- Essential content -->
  <h1>{{ article().title }}</h1>
  <div [innerHTML]="article().content"></div>

  <!-- Enhanced features defer on idle -->
  @defer (on idle) {
    <app-related-articles [articleId]="article().id" />
  }

  @defer (on idle) {
    <app-social-sharing [url]="article().url" />
  }

  @defer (on idle) {
    <app-comment-section [articleId]="article().id" />
  }
</div>
```

### Pattern 6: Heavy Third-Party Libraries

```html
<!-- Monaco Code Editor (large bundle) -->
@defer (on interaction; prefetch on hover) {
  <app-monaco-editor
    [code]="code()"
    [language]="language()"
    (codeChange)="updateCode($event)" />
} @placeholder {
  <div class="editor-placeholder">
    <button>Load Code Editor</button>
    <p>Click to load editor (2MB)</p>
  </div>
} @loading (minimum 1s) {
  <div class="editor-loading">
    <mat-spinner />
    <p>Loading editor...</p>
  </div>
}
```

---

## Performance Best Practices

### 1. Strategic Placement

```html
<!-- ✅ Good: Defer heavy, non-critical content -->
@defer (on viewport) {
  <app-analytics-dashboard />
}

<!-- ❌ Bad: Deferring critical above-the-fold content -->
@defer (on viewport) {
  <app-page-title /> <!-- User sees blank space! -->
}
```

### 2. Appropriate Triggers

```html
<!-- ✅ Good: Chart defers on viewport -->
@defer (on viewport; prefetch on idle) {
  <app-heavy-chart />
}

<!-- ❌ Bad: Header defers on interaction -->
@defer (on interaction) {
  <app-page-header /> <!-- Header should load immediately! -->
}
```

### 3. Prefetch Strategy

```html
<!-- ✅ Good: Prefetch likely-needed content -->
@defer (on viewport; prefetch on idle) {
  <app-course-content />
}

<!-- ❌ Bad: No prefetch for important content -->
@defer (on interaction) {
  <app-critical-form /> <!-- Might feel sluggish -->
}
```

### 4. Loading States

```html
<!-- ✅ Good: Proper loading states -->
@defer (on viewport) {
  <app-content />
} @placeholder (minimum 500ms) {
  <div class="skeleton"></div>
} @loading (after 100ms; minimum 1s) {
  <mat-spinner />
}

<!-- ❌ Bad: No loading feedback -->
@defer (on viewport) {
  <app-content />
}
<!-- User sees nothing while loading -->
```

---

## When NOT to Use @defer

**DON'T defer**:
1. **Above-the-fold content**: Critical for LCP
2. **Small components**: Overhead not worth it (<10KB)
3. **Always-visible UI**: Navigation, headers, footers
4. **SEO-critical content**: Won't be indexed properly

---

## Measuring Impact

### Before @defer

```typescript
// All components loaded eagerly
Initial Bundle: 1.2MB
LCP: 3.5s
```

### After @defer

```typescript
// Heavy components deferred
Initial Bundle: 720KB (-40%)
LCP: 2.1s (-40%)
Deferred chunks: 4 x ~120KB each
```

### How to Measure

1. **Bundle Analysis**:
   ```bash
   ng build --stats-json
   npx webpack-bundle-analyzer dist/stats.json
   ```

2. **Lighthouse**: Check LCP, FCP metrics

3. **Network Tab**: Verify chunks load on demand

---

## Common Issues

### Issue 1: Defer Not Triggering

**Problem**: Component never loads

```html
<!-- ❌ Wrong: Element not in viewport -->
@defer (on viewport) {
  <app-feature />
}
<!-- Placeholder has height: 0, never enters viewport! -->
```

**Solution**: Give placeholder dimensions

```html
<!-- ✅ Correct -->
@defer (on viewport) {
  <app-feature />
} @placeholder {
  <div style="min-height: 400px;" class="skeleton"></div>
}
```

### Issue 2: Flash of Content

**Problem**: Loading spinner flashes briefly

```html
<!-- ❌ No minimum duration -->
@defer (on viewport) {
  <app-fast-component />
} @loading {
  <mat-spinner />
}
```

**Solution**: Use `minimum` parameter

```html
<!-- ✅ Prevents flash -->
@defer (on viewport) {
  <app-fast-component />
} @loading (after 100ms; minimum 1s) {
  <mat-spinner />
}
```

### Issue 3: Nested Defers

**Problem**: Too much nesting

```html
<!-- ❌ Overly complex -->
@defer (on viewport) {
  <div>
    @defer (on idle) {
      <app-feature />
    }
  </div>
}
```

**Solution**: Simplify trigger logic

```html
<!-- ✅ Single defer with appropriate trigger -->
@defer (on viewport; prefetch on idle) {
  <app-feature />
}
```

---

## Migration Guide

### From Route-Level Lazy Loading

**Before**:
```typescript
// routes.ts
{
  path: 'analytics',
  loadComponent: () =>
    import('./analytics/analytics.component').then(m => m.AnalyticsComponent)
}
```

**After**: Keep route lazy loading + add @defer for sub-components

```typescript
// analytics.component.ts
@Component({
  template: `
    <h1>Analytics</h1>

    @defer (on viewport) {
      <app-heavy-chart />
    }
  `
})
export class AnalyticsComponent {}
```

---

## Testing Deferred Components

```typescript
import { ComponentFixture, TestBed } from '@angular/core/testing';

describe('DashboardComponent', () => {
  let component: DashboardComponent;
  let fixture: ComponentFixture<DashboardComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [DashboardComponent]
    }).compileComponents();

    fixture = TestBed.createComponent(DashboardComponent);
    component = fixture.componentInstance;
  });

  it('should defer load chart', async () => {
    fixture.detectChanges();

    // Placeholder should be visible initially
    expect(fixture.nativeElement.querySelector('.chart-skeleton')).toBeTruthy();

    // Trigger defer (simulate viewport entry)
    // Note: Testing @defer requires special utilities (coming in future Angular versions)

    // For now, test the loaded component separately
  });
});
```

---

**See Also**:
- [../signals/signal-basics.md](../signals/signal-basics.md) - Signals with deferred components
- [../control-flow/control-flow-patterns.md](../control-flow/control-flow-patterns.md) - Control flow in deferred blocks
- [../examples/complete-components.md](../examples/complete-components.md) - Complete examples
