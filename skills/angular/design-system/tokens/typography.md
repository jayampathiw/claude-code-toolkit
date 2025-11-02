# Typography System

## Fluid Typography Scale

Responsive typography that scales smoothly between mobile and desktop using `clamp()`.

### Type Scale Definition

| Size | CSS Variable | Mobile | Desktop | Fluid Formula | Use Case |
|------|--------------|--------|---------|---------------|----------|
| **xs** | `--font-size-xs` | 12px | 14px | `clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem)` | Captions, labels |
| **sm** | `--font-size-sm` | 14px | 16px | `clamp(0.875rem, 0.8rem + 0.375vw, 1rem)` | Secondary text |
| **base** | `--font-size-base` | 16px | 18px | `clamp(1rem, 0.9rem + 0.5vw, 1.125rem)` | Body text |
| **lg** | `--font-size-lg` | 18px | 20px | `clamp(1.125rem, 1rem + 0.625vw, 1.25rem)` | Emphasis |
| **xl** | `--font-size-xl` | 20px | 24px | `clamp(1.25rem, 1.1rem + 0.75vw, 1.5rem)` | H4 headings |
| **2xl** | `--font-size-2xl` | 24px | 30px | `clamp(1.5rem, 1.3rem + 1vw, 1.875rem)` | H3 headings |
| **3xl** | `--font-size-3xl` | 30px | 36px | `clamp(1.875rem, 1.6rem + 1.375vw, 2.25rem)` | H2 headings |
| **4xl** | `--font-size-4xl` | 36px | 48px | `clamp(2.25rem, 1.9rem + 1.75vw, 3rem)` | H1 headings |

### SCSS Implementation

```scss
// apps/frontend/src/styles/_design-tokens.scss

$typography: (
  xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem),
  sm: clamp(0.875rem, 0.8rem + 0.375vw, 1rem),
  base: clamp(1rem, 0.9rem + 0.5vw, 1.125rem),
  lg: clamp(1.125rem, 1rem + 0.625vw, 1.25rem),
  xl: clamp(1.25rem, 1.1rem + 0.75vw, 1.5rem),
  2xl: clamp(1.5rem, 1.3rem + 1vw, 1.875rem),
  3xl: clamp(1.875rem, 1.6rem + 1.375vw, 2.25rem),
  4xl: clamp(2.25rem, 1.9rem + 1.75vw, 3rem),
);

:root {
  --font-size-xs: #{map-get($typography, xs)};
  --font-size-sm: #{map-get($typography, sm)};
  --font-size-base: #{map-get($typography, base)};
  --font-size-lg: #{map-get($typography, lg)};
  --font-size-xl: #{map-get($typography, xl)};
  --font-size-2xl: #{map-get($typography, '2xl')};
  --font-size-3xl: #{map-get($typography, '3xl')};
  --font-size-4xl: #{map-get($typography, '4xl')};
}
```

## Font Families

### Sans-Serif (Primary)

```scss
--font-family-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;

// Use for: All UI text, headings, body content
body {
  font-family: var(--font-family-sans);
}
```

**Inter Font Features:**
- Variable font with optical sizing
- Excellent readability at small sizes
- Professional academic appearance
- 9 weights (100-900)

### Monospace (Code)

```scss
--font-family-mono: 'Fira Code', 'SF Mono', Monaco, 'Cascadia Code', 'Courier New', monospace;

// Use for: Code blocks, technical content
code, pre, .code {
  font-family: var(--font-family-mono);
}
```

**Fira Code Features:**
- Programming ligatures
- Clear distinction between similar characters (0/O, 1/l/I)
- Optimized for code readability

## Heading Hierarchy

### H1: Page Title

```scss
h1, .h1 {
  font-size: var(--font-size-4xl);      // 36-48px fluid
  font-weight: 700;                      // Bold
  line-height: 1.25;                     // Tight for impact
  letter-spacing: -0.025em;              // Slight negative for large text
  margin-bottom: var(--spacing-6);       // 24px
  color: var(--color-primary-900);      // High contrast
}
```

**Usage:**
- One per page
- Main page title
- Hero headings

### H2: Section Title

```scss
h2, .h2 {
  font-size: var(--font-size-3xl);      // 30-36px fluid
  font-weight: 600;                      // Semibold
  line-height: 1.375;                    // Comfortable
  margin-bottom: var(--spacing-4);       // 16px
  color: var(--color-primary-800);      // Slightly lighter
}
```

**Usage:**
- Major sections
- Feature headings
- Content blocks

### H3: Subsection Title

```scss
h3, .h3 {
  font-size: var(--font-size-2xl);      // 24-30px fluid
  font-weight: 600;                      // Semibold
  line-height: 1.5;                      // Standard readability
  margin-bottom: var(--spacing-3);       // 12px
  color: var(--color-primary-700);
}
```

**Usage:**
- Subsections
- Card titles
- Component headings

### H4: Component Title

```scss
h4, .h4 {
  font-size: var(--font-size-xl);       // 20-24px fluid
  font-weight: 600;                      // Semibold
  line-height: 1.5;
  margin-bottom: var(--spacing-2);       // 8px
  color: var(--color-text-primary);
}
```

**Usage:**
- Small component titles
- List headings
- Sidebar titles

### H5 & H6: Rare Use

```scss
h5, .h5 {
  font-size: var(--font-size-lg);       // 18-20px fluid
  font-weight: 600;
  line-height: 1.5;
  margin-bottom: var(--spacing-2);
}

h6, .h6 {
  font-size: var(--font-size-base);     // 16-18px fluid
  font-weight: 600;
  line-height: 1.5;
  margin-bottom: var(--spacing-2);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}
```

## Body Text

### Paragraph (Default)

```scss
p, .body {
  font-size: var(--font-size-base);     // 16-18px fluid
  line-height: 1.625;                    // 26px at 16px - optimal readability
  margin-bottom: var(--spacing-4);       // 16px paragraph spacing
  color: var(--color-text-primary);
}
```

**Best Practices:**
- Line length: 45-75 characters for optimal readability
- Use `max-width: 65ch` for long-form content
- Adequate spacing between paragraphs

### Lead Paragraph

```scss
.lead {
  font-size: var(--font-size-lg);       // 18-20px - larger
  line-height: 1.75;                     // More spacious
  font-weight: 400;
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-6);
}
```

**Usage:**
- Article introductions
- Feature descriptions
- Important summaries

### Small Text

```scss
small, .small {
  font-size: var(--font-size-sm);       // 14-16px
  line-height: 1.5;
  color: var(--color-text-secondary);
}
```

**Usage:**
- Fine print
- Footnotes
- Supporting information

## Utility Text Styles

### Caption

```scss
.caption {
  font-size: var(--font-size-sm);       // 14-16px
  line-height: 1.5;
  color: var(--color-text-secondary);
}
```

**Usage:**
- Image captions
- Table notes
- Helper text

### Overline (Labels)

```scss
.overline {
  font-size: var(--font-size-xs);       // 12-14px
  font-weight: 600;                      // Semibold
  text-transform: uppercase;
  letter-spacing: 0.1em;                 // Wide tracking
  color: var(--color-text-secondary);
  line-height: 1.5;
}
```

**Usage:**
- Section labels
- Category tags
- Metadata labels

### Inline Code

```scss
code, .code {
  font-family: var(--font-family-mono);
  font-size: 0.9em;                      // Slightly smaller than parent
  padding: 0.125rem 0.25rem;
  background: var(--color-primary-50);
  border-radius: var(--border-radius-sm);
  color: var(--color-primary-800);
  border: 1px solid var(--color-primary-200);
}
```

### Code Block

```scss
pre {
  font-family: var(--font-family-mono);
  font-size: var(--font-size-sm);
  line-height: 1.5;
  padding: var(--spacing-4);
  background: var(--color-gray-900);
  color: var(--color-gray-100);
  border-radius: var(--border-radius-md);
  overflow-x: auto;
  margin-bottom: var(--spacing-4);

  code {
    background: none;
    border: none;
    padding: 0;
    color: inherit;
  }
}
```

### Blockquote

```scss
blockquote {
  font-size: var(--font-size-lg);
  font-style: italic;
  line-height: 1.75;
  padding-left: var(--spacing-4);
  border-left: 4px solid var(--color-primary-500);
  margin: var(--spacing-6) 0;
  color: var(--color-text-primary);

  cite {
    font-size: var(--font-size-sm);
    font-style: normal;
    color: var(--color-text-secondary);
    display: block;
    margin-top: var(--spacing-2);

    &::before {
      content: '— ';
    }
  }
}
```

## Font Weights

```scss
--font-weight-light: 300;
--font-weight-normal: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
--font-weight-extrabold: 800;

// Usage
.emphasis {
  font-weight: var(--font-weight-semibold);  // 600
}

.strong {
  font-weight: var(--font-weight-bold);       // 700
}
```

**Recommended Usage:**
- **300 (Light)**: Rare, large display text only
- **400 (Normal)**: Body text, paragraphs
- **500 (Medium)**: Subtle emphasis, buttons
- **600 (Semibold)**: Headings, labels, strong emphasis
- **700 (Bold)**: H1, very strong emphasis
- **800 (Extrabold)**: Hero text, special cases

## Line Height Guidelines

```scss
--line-height-tight: 1.25;      // Headings, display text
--line-height-snug: 1.375;      // H2, H3
--line-height-normal: 1.5;      // Default, UI elements
--line-height-relaxed: 1.625;   // Body text (optimal)
--line-height-loose: 1.75;      // Lead paragraphs, quotes
```

**Best Practices:**
- **1.25**: Large headings only (improves impact)
- **1.5**: Standard for most UI elements
- **1.625**: Optimal for body text readability
- **1.75+**: Long-form reading, accessibility

## Letter Spacing

```scss
--letter-spacing-tighter: -0.05em;
--letter-spacing-tight: -0.025em;
--letter-spacing-normal: 0;
--letter-spacing-wide: 0.05em;
--letter-spacing-wider: 0.1em;

// Usage
h1 {
  letter-spacing: var(--letter-spacing-tight);  // Large text
}

.overline {
  letter-spacing: var(--letter-spacing-wider);  // Uppercase labels
}
```

## Text Alignment

```scss
.text-left { text-align: left; }
.text-center { text-align: center; }
.text-right { text-align: right; }
.text-justify { text-align: justify; }  // Avoid for body text
```

**Best Practices:**
- **Left-aligned**: Default for body text (LTR languages)
- **Center-aligned**: Headings, hero sections, short content
- **Right-aligned**: Numeric data, special layouts
- **Justified**: Avoid for web content (causes readability issues)

## Truncation & Overflow

### Single Line Truncation

```scss
.truncate {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

### Multi-Line Truncation

```scss
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

## Complete Typography Example

```html
<article class="content">
  <!-- Page title -->
  <h1>Introduction to Computer Science</h1>

  <!-- Metadata label -->
  <p class="overline">CS 101 • Fall 2025</p>

  <!-- Lead paragraph -->
  <p class="lead">
    This foundational course covers essential programming concepts,
    data structures, and algorithms using modern development practices.
  </p>

  <!-- Section heading -->
  <h2>Course Description</h2>

  <!-- Body paragraphs -->
  <p>
    Students will learn fundamental computer science principles through
    hands-on projects and collaborative problem-solving exercises.
  </p>

  <p>
    Topics include: variables, control flow, functions, recursion,
    object-oriented programming, and basic <code>data structures</code>.
  </p>

  <!-- Subsection -->
  <h3>Prerequisites</h3>

  <!-- Caption text -->
  <p class="caption">
    Basic mathematics and logical reasoning skills recommended
  </p>

  <!-- Code block -->
  <pre><code>function fibonacci(n: number): number {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}</code></pre>

  <!-- Quote -->
  <blockquote>
    Programming is the art of telling another human what one wants the computer to do.
    <cite>Donald Knuth</cite>
  </blockquote>
</article>

<style>
.content {
  max-width: 65ch;  /* Optimal line length */
  margin: 0 auto;
  padding: var(--spacing-8);
}
</style>
```

---

**Last Updated**: 2025-11-01
**Font**: Inter (Sans), Fira Code (Mono)
**Related**: colors.md, spacing.md
