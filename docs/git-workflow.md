# Git Workflow Documentation

## 1. Initialize the Repository
Initialize a local Git repository and connect it to GitHub.

## 2. Branch Management
Use three branches:

- main: Stable version of the project.
- dev: Development and integration branch.
- feature: Used to implement new features.

## 3. Feature Development
Create a feature branch from dev, make changes, stage files and commit them.

## 4. Pull Requests
Create a Pull Request from feature to dev.
After reviewing and merging, create another Pull Request from dev to main.

## 5. Merge Conflicts
A merge conflict happens when Git cannot automatically combine changes.
Resolve the conflicting lines, stage the corrected files and complete the merge.

## 6. Git Tags
Create a version tag to identify a specific project release.

## 7. .gitignore
Use .gitignore to prevent unnecessary files, logs and secrets from being tracked.

## 8. Final Verification
Verify branches, commits, merged Pull Requests and Git tags on GitHub.
