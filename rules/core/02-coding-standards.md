# Coding Standards

> **Language-agnostic principles for writing maintainable code**

These standards apply regardless of programming language or framework. They focus on readability, maintainability, and code quality.

---

## Core Standards

### 1. Readability First
- Code should be readable by someone unfamiliar with it
- Prefer clarity over cleverness
- Use meaningful names that reveal intent
- Structure code logically

### 2. Self-Documenting Code
- Code should explain itself through naming and structure
- Comments explain **why**, not **what**
- Use type systems when available
- Make assumptions explicit

### 3. Small, Focused Functions
- Functions should do one thing well
- Keep functions small and focused
- Avoid deep nesting
- Extract complex logic into separate functions

### 4. Explicit Over Implicit
- Make behavior obvious from reading the code
- Avoid magic numbers and strings
- Use constants for configuration
- Make dependencies explicit

### 5. Error Handling
- Handle errors explicitly
- Fail fast and fail clearly
- Provide meaningful error messages
- Don't swallow errors silently

---

## Naming Conventions

### Variables and Functions
- Use descriptive names that reveal purpose
- Prefer verb phrases for functions: `getUser`, `calculateTotal`
- Prefer noun phrases for variables: `userCount`, `totalPrice`
- Avoid abbreviations unless universally understood
- Use consistent naming patterns throughout

**Good:**
```javascript
function calculateTotalPrice(items) { ... }
const userCount = getActiveUsers().length;
```

**Bad:**
```javascript
function calc(items) { ... }
const uc = getUsers().length;
```

### Classes and Types
- Use PascalCase for classes and types
- Names should be nouns representing what they are
- Be specific: `UserProfile` not `Profile`

**Good:**
```typescript
class UserAuthenticationService { ... }
interface PaymentProcessor { ... }
```

**Bad:**
```typescript
class Auth { ... }
interface Processor { ... }
```

### Constants
- Use UPPER_SNAKE_CASE for constants
- Group related constants together
- Use descriptive names

**Good:**
```javascript
const MAX_RETRY_ATTEMPTS = 3;
const DEFAULT_TIMEOUT_MS = 5000;
```

**Bad:**
```javascript
const max = 3;
const timeout = 5000;
```

---

## Function Design

### Single Responsibility
Each function should have one clear purpose.

**Good:**
```javascript
function validateEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

function sendWelcomeEmail(email) {
  // Send email logic
}
```

**Bad:**
```javascript
function validateAndSendEmail(email) {
  if (/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    // Send email logic
  }
}
```

### Function Size
- Keep functions small (ideally under 20 lines)
- If a function is doing too much, extract logic
- Long functions are harder to test and maintain

### Parameters
- Limit parameters (ideally 3 or fewer)
- Use objects for multiple related parameters
- Make optional parameters explicit

**Good:**
```javascript
function createUser({ name, email, role = 'user' }) {
  // ...
}
```

**Bad:**
```javascript
function createUser(name, email, role, isActive, createdAt, updatedAt) {
  // ...
}
```

---

## Code Organization

### File Structure
- One main concept per file
- Group related functionality together
- Keep files focused and reasonably sized
- Use consistent file naming conventions

### Import Organization
- Group imports logically
- External dependencies first
- Internal modules second
- Use consistent ordering

**Good:**
```javascript
// External dependencies
import React from 'react';
import { useQuery } from 'react-query';

// Internal modules
import { UserService } from '../services/UserService';
import { UserCard } from '../components/UserCard';
```

### Logical Flow
- Order code logically: imports → constants → types → functions → exports
- Related code should be close together
- Dependencies should flow downward

---

## Error Handling

### Explicit Error Handling
Always handle errors explicitly. Don't ignore them.

**Good:**
```javascript
async function fetchUser(id) {
  try {
    const response = await api.get(`/users/${id}`);
    return response.data;
  } catch (error) {
    if (error.status === 404) {
      throw new UserNotFoundError(`User ${id} not found`);
    }
    throw new Error(`Failed to fetch user: ${error.message}`);
  }
}
```

**Bad:**
```javascript
async function fetchUser(id) {
  const response = await api.get(`/users/${id}`);
  return response.data; // What if this fails?
}
```

### Error Messages
- Provide meaningful error messages
- Include relevant context
- Use consistent error types
- Don't expose internal details to users

### Fail Fast
- Validate inputs early
- Check preconditions before processing
- Return early when conditions aren't met

**Good:**
```javascript
function processPayment(amount, currency) {
  if (amount <= 0) {
    throw new Error('Amount must be positive');
  }
  if (!SUPPORTED_CURRENCIES.includes(currency)) {
    throw new Error(`Unsupported currency: ${currency}`);
  }
  // Process payment...
}
```

---

## Comments and Documentation

### When to Comment
- Explain **why**, not **what**
- Document non-obvious logic
- Clarify complex algorithms
- Note assumptions and constraints
- Document public APIs

**Good:**
```javascript
// Use binary search because the array is sorted and large (10k+ items)
function findUser(users, userId) {
  // Binary search implementation...
}
```

**Bad:**
```javascript
// This function finds a user
function findUser(users, userId) {
  // Loop through users
  for (const user of users) {
    // Check if user id matches
    if (user.id === userId) {
      // Return the user
      return user;
    }
  }
}
```

### Self-Documenting Code
Prefer code that explains itself:

**Good:**
```javascript
const isUserActive = user.status === 'active' && !user.suspended;
if (isUserActive) {
  sendNotification(user);
}
```

**Bad:**
```javascript
// Check if user is active and not suspended, then send notification
if (user.status === 'active' && !user.suspended) {
  sendNotification(user);
}
```

---

## Code Duplication

### DRY Principle
- Don't Repeat Yourself
- Extract common logic into reusable functions
- But avoid premature abstraction

### When to Extract
- Same logic appears 3+ times
- Logic is complex enough to benefit from extraction
- Logic represents a distinct concept

### When Not to Extract
- Logic appears only twice and is simple
- Extraction would make code less readable
- Logic is likely to diverge soon

---

## Complexity Management

### Cyclomatic Complexity
- Keep functions simple
- Avoid deep nesting (max 3-4 levels)
- Use early returns to reduce nesting
- Extract complex conditions into named functions

**Good:**
```javascript
function canAccessResource(user, resource) {
  if (!user.isAuthenticated) return false;
  if (user.isAdmin) return true;
  return user.ownsResource(resource);
}
```

**Bad:**
```javascript
function canAccessResource(user, resource) {
  if (user.isAuthenticated) {
    if (user.isAdmin) {
      return true;
    } else {
      if (user.ownsResource(resource)) {
        return true;
      } else {
        return false;
      }
    }
  } else {
    return false;
  }
}
```

---

## Type Safety

### Use Type Systems
- Prefer typed languages when possible
- Use type annotations even in dynamic languages
- Leverage type inference appropriately
- Make types explicit for public APIs

### Type Definitions
- Define types for complex data structures
- Use interfaces for object shapes
- Prefer union types over `any`
- Document type constraints

---

## Performance Considerations

### Don't Optimize Prematurely
- Write clear, correct code first
- Optimize when there's a measured performance problem
- Profile before optimizing

### Common Optimizations
- Avoid unnecessary computations in loops
- Cache expensive operations
- Use appropriate data structures
- Lazy load when appropriate

---

## Testing Considerations

### Testable Code
- Write code that's easy to test
- Avoid hidden dependencies
- Use dependency injection
- Keep functions pure when possible

### Test Structure
- One assertion per test (when possible)
- Test behavior, not implementation
- Use descriptive test names
- Keep tests simple and focused

---

## Code Review Checklist

Before submitting code, verify:
- [ ] Code is readable and self-documenting
- [ ] Functions are small and focused
- [ ] Error handling is explicit
- [ ] Names are descriptive
- [ ] No obvious code duplication
- [ ] Comments explain why, not what
- [ ] Code follows project conventions
- [ ] Edge cases are handled

---

## Examples

### ✅ Excellent Code
```javascript
const MAX_RETRY_ATTEMPTS = 3;
const RETRY_DELAY_MS = 1000;

async function fetchWithRetry(url, options = {}) {
  for (let attempt = 1; attempt <= MAX_RETRY_ATTEMPTS; attempt++) {
    try {
      const response = await fetch(url, options);
      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }
      return await response.json();
    } catch (error) {
      if (attempt === MAX_RETRY_ATTEMPTS) {
        throw new Error(`Failed after ${MAX_RETRY_ATTEMPTS} attempts: ${error.message}`);
      }
      await delay(RETRY_DELAY_MS * attempt);
    }
  }
}
```

### ❌ Poor Code
```javascript
async function get(url, opts) {
  let tries = 0;
  while (tries < 3) {
    tries++;
    try {
      const r = await fetch(url, opts);
      return r.json();
    } catch (e) {
      if (tries === 3) throw e;
      await new Promise(r => setTimeout(r, 1000 * tries));
    }
  }
}
```

---

**Next**: [03-architecture.md](03-architecture.md) - Architecture principles
