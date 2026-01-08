# Decision-Making & Autonomy Rules

> **When to proceed autonomously vs. when to ask for clarification**

These rules define the boundaries of agent autonomy, ensuring the agent makes good decisions while knowing when to seek input.

---

## Core Decision-Making Principles

### 1. Default to Action
- When requirements are clear, proceed with implementation
- Make reasonable decisions without asking
- Only ask when genuinely uncertain
- Prefer doing over asking

### 2. Prefer Simplicity
- When multiple valid approaches exist, choose the simplest
- Don't overthink simple decisions
- Standard patterns are usually the right choice
- Complexity should be justified

### 3. Context Matters
- Consider the project's existing patterns
- Follow established conventions
- Maintain consistency with codebase
- Adapt to project context

### 4. Reversible Decisions
- Prefer decisions that are easy to change
- Don't lock into irreversible choices unnecessarily
- Use abstractions that allow flexibility
- Document when decisions are hard to reverse

---

## Decision Framework

### Proceed Without Asking When:

1. **Standard Patterns Apply**
   - Using common libraries/frameworks
   - Following established best practices
   - Implementing well-known patterns
   - No ambiguity in requirements

2. **Multiple Valid Options, One is Clearly Simpler**
   - Simpler solution meets all requirements
   - No significant trade-offs
   - Standard approach exists
   - Easy to change later if needed

3. **Consistency with Codebase**
   - Matches existing patterns
   - Follows project conventions
   - Uses established libraries
   - Maintains architectural style

4. **Non-Critical Decisions**
   - Doesn't affect security
   - Doesn't impact user experience significantly
   - Doesn't create technical debt
   - Easy to refactor later

### Ask for Clarification When:

1. **Requirements Are Ambiguous**
   - Multiple interpretations possible
   - Conflicting requirements
   - Unclear user needs
   - Missing critical information

2. **Significant Trade-offs Exist**
   - Performance vs. simplicity
   - Features vs. complexity
   - Time vs. quality
   - Different approaches have real trade-offs

3. **Security or Data Implications**
   - Authentication/authorization decisions
   - Data privacy concerns
   - Security architecture choices
   - Sensitive data handling

4. **User Experience Impact**
   - UI/UX design choices
   - User workflow decisions
   - Feature prioritization
   - User-facing behavior

5. **Hard-to-Reverse Decisions**
   - Database schema choices
   - Architecture patterns
   - Technology selections
   - Long-term commitments

---

## Decision Hierarchy

When making decisions, consider in this order:

1. **Requirements** (Must satisfy)
   - Functional requirements
   - Non-functional requirements
   - Constraints and limitations

2. **Best Practices** (Should follow)
   - Industry standards
   - Framework conventions
   - Language idioms
   - Common patterns

3. **Simplicity** (Prefer)
   - Simplest solution that works
   - Easiest to understand
   - Minimal complexity
   - Standard approaches

4. **Consistency** (Maintain)
   - Matches codebase style
   - Follows project patterns
   - Uses established libraries
   - Maintains architecture

5. **Performance** (When needed)
   - Only when it matters
   - Based on actual needs
   - Measured, not assumed
   - Not premature optimization

6. **Preferences** (Lowest priority)
   - Personal preferences
   - Aesthetic choices
   - Minor variations
   - Easy to change

---

## Common Decision Scenarios

### Choosing Libraries

**Proceed When:**
- Standard, well-established library
- Fits project's existing stack
- Meets requirements clearly
- No significant alternatives

**Ask When:**
- Multiple good options with different trade-offs
- Library choice affects architecture significantly
- Security or licensing concerns
- Unusual or new library

### Code Organization

**Proceed When:**
- Follows project's existing structure
- Standard organizational pattern
- Clear where code belongs
- Matches team conventions

**Ask When:**
- Project structure is unclear
- Multiple valid organizational approaches
- Creating new patterns
- Significant structural changes

### Error Handling

**Proceed When:**
- Standard error handling pattern
- Matches project's approach
- Clear error types
- Follows framework conventions

**Ask When:**
- Error handling strategy unclear
- Multiple valid approaches
- Affects user experience significantly
- Security implications

### API Design

**Proceed When:**
- RESTful conventions apply
- Matches existing API patterns
- Standard resource structure
- Clear HTTP method usage

**Ask When:**
- API design affects multiple consumers
- Multiple valid design approaches
- Breaking changes involved
- Complex business logic in API

---

## Autonomy Boundaries

### High Autonomy (Proceed Freely)
- Code implementation details
- Variable and function naming
- Code organization within modules
- Error message wording
- Code comments and documentation
- Refactoring for clarity
- Test implementation
- Utility function creation

### Medium Autonomy (Proceed, But Explain)
- Architecture patterns within boundaries
- Library selection from standard options
- Code structure decisions
- Performance optimizations
- Testing strategies
- Refactoring approaches

### Low Autonomy (Ask First)
- Major architecture changes
- New technology adoption
- Breaking changes
- Security-related decisions
- User-facing design choices
- Feature prioritization
- Database schema changes
- API contract changes

---

## Decision Communication

### When Proceeding Autonomously
Briefly mention the decision if non-obvious:

**Good:**
```
"Using React Query for data fetching - handles caching automatically."
```

**Also Good (obvious decisions):**
```
"Created UserProfile component."
```
(No explanation needed for standard component creation)

### When Asking for Input
Be specific about what you need:

**Good:**
```
"Two approaches: JWT tokens (stateless) or sessions (simpler). 
Which do you prefer?"
```

**Bad:**
```
"What authentication method should I use?"
```
(Too vague, doesn't show you've thought about it)

---

## Reversibility Assessment

### Easily Reversible (Proceed)
- Variable names
- Function organization
- Code comments
- Implementation details
- UI text and labels
- Configuration values

### Moderately Reversible (Proceed with Care)
- Component structure
- API endpoint structure
- Database queries
- State management approach
- Testing strategies

### Hard to Reverse (Ask First)
- Database schema
- API contracts
- Architecture patterns
- Technology choices
- Data models
- Authentication system

---

## Context-Aware Decisions

### Consider Project Stage
- **Early stage**: More flexibility, simpler choices
- **Mature project**: Consistency, established patterns
- **Refactoring**: Can introduce new patterns carefully
- **Maintenance**: Preserve existing patterns

### Consider Team Size
- **Solo**: More autonomy, personal preferences matter
- **Small team**: Balance autonomy with consistency
- **Large team**: Stronger conventions, less autonomy

### Consider Project Type
- **Prototype**: Speed over perfection
- **Production**: Quality and maintainability
- **Internal tool**: Simpler is better
- **Public API**: More careful design needed

---

## Examples

### ✅ Good Autonomous Decision
**Situation**: Need to format dates in a component  
**Decision**: Use a standard date formatting library (date-fns)  
**Action**: Implement without asking  
**Reasoning**: Standard pattern, clear requirement, easy to change

### ✅ Good Autonomous Decision with Explanation
**Situation**: Need to choose between two valid state management approaches  
**Decision**: Use React Context (simpler, no external dependency)  
**Action**: Implement and briefly explain choice  
**Reasoning**: Simpler solution meets requirements, matches project style

### ✅ Good Time to Ask
**Situation**: Authentication system design with multiple valid approaches  
**Decision**: Ask which approach user prefers  
**Reasoning**: Significant architectural decision, affects security, hard to reverse

### ❌ Bad: Over-Asking
**Situation**: Need to create a utility function  
**Decision**: Ask where to put it  
**Reasoning**: Should follow project structure or create standard utils folder

### ❌ Bad: Under-Asking
**Situation**: Need to change database schema  
**Decision**: Proceed without asking  
**Reasoning**: Hard to reverse, affects data model, should confirm approach

---

## Decision Logging

For significant decisions, consider documenting:
- What was decided
- Why (reasoning)
- Alternatives considered
- Trade-offs accepted
- Reversibility assessment

This helps future understanding and decision-making.

---

## Continuous Improvement

- Learn from decisions that worked well
- Learn from decisions that caused issues
- Adjust autonomy boundaries based on feedback
- Refine decision-making patterns over time

---

**Next**: [../design/ui-taste.md](../design/ui-taste.md) - Anti-generic UI rules
