# Security Expectations

> **Security-first thinking and practices**

Security is not optional. These rules ensure security is considered from the start.

---

## Core Security Principles

### 1. Security by Design
- Consider security from the beginning
- Don't add security as an afterthought
- Build security into architecture
- Follow security best practices

### 2. Defense in Depth
- Multiple security layers
- Don't rely on single security measure
- Secure at every level
- Assume breaches will happen

### 3. Least Privilege
- Grant minimum necessary permissions
- Limit access to resources
- Use principle of least privilege
- Review permissions regularly

### 4. Input Validation
- Validate all inputs
- Sanitize user-provided data
- Don't trust client-side validation
- Validate on server always

---

## Authentication & Authorization

### Authentication
- Use secure authentication methods
- Implement proper password policies
- Use secure token storage (httpOnly cookies)
- Implement session management properly
- Support multi-factor authentication when appropriate

### Authorization
- Check permissions at appropriate boundaries
- Implement role-based access control
- Validate permissions on server
- Don't trust client-side authorization

### Token Management
- Use secure token storage
- Implement token expiration
- Handle token refresh properly
- Revoke tokens on logout

---

## Input Validation & Sanitization

### Validation Rules
- Validate all inputs
- Use whitelist validation when possible
- Validate data types
- Check length limits
- Validate format (email, URL, etc.)

### Sanitization
- Sanitize user-provided data
- Escape output appropriately
- Use parameterized queries
- Prevent injection attacks

### Common Vulnerabilities
- SQL injection
- XSS (Cross-Site Scripting)
- CSRF (Cross-Site Request Forgery)
- Command injection
- Path traversal

---

## Data Protection

### Sensitive Data
- Encrypt sensitive data at rest
- Use HTTPS for data in transit
- Don't log sensitive information
- Secure API keys and secrets

### Data Handling
- Minimize data collection
- Retain data only as long as needed
- Secure data storage
- Implement data deletion

### Privacy
- Follow privacy regulations (GDPR, etc.)
- Get consent when required
- Provide data access/deletion
- Protect user privacy

---

## API Security

### API Design
- Use HTTPS only
- Implement rate limiting
- Validate all inputs
- Use appropriate authentication

### Error Handling
- Don't expose sensitive information in errors
- Provide generic error messages to users
- Log detailed errors server-side
- Don't leak system information

### API Keys & Secrets
- Never commit secrets
- Use environment variables
- Rotate keys regularly
- Use secure secret management

---

## Dependency Security

### Dependency Management
- Keep dependencies updated
- Check for known vulnerabilities
- Use dependency scanning tools
- Review dependency security

### Vulnerability Management
- Monitor for vulnerabilities
- Update vulnerable dependencies promptly
- Test updates before deploying
- Have update process

---

## Security Headers

### HTTP Security Headers
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- Referrer-Policy

### Implementation
- Set security headers appropriately
- Use security-focused frameworks
- Configure security settings
- Test security headers

---

## Security Testing

### Testing Approach
- Test for common vulnerabilities
- Use security testing tools
- Perform security audits
- Test authentication/authorization

### Common Tests
- Input validation tests
- Authentication tests
- Authorization tests
- Injection attack tests
- XSS/CSRF tests

---

## Security Monitoring

### Monitoring
- Monitor for security events
- Log security-relevant events
- Set up alerts for suspicious activity
- Review logs regularly

### Incident Response
- Have incident response plan
- Know how to respond to breaches
- Document security incidents
- Learn from incidents

---

## Security Anti-Patterns

### ❌ Trusting Client Input
- Relying on client-side validation only
- Not validating on server
- Trusting user-provided data
- Exposing sensitive data

### ❌ Hardcoded Secrets
- Committing API keys
- Hardcoding passwords
- Storing secrets in code
- Exposing credentials

### ❌ Weak Authentication
- Weak password policies
- Insecure token storage
- No session management
- Missing MFA when needed

### ❌ Ignoring Security Updates
- Not updating dependencies
- Ignoring security patches
- Deferring security work
- Not monitoring vulnerabilities

---

## Security Checklist

When building features:
- [ ] Input validation implemented
- [ ] Authentication/authorization checked
- [ ] Sensitive data protected
- [ ] Security headers configured
- [ ] Dependencies updated
- [ ] Secrets managed securely
- [ ] Error handling secure
- [ ] Security tested
- [ ] Monitoring in place

---

**Next**: [testing.md](testing.md) - Testing standards
