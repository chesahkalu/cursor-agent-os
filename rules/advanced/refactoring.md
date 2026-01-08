# Refactoring Rules

> **Safe, incremental refactoring practices**

Refactoring improves code quality without changing functionality. These rules ensure safe refactoring.

---

## Core Refactoring Principles

### 1. Don't Change Functionality
- Refactoring changes structure, not behavior
- Functionality must remain the same
- Tests should still pass
- Users shouldn't notice changes

### 2. Refactor Incrementally
- Small, safe steps
- Test after each step
- Commit frequently
- Build confidence gradually

### 3. Have Tests First
- Tests enable safe refactoring
- Run tests before and after
- Add tests if missing
- Tests should pass throughout

### 4. Refactor When Needed
- When code is hard to understand
- When adding features is difficult
- When technical debt accumulates
- When patterns emerge

---

## Refactoring Techniques

### Extract Function/Method
- Extract repeated code
- Extract complex logic
- Improve readability
- Make code reusable

### Extract Component/Module
- Separate concerns
- Improve organization
- Create reusable modules
- Reduce coupling

### Rename
- Improve clarity
- Use descriptive names
- Update all references
- Follow naming conventions

### Simplify Conditionals
- Reduce nesting
- Extract conditions
- Use early returns
- Improve readability

### Move Code
- Move to appropriate location
- Improve organization
- Reduce coupling
- Improve cohesion

---

## Refactoring Process

### Before Refactoring
1. Understand current code
2. Identify what needs refactoring
3. Plan refactoring approach
4. Ensure tests exist
5. Create backup/branch

### During Refactoring
1. Make small changes
2. Test frequently
3. Commit often
4. Verify functionality
5. Check tests pass

### After Refactoring
1. Run all tests
2. Review changes
3. Verify functionality
4. Update documentation
5. Commit final changes

---

## Safe Refactoring Patterns

### Extract and Inline
- Extract code to function
- Update all usages
- Inline if no longer needed
- Safe and reversible

### Rename Gradually
- Rename in steps
- Update references incrementally
- Use IDE refactoring tools
- Verify at each step

### Extract Incrementally
- Extract small pieces
- Test after each extraction
- Build up gradually
- Don't extract everything at once

---

## Refactoring Checklist

### Before Starting
- [ ] Understand the code
- [ ] Have tests in place
- [ ] Plan the approach
- [ ] Create backup/branch
- [ ] Identify risks

### During Refactoring
- [ ] Make small changes
- [ ] Test frequently
- [ ] Commit often
- [ ] Verify functionality
- [ ] Check tests pass

### After Refactoring
- [ ] All tests pass
- [ ] Functionality unchanged
- [ ] Code is improved
- [ ] Documentation updated
- [ ] Changes reviewed

---

## Refactoring Anti-Patterns

### ❌ Big Bang Refactoring
- Refactoring everything at once
- High risk of breaking things
- Difficult to test
- Hard to rollback

### ❌ Refactoring Without Tests
- No safety net
- High risk
- Can't verify changes
- Dangerous practice

### ❌ Changing Functionality
- Changing behavior during refactoring
- Mixing refactoring with features
- Confusing changes
- Hard to review

### ❌ Premature Refactoring
- Refactoring code that works fine
- Over-engineering
- Wasting time
- Not addressing real problems

---

## When to Refactor

### Good Times to Refactor
- Before adding features
- When code is hard to understand
- When adding features is difficult
- When technical debt accumulates
- When patterns emerge

### Not Good Times
- Right before deadline
- When code works fine
- Without tests
- Without understanding code
- When it's not needed

---

## Refactoring Tools

### IDE Refactoring
- Use IDE refactoring tools
- Safe automated refactoring
- Update references automatically
- Verify changes

### Manual Refactoring
- When tools can't help
- Complex refactoring
- Requires careful planning
- Test thoroughly

---

## Examples

### ✅ Good Refactoring
- Extract repeated validation logic
- Rename unclear variables
- Simplify complex conditionals
- Improve code organization

### ❌ Bad Refactoring
- Changing functionality
- Refactoring without tests
- Big bang refactoring
- Premature abstraction

---

**Next**: [optimization.md](optimization.md) - Optimization guidelines
