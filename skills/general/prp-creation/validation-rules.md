# PRP Validation Rules

## Filename Validation

```regex
Pattern: ^prp-\d{3}-[a-z0-9-]+\.md$

Valid:
✅ prp-001-feature-name.md
✅ prp-042-bug-fix-auth.md
✅ prp-123-long-feature-name-here.md

Invalid:
❌ prp-1-feature.md          (not zero-padded)
❌ PRP-001-feature.md        (uppercase)
❌ prp-001_feature.md        (underscore)
❌ prp-001-Feature-Name.md   (camelCase)
```

## Metadata Validation

### Required Fields (Full Template)
- PRP ID: `PRP-XXX` format
- Created: `YYYY-MM-DD` format
- Author: Non-empty string
- Status: One of [Draft, In Progress, Review, Completed]
- Priority: One of [Low, Medium, High, Critical]
- Estimated Effort: Non-empty string

### Required Fields (Quick Template)
- Status: One of [Draft, In Progress, Review, Completed]
- Effort: Non-empty string
- Priority: One of [Low, Medium, High, Critical]

## Content Validation

### Full Template Required Sections
1. 🎯 Objective
2. 🔍 Context Analysis
3. 🏗️ Technical Architecture
4. 📝 Implementation Plan
5. 🧪 Testing Strategy
6. 🔒 Security Considerations
7. 📚 Documentation Requirements
8. 🎯 Quality Gates

### Quick Template Required Sections
1. 🎯 Goal
2. 🔍 Problem
3. 🏗️ Solution
4. ✅ Tasks
5. 🧪 Testing
6. 📋 Quality Gates

## Numbering Rules

1. **Sequential**: Use next available number
2. **Zero-padded**: Always 3 digits (001, 002, ..., 999)
3. **No gaps**: Don't fill gaps, always use highest + 1
4. **Unique**: No duplicate numbers allowed

## File Location Rules

- **In Progress**: `docs/prps/in-progress/`
- **Completed**: `docs/prps/completed/` (after completion)
- **Templates**: `docs/prps/templates/` (reference only)
