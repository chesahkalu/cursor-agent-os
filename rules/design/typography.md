# Typography Standards

> **Clear, readable, and hierarchical typography**

Typography is fundamental to good design. These rules ensure text is readable, accessible, and well-structured.

---

## Core Typography Principles

### 1. Readability First
- Text must be easily readable
- Appropriate font sizes
- Sufficient line height
- Good contrast ratios

### 2. Clear Hierarchy
- Visual hierarchy through size, weight, and spacing
- Consistent heading structure
- Clear content organization
- Logical information flow

### 3. Consistency
- Consistent font usage
- Standardized sizing scale
- Uniform spacing
- Cohesive typographic system

### 4. Accessibility
- Readable font sizes (minimum 16px for body)
- Sufficient line height (1.5-1.6 for body)
- Good contrast ratios
- Scalable text

---

## Font Selection

### Font Families
- Choose readable, web-safe fonts
- Limit font families (1-2 typically)
- Consider loading performance
- Test readability

### Font Pairing
- Pair fonts thoughtfully
- Usually: 1 for headings, 1 for body
- Ensure fonts complement each other
- Don't use too many fonts

### Web Fonts
- Optimize font loading
- Use font-display: swap
- Subset fonts when possible
- Consider variable fonts

---

## Type Scale

### Standard Scale
Use a consistent type scale (e.g., 1.125, 1.25, 1.5, 2):

```
h1: 2rem (32px)
h2: 1.75rem (28px)
h3: 1.5rem (24px)
h4: 1.25rem (20px)
h5: 1.125rem (18px)
h6: 1rem (16px)
body: 1rem (16px)
small: 0.875rem (14px)
```

### Responsive Scaling
- Scale appropriately for screen size
- Maintain readability on mobile
- Use relative units (rem, em)
- Test at various sizes

---

## Font Sizes

### Minimum Sizes
- **Body text**: Minimum 16px (1rem)
- **Small text**: Minimum 14px (0.875rem)
- **Headings**: Appropriate to hierarchy
- **Mobile**: Ensure readability

### Size Guidelines
- Don't go below 14px for any text
- Body text: 16-18px typically
- Headings: Scale appropriately
- Line length: 45-75 characters ideal

---

## Line Height

### Standard Line Heights
- **Body text**: 1.5-1.6 (150-160%)
- **Headings**: 1.2-1.3 (120-130%)
- **Tight text**: 1.2-1.4
- **Loose text**: 1.6-1.8

### Line Height Guidelines
- Too tight: Hard to read
- Too loose: Wastes space
- Adjust based on font
- Test readability

---

## Font Weight

### Weight Usage
- **Body text**: Regular (400) or Medium (500)
- **Headings**: Medium (500) to Bold (700)
- **Emphasis**: Medium (500) or Semibold (600)
- **Light text**: Light (300) sparingly

### Weight Guidelines
- Don't use too many weights
- Maintain clear hierarchy
- Ensure readability
- Test on various screens

---

## Text Alignment

### Alignment Rules
- **Body text**: Left-aligned (or justified for long text)
- **Headings**: Left-aligned typically
- **Center**: Use sparingly, for emphasis
- **Right**: Rare, for specific contexts

### Alignment Guidelines
- Left-align for readability
- Center-align sparingly
- Right-align for numbers/tables
- Justify only for long-form content

---

## Text Color & Contrast

### Contrast Requirements
- **Body text**: Minimum 4.5:1 contrast (WCAG AA)
- **Large text**: Minimum 3:1 contrast
- **Headings**: Same as body text
- **Enhanced**: 7:1 contrast preferred

### Color Guidelines
- Dark text on light background (standard)
- Light text on dark background (dark mode)
- Ensure sufficient contrast
- Test accessibility

---

## Spacing

### Letter Spacing
- **Body text**: Normal (0)
- **Headings**: Slightly tighter (-0.02em to -0.05em)
- **Uppercase**: Increase spacing (0.1em)
- **Small text**: Slightly tighter

### Word Spacing
- Normal word spacing typically
- Adjust only if needed
- Ensure readability
- Don't over-adjust

### Paragraph Spacing
- Consistent spacing between paragraphs
- Usually 1-1.5em
- More space after headings
- Clear content separation

---

## Heading Hierarchy

### Semantic Structure
- Use proper heading levels (h1-h6)
- One h1 per page
- Logical heading order
- Don't skip levels

### Visual Hierarchy
- Clear size differences
- Consistent styling
- Appropriate weight
- Good spacing

### Heading Guidelines
- h1: Page title, largest
- h2: Major sections
- h3: Subsections
- h4-h6: Further nesting

---

## Lists

### List Styling
- Consistent list markers
- Appropriate indentation
- Good spacing
- Readable formatting

### List Types
- **Unordered**: Bullets or custom markers
- **Ordered**: Numbers or letters
- **Definition**: Terms and definitions
- Style consistently

---

## Links

### Link Styling
- Clearly distinguishable from body text
- Consistent styling
- Clear hover states
- Accessible focus indicators

### Link Guidelines
- Underline or color (or both)
- Sufficient contrast
- Clear hover feedback
- Descriptive link text

---

## Responsive Typography

### Mobile Considerations
- Readable font sizes
- Appropriate line height
- Good spacing
- Touch-friendly targets

### Fluid Typography
- Use clamp() for fluid sizing
- Scale between breakpoints
- Maintain readability
- Test at various sizes

---

## Typography System

### Create a System
- Define font families
- Establish type scale
- Set line heights
- Define spacing
- Document usage

### Implementation
- Use CSS variables/tokens
- Consistent application
- Easy to maintain
- Scalable system

---

## Common Mistakes

### ❌ Too Small Text
- Text below 14px
- Hard to read
- Poor accessibility
- Mobile issues

### ❌ Poor Hierarchy
- Unclear heading structure
- Inconsistent sizing
- No visual hierarchy
- Confusing organization

### ❌ Too Many Fonts
- Multiple font families
- Inconsistent usage
- Performance issues
- Visual chaos

### ❌ Poor Contrast
- Insufficient contrast
- Hard to read
- Accessibility issues
- User experience problems

### ❌ Inconsistent Spacing
- Random spacing
- No system
- Inconsistent rhythm
- Poor readability

---

## Typography Checklist

When implementing typography:
- [ ] Readable font sizes (min 16px body)
- [ ] Sufficient line height (1.5-1.6 body)
- [ ] Good contrast ratios (WCAG AA)
- [ ] Clear heading hierarchy
- [ ] Consistent font usage
- [ ] Appropriate spacing
- [ ] Responsive scaling
- [ ] Accessible implementation
- [ ] Documented system
- [ ] Tested readability

---

## Examples

### ✅ Good Typography
- Clear hierarchy
- Readable sizes
- Good contrast
- Consistent spacing
- Appropriate line height
- Cohesive system

### ❌ Poor Typography
- Unclear hierarchy
- Too small text
- Poor contrast
- Inconsistent spacing
- Random sizing
- No system

---

**Next**: [animations.md](animations.md) - Animation restraint rules
