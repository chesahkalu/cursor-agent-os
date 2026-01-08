# Animation Restraint Rules

> **Purposeful, subtle, and accessible animations**

Animations should enhance the user experience, not distract or cause discomfort. These rules ensure animations serve a purpose and respect user preferences.

---

## Core Animation Principles

### 1. Purpose-Driven
- Every animation must have a purpose
- Guide user attention
- Provide feedback
- Enhance understanding

### 2. Subtle & Fast
- Animations should be subtle
- Keep durations short (200-300ms typically)
- Don't draw unnecessary attention
- Feel natural, not forced

### 3. Respect User Preferences
- Honor `prefers-reduced-motion`
- Provide alternatives
- Don't force motion
- Accessibility first

### 4. Performance Conscious
- Smooth 60fps animations
- Use GPU-accelerated properties
- Avoid layout thrashing
- Optimize for performance

---

## When to Animate

### ✅ Good Uses
- **State changes**: Show transitions between states
- **Feedback**: Confirm user actions
- **Loading**: Indicate progress
- **Navigation**: Smooth transitions
- **Focus**: Guide attention
- **Micro-interactions**: Delightful details

### ❌ Avoid Animations For
- Decoration without purpose
- Attention-grabbing effects
- Overused patterns (bounce, shake)
- Slow, blocking animations
- Motion that causes discomfort

---

## Animation Duration

### Standard Durations
- **Micro-interactions**: 100-200ms
- **UI transitions**: 200-300ms
- **Page transitions**: 300-500ms
- **Complex animations**: 500ms max
- **Loading**: Indeterminate or progress-based

### Duration Guidelines
- Faster is usually better
- Don't make users wait
- Match animation to importance
- Test perceived speed

---

## Easing Functions

### Standard Easings
- **Ease-out**: Most common (ease-out, cubic-bezier)
- **Ease-in-out**: Smooth transitions
- **Linear**: Rare, for specific cases
- **Custom**: When needed for brand

### Easing Guidelines
- Use ease-out for most animations
- Natural feeling curves
- Avoid bouncy easings (usually)
- Test how it feels

---

## Animation Properties

### GPU-Accelerated (Preferred)
- `transform` (translate, scale, rotate)
- `opacity`
- `filter` (with caution)
- Smooth, performant

### Avoid Animating
- `width`, `height`, `top`, `left`
- `margin`, `padding`
- Causes layout recalculation
- Poor performance

### Best Practices
```css
/* Good: GPU-accelerated */
.element {
  transform: translateX(100px);
  opacity: 0;
}

/* Bad: Layout properties */
.element {
  left: 100px;
  width: 200px;
}
```

---

## Common Animation Patterns

### Fade In/Out
- Use for: Appearing/disappearing content
- Duration: 200-300ms
- Easing: ease-out
- Common and expected

### Slide In/Out
- Use for: Navigation, modals, panels
- Duration: 200-300ms
- Easing: ease-out
- Direction should make sense

### Scale
- Use for: Focus, emphasis, micro-interactions
- Duration: 150-200ms
- Easing: ease-out
- Subtle scaling (1.05-1.1x)

### Rotate
- Use for: Loading indicators, icons
- Duration: Varies
- Easing: linear (for continuous)
- Purposeful rotation

---

## Reduced Motion

### Honor Preferences
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Provide Alternatives
- Instant transitions for reduced motion
- Static alternatives
- Don't break functionality
- Test with reduced motion

---

## Loading Animations

### Loading States
- Show loading indicators
- Provide progress when possible
- Don't block unnecessarily
- Clear feedback

### Skeleton Screens
- Show content structure
- Indicate loading state
- Better than spinners
- Maintain layout

### Spinners
- Use sparingly
- Appropriate size
- Accessible (ARIA labels)
- Don't overuse

---

## Micro-Interactions

### Button Interactions
- Subtle hover effects
- Clear active states
- Feedback on click
- Don't overdo it

### Form Interactions
- Focus states
- Validation feedback
- Smooth transitions
- Clear indicators

### Hover Effects
- Subtle changes
- Clear feedback
- Not distracting
- Purposeful

---

## Page Transitions

### Navigation
- Smooth transitions
- Not too slow
- Maintain context
- Clear direction

### Modal/Dialog
- Smooth appearance
- Backdrop fade
- Appropriate timing
- Clear focus management

---

## Performance

### 60fps Target
- Smooth animations
- No jank or stutter
- Optimize for performance
- Test on various devices

### Optimization Techniques
- Use `will-change` sparingly
- Use `transform` and `opacity`
- Avoid layout properties
- Debounce/throttle when needed

### Testing
- Test on various devices
- Check performance
- Monitor frame rates
- Optimize bottlenecks

---

## Animation Accessibility

### Motion Sensitivity
- Some users sensitive to motion
- Honor reduced motion preferences
- Provide static alternatives
- Don't cause discomfort

### Focus Management
- Maintain focus during animations
- Don't trap focus
- Clear focus indicators
- Accessible navigation

### Screen Readers
- Don't rely on animation alone
- Provide text alternatives
- ARIA labels when needed
- Clear state changes

---

## Common Mistakes

### ❌ Too Much Animation
- Animating everything
- Overwhelming users
- Distracting from content
- Poor performance

### ❌ Too Slow
- Long durations
- Making users wait
- Frustrating experience
- Poor UX

### ❌ Bouncy/Excessive
- Overused bounce effects
- Attention-grabbing
- Unprofessional
- Distracting

### ❌ Ignoring Preferences
- Not honoring reduced motion
- Forcing animations
- Accessibility issues
- Poor UX

### ❌ Poor Performance
- Animating layout properties
- Too many simultaneous animations
- Not optimized
- Janky animations

---

## Animation Checklist

When implementing animations:
- [ ] Animation has a clear purpose
- [ ] Duration is appropriate (200-300ms typically)
- [ ] Uses GPU-accelerated properties
- [ ] Honors `prefers-reduced-motion`
- [ ] Smooth 60fps performance
- [ ] Doesn't distract from content
- [ ] Provides clear feedback
- [ ] Tested on various devices
- [ ] Accessible implementation
- [ ] Not overused

---

## Examples

### ✅ Good Animation
- Subtle fade-in (200ms)
- Smooth slide transition
- Purposeful micro-interaction
- Respects reduced motion
- Smooth performance

### ❌ Bad Animation
- Excessive bounce effect
- Slow, blocking animation
- Animating layout properties
- Ignores user preferences
- Poor performance

---

**Next**: [creativity-guardrails.md](creativity-guardrails.md) - Creative but controlled
