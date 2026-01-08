# Node Backend Commands

> **Node.js backend-specific command patterns**

Commands for working with Node.js backend codebases.

---

## create-api-endpoint

**Intent**: Create API endpoint with proper structure

**Usage**:
```
"Create a POST /api/users endpoint"
"Create a GET /api/users/:id endpoint with validation"
```

**Expected Behavior**:
- Create route file
- Add request/response handling
- Include validation
- Add error handling

---

## create-middleware

**Intent**: Create Express/Node middleware

**Usage**:
```
"Create authentication middleware"
"Create request logging middleware"
```

**Expected Behavior**:
- Create middleware function
- Handle next() appropriately
- Add error handling
- Export middleware

---

## create-service

**Intent**: Create service layer for business logic

**Usage**:
```
"Create a UserService for user operations"
"Create an AuthService for authentication logic"
```

**Expected Behavior**:
- Create service class/object
- Implement business logic
- Add error handling
- Export service

---

**See Also**: [../commands/](../commands/) - General command patterns
