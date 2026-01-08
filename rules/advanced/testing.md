# Testing Standards

> **Comprehensive testing practices and standards**

Good tests enable confident refactoring and catch bugs early. These rules ensure quality testing.

---

## Core Testing Principles

### 1. Test Behavior, Not Implementation
- Test what the code does, not how
- Tests should enable refactoring
- Focus on user-facing behavior
- Don't test implementation details

### 2. Write Maintainable Tests
- Clear test names
- Simple test structure
- Minimal setup/teardown
- Easy to understand

### 3. Test Critical Paths
- Test happy paths
- Test error cases
- Test edge cases
- Test integration points

### 4. Fast and Reliable
- Tests should run quickly
- Tests should be deterministic
- Avoid flaky tests
- Isolate tests appropriately

---

## Test Types

### Unit Tests
- Test individual functions/components
- Fast and isolated
- Mock external dependencies
- Test behavior, not implementation

### Integration Tests
- Test component interactions
- Test API integrations
- Test database operations
- Test real workflows

### End-to-End Tests
- Test complete user flows
- Test critical paths
- Use sparingly (slower, more brittle)
- Focus on important flows

---

## Test Structure

### Arrange-Act-Assert Pattern
```javascript
test('should calculate total price', () => {
  // Arrange
  const items = [{ price: 10 }, { price: 20 }];
  
  // Act
  const total = calculateTotal(items);
  
  // Assert
  expect(total).toBe(30);
});
```

### Test Naming
- Describe what is being tested
- Include expected behavior
- Be specific and clear
- Use consistent naming

**Good:**
```javascript
test('should return error when email is invalid')
test('should authenticate user with valid credentials')
```

**Bad:**
```javascript
test('test 1')
test('user test')
test('it works')
```

---

## Test Coverage

### Coverage Goals
- Aim for good coverage, not 100%
- Focus on critical paths
- Test error cases
- Test edge cases

### What to Test
- Business logic
- Error handling
- Edge cases
- Integration points

### What Not to Test
- Third-party library code
- Framework code
- Trivial code
- Implementation details

---

## Mocking and Stubbing

### When to Mock
- External services
- Database operations (in unit tests)
- Network requests
- File system operations
- Time-dependent code

### Mock Best Practices
- Mock at boundaries
- Don't over-mock
- Use real implementations when possible
- Keep mocks simple

### Mock Patterns
- Mock external dependencies
- Use dependency injection
- Create test doubles
- Verify interactions when needed

---

## Test Data

### Test Data Management
- Use factories for test data
- Create realistic test data
- Keep test data minimal
- Use fixtures when appropriate

### Test Isolation
- Tests should not depend on each other
- Clean up test data
- Use transactions when possible
- Reset state between tests

---

## Error Testing

### Test Error Cases
- Invalid inputs
- Network failures
- Database errors
- Authentication failures
- Authorization failures

### Error Assertions
- Verify error messages
- Check error types
- Test error handling
- Ensure errors are handled gracefully

---

## Performance Testing

### When to Performance Test
- Critical performance paths
- After optimizations
- Under load
- Resource-intensive operations

### Performance Test Approach
- Measure baseline
- Test under load
- Identify bottlenecks
- Verify improvements

---

## Test Maintenance

### Keep Tests Updated
- Update tests when requirements change
- Refactor tests when code refactors
- Remove obsolete tests
- Keep tests relevant

### Test Quality
- Review test quality
- Refactor tests
- Improve test clarity
- Maintain test coverage

---

## Testing Anti-Patterns

### ❌ Testing Implementation Details
- Testing internal methods
- Testing private functions
- Over-specifying behavior
- Tests that break on refactoring

### ❌ Brittle Tests
- Tests that break easily
- Over-mocking
- Testing too much
- Flaky tests

### ❌ No Tests
- Skipping tests "for now"
- Assuming code works
- Manual testing only
- Ignoring test coverage

### ❌ Slow Tests
- Tests that take too long
- Not isolating tests
- Unnecessary setup
- Testing too much in one test

---

## Testing Checklist

When writing tests:
- [ ] Test behavior, not implementation
- [ ] Clear test names
- [ ] Test critical paths
- [ ] Test error cases
- [ ] Tests are fast
- [ ] Tests are isolated
- [ ] Good test coverage
- [ ] Tests are maintainable

---

**Next**: [refactoring.md](refactoring.md) - Refactoring rules
