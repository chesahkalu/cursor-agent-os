# Node Backend Rules

> **Node.js backend best practices and patterns**

These rules extend core standards with Node.js backend-specific guidance.

---

## API Design

### RESTful Principles
- Use standard HTTP methods
- Resource-based URLs
- Consistent response formats
- Appropriate status codes

### API Structure
- Version APIs (`/api/v1/`)
- Group related endpoints
- Use consistent naming
- Document APIs

### Request/Response
- Validate all inputs
- Use consistent response format
- Handle errors appropriately
- Return appropriate status codes

---

## Error Handling

### Error Patterns
- Use appropriate error types
- Provide meaningful error messages
- Use consistent error format
- Log errors appropriately

### Error Middleware
- Centralize error handling
- Use error middleware
- Handle async errors properly
- Provide user-friendly messages

---

## Middleware

### Middleware Patterns
- Use middleware for cross-cutting concerns
- Order middleware correctly
- Keep middleware focused
- Reuse middleware when possible

### Common Middleware
- Authentication middleware
- Validation middleware
- Error handling middleware
- Logging middleware

---

## Database

### Query Patterns
- Use parameterized queries
- Avoid N+1 queries
- Use transactions when needed
- Handle connection errors

### ORM Usage
- Use ORM appropriately
- Understand ORM limitations
- Optimize queries
- Use raw queries when needed

---

## Async/Await

### Async Patterns
- Use async/await (not callbacks)
- Handle errors properly
- Use Promise.all for concurrent operations
- Handle timeouts appropriately

### Error Handling
- Use try/catch for async code
- Handle promise rejections
- Don't swallow errors
- Log errors appropriately

---

## Security

### Input Validation
- Validate all inputs
- Sanitize user data
- Use validation libraries
- Validate on server always

### Authentication
- Use secure authentication
- Implement proper session management
- Use secure token storage
- Protect sensitive endpoints

---

## Code Organization

### Project Structure
- Organize by features or layers
- Separate routes, controllers, services
- Keep structure consistent
- Use clear naming

### Module Organization
- One concept per module
- Export clearly
- Use barrel exports appropriately
- Keep modules focused

---

## Examples

### ✅ Good API Endpoint
```typescript
router.post('/api/users', async (req, res) => {
  try {
    const userData = validateUserInput(req.body);
    const user = await userService.createUser(userData);
    res.status(201).json({ data: user });
  } catch (error) {
    handleError(error, req, res);
  }
});
```

### ❌ Poor API Endpoint
```typescript
router.post('/api/users', (req, res) => {
  const user = db.users.create(req.body);
  res.json(user);
});
```

---

**Next**: [commands.md](commands.md) - Node backend-specific commands
