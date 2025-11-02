---
name: angular-material-styling
description: |
  Angular Material 18 theming and customization for CompileForge. Configure Academic
  Purple theme, customize components (buttons, cards, forms), implement M3 design tokens,
  and create dark mode support. Integrates with compileforge-design-system for consistent
  branding. Use when styling Material components, creating custom themes, or ensuring
  Material integration with Academic Purple. Triggers on: "Material theme", "customize
  Material", "Material styling", "theme configuration".
---

# Angular Material Styling Skill

## Purpose

Configure Angular Material 18 theme with Academic Purple branding, customize Material components, and ensure seamless integration with CompileForge design system while maintaining M3 design principles and accessibility.

## When to Use

This Skill activates when:
- Configuring Material theme for the first time
- Customizing Material components (buttons, cards, forms)
- Creating dark mode theme
- User mentions: "Material theme", "customize Material", "Material styling"
- Integrating Material with Academic Purple
- Troubleshooting Material component styling

## Prerequisites

- Angular Material 18+ installed
- Understanding of Sass/SCSS
- Familiarity with Material Design 3 (M3)
- Access to CompileForge frontend codebase

---

## Quick Reference

### Theme Configuration

| Component | Configuration | File |
|-----------|---------------|------|
| **Main Theme** | Academic Purple palette + M3 | `styles/theme.scss` |
| **Typography** | Inter font + custom levels | `styles/_typography.scss` |
| **Density** | 0 (default), -1 (compact) | Theme config |
| **Dark Mode** | Optional dark theme | `styles/theme-dark.scss` |

**Full Details**: [theme/material-configuration.md](theme/material-configuration.md)

### Component Customization

| Component | Customization | Example |
|-----------|---------------|---------|
| **Buttons** | Border radius, padding, colors | `.mat-mdc-button` |
| **Cards** | Elevation, spacing, borders | `.mat-mdc-card` |
| **Form Fields** | Rounded, dense, error states | `.mat-mdc-form-field` |
| **Tables** | Sticky headers, row hover | `.mat-mdc-table` |

**Full Details**: [components/material-customization.md](components/material-customization.md)

### Academic Purple Integration

```scss
$academic-purple-palette: (
  500: #8b5cf6,  // Primary
  contrast: (500: white)
);

$compileforge-primary: mat.define-palette($academic-purple-palette, 500);
$compileforge-theme: mat.define-light-theme((
  color: (primary: $compileforge-primary)
));

@include mat.all-component-themes($compileforge-theme);
```

---

## Core Patterns

### Pattern 1: Theme Configuration

**When**: Setting up Material theme

**Quick Setup**:
```scss
// styles/theme.scss
@use '@angular/material' as mat;

@include mat.core();

$academic-purple: (
  50: #f5f3ff, 100: #ede9fe, 200: #ddd6fe,
  300: #c4b5fd, 400: #a78bfa, 500: #8b5cf6,
  600: #7c3aed, 700: #6d28d9, 800: #5b21b6,
  900: #4c1d95, 950: #2e1065,
  contrast: (
    50-400: rgba(black, 0.87),
    500-950: white,
  )
);

$primary: mat.define-palette($academic-purple, 500);
$theme: mat.define-light-theme((
  color: (primary: $primary),
  typography: mat.define-typography-config($font-family: 'Inter, sans-serif'),
  density: 0
));

@include mat.all-component-themes($theme);
```

**Key Points**:
- ✅ Academic Purple as primary color
- ✅ Inter font family
- ✅ Default density (0)
- ✅ All components themed

**Full Details**: [theme/material-configuration.md](theme/material-configuration.md)

---

### Pattern 2: Component Customization

**When**: Styling Material components

**Button Example**:
```scss
.mat-mdc-button {
  border-radius: 8px;
  text-transform: none;
  font-weight: 500;
  padding: 8px 24px;
  min-height: 44px;  // Accessibility
}

.mat-mdc-raised-button.mat-primary {
  background: var(--color-primary-500);

  &:hover {
    background: var(--color-primary-600);
  }
}
```

**Card Example**:
```scss
.mat-mdc-card {
  border-radius: 12px;
  padding: var(--spacing-4);
  box-shadow: 0 2px 8px rgba(139, 92, 246, 0.1);
}
```

**Full Details**: [components/material-customization.md](components/material-customization.md)

---

### Pattern 3: Typography Integration

**When**: Configuring text styles

**Setup**:
```scss
$typography: mat.define-typography-config(
  $font-family: 'Inter, sans-serif',
  $headline-1: mat.define-typography-level(3rem, 1.2, 700),
  $headline-2: mat.define-typography-level(2.25rem, 1.3, 600),
  $body-1: mat.define-typography-level(1rem, 1.5, 400),
  $button: mat.define-typography-level(0.875rem, 1.5, 500),
);

$theme: mat.define-light-theme((
  typography: $typography
));
```

**Usage**:
```html
<h1 class="mat-headline-1">Page Title</h1>
<p class="mat-body-1">Body text</p>
<button mat-button class="mat-button">Action</button>
```

---

### Pattern 4: Dark Mode (Optional)

**When**: Adding dark theme support

**Setup**:
```scss
// Light theme (default)
$light-theme: mat.define-light-theme(...);
@include mat.all-component-themes($light-theme);

// Dark theme
.dark-mode {
  $dark-theme: mat.define-dark-theme(...);
  @include mat.all-component-colors($dark-theme);
}
```

**Toggle**:
```typescript
@Component({
  host: {
    '[class.dark-mode]': 'isDarkMode()'
  }
})
export class AppComponent {
  isDarkMode = signal(false);

  toggleTheme() {
    this.isDarkMode.update(v => !v);
  }
}
```

**Full Details**: [theme/custom-themes.md](theme/custom-themes.md)

---

### Pattern 5: Density Customization

**When**: Creating compact/comfortable variants

**Setup**:
```scss
// Default density
$theme: mat.define-light-theme((density: 0));

// Compact density
.compact {
  $compact-theme: mat.define-light-theme((density: -1));
  @include mat.all-component-densities($compact-theme);
}

// Maximum compact
.very-compact {
  $very-compact-theme: mat.define-light-theme((density: -2));
  @include mat.all-component-densities($very-compact-theme);
}
```

**Usage**:
```html
<div class="compact">
  <mat-form-field>...</mat-form-field>
</div>
```

---

## Decision Trees

### Which Theme Config to Use?

```
Use case?
├─ Standard app → Default theme (density: 0)
├─ Data-heavy app → Compact theme (density: -1)
├─ Mobile-first → Comfortable (density: 0, larger touch targets)
└─ Dark mode needed → Create dark theme variant
```

### How to Customize Component?

```
Customization scope?
├─ Global (all instances) → Customize in theme.scss
├─ Component-specific → Create component .scss file
├─ One-off instance → Use inline styles or class
└─ Variant (e.g., success button) → Create custom class
```

---

## Validation Checklist

After Material configuration:

### Theme Setup
- [ ] Academic Purple primary color configured
- [ ] Inter font family applied
- [ ] Density set appropriately
- [ ] All components themed
- [ ] CSS variables accessible

### Component Styling
- [ ] Buttons have min-height 44px
- [ ] Cards use design system spacing
- [ ] Form fields accessible
- [ ] Color contrast meets WCAG AA

### Integration
- [ ] Works with design system tokens
- [ ] No style conflicts
- [ ] Build compiles successfully
- [ ] No console warnings

---

## Common Issues & Solutions

### Issue 1: "Material styles not applying"

**Problem**: Theme not included

**Solution**:
```scss
// angular.json - Add to styles array
"styles": [
  "src/styles/theme.scss",  // Add this
  "src/styles.scss"
]
```

---

### Issue 2: "Colors don't match design system"

**Problem**: Not using CSS variables

**Solution**:
```scss
// Generate CSS variables from theme
:root {
  --mat-primary: #{mat.get-color-from-palette($primary, 500)};
}

// Use in components
.custom {
  background: var(--mat-primary);
}
```

---

### Issue 3: "Buttons too small on mobile"

**Problem**: Default density too compact

**Solution**:
```scss
// Increase touch targets
.mat-mdc-button {
  min-height: 44px;  // iOS minimum
  padding: 12px 24px;

  @media (max-width: 767px) {
    padding: 14px 28px;
  }
}
```

---

## Integration with Other Skills

### With compileforge-design-system (Skill 7)
- Material theme uses Academic Purple palette
- Components use design system tokens
- Accessibility standards aligned

### With compileforge-code-generation (Skill 3)
- Generated components use Material imports
- Proper Material patterns in templates

### With angular-modern-features (Skill 6)
- Material components work with signals
- Compatible with @if/@for control flow

---

## Tips & Best Practices

### Theme Configuration
✅ Use Academic Purple (#8b5cf6) as primary
✅ Configure typography with Inter font
✅ Set appropriate density for use case
✅ Generate CSS variables for reuse
❌ Don't hardcode Material colors
❌ Don't skip typography config

### Component Customization
✅ Customize globally in theme.scss
✅ Maintain WCAG AA accessibility
✅ Use design system tokens
✅ Test on all screen sizes
❌ Don't override with !important
❌ Don't break Material's internal structure

### Integration
✅ Combine Material with design tokens
✅ Use both together harmoniously
✅ Maintain consistent spacing/colors
❌ Don't create style conflicts
❌ Don't duplicate definitions

---

## Additional Resources

### Configuration Guides
- [Material Configuration](theme/material-configuration.md) - Complete theme setup
- [Custom Themes](theme/custom-themes.md) - Dark mode, variants
- [Component Customization](components/material-customization.md) - All components

### Examples
- [Themed Components](examples/themed-components.md) - Complete examples

### External Resources
- [Material 18 Theming Guide](https://material.angular.io/guide/theming)
- [M3 Design System](https://m3.material.io/)
- [Academic Purple Research](../../docs/skills-research-results/03-angular-material-styling-results.md)

---

**Skill Version**: 1.0
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: compileforge-design-system, angular-modern-features, compileforge-code-generation
