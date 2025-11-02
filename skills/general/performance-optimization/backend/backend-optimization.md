# Backend Optimization Complete

Complete guide to optimizing NestJS backend performance.

---

## HTTP Caching

### Cache Module Setup

```typescript
// apps/backend/src/app.module.ts
import { Module } from '@nestjs/common';
import { CacheModule } from '@nestjs/cache-manager';

@Module({
  imports: [
    CacheModule.register({
      isGlobal: true,
      ttl: 300, // 5 minutes default
      max: 100  // Maximum number of items in cache
    }),
    // Or use Redis for production
    CacheModule.register({
      isGlobal: true,
      store: 'redis',
      host: process.env.REDIS_HOST,
      port: process.env.REDIS_PORT,
      ttl: 300
    })
  ]
})
export class AppModule {}
```

### Controller-Level Caching

```typescript
// apps/backend/src/courses/courses.controller.ts
import { Controller, Get, UseInterceptors } from '@nestjs/common';
import { CacheInterceptor, CacheTTL, CacheKey } from '@nestjs/cache-manager';

@Controller('courses')
export class CoursesController {
  constructor(private coursesService: CoursesService) {}

  // Cache for 5 minutes (default)
  @Get()
  @UseInterceptors(CacheInterceptor)
  async getCourses() {
    return this.coursesService.getCourses();
  }

  // Custom TTL: 10 minutes
  @Get('featured')
  @UseInterceptors(CacheInterceptor)
  @CacheTTL(600)
  async getFeaturedCourses() {
    return this.coursesService.getFeaturedCourses();
  }

  // Custom cache key
  @Get('popular')
  @UseInterceptors(CacheInterceptor)
  @CacheKey('popular-courses')
  @CacheTTL(900)  // 15 minutes
  async getPopularCourses() {
    return this.coursesService.getPopularCourses();
  }

  // Don't cache user-specific data
  @Get('my-courses')
  async getMyCourses(@CurrentUser() user: User) {
    return this.coursesService.getCoursesForUser(user.id);
  }
}
```

### Service-Level Caching

```typescript
// apps/backend/src/courses/courses.service.ts
import { Injectable, Inject } from '@nestjs/common';
import { CACHE_MANAGER } from '@nestjs/cache-manager';
import { Cache } from 'cache-manager';

@Injectable()
export class CoursesService {
  constructor(
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
    private prisma: PrismaService
  ) {}

  async getCourse(id: string): Promise<Course> {
    // Check cache first
    const cacheKey = `course:${id}`;
    const cached = await this.cacheManager.get<Course>(cacheKey);

    if (cached) {
      return cached;
    }

    // Fetch from database
    const course = await this.prisma.course.findUnique({
      where: { id },
      include: {
        instructor: true,
        _count: { select: { enrollments: true } }
      }
    });

    // Cache for 10 minutes
    await this.cacheManager.set(cacheKey, course, 600);

    return course;
  }

  async updateCourse(id: string, data: UpdateCourseDto) {
    // Update database
    const course = await this.prisma.course.update({
      where: { id },
      data
    });

    // Invalidate cache
    await this.cacheManager.del(`course:${id}`);
    await this.cacheManager.del('courses:all');
    await this.cacheManager.del('courses:featured');

    return course;
  }

  async invalidateCourseCaches() {
    // Clear all course-related caches
    const keys = await this.cacheManager.store.keys();
    const courseKeys = keys.filter(key => key.startsWith('course:'));

    await Promise.all(
      courseKeys.map(key => this.cacheManager.del(key))
    );
  }
}
```

---

## Response Compression

### Enable Compression

```typescript
// apps/backend/src/main.ts
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter, NestFastifyApplication } from '@nestjs/platform-fastify';
import * as compress from '@fastify/compress';

async function bootstrap() {
  const app = await NestFactory.create<NestFastifyApplication>(
    AppModule,
    new FastifyAdapter()
  );

  // Enable compression (gzip, deflate, brotli)
  await app.register(compress, {
    global: true,
    threshold: 1024,  // Compress responses >1KB
    encodings: ['gzip', 'deflate', 'br']
  });

  await app.listen(3000);
}
bootstrap();
```

### Compression Impact

```bash
# Without compression:
# Response size: 150KB

# With gzip compression:
# Response size: 30KB (80% reduction)

# With brotli compression:
# Response size: 25KB (83% reduction)
```

---

## Database Connection Pooling

### Configure Prisma Connection Pool

```typescript
// apps/backend/src/prisma/prisma.service.ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  constructor() {
    super({
      datasources: {
        db: {
          url: process.env.DATABASE_URL
        }
      },
      // Connection pool configuration
      log: ['query', 'info', 'warn', 'error'],
      errorFormat: 'pretty'
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }
}
```

### Connection Pool Settings

```env
# .env
# Format: postgresql://USER:PASSWORD@HOST:PORT/DATABASE?schema=SCHEMA&connection_limit=20&pool_timeout=10
DATABASE_URL="postgresql://user:pass@localhost:5432/compileforge?connection_limit=20&pool_timeout=10"

# Recommended settings:
# - connection_limit: 10-20 for API servers
# - pool_timeout: 10 seconds
# - Max connections = connection_limit * number_of_instances
```

---

## Query Optimization

### Avoid N+1 Queries

```typescript
// apps/backend/src/submissions/submissions.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class SubmissionsService {
  // ❌ BAD - N+1 query problem
  async getSubmissionsWithStudentsBad(assignmentId: string) {
    const submissions = await this.prisma.submission.findMany({
      where: { assignmentId }
    });

    // N additional queries!
    for (const submission of submissions) {
      const student = await this.prisma.profile.findUnique({
        where: { id: submission.studentId }
      });
      (submission as any).student = student;
    }

    return submissions;
  }

  // ✅ GOOD - Single query with include
  async getSubmissionsWithStudents(assignmentId: string) {
    return this.prisma.submission.findMany({
      where: { assignmentId },
      include: {
        student: {
          select: {
            id: true,
            name: true,
            email: true,
            avatar: true
          }
        }
      },
      orderBy: {
        submittedAt: 'desc'
      }
    });
  }

  // ✅ EXCELLENT - With pagination and caching
  async getSubmissionsOptimized(params: {
    assignmentId: string;
    page: number;
    pageSize: number;
  }) {
    const { assignmentId, page, pageSize } = params;

    // Check cache
    const cacheKey = `submissions:${assignmentId}:${page}`;
    const cached = await this.cacheManager.get(cacheKey);
    if (cached) return cached;

    // Single optimized query
    const [submissions, total] = await Promise.all([
      this.prisma.submission.findMany({
        where: { assignmentId },
        include: {
          student: {
            select: { id: true, name: true, avatar: true }
          }
        },
        orderBy: { submittedAt: 'desc' },
        skip: (page - 1) * pageSize,
        take: pageSize
      }),
      this.prisma.submission.count({
        where: { assignmentId }
      })
    ]);

    const result = {
      data: submissions,
      meta: { page, pageSize, total, totalPages: Math.ceil(total / pageSize) }
    };

    // Cache for 2 minutes
    await this.cacheManager.set(cacheKey, result, 120);

    return result;
  }
}
```

---

## Request Timeouts

### Configure Timeouts

```typescript
// apps/backend/src/main.ts
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter } from '@nestjs/platform-fastify';

async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
    new FastifyAdapter({
      requestTimeout: 30000,  // 30 seconds
      bodyLimit: 10485760     // 10MB
    })
  );

  await app.listen(3000);
}
```

### Timeout Interceptor

```typescript
// apps/backend/src/common/interceptors/timeout.interceptor.ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  RequestTimeoutException
} from '@nestjs/common';
import { Observable, throwError, TimeoutError } from 'rxjs';
import { catchError, timeout } from 'rxjs/operators';

@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      timeout(5000),  // 5 second timeout
      catchError(err => {
        if (err instanceof TimeoutError) {
          return throwError(() => new RequestTimeoutException());
        }
        return throwError(() => err);
      })
    );
  }
}

// Apply globally
@Module({
  providers: [
    {
      provide: APP_INTERCEPTOR,
      useClass: TimeoutInterceptor
    }
  ]
})
export class AppModule {}
```

---

## Background Jobs

### Queue Processing

```typescript
// apps/backend/src/queue/queue.module.ts
import { Module } from '@nestjs/common';
import { BullModule } from '@nestjs/bull';

@Module({
  imports: [
    BullModule.forRoot({
      redis: {
        host: process.env.REDIS_HOST,
        port: parseInt(process.env.REDIS_PORT)
      }
    }),
    BullModule.registerQueue({
      name: 'grading',
      defaultJobOptions: {
        attempts: 3,
        backoff: {
          type: 'exponential',
          delay: 2000
        }
      }
    })
  ]
})
export class QueueModule {}
```

```typescript
// apps/backend/src/grading/grading.processor.ts
import { Process, Processor } from '@nestjs/bull';
import { Job } from 'bull';

@Processor('grading')
export class GradingProcessor {
  @Process('auto-grade')
  async handleAutoGrade(job: Job) {
    const { submissionId } = job.data;

    // Long-running grading logic
    await this.gradingService.autoGrade(submissionId);

    return { submissionId, status: 'graded' };
  }
}
```

---

## Performance Monitoring

### Logging Interceptor

```typescript
// apps/backend/src/common/interceptors/logging.interceptor.ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Logger
} from '@nestjs/common';
import { Observable } from 'rxjs';
import { tap } from 'rxjs/operators';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger('HTTP');

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const { method, url } = request;
    const start = Date.now();

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - start;

        // Log slow requests
        if (duration > 1000) {
          this.logger.warn(`Slow request: ${method} ${url} - ${duration}ms`);
        } else {
          this.logger.log(`${method} ${url} - ${duration}ms`);
        }
      })
    );
  }
}
```

---

## API Rate Limiting

### Throttle Module

```typescript
// apps/backend/src/app.module.ts
import { ThrottlerModule } from '@nestjs/throttler';

@Module({
  imports: [
    ThrottlerModule.forRoot({
      ttl: 60,      // 60 seconds
      limit: 100    // 100 requests per minute
    })
  ],
  providers: [
    {
      provide: APP_GUARD,
      useClass: ThrottlerGuard
    }
  ]
})
export class AppModule {}
```

```typescript
// Custom rate limits per endpoint
@Controller('courses')
export class CoursesController {
  // Default: 100 requests/minute
  @Get()
  getCourses() {}

  // Custom: 10 requests/minute
  @Post()
  @Throttle(10, 60)
  createCourse() {}

  // Skip rate limiting
  @Get('public')
  @SkipThrottle()
  getPublicCourses() {}
}
```

---

## Verification

```bash
# 1. Test response compression
curl -H "Accept-Encoding: gzip" https://api.compileforge.com/courses -v

# 2. Monitor cache hit rate
# Check Redis: redis-cli info stats

# 3. Profile slow endpoints
# Use Chrome DevTools Network tab or:
curl -w "@curl-format.txt" -o /dev/null -s https://api.compileforge.com/courses

# curl-format.txt:
# time_total: %{time_total}s
# time_namelookup: %{time_namelookup}s
# time_connect: %{time_connect}s
# time_starttransfer: %{time_starttransfer}s

# 4. Check database connection pool
# Monitor Prisma logs for connection errors
```

---

## Key Takeaways

✅ Enable HTTP caching (5-10 min TTL)
✅ Use response compression (gzip/brotli)
✅ Configure connection pooling (10-20 connections)
✅ Avoid N+1 queries (use include/select)
✅ Set request timeouts (30s max)
✅ Use background jobs for long tasks
✅ Monitor slow requests (>1s)
✅ Implement rate limiting
✅ Target: API responses <200ms
