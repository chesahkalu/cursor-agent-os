# Command Usage Guide

> **How to use commands effectively**

This guide explains how to use commands to work more effectively with your AI agent.

---

## Understanding Commands

Commands are patterns the agent recognizes to perform specific tasks:
- **Natural language**: You can use natural language
- **Explicit commands**: You can be more explicit
- **Combinations**: You can combine commands

---

## Command Categories

### Core Commands
Essential daily workflows:
- `git-commit`: Create git commits
- `scaffold-component`: Create components
- `create-file`: Create files

### Planning Commands
Architecture and planning:
- `plan-feature`: Plan features
- `plan-architecture`: Design systems
- `plan-refactor`: Plan refactoring

### Implementation Commands
Building features:
- `implement-feature`: Build features
- `implement-component`: Create components
- `implement-api`: Build APIs

### Refactoring Commands
Code improvement:
- `refactor-code`: Refactor code
- `refactor-performance`: Optimize performance

### Audit Commands
Code review:
- `audit-code`: Review code quality
- `audit-security`: Security review
- `audit-performance`: Performance analysis

---

## Using Commands

### Natural Language
You can use natural language:
```
"Create a git commit for these changes"
"Plan the user authentication feature"
"Refactor this component to be more maintainable"
```

### Explicit Commands
You can be more explicit:
```
"Use the git-commit command to commit these changes"
"Use plan-feature to plan the authentication system"
```

### Command Combinations
Combine commands:
```
"Plan the authentication feature, then implement it step by step"
"Refactor this code and then write tests for it"
```

---

## Common Workflows

### Starting a New Feature
1. **Plan**: "Plan the user profile feature"
2. **Review**: Review the plan
3. **Implement**: "Implement the user profile feature"
4. **Test**: "Write tests for the user profile"

### Refactoring
1. **Plan**: "Plan refactoring the UserService"
2. **Refactor**: "Refactor the UserService"
3. **Verify**: "Run tests to verify refactoring"

### Code Review
1. **Audit**: "Audit this code for quality issues"
2. **Review**: Review findings
3. **Fix**: Address issues found

---

## Command Best Practices

### Be Specific
- Specify what you want clearly
- Include relevant context
- Mention constraints or preferences

### Use Appropriate Commands
- Use planning commands for planning
- Use implementation commands for building
- Use audit commands for review

### Combine Commands
- Chain related commands
- Plan before implementing
- Audit after implementing

---

## Examples

### Git Workflow
```
"Review the git diff, create a commit with a clear message, and push to origin"
```

### Component Creation
```
"Create a UserCard component that displays user name, email, and avatar. 
Include TypeScript types and basic styling."
```

### Feature Implementation
```
"Plan the notification system, then implement it step by step with tests"
```

### Code Review
```
"Audit this authentication code for security issues and code quality problems"
```

---

## Stack-Specific Commands

### TypeScript
- `generate-types`: Generate TypeScript types
- `fix-types`: Fix type errors
- `improve-types`: Enhance type safety

### React/Next.js
- `create-component`: Create React components
- `create-hook`: Create custom hooks
- `optimize-component`: Optimize performance

### Python
- `add-type-hints`: Add type hints
- `refactor-pythonic`: Make code Pythonic
- `add-docstrings`: Add documentation

### Node Backend
- `create-api-endpoint`: Create API endpoints
- `create-middleware`: Create middleware
- `create-service`: Create service layer

---

## Command Reference

See [commands/](../commands/) directory for:
- Complete command definitions
- Usage examples
- Expected behaviors
- Constraints

---

**See Also**: [advanced-topics.md](advanced-topics.md) - Advanced usage patterns
