# Environment Variables and Secrets

## 1. What Are Environment Variables?

Environment variables are configuration values provided to an application from outside its source code.

They help applications use different settings in different environments.

Examples:
- API URLs.
- Database connection strings.
- Application settings.
- Service configuration.

## 2. What Are Secrets?

Secrets are sensitive values that should not be publicly exposed.

Examples:
- API keys.
- Database passwords.
- Access tokens.
- Authentication credentials.

## 3. Why Are They Important?

Hardcoding sensitive information in source code can expose credentials to anyone who can access the repository.

Environment variables help separate application configuration from source code.

## 4. Example Using Python

Install python-dotenv:

```bash
pip install python-dotenv
```

Example `.env` file:

```env
DATABASE_URL=your_database_url
API_KEY=your_api_key
```

Example Python code:

```python
import os
from dotenv import load_dotenv

load_dotenv()

database_url = os.getenv("DATABASE_URL")
api_key = os.getenv("API_KEY")
```

## 5. Protecting the .env File

Add this to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

This prevents local environment files from being tracked by Git.

An `.env.example` file can show the required variable names without containing real secrets.

Example:

```env
DATABASE_URL=
API_KEY=
```

## 6. Configuring Variables During Deployment

Most hosting platforms provide an environment-variable configuration section.

The developer adds the required variables there.

The deployed application reads those values when it starts.

## 7. Common Mistakes

- Uploading `.env` to GitHub.
- Hardcoding API keys.
- Using incorrect variable names.
- Forgetting production variables.
- Sharing credentials in screenshots or messages.

## 8. Best Practices

1. Never publish secrets.
2. Use environment variables.
3. Keep `.env` in `.gitignore`.
4. Use separate credentials for different environments.
5. Rotate exposed credentials immediately.
6. Give services only the permissions they need.

## Final Takeaway

Environment variables manage application configuration, while secrets protect sensitive information.