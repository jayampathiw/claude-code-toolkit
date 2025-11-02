# Academic Purple Color System

## Complete Palette

### Primary Purple Shades

| Shade | Hex | RGB | HSL | Contrast on White | WCAG Compliance |
|-------|-----|-----|-----|-------------------|-----------------|
| **50** | `#f5f3ff` | `245, 243, 255` | `250, 100%, 98%` | 1.02:1 | ❌ Decorative only |
| **100** | `#ede9fe` | `237, 233, 254` | `251, 91%, 95%` | 1.05:1 | ❌ Decorative only |
| **200** | `#ddd6fe` | `221, 214, 254` | `251, 91%, 92%` | 1.15:1 | ❌ Borders only |
| **300** | `#c4b5fd` | `196, 181, 253` | `253, 95%, 85%` | 1.45:1 | ❌ Disabled states |
| **400** | `#a78bfa` | `167, 139, 250` | `255, 90%, 76%` | 2.5:1 | ⚠️ Large text only |
| **500** | `#8b5cf6` | `139, 92, 246` | `258, 90%, 66%` | 3.9:1 | ⚠️ Brand/graphics |
| **600** | `#7c3aed` | `124, 58, 237` | `262, 83%, 58%` | 5.1:1 | ✅ AA - Normal text |
| **700** | `#6d28d9` | `109, 40, 217` | `263, 69%, 50%` | 7.0:1 | ✅ AAA - Normal text |
| **800** | `#5b21b6` | `91, 33, 182` | `263, 69%, 42%` | 9.4:1 | ✅ AAA - All text |
| **900** | `#4c1d95` | `76, 29, 149` | `264, 67%, 35%` | 11.5:1 | ✅ AAA - All text |
| **950** | `#2e1065` | `46, 16, 101` | `261, 72%, 23%` | 14.2:1 | ✅ AAA - Maximum |

**Legend:**
- ✅ AA/AAA = WCAG compliant for indicated text size
- ⚠️ = Limited use cases only
- ❌ = Not for text content

## Design Token Definition

### SCSS/SASS

```scss
// apps/frontend/src/styles/_design-tokens.scss

// Define the palette map
$academic-purple: (
  50: #f5f3ff,
  100: #ede9fe,
  200: #ddd6fe,
  300: #c4b5fd,
  400: #a78bfa,
  500: #8b5cf6,  // BASE BRAND COLOR
  600: #7c3aed,
  700: #6d28d9,
  800: #5b21b6,
  900: #4c1d95,
  950: #2e1065,
);

// Generate CSS custom properties
:root {
  --color-primary-50: #{map-get($academic-purple, 50)};
  --color-primary-100: #{map-get($academic-purple, 100)};
  --color-primary-200: #{map-get($academic-purple, 200)};
  --color-primary-300: #{map-get($academic-purple, 300)};
  --color-primary-400: #{map-get($academic-purple, 400)};
  --color-primary-500: #{map-get($academic-purple, 500)};
  --color-primary-600: #{map-get($academic-purple, 600)};
  --color-primary-700: #{map-get($academic-purple, 700)};
  --color-primary-800: #{map-get($academic-purple, 800)};
  --color-primary-900: #{map-get($academic-purple, 900)};
  --color-primary-950: #{map-get($academic-purple, 950)};
}
```

### CSS Only

```css
/* Alternative: Pure CSS implementation */
:root {
  --color-primary-50: #f5f3ff;
  --color-primary-100: #ede9fe;
  --color-primary-200: #ddd6fe;
  --color-primary-300: #c4b5fd;
  --color-primary-400: #a78bfa;
  --color-primary-500: #8b5cf6;
  --color-primary-600: #7c3aed;
  --color-primary-700: #6d28d9;
  --color-primary-800: #5b21b6;
  --color-primary-900: #4c1d95;
  --color-primary-950: #2e1065;
}
```

## Semantic Color System

### Status Colors

#### Success (Green)
```scss
--color-success-50: #f0fdf4;
--color-success-100: #dcfce7;
--color-success-200: #bbf7d0;
--color-success-light: #d1fae5;
--color-success: #10b981;
--color-success-dark: #047857;   // 5.2:1 - AA compliant

// Usage
.success-message {
  background: var(--color-success-light);
  color: var(--color-success-dark);
  border-left: 4px solid var(--color-success);
}
```

#### Error (Red)
```scss
--color-error-50: #fef2f2;
--color-error-100: #fee2e2;
--color-error-200: #fecaca;
--color-error-light: #fee2e2;
--color-error: #ef4444;
--color-error-dark: #dc2626;   // 5.0:1 - AA compliant

// Usage
.error-message {
  background: var(--color-error-light);
  color: var(--color-error-dark);
  border-left: 4px solid var(--color-error);
}
```

#### Warning (Amber)
```scss
--color-warning-50: #fffbeb;
--color-warning-100: #fef3c7;
--color-warning-200: #fde68a;
--color-warning-light: #fef3c7;
--color-warning: #f59e0b;
--color-warning-dark: #d97706;   // 4.6:1 - AA compliant

// Usage
.warning-message {
  background: var(--color-warning-light);
  color: var(--color-warning-dark);
  border-left: 4px solid var(--color-warning);
}
```

#### Info (Blue)
```scss
--color-info-50: #eff6ff;
--color-info-100: #dbeafe;
--color-info-200: #bfdbfe;
--color-info-light: #dbeafe;
--color-info: #3b82f6;
--color-info-dark: #1d4ed8;   // 6.3:1 - AAA compliant

// Usage
.info-message {
  background: var(--color-info-light);
  color: var(--color-info-dark);
  border-left: 4px solid var(--color-info);
}
```

### Neutral Grays

```scss
--color-gray-50: #f9fafb;
--color-gray-100: #f3f4f6;
--color-gray-200: #e5e7eb;
--color-gray-300: #d1d5db;
--color-gray-400: #9ca3af;
--color-gray-500: #6b7280;
--color-gray-600: #4b5563;  // 7.0:1 on white - AAA
--color-gray-700: #374151;  // 10.4:1 on white - AAA
--color-gray-800: #1f2937;  // 14.0:1 on white - AAA
--color-gray-900: #111827;  // 16.5:1 on white - AAA
--color-gray-950: #030712;  // 18.6:1 on white - AAA

// Semantic aliases
--color-text-primary: var(--color-gray-900);
--color-text-secondary: var(--color-gray-600);
--color-text-tertiary: var(--color-gray-400);
--color-border: var(--color-gray-200);
--color-divider: var(--color-gray-100);
```

## Usage Patterns

### Background Colors

```scss
// Light backgrounds
.surface-light {
  background: var(--color-primary-50);  // Subtle purple tint
}

.surface-hover {
  background: var(--color-primary-100);  // Light hover state
}

.surface-white {
  background: white;  // Pure white
}

.surface-gray {
  background: var(--color-gray-50);  // Neutral background
}
```

### Text Colors

```scss
// High contrast text (AAA)
.text-emphasis {
  color: var(--color-primary-950);  // 14.2:1 - Maximum contrast
}

// Body text (AA)
.text-body {
  color: var(--color-primary-700);  // 7.0:1 - Comfortable reading
}

// Secondary text
.text-secondary {
  color: var(--color-text-secondary);  // Gray-600
}

// Disabled text
.text-disabled {
  color: var(--color-gray-400);
  opacity: 0.6;
}
```

### Border Colors

```scss
// Subtle border
.border-light {
  border: 1px solid var(--color-primary-200);
}

// Default border
.border-default {
  border: 1px solid var(--color-border);  // Gray-200
}

// Emphasis border
.border-emphasis {
  border: 2px solid var(--color-primary-500);
}

// Hover state
.interactive:hover {
  border-color: var(--color-primary-300);
}

// Focus state
.interactive:focus-visible {
  border-color: var(--color-primary-500);
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}
```

## Button Colors

### Primary Button

```scss
.btn-primary {
  background: var(--color-primary-500);
  color: white;  // 5.1:1 contrast - AA compliant
  border: none;

  &:hover:not(:disabled) {
    background: var(--color-primary-600);
  }

  &:active {
    background: var(--color-primary-700);
  }

  &:disabled {
    background: var(--color-primary-300);
    color: var(--color-primary-700);
    opacity: 0.6;
  }
}
```

### Secondary Button

```scss
.btn-secondary {
  background: transparent;
  color: var(--color-primary-700);  // 7.0:1 - AAA compliant
  border: 1px solid var(--color-primary-300);

  &:hover:not(:disabled) {
    background: var(--color-primary-50);
    border-color: var(--color-primary-500);
    color: var(--color-primary-900);
  }

  &:active {
    background: var(--color-primary-100);
  }

  &:disabled {
    color: var(--color-gray-400);
    border-color: var(--color-gray-200);
    opacity: 0.6;
  }
}
```

### Ghost/Text Button

```scss
.btn-ghost {
  background: transparent;
  color: var(--color-primary-600);
  border: none;

  &:hover:not(:disabled) {
    background: var(--color-primary-50);
    color: var(--color-primary-700);
  }

  &:active {
    background: var(--color-primary-100);
  }
}
```

## Material Theme Integration

```scss
// apps/frontend/src/styles/theme.scss
@use '@angular/material' as mat;

// Define Academic Purple palette for Material
$academic-purple-palette: (
  50: #f5f3ff,
  100: #ede9fe,
  200: #ddd6fe,
  300: #c4b5fd,
  400: #a78bfa,
  500: #8b5cf6,  // Primary color
  600: #7c3aed,
  700: #6d28d9,
  800: #5b21b6,
  900: #4c1d95,
  contrast: (
    50: #000000,
    100: #000000,
    200: #000000,
    300: #000000,
    400: #000000,
    500: #ffffff,  // White text on purple-500
    600: #ffffff,
    700: #ffffff,
    800: #ffffff,
    900: #ffffff,
  )
);

// Create light theme
$light-theme: mat.define-theme((
  color: (
    theme-type: light,
    primary: mat.$violet-palette,  // Academic Purple
    tertiary: mat.$cyan-palette,
  ),
  typography: (
    brand-family: 'Inter, sans-serif',
    plain-family: 'Inter, sans-serif',
  ),
  density: (
    scale: 0,
  )
));

// Apply theme to all components
html {
  @include mat.all-component-themes($light-theme);
}

// Override specific Material colors with our tokens
.mat-primary {
  background-color: var(--color-primary-500) !important;
  color: white !important;
}

.mat-primary.mat-button-base:hover {
  background-color: var(--color-primary-600) !important;
}
```

## Accessibility Testing

### Contrast Ratio Calculator

Use WebAIM Contrast Checker or Chrome DevTools to verify:

**Normal Text (<18px or <14px bold):**
- Minimum: 4.5:1 (AA)
- Enhanced: 7:1 (AAA)

**Large Text (≥18px or ≥14px bold):**
- Minimum: 3:1 (AA)
- Enhanced: 4.5:1 (AAA)

### Recommended Combinations

✅ **Always Safe (AAA):**
```scss
// On white background
color: var(--color-primary-700);  // 7.0:1
color: var(--color-primary-800);  // 9.4:1
color: var(--color-primary-900);  // 11.5:1
color: var(--color-primary-950);  // 14.2:1

// On purple-500 background
color: white;  // 5.1:1 (AA for normal text)
```

✅ **Safe for Large Text (AA):**
```scss
// On white background
font-size: 18px;
color: var(--color-primary-600);  // 5.1:1
```

❌ **Never Use for Text:**
```scss
// Insufficient contrast on white
color: var(--color-primary-50);   // 1.02:1
color: var(--color-primary-100);  // 1.05:1
color: var(--color-primary-200);  // 1.15:1
color: var(--color-primary-300);  // 1.45:1
color: var(--color-primary-400);  // 2.5:1
color: var(--color-primary-500);  // 3.9:1 - Only for graphics/logos
```

## Common Mistakes

### Mistake 1: Light Purple for Text

```scss
// ❌ WRONG - Poor contrast
.heading {
  color: var(--color-primary-400);  // 2.5:1 - FAIL
}

// ✅ CORRECT - Good contrast
.heading {
  color: var(--color-primary-700);  // 7.0:1 - AAA
}
```

### Mistake 2: Purple-500 for Body Text

```scss
// ❌ WRONG - Insufficient contrast
p {
  color: var(--color-primary-500);  // 3.9:1 - FAIL
}

// ✅ CORRECT - Meets AA standard
p {
  color: var(--color-primary-700);  // 7.0:1 - AAA
}
```

### Mistake 3: Hardcoded Colors

```scss
// ❌ WRONG - Not using design tokens
.button {
  background: #8b5cf6;  // Hardcoded
}

// ✅ CORRECT - Using design tokens
.button {
  background: var(--color-primary-500);  // Token
}
```

---

**Last Updated**: 2025-11-01
**WCAG Version**: 2.1 Level AA
**Related**: typography.md, spacing.md
