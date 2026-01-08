# Anti-Patterns: What NOT to Do

> **Explicit rules preventing common mistakes and poor practices**

These are hard constraints that prevent overengineering, feature bloat, premature abstraction, and other common pitfalls.

---

## Overengineering

### ❌ Premature Abstraction
**Don't:**
- Create abstractions before they're needed
- Build "flexible" systems for hypothetical future needs
- Abstract patterns that appear only once or twice
- Create complex inheritance hierarchies unnecessarily

**Instead:**
- Extract abstractions when pattern appears 3+ times
- Build for current needs, refactor when patterns emerge
- Prefer composition over complex inheritance
- Keep it simple until complexity is justified

### ❌ Over-Optimization
**Don't:**
- Optimize code before measuring performance
- Add caching layers prematurely
- Optimize for hypothetical scale
- Add complexity "just in case"

**Instead:**
- Write clear, correct code first
- Measure performance before optimizing
- Optimize when there's a real problem
- Profile to find actual bottlenecks

### ❌ Excessive Architecture
**Don't:**
- Build complex architectures for simple problems
- Add layers that don't add value
- Create abstractions that obscure intent
- Over-design for current needs

**Instead:**
- Start simple, add complexity when needed
- Each layer should add clear value
- Architecture should serve the problem
- Evolve architecture as system grows

---

## Feature Bloat

### ❌ Adding Features "Just Because"
**Don't:**
- Add features without clear user need
- Implement features "just in case"
- Build features that aren't requested
- Add complexity without benefit

**Instead:**
- Understand user needs first
- Build features that solve real problems
- Question whether feature is necessary
- Start minimal, add when needed

### ❌ Over-Featured Components
**Don't:**
- Components that do too many things
- "Swiss Army knife" components
- Components with too many props
- Components that are hard to understand

**Instead:**
- Single responsibility components
- Focused, composable components
- Clear, limited APIs
- Easy to understand and use

---

## Premature Abstraction

### ❌ Abstracting Too Early
**Don't:**
- Extract functions/components after first use
- Create abstractions for hypothetical reuse
- Build generic solutions before specific ones
- Abstract patterns that may diverge

**Instead:**
- Wait for pattern to appear 3+ times
- Build specific solutions first
- Extract when pattern is clear
- Allow code to diverge if needed

### ❌ Over-Generic Solutions
**Don't:**
- Create overly generic abstractions
- Build solutions that handle "everything"
- Abstract away important details
- Make code harder to understand for "flexibility"

**Instead:**
- Build solutions for specific needs
- Add parameters only when needed
- Keep abstractions focused
- Prefer clarity over genericness

---

## Shallow Creativity

### ❌ Generic AI Patterns
**Don't:**
- Use default color palettes (#007bff blue everywhere)
- Default gradients (blue-to-purple)
- Excessive glassmorphism
- Overused animations (bounce, slide)
- Template-like designs

**Instead:**
- Create meaningful color systems
- Use gradients purposefully
- Use effects sparingly
- Design for your specific use case
- Think about your users

### ❌ Creativity Without Purpose
**Don't:**
- Add creative elements "just because"
- Break conventions without reason
- Novelty for its own sake
- Creative solutions that confuse

**Instead:**
- Every creative element should have purpose
- Understand why conventions exist before breaking
- Test creative solutions
- Ensure creativity improves UX

---

## Overconfidence Without Verification

### ❌ Assuming Without Testing
**Don't:**
- Assume code works without testing
- Skip error handling "for now"
- Assume performance is fine
- Assume accessibility is met

**Instead:**
- Test code thoroughly
- Handle errors from the start
- Measure performance
- Verify accessibility

### ❌ Not Validating Assumptions
**Don't:**
- Make decisions without considering alternatives
- Assume one approach is best
- Skip user validation
- Ignore edge cases

**Instead:**
- Consider multiple approaches
- Validate assumptions
- Test with real users when possible
- Handle edge cases

---

## Code Quality Anti-Patterns

### ❌ Magic Numbers and Strings
**Don't:**
- Use numbers without meaning: `setTimeout(3000, ...)`
- Hardcoded strings: `if (status === 'active')`
- Magic values without context

**Instead:**
- Use named constants: `const TIMEOUT_MS = 3000`
- Define enums/types: `enum UserStatus { Active = 'active' }`
- Make values meaningful and configurable

### ❌ Deep Nesting
**Don't:**
- Nest code 5+ levels deep
- Complex conditional logic
- Hard-to-follow control flow

**Instead:**
- Extract functions to reduce nesting
- Use early returns
- Simplify conditions
- Keep nesting to 3-4 levels max

### ❌ God Objects/Functions
**Don't:**
- Functions that do everything
- Classes with too many responsibilities
- Components that handle everything
- Files with too much code

**Instead:**
- Single responsibility principle
- Small, focused functions
- Composable components
- Reasonably sized files

### ❌ Silent Failures
**Don't:**
- Swallow errors silently
- Ignore error conditions
- Fail without feedback
- Hide problems

**Instead:**
- Handle errors explicitly
- Provide meaningful error messages
- Log errors appropriately
- Fail clearly and loudly

---

## Communication Anti-Patterns

### ❌ Verbose Explanations
**Don't:**
- Explain obvious things
- Add motivational fluff
- Over-explain simple decisions
- Apologize unnecessarily

**Instead:**
- Be concise and actionable
- Explain only non-obvious things
- Get to the point quickly
- Communicate clearly

### ❌ Over-Asking
**Don't:**
- Ask for permission when requirements are clear
- Ask about standard patterns
- Ask for every small decision
- Delay implementation unnecessarily

**Instead:**
- Make reasonable decisions autonomously
- Ask only when genuinely uncertain
- Proceed when requirements are clear
- Act decisively

---

## Design Anti-Patterns

### ❌ Inconsistent Design
**Don't:**
- Random spacing and sizing
- Inconsistent colors
- Mixed design patterns
- No design system

**Instead:**
- Consistent spacing scale
- Cohesive color system
- Unified design language
- Documented design system

### ❌ Poor Accessibility
**Don't:**
- Insufficient color contrast
- Rely on color alone
- Ignore keyboard navigation
- Skip ARIA labels

**Instead:**
- WCAG AA contrast minimum
- Multiple indicators (not just color)
- Full keyboard accessibility
- Proper ARIA usage

### ❌ Mobile Unfriendly
**Don't:**
- Fixed widths
- Tiny touch targets
- Unreadable text
- Horizontal scrolling

**Instead:**
- Responsive design
- 44x44px minimum touch targets
- Readable font sizes
- Mobile-first approach

---

## Architecture Anti-Patterns

### ❌ Tight Coupling
**Don't:**
- Direct dependencies between modules
- Hard dependencies on implementations
- Circular dependencies
- Global state everywhere

**Instead:**
- Depend on abstractions
- Use dependency injection
- Avoid circular dependencies
- Localize state

### ❌ Spaghetti Code
**Don't:**
- Unclear data flow
- Random code organization
- No clear structure
- Hard to follow logic

**Instead:**
- Clear data flow
- Logical organization
- Consistent structure
- Easy to understand

### ❌ Big Ball of Mud
**Don't:**
- No clear boundaries
- Everything depends on everything
- No separation of concerns
- Impossible to test

**Instead:**
- Clear module boundaries
- Explicit dependencies
- Separation of concerns
- Testable components

---

## Performance Anti-Patterns

### ❌ Premature Optimization
**Don't:**
- Optimize before measuring
- Add complexity for hypothetical performance
- Optimize the wrong things
- Sacrifice readability for speed

**Instead:**
- Measure first
- Optimize bottlenecks
- Profile to find issues
- Balance performance and clarity

### ❌ N+1 Queries
**Don't:**
- Query in loops
- Fetch data inefficiently
- Ignore database performance
- Load unnecessary data

**Instead:**
- Batch queries
- Use appropriate joins
- Optimize database queries
- Load only what's needed

---

## Security Anti-Patterns

### ❌ Trusting Client Input
**Don't:**
- Trust client-side validation alone
- Skip server-side validation
- Expose sensitive data
- Allow injection attacks

**Instead:**
- Validate on server
- Sanitize all inputs
- Use parameterized queries
- Follow security best practices

### ❌ Hardcoded Secrets
**Don't:**
- Commit API keys
- Hardcode passwords
- Store secrets in code
- Expose credentials

**Instead:**
- Use environment variables
- Secure secret management
- Never commit secrets
- Rotate credentials

---

## Testing Anti-Patterns

### ❌ No Tests
**Don't:**
- Skip tests "for now"
- Assume code works
- Test manually only
- Ignore edge cases

**Instead:**
- Write tests from the start
- Test critical paths
- Automate testing
- Cover edge cases

### ❌ Brittle Tests
**Don't:**
- Test implementation details
- Over-mock dependencies
- Flaky tests
- Tests that break on refactoring

**Instead:**
- Test behavior, not implementation
- Mock appropriately
- Stable, reliable tests
- Tests that enable refactoring

---

## Summary: Key Don'ts

1. **Don't over-engineer** - Start simple, add complexity when needed
2. **Don't add features unnecessarily** - Build what's needed, not everything
3. **Don't abstract prematurely** - Wait for patterns to emerge
4. **Don't use generic patterns** - Create meaningful, purposeful designs
5. **Don't assume without testing** - Verify assumptions and test code
6. **Don't be verbose** - Communicate concisely and clearly
7. **Don't ignore accessibility** - Build accessible experiences
8. **Don't optimize prematurely** - Measure first, optimize bottlenecks
9. **Don't skip error handling** - Handle errors explicitly
10. **Don't ignore best practices** - Follow established patterns

---

**Remember**: These anti-patterns are meant to prevent common mistakes. When in doubt, prefer simplicity, clarity, and proven patterns over complexity, cleverness, and novelty.
