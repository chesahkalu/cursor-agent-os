# Implementation Commands

> **Step-by-step implementation workflows**

These commands guide the agent through implementing features, components, and functionality systematically.

---

## implement-feature

**Intent**: Implement a complete feature following a structured approach

**Expected Behavior**:
- Break feature into implementation steps
- Implement step by step
- Test as you go
- Handle errors appropriately
- Follow project patterns

**Output Format**:
```
Implementing Feature: [Feature Name]

Step 1: [Step description]
✓ Completed: [what was done]

Step 2: [Step description]
✓ Completed: [what was done]

Feature Implementation Complete
```

**Constraints**:
- Follow planned approach (if planning was done)
- Implement incrementally
- Test each step
- Handle errors from the start

**Examples**:
```
"Implement the user authentication feature"
→ Implements auth feature step by step

"Implement user profile editing with validation"
→ Implements profile editing feature
```

---

## implement-component

**Intent**: Create a component with proper structure, props, and functionality

**Expected Behavior**:
- Create component file(s)
- Define TypeScript types/interfaces
- Implement component logic
- Add proper styling
- Include error handling
- Create tests

**Output Format**:
```
Created Component: [ComponentName]

Files:
- [ComponentName].tsx
- [ComponentName].test.tsx
- [ComponentName].types.ts (if needed)

Props:
- [prop]: [type] - [description]

Features:
- [feature 1]
- [feature 2]
```

**Constraints**:
- Follow component patterns
- Use proper TypeScript types
- Handle edge cases
- Make component reusable when appropriate

**Examples**:
```
"Implement a UserCard component that displays user info"
→ Creates UserCard component

"Implement a Modal component with close button and backdrop"
→ Creates Modal component
```

---

## implement-api

**Intent**: Create API endpoints with proper structure and error handling

**Expected Behavior**:
- Create route/endpoint file
- Define request/response types
- Implement endpoint logic
- Add validation
- Handle errors appropriately
- Add authentication if needed

**Output Format**:
```
Created API Endpoint: [Method] [Path]

Request:
[Request schema]

Response:
[Response schema]

Error Handling:
[Error responses]

Authentication: [Required/Optional]
```

**Constraints**:
- Follow RESTful conventions
- Validate inputs
- Handle errors properly
- Use appropriate status codes
- Secure endpoints appropriately

**Examples**:
```
"Implement GET /api/users endpoint"
→ Creates users endpoint

"Implement POST /api/auth/login with validation"
→ Creates login endpoint
```

---

## implement-database

**Intent**: Create database schema, migrations, and models

**Expected Behavior**:
- Create migration files
- Define schema/tables
- Set up relationships
- Create model classes/types
- Add indexes if needed

**Output Format**:
```
Database Implementation: [Schema/Table Name]

Migration: [migration-file]
Schema:
[Schema definition]

Models:
[Model definitions]

Relationships:
[Relationship definitions]
```

**Constraints**:
- Follow database conventions
- Plan migrations carefully
- Add appropriate indexes
- Consider data integrity

**Examples**:
```
"Implement the users table with migration"
→ Creates users table and migration

"Implement the posts and comments tables with relationships"
→ Creates blog schema
```

---

## implement-form

**Intent**: Create forms with validation and error handling

**Expected Behavior**:
- Create form component
- Add form fields
- Implement validation
- Handle form submission
- Display errors appropriately
- Handle loading states

**Output Format**:
```
Created Form: [Form Name]

Fields:
- [field]: [type] - [validation rules]

Validation:
[Validation approach]

Error Handling:
[Error display approach]

Submission:
[Submission handling]
```

**Constraints**:
- Validate all inputs
- Provide clear error messages
- Handle loading states
- Make forms accessible

**Examples**:
```
"Implement a login form with email and password validation"
→ Creates login form

"Implement a user registration form with all fields"
→ Creates registration form
```

---

## implement-authentication

**Intent**: Implement authentication and authorization

**Expected Behavior**:
- Set up authentication flow
- Implement login/signup
- Handle tokens/sessions
- Add authorization checks
- Secure endpoints
- Handle errors

**Output Format**:
```
Authentication Implementation

Components:
- Login: [implementation]
- Signup: [implementation]
- Auth Guard: [implementation]

Token Management:
[Token handling approach]

Authorization:
[Authorization checks]

Security:
[Security measures]
```

**Constraints**:
- Follow security best practices
- Handle tokens securely
- Validate all inputs
- Protect sensitive endpoints

**Examples**:
```
"Implement JWT-based authentication"
→ Implements JWT auth system

"Implement OAuth login with Google"
→ Implements OAuth integration
```

---

## implement-testing

**Intent**: Write tests for code/features

**Expected Behavior**:
- Create test files
- Write unit tests
- Write integration tests if needed
- Test edge cases
- Ensure good coverage

**Output Format**:
```
Test Implementation: [Component/Feature]

Test File: [test-file-path]

Test Cases:
✓ [test case 1]
✓ [test case 2]

Coverage: [coverage percentage]
```

**Constraints**:
- Test critical paths
- Cover edge cases
- Write maintainable tests
- Follow testing best practices

**Examples**:
```
"Write tests for the UserService"
→ Creates comprehensive tests

"Write tests for the login form"
→ Creates form tests
```

---

## implement-error-handling

**Intent**: Add comprehensive error handling to code

**Expected Behavior**:
- Identify error scenarios
- Add try-catch blocks
- Create error types
- Handle errors appropriately
- Provide user-friendly messages
- Log errors appropriately

**Output Format**:
```
Error Handling Implementation

Error Types:
- [ErrorType]: [when it occurs]

Error Handling:
- [scenario]: [handling approach]

User Messages:
[User-friendly error messages]

Logging:
[Error logging approach]
```

**Constraints**:
- Handle all error scenarios
- Provide meaningful messages
- Don't expose sensitive info
- Log appropriately

**Examples**:
```
"Add error handling to the API endpoints"
→ Adds comprehensive error handling

"Implement error boundaries for React components"
→ Adds React error boundaries
```

---

## implement-validation

**Intent**: Add input validation and data validation

**Expected Behavior**:
- Define validation rules
- Implement validation logic
- Validate on client and server
- Provide clear error messages
- Handle validation errors

**Output Format**:
```
Validation Implementation

Validation Rules:
- [field]: [rules]

Client Validation:
[Client-side validation]

Server Validation:
[Server-side validation]

Error Messages:
[Error message format]
```

**Constraints**:
- Validate all inputs
- Validate on both client and server
- Provide clear error messages
- Use appropriate validation libraries

**Examples**:
```
"Add validation to the user registration form"
→ Implements form validation

"Implement email validation for user emails"
→ Adds email validation
```

---

## Command Patterns

### Pattern: Incremental Implementation
```
"Implement the user feature step by step: first the API, then the UI"
→ Implements in phases
```

### Pattern: Test-Driven Implementation
```
"Write tests first, then implement the UserService"
→ Implements with TDD approach
```

### Pattern: Complete Feature
```
"Implement the complete notification system: database, API, and UI"
→ Implements full feature stack
```

---

## Implementation Best Practices

### Start Small
- Implement MVP first
- Add features incrementally
- Test as you go
- Refine iteratively

### Follow Patterns
- Use project's established patterns
- Follow coding standards
- Maintain consistency
- Reuse existing code

### Handle Errors Early
- Add error handling from the start
- Don't defer error handling
- Test error scenarios
- Provide good error messages

### Test Continuously
- Write tests as you implement
- Test each component
- Ensure good coverage
- Fix bugs early

---

## Examples

### Component Implementation
```
"Implement a DataTable component with sorting, filtering, and pagination"
→ Creates comprehensive table component
```

### API Implementation
```
"Implement a REST API for blog posts with CRUD operations"
→ Creates blog API endpoints
```

### Feature Implementation
```
"Implement a real-time chat feature with WebSockets"
→ Implements chat system
```

---

**Next**: [refactoring-commands.md](refactoring-commands.md) - Safe refactoring patterns
