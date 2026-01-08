# React/Next.js Rules

> **React and Next.js best practices and patterns**

These rules extend core standards with React/Next.js-specific guidance.

---

## Component Patterns

### Functional Components
- Use functional components (not class components)
- Use hooks for state and effects
- Keep components focused and small
- Extract logic into custom hooks

### Component Structure
- One component per file
- Use named exports for components
- Co-locate related files
- Keep components composable

### Props
- Define prop types with TypeScript
- Use destructuring for props
- Provide default props when appropriate
- Document prop requirements

---

## Hooks

### useState
- Use descriptive state variable names
- Initialize state appropriately
- Use functional updates when needed
- Keep state local when possible

### useEffect
- Specify dependencies correctly
- Clean up effects appropriately
- Use effect for side effects only
- Separate concerns into multiple effects

### Custom Hooks
- Extract reusable logic into hooks
- Name hooks with `use` prefix
- Return consistent hook interface
- Document hook behavior

---

## Performance

### Memoization
- Use `React.memo` for expensive components
- Use `useMemo` for expensive computations
- Use `useCallback` for function references
- Don't over-memoize

### Rendering Optimization
- Avoid unnecessary re-renders
- Use keys appropriately in lists
- Optimize list rendering
- Use virtualization for long lists

---

## Next.js Patterns

### File-Based Routing
- Use Next.js file-based routing
- Organize pages appropriately
- Use dynamic routes when needed
- Leverage API routes

### Server Components
- Use Server Components when possible (App Router)
- Use Client Components when needed
- Understand Server vs Client boundaries
- Optimize data fetching

### Data Fetching
- Use appropriate data fetching methods
- Fetch data at the right level
- Use caching appropriately
- Handle loading and error states

---

## Code Organization

### File Structure
- Co-locate related files
- Use index files for exports
- Organize by feature when appropriate
- Keep structure consistent

### Component Organization
- Group related components
- Extract shared components
- Use composition over inheritance
- Keep component tree shallow

---

## State Management

### Local State
- Use `useState` for local state
- Lift state when needed
- Keep state as local as possible
- Use context for shared state

### Global State
- Use context for theme/auth
- Use state management library when needed
- Don't overuse global state
- Keep state normalized

---

## Forms

### Form Handling
- Use controlled components
- Validate inputs
- Handle form submission
- Provide clear error messages

### Form Libraries
- Use form libraries when appropriate
- Handle validation properly
- Provide good UX
- Make forms accessible

---

## Accessibility

### Semantic HTML
- Use semantic HTML elements
- Use proper ARIA attributes
- Ensure keyboard navigation
- Test with screen readers

### React Accessibility
- Use proper form labels
- Handle focus appropriately
- Provide alt text for images
- Ensure color contrast

---

## Examples

### ✅ Good React Component
```tsx
interface UserCardProps {
  user: User;
  onEdit?: (user: User) => void;
}

export function UserCard({ user, onEdit }: UserCardProps) {
  return (
    <div className="user-card">
      <h3>{user.name}</h3>
      <p>{user.email}</p>
      {onEdit && <button onClick={() => onEdit(user)}>Edit</button>}
    </div>
  );
}
```

### ❌ Poor React Component
```tsx
export function UserCard(props: any) {
  return (
    <div>
      <div>{props.user.name}</div>
      <div>{props.user.email}</div>
    </div>
  );
}
```

---

**Next**: [commands.md](commands.md) - React/Next.js-specific commands
