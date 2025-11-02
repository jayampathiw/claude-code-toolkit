# WCAG 2.1 Level AA Accessibility Checklist

## Color & Contrast

### 1.4.3 Contrast (Minimum) - Level AA

**Requirement**: Text contrast ratio of at least:
- **4.5:1** for normal text (<18px or <14px bold)
- **3:1** for large text (≥18px or ≥14px bold)
- **3:1** for UI components and graphics

**Compliant Purple Shades for Text on White:**
- ✅ `--color-primary-600`: 5.1:1 (AA - normal text)
- ✅ `--color-primary-700`: 7.0:1 (AAA - all text)
- ✅ `--color-primary-800`: 9.4:1 (AAA - all text)
- ✅ `--color-primary-900`: 11.5:1 (AAA - all text)
- ✅ `--color-primary-950`: 14.2:1 (AAA - maximum)

**Testing**:
```typescript
// Use WebAIM Contrast Checker or Chrome DevTools
// Target minimum: 4.5:1 for text, 3:1 for UI components
```

**Checklist**:
- [ ] All text meets 4.5:1 ratio
- [ ] Large text (≥18px) meets 3:1 ratio
- [ ] Buttons/links meet 3:1 ratio
- [ ] Form inputs meet 3:1 ratio against background
- [ ] Error states have sufficient contrast
- [ ] Disabled states maintain minimum contrast

### 1.4.1 Use of Color - Level A

**Requirement**: Color is not the only visual means of conveying information

**Implementation**:
```typescript
// ❌ WRONG - Color only
<button [style.background]="isActive() ? 'purple' : 'gray'">
  Submit
</button>

// ✅ CORRECT - Color + icon
<button [class.active]="isActive()">
  @if (isActive()) {
    <mat-icon>check</mat-icon>
  }
  Submit
</button>

<style>
.active {
  background: var(--color-primary-500);
  border-left: 4px solid var(--color-primary-700);  // Visual indicator
}
</style>
```

**Checklist**:
- [ ] Links underlined or have icon
- [ ] Required fields marked with asterisk
- [ ] Error states have icon/text (not just red color)
- [ ] Status indicators have text label
- [ ] Charts have patterns in addition to colors
- [ ] Focus states have outline (not just color change)

## Keyboard Navigation

### 2.1.1 Keyboard - Level A

**Requirement**: All functionality available from keyboard

**Implementation**:
```typescript
@Component({
  template: `
    <div
      role="button"
      tabindex="0"
      [attr.aria-pressed]="isPressed()"
      (click)="toggle()"
      (keydown)="handleKeydown($event)">
      {{ label }}
    </div>
  `
})
export class CustomButtonComponent {
  handleKeydown(event: KeyboardEvent) {
    if (event.key === 'Enter' || event.key === ' ') {
      event.preventDefault();
      this.toggle();
    }
  }
}
```

**Checklist**:
- [ ] All interactive elements keyboard accessible
- [ ] Tab order logical and predictable
- [ ] Custom widgets support keyboard
- [ ] Dropdowns support Arrow keys
- [ ] Modals trap focus
- [ ] Skip links available for main content
- [ ] No keyboard traps

### 2.1.2 No Keyboard Trap - Level A

**Requirement**: Keyboard focus can be moved away from any component

**Modal Implementation**:
```typescript
@Component({
  selector: 'app-modal',
  template: `
    <div class="modal-overlay" (click)="close()">
      <div
        class="modal-content"
        role="dialog"
        aria-modal="true"
        [attr.aria-labelledby]="titleId"
        (click)="$event.stopPropagation()"
        (keydown)="handleKeydown($event)">

        <h2 [id]="titleId">{{ title }}</h2>

        <div class="modal-body">
          <ng-content></ng-content>
        </div>

        <div class="modal-actions">
          <button (click)="close()" #closeButton>Close</button>
        </div>
      </div>
    </div>
  `
})
export class ModalComponent implements AfterViewInit {
  @ViewChild('closeButton') closeButton!: ElementRef;
  private previousFocus!: HTMLElement;

  ngAfterViewInit() {
    // Store current focus
    this.previousFocus = document.activeElement as HTMLElement;

    // Focus first focusable element
    this.closeButton.nativeElement.focus();
  }

  handleKeydown(event: KeyboardEvent) {
    // Allow Escape to close
    if (event.key === 'Escape') {
      this.close();
    }

    // Trap focus within modal
    if (event.key === 'Tab') {
      this.trapFocus(event);
    }
  }

  close() {
    // Restore previous focus
    this.previousFocus?.focus();
    // Emit close event
  }

  trapFocus(event: KeyboardEvent) {
    const focusableElements = /* get all focusable elements */;
    // Implement tab cycling logic
  }
}
```

**Checklist**:
- [ ] Can exit modal with Escape
- [ ] Can close dropdown with Escape
- [ ] Focus returns to trigger after modal close
- [ ] Tab cycles within modal (focus trap)
- [ ] No infinite focus loops

### 2.4.7 Focus Visible - Level AA

**Requirement**: Keyboard focus indicator is visible

**Implementation**:
```scss
// All interactive elements
button, a, input, select, textarea {
  &:focus {
    outline: none;  // Remove default (we're adding custom)
  }

  &:focus-visible {
    outline: 2px solid var(--color-primary-500);
    outline-offset: 2px;
    border-radius: var(--border-radius-sm);
  }
}

// Custom focus for cards
.card:focus-visible {
  outline: 3px solid var(--color-primary-500);
  outline-offset: 4px;
}

// Material buttons
.mat-button:focus-visible {
  outline: 2px solid var(--color-primary-600);
  outline-offset: 2px;
}
```

**Checklist**:
- [ ] All interactive elements have visible focus
- [ ] Focus outline has 3:1 contrast with background
- [ ] Focus indicator not removed with outline: none
- [ ] Custom focus styles consistent

## Forms & Labels

### 3.3.2 Labels or Instructions - Level A

**Requirement**: Labels or instructions provided for user input

**Implementation**:
```typescript
@Component({
  template: `
    <form [formGroup]="form">
      <div class="form-field">
        <!-- ✅ Proper label association -->
        <label for="email" class="required">
          Email Address
        </label>

        <input
          id="email"
          type="email"
          formControlName="email"
          [attr.aria-invalid]="emailInvalid()"
          [attr.aria-describedby]="emailInvalid() ? 'email-error email-hint' : 'email-hint'"
          aria-required="true"
          placeholder="you@example.com">

        <!-- Helper text -->
        <span id="email-hint" class="hint">
          Use your university email address
        </span>

        <!-- Error message -->
        @if (emailInvalid()) {
          <span
            id="email-error"
            class="error"
            role="alert"
            aria-live="polite">
            {{ emailError() }}
          </span>
        }
      </div>
    </form>
  `,
  styles: [`
    .required::after {
      content: ' *';
      color: var(--color-error-dark);
      aria-label: 'required';
    }

    .error {
      color: var(--color-error-dark);  // 5.0:1 contrast
      font-size: var(--font-size-sm);
      margin-top: var(--spacing-1);
      display: flex;
      align-items: center;
      gap: var(--spacing-1);
    }

    .hint {
      color: var(--color-text-secondary);
      font-size: var(--font-size-sm);
      margin-top: var(--spacing-1);
    }
  `]
})
```

**Checklist**:
- [ ] All inputs have associated labels
- [ ] Labels use `for` attribute matching input `id`
- [ ] Required fields indicated (not just color)
- [ ] Error messages associated with aria-describedby
- [ ] Instructions clear and concise
- [ ] Placeholder not used as sole label

### 3.3.1 Error Identification - Level A

**Requirement**: Errors clearly identified and described

**Implementation**:
```typescript
// Error announcement
@if (formSubmitted() && hasErrors()) {
  <div role="alert" aria-live="assertive" class="error-summary">
    <h3>Please fix the following errors:</h3>
    <ul>
      @for (error of errors(); track error.field) {
        <li>
          <a [href]="'#' + error.field">{{ error.message }}</a>
        </li>
      }
    </ul>
  </div>
}
```

**Checklist**:
- [ ] Errors announced to screen readers
- [ ] Error summary at top of form
- [ ] Each error linked to field
- [ ] Inline errors below fields
- [ ] Clear description of what's wrong
- [ ] Suggestions for fixing provided

## Screen Reader Support

### 4.1.2 Name, Role, Value - Level A

**Requirement**: For all UI components, name and role can be determined

**Implementation**:
```typescript
// Custom toggle
<div
  role="switch"
  [attr.aria-checked]="isEnabled()"
  [attr.aria-label]="label()"
  tabindex="0"
  (click)="toggle()"
  (keydown)="handleKeydown($event)">

  <span class="toggle-slider"></span>
  <span class="sr-only">{{ isEnabled() ? 'Enabled' : 'Disabled' }}</span>
</div>

// Screen reader only text
<style>
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
</style>
```

**ARIA Roles**:
```html
<!-- Navigation -->
<nav role="navigation" aria-label="Main navigation">

<!-- Search -->
<form role="search" aria-label="Site search">

<!-- Alert -->
<div role="alert" aria-live="assertive">Error occurred</div>

<!-- Status -->
<div role="status" aria-live="polite">Loading...</div>

<!-- Dialog -->
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">

<!-- Tab panel -->
<div role="tabpanel" aria-labelledby="tab-1" id="panel-1">
```

**Checklist**:
- [ ] All images have alt text
- [ ] Decorative images have alt=""
- [ ] Icons have aria-label
- [ ] Custom widgets have proper ARIA roles
- [ ] State changes announced
- [ ] Dynamic content has aria-live

### 1.3.1 Info and Relationships - Level A

**Requirement**: Information, structure, relationships can be programmatically determined

**Heading Hierarchy**:
```html
<!-- ✅ CORRECT - Logical hierarchy -->
<h1>Course Catalog</h1>
  <h2>Computer Science</h2>
    <h3>CS 101: Introduction to Programming</h3>
    <h3>CS 201: Data Structures</h3>
  <h2>Mathematics</h2>
    <h3>MATH 101: Calculus I</h3>

<!-- ❌ WRONG - Skipped level -->
<h1>Course Catalog</h1>
  <h3>Computer Science</h3>  <!-- Skipped H2! -->
```

**Checklist**:
- [ ] Headings in logical order (no skipping)
- [ ] Lists use proper markup (ul, ol, dl)
- [ ] Tables have proper structure
- [ ] Form relationships clear
- [ ] Landmarks used (nav, main, aside, footer)

## Complete Accessibility Example

```typescript
@Component({
  selector: 'app-course-card',
  standalone: true,
  template: `
    <article
      class="course-card"
      role="article"
      [attr.aria-labelledby]="'course-title-' + course().id">

      <!-- Image with proper alt text -->
      <img
        [src]="course().thumbnail"
        [alt]="course().title + ' course thumbnail'"
        loading="lazy">

      <div class="content">
        <!-- Proper heading hierarchy -->
        <h3 [id]="'course-title-' + course().id">
          {{ course().title }}
        </h3>

        <p class="description">{{ course().description }}</p>

        <!-- Status with icon + text (not color only) -->
        <div class="status" [attr.aria-label]="enrollmentStatus()">
          <mat-icon>{{ statusIcon() }}</mat-icon>
          <span>{{ enrollmentStatus() }}</span>
        </div>

        <!-- Keyboard accessible button -->
        <button
          type="button"
          class="btn-primary"
          [attr.aria-label]="'Enroll in ' + course().title"
          (click)="enroll()">
          Enroll Now
        </button>

        <!-- Additional info for screen readers -->
        <span class="sr-only">
          {{ course().instructor }} • {{ course().credits }} credits
        </span>
      </div>
    </article>
  `,
  styles: [`
    .course-card {
      background: white;
      border-radius: var(--border-radius-lg);
      overflow: hidden;

      // Focus indicator
      &:focus-visible {
        outline: 3px solid var(--color-primary-500);
        outline-offset: 4px;
      }
    }

    img {
      width: 100%;
      height: 200px;
      object-fit: cover;
    }

    h3 {
      color: var(--color-primary-900);  // 11.5:1 contrast
      font-size: var(--font-size-lg);
    }

    .description {
      color: var(--color-text-primary);  // 14:1 contrast
      line-height: 1.5;
    }

    .status {
      display: flex;
      align-items: center;
      gap: var(--spacing-2);
      color: var(--color-success-dark);  // 5.2:1 contrast
    }

    .btn-primary {
      min-height: 44px;  // Touch target
      padding: var(--spacing-2) var(--spacing-4);

      &:focus-visible {
        outline: 2px solid var(--color-primary-500);
        outline-offset: 2px;
      }
    }

    .sr-only {
      position: absolute;
      width: 1px;
      height: 1px;
      padding: 0;
      margin: -1px;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
      white-space: nowrap;
      border-width: 0;
    }
  `]
})
export class CourseCardComponent {
  course = input.required<Course>();
}
```

## Testing Tools

### Automated Testing

```bash
# Lighthouse accessibility audit
npm install -g @lhci/cli
lhci autorun --collect.url=http://localhost:4200

# axe-core testing
npm install --save-dev @axe-core/playwright
```

```typescript
// E2E accessibility tests
import { test } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('Accessibility', () => {
  test('should not have any automatically detectable accessibility issues', async ({ page }) => {
    await page.goto('/courses');

    const accessibilityScanResults = await new AxeBuilder({ page }).analyze();

    expect(accessibilityScanResults.violations).toEqual([]);
  });
});
```

### Manual Testing

**Keyboard Navigation**:
- [ ] Tab through all interactive elements
- [ ] Shift+Tab works in reverse
- [ ] Enter activates buttons/links
- [ ] Space activates buttons
- [ ] Arrow keys work in menus/tabs
- [ ] Escape closes modals/dropdowns

**Screen Reader Testing**:
- [ ] Test with NVDA (Windows)
- [ ] Test with JAWS (Windows)
- [ ] Test with VoiceOver (Mac/iOS)
- [ ] Test with TalkBack (Android)

## Quick Accessibility Checklist

Before deploying, verify:

### Color & Contrast
- [ ] Text contrast ≥ 4.5:1
- [ ] Large text contrast ≥ 3:1
- [ ] UI component contrast ≥ 3:1
- [ ] Color not sole indicator

### Keyboard
- [ ] All features keyboard accessible
- [ ] Logical tab order
- [ ] Visible focus indicators
- [ ] No keyboard traps

### Forms
- [ ] All inputs have labels
- [ ] Required fields indicated
- [ ] Errors clearly identified
- [ ] Instructions provided

### Screen Readers
- [ ] All images have alt text
- [ ] Headings in logical order
- [ ] Proper ARIA roles/labels
- [ ] Dynamic content announced

### Structure
- [ ] Semantic HTML used
- [ ] Landmarks defined
- [ ] Lists properly marked up
- [ ] Tables have headers

---

**Last Updated**: 2025-11-01
**WCAG Version**: 2.1 Level AA
**Related**: aria-patterns.md, ../components/
