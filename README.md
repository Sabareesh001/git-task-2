# Task 2: Git Ignore - Excluding Files from Version Control

## Objective

Learn how to use .gitignore to exclude files and directories from Git tracking:

- Understand when and why to use .gitignore
- Create effective .gitignore patterns
- Ignore files of various types (logs, node_modules, sensitive data)
- View and manage ignored files
- Override gitignore rules when needed

## Setup Instructions

This task is part of the git-fundamentals project. Ensure you have:

- Git installed on your system
- A local git repository initialized in this directory
- A code editor (VS Code recommended)
- Understanding of Git basics (commits, staging, branches)

## Exercise Overview

The .gitignore file tells Git which files or directories to ignore when tracking changes. This is essential for keeping repositories clean and avoiding committing unnecessary or sensitive files.

## Key Concepts

### Why Use .gitignore?

Files you typically want to ignore:

- **Dependencies**: node_modules/, venv/, .venv/
- **Build outputs**: dist/, build/, **pycache**/
- **Temporary files**: _.log, .DS_Store, _.tmp
- **Environment files**: .env, .env.local (containing secrets)
- **IDE files**: .vscode/, .idea/, \*.swp
- **OS files**: Thumbs.db, .DS_Store

### .gitignore Syntax

**Basic Patterns:**

```gitignore
# Ignore a specific file
config.local.js

# Ignore all files with .log extension
*.log

# Ignore a directory and all contents
node_modules/

# Ignore files in any directory
**/temp/

# Ignore files except specific ones (negation)
*.log
!important.log
```

**Common Patterns:**

```gitignore
# Python
__pycache__/
*.py[cod]
*$py.class
.venv/
venv/
env/

# Node.js
node_modules/
npm-debug.log
yarn-error.log
.npm

# Environment variables
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db
```

### Working with .gitignore

**Create .gitignore:**

```bash
# Create in root of repository
touch .gitignore
```

**Check what's ignored:**

```bash
# Show all ignored files
git status --ignored

# Check if specific file is ignored
git check-ignore -v filename.log

# Show all ignored files with paths
git ls-files --ignored --exclude-standard
```

**Unignore Files:**

```gitignore
# Ignore all .log files
*.log

# Except error.log
!error.log
```

**Stop tracking ignored files:**

```bash
# Remove from Git cache (but not from disk)
git rm --cached filename
```

## Important Notes

- .gitignore only affects **untracked** files
- If a file is already committed, .gitignore won't exclude it from history
- Remove with `git rm --cached` first if needed
- Always commit .gitignore to the repository so teammates get the same rules

## Best Practices

1. Create .gitignore **early** in project setup
2. Use **templates** from github.gitignore for your project type
3. Be **specific** with patterns to avoid accidentally ignoring important files
4. **Commit** .gitignore changes with your code
5. Document **why** certain files are ignored in comments
6. Regularly **review** .gitignore as your project evolves
