# Skill Template

Use this template to create new Claude Code skills.

## Quick Start

```bash
# 1. Copy this template
cp -r skills/templates/skill-template skills/[category]/your-skill-name

# 2. Edit SKILL.md
# - Update frontmatter (name, description)
# - Replace placeholder content
# - Add your patterns and examples

# 3. Customize structure
# - Add pattern files to patterns/
# - Add complete examples to examples/
# - Adjust as needed for your skill
```

## Template Structure

```
skill-template/
├── SKILL.md                # Main skill documentation (edit this!)
├── patterns/               # Detailed pattern documentation
│   ├── pattern-1.md       # Optional: detailed patterns
│   ├── pattern-2.md
│   └── pattern-3.md
└── examples/               # Complete examples
    └── complete.md        # Optional: end-to-end examples
```

## SKILL.md Sections

The template includes all recommended sections:

1. **Frontmatter** - Name and description with trigger words
2. **Purpose** - What the skill does
3. **When to Use** - Specific scenarios
4. **Prerequisites** - Required knowledge/setup
5. **Quick Reference** - Tables for fast lookup
6. **Core Patterns** - Main patterns with examples
7. **Decision Trees** - When to use which approach
8. **Validation Checklist** - Implementation verification
9. **Common Issues** - Troubleshooting
10. **Tips & Best Practices** - Do's and don'ts
11. **Related Skills** - Links to other skills

## Customization Guidelines

### Replace Placeholders

Find and replace:
- `YOUR-SKILL-NAME` → your actual skill name
- `YOUR-TECHNOLOGY` → the technology you're covering
- `YOUR-PROJECT-NAME` → example project name
- `#8b5cf6` → your brand color (if applicable)
- File paths → your project's actual paths

### Add Your Content

1. **Purpose**: Explain what problem this skill solves
2. **Core Patterns**: 5-7 main patterns with complete code
3. **Examples**: Real-world scenarios from your experience
4. **Decision Trees**: Help developers choose between options
5. **Validation**: How to verify it works

### Optional Sections

You can remove or add sections based on your skill:
- Add `Performance Considerations` if relevant
- Add `Security Best Practices` for security-related skills
- Add `Migration Guide` for upgrade-focused skills
- Remove sections that don't apply

## File Organization

### Simple Skills

For straightforward skills, SKILL.md might be enough:
```
your-skill/
└── SKILL.md    # Everything in one file
```

### Complex Skills

For comprehensive skills, use subdirectories:
```
your-skill/
├── SKILL.md                    # Overview + quick reference
├── patterns/
│   ├── basic-usage.md         # Detailed pattern docs
│   ├── advanced-usage.md
│   └── edge-cases.md
└── examples/
    └── complete-example.md    # Full implementation
```

## Length Guidelines

- **SKILL.md**: 400-500 lines (max 600)
- **Pattern files**: 100-200 lines each
- **Example files**: 200-300 lines each

If SKILL.md exceeds 600 lines, split into pattern files.

## Quality Checklist

Before publishing your skill:

- [ ] All placeholders replaced
- [ ] All code examples complete and tested
- [ ] All imports included
- [ ] Frontmatter correct
- [ ] Clear purpose statement
- [ ] Specific use cases
- [ ] Prerequisites listed
- [ ] Quick reference table(s)
- [ ] 5-7 core patterns with examples
- [ ] Decision guidance included
- [ ] Validation checklist
- [ ] Common issues addressed
- [ ] Tips and best practices
- [ ] Related skills linked
- [ ] No sensitive information
- [ ] Markdown renders correctly

## Example Skills

Study these for inspiration:
- `skills/angular/modern-features/` - Comprehensive pattern coverage
- `skills/backend/supabase-integration/` - Good decision trees
- `skills/general/code-review/` - Excellent checklists

## Need Help?

- [Creating Custom Skills Guide](../../../docs/creating-custom-skills.md)
- [Best Practices](../../../docs/best-practices.md)
- [Contributing Guidelines](../../../CONTRIBUTING.md)

---

**Happy skill creation!** 🚀
