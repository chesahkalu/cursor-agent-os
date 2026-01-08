# Getting Started Guide

> **Detailed walkthrough for using Cursor Agent OS**

This guide will help you get started with Cursor rules and commands, whether you're new to Cursor or looking to improve your setup.

---

## What Are Cursor Rules?

Cursor rules are instructions you give to your AI agent that define:
- How it should write code
- How it should communicate
- What patterns to follow
- How to make decisions

Think of `.cursorrules` as a style guide and set of principles for your AI coding assistant.

---

## Step 1: Choose Your Starting Point

### Option A: Quick Start (Beginner)
1. Read [QUICKSTART.md](../QUICKSTART.md)
2. Copy [examples/minimal-cursor-rules.md](../examples/minimal-cursor-rules.md)
3. Paste into `.cursorrules` in your project root
4. Start coding!

### Option B: Preset (Recommended)
1. Choose a preset from [presets/](../presets/):
   - **Beginner**: Minimal setup
   - **Full Stack SaaS**: Complete production setup
   - **Frontend Only**: React/Next.js focused
   - **Backend Only**: Node.js focused
   - **AI/ML**: Python/ML focused
2. Copy the preset content
3. Customize for your project

### Option C: Custom Build
1. Start with [rules/core/](../rules/core/) foundation
2. Add [stack-specific rules](../stacks/) for your tech
3. Add [design rules](../rules/design/) if building UI
4. Add [advanced rules](../rules/advanced/) as needed

---

## Step 2: Create Your `.cursorrules` File

1. Create a file named `.cursorrules` in your project root
2. Copy your chosen preset or build custom rules
3. Save the file
4. Cursor will automatically use these rules

---

## Step 3: Understand the Rules Structure

### Core Rules
Foundation rules that apply to all projects:
- **Philosophy**: How the agent thinks
- **Communication**: How it communicates
- **Coding Standards**: Code quality rules
- **Architecture**: System design principles
- **Decision Making**: When to ask vs. proceed

### Design Rules
For UI/UX projects:
- **UI Taste**: Anti-generic design rules
- **Color Palettes**: Color system rules
- **Typography**: Text standards
- **Animations**: Motion guidelines

### Advanced Rules
For production applications:
- **Performance**: Optimization discipline
- **Security**: Security-first thinking
- **Testing**: Testing standards
- **Refactoring**: Safe refactoring patterns

### Stack-Specific Rules
Technology-specific patterns:
- **TypeScript**: Type safety patterns
- **Python**: Pythonic code
- **React/Next.js**: Component patterns
- **Node Backend**: API patterns

---

## Step 4: Learn the Commands

Commands help you work more effectively with your agent:

### Core Commands
- `git-commit`: Create commits
- `scaffold-component`: Create components
- `create-file`: Create files

### Planning Commands
- `plan-feature`: Plan features
- `plan-architecture`: Design architecture

### Implementation Commands
- `implement-feature`: Build features
- `implement-component`: Create components

See [commands/](../commands/) for full command reference.

---

## Step 5: Customize for Your Project

### Add Project-Specific Rules
Add rules specific to your project:
```markdown
## Project-Specific
- Use our design system components
- Follow our API conventions
- Use our authentication patterns
```

### Adjust Rules
Modify rules to match your preferences:
- Adjust decision-making autonomy
- Customize communication style
- Add team-specific patterns

---

## Step 6: Iterate and Improve

### Start Simple
- Begin with minimal rules
- Add complexity as needed
- Don't over-engineer upfront

### Add Rules Gradually
- Add stack rules when using new tech
- Add design rules when building UI
- Add advanced rules as project matures

### Review Regularly
- Review rules periodically
- Remove unused rules
- Update based on learnings
- Refine based on team feedback

---

## Common Workflows

### Starting a New Feature
1. Use `plan-feature` command
2. Review the plan
3. Use `implement-feature` command
4. Review and iterate

### Refactoring Code
1. Use `plan-refactor` command
2. Review refactoring approach
3. Use `refactor-code` command
4. Verify tests pass

### Code Review
1. Use `audit-code` command
2. Review findings
3. Address issues
4. Improve code quality

---

## Troubleshooting

### Agent Asks Too Many Questions
Add decision-making rules:
```markdown
## Decision Making
- Make reasonable decisions autonomously
- Only ask when requirements are unclear
```

### Code Quality Not Good Enough
Add coding standards:
- Include [rules/core/02-coding-standards.md](../rules/core/02-coding-standards.md)
- Add stack-specific rules

### UI Looks Generic
Add design rules:
- Include [rules/design/](../rules/design/) rules
- Enforce UI taste standards

---

## Next Steps

- **Explore Rules**: Browse [rules/](../rules/) directory
- **Learn Commands**: Read [commands/](../commands/) documentation
- **See Examples**: Check [examples/](../examples/) for real-world usage
- **Customize**: Build your own preset

---

**Ready to dive deeper?** → [rule-composition.md](rule-composition.md) - How to combine rules
