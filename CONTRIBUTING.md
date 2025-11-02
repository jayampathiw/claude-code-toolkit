# Contributing to Claude Code Toolkit

Thank you for your interest in contributing! This document provides guidelines for contributing skills, agents, commands, and documentation.

## 🎯 Ways to Contribute

- **Add new skills** - Share reusable development patterns
- **Improve existing skills** - Enhance documentation or examples
- **Report issues** - Help identify problems or gaps
- **Suggest features** - Propose new skills or improvements
- **Share examples** - Contribute real-world implementations

## 📋 Skill Contribution Guidelines

### 1. Use the Skill Template

Start with the template in `skills/templates/skill-template/`:

```bash
cp -r skills/templates/skill-template skills/[category]/[your-skill-name]
```

### 2. Follow the Structure

```
your-skill-name/
├── SKILL.md                # Main documentation (400-500 lines max)
├── category-1/
│   ├── pattern-a.md       # Detailed examples
│   └── pattern-b.md
└── examples/
    └── complete.md        # End-to-end example
```

### 3. SKILL.md Requirements

- **Frontmatter**: Include name, description with trigger words
- **Purpose**: Clear explanation of what the skill does
- **When to Use**: Specific scenarios
- **Prerequisites**: Required knowledge/setup
- **Quick Reference**: Tables for easy lookup
- **Core Patterns**: 5-7 main patterns with code examples
- **Decision Trees**: When to use which approach
- **Validation Checklist**: How to verify implementation
- **Common Issues**: Troubleshooting section
- **Tips & Best Practices**: Do's and don'ts

### 4. Code Examples

- ✅ Complete, copy-paste-ready code
- ✅ Real-world scenarios
- ✅ Commented for clarity
- ✅ Tested and working
- ❌ No incomplete snippets
- ❌ No theoretical examples only

### 5. Documentation Style

- Use clear, concise language
- Include both simple and complex examples
- Provide context for decisions
- Link to related skills
- Use emoji sparingly for clarity: ✅ ❌ ⚠️

## 🔄 Contribution Process

### For Small Changes

1. Fork the repository
2. Create a branch: `git checkout -b add-skill-name`
3. Make your changes
4. Test with a real project
5. Commit: `git commit -m "feat: add [skill-name] skill"`
6. Push: `git push origin add-skill-name`
7. Open a Pull Request

### For Large Contributions

1. Open an issue first to discuss the change
2. Get feedback on approach
3. Follow the small changes process above

## ✅ Pull Request Checklist

Before submitting a PR, ensure:

- [ ] Skill follows the template structure
- [ ] SKILL.md is 400-500 lines (max 600)
- [ ] All code examples are complete and tested
- [ ] Includes both generic and specific examples (if applicable)
- [ ] Documentation is clear and well-formatted
- [ ] No sensitive information (API keys, passwords, etc.)
- [ ] Links to related skills work correctly
- [ ] Added entry to main README.md if new skill
- [ ] Follows existing naming conventions

## 📝 Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add performance-optimization skill
fix: correct TypeScript example in angular-modern-features
docs: improve quick start guide
style: format code examples consistently
refactor: reorganize skill categories
test: add validation for skill templates
chore: update dependencies
```

## 🎨 Skill Categories

Add skills to the appropriate category:

- `skills/angular/` - Angular-specific patterns
- `skills/backend/` - Backend (NestJS, APIs, etc.)
- `skills/devops/` - Deployment, CI/CD, infrastructure
- `skills/general/` - Language-agnostic patterns

If unsure, ask in the PR or issue.

## 🧪 Testing

Test your skill by:

1. Copying it to a real project's `.claude/skills/` directory
2. Using it with Claude Code
3. Verifying all examples work
4. Checking all links and references
5. Getting feedback from others (if possible)

## 💡 Skill Ideas

Looking for contribution ideas? Check:

- [Open Issues](https://github.com/jayampathiw/claude-code-toolkit/issues) with "help wanted" label
- [Discussions](https://github.com/jayampathiw/claude-code-toolkit/discussions) for feature requests
- Real-world development challenges you've solved

## 📞 Questions?

- **GitHub Discussions**: For general questions
- **GitHub Issues**: For bugs or specific problems
- **Pull Request Comments**: For clarification on contributions

## 🙏 Recognition

Contributors will be:
- Added to the README's contributors section
- Credited in the skill's documentation
- Thanked in release notes

Thank you for making Claude Code Toolkit better! 🌟
