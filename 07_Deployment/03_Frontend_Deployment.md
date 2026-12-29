# Frontend Deployment

## 1. What Is Frontend Deployment?

Frontend deployment is the process of making the application's user interface accessible through a website.

The frontend usually contains:

- HTML
- CSS
- JavaScript
- React or other frontend frameworks
- Images and other static assets

## 2. Common Frontend Frameworks

- React
- Angular
- Vue
- Next.js
- HTML, CSS, and JavaScript

## 3. Common Frontend Hosting Platforms

Examples:

- Vercel
- Netlify
- GitHub Pages
- AWS Amplify

Platform suitability depends on the framework and application requirements.

## 4. Typical React Deployment Process

### Step 1: Complete the Application

Make sure the frontend works locally.

### Step 2: Install Dependencies

Run:

`npm install`

This installs the packages specified in the project configuration.

### Step 3: Test the Application

Run:

`npm run dev`

Check whether the application works correctly.

### Step 4: Create a Production Build

Run:

`npm run build`

For many Vite projects, the production output is generated in the `dist` directory.

### Step 5: Select a Hosting Platform

Choose a suitable hosting provider.

### Step 6: Connect the GitHub Repository

Connect the project repository to the hosting platform.

### Step 7: Configure Build Settings

For a typical Vite React application:

- Build command: `npm run build`
- Output directory: `dist`

### Step 8: Deploy

Start the deployment process through the selected platform.

### Step 9: Verify

Open the generated website address and test the application.

## 5. Important Frontend Deployment Issues

### Blank Page

Possible causes:

- Incorrect asset paths.
- Build errors.
- Incorrect routing configuration.

### API Connection Failure

Possible causes:

- Incorrect backend URL.
- Backend is unavailable.
- CORS configuration problems.

### Environment Variable Problems

Possible causes:

- Missing variables.
- Incorrect variable names.
- Variables not configured in the hosting platform.

## 6. Best Practices

- Test the production build locally when possible.
- Keep API URLs configurable.
- Avoid placing secret keys in frontend code.
- Test navigation and page refreshes.
- Check browser console errors.
- Verify mobile responsiveness.

## 7. Hackathon Checklist

- [ ] Frontend builds successfully.
- [ ] Website loads publicly.
- [ ] Pages and navigation work.
- [ ] Backend connection works.
- [ ] Images and assets load.
- [ ] Important user workflows work.

## Final Takeaway

Frontend deployment makes the user interface publicly accessible. A successful deployment must be followed by actual browser testing.