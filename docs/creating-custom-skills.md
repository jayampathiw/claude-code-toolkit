# Creating Custom Skills

A comprehensive guide to building your own Claude Code skills.

## 🎯 What Makes a Good Skill?

A skill should:
- ✅ Solve a specific, recurring development pattern
- ✅ Be reusable across multiple scenarios
- ✅ Include complete, working examples
- ✅ Have clear prerequisites and usage guidelines
- ✅ Follow the skill template structure

Don't create skills for:
- ❌ One-off solutions
- ❌ Overly generic advice ("write good code")
- ❌ Technology-specific documentation (link to docs instead)
- ❌ Company-specific internal tools (unless shareable)

## 📋 Skill Template Structure

### 1. Start with the Template

```bash
cp -r ~/projects/claude-code-toolkit/skills/templates/skill-template \
      ~/projects/claude-code-toolkit/skills/[category]/[your-skill-name]
```

### 2. Required Files

```
your-skill-name/
├── SKILL.md                # Main documentation (required)
├── patterns/               # Detailed pattern documentation
│   ├── pattern-1.md
│   ├── pattern-2.md
│   └── pattern-3.md
└── examples/               # Complete examples
    └── complete-example.md
```

### 3. SKILL.md Structure (400-500 lines)

```markdown
---
name: your-skill-name
description: |
  Brief description with trigger words: key technology, patterns, use cases
---

# Skill Name

## Purpose
What this skill helps you accomplish

## When to Use This Skill
- Scenario 1
- Scenario 2
- Scenario 3

## Prerequisites
- Required knowledge
- Required tools/versions
- Required setup

## Quick Reference
[Tables for fast lookup]

## Core Patterns
[5-7 main patterns with code examples]

## Decision Trees
[When to use which approach]

## Validation Checklist
[How to verify implementation]

## Common Issues
[Troubleshooting section]

## Tips & Best Practices
[Do's and don'ts]

## Related Skills
- skill-1
- skill-2
```

## ✍️ Writing Great Documentation

### Frontmatter

```markdown
---
name: angular-modern-features
description: |
  Angular 18+ patterns: signals, standalone components, @if/@for control flow,
  inject(), OnPush change detection, signal inputs, computed signals
---
```

**Key points:**
- `name`: kebab-case, matches directory name
- `description`: Include trigger words that Claude will search for
- Multi-line description: Use `|` for readability

### Purpose Section

```markdown
## Purpose

Implement modern Angular 18+ patterns including signals for reactive state,
standalone components for better tree-shaking, new control flow syntax for
cleaner templates, and functional dependency injection.
```

**Key points:**
- One concise paragraph
- Specific about what it does
- Mentions key technologies/patterns

### When to Use

```markdown
## When to Use This Skill

- ✅ Creating new Angular 17+ components
- ✅ Migrating from NgModules to standalone
- ✅ Replacing RxJS with signals for simple state
- ✅ Modernizing template syntax from *ngIf/*ngFor
- ❌ Angular <17 projects (use older patterns)
- ❌ Complex state management (use NgRx/signals store)
```

**Key points:**
- Use ✅ and ❌ for clarity
- Be specific about versions
- Include anti-patterns (when NOT to use)

### Quick Reference Tables

```markdown
## Quick Reference

| Old Pattern | Modern Pattern | Use Case |
|-------------|----------------|----------|
| `@Input()` | `input()` signal | Simple props |
| `@Input({ required: true })` | `input.required<T>()` | Required props |
| `*ngIf` | `@if` | Conditional rendering |
```

**Key points:**
- Quick scan for common patterns
- Side-by-side comparison
- When to use each

### Code Examples

```markdown
### Pattern: Signal-Based Component

\`\`\`typescript
import { Component, signal, computed } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: \`
    <div class="counter">
      <p>Count: {{ count() }}</p>
      <p>Double: {{ doubled() }}</p>
      <button (click)="increment()">+1</button>
      <button (click)="decrement()">-1</button>
    </div>
  \`
})
export class CounterComponent {
  // Writable signal
  count = signal(0);

  // Computed signal (auto-updates when count changes)
  doubled = computed(() => this.count() * 2);

  increment(): void {
    this.count.update(value => value + 1);
  }

  decrement(): void {
    this.count.update(value => value - 1);
  }
}
\`\`\`

**Why this pattern?**
- Signals are simpler than RxJS for basic state
- Computed values auto-update
- No manual subscriptions needed
- Better performance with OnPush

**When to use:**
- Component-local state
- Simple derived values
- No complex async operations
\`\`\`
```

**Key points:**
- Complete, copy-paste ready code
- Includes imports and all necessary parts
- Comments explain non-obvious parts
- "Why this pattern?" explains the reasoning
- "When to use" gives context

### Decision Trees

```markdown
## Decision: Which State Management?

\`\`\`
Need reactive state?
├─ Yes: Complex async operations?
│  ├─ Yes: Use RxJS (BehaviorSubject, Observable)
│  └─ No: Simple values?
│     ├─ Yes: Use signals
│     └─ No: Multiple components?
│        ├─ Yes: Use Service + signals or NgRx
│        └─ No: Component signals
└─ No: Simple property binding?
   └─ Use regular class properties
\`\`\`
```

**Key points:**
- Help developers choose between options
- Clear decision points
- Practical guidance

## 🎨 Customization for Project Use

### Generic Template

Make your skill adaptable:

```markdown
## Project Setup

Replace these placeholders with your project values:
- `YOUR-PROJECT-NAME` → Your actual project name
- `apps/frontend/` → Your actual app path
- `#8b5cf6` (Academic Purple) → Your brand color
- `example.com` → Your domain
```

### Project-Specific Example

Show real implementation:

```markdown
## CompileForge LMS Example

In CompileForge, we use signals for course enrollment state:

\`\`\`typescript
// apps/compileforge-lms/src/app/courses/enrollment.service.ts
import { Injectable, signal } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class EnrollmentService {
  enrolledCourses = signal<Course[]>([]);

  async loadEnrollments(userId: string): Promise<void> {
    const courses = await this.supabase
      .from('enrollments')
      .select('*, courses(*)')
      .eq('user_id', userId);

    this.enrolledCourses.set(courses);
  }
}
\`\`\`
```

## 📊 Validation Checklist

Include a checklist for verifying implementations:

```markdown
## Validation Checklist

After implementing, verify:

- [ ] All components are standalone
- [ ] Using `inject()` instead of constructor DI
- [ ] Signals used for component state
- [ ] Templates use `@if/@for` instead of `*ngIf/*ngFor`
- [ ] No `ngOnInit` for synchronous initialization
- [ ] Computed signals for derived values
- [ ] OnPush change detection enabled
- [ ] No manual subscription management needed
```

## 🔍 Testing Your Skill

### 1. Self-Review

Before publishing:
- [ ] All code examples are complete
- [ ] All code examples tested and working
- [ ] SKILL.md is 400-500 lines (max 600)
- [ ] Includes both simple and complex examples
- [ ] Has clear decision guidance
- [ ] Links to related skills
- [ ] No sensitive information

### 2. Test in a Real Project

```bash
# Copy to test project
cp -r ~/projects/claude-code-toolkit/skills/[category]/your-skill \
      ~/test-project/.claude/skills/99-test-skill

# Use with Claude Code
# Ask: "Can you use the [your-skill] skill to..."
```

### 3. Get Feedback

- Ask a colleague to review
- Test all examples in a clean project
- Verify all links work
- Check formatting renders correctly

## 💡 Tips for Great Skills

### Do's

✅ **Use progressive disclosure**
- Quick reference for experienced devs
- Detailed examples for learning

✅ **Include context**
- Why this pattern exists
- When to use vs. alternatives
- Trade-offs and limitations

✅ **Provide complete examples**
- All imports
- All dependencies
- Working code that can be copied

✅ **Link to official docs**
- Don't replace documentation
- Point to authoritative sources
- Keep skills maintainable

✅ **Use real-world scenarios**
- Based on actual development challenges
- Show practical applications
- Include edge cases

### Don'ts

❌ **Don't be overly generic**
- "Write clean code" is too vague
- Be specific about patterns

❌ **Don't include incomplete code**
- No "..." placeholders
- No "add your logic here" comments

❌ **Don't duplicate official docs**
- Link instead of copying
- Focus on patterns, not API reference

❌ **Don't ignore prerequisites**
- State version requirements
- List required knowledge
- Note necessary setup

❌ **Don't skip the "why"**
- Explain reasoning for patterns
- Show trade-offs
- Provide decision guidance

## 📝 Skill Categories

Choose the right category:

### Angular (`skills/angular/`)
- Angular-specific patterns
- Component design
- Reactive programming
- Styling and theming

### Backend (`skills/backend/`)
- API patterns
- Database integration
- Authentication
- Server-side logic

### DevOps (`skills/devops/`)
- Deployment strategies
- CI/CD pipelines
- Infrastructure as code
- Monitoring and logging

### General (`skills/general/`)
- Language-agnostic patterns
- Best practices
- Code review
- Documentation

## 🚀 Publishing Your Skill

### To Claude Code Toolkit (Public)

1. Fork the repository
2. Create your skill in appropriate category
3. Test thoroughly
4. Submit PR with checklist
5. Address review feedback

See [CONTRIBUTING.md](../CONTRIBUTING.md) for details.

### To Your Organization (Private)

1. Create skill in your toolkit fork
2. Share with team
3. Gather feedback
4. Consider contributing back (if applicable)

## 📚 Examples of Great Skills

Study these for inspiration:

- **angular-modern-features**: Comprehensive pattern coverage
- **supabase-integration**: Good decision trees
- **code-review**: Excellent checklists
- **performance-optimization**: Strong "before/after" examples

## 🎓 Learning More

- [Skill Template](../skills/templates/skill-template/)
- [Using Skills in Projects](using-skills-in-projects.md)
- [Best Practices](best-practices.md)
- [Contributing Guidelines](../CONTRIBUTING.md)

---

**Ready to create?** Start with the template and build something useful! 🛠️
