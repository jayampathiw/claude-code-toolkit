---
name: compileforge-design-system
description: |
  Academic Purple design system with complete color palette (50-950 shades), responsive
  typography, spacing scale, and WCAG 2.1 AA accessibility compliance. Use when creating
  UI components, styling pages, or ensuring consistent branding. Provides design tokens,
  Material theme integration, accessibility patterns, responsive breakpoints, and Atomic
  Design component patterns. Triggers on: "design system", "colors", "theme", "styling",
  "accessibility", "responsive design".
---

# CompileForge Design System Skill

## Purpose

Comprehensive design system providing Academic Purple branding, consistent UI patterns, WCAG 2.1 AA accessibility compliance, and responsive design foundations for all CompileForge interfaces.

## When to Use

This Skill activates when:
- Creating new UI components
- Styling pages or features
- User mentions: "design system", "colors", "theme", "Academic Purple"
- Need accessible UI patterns
- Implementing responsive layouts
- Creating reusable components
- Ensuring brand consistency
- Checking WCAG compliance

## Prerequisites

- Understanding of CSS/SCSS and design tokens
- Knowledge of WCAG accessibility standards
- Familiarity with Angular Material
- Access to CompileForge frontend codebase
- Understanding of responsive design principles

---

## Quick Reference

### Academic Purple Palette (Condensed)

| Shade | Hex | Use Case | Contrast |
|-------|-----|----------|----------|
| **50-400** | `#f5f3ff - #a78bfa` | Backgrounds, disabled states | ❌ Not for text |
| **500** | `#8b5cf6` | **PRIMARY BRAND** - Buttons, links | ⚠️ With white text |
| **600-700** | `#7c3aed - #6d28d9` | Text, hover states | ✅ AA compliant |
| **800-950** | `#5b21b6 - #2e1065` | Dark text, maximum contrast | ✅ AAA compliant |

**CSS Variables**: `var(--color-primary-50)` through `var(--color-primary-950)`

**Full Details**: See [tokens/colors.md](tokens/colors.md)

### Typography Scale (Condensed)

| Size | Variable | Range | Use |
|------|----------|-------|-----|
| **xs-sm** | `--font-size-xs/sm` | 12-16px | Labels, captions |
| **base** | `--font-size-base` | 16-18px | Body text |
| **xl-2xl** | `--font-size-xl/2xl` | 20-30px | H4, H3 |
| **3xl-4xl** | `--font-size-3xl/4xl` | 30-48px | H2, H1 |

**Fluid Scaling**: All sizes scale responsively using `clamp()`

**Full Details**: See [tokens/typography.md](tokens/typography.md)

### Spacing Scale (Condensed)

| Token | Pixels | Common Use |
|-------|--------|------------|
| `--spacing-1-2` | 4-8px | Icon gaps, tight spacing |
| `--spacing-3-4` | 12-16px | Default component spacing |
| `--spacing-6-8` | 24-32px | Section padding |
| `--spacing-12-16` | 48-64px | Hero sections |

**Full Details**: See [tokens/spacing.md](tokens/spacing.md)

---

## Core Patterns

### Pattern 1: Using Academic Purple Colors

**When**: All color decisions

**Quick Start**:
```scss
// Backgrounds
background: var(--color-primary-50);  // Light surface

// Text on white (must be AA compliant)
color: var(--color-primary-700);  // 7.0:1 contrast - AAA

// Primary buttons
background: var(--color-primary-500);
color: white;  // 5.1:1 - AA compliant

// Hover states
&:hover {
  background: var(--color-primary-600);
}
```

**Decision**: Which shade?
- **Backgrounds**: 50-200 (light shades)
- **Primary elements**: 500 (brand color)
- **Text on white**: 600-950 (high contrast)
- **Hover/active**: One shade darker

**Full Reference**: [tokens/colors.md](tokens/colors.md) - Complete palette, Material integration, semantic colors

---

### Pattern 2: Responsive Typography

**When**: All text content

**Quick Start**:
```scss
// Headings
h1 { font-size: var(--font-size-4xl); }  // 36-48px fluid
h2 { font-size: var(--font-size-3xl); }  // 30-36px fluid
h3 { font-size: var(--font-size-2xl); }  // 24-30px fluid

// Body
p { font-size: var(--font-size-base); }  // 16-18px fluid
```

**Decision**: Which size?
- **Page titles**: 4xl (H1)
- **Section titles**: 3xl (H2)
- **Card/component titles**: 2xl-xl (H3-H4)
- **Body text**: base (default)
- **Secondary text**: sm
- **Labels**: xs

**Full Reference**: [tokens/typography.md](tokens/typography.md) - Complete scale, font families, line heights

---

### Pattern 3: Consistent Spacing

**When**: All margins, padding, gaps

**Quick Start**:
```scss
// Cards
.card {
  padding: var(--spacing-4);  // 16px
  gap: var(--spacing-3);  // 12px
}

// Sections
.section {
  padding: var(--spacing-8) var(--spacing-6);  // 32px 24px
}
```

**Decision**: How much spacing?
- **Tight** (1-2): Icon + text, badges
- **Compact** (2-3): List items, form fields
- **Default** (4-6): Cards, sections
- **Generous** (8-16): Hero sections

**Full Reference**: [tokens/spacing.md](tokens/spacing.md) - Complete scale, component patterns, responsive adjustments

---

### Pattern 4: WCAG 2.1 AA Accessibility

**When**: All UI components

**Quick Checklist**:
- [ ] Text contrast ≥ 4.5:1 (use purple-700+ on white)
- [ ] Focus indicators visible (2px outline)
- [ ] All inputs have labels (with `for` attribute)
- [ ] Keyboard navigation works (Tab, Enter, Escape)
- [ ] Screen reader support (alt text, ARIA labels)
- [ ] Touch targets ≥ 44x44px

**Quick Fix - Contrast**:
```scss
// ❌ WRONG
color: var(--color-primary-400);  // 2.5:1 - FAIL

// ✅ CORRECT
color: var(--color-primary-700);  // 7.0:1 - AAA
```

**Quick Fix - Focus**:
```scss
button:focus-visible {
  outline: 2px solid var(--color-primary-500);
  outline-offset: 2px;
}
```

**Full Reference**:
- [accessibility/wcag-checklist.md](accessibility/wcag-checklist.md) - Complete WCAG 2.1 AA checklist
- See also: ARIA patterns, keyboard navigation, form accessibility

---

### Pattern 5: Responsive Breakpoints

**When**: All layouts

**Breakpoints**:
```scss
$breakpoints: (
  xs: 0px,       // Mobile portrait
  sm: 640px,     // Mobile landscape
  md: 768px,     // Tablet
  lg: 1024px,    // Desktop
  xl: 1280px,    // Large desktop
);
```

**Quick Start**:
```scss
.grid {
  grid-template-columns: 1fr;  // Mobile: 1 column

  @media (min-width: 768px) {
    grid-template-columns: repeat(2, 1fr);  // Tablet: 2
  }

  @media (min-width: 1024px) {
    grid-template-columns: repeat(3, 1fr);  // Desktop: 3
  }
}
```

**Mobile-First Approach**: Always start with mobile styles, enhance for larger screens

---

### Pattern 6: Component Patterns (Atomic Design)

**When**: Building reusable UI

**Hierarchy**:
- **Atoms**: Button, Input, Icon (basic elements)
- **Molecules**: Form Field, Card Header (combined atoms)
- **Organisms**: Course Card, Enrollment Form (complete components)

**Example - Button Atom**:
```typescript
@Component({
  selector: 'app-button',
  template: `
    <button [type]="type()" [disabled]="disabled()">
      <ng-content></ng-content>
    </button>
  `,
  styles: [`
    button {
      padding: var(--spacing-2) var(--spacing-4);
      background: var(--color-primary-500);
      color: white;
      border-radius: var(--border-radius-md);
      min-height: 44px;

      &:hover:not(:disabled) {
        background: var(--color-primary-600);
      }
    }
  `]
})
export class ButtonComponent {
  type = input<'button' | 'submit'>('button');
  disabled = input(false);
}
```

**Full Reference**: [components/component-patterns.md](components/component-patterns.md) - Buttons, cards, forms, complete examples

---

## Decision Trees

### Which Purple Shade?

```
What's the context?
├─ Light background/surface → 50-200
├─ Primary brand element → 500
├─ Text on white background → 700-950 (AA/AAA)
├─ Hover state → One shade darker
└─ Maximum contrast → 950
```

### Which Typography Size?

```
What type of content?
├─ Page title → 4xl (H1)
├─ Section title → 3xl (H2)
├─ Subsection → 2xl (H3)
├─ Component title → xl (H4)
├─ Body text → base
└─ Labels/captions → sm or xs
```

### How Much Spacing?

```
What's the relationship?
├─ Same element (icon + text) → 1-2 (4-8px)
├─ Related items (list, form) → 2-3 (8-12px)
├─ Component padding → 4-6 (16-24px)
├─ Between sections → 8-12 (32-48px)
└─ Hero sections → 16-24 (64-96px)
```

---

## Validation Checklist

After creating UI, verify:

### Color & Accessibility ✅
- [ ] Text contrast ≥ 4.5:1 for normal text
- [ ] Text contrast ≥ 3:1 for large text (≥18px)
- [ ] Focus indicators visible (2px outline, 3:1 contrast)
- [ ] Color not sole indicator of meaning

### Typography ✅
- [ ] Font size ≥ 16px for body text
- [ ] Heading hierarchy correct (H1 → H2 → H3, no skipping)
- [ ] Line height 1.5+ for readability
- [ ] Using design tokens (not hardcoded px)

### Spacing ✅
- [ ] Touch targets ≥ 44x44px on mobile
- [ ] Using spacing scale (not magic numbers)
- [ ] Consistent spacing throughout
- [ ] Responsive adjustments for mobile

### Accessibility ✅
- [ ] All images have alt text
- [ ] Forms have proper labels
- [ ] Keyboard navigation works
- [ ] Screen reader support (ARIA when needed)

**Complete Checklist**: [accessibility/wcag-checklist.md](accessibility/wcag-checklist.md)

---

## Common Issues & Solutions

### Issue 1: "Purple looks washed out"

**Problem**: Using light purple (300-400) for primary elements

**Solution**:
```scss
// ❌ Wrong
.button { background: var(--color-primary-400); }

// ✅ Correct
.button { background: var(--color-primary-500); }
```

---

### Issue 2: "Text hard to read"

**Problem**: Insufficient contrast

**Solution**:
```scss
// ❌ Wrong: 3.9:1 contrast - FAIL
.text { color: var(--color-primary-500); }

// ✅ Correct: 7.0:1 contrast - AAA
.text { color: var(--color-primary-700); }
```

---

### Issue 3: "Inconsistent spacing"

**Problem**: Using random pixel values

**Solution**:
```scss
// ❌ Wrong
.card { padding: 18px; margin-bottom: 22px; }

// ✅ Correct
.card {
  padding: var(--spacing-4);
  margin-bottom: var(--spacing-6);
}
```

---

### Issue 4: "Component not accessible"

**Problem**: Missing ARIA labels and keyboard support

**Solution**:
```html
<!-- ❌ Wrong -->
<div (click)="open()">Menu</div>

<!-- ✅ Correct -->
<button
  type="button"
  aria-label="Open navigation menu"
  [attr.aria-expanded]="isOpen()"
  (click)="open()">
  Menu
</button>
```

---

## Integration with Other Skills

### With compileforge-code-generation (Skill 3)
- Generated components use design tokens
- All code follows Academic Purple palette
- Components are accessible by default

### With angular-modern-features (Skill 6)
- Signals for reactive theme switching
- Control flow (@if/@for) with design patterns
- Material integration with Academic Purple

### With nx-monorepo-compliance (Skill 2)
- Design tokens in `libs/shared/styles/`
- Reusable components in `libs/shared/ui-components/`
- Use `@compileforge/*` imports

---

## Tips & Best Practices

### Colors
✅ Use purple-500 for primary brand elements
✅ Use purple-700+ for text on light backgrounds
✅ Test all contrast ratios
❌ Don't use purple-300/400 for buttons
❌ Don't assume contrast without testing

### Typography
✅ Fluid typography with clamp()
✅ Clear heading hierarchy
✅ Line height 1.5+ for body text
❌ Don't skip heading levels
❌ Don't use tiny fonts (<16px for body)

### Spacing
✅ Use spacing scale consistently
✅ Touch targets ≥ 44x44px
✅ Adequate whitespace
❌ Don't use random pixel values
❌ Don't cram layouts

### Accessibility
✅ All images have alt text
✅ Forms have labels
✅ Keyboard navigation works
❌ Don't remove focus outlines
❌ Don't rely on color alone

---

## Additional Resources

### Design Tokens
- [Complete Color Palette](tokens/colors.md) - All shades, Material integration, semantic colors
- [Typography System](tokens/typography.md) - Font sizes, weights, line heights, examples
- [Spacing Scale](tokens/spacing.md) - All spacing tokens, component patterns, responsive

### Accessibility
- [WCAG 2.1 AA Checklist](accessibility/wcag-checklist.md) - Complete compliance guide
- [WCAG Guidelines](https://www.w3.org/WAI/WCAG21/quickref/) - Official spec

### Components
- [Component Patterns](components/component-patterns.md) - Buttons, cards, forms, complete examples
- [Material Theme](../../apps/frontend/src/styles/theme.scss) - Theme configuration

### Research
- [Design System Research](../../docs/skills-research-results/02-compileforge-design-system-results.md) - Original research

---

**Skill Version**: 1.1
**Last Updated**: 2025-11-01
**Maintained By**: CompileForge Team
**Related Skills**: compileforge-code-generation, angular-modern-features, nx-monorepo-compliance
