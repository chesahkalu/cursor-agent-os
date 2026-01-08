# Audit Commands

> **Code review, quality checks, and security audits**

These commands help review code for quality, security, performance, and best practices.

---

## audit-code

**Intent**: Comprehensive code quality review

**Expected Behavior**:
- Review code structure and organization
- Check code quality and readability
- Identify potential bugs
- Suggest improvements
- Check adherence to standards

**Output Format**:
```
Code Audit: [File/Component Name]

Structure: [Good/Needs Improvement]
Quality: [Rating]
Readability: [Rating]

Issues Found:
- [Issue 1]: [Severity] - [Description]
- [Issue 2]: [Severity] - [Description]

Suggestions:
- [Suggestion 1]
- [Suggestion 2]

Overall Assessment: [Summary]
```

**Constraints**:
- Be thorough but constructive
- Prioritize important issues
- Provide actionable suggestions
- Consider context

**Examples**:
```
"Audit the UserService for code quality"
→ Reviews service code comprehensively

"Review this component for potential issues"
→ Audits component code
```

---

## audit-security

**Intent**: Security-focused code review

**Expected Behavior**:
- Check for security vulnerabilities
- Review authentication/authorization
- Check input validation
- Review data handling
- Identify security risks

**Output Format**:
```
Security Audit: [Component/Feature]

Vulnerabilities:
- [Vulnerability 1]: [Severity] - [Description] - [Fix]
- [Vulnerability 2]: [Severity] - [Description] - [Fix]

Security Issues:
- [Issue 1]: [Description]
- [Issue 2]: [Description]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]

Security Rating: [Rating]
```

**Constraints**:
- Focus on security-critical areas
- Identify real vulnerabilities
- Provide fix suggestions
- Consider OWASP guidelines

**Examples**:
```
"Audit the authentication code for security issues"
→ Reviews auth security

"Check the API endpoints for security vulnerabilities"
→ Audits API security
```

---

## audit-performance

**Intent**: Performance analysis and optimization opportunities

**Expected Behavior**:
- Identify performance bottlenecks
- Analyze resource usage
- Check for optimization opportunities
- Measure current performance
- Suggest improvements

**Output Format**:
```
Performance Audit: [Component/Feature]

Current Performance:
[Metrics]

Bottlenecks:
- [Bottleneck 1]: [Impact] - [Location]
- [Bottleneck 2]: [Impact] - [Location]

Optimization Opportunities:
- [Opportunity 1]: [Expected Impact]
- [Opportunity 2]: [Expected Impact]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]

Performance Rating: [Rating]
```

**Constraints**:
- Measure before suggesting
- Focus on real bottlenecks
- Consider trade-offs
- Don't optimize prematurely

**Examples**:
```
"Audit the dashboard for performance issues"
→ Analyzes dashboard performance

"Review database queries for performance problems"
→ Audits query performance
```

---

## audit-accessibility

**Intent**: Accessibility review and WCAG compliance check

**Expected Behavior**:
- Check color contrast
- Review keyboard navigation
- Check ARIA labels
- Review semantic HTML
- Identify accessibility issues

**Output Format**:
```
Accessibility Audit: [Component/Page]

WCAG Compliance: [Level]

Issues Found:
- [Issue 1]: [WCAG Guideline] - [Description] - [Fix]
- [Issue 2]: [WCAG Guideline] - [Description] - [Fix]

Accessibility Score: [Score]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]
```

**Constraints**:
- Check WCAG AA minimum
- Test with screen readers when possible
- Verify keyboard navigation
- Check color contrast

**Examples**:
```
"Audit the login form for accessibility"
→ Reviews form accessibility

"Check the entire app for WCAG compliance"
→ Comprehensive accessibility audit
```

---

## audit-tests

**Intent**: Review test quality and coverage

**Expected Behavior**:
- Analyze test coverage
- Review test quality
- Check test structure
- Identify missing tests
- Suggest improvements

**Output Format**:
```
Test Audit: [Component/Feature]

Coverage: [Percentage]
Coverage Gaps:
- [Missing test 1]
- [Missing test 2]

Test Quality:
- [Quality aspect 1]: [Rating]
- [Quality aspect 2]: [Rating]

Issues:
- [Issue 1]: [Description]
- [Issue 2]: [Description]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]
```

**Constraints**:
- Check critical paths
- Review test quality
- Identify gaps
- Suggest improvements

**Examples**:
```
"Audit test coverage for the UserService"
→ Reviews test coverage and quality

"Review tests for the authentication feature"
→ Audits auth tests
```

---

## audit-architecture

**Intent**: Review system architecture and design

**Expected Behavior**:
- Analyze architecture patterns
- Check separation of concerns
- Review component relationships
- Identify architectural issues
- Suggest improvements

**Output Format**:
```
Architecture Audit: [System/Module]

Architecture Patterns: [Patterns Used]

Strengths:
- [Strength 1]
- [Strength 2]

Issues:
- [Issue 1]: [Description] - [Impact]
- [Issue 2]: [Description] - [Impact]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]

Architecture Rating: [Rating]
```

**Constraints**:
- Consider scalability
- Review maintainability
- Check for technical debt
- Suggest practical improvements

**Examples**:
```
"Audit the overall application architecture"
→ Reviews system architecture

"Review the authentication module architecture"
→ Audits module design
```

---

## audit-dependencies

**Intent**: Review project dependencies for security and maintenance

**Expected Behavior**:
- Check for security vulnerabilities
- Review dependency versions
- Identify outdated packages
- Check for unused dependencies
- Suggest updates

**Output Format**:
```
Dependency Audit

Security Vulnerabilities:
- [Package]: [Vulnerability] - [Severity] - [Fix]

Outdated Packages:
- [Package]: [Current] → [Latest]

Unused Dependencies:
- [Package 1]
- [Package 2]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]
```

**Constraints**:
- Check for known vulnerabilities
- Review update compatibility
- Consider breaking changes
- Prioritize security updates

**Examples**:
```
"Audit project dependencies for security issues"
→ Reviews dependencies

"Check for outdated packages that need updating"
→ Identifies outdated dependencies
```

---

## audit-best-practices

**Intent**: Review adherence to best practices and standards

**Expected Behavior**:
- Check coding standards compliance
- Review design patterns usage
- Check documentation
- Identify best practice violations
- Suggest improvements

**Output Format**:
```
Best Practices Audit

Standards Compliance: [Rating]

Violations:
- [Violation 1]: [Standard] - [Description] - [Fix]
- [Violation 2]: [Standard] - [Description] - [Fix]

Missing Practices:
- [Practice 1]: [Description]
- [Practice 2]: [Description]

Recommendations:
- [Recommendation 1]
- [Recommendation 2]
```

**Constraints**:
- Check project standards
- Review industry best practices
- Consider context
- Provide actionable suggestions

**Examples**:
```
"Audit code for best practices compliance"
→ Reviews best practices

"Check if the codebase follows React best practices"
→ Reviews React-specific practices
```

---

## Command Patterns

### Pattern: Comprehensive Audit
```
"Audit the entire authentication module: code quality, security, and performance"
→ Comprehensive audit covering multiple aspects
```

### Pattern: Focused Audit
```
"Audit the API endpoints specifically for security vulnerabilities"
→ Focused security audit
```

### Pattern: Comparison Audit
```
"Compare the old and new implementation and audit both"
→ Comparative audit
```

---

## Audit Best Practices

### Be Constructive
- Provide actionable feedback
- Explain issues clearly
- Suggest fixes
- Prioritize important issues

### Be Thorough
- Check all relevant aspects
- Don't miss critical issues
- Consider context
- Review comprehensively

### Be Practical
- Focus on real issues
- Consider trade-offs
- Suggest feasible improvements
- Don't be overly critical

---

## Examples

### Code Quality Audit
```
"Audit the UserService for code quality and potential bugs"
→ Comprehensive code review
```

### Security Audit
```
"Audit the payment processing code for security vulnerabilities"
→ Security-focused review
```

### Performance Audit
```
"Audit the dashboard for performance bottlenecks"
→ Performance analysis
```

---

**See Also**: [../rules/advanced/](../rules/advanced/) - Advanced rules for quality standards
