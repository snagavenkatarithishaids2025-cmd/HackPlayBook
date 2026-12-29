# Security and Scalability

## 1. Purpose

A working application must also protect information and operate reliably.

Security protects the system from unauthorized access and misuse.

Scalability describes the ability of a system to handle changing workloads.

## 2. Authentication

Authentication verifies who a user is.

Example:

A user logs in using their registered credentials.

The system verifies the identity before granting access.

## 3. Authorization

Authorization determines what an authenticated user is allowed to do.

Example:

- Student: View personal records.
- Teacher: View assigned student records.
- Administrator: Manage system information.

Authentication and authorization are different concepts.

## 4. Application Security

Important security practices:

### Input Validation

Check information received from users.

### Access Control

Allow users to access only permitted resources.

### Secret Management

Keep API keys, passwords and tokens out of source code.

### HTTPS

Protect communication between clients and servers.

### Database Security

Restrict database access and protect stored information.

### Dependency Security

Check libraries and packages for known vulnerabilities.

## 5. Common Security Risks

Examples include:

- SQL injection.
- Cross-site scripting.
- Broken access control.
- Exposed credentials.
- Insecure API endpoints.
- Misconfigured cloud storage.

Use security guidance such as OWASP Top 10 to understand common web application risks.

## 6. What is Scalability?

Scalability is the ability of a system to accommodate changes in workload.

Example:

An application initially handles 100 users.

Later, it may need to support 10,000 users.

Its architecture and infrastructure may need to change to handle the increased workload.

## 7. Vertical Scaling

Vertical scaling means increasing the resources of an existing machine.

Examples:
- More CPU.
- More RAM.
- Faster storage.

Advantages:
- Simple to understand.
- Often easier to implement initially.

Limitations:
- Hardware has practical limits.
- Larger machines may become expensive.

## 8. Horizontal Scaling

Horizontal scaling means adding more machines or application instances.

Example:

```text
          LOAD BALANCER
                |
         +------+------+
         |             |
         v             v
      SERVER A      SERVER B
         |             |
         +------+------+
                |
                v
             DATABASE
```

Advantages:
- Can distribute workloads.
- Supports larger deployments.

Limitations:
- More infrastructure complexity.
- Requires suitable coordination and shared-state handling.

## 9. Load Balancing

A load balancer distributes incoming requests across available application instances.

This can improve availability and resource utilization.

## 10. Caching

Caching stores frequently accessed information temporarily to reduce repeated processing.

Example:

A dashboard may cache frequently requested statistics.

Common technology:

Redis.

Caching requires suitable expiration and invalidation strategies to avoid serving outdated information.

## 11. Reliability

Reliability concerns whether a system performs its intended functions consistently.

Important techniques:

- Error handling.
- Monitoring.
- Logging.
- Backups.
- Health checks.
- Retry policies where appropriate.
- Fallback mechanisms.

Retries should be used carefully to avoid duplicate operations.

## 12. Monitoring

Monitoring helps developers understand the current state of an application.

Monitor:
- CPU usage.
- Memory usage.
- Response time.
- Error rates.
- Database performance.
- API availability.

## 13. Hackathon Security Priorities

Even a prototype should:

- Protect credentials.
- Validate inputs.
- Restrict sensitive operations.
- Avoid exposing private data.
- Use HTTPS when deployed.
- Handle errors safely.

## 14. Common Mistakes

- Ignoring security because it is a prototype.
- Adding complex scaling infrastructure unnecessarily.
- Storing passwords in plain text.
- Exposing API keys.
- Ignoring backups.
- Using retries without considering duplicate operations.

## Expected Output

A practical security and reliability plan with justified scalability considerations.