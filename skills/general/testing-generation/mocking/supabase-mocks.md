# Supabase Mocking Patterns

Complete mocking patterns for Supabase client in tests, including queries, mutations, real-time subscriptions, and authentication.

---

## Basic Supabase Mock

```typescript
// test/mocks/supabase.mock.ts
export const createSupabaseMock = () => ({
  from: jest.fn().mockReturnThis(),
  select: jest.fn().mockReturnThis(),
  insert: jest.fn().mockReturnThis(),
  update: jest.fn().mockReturnThis(),
  delete: jest.fn().mockReturnThis(),
  eq: jest.fn().mockReturnThis(),
  neq: jest.fn().mockReturnThis(),
  gt: jest.fn().mockReturnThis(),
  gte: jest.fn().mockReturnThis(),
  lt: jest.fn().mockReturnThis(),
  lte: jest.fn().mockReturnThis(),
  like: jest.fn().mockReturnThis(),
  ilike: jest.fn().mockReturnThis(),
  is: jest.fn().mockReturnThis(),
  in: jest.fn().mockReturnThis(),
  contains: jest.fn().mockReturnThis(),
  containedBy: jest.fn().mockReturnThis(),
  range: jest.fn().mockReturnThis(),
  order: jest.fn().mockReturnThis(),
  limit: jest.fn().mockReturnThis(),
  single: jest.fn(),
  maybeSingle: jest.fn(),

  // Auth
  auth: {
    getSession: jest.fn(),
    getUser: jest.fn(),
    signIn: jest.fn(),
    signUp: jest.fn(),
    signOut: jest.fn(),
    onAuthStateChange: jest.fn()
  },

  // Real-time
  channel: jest.fn(),

  // Storage
  storage: {
    from: jest.fn()
  }
});

export type MockSupabaseClient = ReturnType<typeof createSupabaseMock>;
```

---

## Query Mocking

### Simple SELECT

```typescript
describe('SELECT queries', () => {
  let supabaseMock: MockSupabaseClient;

  beforeEach(() => {
    supabaseMock = createSupabaseMock();
  });

  it('should mock simple select', async () => {
    const mockData = [
      { id: '1', title: 'Course 1' },
      { id: '2', title: 'Course 2' }
    ];

    supabaseMock.single.mockResolvedValue({
      data: mockData,
      error: null
    });

    const result = await supabaseMock
      .from('courses')
      .select('*')
      .single();

    expect(result.data).toEqual(mockData);
    expect(result.error).toBeNull();
  });

  it('should mock select with filters', async () => {
    const mockData = [{ id: '1', status: 'published' }];

    supabaseMock.single.mockResolvedValue({
      data: mockData,
      error: null
    });

    await supabaseMock
      .from('courses')
      .select('*')
      .eq('status', 'published')
      .single();

    expect(supabaseMock.eq).toHaveBeenCalledWith('status', 'published');
  });
});
```

### SELECT with Joins

```typescript
describe('SELECT with joins', () => {
  it('should mock joined query', async () => {
    const mockData = {
      id: '1',
      title: 'Angular Basics',
      instructor: {
        id: 'user-1',
        full_name: 'John Doe'
      },
      assignments: [
        { id: 'a1', title: 'Assignment 1' }
      ]
    };

    supabaseMock.single.mockResolvedValue({
      data: mockData,
      error: null
    });

    const result = await supabaseMock
      .from('courses')
      .select(`
        *,
        instructor:profiles!instructor_id(*),
        assignments(*)
      `)
      .eq('id', '1')
      .single();

    expect(result.data).toHaveProperty('instructor');
    expect(result.data.instructor.full_name).toBe('John Doe');
  });
});
```

---

## Mutation Mocking

### INSERT

```typescript
describe('INSERT operations', () => {
  it('should mock insert', async () => {
    const newCourse = {
      title: 'New Course',
      description: 'Test'
    };

    const insertedCourse = {
      id: '1',
      ...newCourse,
      created_at: new Date().toISOString()
    };

    supabaseMock.single.mockResolvedValue({
      data: insertedCourse,
      error: null
    });

    const result = await supabaseMock
      .from('courses')
      .insert(newCourse)
      .select()
      .single();

    expect(supabaseMock.insert).toHaveBeenCalledWith(newCourse);
    expect(result.data).toHaveProperty('id');
  });

  it('should mock insert error', async () => {
    const error = {
      code: '23505',
      message: 'Duplicate key violation'
    };

    supabaseMock.single.mockResolvedValue({
      data: null,
      error
    });

    const result = await supabaseMock
      .from('courses')
      .insert({ title: 'Duplicate' })
      .select()
      .single();

    expect(result.error).toEqual(error);
  });
});
```

### UPDATE

```typescript
describe('UPDATE operations', () => {
  it('should mock update', async () => {
    const updates = { title: 'Updated Title' };
    const updated = { id: '1', title: 'Updated Title' };

    supabaseMock.single.mockResolvedValue({
      data: updated,
      error: null
    });

    const result = await supabaseMock
      .from('courses')
      .update(updates)
      .eq('id', '1')
      .select()
      .single();

    expect(supabaseMock.update).toHaveBeenCalledWith(updates);
    expect(result.data.title).toBe('Updated Title');
  });
});
```

### DELETE

```typescript
describe('DELETE operations', () => {
  it('should mock delete', async () => {
    supabaseMock.eq = jest.fn().mockResolvedValue({
      error: null
    });

    await supabaseMock
      .from('courses')
      .delete()
      .eq('id', '1');

    expect(supabaseMock.delete).toHaveBeenCalled();
    expect(supabaseMock.eq).toHaveBeenCalledWith('id', '1');
  });
});
```

---

## Authentication Mocking

```typescript
describe('Auth mocking', () => {
  it('should mock getSession', async () => {
    const mockSession = {
      access_token: 'token-123',
      user: {
        id: 'user-123',
        email: 'test@example.com'
      }
    };

    supabaseMock.auth.getSession.mockResolvedValue({
      data: { session: mockSession },
      error: null
    });

    const { data } = await supabaseMock.auth.getSession();

    expect(data.session).toEqual(mockSession);
  });

  it('should mock signIn', async () => {
    const mockUser = {
      id: 'user-123',
      email: 'test@example.com'
    };

    supabaseMock.auth.signIn.mockResolvedValue({
      data: { user: mockUser, session: {} as any },
      error: null
    });

    const result = await supabaseMock.auth.signIn({
      email: 'test@example.com',
      password: 'password123'
    });

    expect(result.data.user).toEqual(mockUser);
  });

  it('should mock auth state change', () => {
    const callback = jest.fn();

    supabaseMock.auth.onAuthStateChange.mockImplementation((cb) => {
      callback.mockImplementation(cb);
      return { data: { subscription: { unsubscribe: jest.fn() } } };
    });

    supabaseMock.auth.onAuthStateChange(callback);

    // Simulate auth change
    callback('SIGNED_IN', { user: { id: 'user-123' } });

    expect(callback).toHaveBeenCalledWith('SIGNED_IN', expect.any(Object));
  });
});
```

---

## Real-time Mocking

```typescript
describe('Real-time mocking', () => {
  let mockChannel: any;

  beforeEach(() => {
    mockChannel = {
      on: jest.fn().mockReturnThis(),
      subscribe: jest.fn(),
      unsubscribe: jest.fn()
    };

    supabaseMock.channel = jest.fn().mockReturnValue(mockChannel);
  });

  it('should mock channel subscription', () => {
    const callback = jest.fn();

    supabaseMock.channel('grades-channel')
      .on('postgres_changes', { event: 'INSERT' }, callback)
      .subscribe();

    expect(supabaseMock.channel).toHaveBeenCalledWith('grades-channel');
    expect(mockChannel.on).toHaveBeenCalledWith(
      'postgres_changes',
      { event: 'INSERT' },
      callback
    );
    expect(mockChannel.subscribe).toHaveBeenCalled();
  });

  it('should simulate INSERT event', () => {
    let insertCallback: any;

    mockChannel.on.mockImplementation((event, config, callback) => {
      if (config.event === 'INSERT') {
        insertCallback = callback;
      }
      return mockChannel;
    });

    supabaseMock.channel('grades')
      .on('postgres_changes', { event: 'INSERT' }, jest.fn())
      .subscribe();

    // Simulate INSERT
    const newGrade = { id: '1', score: 95 };
    insertCallback({ new: newGrade });

    expect(insertCallback).toHaveBeenCalled();
  });

  it('should mock unsubscribe', () => {
    const channel = supabaseMock.channel('test');

    channel.on('postgres_changes', { event: '*' }, jest.fn()).subscribe();
    channel.unsubscribe();

    expect(mockChannel.unsubscribe).toHaveBeenCalled();
  });
});
```

---

## Error Mocking

```typescript
describe('Error scenarios', () => {
  it('should mock not found error', async () => {
    const error = {
      code: 'PGRST116',
      message: 'Row not found'
    };

    supabaseMock.single.mockResolvedValue({
      data: null,
      error
    });

    const result = await supabaseMock
      .from('courses')
      .select('*')
      .eq('id', 'invalid-id')
      .single();

    expect(result.error).toEqual(error);
  });

  it('should mock RLS policy error', async () => {
    const error = {
      code: '42501',
      message: 'new row violates row-level security policy'
    };

    supabaseMock.single.mockResolvedValue({
      data: null,
      error
    });

    const result = await supabaseMock
      .from('courses')
      .insert({ title: 'Unauthorized' })
      .select()
      .single();

    expect(result.error.code).toBe('42501');
  });

  it('should mock network error', async () => {
    supabaseMock.single.mockRejectedValue(new Error('Network error'));

    await expect(
      supabaseMock.from('courses').select('*').single()
    ).rejects.toThrow('Network error');
  });
});
```

---

## Pagination Mocking

```typescript
describe('Pagination', () => {
  it('should mock paginated query', async () => {
    const mockData = [
      { id: '1', title: 'Course 1' },
      { id: '2', title: 'Course 2' }
    ];

    supabaseMock.range = jest.fn().mockReturnThis();
    supabaseMock.order = jest.fn().mockResolvedValue({
      data: mockData,
      error: null,
      count: 100
    });

    const result = await supabaseMock
      .from('courses')
      .select('*', { count: 'exact' })
      .range(0, 11)
      .order('created_at', { ascending: false });

    expect(supabaseMock.range).toHaveBeenCalledWith(0, 11);
    expect(result.count).toBe(100);
  });
});
```

---

## Storage Mocking

```typescript
describe('Storage mocking', () => {
  it('should mock file upload', async () => {
    const mockStorage = {
      upload: jest.fn().mockResolvedValue({
        data: { path: 'uploads/file.pdf' },
        error: null
      }),
      getPublicUrl: jest.fn().mockReturnValue({
        data: { publicUrl: 'https://example.com/file.pdf' }
      })
    };

    supabaseMock.storage.from = jest.fn().mockReturnValue(mockStorage);

    const bucket = supabaseMock.storage.from('assignments');
    const result = await bucket.upload('file.pdf', new Blob());

    expect(result.data.path).toBe('uploads/file.pdf');
  });
});
```

---

## Advanced Mock Factory

```typescript
// test/mocks/supabase-factory.ts
export class SupabaseMockFactory {
  private mockData: Map<string, any[]> = new Map();

  /**
   * Seed mock data for a table
   */
  seed(table: string, data: any[]) {
    this.mockData.set(table, data);
    return this;
  }

  /**
   * Create mock that returns seeded data
   */
  createMock() {
    const mock = createSupabaseMock();

    mock.single.mockImplementation(async () => {
      // Extract table name from call stack
      const table = mock.from.mock.calls[mock.from.mock.calls.length - 1][0];
      const data = this.mockData.get(table) || [];

      return {
        data: data.length > 0 ? data[0] : null,
        error: null
      };
    });

    return mock;
  }

  /**
   * Create mock with error
   */
  createMockWithError(errorCode: string, message: string) {
    const mock = createSupabaseMock();

    mock.single.mockResolvedValue({
      data: null,
      error: { code: errorCode, message }
    });

    return mock;
  }
}

// Usage
const factory = new SupabaseMockFactory()
  .seed('courses', [
    { id: '1', title: 'Course 1' },
    { id: '2', title: 'Course 2' }
  ]);

const supabaseMock = factory.createMock();
```

---

## Key Points

### Setup
- ✅ Create reusable mock factory
- ✅ Reset mocks in beforeEach
- ✅ Mock return values, not implementation
- ✅ Use mockReturnThis() for chaining

### Realistic Mocking
- ✅ Include all fields in mock data
- ✅ Use realistic IDs and timestamps
- ✅ Mock both data and error
- ✅ Test error scenarios

### Testing
- ✅ Verify method calls
- ✅ Check call arguments
- ✅ Test async operations
- ✅ Mock real-time events

### Best Practices
- ✅ Keep mocks simple
- ✅ Don't mock what you don't use
- ✅ Test error paths
- ❌ Don't mock the entire Supabase API
