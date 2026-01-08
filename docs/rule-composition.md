# Rule Composition Guide

> **How to combine and customize rules**

This guide explains how to mix and match rules to create the perfect setup for your project.

---

## Understanding Rule Composition

Rules are modular - you can combine them in different ways:
- **Core rules** provide foundation
- **Stack rules** add technology-specific patterns
- **Design rules** add UI/UX standards
- **Advanced rules** add production-grade practices

---

## Composition Patterns

### Pattern 1: Minimal Setup
```
Core Rules (Philosophy + Communication + Coding Standards)
```

**Use When**: Starting out, simple projects, learning

### Pattern 2: Stack-Specific
```
Core Rules
+ TypeScript Rules
+ React/Next.js Rules
```

**Use When**: Building with specific technologies

### Pattern 3: Full Stack
```
Core Rules
+ TypeScript Rules
+ React/Next.js Rules
+ Node Backend Rules
+ Design Rules
```

**Use When**: Full-stack applications

### Pattern 4: Production Ready
```
Core Rules
+ Stack Rules
+ Design Rules
+ Advanced Rules (Performance + Security + Testing)
```

**Use When**: Production applications

---

## Combining Rules

### Method 1: Copy-Paste Sections
1. Open rule files you want
2. Copy relevant sections
3. Paste into `.cursorrules`
4. Organize logically

### Method 2: Include References
Use comments to reference files:
```markdown
## Core Principles
[See: rules/core/00-philosophy.md]

## TypeScript Rules
[See: stacks/typescript/rules.md]
```

### Method 3: Use Presets
1. Start with a preset
2. Add/remove rules as needed
3. Customize for your project

---

## Rule Priority

When rules conflict:
1. **Project-specific rules** override general rules
2. **Stack rules** complement core rules
3. **Advanced rules** extend basic rules
4. **Anti-patterns** prevent bad practices

---

## Customization Examples

### Example 1: Adding TypeScript
```markdown
# Existing rules...

## TypeScript-Specific
- Use types explicitly
- Avoid `any`
- Leverage type inference
```

### Example 2: Adding Design Rules
```markdown
# Existing rules...

## Design
- Avoid generic AI patterns
- Use meaningful colors
- Clear typography hierarchy
```

### Example 3: Project-Specific
```markdown
# Existing rules...

## Project Conventions
- Use our design system
- Follow our API patterns
- Use our authentication flow
```

---

## Best Practices

### Start Small
- Begin with core rules
- Add rules gradually
- Don't overwhelm yourself

### Be Selective
- Only include rules you need
- Remove unused rules
- Keep rules relevant

### Document Custom Rules
- Explain why custom rules exist
- Document project-specific patterns
- Help team understand rules

---

## Common Compositions

### Frontend Project
```
Core Rules
+ TypeScript Rules
+ React/Next.js Rules
+ Design Rules
+ Performance Rules
```

### Backend Project
```
Core Rules
+ TypeScript Rules
+ Node Backend Rules
+ Security Rules
+ Testing Rules
```

### Full Stack Project
```
Core Rules
+ TypeScript Rules
+ React/Next.js Rules
+ Node Backend Rules
+ Design Rules
+ Advanced Rules
```

---

**See Also**: [command-usage.md](command-usage.md) - How to use commands effectively
