# Git and GitHub Collaboration in AI-Assisted Development

## 1. Why Version Control Matters

Version control tracks changes made to a software project.

It helps developers:
- Track modifications.
- Collaborate with teammates.
- Restore previous versions.
- Review code changes.
- Manage separate development tasks.

## 2. Git and GitHub

Git is a version control system.

GitHub is a platform for hosting Git repositories and collaborating on software projects.

## 3. Important Git Concepts

### Repository
The project tracked by Git.

### Commit
A recorded set of changes.

### Branch
An independent line of development.

### Merge
Combining changes from different branches.

### Pull Request
A proposal to merge changes into another branch, allowing review.

## 4. Common Git Commands

```bash
git status
```
Checks the current repository status.

```bash
git add .
```
Stages changes.

```bash
git commit -m "Add user registration"
```
Records staged changes.

```bash
git push origin main
```
Pushes local commits to the remote main branch.

```bash
git pull origin main
```
Fetches and integrates remote changes.

```bash
git branch
```
Lists local branches.

## 5. Recommended Team Workflow

1. Assign a development task.
2. Create a separate branch.
3. Implement the feature.
4. Test the changes.
5. Commit the changes.
6. Push the branch.
7. Create a Pull Request.
8. Review the changes.
9. Merge after approval.

## 6. Working with AI Tools

AI can help:
- Explain Git errors.
- Suggest meaningful commit messages.
- Explain merge conflicts.
- Review Git diffs.
- Prepare Pull Request descriptions.

Always inspect commands before executing them, especially commands that delete files, overwrite changes or rewrite Git history.

## 7. Common Mistakes

- Working directly on the main branch without coordination.
- Forgetting to pull recent changes.
- Committing API keys or passwords.
- Making unclear commit messages.
- Accepting unreviewed AI-generated changes.
- Ignoring merge conflicts.

## 8. Core Principle

**Use Git to track every meaningful development change and GitHub to coordinate team collaboration.**