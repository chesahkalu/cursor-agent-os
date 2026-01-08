# Performance Discipline

> **Performance optimization principles and practices**

Performance matters, but only when it matters. These rules guide when and how to optimize.

---

## Core Performance Principles

### 1. Measure First
- Don't optimize without measuring
- Profile to find real bottlenecks
- Optimize what matters, not everything
- Verify improvements with metrics

### 2. Optimize Strategically
- Focus on critical paths
- Consider user-perceived performance
- Optimize for common cases
- Don't optimize prematurely

### 3. Balance Performance and Maintainability
- Don't sacrifice readability for speed
- Clear code is often fast code
- Optimize when there's a real problem
- Document performance-critical code

### 4. Consider the Full Stack
- Frontend performance
- Backend performance
- Database performance
- Network performance

---

## Frontend Performance

### Code Splitting
- Split code by route
- Lazy load components
- Load code when needed
- Reduce initial bundle size

### Asset Optimization
- Optimize images (WebP, AVIF)
- Compress assets
- Use CDN for static assets
- Minimize bundle size

### Rendering Performance
- Avoid unnecessary re-renders
- Use React.memo appropriately
- Optimize list rendering
- Use virtualization for long lists

### Caching Strategies
- Cache API responses appropriately
- Use browser caching
- Implement service workers when beneficial
- Cache static assets

---

## Backend Performance

### Database Optimization
- Optimize queries
- Use appropriate indexes
- Avoid N+1 queries
- Use connection pooling

### Caching
- Cache expensive computations
- Cache database queries when appropriate
- Use Redis/Memcached for distributed caching
- Invalidate cache appropriately

### Async Processing
- Use queues for long-running tasks
- Process tasks asynchronously
- Don't block request handlers
- Use background jobs appropriately

### API Performance
- Optimize response sizes
- Use pagination
- Implement rate limiting
- Use appropriate HTTP caching

---

## Performance Measurement

### Metrics to Track
- Response times
- Throughput
- Error rates
- Resource usage
- User-perceived performance

### Tools
- Performance profilers
- APM tools
- Browser DevTools
- Database query analyzers

### Baseline Establishment
- Establish performance baselines
- Set performance budgets
- Monitor performance over time
- Alert on performance degradation

---

## Optimization Techniques

### Algorithm Optimization
- Choose appropriate algorithms
- Optimize time complexity
- Consider space complexity
- Use efficient data structures

### Code Optimization
- Avoid unnecessary computations
- Cache expensive operations
- Use appropriate patterns
- Optimize hot paths

### Infrastructure Optimization
- Use appropriate hosting
- Scale horizontally when needed
- Use CDN for static assets
- Optimize network requests

---

## Performance Anti-Patterns

### ❌ Premature Optimization
- Optimizing before measuring
- Optimizing the wrong things
- Adding complexity unnecessarily
- Sacrificing readability for speed

### ❌ Over-Optimization
- Optimizing everything
- Micro-optimizations that don't matter
- Complex optimizations for minimal gain
- Optimizing at the expense of maintainability

### ❌ Ignoring Performance
- Not measuring performance
- Ignoring performance budgets
- Not monitoring performance
- Deferring performance work indefinitely

---

## Performance Checklist

When optimizing:
- [ ] Measured current performance
- [ ] Identified real bottlenecks
- [ ] Optimized critical paths
- [ ] Verified improvements
- [ ] Maintained code quality
- [ ] Documented optimizations
- [ ] Set up monitoring

---

**Next**: [security.md](security.md) - Security expectations
