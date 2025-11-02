# NestJS Error Handling Complete

Complete guide to error handling in NestJS backend.

---

## Global Exception Filter

```typescript
// apps/backend/src/common/filters/all-exceptions.filter.ts
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
  Logger
} from '@nestjs/common';
import { FastifyReply, FastifyRequest } from 'fastify';
import { Prisma } from '@prisma/client';

interface ErrorResponse {
  statusCode: number;
  message: string;
  error?: string;
  errors?: Record<string, string[]>;
  timestamp: string;
  path: string;
}

@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  private readonly logger = new Logger(AllExceptionsFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<FastifyReply>();
    const request = ctx.getRequest<FastifyRequest>();

    const errorResponse = this.buildErrorResponse(exception, request);

    // Log error
    this.logError(exception, request, errorResponse.statusCode);

    // Send response
    response.status(errorResponse.statusCode).send(errorResponse);
  }

  private buildErrorResponse(
    exception: unknown,
    request: FastifyRequest
  ): ErrorResponse {
    // HTTP exceptions
    if (exception instanceof HttpException) {
      return this.handleHttpException(exception, request);
    }

    // Prisma errors
    if (exception instanceof Prisma.PrismaClientKnownRequestError) {
      return this.handlePrismaError(exception, request);
    }

    // Validation errors (Zod)
    if (this.isZodError(exception)) {
      return this.handleZodError(exception, request);
    }

    // Unknown errors
    return this.handleUnknownError(exception, request);
  }

  private handleHttpException(
    exception: HttpException,
    request: FastifyRequest
  ): ErrorResponse {
    const status = exception.getStatus();
    const exceptionResponse = exception.getResponse();

    // Handle validation errors
    if (typeof exceptionResponse === 'object' && 'errors' in exceptionResponse) {
      return {
        statusCode: status,
        message: exception.message,
        errors: (exceptionResponse as any).errors,
        timestamp: new Date().toISOString(),
        path: request.url
      };
    }

    return {
      statusCode: status,
      message: exception.message,
      error: HttpStatus[status],
      timestamp: new Date().toISOString(),
      path: request.url
    };
  }

  private handlePrismaError(
    exception: Prisma.PrismaClientKnownRequestError,
    request: FastifyRequest
  ): ErrorResponse {
    switch (exception.code) {
      case 'P2002':
        // Unique constraint violation
        return {
          statusCode: HttpStatus.CONFLICT,
          message: 'A record with this value already exists',
          error: 'Conflict',
          timestamp: new Date().toISOString(),
          path: request.url
        };

      case 'P2025':
        // Record not found
        return {
          statusCode: HttpStatus.NOT_FOUND,
          message: 'Record not found',
          error: 'Not Found',
          timestamp: new Date().toISOString(),
          path: request.url
        };

      case 'P2003':
        // Foreign key constraint violation
        return {
          statusCode: HttpStatus.BAD_REQUEST,
          message: 'Invalid reference to related record',
          error: 'Bad Request',
          timestamp: new Date().toISOString(),
          path: request.url
        };

      default:
        return {
          statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
          message: 'Database error occurred',
          error: 'Internal Server Error',
          timestamp: new Date().toISOString(),
          path: request.url
        };
    }
  }

  private handleZodError(exception: any, request: FastifyRequest): ErrorResponse {
    const errors: Record<string, string[]> = {};

    exception.errors?.forEach((err: any) => {
      const field = err.path.join('.');
      errors[field] = [err.message];
    });

    return {
      statusCode: HttpStatus.UNPROCESSABLE_ENTITY,
      message: 'Validation failed',
      errors,
      timestamp: new Date().toISOString(),
      path: request.url
    };
  }

  private handleUnknownError(
    exception: unknown,
    request: FastifyRequest
  ): ErrorResponse {
    return {
      statusCode: HttpStatus.INTERNAL_SERVER_ERROR,
      message: 'Internal server error',
      error: 'Internal Server Error',
      timestamp: new Date().toISOString(),
      path: request.url
    };
  }

  private isZodError(exception: unknown): boolean {
    return exception && typeof exception === 'object' && 'errors' in exception;
  }

  private logError(
    exception: unknown,
    request: FastifyRequest,
    statusCode: number
  ): void {
    const message = exception instanceof Error ? exception.message : 'Unknown error';
    const stack = exception instanceof Error ? exception.stack : undefined;

    const logMessage = `${request.method} ${request.url} - Status: ${statusCode} - ${message}`;

    if (statusCode >= 500) {
      this.logger.error(logMessage, stack);
    } else if (statusCode >= 400) {
      this.logger.warn(logMessage);
    } else {
      this.logger.log(logMessage);
    }
  }
}

// Register in main.ts
import { NestFactory } from '@nestjs/core';
import { FastifyAdapter } from '@nestjs/platform-fastify';
import { AllExceptionsFilter } from './common/filters/all-exceptions.filter';

async function bootstrap() {
  const app = await NestFactory.create(AppModule, new FastifyAdapter());

  app.useGlobalFilters(new AllExceptionsFilter());

  await app.listen(3000);
}
bootstrap();
```

---

## Custom Business Exceptions

```typescript
// apps/backend/src/common/exceptions/business.exceptions.ts
import { HttpException, HttpStatus } from '@nestjs/common';

// Course exceptions
export class CourseNotFoundException extends HttpException {
  constructor(courseId: string) {
    super(`Course with ID '${courseId}' not found`, HttpStatus.NOT_FOUND);
  }
}

export class CourseNotPublishedException extends HttpException {
  constructor() {
    super('This course is not yet published', HttpStatus.FORBIDDEN);
  }
}

// Enrollment exceptions
export class EnrollmentFullException extends HttpException {
  constructor() {
    super('This course is full', HttpStatus.CONFLICT);
  }
}

export class AlreadyEnrolledException extends HttpException {
  constructor() {
    super('You are already enrolled in this course', HttpStatus.CONFLICT);
  }
}

export class NotEnrolledException extends HttpException {
  constructor() {
    super('You are not enrolled in this course', HttpStatus.FORBIDDEN);
  }
}

// Assignment exceptions
export class AssignmentNotFoundException extends HttpException {
  constructor(assignmentId: string) {
    super(
      `Assignment with ID '${assignmentId}' not found`,
      HttpStatus.NOT_FOUND
    );
  }
}

export class AssignmentLateException extends HttpException {
  constructor(dueDate: Date) {
    super(
      `This assignment was due on ${dueDate.toLocaleDateString()}`,
      HttpStatus.FORBIDDEN
    );
  }
}

export class AssignmentNotPublishedException extends HttpException {
  constructor() {
    super('This assignment is not yet published', HttpStatus.FORBIDDEN);
  }
}

// Submission exceptions
export class SubmissionNotFoundException extends HttpException {
  constructor(submissionId: string) {
    super(
      `Submission with ID '${submissionId}' not found`,
      HttpStatus.NOT_FOUND
    );
  }
}

export class DuplicateSubmissionException extends HttpException {
  constructor() {
    super(
      'You have already submitted this assignment',
      HttpStatus.CONFLICT
    );
  }
}

export class FileTooLargeException extends HttpException {
  constructor(maxSize: number) {
    super(
      `File size exceeds maximum allowed (${maxSize}MB)`,
      HttpStatus.PAYLOAD_TOO_LARGE
    );
  }
}

// Permission exceptions
export class InsufficientPermissionsException extends HttpException {
  constructor(action: string) {
    super(
      `You do not have permission to ${action}`,
      HttpStatus.FORBIDDEN
    );
  }
}

export class NotCourseInstructorException extends HttpException {
  constructor() {
    super(
      'Only the course instructor can perform this action',
      HttpStatus.FORBIDDEN
    );
  }
}
```

---

## Using Custom Exceptions in Services

```typescript
// apps/backend/src/courses/courses.service.ts
import { Injectable, Logger } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';
import {
  CourseNotFoundException,
  CourseNotPublishedException,
  EnrollmentFullException,
  AlreadyEnrolledException,
  NotCourseInstructorException
} from '../common/exceptions/business.exceptions';

@Injectable()
export class CoursesService {
  private readonly logger = new Logger(CoursesService.name);

  constructor(private prisma: PrismaService) {}

  async getCourse(id: string) {
    const course = await this.prisma.course.findUnique({
      where: { id },
      include: {
        instructor: {
          select: { id: true, name: true, email: true }
        }
      }
    });

    if (!course) {
      throw new CourseNotFoundException(id);
    }

    return course;
  }

  async getPublishedCourse(id: string) {
    const course = await this.getCourse(id);

    if (course.status !== 'published') {
      throw new CourseNotPublishedException();
    }

    return course;
  }

  async enrollInCourse(courseId: string, studentId: string) {
    // Get course
    const course = await this.getPublishedCourse(courseId);

    // Check enrollment limit
    if (course.maxStudents) {
      const currentEnrollments = await this.prisma.enrollment.count({
        where: { courseId, status: 'active' }
      });

      if (currentEnrollments >= course.maxStudents) {
        throw new EnrollmentFullException();
      }
    }

    // Check if already enrolled
    const existing = await this.prisma.enrollment.findUnique({
      where: {
        studentId_courseId: { studentId, courseId }
      }
    });

    if (existing) {
      throw new AlreadyEnrolledException();
    }

    // Create enrollment
    try {
      return await this.prisma.enrollment.create({
        data: {
          studentId,
          courseId,
          status: 'active'
        }
      });
    } catch (error) {
      this.logger.error(`Failed to enroll student ${studentId} in course ${courseId}`, error);
      throw error;
    }
  }

  async updateCourse(id: string, userId: string, data: UpdateCourseDto) {
    const course = await this.getCourse(id);

    // Check if user is the instructor
    if (course.instructorId !== userId) {
      throw new NotCourseInstructorException();
    }

    try {
      return await this.prisma.course.update({
        where: { id },
        data
      });
    } catch (error) {
      this.logger.error(`Failed to update course ${id}`, error);
      throw error;
    }
  }

  async deleteCourse(id: string, userId: string) {
    const course = await this.getCourse(id);

    // Check if user is the instructor
    if (course.instructorId !== userId) {
      throw new NotCourseInstructorException();
    }

    // Check if course has enrollments
    const enrollmentCount = await this.prisma.enrollment.count({
      where: { courseId: id, status: 'active' }
    });

    if (enrollmentCount > 0) {
      throw new HttpException(
        'Cannot delete course with active enrollments',
        HttpStatus.CONFLICT
      );
    }

    try {
      await this.prisma.course.delete({ where: { id } });
    } catch (error) {
      this.logger.error(`Failed to delete course ${id}`, error);
      throw error;
    }
  }
}
```

---

## Validation Error Handling

```typescript
// apps/backend/src/courses/dto/create-course.dto.ts
import { z } from 'zod';
import { createZodDto } from 'nestjs-zod';

const CreateCourseSchema = z.object({
  title: z.string()
    .min(3, 'Title must be at least 3 characters')
    .max(100, 'Title must not exceed 100 characters'),

  description: z.string()
    .min(10, 'Description must be at least 10 characters')
    .max(1000, 'Description must not exceed 1000 characters'),

  category: z.enum(['frontend', 'backend', 'fullstack', 'devops'], {
    errorMap: () => ({ message: 'Invalid category' })
  }),

  maxStudents: z.number()
    .int('Max students must be an integer')
    .positive('Max students must be positive')
    .optional(),

  startDate: z.string()
    .datetime('Invalid date format')
    .optional(),

  endDate: z.string()
    .datetime('Invalid date format')
    .optional()
}).refine(
  (data) => {
    if (data.startDate && data.endDate) {
      return new Date(data.endDate) > new Date(data.startDate);
    }
    return true;
  },
  {
    message: 'End date must be after start date',
    path: ['endDate']
  }
);

export class CreateCourseDto extends createZodDto(CreateCourseSchema) {}

// Controller with automatic validation
import { Controller, Post, Body, UseGuards } from '@nestjs/common';
import { ZodValidationPipe } from 'nestjs-zod';

@Controller('courses')
export class CoursesController {
  constructor(private coursesService: CoursesService) {}

  @Post()
  @UseGuards(JwtAuthGuard, RoleGuard)
  @UsePipes(ZodValidationPipe)
  async createCourse(
    @Body() dto: CreateCourseDto,
    @CurrentUser() user: User
  ) {
    return this.coursesService.createCourse(dto, user.id);
  }
}
```

---

## Supabase Error Handling

```typescript
// apps/backend/src/common/utils/supabase-error.handler.ts
import { HttpException, HttpStatus } from '@nestjs/common';
import { PostgrestError } from '@supabase/supabase-js';

export class SupabaseErrorHandler {
  static handle(error: PostgrestError): never {
    // RLS policy violation
    if (error.code === '42501') {
      throw new HttpException(
        'You do not have permission to perform this action',
        HttpStatus.FORBIDDEN
      );
    }

    // Unique constraint violation
    if (error.code === '23505') {
      throw new HttpException(
        'A record with this value already exists',
        HttpStatus.CONFLICT
      );
    }

    // Foreign key violation
    if (error.code === '23503') {
      throw new HttpException(
        'Invalid reference to related record',
        HttpStatus.BAD_REQUEST
      );
    }

    // Not null violation
    if (error.code === '23502') {
      throw new HttpException(
        'Required field is missing',
        HttpStatus.BAD_REQUEST
      );
    }

    // Check violation
    if (error.code === '23514') {
      throw new HttpException(
        'Invalid value for field',
        HttpStatus.BAD_REQUEST
      );
    }

    // Default error
    throw new HttpException(
      'Database error occurred',
      HttpStatus.INTERNAL_SERVER_ERROR
    );
  }
}

// Usage in service
import { SupabaseErrorHandler } from '../common/utils/supabase-error.handler';

async createSubmission(data: CreateSubmissionDto) {
  const { data: submission, error } = await this.supabase
    .from('submissions')
    .insert(data)
    .select()
    .single();

  if (error) {
    SupabaseErrorHandler.handle(error);
  }

  return submission;
}
```

---

## Error Logging

```typescript
// apps/backend/src/common/interceptors/logging.interceptor.ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Logger
} from '@nestjs/common';
import { Observable, throwError } from 'rxjs';
import { tap, catchError } from 'rxjs/operators';
import { FastifyRequest } from 'fastify';

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger('HTTP');

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest<FastifyRequest>();
    const { method, url } = request;
    const start = Date.now();

    return next.handle().pipe(
      tap(() => {
        const duration = Date.now() - start;
        this.logger.log(`${method} ${url} - ${duration}ms`);
      }),
      catchError((error) => {
        const duration = Date.now() - start;
        this.logger.error(
          `${method} ${url} - ${duration}ms - Error: ${error.message}`
        );
        return throwError(() => error);
      })
    );
  }
}

// Register globally
import { APP_INTERCEPTOR } from '@nestjs/core';

@Module({
  providers: [
    {
      provide: APP_INTERCEPTOR,
      useClass: LoggingInterceptor
    }
  ]
})
export class AppModule {}
```

---

## Key Takeaways

✅ Global exception filter catches all errors
✅ Custom exceptions for business logic
✅ Consistent error response format
✅ Prisma error handling
✅ Zod validation with detailed errors
✅ Supabase error handling
✅ Error logging with context
✅ HTTP status codes correctly used
