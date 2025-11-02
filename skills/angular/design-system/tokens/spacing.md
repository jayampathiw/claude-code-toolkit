# Spacing System

## Complete Spacing Scale

Consistent spacing based on 4px base unit (0.25rem).

### Spacing Token Reference

| Token | Value (rem) | Pixels | Common Use Cases |
|-------|-------------|--------|------------------|
| `--spacing-0` | `0` | 0px | Reset spacing |
| `--spacing-px` | - | 1px | Hairline borders |
| `--spacing-0.5` | `0.125rem` | 2px | Very tight spacing |
| `--spacing-1` | `0.25rem` | 4px | Tight spacing, icon gaps |
| `--spacing-1.5` | `0.375rem` | 6px | Between tight and compact |
| `--spacing-2` | `0.5rem` | 8px | Small gaps, compact lists |
| `--spacing-2.5` | `0.625rem` | 10px | Form field padding |
| `--spacing-3` | `0.75rem` | 12px | Compact cards, buttons |
| `--spacing-3.5` | `0.875rem` | 14px | Between compact and default |
| `--spacing-4` | `1rem` | 16px | **BASE** - Default spacing |
| `--spacing-5` | `1.25rem` | 20px | Moderate spacing |
| `--spacing-6` | `1.5rem` | 24px | Comfortable cards |
| `--spacing-7` | `1.75rem` | 28px | Between comfortable and generous |
| `--spacing-8` | `2rem` | 32px | Section padding |
| `--spacing-9` | `2.25rem` | 36px | Between sections |
| `--spacing-10` | `2.5rem` | 40px | Feature blocks |
| `--spacing-12` | `3rem` | 48px | Large gaps |
| `--spacing-14` | `3.5rem` | 56px | Extra large gaps |
| `--spacing-16` | `4rem` | 64px | Hero sections |
| `--spacing-20` | `5rem` | 80px | Very generous spacing |
| `--spacing-24` | `6rem` | 96px | Maximum spacing |

### SCSS Implementation

```scss
// apps/frontend/src/styles/_design-tokens.scss

$spacing: (
  0: 0,
  px: 1px,
  0.5: 0.125rem,
  1: 0.25rem,
  1.5: 0.375rem,
  2: 0.5rem,
  2.5: 0.625rem,
  3: 0.75rem,
  3.5: 0.875rem,
  4: 1rem,        // BASE
  5: 1.25rem,
  6: 1.5rem,
  7: 1.75rem,
  8: 2rem,
  9: 2.25rem,
  10: 2.5rem,
  12: 3rem,
  14: 3.5rem,
  16: 4rem,
  20: 5rem,
  24: 6rem,
);

:root {
  @each $key, $value in $spacing {
    --spacing-#{$key}: #{$value};
  }
}
```

## Usage Patterns

### Tight Spacing (Within Elements)

**Use**: Icon + text, button padding, badge spacing

```scss
// Icon next to text
.icon-text {
  display: flex;
  align-items: center;
  gap: var(--spacing-1);  // 4px

  mat-icon {
    font-size: 16px;
  }
}

// Small badge
.badge {
  padding: var(--spacing-0.5) var(--spacing-2);  // 2px 8px
  font-size: var(--font-size-xs);
  border-radius: var(--border-radius-full);
}
```

### Compact Spacing (Related Items)

**Use**: List items, form fields, toolbar items

```scss
// Compact list
.course-list {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-2);  // 8px between items

  .course-item {
    padding: var(--spacing-2) var(--spacing-3);  // 8px 12px
  }
}

// Form group
.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-3);  // 12px between fields
}
```

### Default Spacing (Standard Layout)

**Use**: Cards, sections, content blocks

```scss
// Standard card
.card {
  padding: var(--spacing-4);  // 16px
  margin-bottom: var(--spacing-4);  // 16px between cards
  gap: var(--spacing-4);  // 16px between card elements
}

// Content section
.section {
  padding: var(--spacing-6) var(--spacing-4);  // 24px 16px
  margin-bottom: var(--spacing-8);  // 32px
}
```

### Comfortable Spacing (Major Sections)

**Use**: Feature blocks, page sections, containers

```scss
// Feature section
.feature {
  padding: var(--spacing-8) var(--spacing-6);  // 32px 24px
  gap: var(--spacing-6);  // 24px
}

// Page container
.container {
  padding: var(--spacing-8);  // 32px
  max-width: 1280px;
  margin: 0 auto;
}
```

### Generous Spacing (Hero/Landing)

**Use**: Hero sections, landing pages, major divisions

```scss
// Hero section
.hero {
  padding: var(--spacing-16) var(--spacing-8);  // 64px 32px
  gap: var(--spacing-12);  // 48px
}

// Page header
.page-header {
  padding-bottom: var(--spacing-12);  // 48px
  margin-bottom: var(--spacing-12);
  border-bottom: 1px solid var(--color-border);
}
```

## Component-Specific Patterns

### Buttons

```scss
.btn {
  // Standard button
  padding: var(--spacing-2) var(--spacing-4);  // 8px 16px
  gap: var(--spacing-2);  // Icon + text gap
  min-height: 44px;  // Touch target

  &.btn-sm {
    padding: var(--spacing-1.5) var(--spacing-3);  // 6px 12px
    min-height: 36px;
  }

  &.btn-lg {
    padding: var(--spacing-3) var(--spacing-6);  // 12px 24px
    min-height: 52px;
  }
}
```

### Form Fields

```scss
.form-field {
  margin-bottom: var(--spacing-4);  // 16px between fields

  label {
    display: block;
    margin-bottom: var(--spacing-2);  // 8px
  }

  input,
  textarea,
  select {
    padding: var(--spacing-2.5) var(--spacing-3);  // 10px 12px
    width: 100%;
  }

  .error-message {
    margin-top: var(--spacing-1);  // 4px
    font-size: var(--font-size-sm);
    color: var(--color-error-dark);
  }
}
```

### Cards

```scss
.card {
  // Compact card
  &.card-compact {
    padding: var(--spacing-3);  // 12px
    gap: var(--spacing-2);  // 8px
  }

  // Default card
  &.card-default {
    padding: var(--spacing-4);  // 16px
    gap: var(--spacing-3);  // 12px
  }

  // Comfortable card
  &.card-comfortable {
    padding: var(--spacing-6);  // 24px
    gap: var(--spacing-4);  // 16px
  }
}
```

### Navigation

```scss
.nav {
  // Horizontal nav
  &.nav-horizontal {
    display: flex;
    gap: var(--spacing-6);  // 24px between items
    padding: var(--spacing-4) 0;  // 16px vertical

    .nav-item {
      padding: var(--spacing-2) var(--spacing-3);  // 8px 12px
    }
  }

  // Vertical nav (sidebar)
  &.nav-vertical {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-1);  // 4px between items
    padding: var(--spacing-4);  // 16px

    .nav-item {
      padding: var(--spacing-2) var(--spacing-3);  // 8px 12px
    }
  }
}
```

### Grids

```scss
.grid {
  // Tight grid
  &.grid-tight {
    display: grid;
    gap: var(--spacing-2);  // 8px
  }

  // Default grid
  &.grid-default {
    display: grid;
    gap: var(--spacing-4);  // 16px
  }

  // Comfortable grid
  &.grid-comfortable {
    display: grid;
    gap: var(--spacing-6);  // 24px
  }

  // Responsive grid
  &.grid-responsive {
    display: grid;
    gap: var(--spacing-4);

    grid-template-columns: 1fr;  // Mobile: 1 column

    @media (min-width: 768px) {
      grid-template-columns: repeat(2, 1fr);  // Tablet: 2 columns
      gap: var(--spacing-6);
    }

    @media (min-width: 1024px) {
      grid-template-columns: repeat(3, 1fr);  // Desktop: 3 columns
      gap: var(--spacing-8);
    }
  }
}
```

## Responsive Spacing

### Mobile vs Desktop Adjustments

```scss
.section {
  // Mobile: Tighter spacing
  padding: var(--spacing-4);
  margin-bottom: var(--spacing-6);

  // Tablet: Moderate spacing
  @media (min-width: 768px) {
    padding: var(--spacing-6);
    margin-bottom: var(--spacing-8);
  }

  // Desktop: Generous spacing
  @media (min-width: 1024px) {
    padding: var(--spacing-8);
    margin-bottom: var(--spacing-12);
  }
}
```

### Container Padding

```scss
.container {
  // Mobile: Minimal padding (preserve screen space)
  padding: var(--spacing-4);

  // Tablet: Comfortable padding
  @media (min-width: 768px) {
    padding: var(--spacing-6);
  }

  // Desktop: Generous padding
  @media (min-width: 1024px) {
    padding: var(--spacing-8);
  }

  // Large desktop: Maximum padding
  @media (min-width: 1280px) {
    padding: var(--spacing-12);
  }
}
```

## Touch Targets

### Minimum Sizes (Accessibility)

```scss
// Interactive elements MUST be at least 44x44px (iOS guidelines)
.interactive {
  min-height: 44px;
  min-width: 44px;

  // Additional padding on mobile for better tap targets
  @media (max-width: 767px) {
    padding: var(--spacing-3);  // 12px minimum
  }
}

// Buttons
button,
.btn {
  min-height: 44px;
  padding: var(--spacing-2) var(--spacing-4);  // 8px 16px

  @media (max-width: 767px) {
    padding: var(--spacing-3) var(--spacing-5);  // 12px 20px
  }
}

// Links in text (need adequate spacing)
a {
  // Add extra padding for touch targets
  @media (max-width: 767px) {
    padding: var(--spacing-1) 0;  // Vertical padding
  }
}
```

## Spacing Decision Tree

```
What's the relationship between elements?

├─ Same component (icon + text, badge content)
│   └─ Use: 1-2 (4-8px)
│
├─ Related items (list items, form fields)
│   └─ Use: 2-3 (8-12px)
│
├─ Component padding (buttons, cards)
│   ├─ Compact → 2-3 (8-12px)
│   ├─ Default → 3-4 (12-16px)
│   └─ Comfortable → 4-6 (16-24px)
│
├─ Between components (cards, sections)
│   ├─ Close relationship → 4 (16px)
│   ├─ Moderate separation → 6-8 (24-32px)
│   └─ Clear separation → 12 (48px)
│
└─ Major sections (features, page regions)
    ├─ Section padding → 8-12 (32-48px)
    ├─ Hero sections → 16-20 (64-80px)
    └─ Maximum → 24 (96px)
```

## Common Mistakes

### Mistake 1: Magic Numbers

```scss
// ❌ WRONG - Random pixel values
.card {
  padding: 18px;
  margin-bottom: 22px;
  gap: 15px;
}

// ✅ CORRECT - Design tokens
.card {
  padding: var(--spacing-4);  // 16px
  margin-bottom: var(--spacing-6);  // 24px
  gap: var(--spacing-4);  // 16px
}
```

### Mistake 2: Inconsistent Spacing

```scss
// ❌ WRONG - Different spacing for similar elements
.card-1 {
  padding: 16px;
}

.card-2 {
  padding: 18px;
}

// ✅ CORRECT - Consistent spacing scale
.card {
  padding: var(--spacing-4);  // All cards same
}
```

### Mistake 3: Tiny Touch Targets

```scss
// ❌ WRONG - Too small for mobile
.icon-button {
  width: 24px;
  height: 24px;
  padding: 4px;
}

// ✅ CORRECT - Adequate touch target
.icon-button {
  min-width: 44px;
  min-height: 44px;
  padding: var(--spacing-2);  // 8px

  mat-icon {
    font-size: 24px;
  }
}
```

## Utility Classes

```scss
// Padding utilities
.p-0 { padding: var(--spacing-0); }
.p-1 { padding: var(--spacing-1); }
.p-2 { padding: var(--spacing-2); }
.p-3 { padding: var(--spacing-3); }
.p-4 { padding: var(--spacing-4); }
.p-6 { padding: var(--spacing-6); }
.p-8 { padding: var(--spacing-8); }

// Margin utilities
.m-0 { margin: var(--spacing-0); }
.m-1 { margin: var(--spacing-1); }
.m-2 { margin: var(--spacing-2); }
.m-3 { margin: var(--spacing-3); }
.m-4 { margin: var(--spacing-4); }
.m-6 { margin: var(--spacing-6); }
.m-8 { margin: var(--spacing-8); }

// Gap utilities (Flexbox/Grid)
.gap-0 { gap: var(--spacing-0); }
.gap-1 { gap: var(--spacing-1); }
.gap-2 { gap: var(--spacing-2); }
.gap-3 { gap: var(--spacing-3); }
.gap-4 { gap: var(--spacing-4); }
.gap-6 { gap: var(--spacing-6); }
.gap-8 { gap: var(--spacing-8); }
```

---

**Last Updated**: 2025-11-01
**Base Unit**: 4px (0.25rem)
**Related**: colors.md, typography.md
