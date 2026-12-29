# Deployment Fundamentals

## 1. What Is Deployment?

Deployment is the process of making a software application available in an environment where users can access and use it.

During development, an application usually runs on a developer's computer. Deployment makes it accessible through a server or hosting platform.

**Example:**

A React application running on `localhost:5173` is available only on the developer's computer.

After deployment, users can access it through a public website address.

## 2. Why Is Deployment Important?

- Makes applications accessible to users.
- Allows judges to test hackathon projects.
- Helps teams demonstrate working solutions.
- Supports real-world application usage.
- Makes testing with different users easier.

## 3. Localhost vs Deployment

| Local Development | Deployment |
|---|---|
| Runs on your computer | Runs on a hosting environment |
| Mainly used by developers | Accessible to intended users |
| Uses local configurations | Uses deployment configurations |
| May use local databases | May use hosted databases |

## 4. Common Deployment Components

A modern web application may contain:

1. **Frontend:** The user interface.
2. **Backend:** Handles application logic and requests.
3. **Database:** Stores application information.
4. **External APIs:** Provide third-party services.
5. **Hosting Platform:** Runs and serves the application.

## 5. Common Hosting Platforms

Examples include:

- Vercel
- Netlify
- Render
- Railway
- AWS
- Microsoft Azure
- Google Cloud

Each platform has different features, limitations, and pricing.

## 6. Deployment Types

### Static Deployment
Used for applications that mainly serve HTML, CSS, JavaScript, and static assets.

### Server Deployment
Used when an application needs backend processing.

### Container Deployment
Packages an application and its dependencies into a container.

### Cloud Deployment
Runs application services using cloud infrastructure.

## 7. Important Deployment Terms

| Term | Meaning |
|---|---|
| Hosting | Providing an environment to run an application |
| Domain | Human-readable website address |
| Server | System that handles application requests |
| Build | Preparing application files for deployment |
| Environment | Configuration in which software runs |
| Production | Environment used by actual users |
| Rollback | Returning to an earlier working version |

## 8. Common Mistakes

- Deploying without testing locally.
- Forgetting environment variables.
- Exposing secret keys.
- Incorrect API URLs.
- Not configuring database access.
- Assuming a successful build means the application works.

## 9. Best Practices

- Test the application before deployment.
- Keep secrets outside source code.
- Use version control.
- Check deployment logs.
- Test the public application after deployment.
- Maintain a backup plan for demonstrations.

## 10. Hackathon Application

Before presenting a hackathon project:

1. Confirm the application runs locally.
2. Deploy frontend and backend.
3. Connect required services.
4. Test important user workflows.
5. Verify the public URL.
6. Prepare a backup demonstration.

## Final Takeaway

Deployment is not simply uploading code. It involves preparing the application, configuring its services, making it accessible, and verifying that it works correctly.