# Database Deployment

## 1. What Is Database Deployment?

Database deployment involves making a database available in an environment where an application can store and retrieve information.

## 2. Common Database Types

### Relational Databases

Store information in tables with rows and columns.

Examples:
- PostgreSQL
- MySQL
- SQLite

### NoSQL Databases

Support different data models, including document-based storage.

Examples:
- MongoDB
- Firebase Firestore

## 3. Local vs Hosted Database

| Local Database | Hosted Database |
|---|---|
| Runs locally | Runs on a remote service |
| Mainly used during development | Can support deployed applications |
| Local access | Network-based access |
| Developer manages setup | Provider may manage infrastructure |

## 4. Common Database Hosting Services

- Supabase
- Neon
- MongoDB Atlas
- Firebase
- AWS RDS

Check service limits and pricing before using them.

## 5. Database Deployment Workflow

1. Select a suitable database.
2. Create the database instance.
3. Configure access credentials.
4. Configure the backend connection.
5. Create required tables or collections.
6. Run database migrations if applicable.
7. Test reading and writing data.
8. Verify access permissions.

## 6. Database Connection

A backend typically connects through a database connection string.

Example format:

`postgresql://username:password@host:5432/database`

This is an illustrative format, not a real credential.

Never publish actual connection strings in GitHub repositories.

## 7. Important Considerations

- Database access control.
- Data backups.
- Connection reliability.
- Database permissions.
- Data consistency.
- Storage limits.
- Privacy requirements.

## 8. Common Problems

- Incorrect credentials.
- Database unavailable.
- Incorrect connection string.
- Network restrictions.
- Missing database tables.
- Insufficient permissions.

## 9. Best Practices

- Protect database credentials.
- Use appropriate access permissions.
- Keep backups of important data.
- Test database operations.
- Avoid exposing databases publicly without proper security.

## Final Takeaway

A properly deployed database allows the application to store and retrieve information reliably.