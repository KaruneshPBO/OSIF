# CLAUDE.md — AI Assistant Guide for OSIF

## Project Overview

**OSIF** is a new project under active initial development. This repository is owned by `KaruneshPBO` and is in its bootstrapping phase — no source code or configuration has been committed yet.

> **Note to AI assistants:** Because this project is brand new, this file serves as the canonical guide for establishing conventions from the start. Update this document as the project evolves.

## Repository Status

- **State:** Empty / initial setup
- **Remote:** `KaruneshPBO/OSIF`
- **Primary branch:** `main` (to be created with first commit)

## Development Guidelines

### Git Workflow

- Use descriptive commit messages in imperative mood (e.g., "Add user authentication module")
- Keep commits atomic — one logical change per commit
- Use feature branches with the naming pattern: `feature/<description>`, `fix/<description>`, `docs/<description>`
- Do not force-push to shared branches

### Code Style (Establish Early)

When adding code to this project, follow these principles:

- Choose a consistent code formatter and linter from the start and add configuration files
- Add a `.editorconfig` for cross-editor consistency
- Document the chosen language/framework in this file once decided

### Project Setup

When initializing the project, ensure the following are created:

1. **README.md** — Project description, setup instructions, and usage
2. **LICENSE** — Choose an appropriate open-source license
3. **.gitignore** — Language/framework-appropriate ignore rules
4. **CI/CD configuration** — Set up automated testing and linting early

## Commands Reference

> Populate this section as build/test/lint commands are established.

```bash
# Example placeholders — replace with actual commands
# npm install / pip install -r requirements.txt  # Install dependencies
# npm test / pytest                               # Run tests
# npm run lint / flake8 .                         # Run linter
# npm run build / python setup.py build           # Build project
```

## Architecture

> Document the project architecture here once the initial structure is in place. Include:
> - Directory layout and purpose of each top-level folder
> - Key modules and their responsibilities
> - Data flow and component interactions
> - External service dependencies

## Key Conventions for AI Assistants

1. **Read before writing** — Always read existing files before modifying them
2. **Minimal changes** — Make only the changes requested; avoid unnecessary refactoring
3. **No guessing** — If project context is unclear, ask rather than assume
4. **Test coverage** — Add or update tests for any code changes
5. **Update this file** — When adding new tooling, dependencies, or conventions, update CLAUDE.md accordingly
6. **Security first** — Never commit secrets, credentials, or API keys; use environment variables
7. **Keep dependencies lean** — Only add dependencies that are truly needed
