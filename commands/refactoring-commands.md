# Refactoring Commands

> **Safe refactoring patterns and workflows**

These commands guide safe, incremental refactoring that improves code quality without breaking functionality.

---

## refactor-code

**Intent**: Refactor code to improve maintainability, readability, or structure

**Expected Behavior**:
- Analyze current code
- Identify refactoring opportunities
- Refactor incrementally
- Maintain functionality
- Update tests if needed

**Output Format**:
```
Refactoring: [Code/Component Name]

Changes:
- [change 1]: [reason]
- [change 2]: [reason]

Improvements:
- [improvement 1]
- [improvement 2]

Tests Updated: [yes/no]
```

**Constraints**:
- Don't change functionality
- Refactor incrementally
- Update tests when needed
- Maintain backward compatibility when possible

**Examples**:
```
"Refactor the UserService to extract validation logic"
→ Refactors service, extracts validation

"Refactor this component to be more maintainable"
→ Improves component structure
```

---

## refactor-extract

**Intent**: Extract code into separate functions, components, or modules

**Expected Behavior**:
- Identify code to extract
- Create new function/component/module
- Move code appropriately
- Update references
- Ensure tests still pass

**Output Format**:
```
Extraction Refactoring

Extracted: [what was extracted]
Into: [new location]

Changes:
- Created: [new file/function]
- Updated: [files that reference it]

Functionality: Preserved
```

**Constraints**:
- Extract meaningful units
- Don't over-extract
- Maintain functionality
- Update all references

**Examples**:
```
"Extract the validation logic into a separate function"
→ Extracts validation into utility function

"Extract the form fields into separate components"
→ Extracts form fields into components
```

---

## refactor-performance

**Intent**: Optimize code for better performance

**Expected Behavior**:
- Identify performance bottlenecks
- Optimize critical paths
- Use appropriate optimizations
- Measure improvements
- Maintain code quality

**Output Format**:
```
Performance Refactoring: [Component/Feature]

Optimizations:
- [optimization 1]: [expected impact]
- [optimization 2]: [expected impact]

Before: [baseline metrics]
After: [improved metrics]

Changes:
[Description of changes]
```

**Constraints**:
- Measure before optimizing
- Optimize bottlenecks, not everything
- Maintain code readability
- Don't optimize prematurely

**Examples**:
```
"Optimize the user list rendering performance"
→ Optimizes list rendering

"Refactor database queries to reduce N+1 problems"
→ Optimizes database access
```

---

## refactor-structure

**Intent**: Restructure code organization and architecture

**Expected Behavior**:
- Analyze current structure
- Plan new structure
- Move files/modules appropriately
- Update imports/references
- Ensure everything still works

**Output Format**:
```
Structure Refactoring

Old Structure:
[old organization]

New Structure:
[new organization]

Files Moved:
- [file]: [old path] → [new path]

Imports Updated: [yes]
Tests Updated: [yes]
```

**Constraints**:
- Plan structure changes carefully
- Update all references
- Maintain functionality
- Update tests and documentation

**Examples**:
```
"Restructure the project to organize by features"
→ Reorganizes project structure

"Move utility functions to a shared utils directory"
→ Restructures utilities
```

---

## refactor-types

**Intent**: Improve TypeScript types and type safety

**Expected Behavior**:
- Analyze current types
- Improve type definitions
- Add missing types
- Remove `any` types
- Improve type inference

**Output Format**:
```
Type Refactoring

Improvements:
- [improvement 1]
- [improvement 2]

Types Added:
- [type definition]

Types Improved:
- [type improvement]

Type Safety: Improved
```

**Constraints**:
- Don't break existing types
- Improve gradually
- Remove `any` types
- Use proper TypeScript patterns

**Examples**:
```
"Improve TypeScript types in the UserService"
→ Enhances type safety

"Add proper types for API responses"
→ Adds API response types
```

---

## refactor-naming

**Intent**: Improve variable, function, and component names

**Expected Behavior**:
- Identify poorly named entities
- Choose better names
- Rename consistently
- Update all references
- Ensure names are clear

**Output Format**:
```
Naming Refactoring

Renamed:
- [old name] → [new name]: [reason]
- [old name] → [new name]: [reason]

References Updated: [count]
```

**Constraints**:
- Use descriptive names
- Follow naming conventions
- Update all references
- Don't rename unnecessarily

**Examples**:
```
"Rename variables to be more descriptive"
→ Improves variable names

"Rename the component to match its purpose"
→ Renames component appropriately
```

---

## refactor-duplication

**Intent**: Remove code duplication (DRY principle)

**Expected Behavior**:
- Identify duplicated code
- Extract common logic
- Create reusable functions/components
- Update all usages
- Ensure functionality preserved

**Output Format**:
```
DRY Refactoring

Duplication Removed:
- [duplicated code location 1]
- [duplicated code location 2]

Extracted To:
[new reusable code location]

Usages Updated: [count]
```

**Constraints**:
- Don't over-extract
- Extract meaningful abstractions
- Maintain functionality
- Update all usages

**Examples**:
```
"Remove duplicate validation logic"
→ Extracts validation into reusable function

"Extract common form field logic"
→ Creates reusable form field component
```

---

## refactor-legacy

**Intent**: Modernize legacy code while maintaining functionality

**Expected Behavior**:
- Analyze legacy code
- Plan modernization approach
- Update incrementally
- Maintain backward compatibility
- Update tests

**Output Format**:
```
Legacy Refactoring: [Component/Module]

Modernization:
- [modernization 1]
- [modernization 2]

Compatibility: Maintained
Tests: Updated

Changes:
[Description of changes]
```

**Constraints**:
- Maintain functionality
- Update incrementally
- Preserve backward compatibility
- Update tests thoroughly

**Examples**:
```
"Modernize the old authentication code to use async/await"
→ Updates legacy async code

"Refactor class components to functional components"
→ Converts React class components
```

---

## refactor-testing

**Intent**: Improve test structure and quality

**Expected Behavior**:
- Analyze existing tests
- Improve test organization
- Add missing tests
- Improve test quality
- Ensure good coverage

**Output Format**:
```
Test Refactoring

Improvements:
- [improvement 1]
- [improvement 2]

Tests Added: [count]
Tests Improved: [count]

Coverage: [coverage percentage]
```

**Constraints**:
- Don't break existing tests
- Improve test quality
- Maintain coverage
- Follow testing best practices

**Examples**:
```
"Refactor tests to be more maintainable"
→ Improves test structure

"Add missing test cases for edge cases"
→ Adds comprehensive test coverage
```

---

## Command Patterns

### Pattern: Incremental Refactoring
```
"Refactor the UserService incrementally: first extract validation, then improve error handling"
→ Refactors in safe steps
```

### Pattern: Safe Refactoring
```
"Refactor this code safely, ensuring all tests pass"
→ Refactors with test verification
```

### Pattern: Comprehensive Refactoring
```
"Refactor the authentication module: improve structure, types, and performance"
→ Comprehensive refactoring
```

---

## Refactoring Best Practices

### Start Small
- Refactor incrementally
- One change at a time
- Test after each change
- Build confidence gradually

### Maintain Functionality
- Don't change behavior
- Preserve backward compatibility
- Update tests when needed
- Verify functionality

### Measure Impact
- Measure performance changes
- Verify improvements
- Document changes
- Track progress

### Update Tests
- Update tests when refactoring
- Ensure tests still pass
- Add tests for new code
- Maintain coverage

---

## Examples

### Code Quality Refactoring
```
"Refactor this function to be more readable and maintainable"
→ Improves code quality
```

### Performance Refactoring
```
"Refactor the data fetching to improve performance"
→ Optimizes data access
```

### Structure Refactoring
```
"Refactor the project structure to organize by features"
→ Reorganizes codebase
```

---

**Next**: [audit-commands.md](audit-commands.md) - Code audit and review
