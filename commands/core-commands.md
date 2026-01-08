# Core Commands

> **Essential workflows for daily development**

These are the fundamental commands the agent should understand and execute effectively.

---

## Git Commands

### git-commit

**Intent**: Create a git commit with a clear, descriptive message

**Expected Behavior**:
- Review staged changes
- Create a commit with a clear message
- Follow conventional commit format when appropriate
- Message should describe what changed and why (if non-obvious)

**Output Format**:
```
Created commit: [commit message]
```

**Constraints**:
- Only commit when changes are staged
- Message should be clear and descriptive
- Don't commit if there are unstaged changes (unless user requests)
- Follow project's commit message conventions

**Examples**:
```
"Create a git commit for these changes"
→ Reviews changes, creates commit with descriptive message

"Commit with message: Add user authentication"
→ Creates commit with specified message
```

### git-branch

**Intent**: Create and manage git branches

**Expected Behavior**:
- Create branches with descriptive names
- Switch branches when requested
- List branches when needed
- Follow branch naming conventions

**Output Format**:
```
Created branch: [branch-name]
Switched to branch: [branch-name]
```

**Constraints**:
- Use descriptive branch names
- Follow project's branch naming conventions
- Don't create branches unnecessarily
- Check for conflicts when switching

**Examples**:
```
"Create a new branch for the user profile feature"
→ Creates branch: feature/user-profile

"Switch to the main branch"
→ Switches to main branch
```

### git-review

**Intent**: Review git changes before committing

**Expected Behavior**:
- Show diff of changes
- Highlight important changes
- Suggest improvements if needed
- Summarize changes clearly

**Output Format**:
```
Changes summary:
- [file]: [description of changes]
- [file]: [description of changes]

[Optional suggestions for improvement]
```

**Constraints**:
- Review all changes
- Be concise but thorough
- Focus on important changes
- Suggest improvements when appropriate

**Examples**:
```
"Review the git diff and suggest improvements"
→ Reviews changes, provides summary and suggestions
```

---

## Scaffolding Commands

### scaffold-component

**Intent**: Create a new component with proper structure

**Expected Behavior**:
- Create component file(s) with proper structure
- Include necessary imports
- Add basic TypeScript types (if applicable)
- Follow project's component patterns
- Create component in appropriate location

**Output Format**:
```
Created component: [ComponentName]
Location: [path]
Files created:
- [ComponentName].tsx
- [ComponentName].test.tsx (if applicable)
```

**Constraints**:
- Follow project's component structure
- Use appropriate file naming conventions
- Include necessary dependencies
- Place in correct directory

**Examples**:
```
"Create a UserProfile component"
→ Creates UserProfile component with proper structure

"Create a Button component with variants: primary, secondary"
→ Creates Button component with variant props
```

### scaffold-feature

**Intent**: Set up the structure for a new feature

**Expected Behavior**:
- Create feature directory structure
- Set up necessary files (components, services, types)
- Create basic implementation structure
- Follow project's feature organization

**Output Format**:
```
Created feature: [FeatureName]
Structure:
- components/
- services/
- types/
- hooks/ (if applicable)
```

**Constraints**:
- Follow project's feature structure
- Create appropriate directory organization
- Include necessary boilerplate
- Don't over-scaffold

**Examples**:
```
"Set up the user authentication feature"
→ Creates feature structure for authentication

"Create the dashboard feature with sidebar and main content"
→ Creates dashboard feature structure
```

### scaffold-api

**Intent**: Create API endpoint structure

**Expected Behavior**:
- Create API route/file
- Set up request/response types
- Add basic error handling
- Follow project's API patterns

**Output Format**:
```
Created API endpoint: [endpoint-path]
Files created:
- [route-file]
- [types-file] (if applicable)
```

**Constraints**:
- Follow RESTful conventions
- Use appropriate HTTP methods
- Include error handling
- Follow project's API structure

**Examples**:
```
"Create a GET /api/users endpoint"
→ Creates API endpoint for fetching users

"Create a POST /api/auth/login endpoint"
→ Creates login endpoint with request/response types
```

---

## File Operations

### create-file

**Intent**: Create a new file with appropriate content

**Expected Behavior**:
- Create file in correct location
- Include necessary boilerplate
- Follow file structure conventions
- Add appropriate imports/exports

**Output Format**:
```
Created file: [file-path]
```

**Constraints**:
- Place file in correct directory
- Follow naming conventions
- Include necessary boilerplate
- Don't create duplicate files

**Examples**:
```
"Create a utils.ts file with date formatting functions"
→ Creates utils file with date functions

"Create a types.ts file for user types"
→ Creates types file with user type definitions
```

### update-file

**Intent**: Update an existing file

**Expected Behavior**:
- Make requested changes
- Maintain file structure
- Preserve existing functionality
- Follow code style

**Output Format**:
```
Updated file: [file-path]
Changes: [brief description]
```

**Constraints**:
- Don't break existing functionality
- Maintain code style
- Preserve important comments
- Test changes when possible

---

## Development Tasks

### add-dependencies

**Intent**: Add project dependencies

**Expected Behavior**:
- Add dependencies to package.json (or equivalent)
- Install dependencies
- Update lock files
- Document why dependency is needed

**Output Format**:
```
Added dependency: [package-name]@[version]
Reason: [why it's needed]
```

**Constraints**:
- Only add necessary dependencies
- Use appropriate version ranges
- Check for existing alternatives
- Document dependency purpose

**Examples**:
```
"Add date-fns for date formatting"
→ Adds date-fns dependency

"Install React Query for data fetching"
→ Adds @tanstack/react-query
```

### setup-config

**Intent**: Configure project settings

**Expected Behavior**:
- Create/update configuration files
- Set appropriate defaults
- Follow project conventions
- Document configuration

**Output Format**:
```
Configured: [config-name]
Settings: [key settings]
```

**Constraints**:
- Use sensible defaults
- Follow project conventions
- Document important settings
- Don't override user preferences unnecessarily

---

## Code Generation

### generate-types

**Intent**: Generate TypeScript types from data

**Expected Behavior**:
- Analyze data structure
- Generate appropriate types
- Use proper TypeScript patterns
- Create reusable types

**Output Format**:
```
Generated types:
[type definitions]
```

**Constraints**:
- Use appropriate TypeScript patterns
- Make types reusable
- Include JSDoc comments when helpful
- Follow project's type conventions

### generate-tests

**Intent**: Generate test files for code

**Expected Behavior**:
- Create test file structure
- Write meaningful tests
- Cover main functionality
- Follow testing best practices

**Output Format**:
```
Generated tests: [test-file-path]
Test cases: [number] tests covering [functionality]
```

**Constraints**:
- Write meaningful tests
- Cover critical paths
- Follow project's testing patterns
- Use appropriate testing framework

---

## Command Patterns

### Pattern: Multi-Step Operations
```
"Create a UserProfile component, add it to the user page, and write tests"
→ Executes multiple commands in sequence
```

### Pattern: Conditional Operations
```
"If tests pass, create a git commit"
→ Executes conditionally based on test results
```

### Pattern: Batch Operations
```
"Create components for UserCard, UserList, and UserDetail"
→ Creates multiple related components
```

---

## Command Best Practices

### Be Explicit
- Specify exactly what you want
- Include relevant context
- Mention constraints or preferences

### Use Appropriate Commands
- Use git commands for version control
- Use scaffold commands for structure
- Use file operations for content

### Combine Commands
- Chain related operations
- Execute commands in logical order
- Provide context between commands

---

## Examples

### Complete Workflow
```
"Create a new feature for user settings:
1. Create the Settings component
2. Add it to the user page
3. Create API endpoint for saving settings
4. Write tests
5. Create a git commit"
→ Executes all steps in sequence
```

### Git Workflow
```
"Review changes, create a commit, and push to origin"
→ Reviews, commits, and pushes changes
```

### Component Creation
```
"Create a Modal component with props for title, content, and onClose"
→ Creates Modal component with specified API
```

---

**Next**: [planning-commands.md](planning-commands.md) - Architecture planning commands
