# UI Taste & Anti-Generic Rules

> **Enforce high-quality, non-generic UI design**

These rules prevent generic AI-generated patterns and enforce thoughtful, purposeful design choices.

---

## Core Principles

### 1. Purpose Over Decoration
- Every visual element must have a purpose
- Avoid decorative elements without function
- Design should enhance usability, not distract
- Form follows function

### 2. Restraint Over Excess
- Less is more
- Avoid visual clutter
- Use whitespace intentionally
- Don't add elements "just because"

### 3. Consistency Over Novelty
- Consistent patterns build trust
- Novelty should serve a purpose
- Don't reinvent standard UI patterns unnecessarily
- Maintain visual language consistency

### 4. Subtle Over Flashy
- Prefer subtle elegance over attention-grabbing effects
- Animations should feel natural, not forced
- Colors should be meaningful, not arbitrary
- Effects should enhance, not dominate

---

## Banned Patterns

### ❌ Default Gradients
**Don't use:**
- Generic blue-to-purple gradients
- Rainbow gradients
- Overused gradient combinations
- Gradients without purpose

**Instead:**
- Use gradients only when they serve a purpose
- Create custom gradients that fit your brand
- Use subtle gradients for depth
- Prefer solid colors with good contrast

### ❌ Glassmorphism Overuse
**Don't use:**
- Glassmorphism everywhere
- Excessive backdrop blur
- Transparent cards on every surface
- Glass effects without purpose

**Instead:**
- Use glassmorphism sparingly and purposefully
- Only when it enhances the design
- Consider accessibility (blur can be problematic)
- Prefer solid backgrounds for readability

### ❌ Generic Color Palettes
**Don't use:**
- Default blue (#007bff) everywhere
- Generic Material Design colors
- Rainbow color schemes
- Colors without meaning

**Instead:**
- Create a meaningful color system
- Use colors that convey meaning
- Ensure proper contrast ratios
- Build a cohesive palette

### ❌ Overused Animations
**Don't use:**
- Bounce animations everywhere
- Excessive slide-ins
- Generic loading spinners
- Animation for animation's sake

**Instead:**
- Use animations to guide attention
- Keep animations subtle and fast
- Provide purpose-driven motion
- Respect user preferences (reduced motion)

### ❌ Cliché Patterns
**Don't use:**
- Generic card layouts everywhere
- Overused hero sections
- Cliché call-to-action buttons
- Template-like designs

**Instead:**
- Design for your specific use case
- Create unique layouts when needed
- Customize standard patterns
- Think about your users' needs

---

## Design Standards

### Visual Hierarchy
- Clear information hierarchy
- Important elements stand out appropriately
- Use size, color, and spacing intentionally
- Guide user attention logically

### Spacing & Layout
- Generous whitespace
- Consistent spacing system
- Clear content grouping
- Responsive and flexible layouts

### Typography
- Clear typographic hierarchy
- Readable font sizes
- Appropriate line heights
- Consistent font usage

### Color Usage
- Meaningful color choices
- Sufficient contrast (WCAG AA minimum)
- Consistent color application
- Accessible color combinations

---

## Component Design

### Buttons
- Clear visual hierarchy
- Appropriate sizing
- Meaningful states (hover, active, disabled)
- Consistent styling
- Accessible labels

### Forms
- Clear labels and placeholders
- Helpful error messages
- Logical field ordering
- Accessible form controls
- Clear validation feedback

### Cards & Containers
- Purposeful use of cards
- Appropriate elevation/shadow
- Clear content boundaries
- Consistent padding and spacing
- Not overused

### Navigation
- Clear navigation structure
- Consistent navigation patterns
- Accessible navigation
- Logical information architecture
- Mobile-friendly navigation

---

## Responsive Design

### Mobile-First
- Design for mobile first
- Progressive enhancement
- Touch-friendly targets (min 44x44px)
- Readable text sizes
- Appropriate spacing

### Breakpoints
- Use meaningful breakpoints
- Test at various screen sizes
- Don't rely on device-specific breakpoints
- Fluid layouts when possible

### Content Adaptation
- Content adapts to screen size
- Images scale appropriately
- Tables become scrollable or cards
- Navigation adapts appropriately

---

## Accessibility

### Color Contrast
- Minimum WCAG AA contrast (4.5:1 for text)
- Don't rely on color alone
- Test with color blindness simulators
- Provide alternative indicators

### Keyboard Navigation
- All interactive elements keyboard accessible
- Clear focus indicators
- Logical tab order
- Skip links for long pages

### Screen Readers
- Semantic HTML
- Proper ARIA labels
- Alt text for images
- Descriptive link text

### Motion
- Respect `prefers-reduced-motion`
- Don't use motion that causes discomfort
- Provide alternatives for animations
- Keep animations subtle

---

## Brand Consistency

### Visual Language
- Consistent design language
- Cohesive color palette
- Unified typography
- Consistent component styles

### Brand Expression
- Reflect brand personality
- Use brand colors appropriately
- Maintain brand voice in UI text
- Consistent with brand guidelines

---

## Performance Considerations

### Image Optimization
- Optimize images appropriately
- Use appropriate formats (WebP, AVIF)
- Lazy load images
- Provide appropriate sizes

### Asset Loading
- Load critical assets first
- Defer non-critical assets
- Use code splitting
- Optimize bundle sizes

---

## Examples

### ✅ Good: Purposeful Design
- Clean, focused interface
- Clear visual hierarchy
- Meaningful color usage
- Subtle, purposeful animations
- Consistent spacing and typography

### ❌ Bad: Generic AI Design
- Default blue buttons everywhere
- Excessive gradients and glassmorphism
- Generic card layouts
- Overused animations
- Rainbow color schemes
- Template-like appearance

---

## Design Review Checklist

Before finalizing UI:
- [ ] No generic/default color palettes
- [ ] No excessive gradients or glassmorphism
- [ ] Animations are purposeful and subtle
- [ ] Clear visual hierarchy
- [ ] Consistent spacing system
- [ ] Accessible color contrast
- [ ] Keyboard navigation works
- [ ] Mobile-friendly design
- [ ] Performance optimized
- [ ] Brand-consistent

---

**Next**: [color-palettes.md](color-palettes.md) - Color system rules
