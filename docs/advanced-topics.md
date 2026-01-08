# Advanced Topics

> **Power-user patterns and advanced usage**

This guide covers advanced patterns for experienced users who want to maximize their use of Cursor Agent OS.

---

## Custom Rule Creation

### Creating Domain-Specific Rules
Create rules specific to your domain:

```markdown
## E-Commerce Specific
- Payment processing must be atomic
- Inventory updates must be validated
- Order states must be managed correctly
- Cart operations must be idempotent
```

### Creating Team-Specific Rules
Rules for your team's preferences:

```markdown
## Team Conventions
- Use our internal component library
- Follow our API versioning strategy
- Use our error handling patterns
```

---

## Advanced Command Patterns

### Command Chaining
Chain multiple commands:
```
"Plan the feature, implement it, write tests, and create a commit"
```

### Conditional Commands
Execute conditionally:
```
"If tests pass, create a git commit"
"After implementing, audit the code"
```

### Batch Operations
Process multiple items:
```
"Create components for UserCard, UserList, and UserDetail"
"Refactor all service files to use the new pattern"
```

---

## Rule Inheritance

### Base Rules
Create base rules that other rules extend:
```markdown
## Base Rules
[Core rules here]

## Project Extensions
[Project-specific extensions]
```

### Rule Overrides
Override general rules with specific ones:
```markdown
## General Rule
- Use standard patterns

## Exception for This Project
- Use our custom pattern for authentication
```

---

## Performance Optimization

### Rule Performance
- Keep rules concise
- Avoid redundant rules
- Organize rules logically
- Review rule effectiveness

### Command Performance
- Use specific commands
- Combine commands efficiently
- Avoid unnecessary steps
- Streamline workflows

---

## Team Collaboration

### Shared Rules
- Store `.cursorrules` in repository
- Version control rules
- Review rules together
- Update rules collaboratively

### Rule Documentation
- Document custom rules
- Explain rule purposes
- Provide examples
- Keep documentation updated

---

## Advanced Customization

### Dynamic Rules
Use comments to make rules conditional:
```markdown
## Development Mode
- More verbose explanations
- Ask more questions

## Production Mode
- Concise communication
- Autonomous decisions
```

### Rule Templates
Create templates for common scenarios:
- New feature template
- Refactoring template
- Bug fix template

---

## Integration Patterns

### CI/CD Integration
- Validate rules in CI
- Test rule compliance
- Enforce standards
- Report violations

### IDE Integration
- Use with other tools
- Combine with linters
- Integrate with formatters
- Work with type checkers

---

## Best Practices

### Rule Maintenance
- Review rules regularly
- Remove unused rules
- Update based on learnings
- Keep rules relevant

### Command Optimization
- Learn command patterns
- Create custom workflows
- Optimize common tasks
- Share with team

---

## Examples

### Custom Workflow
```
"Plan feature → Implement → Test → Refactor → Audit → Commit"
```

### Domain-Specific Rules
```markdown
## Healthcare Application Rules
- HIPAA compliance required
- Audit all data access
- Encrypt sensitive data
- Log all operations
```

### Team-Specific Patterns
```markdown
## Our Team's Patterns
- Use our design tokens
- Follow our component patterns
- Use our API conventions
```

---

**See Also**: 
- [Getting Started](getting-started.md) - Basic usage
- [Rule Composition](rule-composition.md) - Combining rules
- [Command Usage](command-usage.md) - Using commands
