# Python Rules

> **Pythonic code patterns and best practices**

These rules extend core standards with Python-specific guidance.

---

## Pythonic Code

### Follow PEP 8
- Use 4 spaces for indentation
- Limit line length to 88-100 characters
- Use meaningful variable names
- Follow naming conventions

### Pythonic Patterns
- Use list comprehensions appropriately
- Prefer `enumerate()` over range(len())
- Use context managers (`with` statements)
- Leverage Python's built-in functions

### Idiomatic Python
- Use `is` for None comparisons
- Use `==` for value comparisons
- Prefer f-strings for formatting
- Use `pathlib` for file paths

---

## Type Hints

### Use Type Hints
- Add type hints to function signatures
- Use `typing` module for complex types
- Use `Optional` for nullable types
- Document complex types

### Type Hint Patterns
- Use `List[Type]` for lists
- Use `Dict[Key, Value]` for dictionaries
- Use `Union` for multiple types
- Use `Optional[Type]` for nullable

---

## Error Handling

### Exception Handling
- Use specific exceptions
- Don't catch all exceptions (`except:`)
- Provide meaningful error messages
- Use `finally` for cleanup

### Exception Patterns
- Raise exceptions, don't return error codes
- Use custom exceptions when appropriate
- Document exceptions in docstrings
- Handle exceptions at appropriate level

---

## Async/Await

### Async Patterns
- Use `async`/`await` for async code
- Use `asyncio` appropriately
- Handle async errors properly
- Use async context managers

### Async Best Practices
- Don't mix sync and async unnecessarily
- Use `asyncio.gather()` for concurrent operations
- Handle cancellation appropriately
- Use appropriate async libraries

---

## Code Organization

### Module Structure
- Use `__init__.py` appropriately
- Organize code logically
- Use packages for larger projects
- Keep modules focused

### Imports
- Group imports: stdlib, third-party, local
- Use absolute imports
- Avoid `from module import *`
- Import only what's needed

---

## Documentation

### Docstrings
- Use docstrings for all functions/classes
- Follow Google or NumPy style
- Document parameters and returns
- Include examples when helpful

### Type Documentation
- Use type hints with docstrings
- Document complex types
- Explain type constraints
- Provide usage examples

---

## Testing

### Test Structure
- Use `pytest` for testing
- Organize tests in `tests/` directory
- Use fixtures appropriately
- Name tests descriptively

### Test Patterns
- Use `pytest.fixture` for setup
- Use parametrize for multiple cases
- Mock external dependencies
- Test edge cases

---

## Examples

### ✅ Pythonic Code
```python
from typing import List, Optional

def get_users(active_only: bool = True) -> List[dict]:
    """Get users, optionally filtered by active status."""
    users = fetch_users()
    if active_only:
        return [u for u in users if u['active']]
    return users
```

### ❌ Non-Pythonic Code
```python
def get_users(active_only=True):
    users = fetch_users()
    result = []
    for i in range(len(users)):
        if active_only:
            if users[i]['active']:
                result.append(users[i])
        else:
            result.append(users[i])
    return result
```

---

**Next**: [commands.md](commands.md) - Python-specific commands
