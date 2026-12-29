# GitHub Repository Management

## 1. What Is Repository Management?

Repository management is the process of organising, maintaining, and controlling project files using a version control platform such as GitHub.

A repository stores source code, documentation, configuration files, and project history.

## 2. Why Is It Important?

- Organises project files.
- Supports team collaboration.
- Tracks code changes.
- Maintains project history.
- Helps recover previous versions.
- Makes project sharing easier.

## 3. Recommended Repository Structure

Example:

```text
MyProject/
│
├── frontend/
├── backend/
├── datasets/
├── models/
├── docs/
├── tests/
├── .gitignore
├── README.md
└── requirements.txt
```

The actual structure depends on the project.

## 4. Important Git Concepts

| Concept | Meaning |
|---|---|
| Repository | Project storage managed by Git |
| Commit | Saved record of changes |
| Branch | Separate development line |
| Merge | Combining changes |
| Clone | Copying a repository locally |
| Push | Sending local commits to remote |
| Pull | Retrieving remote changes |
| Pull Request | Proposal to merge changes |

## 5. Basic Git Workflow

### Step 1: Check Changes

```bash
git status
```

### Step 2: Stage Changes

```bash
git add .
```

### Step 3: Commit Changes

```bash
git commit -m "Add project feature"
```

### Step 4: Push Changes

```bash
git push origin main
```

## 6. Branch Management

Branches allow developers to work on different features independently.

Example:

```bash
git branch feature-login
git switch feature-login
```

After completing the feature, the team can create a Pull Request to merge it into the main branch.

## 7. Team Collaboration

Recommended practices:

1. Assign clear responsibilities.
2. Avoid editing the same files unnecessarily.
3. Use meaningful commit messages.
4. Review changes before merging.
5. Pull the latest changes regularly.
6. Resolve merge conflicts carefully.

## 8. .gitignore

A `.gitignore` file tells Git which files should not be tracked.

Example:

```gitignore
.env
__pycache__/
node_modules/
.venv/
dist/
```

Never upload passwords, API keys, or private credentials.

## 9. Repository Best Practices

- Keep the README updated.
- Use meaningful folder names.
- Avoid uploading unnecessary generated files.
- Maintain organised commits.
- Protect important branches.
- Review contributions before merging.
- Document project setup instructions.

## 10. Hackathon Application

For every hackathon project:

1. Create a GitHub repository.
2. Add the initial project structure.
3. Assign team responsibilities.
4. Use branches when working on separate features.
5. Commit changes regularly.
6. Review and integrate contributions.
7. Update project documentation.

## Final Takeaway

Good repository management keeps project code organised, supports collaboration, and preserves the development history for future improvements.