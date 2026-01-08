# Color System Rules

> **Meaningful, accessible, and cohesive color systems**

Colors should convey meaning, ensure accessibility, and create a cohesive visual experience.

---

## Core Color Principles

### 1. Meaningful Colors
- Colors should convey semantic meaning
- Use colors consistently for similar concepts
- Don't use colors arbitrarily
- Build a color language

### 2. Accessibility First
- Ensure sufficient contrast ratios
- Don't rely on color alone
- Test with color blindness simulators
- Provide alternative indicators

### 3. Cohesive System
- Limited, intentional color palette
- Consistent color application
- Clear color roles and purposes
- Scalable color system

### 4. Purpose Over Decoration
- Colors serve a purpose
- Avoid decorative color use
- Use color to guide attention
- Don't overuse color

---

## Color System Structure

### Primary Colors
- Main brand/identity color
- Used for primary actions
- Should be distinctive and accessible
- Limited use (don't overuse)

### Secondary Colors
- Supporting brand colors
- Used for variety and emphasis
- Complement primary color
- Used sparingly

### Semantic Colors
- Success (green)
- Warning (yellow/orange)
- Error (red)
- Info (blue)
- Neutral (gray)

### Neutral Colors
- Grays for text and backgrounds
- Sufficient range for hierarchy
- Accessible contrast ratios
- Foundation of the system

---

## Semantic Color Usage

### Success (Green)
- Successful actions
- Positive feedback
- Completed states
- Confirmation messages

**Usage:**
- Success messages
- Completed checkmarks
- Positive indicators
- Confirmation buttons (when appropriate)

### Warning (Yellow/Orange)
- Cautionary states
- Important notices
- Pending actions
- Attention-needed states

**Usage:**
- Warning messages
- Pending indicators
- Important notices
- Cautionary states

### Error (Red)
- Errors and failures
- Destructive actions
- Critical issues
- Validation errors

**Usage:**
- Error messages
- Validation errors
- Destructive action buttons
- Critical alerts

### Info (Blue)
- Informational content
- Links (when appropriate)
- Neutral information
- Helpful guidance

**Usage:**
- Informational messages
- Help text
- Links (if not using brand color)
- Neutral information

---

## Color Contrast Requirements

### Text Contrast
- **Normal text**: Minimum 4.5:1 contrast ratio (WCAG AA)
- **Large text**: Minimum 3:1 contrast ratio (WCAG AA)
- **Enhanced**: 7:1 contrast ratio (WCAG AAA) preferred
- Test all text/background combinations

### Interactive Elements
- Buttons and links: Sufficient contrast
- Focus indicators: High contrast
- Hover states: Clear visual change
- Disabled states: Reduced but readable

### Background Colors
- Ensure text is readable on all backgrounds
- Test with various content
- Consider dark mode compatibility
- Provide sufficient contrast

---

## Color Accessibility

### Color Blindness
- Don't rely on color alone
- Use icons, shapes, or text with color
- Test with color blindness simulators
- Provide alternative indicators

**Example:**
- ❌ Bad: Red text for errors only
- ✅ Good: Red text + error icon + "Error:" label

### High Contrast Mode
- Ensure colors work in high contrast mode
- Test with system high contrast settings
- Provide sufficient contrast ratios
- Don't break functionality

### Dark Mode
- Design color system for both light and dark
- Ensure readability in both modes
- Adjust colors appropriately
- Test thoroughly

---

## Building a Color Palette

### Step 1: Define Brand Colors
- Choose 1-2 primary brand colors
- Select complementary colors
- Ensure accessibility
- Consider brand personality

### Step 2: Define Semantic Colors
- Success: Usually green, but can vary
- Warning: Usually yellow/orange
- Error: Usually red
- Info: Usually blue
- Ensure all meet contrast requirements

### Step 3: Define Neutral Scale
- Create gray scale (8-10 shades)
- Ensure sufficient range
- Test contrast ratios
- Use for text and backgrounds

### Step 4: Define Usage Rules
- When to use each color
- What each color means
- Consistent application
- Document the system

---

## Color Naming Conventions

### Semantic Names (Preferred)
- `primary`, `secondary`
- `success`, `warning`, `error`, `info`
- `text-primary`, `text-secondary`
- `background`, `surface`
- `border`

### Avoid Generic Names
- ❌ `blue`, `red`, `green`
- ❌ `color1`, `color2`
- ❌ `dark`, `light` (too vague)

### Use Descriptive Names
- ✅ `primary`, `success`, `error`
- ✅ `text-primary`, `background-surface`
- ✅ `border-subtle`, `accent-brand`

---

## Color Implementation

### CSS Variables (Recommended)
```css
:root {
  --color-primary: #0066cc;
  --color-success: #22c55e;
  --color-error: #ef4444;
  --color-text-primary: #1a1a1a;
  --color-background: #ffffff;
}
```

### Design Tokens
- Use design token system when possible
- Centralize color definitions
- Easy to update across system
- Supports theming

### Color Utilities
- Create utility classes/functions
- Consistent color application
- Easy to maintain
- Type-safe when possible

---

## Common Mistakes

### ❌ Too Many Colors
- Using too many different colors
- No clear color system
- Inconsistent color usage
- Overwhelming palette

### ❌ Insufficient Contrast
- Text not readable on backgrounds
- Low contrast ratios
- Not testing accessibility
- Relying on default colors

### ❌ Arbitrary Colors
- Colors without meaning
- Inconsistent color usage
- No color system
- Random color choices

### ❌ Overusing Brand Colors
- Primary color everywhere
- No visual hierarchy
- Losing meaning
- Tiring to look at

---

## Color System Checklist

When creating/using colors:
- [ ] Limited, intentional palette
- [ ] Semantic colors defined
- [ ] Sufficient contrast ratios (WCAG AA minimum)
- [ ] Tested with color blindness simulators
- [ ] Don't rely on color alone
- [ ] Consistent color usage
- [ ] Documented color system
- [ ] Dark mode considered
- [ ] Meaningful color choices
- [ ] Accessible in all contexts

---

## Examples

### ✅ Good Color System
- Limited palette (5-8 main colors)
- Clear semantic meaning
- Sufficient contrast
- Consistent usage
- Accessible
- Documented

### ❌ Bad Color System
- Too many colors
- No clear meaning
- Insufficient contrast
- Inconsistent usage
- Not accessible
- Undocumented

---

**Next**: [typography.md](typography.md) - Typography standards
