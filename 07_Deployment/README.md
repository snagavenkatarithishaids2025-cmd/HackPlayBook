# Module 07 — Deployment

## Overview

Deployment is the process of making an application available for users through the internet or a suitable hosting environment.

This module explains how to prepare, configure, deploy, and maintain hackathon projects.

The goal is to help teams move from a locally running application to a working and accessible application.

## Topics Covered

1. Deployment Fundamentals
2. Development, Testing, and Production Environments
3. Frontend Deployment
4. Backend Deployment
5. Database Deployment
6. Environment Variables and Secrets
7. Docker Fundamentals
8. CI/CD Fundamentals
9. Monitoring and Logging
10. Deployment Troubleshooting
11. Hackathon Deployment Workflow

## Deployment Workflow

1. Complete the application locally.
2. Test frontend, backend, and database connections.
3. Configure environment variables.
4. Select suitable hosting platforms.
5. Deploy the frontend and backend.
6. Connect the database and external services.
7. Test the deployed application.
8. Monitor errors and fix deployment issues.

## Core Principles

- Keep deployment simple and reliable.
- Never expose API keys or passwords in public repositories.
- Test the deployed application, not just the local version.
- Choose platforms based on project requirements.
- Keep a backup deployment plan for hackathon demonstrations.
- Verify platform pricing, limits, and availability before choosing a service.

## Expected Outcome

After completing this module, a team should understand how to deploy a web application, configure its services, identify common deployment problems, and prepare a reliable application for a hackathon demonstration.

## Final Goal

Make the project accessible, functional, and ready for real-world demonstration.

## Production Engineering Concepts

During deployment, evaluate the production engineering concepts required to run the application reliably.

Consider:

- **Reverse Proxy:** Manage incoming requests and route them to backend services.
- **Docker:** Package applications and dependencies into containers.
- **Kubernetes:** Orchestrate containers when the system requires it.
- **CI/CD:** Automate application builds, tests and deployment.
- **Load Balancing:** Distribute traffic across multiple application instances.
- **API Gateway:** Manage access to multiple backend services.

Refer to the central [Production Engineering Concepts](../PRODUCTION_ENGINEERING_CONCEPTS.md) document for explanations.

**Remember:** Do not introduce complex infrastructure into a small MVP without a real requirement.