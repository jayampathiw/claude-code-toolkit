# Complete Example: End-to-End Implementation

This is an example of a complete, real-world implementation that ties together multiple patterns from the skill.

## Scenario

Describe a realistic scenario that this example solves. Provide context about:
- What the user is trying to accomplish
- Why this is a common need
- What challenges exist

## Requirements

- Functional requirement 1
- Functional requirement 2
- Non-functional requirement 1 (e.g., performance, security)
- Non-functional requirement 2

## Architecture

```
project-structure/
├── src/
│   ├── component-1/
│   │   ├── index.ts
│   │   └── component-1.spec.ts
│   ├── component-2/
│   │   ├── index.ts
│   │   └── component-2.spec.ts
│   ├── services/
│   │   └── service.ts
│   └── config/
│       └── config.ts
└── tests/
    └── integration.spec.ts
```

## Implementation

### Component 1: Main Feature

```language
// File: src/component-1/index.ts
/**
 * Main feature component
 * Implements patterns from SKILL.md
 */

import { Dependencies } from 'package';
import { Service } from '../services/service';
import { config } from '../config/config';

export class Component1 {
  private service: Service;

  constructor() {
    this.service = new Service(config);
  }

  /**
   * Main functionality
   */
  async mainMethod(): Promise<Result> {
    // Implementation using Pattern 1 from SKILL.md
    const data = await this.service.fetchData();

    // Implementation using Pattern 2 from SKILL.md
    const processed = this.processData(data);

    // Implementation using Pattern 3 from SKILL.md
    return this.formatResult(processed);
  }

  private processData(data: Data): ProcessedData {
    // Processing logic
    return processed;
  }

  private formatResult(data: ProcessedData): Result {
    // Formatting logic
    return result;
  }
}
```

### Component 2: Supporting Feature

```language
// File: src/component-2/index.ts
/**
 * Supporting component that works with Component1
 */

import { Component1 } from '../component-1';

export class Component2 {
  private component1: Component1;

  constructor() {
    this.component1 = new Component1();
  }

  async execute(): Promise<void> {
    // Uses Component1
    const result = await this.component1.mainMethod();

    // Additional processing
    this.handleResult(result);
  }

  private handleResult(result: Result): void {
    // Result handling logic
  }
}
```

### Service Layer

```language
// File: src/services/service.ts
/**
 * Service layer implementation
 * Demonstrates Pattern 4 from SKILL.md
 */

export class Service {
  constructor(private config: Config) {}

  async fetchData(): Promise<Data> {
    // Fetch logic
    const response = await fetch(this.config.apiUrl);
    return response.json();
  }

  async saveData(data: Data): Promise<void> {
    // Save logic
    await fetch(this.config.apiUrl, {
      method: 'POST',
      body: JSON.stringify(data)
    });
  }
}
```

### Configuration

```language
// File: src/config/config.ts
/**
 * Configuration
 */

export interface Config {
  apiUrl: string;
  timeout: number;
  retries: number;
}

export const config: Config = {
  apiUrl: process.env.API_URL || 'https://api.example.com',
  timeout: 5000,
  retries: 3
};
```

## Testing

### Unit Tests

```language
// File: src/component-1/component-1.spec.ts
import { Component1 } from './index';

describe('Component1', () => {
  let component: Component1;

  beforeEach(() => {
    component = new Component1();
  });

  it('should initialize correctly', () => {
    expect(component).toBeDefined();
  });

  it('should process data correctly', async () => {
    const result = await component.mainMethod();
    expect(result).toBeDefined();
    expect(result.status).toBe('success');
  });

  it('should handle errors gracefully', async () => {
    // Test error handling
    // Mock service to throw error
    await expect(component.mainMethod()).rejects.toThrow();
  });
});
```

### Integration Tests

```language
// File: tests/integration.spec.ts
import { Component1 } from '../src/component-1';
import { Component2 } from '../src/component-2';

describe('Integration: Component1 and Component2', () => {
  it('should work together', async () => {
    const component2 = new Component2();
    await expect(component2.execute()).resolves.not.toThrow();
  });

  it('should handle end-to-end flow', async () => {
    // Complete flow test
    const component1 = new Component1();
    const result = await component1.mainMethod();

    expect(result.status).toBe('success');
    expect(result.data).toBeDefined();
  });
});
```

## Usage

### Basic Usage

```language
// How to use this implementation in a real project
import { Component1 } from './src/component-1';

async function main() {
  const component = new Component1();
  const result = await component.mainMethod();
  console.log('Result:', result);
}

main();
```

### Advanced Usage

```language
// Advanced scenario with error handling
import { Component1 } from './src/component-1';

async function advancedUsage() {
  const component = new Component1();

  try {
    const result = await component.mainMethod();

    if (result.status === 'success') {
      // Handle success
      processSuccess(result.data);
    } else {
      // Handle partial success
      processPartial(result);
    }
  } catch (error) {
    // Handle error
    console.error('Operation failed:', error);
    handleError(error);
  }
}
```

## Deployment

### Environment Setup

```bash
# Install dependencies
npm install

# Set environment variables
export API_URL=https://api.production.com
export NODE_ENV=production

# Build
npm run build

# Run tests
npm test

# Deploy
npm run deploy
```

### Configuration

```yaml
# File: config/production.yaml
api:
  url: https://api.production.com
  timeout: 5000
  retries: 3

logging:
  level: info
  format: json
```

## Results

**What this example achieves:**
- Demonstrates Pattern 1, 2, and 3 from SKILL.md working together
- Shows how to structure a real project
- Includes complete testing strategy
- Provides deployment guidance

**Performance:**
- Handles X requests per second
- Average response time: Y ms
- Memory usage: Z MB

**Security:**
- Uses environment variables for sensitive data
- Implements error handling
- Validates inputs

## Variations

### Variation 1: Different Use Case

If your scenario is slightly different, adapt like this:

```language
// Modified implementation
class CustomComponent extends Component1 {
  // Override methods as needed
  async mainMethod(): Promise<Result> {
    // Custom implementation
    return customResult;
  }
}
```

### Variation 2: Different Technology

For a different framework/library:

```language
// Adapted for different tech stack
// Show how the patterns translate
```

## Lessons Learned

- Key takeaway 1: What worked well
- Key takeaway 2: What to watch out for
- Key takeaway 3: Optimization opportunities

## Next Steps

- Enhancement 1: How to extend this example
- Enhancement 2: Additional features to add
- Enhancement 3: Performance optimizations
