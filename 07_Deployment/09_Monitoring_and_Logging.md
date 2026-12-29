# Monitoring and Logging

## 1. What Is Monitoring?

Monitoring is the process of observing an application's behaviour and performance.

It helps developers identify whether the application is working correctly.

## 2. What Is Logging?

Logging is the process of recording events that occur inside an application.

Logs can help developers understand errors and investigate unexpected behaviour.

## 3. What Should Be Monitored?

- Application availability.
- API response times.
- Server resource usage.
- Error rates.
- Database connectivity.
- Application performance.

## 4. What Should Be Logged?

- Application startup events.
- API requests.
- Unexpected errors.
- Failed operations.
- Important system events.

Avoid recording passwords, API keys, or unnecessary personal information.

## 5. Monitoring Tools

Examples:
- Sentry
- Grafana
- Prometheus
- Datadog
- Cloud provider monitoring tools

Choose tools according to project requirements and available resources.

## 6. Basic Python Logging

```python
import logging

logging.basicConfig(level=logging.INFO)

logging.info("Application started")
logging.warning("Unexpected configuration")
logging.error("Request failed")
```

## 7. Monitoring Workflow

1. Deploy the application.
2. Enable suitable logs.
3. Check application availability.
4. Observe errors and performance.
5. Investigate unexpected behaviour.
6. Fix problems and verify the solution.

## 8. Common Problems

- Missing logs.
- Too many unnecessary logs.
- Unhandled exceptions.
- Slow API responses.
- Application downtime.
- Exposed sensitive information in logs.

## 9. Best Practices

- Use meaningful log messages.
- Record important errors.
- Monitor application health.
- Protect log data.
- Avoid logging sensitive credentials.
- Review logs after deployment.

## Final Takeaway

Monitoring shows how an application is performing, while logging provides information that helps developers investigate its behaviour.