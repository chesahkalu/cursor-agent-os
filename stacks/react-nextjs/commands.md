# React/Next.js Commands

> **React and Next.js-specific command patterns**

Commands for working with React/Next.js codebases.

---

## create-component

**Intent**: Create a React component with proper structure

**Usage**:
```
"Create a UserCard component that displays user info"
"Create a Modal component with close button"
```

**Expected Behavior**:
- Create component file
- Add TypeScript types
- Include proper structure
- Add basic styling

---

## create-hook

**Intent**: Create a custom React hook

**Usage**:
```
"Create a useAuth hook for authentication"
"Create a useFetch hook for data fetching"
```

**Expected Behavior**:
- Create hook file
- Implement hook logic
- Add TypeScript types
- Document hook usage

---

## optimize-component

**Intent**: Optimize React component performance

**Usage**:
```
"Optimize the UserList component to reduce re-renders"
"Add memoization to the expensive calculation"
```

**Expected Behavior**:
- Identify performance issues
- Add appropriate optimizations
- Use React.memo/useMemo/useCallback
- Verify improvements

---

## add-nextjs-page

**Intent**: Create a Next.js page

**Usage**:
```
"Create a /users page in Next.js"
"Create a dynamic [id] route for user profiles"
```

**Expected Behavior**:
- Create page file
- Set up routing
- Add data fetching if needed
- Follow Next.js patterns

---

**See Also**: [../commands/](../commands/) - General command patterns
