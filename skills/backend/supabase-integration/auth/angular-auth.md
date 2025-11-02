# Angular Authentication with Supabase

Complete authentication implementation for Angular 18+ using Supabase, including email/password, OAuth providers, route guards, HTTP interceptors, and signals-based state management.

---

## Auth Service (Complete)

```typescript
// src/app/core/auth/auth.service.ts
import { Injectable, signal, computed, inject, DestroyRef } from '@angular/core';
import { Router } from '@angular/router';
import { SupabaseService } from '../supabase.service';
import type { User, Session } from '@supabase/supabase-js';

export interface AppUser {
  id: string;
  email: string;
  role: 'student' | 'instructor' | 'admin';
  profile?: UserProfile;
}

interface UserProfile {
  id: string;
  email: string;
  full_name: string;
  avatar_url?: string;
  role: string;
  created_at: string;
}

@Injectable({
  providedIn: 'root'
})
export class AuthService {
  private supabase = inject(SupabaseService);
  private router = inject(Router);

  // Private state
  private _user = signal<AppUser | null>(null);
  private _session = signal<Session | null>(null);
  private _loading = signal(true);
  private _error = signal<string | null>(null);

  // Public readonly signals
  readonly user = this._user.asReadonly();
  readonly session = this._session.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly error = this._error.asReadonly();

  // Computed
  readonly isAuthenticated = computed(() => this._user() !== null);
  readonly isStudent = computed(() => this._user()?.role === 'student');
  readonly isInstructor = computed(() => this._user()?.role === 'instructor');
  readonly isAdmin = computed(() => this._user()?.role === 'admin');
  readonly canGrade = computed(() => {
    const role = this._user()?.role;
    return role === 'instructor' || role === 'admin';
  });

  constructor() {
    this.initializeAuth();
  }

  /**
   * Initialize authentication state and listeners
   */
  private async initializeAuth() {
    try {
      // Get initial session
      const { data: { session }, error } = await this.supabase.auth.getSession();

      if (error) throw error;

      if (session) {
        await this.setSession(session);
      }

      // Listen to auth changes
      this.supabase.auth.onAuthStateChange(async (event, session) => {
        console.log('Auth state changed:', event);

        if (session) {
          await this.setSession(session);
        } else {
          this._user.set(null);
          this._session.set(null);
        }

        // Handle specific events
        if (event === 'SIGNED_OUT') {
          this.router.navigate(['/login']);
        }
      });
    } catch (error) {
      console.error('Auth initialization error:', error);
      this._error.set(error instanceof Error ? error.message : 'Auth failed');
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Set session and fetch user profile
   */
  private async setSession(session: Session) {
    this._session.set(session);

    try {
      // Fetch user profile from profiles table
      const { data: profile, error } = await this.supabase
        .from('profiles')
        .select('*')
        .eq('id', session.user.id)
        .single();

      if (error) throw error;

      this._user.set({
        id: session.user.id,
        email: session.user.email!,
        role: (profile?.role as any) || 'student',
        profile: profile || undefined
      });

      this._error.set(null);
    } catch (error) {
      console.error('Failed to fetch profile:', error);
      this._error.set('Failed to load user profile');
    }
  }

  /**
   * Sign up with email and password
   */
  async signUp(email: string, password: string, role: 'student' | 'instructor' = 'student') {
    this._loading.set(true);
    this._error.set(null);

    try {
      const { data, error } = await this.supabase.auth.signUp({
        email,
        password,
        options: {
          data: {
            role // Stored in auth.users.raw_user_meta_data
          },
          emailRedirectTo: `${window.location.origin}/auth/callback`
        }
      });

      if (error) throw error;

      // Create profile in profiles table
      if (data.user) {
        const { error: profileError } = await this.supabase
          .from('profiles')
          .insert({
            id: data.user.id,
            email,
            role,
            created_at: new Date().toISOString()
          });

        if (profileError) {
          console.error('Failed to create profile:', profileError);
        }
      }

      return data;
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Sign up failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Sign in with email and password
   */
  async signIn(email: string, password: string) {
    this._loading.set(true);
    this._error.set(null);

    try {
      const { data, error } = await this.supabase.auth.signInWithPassword({
        email,
        password
      });

      if (error) throw error;

      return data;
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Sign in failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Sign in with OAuth provider
   */
  async signInWithProvider(provider: 'google' | 'github' | 'azure') {
    this._loading.set(true);
    this._error.set(null);

    try {
      const { error } = await this.supabase.auth.signInWithOAuth({
        provider,
        options: {
          redirectTo: `${window.location.origin}/auth/callback`,
          queryParams: {
            access_type: 'offline',
            prompt: 'consent'
          }
        }
      });

      if (error) throw error;
    } catch (error) {
      const message = error instanceof Error ? error.message : 'OAuth sign in failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Sign out current user
   */
  async signOut() {
    this._loading.set(true);

    try {
      const { error } = await this.supabase.auth.signOut();

      if (error) throw error;

      this._user.set(null);
      this._session.set(null);
      this.router.navigate(['/login']);
    } catch (error) {
      console.error('Sign out error:', error);
      this._error.set('Sign out failed');
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Send password reset email
   */
  async resetPassword(email: string) {
    this._loading.set(true);
    this._error.set(null);

    try {
      const { error } = await this.supabase.auth.resetPasswordForEmail(email, {
        redirectTo: `${window.location.origin}/reset-password`
      });

      if (error) throw error;
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Password reset failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Update user password
   */
  async updatePassword(newPassword: string) {
    this._loading.set(true);
    this._error.set(null);

    try {
      const { error } = await this.supabase.auth.updateUser({
        password: newPassword
      });

      if (error) throw error;
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Password update failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Update user profile
   */
  async updateProfile(updates: Partial<UserProfile>) {
    const user = this._user();
    if (!user) throw new Error('Not authenticated');

    this._loading.set(true);

    try {
      const { error } = await this.supabase
        .from('profiles')
        .update(updates)
        .eq('id', user.id);

      if (error) throw error;

      // Refresh user data
      const session = this._session();
      if (session) {
        await this.setSession(session);
      }
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Profile update failed';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }
}
```

---

## Route Guards

```typescript
// src/app/core/auth/auth.guard.ts
import { inject } from '@angular/core';
import { Router, CanActivateFn } from '@angular/router';
import { AuthService } from './auth.service';

/**
 * Guard to protect routes requiring authentication
 */
export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/login']);
};

/**
 * Guard to protect routes requiring specific roles
 */
export const roleGuard = (allowedRoles: string[]): CanActivateFn => {
  return () => {
    const auth = inject(AuthService);
    const router = inject(Router);

    const user = auth.user();

    if (user && allowedRoles.includes(user.role)) {
      return true;
    }

    return router.createUrlTree(['/unauthorized']);
  };
};

/**
 * Guard to redirect authenticated users (e.g., from login page)
 */
export const guestGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (!auth.isAuthenticated()) {
    return true;
  }

  return router.createUrlTree(['/dashboard']);
};

// Usage in routes
export const routes: Routes = [
  {
    path: 'login',
    loadComponent: () => import('./login.component'),
    canActivate: [guestGuard]
  },
  {
    path: 'dashboard',
    loadComponent: () => import('./dashboard.component'),
    canActivate: [authGuard]
  },
  {
    path: 'grading',
    loadComponent: () => import('./grading.component'),
    canActivate: [authGuard, roleGuard(['instructor', 'admin'])]
  },
  {
    path: 'admin',
    loadComponent: () => import('./admin.component'),
    canActivate: [authGuard, roleGuard(['admin'])]
  }
];
```

---

## HTTP Interceptor

```typescript
// src/app/core/auth/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { AuthService } from './auth.service';

/**
 * Add authorization header to all HTTP requests
 */
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const session = auth.session();

  // Add auth token if available
  if (session?.access_token) {
    req = req.clone({
      setHeaders: {
        Authorization: `Bearer ${session.access_token}`
      }
    });
  }

  return next(req);
};

// Register in app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient(withInterceptors([authInterceptor])),
    // ...
  ]
};
```

---

## Login Component Example

```typescript
// src/app/features/auth/login.component.ts
import { Component, signal, inject } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { Router } from '@angular/router';
import { AuthService } from '../../core/auth/auth.service';

@Component({
  selector: 'app-login',
  standalone: true,
  imports: [FormsModule],
  template: `
    <div class="login-container">
      <h1>Sign In</h1>

      @if (error()) {
        <div class="error">{{ error() }}</div>
      }

      <form (ngSubmit)="handleSubmit()">
        <input
          type="email"
          [(ngModel)]="email"
          name="email"
          placeholder="Email"
          required
        />
        <input
          type="password"
          [(ngModel)]="password"
          name="password"
          placeholder="Password"
          required
        />

        <button type="submit" [disabled]="loading()">
          @if (loading()) { Signing in... } @else { Sign In }
        </button>
      </form>

      <div class="oauth-buttons">
        <button (click)="signInWithGoogle()">Sign in with Google</button>
        <button (click)="signInWithGithub()">Sign in with GitHub</button>
      </div>

      <a routerLink="/reset-password">Forgot password?</a>
    </div>
  `
})
export class LoginComponent {
  private auth = inject(AuthService);
  private router = inject(Router);

  email = '';
  password = '';

  loading = this.auth.loading;
  error = this.auth.error;

  async handleSubmit() {
    try {
      await this.auth.signIn(this.email, this.password);
      this.router.navigate(['/dashboard']);
    } catch (error) {
      // Error already set in auth service
    }
  }

  async signInWithGoogle() {
    await this.auth.signInWithProvider('google');
  }

  async signInWithGithub() {
    await this.auth.signInWithProvider('github');
  }
}
```

---

## OAuth Callback Handler

```typescript
// src/app/features/auth/callback.component.ts
import { Component, inject, OnInit } from '@angular/core';
import { Router } from '@angular/router';
import { SupabaseService } from '../../core/supabase.service';

@Component({
  selector: 'app-auth-callback',
  standalone: true,
  template: `<p>Processing authentication...</p>`
})
export class AuthCallbackComponent implements OnInit {
  private supabase = inject(SupabaseService);
  private router = inject(Router);

  async ngOnInit() {
    try {
      // Supabase will automatically handle the OAuth callback
      // The auth state change listener will update the user
      await new Promise(resolve => setTimeout(resolve, 1000));

      this.router.navigate(['/dashboard']);
    } catch (error) {
      console.error('Auth callback error:', error);
      this.router.navigate(['/login']);
    }
  }
}
```

---

## Key Points

### Security
- ✅ Never store passwords in state
- ✅ Use `asReadonly()` for public signals
- ✅ Always validate on server (RLS policies)
- ✅ Redirect after sign out

### Performance
- ✅ Lazy load auth components
- ✅ Cache user profile in signal
- ✅ Auto-refresh tokens enabled

### User Experience
- ✅ Loading states for all operations
- ✅ Error messages displayed
- ✅ Auto-redirect after auth
- ✅ Remember me via `persistSession`
