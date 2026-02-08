# Rule: Testing

**Priority:** HIGH - Enforced for all production code.

## Purpose

Ensure code quality through comprehensive testing. Untested code is a liability.

---

## Rules

### 1. Coverage Requirements

| Code Type | Minimum Coverage |
|-----------|------------------|
| Business logic | 80% |
| API endpoints | 80% |
| Utilities/helpers | 70% |
| UI components | 60% |
| Infrastructure | 50% |

```bash
# Check coverage
npm run test:coverage
# or
./vendor/bin/phpunit --coverage-text
```

### 2. Test-Driven Development (TDD)

For new features, follow Red-Green-Refactor:

```
1. RED    - Write a failing test first
2. GREEN  - Write minimal code to pass
3. REFACTOR - Clean up while tests pass
```

**TDD is required for:**
- Bug fixes (test reproduces bug first)
- New API endpoints
- Business logic changes
- Security-sensitive code

### 3. Test Types Required

| Type | When Required | Coverage |
|------|---------------|----------|
| **Unit tests** | All business logic | Functions in isolation |
| **Integration tests** | API endpoints, DB operations | Component interactions |
| **E2E tests** | Critical user flows | Full system |

### 4. Test Quality Standards

```typescript
// BAD - Vague test name, no assertions
test('user works', () => {
  const user = new User();
  expect(user).toBeDefined();
});

// GOOD - Specific, meaningful assertions
describe('User', () => {
  describe('create', () => {
    it('should hash password before saving', async () => {
      const user = await User.create({
        email: 'test@example.com',
        password: 'plaintext'
      });
      expect(user.password).not.toBe('plaintext');
      expect(user.password).toMatch(/^\$2[aby]\$/); // bcrypt format
    });

    it('should reject duplicate emails', async () => {
      await User.create({ email: 'test@example.com', password: 'pass1' });
      await expect(
        User.create({ email: 'test@example.com', password: 'pass2' })
      ).rejects.toThrow('Email already exists');
    });
  });
});
```

### 5. Test Isolation

Tests must be:
- **Independent** - No shared state between tests
- **Repeatable** - Same result every run
- **Fast** - Unit tests < 100ms each

```typescript
// BAD - Tests depend on each other
let userId;
test('create user', () => { userId = createUser().id; });
test('get user', () => { getUser(userId); }); // Fails if run alone

// GOOD - Each test is independent
test('create user', () => {
  const user = createUser();
  expect(user.id).toBeDefined();
});

test('get user', () => {
  const user = createUser(); // Create own test data
  const found = getUser(user.id);
  expect(found.id).toBe(user.id);
});
```

### 6. Mock External Dependencies

```typescript
// Mock external APIs, databases in unit tests
jest.mock('./database', () => ({
  query: jest.fn().mockResolvedValue([{ id: 1, name: 'Test' }])
}));

// Use test database for integration tests
beforeAll(async () => {
  await db.migrate.latest();
});

afterAll(async () => {
  await db.destroy();
});
```

### 7. No .skip() or .only() in Commits

```typescript
// NEVER commit these
test.skip('broken test'); // Remove or fix
test.only('my test');     // Remove before commit
```

Pre-commit hook should block:
```bash
grep -r "\.only\|\.skip" --include="*.spec.ts" --include="*.test.ts"
```

---

## Enforcement

| Violation | Action |
|-----------|--------|
| Coverage < 80% | BLOCK merge to main |
| No tests for bug fix | BLOCK merge |
| .skip() or .only() in commit | BLOCK commit |
| Flaky tests | WARNING, must fix within 24h |

---

## Exceptions

- Prototype/spike code (must be labeled and not merged to main)
- Third-party generated code
- Configuration files

Document exceptions in PR description with justification.
