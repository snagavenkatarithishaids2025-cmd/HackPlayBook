# Database and Data Flow Architecture

## 1. Purpose

Database architecture defines how application information is organized and stored.

Data flow architecture explains how information moves between different components.

Both are essential for building reliable applications.

## 2. What is a Database?

A database is an organized collection of information that can be stored, retrieved and updated.

Example:

A student management system may store:

- Student details.
- Course information.
- Examination marks.
- Attendance.
- Academic records.

## 3. Types of Databases

### 3.1 Relational Databases

Store information in structured tables.

Example:

| Student ID | Name | Department |
|---|---|---|
| 101 | Arun | AIDS |
| 102 | Priya | CSE |

Common technologies:
- PostgreSQL.
- MySQL.
- SQLite.

### 3.2 NoSQL Databases

Support data models other than traditional relational tables.

Common categories include:

- Document databases.
- Key-value databases.
- Wide-column databases.
- Graph databases.

Examples:
- MongoDB.
- Redis.
- Cassandra.
- Neo4j.

### 3.3 Vector Databases

Store vector representations that can be searched using similarity methods.

Examples:
- Qdrant.
- Pinecone.
- Weaviate.
- Milvus.

Useful for certain AI applications involving semantic search and retrieval.

## 4. How to Select a Database

Consider:

- Data structure.
- Query requirements.
- Transaction requirements.
- Performance.
- Data relationships.
- Deployment environment.
- Cost.
- Team experience.

Do not select a database simply because it is popular.

## 5. Basic Relational Database Concepts

### Table

Stores related records.

### Row

Represents one record.

### Column

Represents an attribute.

### Primary Key

Uniquely identifies a record.

### Foreign Key

Connects records across related tables.

Example:

```text
STUDENT
----------------
student_id
student_name


MARKS
----------------
mark_id
student_id
subject
score
```

Here, `student_id` in the Marks table can reference the Student table.

## 6. What is Data Flow?

Data flow describes how information moves through the system.

Example:

```text
       USER INPUT
           |
           v
        FRONTEND
           |
           v
       BACKEND API
           |
           v
     DATA VALIDATION
           |
           v
        DATABASE
           |
           v
     BUSINESS LOGIC
           |
           v
         OUTPUT
```

## 7. Data Flow Types

### Input Data

Information entering the system.

### Processing Data

Information being transformed or analysed.

### Stored Data

Information saved for later use.

### Output Data

Information returned to users or other components.

## 8. Data Flow in AI Applications

Example:

```text
       UPLOADED IMAGE
              |
              v
        FILE VALIDATION
              |
              v
        IMAGE PROCESSING
              |
              v
         ML INFERENCE
              |
              v
       PREDICTION RESULT
              |
              v
         BACKEND API
              |
              v
           FRONTEND
```

## 9. Data Storage Decisions

Not all data belongs in the same storage system.

| Data | Possible Storage |
|---|---|
| User accounts | Relational database |
| Application records | Relational database |
| Images and documents | Object storage |
| Temporary cache | Redis |
| Vector embeddings | Vector database |
| Logs | Logging platform |

The actual choice depends on requirements.

## 10. Database Design Principles

- Use appropriate data types.
- Define primary keys.
- Establish necessary relationships.
- Avoid unnecessary duplication.
- Create useful indexes.
- Protect sensitive information.
- Define backup and recovery strategies.

## 11. Data Consistency

Consistency means maintaining valid and reliable information across operations.

Example:

If an order is marked as paid, the application should not incorrectly show it as unpaid elsewhere.

Transactions and appropriate data-management strategies help maintain consistency.

## 12. Common Mistakes

- Storing everything without a clear schema.
- Choosing an unsuitable database.
- Ignoring relationships.
- Exposing database credentials.
- Not validating incoming data.
- Forgetting backups.
- Creating unnecessary databases.

## 13. Architecture Checklist

- [ ] Data entities identified.
- [ ] Database type selected.
- [ ] Tables or collections defined.
- [ ] Relationships identified.
- [ ] Data flow documented.
- [ ] Storage responsibilities defined.
- [ ] Access controls considered.
- [ ] Backup requirements considered.

## Expected Output

A database design and data flow representation showing how information is stored, processed and transferred.