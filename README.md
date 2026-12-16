# Task 4: Version-Controlled DevOps Project with Git

## Elevate Labs DevOps Internship

### Objective
Manage a DevOps project using Git and GitHub best practices, including repository initialization, branching, commits, pull requests, merge operations, tags and documentation.

## Tools Used

- Git
- GitHub
- Red Hat Enterprise Linux (RHEL)
- Visual Studio Code
- Markdown

## Project Structure

- `.gitignore` - Specifies files Git should ignore.
- `README.md` - Main project documentation.
- `docs/git-workflow.md` - Detailed Git workflow documentation.

## Git Branching Strategy

| Branch | Purpose |
|---|---|
| main | Stable version of the project |
| dev | Development and integration branch |
| feature | Used to develop individual features |

## Workflow

1. Initialize the local Git repository.
2. Push the main branch to GitHub.
3. Create the dev branch from main.
4. Create a feature branch from dev.
5. Make changes and commit them in the feature branch.
6. Open a Pull Request from feature to dev.
7. Review and merge the Pull Request.
8. Open a Pull Request from dev to main.
9. Merge the approved changes into main.
10. Create and push a Git version tag.

## Git Concepts Practiced

- Repository initialization
- Staging and committing changes
- Branch creation and switching
- Git merge and rebase
- Pull Requests
- Merge conflict handling
- Git tags
- .gitignore
- Markdown documentation

## Common Git Commands

- `git init`
- `git status`
- `git add .`
- `git commit -m "Initial commit"`
- `git branch`
- `git switch -c dev`
- `git switch -c feature`
- `git merge`
- `git log --oneline`
- `git tag`
- `git push`
- `git push --tags`

## Documentation

See [Git Workflow Documentation](docs/git-workflow.md).

## Verification Checklist

- [x] Initialize the local Git repository.
- [x] Connect the local repository to GitHub.
- [x] Push main, dev and feature branches.
- [x] Create and merge Pull Requests.
- [x] Configure .gitignore.
- [x] Create and push a Git tag.
- [x] Document the workflow using Markdown.
- [x] Verify the final GitHub repository.

## Expected Outcome

Gain practical experience managing a project with Git and GitHub, following a structured branching strategy and collaborative Pull Request workflow.

---

**Internship:** Elevate Labs DevOps Internship  
**Task:** 04 - Build a Version-Controlled DevOps Project with Git
