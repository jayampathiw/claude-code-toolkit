# Example Pattern: Detailed Pattern Documentation

This is an example of how to document detailed patterns in separate files when SKILL.md becomes too large.

## Purpose

Explain what this specific pattern accomplishes in detail.

## When to Use

- Specific scenario 1
- Specific scenario 2
- Specific scenario 3

## Prerequisites

- Specific requirements for this pattern
- Knowledge needed
- Setup required

## Implementation

### Step 1: Setup

```language
// Setup code
import { RequiredImports } from 'package';

// Configuration
const config = {
  option1: value1,
  option2: value2
};
```

### Step 2: Implementation

```language
// Main implementation
export class Implementation {
  // Complete code with comments
  constructor() {
    // Initialization
  }

  method1(): void {
    // Implementation
  }

  method2(): ReturnType {
    // Implementation
    return result;
  }
}
```

### Step 3: Usage

```language
// How to use this implementation
const instance = new Implementation();
instance.method1();
const result = instance.method2();
```

## Advanced Usage

### Variant 1: Specific Use Case

```language
// Advanced variant
class AdvancedImplementation extends Implementation {
  // Extended functionality
}
```

### Variant 2: Another Use Case

```language
// Alternative approach
class AlternativeImplementation {
  // Different approach for different needs
}
```

## Testing

```language
// Test examples
describe('Implementation', () => {
  it('should work correctly', () => {
    // Test code
  });

  it('should handle edge cases', () => {
    // Edge case tests
  });
});
```

## Common Issues

### Issue: Specific Problem

**Solution:**
```language
// Fix code
```

### Issue: Another Problem

**Solution:**
- Step-by-step fix

## Best Practices

✅ Do this
✅ Do that
❌ Don't do this
❌ Don't do that

## Related

- Link to related patterns in SKILL.md or other files
- Cross-references to other sections
