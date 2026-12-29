# System Diagrams

## 1. Purpose

System diagrams visually explain how an application is organized and how its components interact.

They help developers, judges and team members understand technical decisions.

A diagram should communicate architecture clearly without unnecessary complexity.

## 2. Common Diagram Types

### 2.1 High-Level Architecture Diagram

Shows the major components of the system.

Example:

```text
           USER
             |
             v
          FRONTEND
             |
             v
          BACKEND
          /     \
         v       v
     DATABASE   ML MODEL
```

Use it to explain the overall structure.

### 2.2 Flowchart

Shows the sequence of operations.

Example:

```text
       START
         |
         v
     USER INPUT
         |
         v
    VALIDATION
         |
      +--+--+
      |     |
    VALID  INVALID
      |     |
      v     v
  PROCESS  ERROR
      |
      v
    OUTPUT
      |
      v
     END
```

### 2.3 Sequence Diagram

Shows interactions between components over time.

Example:

```text
User       Frontend       Backend
 |            |              |
 |--Request-->|              |
 |            |--API Call--->|
 |            |              |
 |            |<--Response---|
 |<--Result---|              |
```

### 2.4 Entity Relationship Diagram

Shows relationships between database entities.

Example:

```text
STUDENT
--------
student_id
name

    |
    | one-to-many
    v

MARKS
--------
mark_id
student_id
score
```

### 2.5 Deployment Diagram

Shows where application components run.

Example:

```text
          INTERNET
              |
              v
        HOSTED FRONTEND
              |
              v
         CLOUD BACKEND
              |
         +----+----+
         |         |
         v         v
      DATABASE   ML SERVICE
```

## 3. C4 Model

The C4 model is a useful way of describing software architecture at different levels.

It contains four main diagram levels.

### Level 1 — System Context

Shows the software system, its users and external systems.

### Level 2 — Container

Shows major deployable or executable parts of the system.

For example:
- Web application.
- API application.
- Database.

Here, "container" does not necessarily mean Docker.

### Level 3 — Component

Shows the internal components of a particular container.

### Level 4 — Code

Shows implementation-level structures such as classes and interfaces.

For hackathons, the first three levels are often more useful than detailed code diagrams.

## 4. Diagram Tools

| Tool | Purpose |
|---|---|
| Draw.io | General architecture diagrams |
| Mermaid | Text-based diagrams |
| PlantUML | UML diagrams |
| Lucidchart | Diagram creation |
| Excalidraw | Simple visual sketches |

## 5. Mermaid Example

Mermaid allows diagrams to be created using text.

Example:

```mermaid
flowchart TD
    A[User] --> B[Frontend]
    B --> C[Backend API]
    C --> D[ML Model]
    C --> E[Database]
    D --> C
    C --> B
```

This can be rendered in compatible Markdown tools.

## 6. Diagram Best Practices

- Use meaningful component names.
- Show communication direction.
- Label important connections.
- Avoid unnecessary details.
- Use consistent shapes.
- Keep diagrams readable.
- Match diagrams with the actual implementation.

## 7. Which Diagram Should We Use?

| Requirement | Diagram |
|---|---|
| Explain overall system | High-level architecture |
| Explain process | Flowchart |
| Explain component communication | Sequence diagram |
| Explain database relationships | ER diagram |
| Explain hosting structure | Deployment diagram |
| Explain system at different levels | C4 model |

## 8. Common Mistakes

- Creating diagrams that do not match the code.
- Using too many components.
- Missing important communication paths.
- Mixing unrelated information.
- Making diagrams difficult to read.

## 9. Expected Output

A collection of clear architecture diagrams that communicate the design to developers and stakeholders.