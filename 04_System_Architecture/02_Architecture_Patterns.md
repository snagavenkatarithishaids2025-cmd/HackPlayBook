# Architecture Patterns

## 1. What is an Architecture Pattern?

An architecture pattern is a commonly used way of organizing software components.

Different patterns solve different engineering problems.

Selecting the right pattern helps determine how an application should be structured.

## 2. Monolithic Architecture

### What is it?

In monolithic architecture, the main application functionality is developed and deployed as one application.

Its internal code can still be organized into separate modules.

### Example

An online library application containing:

- Login.
- Book management.
- Borrowing.
- User profiles.
- Reports.

All these functionalities exist within one application.

### Structure

```text
       FRONTEND
           |
           v
    MONOLITHIC BACKEND
           |
           v
        DATABASE
```

### Advantages

- Simple to develop initially.
- Easy to run locally.
- Straightforward deployment.
- Convenient for small teams.

### Disadvantages

- Large applications can become difficult to maintain.
- Independent scaling of individual modules is difficult.
- Changes may affect unrelated functionality.

### When to use?

- Hackathon MVPs.
- Small applications.
- Early-stage products.
- Projects with limited development time.

## 3. Layered Architecture

### What is it?

Layered architecture organizes an application into layers based on responsibilities.

A common structure contains:

1. Presentation Layer.
2. Business Logic Layer.
3. Data Access Layer.
4. Database.

### Structure

```text
    PRESENTATION LAYER
             |
             v
     BUSINESS LOGIC
             |
             v
       DATA ACCESS
             |
             v
         DATABASE
```

### Explanation

**Presentation Layer:** Handles user interaction.

**Business Logic Layer:** Implements application rules.

**Data Access Layer:** Handles database operations.

**Database:** Stores information.

### Advantages

- Clear separation of responsibilities.
- Easier maintenance.
- Easier testing.
- Suitable for structured applications.

### Disadvantages

- Can introduce unnecessary layers in very small projects.
- Poorly designed dependencies can make changes difficult.

### When to use?

- Business applications.
- Management systems.
- Student portals.
- Applications with clear processing stages.

## 4. Microservices Architecture

### What is it?

Microservices architecture divides an application into independently deployable services.

Each service handles a specific business capability.

### Example

An e-commerce platform:

```text
             FRONTEND
                 |
          API GATEWAY
                 |
       +---------+---------+
       |         |         |
       v         v         v
     USER      ORDER    PAYMENT
    SERVICE   SERVICE   SERVICE
       |         |         |
       v         v         v
       DB        DB        DB
```

### Advantages

- Services can be developed independently.
- Individual services can be scaled.
- Different technologies can be used when justified.

### Disadvantages

- More complicated deployment.
- Network communication introduces failure possibilities.
- Monitoring becomes more difficult.
- Data consistency requires careful handling.

### When to use?

- Large applications.
- Systems with independently evolving business services.
- Teams that can manage distributed infrastructure.

**Important:** Microservices are not automatically better than monolithic architecture.

For most short hackathons, a modular monolith is often more practical.

## 5. Event-Driven Architecture

### What is it?

Event-driven architecture uses events to communicate that something has happened.

An event is a record of an occurrence.

Example:

When a customer places an order, an event called `OrderPlaced` may be generated.

Other components can react to that event.

### Structure

```text
       ORDER SERVICE
             |
             v
        ORDER EVENT
             |
             v
       MESSAGE BROKER
          /      \
         v        v
     PAYMENT   NOTIFICATION
      SERVICE     SERVICE
```

### Common technologies

- RabbitMQ
- Apache Kafka
- AWS EventBridge

### Advantages

- Components can operate independently.
- Supports asynchronous processing.
- Useful for workflows involving multiple services.

### Disadvantages

- Debugging can be more difficult.
- Event ordering may matter.
- Duplicate event handling must be considered.
- System monitoring requires care.

### When to use?

- Notification systems.
- Order processing.
- Background jobs.
- Systems with asynchronous workflows.

## 6. Serverless Architecture

### What is it?

Serverless architecture uses managed cloud services to run application functionality without requiring the developer to manage traditional servers.

The cloud provider manages much of the underlying infrastructure.

### Example

```text
        USER REQUEST
              |
              v
         API GATEWAY
              |
              v
        CLOUD FUNCTION
              |
              v
          DATABASE
```

Examples:
- AWS Lambda.
- Azure Functions.
- Google Cloud Functions.

### Advantages

- Reduced server management.
- Can scale automatically depending on the platform.
- Useful for event-triggered operations.

### Disadvantages

- Platform-specific limitations.
- Execution and resource limits.
- Cold-start delays may occur.
- Costs depend on usage and configuration.

## 7. Architecture Comparison

| Pattern | Complexity | Typical Use |
|---|---|---|
| Monolithic | Low initially | Small applications |
| Layered | Low–Medium | Structured business applications |
| Microservices | High | Large distributed systems |
| Event-driven | Medium–High | Asynchronous workflows |
| Serverless | Depends on design | Event-based cloud applications |

These patterns are not always mutually exclusive. A system can combine layered organization with a monolithic deployment or use event-driven components alongside other patterns.

## 8. How to Select a Pattern

Ask:

1. How large is the application?
2. How many developers are working on it?
3. How much time is available?
4. Does the system require independent scaling?
5. Does it need asynchronous processing?
6. What infrastructure is available?
7. Can the team maintain the selected architecture?

## 9. Hackathon Recommendation

Start with:

- A modular monolith for most small applications.
- Separate frontend and backend when useful.
- A database suited to the data.
- External APIs when they genuinely provide value.
- Background processing only when required.

Introduce microservices or event-driven infrastructure only when the requirements justify the additional complexity.

## Expected Output

A justified architecture-pattern selection based on project requirements, team capability and available resources.