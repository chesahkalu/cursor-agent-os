# TypeScript Rules

> **TypeScript-specific patterns and best practices**

These rules extend core coding standards with TypeScript-specific guidance.

---

## Type Safety

### Use Types Explicitly
- Define types for function parameters and returns
- Use interfaces for object shapes
- Prefer `interface` over `type` for extensibility
- Export types for reuse

### Avoid `any`
- Don't use `any` unless absolutely necessary
- Use `unknown` when type is truly unknown
- Use type assertions sparingly
- Prefer type guards over assertions

### Type Inference
- Let TypeScript infer types when obvious
- Be explicit for public APIs
- Use `const` assertions for literal types
- Leverage type inference appropriately

---

## Type Definitions

### Interfaces vs Types
- Use `interface` for object shapes (preferred)
- Use `type` for unions, intersections, computed types
- Use `interface` for extensibility
- Use `type` for complex type operations

### Generic Types
- Use generics for reusable code
- Provide meaningful generic names
- Constrain generics when appropriate
- Document generic constraints

### Utility Types
- Use built-in utility types (`Partial`, `Pick`, `Omit`, etc.)
- Create custom utility types when needed
- Leverage mapped types appropriately
- Use conditional types when useful

---

## Code Patterns

### Function Types
- Define function types explicitly
- Use function overloads when appropriate
- Prefer arrow functions for callbacks
- Use `void` for functions that don't return

### Optional Properties
- Use `?` for optional properties
- Provide defaults when appropriate
- Handle undefined explicitly
- Use optional chaining (`?.`) appropriately

### Null Safety
- Use `null` and `undefined` explicitly
- Handle null/undefined cases
- Use nullish coalescing (`??`) appropriately
- Prefer non-null assertions (`!`) sparingly

---

## Module System

### Imports/Exports
- Use ES modules (`import`/`export`)
- Use named exports for multiple exports
- Use default exports sparingly
- Organize imports logically

### Type-Only Imports
- Use `import type` for type-only imports
- Separate type and value imports
- Reduce bundle size with type-only imports
- Use `import type` when appropriate

---

## TypeScript-Specific Patterns

### Enums
- Use `const enum` for performance when appropriate
- Prefer union types over enums when possible
- Use string enums for better debugging
- Document enum values

### Discriminated Unions
- Use discriminated unions for type narrowing
- Add discriminant properties
- Leverage type narrowing
- Improve type safety

### Type Guards
- Create type guard functions
- Use `is` return type
- Narrow types safely
- Improve type inference

---

## Best Practices

### Type Definitions
- Keep types close to usage
- Create shared types in `types` directory
- Export types for reuse
- Document complex types

### Compiler Options
- Use strict mode (`strict: true`)
- Enable `noImplicitAny`
- Use `strictNullChecks`
- Configure appropriately for project

### Code Organization
- Separate types from implementation
- Use barrel exports (`index.ts`)
- Organize types logically
- Keep types maintainable

---

## Anti-Patterns

### ❌ Overusing `any`
- Using `any` to bypass type checking
- Not fixing type errors properly
- Losing type safety benefits

### ❌ Type Assertions Everywhere
- Using `as` too frequently
- Asserting without validation
- Bypassing type system

### ❌ Ignoring Type Errors
- Using `@ts-ignore` unnecessarily
- Not fixing type errors
- Deferring type fixes

---

## Examples

### ✅ Good TypeScript
```typescript
interface User {
  id: string;
  name: string;
  email: string;
}

function getUser(id: string): Promise<User> {
  return fetch(`/api/users/${id}`).then(res => res.json());
}
```

### ❌ Poor TypeScript
```typescript
function getUser(id: any): any {
  return fetch(`/api/users/${id}`).then(res => res.json());
}
```

---

**Next**: [commands.md](commands.md) - TypeScript-specific commands
