# Docker Fundamentals

## 1. What Is Docker?

Docker is a platform used to package applications and their dependencies into containers.

A container provides a consistent environment for running an application.

## 2. Why Use Docker?

Applications sometimes work on one computer but fail on another because of differences in:

- Software versions.
- Installed dependencies.
- Operating systems.
- Runtime configurations.

Docker helps reduce these differences.

## 3. Important Docker Concepts

| Concept | Meaning |
|---|---|
| Dockerfile | Instructions for building an image |
| Image | Package used to create containers |
| Container | Running instance of an image |
| Docker Engine | Software that runs containers |
| Docker Hub | Registry for sharing container images |
| Volume | Storage that can persist outside a container |

## 4. Basic Docker Workflow

1. Create application code.
2. Write a Dockerfile.
3. Build a Docker image.
4. Run a container.
5. Test the application.

## 5. Example FastAPI Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## 6. Basic Commands

Build an image:

```bash
docker build -t my-backend .
```

Run a container:

```bash
docker run -p 8000:8000 my-backend
```

List running containers:

```bash
docker ps
```

Stop a container:

```bash
docker stop CONTAINER_ID
```

## 7. Docker Compose

Docker Compose helps run multiple related services together.

For example, a project might contain:

- Frontend.
- Backend.
- Database.

These services can be configured through a `compose.yaml` file.

## 8. When Should Hackathon Teams Use Docker?

Docker is useful when:
- Multiple developers need consistent environments.
- Backend dependencies are complex.
- The application has multiple services.
- The deployment platform supports containers.

It is not compulsory for every hackathon project.

## 9. Best Practices

- Use appropriate base images.
- Avoid including secrets in images.
- Keep images reasonably small.
- Document how to run containers.
- Test the container before deployment.

## Final Takeaway

Docker helps package applications into consistent environments, making development and deployment easier.