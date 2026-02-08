# Rule: Coding Style

**Priority:** MEDIUM - Enforced for code consistency.

## Purpose

Maintain consistent, readable code across all repositories. Clean code reduces bugs and speeds up development.

---

## Rules

### 1. Naming Conventions

| Type | Convention | Example |
|------|------------|---------|
| **Classes** | PascalCase | `UserService`, `GameEngine` |
| **Functions/Methods** | camelCase | `getUserById`, `calculatePayout` |
| **Variables** | camelCase | `userName`, `isActive` |
| **Constants** | UPPER_SNAKE | `MAX_RETRIES`, `API_TIMEOUT` |
| **Files (TS/JS)** | kebab-case | `user-service.ts`, `game-engine.ts` |
| **Files (PHP)** | PascalCase | `UserService.php`, `GameEngine.php` |
| **Interfaces** | PascalCase, no prefix | `UserRepository`, NOT `IUserRepository` |
| **Types** | PascalCase | `GameState`, `OperatorConfig` |

```typescript
// GOOD
class UserService {
  private readonly maxRetries = 3;

  async getUserById(userId: string): Promise<User> {
    // ...
  }
}

// BAD
class user_service {
  private readonly MAX_RETRIES = 3;  // Should be const, not readonly

  async GetUserById(user_id: string): Promise<User> {  // Wrong casing
    // ...
  }
}
```

### 2. Code Organization

**File Structure:**
```
src/
├── domain/           # Business logic, entities
├── application/      # Use cases, services
├── infrastructure/   # External integrations
├── api/              # Controllers, routes
└── shared/           # Utilities, helpers
```

**Import Order:**
```typescript
// 1. External packages
import { Injectable } from '@nestjs/common';
import { Repository } from 'typeorm';

// 2. Internal modules (absolute paths)
import { UserEntity } from '@/domain/entities';
import { GameConfig } from '@/shared/config';

// 3. Relative imports
import { UserMapper } from './mappers';
```

### 3. Function Length

Keep functions focused:

| Guideline | Target |
|-----------|--------|
| Lines per function | < 30 |
| Parameters | ≤ 3 (use objects for more) |
| Cognitive complexity | < 10 |

```typescript
// BAD - Too many parameters
function createUser(name, email, age, role, department, manager, startDate) { ... }

// GOOD - Use object parameter
function createUser(params: CreateUserParams): User { ... }

interface CreateUserParams {
  name: string;
  email: string;
  age: number;
  role: UserRole;
  department?: string;
  manager?: string;
  startDate: Date;
}
```

### 4. Immutability First

Prefer immutable patterns:

```typescript
// BAD - Mutating input
function addItem(items: Item[], newItem: Item) {
  items.push(newItem);
  return items;
}

// GOOD - Return new array
function addItem(items: readonly Item[], newItem: Item): Item[] {
  return [...items, newItem];
}

// GOOD - Use readonly
interface GameState {
  readonly balance: number;
  readonly spins: readonly SpinResult[];
}
```

### 5. Error Handling

Use typed errors, not strings:

```typescript
// BAD
throw new Error('User not found');

// GOOD
class UserNotFoundError extends Error {
  constructor(public readonly userId: string) {
    super(`User not found: ${userId}`);
    this.name = 'UserNotFoundError';
  }
}

throw new UserNotFoundError(userId);
```

Handle errors explicitly:

```typescript
// BAD - Silent failure
try {
  await saveUser(user);
} catch (e) {
  console.log(e);
}

// GOOD - Explicit handling
try {
  await saveUser(user);
} catch (error) {
  if (error instanceof DuplicateEmailError) {
    return { success: false, error: 'Email already exists' };
  }
  throw error;  // Re-throw unexpected errors
}
```

### 6. Comments

**When to comment:**
- Complex algorithms
- Non-obvious business logic
- Workarounds with ticket references

**When NOT to comment:**
- Obvious code (self-documenting)
- TODOs without tickets
- Commented-out code

```typescript
// BAD - Obvious
// Check if user is active
if (user.isActive) { ... }

// GOOD - Explains WHY
// GLI-19 requires 5-year retention even for archived operators
if (operator.archivedAt && !isOlderThan5Years(operator.archivedAt)) {
  return retainOperatorData(operator);
}
```

### 7. Type Safety

Enable strict mode:

```json
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noImplicitReturns": true
  }
}
```

Avoid `any`:

```typescript
// BAD
function processData(data: any): any { ... }

// GOOD
function processData<T extends GameData>(data: T): ProcessedResult<T> { ... }
```

### 8. Async/Await

Prefer async/await over promises:

```typescript
// BAD - Promise chains
function getUser(id) {
  return fetchUser(id)
    .then(user => fetchOrders(user.id))
    .then(orders => ({ user, orders }))
    .catch(handleError);
}

// GOOD - async/await
async function getUser(id: string): Promise<UserWithOrders> {
  const user = await fetchUser(id);
  const orders = await fetchOrders(user.id);
  return { user, orders };
}
```

### 9. Dead Code

Remove all:
- Unused imports
- Commented-out code
- Unused functions
- Unreachable code

```bash
# Check for unused exports
npx ts-prune

# Check for unused dependencies
npx depcheck
```

---

## Enforcement

| Violation | Action |
|-----------|--------|
| `any` type usage | WARNING, fix before merge |
| Unused imports/variables | WARNING, auto-fix available |
| Function > 50 lines | WARNING, refactor suggested |
| Missing return type | WARNING on public APIs |
| Console.log in production | WARNING, must remove |

---

## Exceptions

- Generated code (Prisma, GraphQL)
- Test files (relaxed rules for mocks)
- Legacy code (document in PR, plan to fix)

Document exceptions in PR description with justification.
