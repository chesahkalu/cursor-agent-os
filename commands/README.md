# Commands Overview

> **Structured command definitions for AI agent workflows**

This directory contains explicit command definitions that the agent should understand and follow. Each command defines intent, expected behavior, output format, and constraints.

---

## Command Categories

### 🟢 Core Commands
**[core-commands.md](core-commands.md)** - Essential workflows for daily development
- Git operations
- Project scaffolding
- Basic file operations
- Common development tasks

### 🟡 Planning Commands
**[planning-commands.md](planning-commands.md)** - Architecture and feature planning
- System design
- Feature planning
- Architecture decisions
- Technical specifications

### 🟡 Implementation Commands
**[implementation-commands.md](implementation-commands.md)** - Step-by-step implementation workflows
- Feature implementation
- Component creation
- API development
- Database operations

### 🟡 Refactoring Commands
**[refactoring-commands.md](refactoring-commands.md)** - Safe refactoring patterns
- Code restructuring
- Performance improvements
- Technical debt reduction
- Safe migration patterns

### 🔴 Audit Commands
**[audit-commands.md](audit-commands.md)** - Code review and quality checks
- Code quality audits
- Security reviews
- Performance analysis
- Best practices verification

---

## Command Structure

Each command definition includes:

1. **Intent** - What the command is meant to accomplish
2. **Expected Behavior** - How the agent should act
3. **Output Format** - What the output should look like
4. **Constraints** - Limitations and considerations
5. **Examples** - Real-world usage examples

---

## How to Use Commands

### Natural Language
Commands are designed to work with natural language. You can say:

```
"Create a git commit with a clear message"
```

The agent understands this maps to the `git-commit` command pattern.

### Explicit Commands
You can also be more explicit:

```
"Use the git-commit command to commit these changes"
```

### Command Combinations
Commands can be combined:

```
"Plan the user authentication feature, then implement it step by step"
```

---

## Command Patterns

### Git Commands
- `git-commit` - Create commits with clear messages
- `git-branch` - Create and manage branches
- `git-review` - Review changes before committing

### Scaffolding Commands
- `scaffold-component` - Create new components
- `scaffold-feature` - Set up new features
- `scaffold-api` - Create API endpoints

### Planning Commands
- `plan-feature` - Plan feature implementation
- `plan-architecture` - Design system architecture
- `plan-refactor` - Plan refactoring approach

### Implementation Commands
- `implement-feature` - Implement features step-by-step
- `implement-component` - Create components with tests
- `implement-api` - Build API endpoints

### Refactoring Commands
- `refactor-code` - Refactor for maintainability
- `refactor-performance` - Optimize performance
- `refactor-structure` - Restructure codebase

### Audit Commands
- `audit-code` - Review code quality
- `audit-security` - Security review
- `audit-performance` - Performance analysis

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

## Command Examples

### Basic Workflow
```
"Create a new UserProfile component with avatar, name, and email display"
→ Uses: scaffold-component command
```

### Planning Workflow
```
"Plan the implementation of user authentication including login, signup, and password reset"
→ Uses: plan-feature command
```

### Implementation Workflow
```
"Implement the login feature step by step, including form validation and error handling"
→ Uses: implement-feature command
```

### Refactoring Workflow
```
"Refactor the UserService to extract validation logic and improve error handling"
→ Uses: refactor-code command
```

### Audit Workflow
```
"Review this code for potential bugs, security issues, and performance problems"
→ Uses: audit-code command
```

---

## Extending Commands

Commands can be extended or customized:
1. Review existing command patterns
2. Identify your specific needs
3. Create custom command definitions
4. Document usage patterns

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines on extending commands.

---

## Command Reference

- **[Core Commands](core-commands.md)** - Essential workflows
- **[Planning Commands](planning-commands.md)** - Architecture planning
- **[Implementation Commands](implementation-commands.md)** - Feature implementation
- **[Refactoring Commands](refactoring-commands.md)** - Code refactoring
- **[Audit Commands](audit-commands.md)** - Code review

---

**Start with**: [core-commands.md](core-commands.md) for essential workflows
