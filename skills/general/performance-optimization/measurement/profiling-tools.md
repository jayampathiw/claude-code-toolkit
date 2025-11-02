# Profiling and Measurement Tools Complete

Complete guide to measuring and profiling performance.

---

## Core Web Vitals

### What are Core Web Vitals?

| Metric | What It Measures | Target | Critical |
|--------|------------------|--------|----------|
| **LCP** (Largest Contentful Paint) | Loading performance | <2.5s | <4s |
| **FID** (First Input Delay) | Interactivity | <100ms | <300ms |
| **CLS** (Cumulative Layout Shift) | Visual stability | <0.1 | <0.25 |
| **FCP** (First Contentful Paint) | Initial render | <1.8s | <3s |
| **TTI** (Time to Interactive) | Full interactivity | <3.8s | <5s |
| **TBT** (Total Blocking Time) | Main thread blocking | <200ms | <600ms |

---

## Lighthouse

### Run Lighthouse

```bash
# 1. Install Lighthouse CLI
npm install -g lighthouse

# 2. Run audit (development)
lighthouse http://localhost:4200 --view

# 3. Run audit (production)
lighthouse https://compileforge.com --view

# 4. Run audit with specific categories
lighthouse https://compileforge.com \
  --only-categories=performance,accessibility,best-practices,seo \
  --output=html \
  --output-path=./lighthouse-report.html

# 5. Run mobile audit
lighthouse https://compileforge.com \
  --preset=mobile \
  --output=json \
  --output-path=./lighthouse-mobile.json
```

### Lighthouse CI in GitHub Actions

```yaml
# .github/workflows/lighthouse-ci.yml
name: Lighthouse CI

on:
  pull_request:
    branches: [main, develop]

jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: pnpm install

      - name: Build app
        run: pnpm nx build frontend --configuration=production

      - name: Run Lighthouse CI
        uses: treosh/lighthouse-ci-action@v10
        with:
          urls: |
            http://localhost:4200
            http://localhost:4200/courses
            http://localhost:4200/dashboard
          uploadArtifacts: true
          temporaryPublicStorage: true
```

### Lighthouse Budget File

```json
// lighthouserc.json
{
  "ci": {
    "collect": {
      "staticDistDir": "./dist/apps/frontend",
      "numberOfRuns": 3
    },
    "assert": {
      "preset": "lighthouse:recommended",
      "assertions": {
        "categories:performance": ["error", {"minScore": 0.9}],
        "categories:accessibility": ["error", {"minScore": 0.9}],
        "first-contentful-paint": ["error", {"maxNumericValue": 1800}],
        "largest-contentful-paint": ["error", {"maxNumericValue": 2500}],
        "cumulative-layout-shift": ["error", {"maxNumericValue": 0.1}],
        "total-blocking-time": ["error", {"maxNumericValue": 200}],
        "speed-index": ["error", {"maxNumericValue": 3000}]
      }
    },
    "upload": {
      "target": "temporary-public-storage"
    }
  }
}
```

---

## Chrome DevTools Performance

### Record Performance Profile

```typescript
// 1. Open Chrome DevTools (F12)
// 2. Go to Performance tab
// 3. Click "Record" button
// 4. Interact with your app
// 5. Click "Stop" button

// Analyze the results:
// - Main thread activity (yellow = JS execution)
// - Network requests (blue bars)
// - Frames (green = good, red = dropped frames)
// - Long tasks (>50ms)
```

### Performance Monitoring Code

```typescript
// apps/frontend/src/app/core/services/performance.service.ts
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class PerformanceService {
  // Measure navigation timing
  measureNavigationTiming() {
    if (!window.performance) return;

    const perfData = window.performance.timing;
    const pageLoadTime = perfData.loadEventEnd - perfData.navigationStart;
    const connectTime = perfData.responseEnd - perfData.requestStart;
    const renderTime = perfData.domComplete - perfData.domLoading;

    console.log('Page Load Time:', pageLoadTime, 'ms');
    console.log('Connect Time:', connectTime, 'ms');
    console.log('Render Time:', renderTime, 'ms');

    return { pageLoadTime, connectTime, renderTime };
  }

  // Measure Core Web Vitals
  measureCoreWebVitals() {
    // LCP (Largest Contentful Paint)
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const lastEntry = entries[entries.length - 1];
      console.log('LCP:', lastEntry.renderTime || lastEntry.loadTime);
    }).observe({ entryTypes: ['largest-contentful-paint'] });

    // FID (First Input Delay)
    new PerformanceObserver((list) => {
      list.getEntries().forEach((entry: any) => {
        console.log('FID:', entry.processingStart - entry.startTime);
      });
    }).observe({ entryTypes: ['first-input'] });

    // CLS (Cumulative Layout Shift)
    let clsScore = 0;
    new PerformanceObserver((list) => {
      list.getEntries().forEach((entry: any) => {
        if (!entry.hadRecentInput) {
          clsScore += entry.value;
          console.log('CLS:', clsScore);
        }
      });
    }).observe({ entryTypes: ['layout-shift'] });
  }

  // Measure custom timing
  measureCustomTiming(name: string) {
    performance.mark(`${name}-start`);

    return () => {
      performance.mark(`${name}-end`);
      performance.measure(name, `${name}-start`, `${name}-end`);

      const measure = performance.getEntriesByName(name)[0];
      console.log(`${name}:`, measure.duration, 'ms');

      // Clean up
      performance.clearMarks(`${name}-start`);
      performance.clearMarks(`${name}-end`);
      performance.clearMeasures(name);
    };
  }

  // Usage example
  async loadCourses() {
    const endMeasure = this.measureCustomTiming('load-courses');

    const courses = await this.courseService.getCourses();

    endMeasure(); // Logs: "load-courses: 245ms"

    return courses;
  }
}
```

---

## Bundle Analyzer

### Analyze Bundle Size

```bash
# 1. Build with stats
pnpm nx build frontend --configuration=production --stats-json

# 2. Analyze with webpack-bundle-analyzer
npx webpack-bundle-analyzer dist/apps/frontend/stats.json

# 3. Alternative: source-map-explorer
npm install -g source-map-explorer
source-map-explorer dist/apps/frontend/*.js

# 4. Check gzipped sizes
find dist/apps/frontend -name "*.js" -exec sh -c 'echo "{} $(gzip -c {} | wc -c) bytes (gzipped)"' \;
```

### Bundle Size Budget

```json
// angular.json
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
                },
                {
                  "type": "bundle",
                  "name": "main",
                  "baseline": "150kb",
                  "maximumWarning": "200kb",
                  "maximumError": "300kb"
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

## Network Monitoring

### Monitor API Performance

```typescript
// apps/frontend/src/app/core/interceptors/performance.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { tap } from 'rxjs/operators';

export const performanceInterceptor: HttpInterceptorFn = (req, next) => {
  const start = performance.now();

  return next(req).pipe(
    tap({
      next: (response) => {
        const duration = performance.now() - start;

        // Log slow requests
        if (duration > 1000) {
          console.warn(`Slow API request: ${req.url} - ${duration.toFixed(2)}ms`);
        } else {
          console.log(`API request: ${req.url} - ${duration.toFixed(2)}ms`);
        }

        // Send to analytics
        if (typeof gtag !== 'undefined') {
          gtag('event', 'api_request', {
            url: req.url,
            method: req.method,
            duration: duration,
            status: 'success'
          });
        }
      },
      error: (error) => {
        const duration = performance.now() - start;
        console.error(`Failed API request: ${req.url} - ${duration.toFixed(2)}ms`, error);

        // Send error to analytics
        if (typeof gtag !== 'undefined') {
          gtag('event', 'api_request', {
            url: req.url,
            method: req.method,
            duration: duration,
            status: 'error'
          });
        }
      }
    })
  );
};
```

---

## Real User Monitoring (RUM)

### Google Analytics 4 Web Vitals

```typescript
// apps/frontend/src/app/core/services/analytics.service.ts
import { Injectable } from '@angular/core';

declare const gtag: any;

@Injectable({ providedIn: 'root' })
export class AnalyticsService {
  initWebVitals() {
    // LCP
    new PerformanceObserver((list) => {
      const entries = list.getEntries();
      const lastEntry = entries[entries.length - 1];
      const lcp = lastEntry.renderTime || lastEntry.loadTime;

      gtag('event', 'web_vitals', {
        metric_name: 'LCP',
        metric_value: lcp,
        metric_rating: this.getRating('LCP', lcp)
      });
    }).observe({ entryTypes: ['largest-contentful-paint'] });

    // FID
    new PerformanceObserver((list) => {
      list.getEntries().forEach((entry: any) => {
        const fid = entry.processingStart - entry.startTime;

        gtag('event', 'web_vitals', {
          metric_name: 'FID',
          metric_value: fid,
          metric_rating: this.getRating('FID', fid)
        });
      });
    }).observe({ entryTypes: ['first-input'] });

    // CLS
    let clsScore = 0;
    new PerformanceObserver((list) => {
      list.getEntries().forEach((entry: any) => {
        if (!entry.hadRecentInput) {
          clsScore += entry.value;
        }
      });

      // Report CLS on page unload
      window.addEventListener('beforeunload', () => {
        gtag('event', 'web_vitals', {
          metric_name: 'CLS',
          metric_value: clsScore,
          metric_rating: this.getRating('CLS', clsScore)
        });
      });
    }).observe({ entryTypes: ['layout-shift'] });
  }

  private getRating(metric: string, value: number): string {
    const thresholds = {
      LCP: { good: 2500, needsImprovement: 4000 },
      FID: { good: 100, needsImprovement: 300 },
      CLS: { good: 0.1, needsImprovement: 0.25 }
    };

    const threshold = thresholds[metric];
    if (value <= threshold.good) return 'good';
    if (value <= threshold.needsImprovement) return 'needs improvement';
    return 'poor';
  }
}
```

---

## Database Query Profiling

### Prisma Query Logging

```typescript
// apps/backend/src/prisma/prisma.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient {
  private readonly logger = new Logger('Prisma');
  private queryMetrics = new Map<string, { count: number; totalTime: number }>();

  constructor() {
    super({
      log: [
        { level: 'query', emit: 'event' },
        { level: 'error', emit: 'stdout' },
        { level: 'warn', emit: 'stdout' }
      ]
    });

    this.$on('query' as any, (e: any) => {
      const { query, duration } = e;

      // Log slow queries
      if (duration > 100) {
        this.logger.warn(`Slow query (${duration}ms): ${query}`);
      }

      // Track query metrics
      const existing = this.queryMetrics.get(query) || { count: 0, totalTime: 0 };
      this.queryMetrics.set(query, {
        count: existing.count + 1,
        totalTime: existing.totalTime + duration
      });
    });
  }

  getQueryMetrics() {
    const metrics = Array.from(this.queryMetrics.entries())
      .map(([query, { count, totalTime }]) => ({
        query: query.slice(0, 100),
        count,
        totalTime,
        avgTime: totalTime / count
      }))
      .sort((a, b) => b.totalTime - a.totalTime);

    return metrics;
  }

  resetQueryMetrics() {
    this.queryMetrics.clear();
  }
}
```

---

## Performance Testing

### Load Testing with k6

```javascript
// performance/load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  stages: [
    { duration: '1m', target: 50 },   // Ramp up to 50 users
    { duration: '3m', target: 50 },   // Stay at 50 users
    { duration: '1m', target: 100 },  // Ramp up to 100 users
    { duration: '3m', target: 100 },  // Stay at 100 users
    { duration: '1m', target: 0 }     // Ramp down to 0 users
  ],
  thresholds: {
    http_req_duration: ['p(95)<500'],  // 95% of requests should be below 500ms
    http_req_failed: ['rate<0.01']     // Error rate should be less than 1%
  }
};

export default function () {
  // Test course list endpoint
  let res = http.get('https://api.compileforge.com/courses');

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500,
    'has courses': (r) => JSON.parse(r.body).data.length > 0
  });

  sleep(1);

  // Test course detail endpoint
  res = http.get('https://api.compileforge.com/courses/abc123');

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 200ms': (r) => r.timings.duration < 200
  });

  sleep(1);
}
```

```bash
# Run load test
k6 run performance/load-test.js

# Run with output to InfluxDB
k6 run --out influxdb=http://localhost:8086/k6 performance/load-test.js
```

---

## Performance Checklist

### Frontend Performance

```bash
# 1. Run Lighthouse audit
lighthouse https://compileforge.com --view

# 2. Check bundle size
pnpm nx build frontend --configuration=production --stats-json
npx webpack-bundle-analyzer dist/apps/frontend/stats.json

# 3. Test Core Web Vitals
# Open Chrome DevTools → Performance → Record → Reload page

# 4. Verify lazy loading
# Check Network tab - should load chunks on navigation

# 5. Check image optimization
# Images should be lazy loaded, proper sizes
```

### Backend Performance

```bash
# 1. Profile slow queries
# Enable query logging in Prisma

# 2. Test API response times
curl -w "@curl-format.txt" -o /dev/null -s https://api.compileforge.com/courses

# 3. Check database indexes
psql -U user -d compileforge -c "SELECT * FROM pg_stat_user_indexes"

# 4. Monitor connection pool
# Check Prisma logs for connection errors

# 5. Load test
k6 run performance/load-test.js
```

---

## Performance Budget

| Resource | Budget | Current | Status |
|----------|--------|---------|--------|
| Main bundle | <200KB | 180KB | ✅ |
| Total JS | <500KB | 450KB | ✅ |
| Total CSS | <100KB | 75KB | ✅ |
| LCP | <2.5s | 2.1s | ✅ |
| FCP | <1.8s | 1.5s | ✅ |
| CLS | <0.1 | 0.05 | ✅ |
| API response | <200ms | 150ms | ✅ |
| DB queries | <100ms | 80ms | ✅ |

---

## Key Takeaways

✅ Run Lighthouse audits regularly
✅ Monitor Core Web Vitals
✅ Analyze bundle size with webpack-bundle-analyzer
✅ Profile with Chrome DevTools Performance tab
✅ Log slow API requests (>1s)
✅ Log slow database queries (>100ms)
✅ Set performance budgets
✅ Load test critical endpoints
✅ Track metrics in production (RUM)
✅ Target: Lighthouse score >90, all queries <100ms
