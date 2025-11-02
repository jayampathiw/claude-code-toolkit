# Real-time Subscription Patterns

Real-time subscriptions for CompileForge using Supabase WebSocket connections. Powers live grading updates, notifications, collaborative features, and dashboards.

---

## Enable Replication (Required)

```sql
-- Enable replication for real-time tables
ALTER TABLE grades REPLICA IDENTITY FULL;
ALTER TABLE submissions REPLICA IDENTITY FULL;
ALTER TABLE announcements REPLICA IDENTITY FULL;
ALTER TABLE enrollments REPLICA IDENTITY FULL;

-- Create publication (if not exists - usually created by Supabase)
CREATE PUBLICATION supabase_realtime FOR ALL TABLES;

-- Or specific tables
CREATE PUBLICATION supabase_realtime FOR TABLE grades, submissions, announcements;

-- Check replication status
SELECT schemaname, tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public';
```

**Important**: Also enable real-time in Supabase Dashboard → Database → Replication

---

## Basic Subscription Pattern

```typescript
// services/grading.service.ts
import { Injectable, inject, signal, DestroyRef } from '@angular/core';
import { SupabaseService } from '../core/supabase.service';
import type { RealtimeChannel } from '@supabase/supabase-js';

interface Grade {
  id: string;
  assignment_id: string;
  student_id: string;
  score: number;
  feedback: string;
  created_at: string;
}

@Injectable({
  providedIn: 'root'
})
export class GradingService {
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  private channel: RealtimeChannel | null = null;

  // State
  grades = signal<Grade[]>([]);
  loading = signal(false);

  constructor() {
    this.subscribeToGrades();
  }

  /**
   * Subscribe to all grade updates
   */
  private subscribeToGrades() {
    this.channel = this.supabase
      .channel('grades-channel')
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'grades' },
        (payload) => {
          console.log('New grade:', payload.new);
          this.grades.update(grades => [...grades, payload.new as Grade]);
        }
      )
      .on(
        'postgres_changes',
        { event: 'UPDATE', schema: 'public', table: 'grades' },
        (payload) => {
          console.log('Grade updated:', payload.new);
          this.grades.update(grades =>
            grades.map(g => g.id === payload.new.id ? payload.new as Grade : g)
          );
        }
      )
      .on(
        'postgres_changes',
        { event: 'DELETE', schema: 'public', table: 'grades' },
        (payload) => {
          console.log('Grade deleted:', payload.old);
          this.grades.update(grades =>
            grades.filter(g => g.id !== payload.old.id)
          );
        }
      )
      .subscribe();

    // Auto-cleanup when service destroyed
    this.destroyRef.onDestroy(() => {
      this.channel?.unsubscribe();
    });
  }
}
```

---

## Filtered Subscriptions

```typescript
/**
 * Subscribe to specific assignment's submissions
 */
@Injectable({
  providedIn: 'root'
})
export class AssignmentRealtimeService {
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  submissions = signal<Submission[]>([]);
  private activeChannel: RealtimeChannel | null = null;

  /**
   * Subscribe to submissions for a specific assignment
   */
  subscribeToAssignment(assignmentId: string) {
    // Unsubscribe from previous channel
    this.activeChannel?.unsubscribe();

    this.activeChannel = this.supabase
      .channel(`assignment-${assignmentId}`)
      .on(
        'postgres_changes',
        {
          event: '*', // All events
          schema: 'public',
          table: 'submissions',
          filter: `assignment_id=eq.${assignmentId}` // Filter by assignment
        },
        (payload) => {
          console.log('Submission change:', payload);
          this.handleSubmissionChange(payload);
        }
      )
      .subscribe();

    this.destroyRef.onDestroy(() => {
      this.activeChannel?.unsubscribe();
    });
  }

  private handleSubmissionChange(payload: any) {
    switch (payload.eventType) {
      case 'INSERT':
        this.submissions.update(s => [...s, payload.new]);
        break;
      case 'UPDATE':
        this.submissions.update(s =>
          s.map(sub => sub.id === payload.new.id ? payload.new : sub)
        );
        break;
      case 'DELETE':
        this.submissions.update(s =>
          s.filter(sub => sub.id !== payload.old.id)
        );
        break;
    }
  }

  /**
   * Unsubscribe from current assignment
   */
  unsubscribe() {
    this.activeChannel?.unsubscribe();
    this.activeChannel = null;
    this.submissions.set([]);
  }
}
```

---

## Component-Level Subscription

```typescript
// components/grading-dashboard.component.ts
import { Component, inject, OnInit, DestroyRef, signal } from '@angular/core';
import { SupabaseService } from '../../core/supabase.service';
import type { RealtimeChannel } from '@supabase/supabase-js';

@Component({
  selector: 'app-grading-dashboard',
  standalone: true,
  template: `
    <div class="dashboard">
      <h2>Live Grading Dashboard</h2>

      <div class="stats">
        <div class="stat">
          <label>Pending Submissions:</label>
          <span>{{ pendingCount() }}</span>
        </div>
        <div class="stat">
          <label>Graded Today:</label>
          <span>{{ gradedToday() }}</span>
        </div>
      </div>

      <div class="submissions">
        @for (submission of liveSubmissions(); track submission.id) {
          <div class="submission-card" [class.new]="submission.isNew">
            <h4>{{ submission.student_name }}</h4>
            <p>Status: {{ submission.status }}</p>
            @if (submission.isNew) {
              <span class="badge">NEW</span>
            }
          </div>
        }
      </div>
    </div>
  `
})
export class GradingDashboardComponent implements OnInit {
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  liveSubmissions = signal<Submission[]>([]);
  pendingCount = signal(0);
  gradedToday = signal(0);

  private channel: RealtimeChannel | null = null;

  async ngOnInit() {
    await this.loadInitialData();
    this.setupRealtime();
  }

  private async loadInitialData() {
    const { data } = await this.supabase
      .from('submissions')
      .select('*')
      .eq('status', 'submitted')
      .order('submitted_at', { ascending: false });

    this.liveSubmissions.set(data || []);
    this.pendingCount.set(data?.length || 0);
  }

  private setupRealtime() {
    this.channel = this.supabase
      .channel('grading-dashboard')
      .on(
        'postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'submissions' },
        (payload) => {
          const newSubmission = { ...payload.new, isNew: true } as Submission;
          this.liveSubmissions.update(s => [newSubmission, ...s]);
          this.pendingCount.update(c => c + 1);

          // Remove "new" badge after 5 seconds
          setTimeout(() => {
            this.liveSubmissions.update(s =>
              s.map(sub =>
                sub.id === newSubmission.id ? { ...sub, isNew: false } : sub
              )
            );
          }, 5000);
        }
      )
      .on(
        'postgres_changes',
        { event: 'UPDATE', schema: 'public', table: 'submissions' },
        (payload) => {
          this.liveSubmissions.update(s =>
            s.map(sub => sub.id === payload.new.id ? payload.new as Submission : sub)
          );

          // Update counts
          if (payload.new.status === 'graded') {
            this.pendingCount.update(c => Math.max(0, c - 1));
            this.gradedToday.update(c => c + 1);
          }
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

## Optimistic Updates

```typescript
/**
 * Update UI immediately, then sync with server
 */
@Injectable({
  providedIn: 'root'
})
export class OptimisticGradingService {
  private supabase = inject(SupabaseService);

  grades = signal<Grade[]>([]);

  async submitGrade(
    assignmentId: string,
    studentId: string,
    score: number,
    feedback: string
  ) {
    // 1. Optimistic update - update UI immediately
    const tempGrade: Grade = {
      id: `temp-${Date.now()}`,
      assignment_id: assignmentId,
      student_id: studentId,
      score,
      feedback,
      created_at: new Date().toISOString(),
      status: 'pending' // Mark as pending
    };

    this.grades.update(g => [...g, tempGrade]);

    try {
      // 2. Server update
      const { data, error } = await this.supabase
        .from('grades')
        .insert({
          assignment_id: assignmentId,
          student_id: studentId,
          score,
          feedback
        })
        .select()
        .single();

      if (error) throw error;

      // 3. Replace temp with real data
      this.grades.update(g =>
        g.map(grade =>
          grade.id === tempGrade.id ? data : grade
        )
      );
    } catch (error) {
      // 4. Rollback on error
      console.error('Failed to submit grade:', error);
      this.grades.update(g =>
        g.filter(grade => grade.id !== tempGrade.id)
      );
      throw error;
    }
  }
}
```

---

## Presence (Online Users)

```typescript
/**
 * Track who's currently viewing the grading dashboard
 */
@Injectable({
  providedIn: 'root'
})
export class PresenceService {
  private supabase = inject(SupabaseService);
  private destroyRef = inject(DestroyRef);

  onlineUsers = signal<OnlineUser[]>([]);
  private channel: RealtimeChannel | null = null;

  /**
   * Join presence channel
   */
  joinPresence(userId: string, userName: string, page: string) {
    this.channel = this.supabase.channel(`presence-${page}`, {
      config: {
        presence: {
          key: userId
        }
      }
    });

    // Track presence state
    this.channel
      .on('presence', { event: 'sync' }, () => {
        const state = this.channel!.presenceState();
        const users = Object.values(state).flat() as OnlineUser[];
        this.onlineUsers.set(users);
      })
      .on('presence', { event: 'join' }, ({ newPresences }) => {
        console.log('Users joined:', newPresences);
      })
      .on('presence', { event: 'leave' }, ({ leftPresences }) => {
        console.log('Users left:', leftPresences);
      })
      .subscribe(async (status) => {
        if (status === 'SUBSCRIBED') {
          // Send presence info
          await this.channel!.track({
            user_id: userId,
            user_name: userName,
            online_at: new Date().toISOString()
          });
        }
      });

    this.destroyRef.onDestroy(() => {
      this.channel?.unsubscribe();
    });
  }

  /**
   * Leave presence
   */
  leavePresence() {
    this.channel?.unsubscribe();
    this.onlineUsers.set([]);
  }
}

interface OnlineUser {
  user_id: string;
  user_name: string;
  online_at: string;
}
```

---

## Broadcast Messages

```typescript
/**
 * Broadcast messages to other connected clients
 */
@Injectable({
  providedIn: 'root'
})
export class BroadcastService {
  private supabase = inject(SupabaseService);

  /**
   * Send broadcast message
   */
  async sendBroadcast(channel: string, event: string, payload: any) {
    const ch = this.supabase.channel(channel);

    await ch.subscribe();

    await ch.send({
      type: 'broadcast',
      event,
      payload
    });
  }

  /**
   * Listen to broadcasts
   */
  listenToBroadcasts(
    channel: string,
    event: string,
    callback: (payload: any) => void
  ): RealtimeChannel {
    return this.supabase
      .channel(channel)
      .on('broadcast', { event }, ({ payload }) => {
        callback(payload);
      })
      .subscribe();
  }
}

// Usage
@Component({...})
export class CollaborativeGradingComponent implements OnInit {
  private broadcast = inject(BroadcastService);

  ngOnInit() {
    // Listen for grading updates from other instructors
    this.broadcast.listenToBroadcasts(
      'grading-room',
      'grade-submitted',
      (payload) => {
        console.log('Another instructor graded:', payload);
        // Update UI
      }
    );
  }

  async submitGrade(grade: Grade) {
    // Save to database
    await this.saveGrade(grade);

    // Notify other instructors
    await this.broadcast.sendBroadcast(
      'grading-room',
      'grade-submitted',
      { grade, instructor: this.currentUser }
    );
  }
}
```

---

## Performance & Best Practices

### Connection Management

```typescript
/**
 * Centralized channel manager
 */
@Injectable({
  providedIn: 'root'
})
export class RealtimeChannelManager {
  private supabase = inject(SupabaseService);
  private channels = new Map<string, RealtimeChannel>();

  /**
   * Get or create channel
   */
  getChannel(name: string): RealtimeChannel {
    let channel = this.channels.get(name);

    if (!channel) {
      channel = this.supabase.channel(name);
      this.channels.set(name, channel);
    }

    return channel;
  }

  /**
   * Unsubscribe from channel
   */
  unsubscribe(name: string) {
    const channel = this.channels.get(name);
    if (channel) {
      channel.unsubscribe();
      this.channels.delete(name);
    }
  }

  /**
   * Unsubscribe from all channels
   */
  unsubscribeAll() {
    this.channels.forEach(channel => channel.unsubscribe());
    this.channels.clear();
  }
}
```

### Throttling Updates

```typescript
/**
 * Throttle rapid updates
 */
import { debounceTime, Subject } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class ThrottledRealtimeService {
  private updates$ = new Subject<any>();

  grades = signal<Grade[]>([]);

  constructor() {
    // Process updates max once per 500ms
    this.updates$.pipe(
      debounceTime(500)
    ).subscribe(payload => {
      this.processUpdate(payload);
    });
  }

  onRealtimeUpdate(payload: any) {
    this.updates$.next(payload);
  }

  private processUpdate(payload: any) {
    // Batch process updates
    this.grades.update(g => [...g, payload.new]);
  }
}
```

---

## Key Points

### Setup
- ✅ Enable replication: `ALTER TABLE ... REPLICA IDENTITY FULL`
- ✅ Enable tables in Supabase Dashboard → Database → Replication
- ✅ Subscribe to channels in components
- ✅ Always unsubscribe on destroy

### Performance
- ✅ Use filters to reduce unnecessary updates
- ✅ Throttle/debounce rapid updates
- ✅ Manage channel connections centrally
- ❌ Don't create too many channels
- ❌ Don't forget to unsubscribe

### Best Practices
- ✅ Use optimistic updates for better UX
- ✅ Handle connection errors gracefully
- ✅ Show loading/connecting states
- ✅ Use presence for collaborative features
