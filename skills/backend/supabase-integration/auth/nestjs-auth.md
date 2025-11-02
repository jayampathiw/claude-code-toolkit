# NestJS Authentication with Supabase

Complete server-side authentication for NestJS using Supabase, including JWT validation, auth guards, user context, and admin operations.

---

## Supabase Module Setup

```typescript
// src/supabase/supabase.module.ts
import { Module, Global } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import { SupabaseService } from './supabase.service';

@Global()
@Module({
  imports: [ConfigModule],
  providers: [SupabaseService],
  exports: [SupabaseService]
})
export class SupabaseModule {}
```

---

## Supabase Service

```typescript
// src/supabase/supabase.service.ts
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { createClient, SupabaseClient, User } from '@supabase/supabase-js';
import { Database } from '../types/database.types';

@Injectable()
export class SupabaseService {
  private supabase: SupabaseClient<Database>;
  private supabaseAdmin: SupabaseClient<Database>;

  constructor(private config: ConfigService) {
    const url = this.config.get<string>('SUPABASE_URL')!;
    const anonKey = this.config.get<string>('SUPABASE_ANON_KEY')!;
    const serviceKey = this.config.get<string>('SUPABASE_SERVICE_ROLE_KEY')!;

    // Regular client (RLS-protected)
    this.supabase = createClient<Database>(url, anonKey, {
      auth: {
        autoRefreshToken: false,
        persistSession: false
      }
    });

    // Admin client (bypasses RLS - use carefully!)
    this.supabaseAdmin = createClient<Database>(url, serviceKey, {
      auth: {
        autoRefreshToken: false,
        persistSession: false
      }
    });
  }

  /**
   * Get regular client (RLS enabled)
   */
  get client() {
    return this.supabase;
  }

  /**
   * Get admin client (bypasses RLS - use with caution!)
   */
  get admin() {
    return this.supabaseAdmin;
  }

  /**
   * Get client with user context for RLS
   */
  getClientForUser(accessToken: string): SupabaseClient<Database> {
    return createClient<Database>(
      this.config.get<string>('SUPABASE_URL')!,
      this.config.get<string>('SUPABASE_ANON_KEY')!,
      {
        global: {
          headers: {
            Authorization: `Bearer ${accessToken}`
          }
        },
        auth: {
          autoRefreshToken: false,
          persistSession: false
        }
      }
    );
  }

  /**
   * Validate JWT and get user
   */
  async validateToken(token: string): Promise<User | null> {
    const { data: { user }, error } = await this.supabase.auth.getUser(token);

    if (error || !user) {
      return null;
    }

    return user;
  }

  /**
   * Get user with profile data
   */
  async getUserWithProfile(userId: string) {
    const { data, error } = await this.admin
      .from('profiles')
      .select('*')
      .eq('id', userId)
      .single();

    if (error) throw error;
    return data;
  }
}
```

---

## JWT Auth Guard

```typescript
// src/auth/guards/jwt-auth.guard.ts
import { Injectable, CanActivate, ExecutionContext, UnauthorizedException } from '@nestjs/common';
import { SupabaseService } from '../../supabase/supabase.service';

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private supabase: SupabaseService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const token = this.extractToken(request);

    if (!token) {
      throw new UnauthorizedException('No authorization token provided');
    }

    const user = await this.supabase.validateToken(token);

    if (!user) {
      throw new UnauthorizedException('Invalid or expired token');
    }

    // Attach user to request
    request.user = user;
    request.token = token;

    return true;
  }

  private extractToken(request: any): string | null {
    const authHeader = request.headers.authorization;

    if (!authHeader) {
      return null;
    }

    const [type, token] = authHeader.split(' ');

    if (type !== 'Bearer' || !token) {
      return null;
    }

    return token;
  }
}
```

---

## Role-Based Guard

```typescript
// src/auth/guards/role.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { SupabaseService } from '../../supabase/supabase.service';

export const ROLES_KEY = 'roles';

@Injectable()
export class RoleGuard implements CanActivate {
  constructor(
    private reflector: Reflector,
    private supabase: SupabaseService
  ) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const requiredRoles = this.reflector.get<string[]>(ROLES_KEY, context.getHandler());

    if (!requiredRoles || requiredRoles.length === 0) {
      return true;
    }

    const request = context.switchToHttp().getRequest();
    const user = request.user;

    if (!user) {
      throw new ForbiddenException('User not authenticated');
    }

    // Fetch user profile to get role
    const profile = await this.supabase.getUserWithProfile(user.id);

    if (!profile || !requiredRoles.includes(profile.role)) {
      throw new ForbiddenException('Insufficient permissions');
    }

    // Attach profile to request
    request.profile = profile;

    return true;
  }
}

// Decorator for roles
import { SetMetadata } from '@nestjs/common';

export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);
```

---

## Current User Decorator

```typescript
// src/auth/decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import { User } from '@supabase/supabase-js';

export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext): User => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  }
);

export const CurrentProfile = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest();
    return request.profile;
  }
);

export const AuthToken = createParamDecorator(
  (data: unknown, ctx: ExecutionContext): string => {
    const request = ctx.switchToHttp().getRequest();
    return request.token;
  }
);
```

---

## Example Controller

```typescript
// src/courses/courses.controller.ts
import { Controller, Get, Post, Body, UseGuards, Param } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';
import { RoleGuard, Roles } from '../auth/guards/role.guard';
import { CurrentUser, CurrentProfile, AuthToken } from '../auth/decorators/current-user.decorator';
import { CoursesService } from './courses.service';
import { User } from '@supabase/supabase-js';

@Controller('api/courses')
@UseGuards(JwtAuthGuard)
export class CoursesController {
  constructor(private coursesService: CoursesService) {}

  /**
   * Get all published courses (any authenticated user)
   */
  @Get()
  async findAll(@AuthToken() token: string) {
    return this.coursesService.findAll(token);
  }

  /**
   * Get enrolled courses for current user
   */
  @Get('my-courses')
  async getMyEnrolledCourses(@CurrentUser() user: User, @AuthToken() token: string) {
    return this.coursesService.getEnrolledCourses(user.id, token);
  }

  /**
   * Create course (instructors and admins only)
   */
  @Post()
  @UseGuards(RoleGuard)
  @Roles('instructor', 'admin')
  async create(
    @Body() createCourseDto: any,
    @CurrentUser() user: User,
    @CurrentProfile() profile: any,
    @AuthToken() token: string
  ) {
    return this.coursesService.create(createCourseDto, user.id, token);
  }

  /**
   * Admin-only: Get all courses including drafts
   */
  @Get('admin/all')
  @UseGuards(RoleGuard)
  @Roles('admin')
  async getAllCoursesAdmin() {
    return this.coursesService.getAllAdmin();
  }
}
```

---

## Service with User Context

```typescript
// src/courses/courses.service.ts
import { Injectable } from '@nestjs/common';
import { SupabaseService } from '../supabase/supabase.service';

@Injectable()
export class CoursesService {
  constructor(private supabase: SupabaseService) {}

  /**
   * Get all courses (RLS applies based on user token)
   */
  async findAll(userToken: string) {
    const client = this.supabase.getClientForUser(userToken);

    const { data, error } = await client
      .from('courses')
      .select('*, instructor:profiles!instructor_id(full_name)')
      .eq('status', 'published')
      .order('created_at', { ascending: false });

    if (error) throw error;
    return data;
  }

  /**
   * Get enrolled courses (RLS ensures user can only see their enrollments)
   */
  async getEnrolledCourses(userId: string, userToken: string) {
    const client = this.supabase.getClientForUser(userToken);

    const { data, error } = await client
      .from('enrollments')
      .select('*, course:courses(*)')
      .eq('student_id', userId)
      .eq('status', 'active');

    if (error) throw error;
    return data?.map(e => e.course) || [];
  }

  /**
   * Create course (RLS ensures only instructors can create)
   */
  async create(dto: any, instructorId: string, userToken: string) {
    const client = this.supabase.getClientForUser(userToken);

    const { data, error } = await client
      .from('courses')
      .insert({
        ...dto,
        instructor_id: instructorId,
        status: 'draft'
      })
      .select()
      .single();

    if (error) throw error;
    return data;
  }

  /**
   * Admin operation (bypasses RLS)
   */
  async getAllAdmin() {
    const { data, error } = await this.supabase.admin
      .from('courses')
      .select('*')
      .order('created_at', { ascending: false });

    if (error) throw error;
    return data;
  }
}
```

---

## Environment Configuration

```env
# .env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...  # SECRET!
```

```typescript
// config/configuration.ts
export default () => ({
  supabase: {
    url: process.env.SUPABASE_URL,
    anonKey: process.env.SUPABASE_ANON_KEY,
    serviceRoleKey: process.env.SUPABASE_SERVICE_ROLE_KEY
  }
});
```

---

## Testing with Mock User

```typescript
// tests/mocks/supabase.mock.ts
export const mockSupabaseService = {
  validateToken: jest.fn().mockResolvedValue({
    id: 'user-123',
    email: 'test@example.com'
  }),
  getUserWithProfile: jest.fn().mockResolvedValue({
    id: 'user-123',
    email: 'test@example.com',
    role: 'student'
  }),
  getClientForUser: jest.fn().mockReturnValue({
    from: jest.fn().mockReturnThis(),
    select: jest.fn().mockReturnThis(),
    eq: jest.fn().mockResolvedValue({ data: [], error: null })
  })
};

// Usage in tests
beforeEach(async () => {
  const module: TestingModule = await Test.createTestingModule({
    controllers: [CoursesController],
    providers: [
      CoursesService,
      { provide: SupabaseService, useValue: mockSupabaseService }
    ]
  }).compile();

  controller = module.get<CoursesController>(CoursesController);
});
```

---

## Key Points

### Security
- ✅ Always validate JWT tokens
- ✅ Use user-context client for RLS
- ✅ Only use admin client for admin operations
- ✅ Never expose service role key
- ✅ Validate roles server-side

### Performance
- ✅ Don't persist sessions on server
- ✅ Cache user profiles if needed
- ✅ Use connection pooling

### Best Practices
- ✅ Attach user to request in guard
- ✅ Use decorators for cleaner code
- ✅ Separate RLS and admin operations
