# Quick Start Guide

> **Get productive with Cursor in 5 minutes**

This guide will help you set up Cursor with effective rules and commands, even if you've never used Cursor before.

---

## What Are Cursor Rules?

Cursor rules are instructions you give to your AI agent that define:
- How it should write code
- How it should communicate
- What patterns to follow (or avoid)
- How to make decisions

Think of it as hiring a senior engineer and giving them your team's style guide, preferences, and standards upfront.

---

## Step 1: Create Your `.cursorrules` File

In your project root, create a file named `.cursorrules` (with the dot at the beginning).

### Option A: Minimal Setup (Recommended for First Time)

Copy this minimal, effective setup:

```markdown
# Cursor Rules - Minimal Setup

## Core Principles
- Write clean, maintainable code
- Prefer explicit over implicit
- Ask for clarification only when truly ambiguous
- Make reasonable decisions without asking

## Communication
- Be concise and actionable
- Explain your reasoning briefly when making non-obvious choices
- No verbose explanations or fluff

## Code Quality
- Follow language-specific best practices
- Write self-documenting code with clear names
- Keep functions focused and small
- Handle errors explicitly

## When to Ask
- Requirements are genuinely ambiguous
- Multiple valid approaches exist and context matters
- Security or data implications are unclear
```

### Option B: Copy from Examples

```bash
# Copy the minimal example
cp examples/minimal-cursor-rules.md .cursorrules
```

---

## Step 2: Essential Commands to Know

Your agent understands natural language, but these patterns work well:

### Basic Commands

**"Create a new component"**
```
"Create a UserProfile component that displays name, email, and avatar"
```

**"Refactor this code"**
```
"Refactor this function to be more readable and add error handling"
```

**"Fix this bug"**
```
"Fix the authentication bug in the login flow"
```

**"Add tests"**
```
"Add unit tests for the UserService class"
```

### Git Commands (via Agent)

**"Commit changes"**
```
"Create a git commit with a clear message describing these changes"
```

**"Review changes"**
```
"Review the git diff and suggest improvements"
```

See [commands/core-commands.md](commands/core-commands.md) for more command patterns.

---

## Step 3: Test It Out

1. Open a file in your project
2. Ask Cursor to do something simple:
   ```
   "Add a comment explaining what this function does"
   ```
3. Or ask it to create something:
   ```
   "Create a utility function to format dates in YYYY-MM-DD format"
   ```

If the agent asks too many questions, add this to your `.cursorrules`:
```markdown
## Decision Making
- When multiple valid approaches exist, choose the simplest that meets requirements
- Don't ask for permission to use standard patterns or libraries
- Proceed with implementation unless requirements are genuinely unclear
```

---

## Step 4: Add Rules as You Need Them

### Need Better UI/Design?
Add rules from [rules/design/ui-taste.md](rules/design/ui-taste.md)

### Working with TypeScript?
Add rules from [stacks/typescript/rules.md](stacks/typescript/rules.md)

### Building a React App?
Add rules from [stacks/react-nextjs/rules.md](stacks/react-nextjs/rules.md)

### Want More Advanced Features?
Browse [rules/advanced/](rules/advanced/) and add what you need

---

## Common Use Cases

### Use Case 1: Starting a New Feature
```
"Plan the implementation of a user authentication system. 
Include login, signup, password reset, and session management."
```

### Use Case 2: Debugging
```
"Debug why the API call is failing. Check the network request, 
error handling, and response parsing."
```

### Use Case 3: Code Review
```
"Review this code for potential bugs, performance issues, 
and code quality improvements."
```

### Use Case 4: Refactoring
```
"Refactor this component to be more maintainable. 
Extract reusable logic and improve readability."
```

---

## Next Steps

### 🟢 Beginner Path
1. ✅ You've completed the quick start
2. Read [docs/getting-started.md](docs/getting-started.md) for more detail
3. Explore [presets/beginner.md](presets/beginner.md) for a fuller setup
4. Learn [core commands](commands/core-commands.md)

### 🟡 Intermediate Path
1. Use [presets/beginner.md](presets/beginner.md) as your base
2. Add [core rules](rules/core/) for your project
3. Include [stack-specific rules](stacks/) for your tech stack
4. Learn [planning commands](commands/planning-commands.md)

### 🔴 Expert Path
1. Start with [presets/full-stack-saas.md](presets/full-stack-saas.md)
2. Customize with [advanced rules](rules/advanced/)
3. Master [refactoring](commands/refactoring-commands.md) and [audit commands](commands/audit-commands.md)
4. Build your own presets

---

## Troubleshooting

### Agent asks too many questions?
Add decision-making rules (see Step 3 above)

### Code quality not good enough?
Add rules from [rules/core/02-coding-standards.md](rules/core/02-coding-standards.md)

### UI looks generic?
Add rules from [rules/design/](rules/design/)

### Need better architecture?
Add rules from [rules/core/03-architecture.md](rules/core/03-architecture.md)

---

## Pro Tips

1. **Start minimal** - Add rules as you discover what you need
2. **Be specific** - The more specific your rules, the better the output
3. **Iterate** - Your `.cursorrules` file should evolve with your project
4. **Stack-specific** - Add rules for your specific tech stack
5. **Ask your agent** - You can ask your agent to review and improve your rules

---

## Example: Growing Your Rules

**Week 1 (Minimal)**
```markdown
# Basic rules for clean code
```

**Week 2 (Add Design)**
```markdown
# Basic rules for clean code
# + Design rules to avoid generic UI
```

**Week 3 (Add Stack)**
```markdown
# Basic rules for clean code
# + Design rules
# + TypeScript-specific rules
```

**Month 2 (Advanced)**
```markdown
# All of the above
# + Performance rules
# + Security rules
# + Testing standards
```

---

**Ready for more?** → [docs/getting-started.md](docs/getting-started.md) | [presets/beginner.md](presets/beginner.md)
