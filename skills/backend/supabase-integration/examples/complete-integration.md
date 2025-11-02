# Complete Integration Example

Full end-to-end example demonstrating Supabase integration in CompileForge, combining authentication, database queries, RLS policies, and real-time subscriptions.

---

## Feature: Live Grading Dashboard

This example shows a complete feature where instructors can view and grade student submissions in real-time.

---

## Database Schema

```sql
-- Courses table
CREATE TABLE courses (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  description TEXT,
  instructor_id UUID NOT NULL REFERENCES auth.users(id),
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Assignments table
CREATE TABLE assignments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  course_id UUID NOT NULL REFERENCES courses(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  max_score INTEGER NOT NULL DEFAULT 100,
  due_date TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Submissions table
CREATE TABLE submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  assignment_id UUID NOT NULL REFERENCES assignments(id) ON DELETE CASCADE,
  student_id UUID NOT NULL REFERENCES auth.users(id),
  content TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'submitted', 'graded')),
  submitted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(assignment_id, student_id)
);

-- Grades table
CREATE TABLE grades (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  submission_id UUID NOT NULL REFERENCES submissions(id) ON DELETE CASCADE,
  assignment_id UUID NOT NULL REFERENCES assignments(id),
  student_id UUID NOT NULL REFERENCES auth.users(id),
  score DECIMAL(5, 2) NOT NULL CHECK (score >= 0),
  max_score INTEGER NOT NULL,
  feedback TEXT,
  graded_by UUID NOT NULL REFERENCES auth.users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(submission_id)
);

-- Enable RLS
ALTER TABLE courses ENABLE ROW LEVEL SECURITY;
ALTER TABLE assignments ENABLE ROW LEVEL SECURITY;
ALTER TABLE submissions ENABLE ROW LEVEL SECURITY;
ALTER TABLE grades ENABLE ROW LEVEL SECURITY;

-- Enable replication for real-time
ALTER TABLE submissions REPLICA IDENTITY FULL;
ALTER TABLE grades REPLICA IDENTITY FULL;

-- RLS Policies
CREATE POLICY "Instructors can manage their courses"
  ON courses FOR ALL
  USING (instructor_id = auth.uid());

CREATE POLICY "Instructors can manage course assignments"
  ON assignments FOR ALL
  USING (
    EXISTS (SELECT 1 FROM courses WHERE id = course_id AND instructor_id = auth.uid())
  );

CREATE POLICY "Instructors can read course submissions"
  ON submissions FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id AND c.instructor_id = auth.uid()
    )
  );

CREATE POLICY "Instructors can create grades"
  ON grades FOR INSERT
  WITH CHECK (
    graded_by = auth.uid() AND
    EXISTS (
      SELECT 1 FROM assignments a
      JOIN courses c ON c.id = a.course_id
      WHERE a.id = assignment_id AND c.instructor_id = auth.uid()
    )
  );

CREATE POLICY "Students can read their own grades"
  ON grades FOR SELECT
  USING (student_id = auth.uid());

-- Indexes
CREATE INDEX idx_submissions_assignment ON submissions(assignment_id, status);
CREATE INDEX idx_grades_student ON grades(student_id, assignment_id);
```

---

## Backend Service (NestJS)

```typescript
// grading.service.ts
import { Injectable } from '@nestjs/common';
import { SupabaseService } from '../supabase/supabase.service';
import { z } from 'zod';

const CreateGradeSchema = z.object({
  submission_id: z.string().uuid(),
  assignment_id: z.string().uuid(),
  student_id: z.string().uuid(),
  score: z.number().min(0).max(100),
  max_score: z.number().int().min(1),
  feedback: z.string().optional()
});

@Injectable()
export class GradingService {
  constructor(private supabase: SupabaseService) {}

  /**
   * Get pending submissions for instructor's courses
   */
  async getPendingSubmissions(instructorId: string, userToken: string) {
    const client = this.supabase.getClientForUser(userToken);

    const { data, error } = await client
      .from('submissions')
      .select(`
        *,
        assignment:assignments (
          id,
          title,
          max_score,
          course:courses (
            id,
            title
          )
        ),
        student:profiles (
          id,
          full_name,
          email
        )
      `)
      .eq('status', 'submitted')
      .is('grades', null)
      .order('submitted_at', { ascending: true });

    if (error) throw error;
    return data;
  }

  /**
   * Submit grade for submission
   */
  async createGrade(dto: unknown, instructorId: string, userToken: string) {
    // Validate input
    const validated = CreateGradeSchema.parse(dto);

    const client = this.supabase.getClientForUser(userToken);

    // Create grade (RLS ensures instructor owns the course)
    const { data: grade, error: gradeError } = await client
      .from('grades')
      .insert({
        ...validated,
        graded_by: instructorId
      })
      .select()
      .single();

    if (gradeError) throw gradeError;

    // Update submission status
    const { error: updateError } = await client
      .from('submissions')
      .update({ status: 'graded' })
      .eq('id', validated.submission_id);

    if (updateError) throw updateError;

    return grade;
  }

  /**
   * Get grading statistics for course
   */
  async getCourseGradingStats(courseId: string, userToken: string) {
    const client = this.supabase.getClientForUser(userToken);

    // Get all submissions for course
    const { data: submissions, error: subError } = await client
      .from('submissions')
      .select('id, status')
      .eq('assignment_id', courseId);

    if (subError) throw subError;

    // Get all grades for course
    const { data: grades, error: gradeError } = await client
      .from('grades')
      .select('score, max_score')
      .eq('assignment_id', courseId);

    if (gradeError) throw gradeError;

    const totalSubmissions = submissions?.length || 0;
    const gradedSubmissions = submissions?.filter(s => s.status === 'graded').length || 0;
    const pendingSubmissions = submissions?.filter(s => s.status === 'submitted').length || 0;

    const avgScore = grades && grades.length > 0
      ? grades.reduce((sum, g) => sum + (g.score / g.max_score), 0) / grades.length * 100
      : 0;

    return {
      totalSubmissions,
      gradedSubmissions,
      pendingSubmissions,
      averageScore: Math.round(avgScore * 10) / 10
    };
  }
}
```

```typescript
// grading.controller.ts
import { Controller, Get, Post, Body, UseGuards, Param } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard';
import { RoleGuard, Roles } from '../auth/guards/role.guard';
import { CurrentUser, AuthToken } from '../auth/decorators/current-user.decorator';
import { GradingService } from './grading.service';
import { User } from '@supabase/supabase-js';

@Controller('api/grading')
@UseGuards(JwtAuthGuard, RoleGuard)
@Roles('instructor', 'admin')
export class GradingController {
  constructor(private gradingService: GradingService) {}

  @Get('pending')
  async getPendingSubmissions(
    @CurrentUser() user: User,
    @AuthToken() token: string
  ) {
    return this.gradingService.getPendingSubmissions(user.id, token);
  }

  @Post()
  async createGrade(
    @Body() createGradeDto: unknown,
    @CurrentUser() user: User,
    @AuthToken() token: string
  ) {
    return this.gradingService.createGrade(createGradeDto, user.id, token);
  }

  @Get('stats/:courseId')
  async getCourseStats(
    @Param('courseId') courseId: string,
    @AuthToken() token: string
  ) {
    return this.gradingService.getCourseGradingStats(courseId, token);
  }
}
```

---

## Frontend Service (Angular)

```typescript
// services/grading.service.ts
import { Injectable, inject, signal, computed, DestroyRef } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { SupabaseService } from '../core/supabase.service';
import type { RealtimeChannel } from '@supabase/supabase-js';

interface Submission {
  id: string;
  assignment_id: string;
  student_id: string;
  content: string;
  status: 'draft' | 'submitted' | 'graded';
  submitted_at: string;
  student: {
    full_name: string;
    email: string;
  };
  assignment: {
    title: string;
    max_score: number;
  };
}

interface Grade {
  id: string;
  submission_id: string;
  score: number;
  max_score: number;
  feedback: string;
  created_at: string;
}

@Injectable({
  providedIn: 'root'
})
export class GradingService {
  private http = inject(HttpClient);
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  // State
  private _pendingSubmissions = signal<Submission[]>([]);
  private _recentGrades = signal<Grade[]>([]);
  private _loading = signal(false);
  private _error = signal<string | null>(null);

  // Public readonly
  readonly pendingSubmissions = this._pendingSubmissions.asReadonly();
  readonly recentGrades = this._recentGrades.asReadonly();
  readonly loading = this._loading.asReadonly();
  readonly error = this._error.asReadonly();

  // Computed
  readonly pendingCount = computed(() => this._pendingSubmissions().length);
  readonly gradedToday = computed(() => {
    const today = new Date().toDateString();
    return this._recentGrades().filter(
      g => new Date(g.created_at).toDateString() === today
    ).length;
  });

  private channel: RealtimeChannel | null = null;

  constructor() {
    this.setupRealtime();
  }

  /**
   * Load pending submissions from API
   */
  async loadPendingSubmissions() {
    this._loading.set(true);
    this._error.set(null);

    try {
      const data = await this.http.get<Submission[]>('/api/grading/pending').toPromise();
      this._pendingSubmissions.set(data || []);
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Failed to load submissions';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Submit grade for submission
   */
  async submitGrade(
    submissionId: string,
    assignmentId: string,
    studentId: string,
    score: number,
    maxScore: number,
    feedback: string
  ) {
    this._loading.set(true);

    try {
      const grade = await this.http.post<Grade>('/api/grading', {
        submission_id: submissionId,
        assignment_id: assignmentId,
        student_id: studentId,
        score,
        max_score: maxScore,
        feedback
      }).toPromise();

      // Optimistically update UI
      this._pendingSubmissions.update(subs =>
        subs.filter(s => s.id !== submissionId)
      );

      if (grade) {
        this._recentGrades.update(grades => [grade, ...grades]);
      }

      return grade;
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Failed to submit grade';
      this._error.set(message);
      throw error;
    } finally {
      this._loading.set(false);
    }
  }

  /**
   * Setup real-time subscriptions
   */
  private setupRealtime() {
    this.channel = this.supabase
      .channel('grading-realtime')
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'submissions' },
        (payload) => {
          if (payload.new.status === 'submitted') {
            // New submission - add to pending
            this._pendingSubmissions.update(subs => [
              payload.new as Submission,
              ...subs
            ]);
          }
        }
      )
      .on(
        'postgres_changes',
        { event: 'UPDATE', schema: 'public', table: 'submissions' },
        (payload) => {
          if (payload.new.status === 'graded') {
            // Submission graded - remove from pending
            this._pendingSubmissions.update(subs =>
              subs.filter(s => s.id !== payload.new.id)
            );
          }
        }
      )
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'grades' },
        (payload) => {
          // New grade - add to recent
          this._recentGrades.update(grades => [
            payload.new as Grade,
            ...grades.slice(0, 49) // Keep last 50
          ]);
        }
      )
      .subscribe();

    this.destroyRef.onDestroy(() => {
      this.channel?.unsubscribe();
    });
  }
}
```

---

## Frontend Component

```typescript
// components/grading-dashboard.component.ts
import { Component, inject, OnInit, signal, computed, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { MatButtonModule } from '@angular/material/button';
import { MatCardModule } from '@angular/material/card';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatInputModule } from '@angular/material/input';
import { GradingService } from '../../services/grading.service';

@Component({
  selector: 'app-grading-dashboard',
  standalone: true,
  imports: [
    CommonModule,
    FormsModule,
    MatButtonModule,
    MatCardModule,
    MatFormFieldModule,
    MatInputModule
  ],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="grading-dashboard">
      <div class="header">
        <h1>Live Grading Dashboard</h1>

        <div class="stats">
          <div class="stat-card">
            <label>Pending</label>
            <span class="count">{{ gradingService.pendingCount() }}</span>
          </div>
          <div class="stat-card">
            <label>Graded Today</label>
            <span class="count">{{ gradingService.gradedToday() }}</span>
          </div>
        </div>
      </div>

      @if (gradingService.loading()) {
        <p>Loading submissions...</p>
      }

      @if (gradingService.error()) {
        <div class="error">{{ gradingService.error() }}</div>
      }

      <div class="submissions-grid">
        @for (submission of gradingService.pendingSubmissions(); track submission.id) {
          <mat-card class="submission-card">
            <mat-card-header>
              <mat-card-title>{{ submission.student.full_name }}</mat-card-title>
              <mat-card-subtitle>{{ submission.assignment.title }}</mat-card-subtitle>
            </mat-card-header>

            <mat-card-content>
              <p class="submission-content">{{ submission.content }}</p>

              @if (gradingSubmission() === submission.id) {
                <div class="grading-form">
                  <mat-form-field>
                    <mat-label>Score</mat-label>
                    <input
                      matInput
                      type="number"
                      [(ngModel)]="gradeScore"
                      [max]="submission.assignment.max_score"
                      min="0"
                    />
                    <span matSuffix>/ {{ submission.assignment.max_score }}</span>
                  </mat-form-field>

                  <mat-form-field>
                    <mat-label>Feedback</mat-label>
                    <textarea
                      matInput
                      [(ngModel)]="gradeFeedback"
                      rows="3"
                    ></textarea>
                  </mat-form-field>

                  <div class="actions">
                    <button mat-button (click)="cancelGrading()">Cancel</button>
                    <button
                      mat-raised-button
                      color="primary"
                      (click)="submitGrade(submission)"
                      [disabled]="gradingService.loading()"
                    >
                      Submit Grade
                    </button>
                  </div>
                </div>
              } @else {
                <button
                  mat-raised-button
                  color="primary"
                  (click)="startGrading(submission.id)"
                >
                  Grade Submission
                </button>
              }
            </mat-card-content>
          </mat-card>
        } @empty {
          <p class="empty-state">No pending submissions</p>
        }
      </div>
    </div>
  `,
  styles: [`
    .grading-dashboard {
      padding: var(--spacing-6);
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: var(--spacing-6);
    }

    .stats {
      display: flex;
      gap: var(--spacing-4);
    }

    .stat-card {
      display: flex;
      flex-direction: column;
      padding: var(--spacing-3);
      background: var(--color-primary-50);
      border-radius: var(--border-radius-md);
    }

    .stat-card label {
      font-size: var(--font-size-sm);
      color: var(--color-primary-700);
    }

    .stat-card .count {
      font-size: var(--font-size-3xl);
      font-weight: 700;
      color: var(--color-primary-900);
    }

    .submissions-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(400px, 1fr));
      gap: var(--spacing-4);
    }

    .submission-card {
      padding: var(--spacing-4);
    }

    .submission-content {
      max-height: 200px;
      overflow-y: auto;
      padding: var(--spacing-3);
      background: var(--color-neutral-50);
      border-radius: var(--border-radius-sm);
      margin: var(--spacing-3) 0;
    }

    .grading-form {
      display: flex;
      flex-direction: column;
      gap: var(--spacing-3);
    }

    .actions {
      display: flex;
      gap: var(--spacing-2);
      justify-content: flex-end;
    }

    .empty-state {
      text-align: center;
      padding: var(--spacing-8);
      color: var(--color-neutral-500);
    }
  `]
})
export class GradingDashboardComponent implements OnInit {
  gradingService = inject(GradingService);

  gradingSubmission = signal<string | null>(null);
  gradeScore = 0;
  gradeFeedback = '';

  async ngOnInit() {
    await this.gradingService.loadPendingSubmissions();
  }

  startGrading(submissionId: string) {
    this.gradingSubmission.set(submissionId);
    this.gradeScore = 0;
    this.gradeFeedback = '';
  }

  cancelGrading() {
    this.gradingSubmission.set(null);
  }

  async submitGrade(submission: any) {
    try {
      await this.gradingService.submitGrade(
        submission.id,
        submission.assignment_id,
        submission.student_id,
        this.gradeScore,
        submission.assignment.max_score,
        this.gradeFeedback
      );

      this.gradingSubmission.set(null);
    } catch (error) {
      console.error('Failed to submit grade:', error);
    }
  }
}
```

---

## Key Takeaways

This complete example demonstrates:

✅ **Security**: RLS policies ensure instructors only access their course data
✅ **Type Safety**: TypeScript types throughout frontend and backend
✅ **Real-time**: Live updates when new submissions arrive
✅ **Optimistic UI**: Immediate feedback when grading
✅ **Clean Architecture**: Separation of concerns (service/controller/component)
✅ **Angular 18+**: Signals, standalone components, OnPush change detection
✅ **Material Design**: Academic Purple themed UI components
