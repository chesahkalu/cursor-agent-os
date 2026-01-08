# Optimization Guidelines

> **When and how to optimize code**

Optimization should be strategic and measured. These guidelines help optimize effectively.

---

## Core Optimization Principles

### 1. Measure First
- Profile before optimizing
- Identify real bottlenecks
- Measure improvements
- Don't optimize blindly

### 2. Optimize Strategically
- Focus on critical paths
- Optimize what users notice
- Consider 80/20 rule
- Don't optimize everything

### 3. Consider Trade-offs
- Performance vs. maintainability
- Speed vs. memory
- Complexity vs. speed
- Make informed decisions

### 4. Optimize Incrementally
- Optimize one thing at a time
- Measure each optimization
- Verify improvements
- Build up gradually

---

## When to Optimize

### ✅ Good Times to Optimize
- Measured performance problem
- User-reported performance issues
- Performance budget exceeded
- Clear bottleneck identified

### ❌ Not Good Times
- Before measuring
- Hypothetical performance issues
- Premature optimization
- Without understanding problem

---

## Optimization Process

### 1. Measure Baseline
- Establish performance baseline
- Identify metrics to track
- Measure current performance
- Document baseline

### 2. Identify Bottlenecks
- Profile the code
- Find slow operations
- Identify resource usage
- Focus on critical paths

### 3. Optimize
- Choose optimization strategy
- Implement optimization
- Test optimization
- Verify functionality

### 4. Measure Improvement
- Measure after optimization
- Compare to baseline
- Verify improvement
- Document results

---

## Optimization Techniques

### Algorithm Optimization
- Choose better algorithms
- Improve time complexity
- Optimize data structures
- Reduce computational complexity

### Code Optimization
- Cache expensive operations
- Avoid unnecessary computations
- Optimize hot paths
- Use efficient patterns

### Database Optimization
- Optimize queries
- Add appropriate indexes
- Reduce N+1 queries
- Use connection pooling

### Frontend Optimization
- Code splitting
- Lazy loading
- Asset optimization
- Rendering optimization

---

## Performance Metrics

### Metrics to Track
- Response time
- Throughput
- Resource usage
- Error rate
- User-perceived performance

### Measurement Tools
- Profilers
- APM tools
- Browser DevTools
- Database analyzers
- Performance monitoring

---

## Optimization Anti-Patterns

### ❌ Premature Optimization
- Optimizing before measuring
- Optimizing the wrong things
- Adding complexity unnecessarily
- Sacrificing readability

### ❌ Over-Optimization
- Optimizing everything
- Micro-optimizations
- Complex optimizations for minimal gain
- Optimizing at expense of maintainability

### ❌ Optimizing Without Measuring
- Guessing bottlenecks
- Optimizing wrong things
- Not verifying improvements
- Wasting time

---

## Optimization Checklist

When optimizing:
- [ ] Measured baseline performance
- [ ] Identified real bottlenecks
- [ ] Chose appropriate optimization
- [ ] Implemented optimization
- [ ] Tested functionality
- [ ] Measured improvement
- [ ] Verified improvement
- [ ] Documented changes

---

**See Also**: [performance.md](performance.md) - Performance discipline
