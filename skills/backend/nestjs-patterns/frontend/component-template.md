# Angular Component Template

## Standalone Component (Angular 18+)

```typescript
import { Component, signal, computed, inject, ChangeDetectionStrategy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { MatButtonModule } from '@angular/material/button';
import { MatIconModule } from '@angular/material/icon';

/**
 * Component description
 * @example
 * <app-component-name></app-component-name>
 */
@Component({
  selector: 'app-component-name',
  standalone: true,
  imports: [CommonModule, MatButtonModule, MatIconModule],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="container">
      <h2>{{ title() }}</h2>

      @if (loading()) {
        <p>Loading...</p>
      } @else {
        @for (item of items(); track item.id) {
          <div class="item">{{ item.name }}</div>
        }
      }

      <button mat-raised-button color="primary" (click)="handleAction()">
        <mat-icon>add</mat-icon>
        Action
      </button>
    </div>
  `,
  styles: [`
    .container {
      padding: var(--spacing-4);
      background: var(--color-primary-50);
    }

    h2 {
      color: var(--color-primary-900);
      font-size: var(--font-size-2xl);
      margin-bottom: var(--spacing-4);
    }

    .item {
      padding: var(--spacing-2);
      margin-bottom: var(--spacing-2);
      background: white;
      border-radius: var(--border-radius-md);
    }

    button {
      min-height: 44px;
    }
  `]
})
export class ComponentNameComponent {
  // Dependencies
  private readonly service = inject(ServiceName);

  // State
  public readonly title = signal('Component Title');
  public readonly items = signal<Item[]>([]);
  public readonly loading = signal(false);

  // Computed
  public readonly itemCount = computed(() => this.items().length);

  // Methods
  handleAction(): void {
    this.loading.set(true);
    // Implementation
  }
}
```

## Service Template

```typescript
import { Injectable, signal, computed, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';

/**
 * Service description
 */
@Injectable({
  providedIn: 'root'
})
export class ServiceNameService {
  private readonly http = inject(HttpClient);

  // Private state
  private readonly _data = signal<Data[]>([]);
  private readonly _loading = signal(false);
  private readonly _error = signal<string | null>(null);

  // Public readonly accessors
  public readonly data = this._data.asReadonly();
  public readonly loading = this._loading.asReadonly();
  public readonly error = this._error.asReadonly();

  // Computed values
  public readonly hasData = computed(() => this._data().length > 0);

  /**
   * Load data from API
   */
  async loadData(): Promise<void> {
    this._loading.set(true);
    this._error.set(null);

    try {
      const result = await this.http.get<Data[]>('/api/data').toPromise();
      this._data.set(result || []);
    } catch (error) {
      this._error.set(error instanceof Error ? error.message : 'Unknown error');
      throw error;
    } finally {
      this._loading.set(false);
    }
  }
}
```
