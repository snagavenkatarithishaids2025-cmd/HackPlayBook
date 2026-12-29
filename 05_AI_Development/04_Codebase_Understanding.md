# Understanding an Existing Codebase with AI

## 1. What Is a Codebase?

A codebase is the collection of source code, configuration files, documentation and other files that make up a software project.

Example:

```text
project/
├── frontend/
├── backend/
├── database/
├── tests/
├── README.md
└── requirements.txt
```

## 2. Why Understand the Codebase First?

Before modifying an existing project, developers should understand:
- How the project is organised.
- Which technologies are used.
- Where the application starts.
- How components communicate.
- Where data is stored.
- How the application is executed.

Without this understanding, changes may break existing functionality.

## 3. How AI Can Help

AI can inspect relevant project files and explain:
- Folder structure.
- Main application entry points.
- Component responsibilities.
- API endpoints.
- Database models.
- Dependencies.
- Existing implementation.

## 4. Recommended Workflow

### Step 1: Inspect the structure

Ask AI to explain the project folders and their responsibilities.

### Step 2: Identify technologies

Find the programming languages, frameworks, libraries and database.

### Step 3: Locate entry points

Identify where the frontend and backend applications start.

### Step 4: Understand data flow

Understand how information travels from the user interface to the backend and database.

### Step 5: Identify dependencies

Check which files depend on other files.

### Step 6: Identify existing functionality

Understand what already works before implementing something new.

## 5. Example Prompt

"Analyse this project structure. Explain the responsibility of each major folder, identify the frontend and backend entry points, describe how data flows through the application, and list the important files I should understand before making changes. Do not modify any files."

## 6. What to Avoid

- Modifying files before understanding their purpose.
- Replacing the existing architecture unnecessarily.
- Deleting files simply because they appear unused.
- Installing new libraries without checking existing dependencies.
- Assuming the README accurately describes the current implementation.

## 7. Expected Outcome

Before development begins, the team should have:
- A basic understanding of the project.
- A list of important files.
- A clear picture of the application flow.
- Knowledge of existing dependencies.
- An understanding of where the new feature belongs.