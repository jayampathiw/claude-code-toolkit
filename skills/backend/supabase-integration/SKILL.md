---
name: supabase-integration
description: |
  Supabase integration for CompileForge (Angular + NestJS). Complete authentication
  (email, OAuth, guards), Row Level Security (RLS) policies for multi-tenant data,
  type-safe database queries, real-time subscriptions for live updates, and optimized
  performance. Critical for securing student/instructor data separation. Triggers on:
  "Supabase setup", "RLS policies", "database queries", "authentication", "real-time".
---

# Supabase Integration Skill

## Purpose

Implement secure, type-safe Supabase integration for CompileForge using PostgreSQL with Row Level Security (RLS), real-time subscriptions, and authentication. Ensures proper data isolation between students/instructors and provides sub-100ms query performance.

## When to Use

This Skill activates when:
- Setting up Supabase client (Angular or NestJS)
- Implementing authentication (email, OAuth, guards)
- Creating RLS policies for data security
- Writing database queries
- User mentions: "Supabase", "RLS", "database", "auth", "real-time"
- Implementing live features (grading, notifications)
- Troubleshooting query performance

## Prerequisites

- Supabase project created with connection details
- Understanding of PostgreSQL and RLS concepts
- Familiarity with Angular signals and NestJS patterns
- Access to CompileForge frontend/backend

---

## Quick Reference

### Supabase Components

| Component | Angular | NestJS | Purpose |
|-----------|---------|--------|---------|
| **Client** | Anon key | Anon key | RLS-protected queries |
| **Admin** | ❌ Never | Service role key | Bypass RLS (admin ops) |
| **Auth** | `auth.signIn()` | JWT validation | User authentication |
| **Real-time** | `.on('INSERT')` | WebSocket | Live updates |

**Full Setup**: [auth/angular-auth.md](auth/angular-auth.md), [auth/nestjs-auth.md](auth/nestjs-auth.md)

### RLS Policy Patterns

| Pattern | SQL | Use Case |
|---------|-----|----------|
| **User owns row** | `auth.uid() = user_id` | User profiles, submissions |
| **Public read** | `status = 'published'` | Published courses |
| **Role-based** | `has_role('admin')` | Admin features |
| **Relationship** | `is_enrolled(course_id)` | Course access |

**Full Policies**: [database/rls-policies.md](database/rls-policies.md)

### Performance Targets

| Operation | Target | Critical Limit |
|-----------|--------|----------------|
| Simple SELECT | <50ms | <100ms |
| JOIN queries | <100ms | <200ms |
| Real-time updates | <500ms | <1s |

**Full Details**: [database/query-patterns.md](database/query-patterns.md)

---

## Core Patterns

### Pattern 1: Angular Client Setup

**When**: Setting up Supabase in Angular

**Quick Setup**:
```typescript
// core/supabase.service.ts
import { Injectable } from '@angular/core';
import { createClient, SupabaseClient } from '@supabase/supabase-js';
import { Database } from '../types/database.types'; // Generated

@Injectable({ providedIn: 'root' })
export class SupabaseService {
  private supabase: SupabaseClient<Database>;

  constructor() {
    this.supabase = createClient<Database>(
      environment.supabaseUrl,
      environment.supabaseAnonKey, // Only anon key in frontend!
      {
        auth: {
          autoRefreshToken: true,
          persistSession: true
        }
      }
    );
  }

  get client() { return this.supabase; }
  get auth() { return this.supabase.auth; }

  // Type-safe table access
  from<T extends keyof Database['public']['Tables']>(table: T) {
    return this.supabase.from(table);
  }
}
```

**Key Points**:
- ✅ Use anon key (never service role key!)
- ✅ Type-safe with generated Database types
- ✅ Auto-refresh tokens enabled
- ✅ Session persistence for UX

**Full Template**: [auth/angular-auth.md](auth/angular-auth.md)

---

### Pattern 2: Authentication in Angular

**When**: Implementing user authentication

**Auth Service**:
```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private supabase = inject(SupabaseService);

  // State with signals
  private _user = signal<AppUser | null>(null);
  readonly user = this._user.asReadonly();

  readonly isAuthenticated = computed(() => this._user() !== null);
  readonly isInstructor = computed(() => this._user()?.role === 'instructor');

  // Sign in
  async signIn(email: string, password: string) {
    const { data, error } = await this.supabase.auth.signInWithPassword({
      email,
      password
    });
    if (error) throw error;
    return data;
  }

  // OAuth sign in
  async signInWithGoogle() {
    await this.supabase.auth.signInWithOAuth({
      provider: 'google',
      options: { redirectTo: `${window.location.origin}/auth/callback` }
    });
  }

  // Sign out
  async signOut() {
    await this.supabase.auth.signOut();
    this._user.set(null);
  }
}
```

**Route Guards**:
```typescript
// auth.guard.ts
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isAuthenticated() || router.createUrlTree(['/login']);
};

export const roleGuard = (roles: string[]): CanActivateFn => () => {
  const auth = inject(AuthService);
  const user = auth.user();
  return user && roles.includes(user.role) || router.createUrlTree(['/unauthorized']);
};

// Usage
const routes: Routes = [
  { path: 'dashboard', canActivate: [authGuard], ... },
  { path: 'grading', canActivate: [authGuard, roleGuard(['instructor'])], ... }
];
```

**Full Details**: [auth/angular-auth.md](auth/angular-auth.md)

---

### Pattern 3: Row Level Security (RLS) Policies

**When**: Securing database tables

**Enable RLS** (required on all tables):
```sql
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE enrollments ENABLE ROW LEVEL SECURITY;
ALTER TABLE submissions ENABLE ROW LEVEL SECURITY;
```

**Common Policies**:
```sql
-- 1. Users read own profile
CREATE POLICY "Users can read own profile"
  ON profiles FOR SELECT
  USING (auth.uid() = id);

-- 2. Published courses are public
CREATE POLICY "Published courses are public"
  ON courses FOR SELECT
  USING (status = 'published');

-- 3. Students submit to enrolled courses only
CREATE POLICY "Students can submit assignments"
  ON submissions FOR INSERT
  WITH CHECK (
    student_id = auth.uid() AND
    EXISTS (
      SELECT 1 FROM enrollments
      WHERE course_id = (SELECT course_id FROM assignments WHERE id = assignment_id)
        AND student_id = auth.uid()
    )
  );

-- 4. Instructors read course submissions
CREATE POLICY "Instructors can read course submissions"
  ON submissions FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id AND c.instructor_id = auth.uid()
    )
  );
```

**Helper Functions**:
```sql
-- Check if user is course instructor
CREATE FUNCTION is_course_instructor(course_id_param UUID)
RETURNS BOOLEAN AS $$
BEGIN
  RETURN EXISTS (
    SELECT 1 FROM courses
    WHERE id = course_id_param AND instructor_id = auth.uid()
  );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Usage in policies
CREATE POLICY "Instructors manage assignments"
  ON assignments FOR ALL
  USING (is_course_instructor(course_id));
```

**Full Policies**: [database/rls-policies.md](database/rls-policies.md)

---

### Pattern 4: Type-Safe Database Queries

**When**: Querying database tables

**Generate Types**:
```bash
# Generate TypeScript types from schema
npx supabase gen types typescript --project-id YOUR_PROJECT > database.types.ts
```

**Type-Safe Service**:
```typescript
import type { Database } from '../types/database.types';

type Course = Database['public']['Tables']['courses']['Row'];
type CourseInsert = Database['public']['Tables']['courses']['Insert'];
type CourseUpdate = Database['public']['Tables']['courses']['Update'];

@Injectable({ providedIn: 'root' })
export class CourseService {
  private supabase = inject(SupabaseService);

  // Get published courses with instructor
  async getPublishedCourses() {
    const { data, error } = await this.supabase
      .from('courses')
      .select(`
        *,
        instructor:profiles!instructor_id(id, full_name),
        enrollments(count)
      `)
      .eq('status', 'published')
      .order('created_at', { ascending: false });

    if (error) throw error;
    return data;
  }

  // Search with pagination
  async searchCourses(term: string, page = 0, size = 12) {
    const start = page * size;
    const end = start + size - 1;

    const { data, error, count } = await this.supabase
      .from('courses')
      .select('*', { count: 'exact' })
      .eq('status', 'published')
      .or(`title.ilike.%${term}%,description.ilike.%${term}%`)
      .range(start, end);

    if (error) throw error;
    return { data, total: count || 0 };
  }

  // Create course
  async createCourse(course: CourseInsert) {
    const { data, error } = await this.supabase
      .from('courses')
      .insert(course)
      .select()
      .single();

    if (error) throw error;
    return data;
  }
}
```

**Optimized with Indexes**:
```sql
-- Index for common queries
CREATE INDEX idx_courses_status_created ON courses(status, created_at DESC);
CREATE INDEX idx_enrollments_student ON enrollments(student_id, status);
CREATE INDEX idx_submissions_assignment ON submissions(assignment_id, status);

-- Full-text search
CREATE INDEX idx_courses_search
  ON courses USING gin(to_tsvector('english', title || ' ' || description));
```

**Full Patterns**: [database/query-patterns.md](database/query-patterns.md)

---

### Pattern 5: Real-time Subscriptions

**When**: Implementing live updates

**Live Grade Updates**:
```typescript
@Injectable({ providedIn: 'root' })
export class GradingService {
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  grades = signal<Grade[]>([]);

  constructor() {
    this.subscribeToGrades();
  }

  private subscribeToGrades() {
    const subscription = this.supabase
      .from('grades')
      .on('INSERT', (payload) => {
        this.grades.update(g => [...g, payload.new as Grade]);
      })
      .on('UPDATE', (payload) => {
        this.grades.update(g =>
          g.map(grade => grade.id === payload.new.id ? payload.new as Grade : grade)
        );
      })
      .subscribe();

    // Auto-cleanup
    this.destroyRef.onDestroy(() => subscription.unsubscribe());
  }

  // Manual subscribe to specific assignment
  subscribeToAssignment(assignmentId: string) {
    return this.supabase
      .from('submissions')
      .on('*', { assignment_id: assignmentId }, (payload) => {
        console.log('Submission update:', payload);
      })
      .subscribe();
  }
}
```

**Full Patterns**: [realtime/subscription-patterns.md](realtime/subscription-patterns.md)

---

### Pattern 6: NestJS Backend Integration

**When**: Server-side Supabase operations

**NestJS Service**:
```typescript
// supabase.service.ts
@Injectable()
export class SupabaseService {
  private supabase: SupabaseClient<Database>;
  private supabaseAdmin: SupabaseClient<Database>;

  constructor(private config: ConfigService) {
    const url = this.config.get<string>('SUPABASE_URL')!;

    // Client (RLS-protected)
    this.supabase = createClient<Database>(
      url,
      this.config.get<string>('SUPABASE_ANON_KEY')!
    );

    // Admin (bypasses RLS - use carefully!)
    this.supabaseAdmin = createClient<Database>(
      url,
      this.config.get<string>('SUPABASE_SERVICE_ROLE_KEY')!
    );
  }

  get client() { return this.supabase; }
  get admin() { return this.supabaseAdmin; }

  // Get client with user context
  getClientForUser(accessToken: string) {
    return createClient<Database>(
      this.config.get<string>('SUPABASE_URL')!,
      this.config.get<string>('SUPABASE_ANON_KEY')!,
      {
        global: {
          headers: { Authorization: `Bearer ${accessToken}` }
        }
      }
    );
  }
}
```

**JWT Auth Guard**:
```typescript
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private supabase: SupabaseService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const token = this.extractToken(request);

    if (!token) throw new UnauthorizedException();

    const { data: { user }, error } = await this.supabase.client.auth.getUser(token);

    if (error || !user) throw new UnauthorizedException();

    request.user = user;
    return true;
  }

  private extractToken(request: any): string | null {
    const auth = request.headers.authorization;
    return auth?.startsWith('Bearer ') ? auth.substring(7) : null;
  }
}
```

**Full Details**: [auth/nestjs-auth.md](auth/nestjs-auth.md)

---

## Decision Trees

### Which Client to Use?

```
Where are you?
├─ Angular frontend → ✅ Anon key client (RLS applies)
├─ NestJS user route → ✅ User-context client (RLS applies)
├─ NestJS admin route → ⚠️ Admin client (bypasses RLS - caution!)
└─ Environment file → ❌ NEVER service role key in frontend!
```

### RLS Policy Strategy

```
What data?
├─ User's own data → auth.uid() = user_id
├─ Public content → status = 'published'
├─ Role-based → has_role('admin')
├─ Related entities → EXISTS (subquery with JOIN)
└─ Complex logic → Helper function + policy
```

---

## Validation Checklist

After Supabase integration:

### Security
- [ ] RLS enabled on ALL tables
- [ ] Policies created for SELECT, INSERT, UPDATE, DELETE
- [ ] Service role key NEVER in frontend code
- [ ] Auth guards on protected routes
- [ ] JWT validation in NestJS

### Performance
- [ ] Indexes on frequently queried columns
- [ ] Query times <100ms for critical paths
- [ ] Real-time subscriptions cleaned up on destroy
- [ ] Pagination implemented for large datasets

### Type Safety
- [ ] Database types generated from schema
- [ ] All queries use typed Database interface
- [ ] No `any` types in database code

---

## Common Issues & Solutions

### Issue 1: "RLS policy preventing access"

**Problem**: Query returns empty even though data exists

**Solution**:
```sql
-- Debug RLS policies
SET ROLE authenticated; -- Simulate authenticated user
SELECT * FROM courses; -- Test query

-- Check which policies apply
SELECT * FROM pg_policies WHERE tablename = 'courses';

-- Temporarily disable RLS to confirm (TESTING ONLY!)
ALTER TABLE courses DISABLE ROW LEVEL SECURITY;
```

---

### Issue 2: "Type errors with generated types"

**Problem**: TypeScript errors after schema changes

**Solution**:
```bash
# Regenerate types after schema changes
npx supabase gen types typescript --project-id YOUR_PROJECT > database.types.ts

# Or use project ref
npx supabase gen types typescript --project-id abcdefghijk > database.types.ts
```

---

### Issue 3: "Real-time subscription not receiving updates"

**Problem**: No updates from `.on('INSERT')` subscription

**Solution**:
```sql
-- 1. Enable replication for table
ALTER TABLE grades REPLICA IDENTITY FULL;

-- 2. Create publication (if not exists)
CREATE PUBLICATION supabase_realtime FOR ALL TABLES;

-- 3. Check Supabase dashboard: Database > Replication
-- Ensure tables are enabled for real-time
```

---

## Integration with Other Skills

### With security-validation (Skill 4)
- RLS policies enforce data isolation
- Auth guards protect routes
- No service role key in frontend

### With compileforge-code-generation (Skill 3)
- Generated services use type-safe queries
- Auth patterns in all components
- Real-time subscriptions in services

### With testing-generation (Skill 10)
- Mock Supabase client in tests
- Test RLS policies with different users
- E2E tests with test database

---

## Tips & Best Practices

### Security
✅ Enable RLS on EVERY table from day one
✅ Test policies with different user roles
✅ Use helper functions for complex policies
✅ Never use service role key in frontend
❌ Don't bypass RLS without careful review
❌ Don't trust client-side validation alone

### Performance
✅ Create indexes for common queries
✅ Use `.select()` to fetch only needed columns
✅ Implement pagination for large datasets
✅ Monitor query times in development
❌ Don't fetch all columns with `SELECT *`
❌ Don't forget to unsubscribe from real-time

### Type Safety
✅ Generate types after every schema change
✅ Use Database types for all queries
✅ Type service methods with Insert/Update types
❌ Don't use `any` for database types
❌ Don't skip type generation

---

## Additional Resources

### Setup Guides
- [Angular Authentication](auth/angular-auth.md) - Complete auth service, guards, interceptors
- [NestJS Backend](auth/nestjs-auth.md) - Server-side auth, JWT validation

### Database
- [Query Patterns](database/query-patterns.md) - Type-safe queries, joins, pagination
- [RLS Policies](database/rls-policies.md) - Complete policy examples for all tables

### Real-time
- [Subscription Patterns](realtime/subscription-patterns.md) - Live updates, optimistic UI

### Examples
- [Complete Integration](examples/complete-integration.md) - Full example combining all patterns

### External Resources
- [Supabase Documentation](https://supabase.com/docs)
- [Row Level Security Guide](https://supabase.com/docs/guides/auth/row-level-security)
- [Supabase Research](../../docs/skills-research-results/04-supabase-integration-results.md)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-02
**Maintained By**: CompileForge Team
**Related Skills**: security-validation, compileforge-code-generation, testing-generation
