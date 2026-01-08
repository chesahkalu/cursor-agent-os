# Planning Commands

> **Architecture and feature planning workflows**

These commands help plan features, design architecture, and make technical decisions before implementation.

---

## plan-feature

**Intent**: Plan the implementation of a feature from requirements to technical approach

**Expected Behavior**:
- Break down feature into components/tasks
- Identify dependencies and prerequisites
- Design technical approach
- Estimate complexity
- Create implementation roadmap

**Output Format**:
```
Feature Plan: [Feature Name]

Requirements:
- [requirement 1]
- [requirement 2]

Technical Approach:
- [approach detail]

Components/Tasks:
1. [task 1]
2. [task 2]

Dependencies:
- [dependency 1]

Implementation Order:
1. [step 1]
2. [step 2]

Estimated Complexity: [low/medium/high]
```

**Constraints**:
- Consider existing architecture
- Identify potential challenges
- Plan for testing
- Consider scalability

**Examples**:
```
"Plan the user authentication feature"
→ Creates comprehensive plan for auth system

"Plan a dashboard with user stats and charts"
→ Plans dashboard feature with data visualization
```

---

## plan-architecture

**Intent**: Design system architecture or major architectural changes

**Expected Behavior**:
- Analyze requirements and constraints
- Design system structure
- Identify components and their relationships
- Plan data flow
- Consider scalability and maintainability

**Output Format**:
```
Architecture Plan: [System/Feature Name]

Overview:
[High-level description]

Components:
- [Component 1]: [responsibility]
- [Component 2]: [responsibility]

Data Flow:
[Description of data flow]

Technology Choices:
- [Tech 1]: [reason]
- [Tech 2]: [reason]

Scalability Considerations:
- [consideration 1]

Trade-offs:
- [trade-off 1]
```

**Constraints**:
- Consider existing architecture
- Plan for future growth
- Document decisions and trade-offs
- Consider team capabilities

**Examples**:
```
"Plan the architecture for a real-time chat feature"
→ Designs architecture for real-time system

"Plan the migration from REST to GraphQL"
→ Plans migration architecture
```

---

## plan-refactor

**Intent**: Plan a refactoring approach for existing code

**Expected Behavior**:
- Analyze current code structure
- Identify refactoring opportunities
- Plan safe refactoring steps
- Identify risks and mitigation
- Create step-by-step plan

**Output Format**:
```
Refactoring Plan: [Code/Feature to Refactor]

Current State:
- [issue 1]
- [issue 2]

Goals:
- [goal 1]
- [goal 2]

Approach:
1. [step 1]
2. [step 2]

Risks:
- [risk 1]: [mitigation]

Testing Strategy:
- [test approach]

Rollback Plan:
- [rollback steps]
```

**Constraints**:
- Plan safe, incremental steps
- Maintain functionality throughout
- Plan for testing
- Consider rollback strategy

**Examples**:
```
"Plan refactoring the UserService to improve maintainability"
→ Plans refactoring approach

"Plan extracting authentication logic into separate module"
→ Plans extraction refactoring
```

---

## plan-api

**Intent**: Design API endpoints and contracts

**Expected Behavior**:
- Define endpoints and methods
- Design request/response schemas
- Plan error handling
- Consider versioning
- Document API contract

**Output Format**:
```
API Plan: [API Name]

Endpoints:
GET /api/[resource]
  Request: [schema]
  Response: [schema]
  Errors: [error codes]

POST /api/[resource]
  Request: [schema]
  Response: [schema]
  Errors: [error codes]

Authentication:
[Auth approach]

Versioning:
[Versioning strategy]

Error Handling:
[Error response format]
```

**Constraints**:
- Follow RESTful conventions
- Design clear contracts
- Plan for versioning
- Consider security

**Examples**:
```
"Plan the user management API"
→ Designs user CRUD API

"Plan API for file uploads with progress tracking"
→ Designs file upload API
```

---

## plan-database

**Intent**: Design database schema and data model

**Expected Behavior**:
- Analyze data requirements
- Design schema/tables
- Plan relationships
- Consider indexes
- Plan migrations

**Output Format**:
```
Database Plan: [Database/Schema Name]

Tables:
[Table Name]
  - [column]: [type] [constraints]
  - [column]: [type] [constraints]

Relationships:
- [relationship description]

Indexes:
- [index on column(s)]

Migrations:
1. [migration step 1]
2. [migration step 2]
```

**Constraints**:
- Normalize appropriately
- Plan for scalability
- Consider query patterns
- Plan migration strategy

**Examples**:
```
"Plan the database schema for a blog with posts and comments"
→ Designs blog database schema

"Plan migration from single-tenant to multi-tenant"
→ Plans database migration
```

---

## plan-integration

**Intent**: Plan integration with external services or APIs

**Expected Behavior**:
- Analyze integration requirements
- Design integration approach
- Plan error handling
- Consider rate limits
- Plan for failures

**Output Format**:
```
Integration Plan: [Service Name]

Purpose:
[Why integration is needed]

Approach:
[Integration method]

Authentication:
[Auth method]

Error Handling:
[Error handling strategy]

Rate Limiting:
[Rate limit considerations]

Fallback Strategy:
[What to do if service fails]

Testing:
[Testing approach]
```

**Constraints**:
- Plan for failures
- Consider rate limits
- Plan error handling
- Design fallback strategies

**Examples**:
```
"Plan integration with Stripe for payments"
→ Plans payment integration

"Plan integration with SendGrid for emails"
→ Plans email service integration
```

---

## plan-testing

**Intent**: Plan testing strategy for a feature or system

**Expected Behavior**:
- Identify test scenarios
- Plan test types (unit, integration, e2e)
- Design test structure
- Plan test data
- Consider coverage goals

**Output Format**:
```
Testing Plan: [Feature/System Name]

Test Types:
- Unit Tests: [scope]
- Integration Tests: [scope]
- E2E Tests: [scope]

Test Scenarios:
1. [scenario 1]
2. [scenario 2]

Test Data:
[Test data strategy]

Coverage Goals:
[Coverage targets]

Testing Tools:
- [tool 1]: [purpose]
```

**Constraints**:
- Cover critical paths
- Plan for maintainability
- Consider test performance
- Plan test data management

**Examples**:
```
"Plan testing strategy for user authentication"
→ Plans comprehensive test strategy

"Plan testing for the payment processing feature"
→ Plans payment testing approach
```

---

## plan-performance

**Intent**: Plan performance optimization approach

**Expected Behavior**:
- Identify performance bottlenecks
- Plan optimization strategies
- Design measurement approach
- Plan monitoring
- Consider trade-offs

**Output Format**:
```
Performance Plan: [Feature/System]

Current Performance:
[Baseline metrics]

Bottlenecks:
- [bottleneck 1]
- [bottleneck 2]

Optimization Strategies:
1. [strategy 1]: [expected impact]
2. [strategy 2]: [expected impact]

Measurement:
[Metrics to track]

Monitoring:
[Monitoring approach]

Trade-offs:
- [trade-off 1]
```

**Constraints**:
- Measure before optimizing
- Plan for monitoring
- Consider trade-offs
- Don't optimize prematurely

**Examples**:
```
"Plan performance optimization for the dashboard"
→ Plans dashboard performance improvements

"Plan optimizing database queries for user search"
→ Plans query optimization
```

---

## Command Patterns

### Pattern: Comprehensive Planning
```
"Plan the complete user management feature including API, database, and UI"
→ Creates comprehensive plan covering all aspects
```

### Pattern: Iterative Planning
```
"Plan the MVP first, then plan the full feature"
→ Plans in phases
```

### Pattern: Comparison Planning
```
"Plan two approaches: microservices vs monolith, and compare"
→ Plans multiple approaches for comparison
```

---

## Planning Best Practices

### Start with Requirements
- Understand what needs to be built
- Clarify ambiguous requirements
- Identify constraints

### Consider Multiple Approaches
- Evaluate alternatives
- Consider trade-offs
- Choose based on context

### Plan Incrementally
- Break into manageable pieces
- Plan MVP first
- Iterate and refine

### Document Decisions
- Record why decisions were made
- Document trade-offs
- Help future understanding

---

## Examples

### Feature Planning
```
"Plan a notification system that supports email, SMS, and push notifications"
→ Plans multi-channel notification system
```

### Architecture Planning
```
"Plan migrating from a monolith to microservices architecture"
→ Plans migration architecture
```

### Refactoring Planning
```
"Plan refactoring the authentication code to support OAuth providers"
→ Plans OAuth refactoring approach
```

---

**Next**: [implementation-commands.md](implementation-commands.md) - Implementation workflows
