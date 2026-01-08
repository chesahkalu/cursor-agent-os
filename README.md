# Cursor Agent OS

> **The most comprehensive, practical, and production-ready collection of Cursor AI agent rules and commands.**

A power-user operating system for AI-assisted software development. This repository provides modular, well-structured rules and commands that transform Cursor from a helpful assistant into a senior engineer + designer + product thinker baked into your agent.

---

## 🎯 What This Is

This is not a generic ruleset. This is a **long-term, reusable operating system** for AI-assisted development that:

- ✅ Maximizes leverage from AI agents
- ✅ Produces non-generic, high-taste outputs
- ✅ Enforces production-grade engineering quality
- ✅ Balances creativity with discipline
- ✅ Enables clear decision-making and autonomy
- ✅ Minimizes back-and-forth with the user

---

## 🚀 Quick Navigation

### 🟢 **New to Cursor? Start Here**
→ **[QUICKSTART.md](QUICKSTART.md)** - Get up and running in 5 minutes with a minimal, effective setup

### 🟡 **Ready to Level Up?**
→ **[Beginner Preset](presets/beginner.md)** - Safe defaults for your first projects  
→ **[Core Rules](rules/core/)** - Language-agnostic foundation  
→ **[Core Commands](commands/core-commands.md)** - Essential workflows

### 🔴 **Power User?**
→ **[Advanced Rules](rules/advanced/)** - Performance, security, optimization  
→ **[Advanced Commands](commands/)** - Planning, refactoring, auditing  
→ **[Stack-Specific Modules](stacks/)** - TypeScript, Python, React/Next.js, Node

### 🎨 **Design-Focused?**
→ **[Design Rules](rules/design/)** - Anti-generic UI, color systems, typography

---

## 📁 Repository Structure

```
cursor-agent-os/
├── README.md                    # You are here
├── QUICKSTART.md                # 🟢 Start here if new
├── CONTRIBUTING.md              # How to extend/contribute
│
├── rules/                       # All rule definitions
│   ├── core/                    # 🟢 Foundation (start here)
│   ├── design/                  # 🟡 UI/UX taste enforcement
│   ├── advanced/                # 🔴 Expert-level rules
│   └── anti-patterns.md          # What NOT to do
│
├── commands/                    # Command definitions
│   ├── core-commands.md         # 🟢 Essential workflows
│   ├── planning-commands.md     # 🟡 Architecture planning
│   ├── implementation-commands.md
│   ├── refactoring-commands.md
│   └── audit-commands.md        # 🔴 Code review
│
├── stacks/                      # Stack-specific modules
│   ├── typescript/
│   ├── python/
│   ├── react-nextjs/
│   └── node-backend/
│
├── presets/                     # Pre-configured rule sets
│   ├── beginner.md              # 🟢 Minimal starter
│   ├── full-stack-saas.md       # 🟡 Complete setup
│   ├── frontend-only.md
│   ├── backend-only.md
│   └── ai-ml.md
│
├── examples/                    # Real-world examples
│   ├── minimal-cursor-rules.md
│   ├── full-cursor-rules.md
│   └── custom-preset-example.md
│
└── docs/                        # Comprehensive guides
    ├── getting-started.md
    ├── rule-composition.md
    ├── command-usage.md
    └── advanced-topics.md
```

---

## 🎓 Learning Paths

### Path 1: Beginner → Productive Fast
1. Read [QUICKSTART.md](QUICKSTART.md)
2. Copy [examples/minimal-cursor-rules.md](examples/minimal-cursor-rules.md) to `.cursorrules`
3. Learn [core commands](commands/core-commands.md)
4. Gradually add [design rules](rules/design/) as needed

### Path 2: Intermediate → Production Ready
1. Start with [beginner preset](presets/beginner.md)
2. Add [core rules](rules/core/)
3. Include [stack-specific rules](stacks/) for your tech
4. Use [planning commands](commands/planning-commands.md) for features

### Path 3: Expert → Maximum Leverage
1. Use [full-stack-saas preset](presets/full-stack-saas.md) as base
2. Customize with [advanced rules](rules/advanced/)
3. Master [refactoring](commands/refactoring-commands.md) and [audit commands](commands/audit-commands.md)
4. Build custom presets for your team

---

## 📖 How to Use This Repository

### Option 1: Copy-Paste Specific Rules
1. Browse the [rules](rules/) directory
2. Copy the sections you need
3. Paste into your `.cursorrules` file
4. Customize as needed

### Option 2: Use a Preset
1. Go to [presets](presets/)
2. Find the preset that matches your project
3. Copy the entire preset to `.cursorrules`
4. Adjust for your specific needs

### Option 3: Ask Your Agent
You can instruct your Cursor agent to:
```
"Review the rules in cursor-agent-os/rules/core/ and apply the 
philosophy and communication rules to this project"
```

Or:
```
"Use the TypeScript rules from cursor-agent-os/stacks/typescript/ 
and the React/Next.js rules from cursor-agent-os/stacks/react-nextjs/"
```

---

## 🧩 Core Philosophy

These rules are built on principles that elite developers and AI-native teams follow:

1. **Decision-Making Autonomy** - The agent should make reasonable decisions without asking
2. **Production-Grade Quality** - Code should be maintainable, scalable, and secure
3. **Taste & Restraint** - Creative but controlled, avoiding generic AI patterns
4. **Minimal Cognitive Load** - Rules reduce friction, not increase it
5. **Modularity** - Pick what you need, ignore what you don't

---

## 🎨 What Makes This Different

### ❌ Generic AI Rules
- Vague "write good code" advice
- Default color palettes and gradients
- Overused glassmorphism and animations
- Verbose, robotic explanations
- One-size-fits-all approach

### ✅ Cursor Agent OS
- **Explicit behavioral constraints** - Enforceable rules, not tips
- **Anti-generic design enforcement** - Bans cliché patterns
- **Stack-specific expertise** - Deep knowledge for your stack
- **Progressive complexity** - Start simple, scale up
- **Modular architecture** - Compose exactly what you need

---

## 🔧 Customization

Every rule file is:
- **Self-contained** - Copy individual files as needed
- **Well-documented** - Clear explanations for humans
- **Agent-friendly** - Formatted for AI parsing
- **Opinionated but flexible** - Strong defaults, easy to override

See [docs/rule-composition.md](docs/rule-composition.md) for advanced customization patterns.

---

## 🤝 Contributing

Want to add rules for your stack? Found a better pattern? See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📚 Documentation

- **[Getting Started](docs/getting-started.md)** - Detailed walkthrough
- **[Rule Composition](docs/rule-composition.md)** - How to mix and match rules
- **[Command Usage](docs/command-usage.md)** - Deep dive into commands
- **[Advanced Topics](docs/advanced-topics.md)** - Power-user patterns

---

## 🎯 Quick Examples

### Minimal Setup (Beginner)
```bash
# Copy the minimal example
cp examples/minimal-cursor-rules.md .cursorrules
```

### Full Stack Setup (Expert)
```bash
# Copy the comprehensive preset
cp presets/full-stack-saas.md .cursorrules
# Then customize with stack-specific rules
```

### Ask Your Agent
```
"Apply the design rules from cursor-agent-os/rules/design/ui-taste.md 
to ensure this UI avoids generic AI patterns"
```

---

## 🌟 Key Features

- ✅ **Modular** - Use only what you need
- ✅ **Progressive** - Beginner to expert paths
- ✅ **Production-Ready** - Battle-tested patterns
- ✅ **Stack-Aware** - TypeScript, Python, React, Node, and more
- ✅ **Design-Enforced** - Anti-generic UI rules
- ✅ **Well-Documented** - Clear guides and examples
- ✅ **Agent-Friendly** - Optimized for AI parsing
- ✅ **Human-Friendly** - Clear explanations

---

## 📝 License

This repository is designed to be freely used, copied, and modified. Use it as a foundation for your own rules, share improvements, and help the community build better AI-assisted development workflows.

---

**Ready to start?** → [QUICKSTART.md](QUICKSTART.md)
