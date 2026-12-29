# Performance and Reliability Testing

## 1. What Is Performance Testing?

Performance testing evaluates how an application behaves under different workloads.

It helps determine whether the application responds efficiently and handles expected usage.

## 2. Important Performance Metrics

### Response Time

How long the application takes to respond.

### Throughput

How many requests or operations the application processes during a given period.

### Latency

The time taken for an operation or request to complete.

### Resource Utilisation

How much CPU, memory, network or storage the application uses.

### Error Rate

The proportion of requests that fail.

## 3. Types of Performance Testing

### Load Testing

Checks application behaviour under expected workload.

### Stress Testing

Evaluates behaviour beyond normal operating conditions.

### Spike Testing

Checks how the application handles sudden workload changes.

### Endurance Testing

Checks whether the application remains stable during extended operation.

### Scalability Testing

Evaluates how performance changes when resources or workload increase.

## 4. Reliability Testing

Reliability testing checks whether an application can operate consistently over time.

Important areas:
- Failure handling.
- Recovery.
- Data consistency.
- Service availability.
- Dependency failures.
- Repeated execution.

## 5. Useful Tools

- Apache JMeter
- k6
- Locust
- Lighthouse
- Prometheus
- Grafana

## 6. Example

Suppose a web application is expected to support 100 concurrent users.

A load test can simulate an appropriate workload and measure:
- Response time.
- Failed requests.
- Throughput.
- Resource usage.

The test results help determine whether the application meets its performance requirements.

## 7. Performance Improvement Areas

- Database query optimisation.
- Caching.
- Efficient API design.
- Image optimisation.
- Reducing unnecessary requests.
- Appropriate resource allocation.
- Background processing for suitable tasks.

## 8. Core Principle

Do not claim that an application is scalable or fast without measuring its behaviour under a defined workload.