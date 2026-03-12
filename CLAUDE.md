# TestPilot — CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Project Overview

**TestPilot** is a newly initialized repository. This CLAUDE.md will be updated as the codebase evolves. All conventions below serve as the starting baseline.

> When the project's purpose, tech stack, and architecture are established, update the sections below to reflect the actual codebase.

---

## Repository Status

- **State**: Fresh repository (no source files yet)
- **Remote**: `chriscomo-stack/TestPilot`
- **Primary branch**: `main` (or `master` — update once established)

---

## Git Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Claude/AI branches: `claude/<task-id>-<short-description>`
- Releases: `release/<version>`

### Commit Style

Write clear, imperative-mood commit messages:

```
Add user authentication module
Fix null pointer in session handler
Refactor database connection pooling
```

- Keep the subject line under 72 characters
- Use the body to explain *why*, not *what*
- Reference issue numbers where applicable: `Fixes #42`

### Push Convention

Always set the upstream on first push:

```bash
git push -u origin <branch-name>
```

---

## Development Conventions

> These will be populated once the tech stack is chosen. Common sections to add:

### Code Style

- Formatter: (e.g., Prettier, Black, rustfmt — update when chosen)
- Linter: (e.g., ESLint, Ruff, Clippy — update when chosen)
- Run formatter before committing

### Testing

- Test framework: (update when chosen)
- Run tests before pushing: `<test command>`
- Aim for meaningful coverage on business logic; avoid testing trivial getters/setters

### Directory Structure

```
TestPilot/
├── CLAUDE.md          # This file
├── README.md          # User-facing documentation (create when ready)
├── src/               # Primary source code
├── tests/             # Test files
└── docs/              # Extended documentation
```

Update this tree as the project grows.

---

## AI Assistant Guidelines

### When Analyzing This Repo

1. Read `CLAUDE.md` first (this file) for current conventions
2. Check `README.md` for user-facing context
3. Review `package.json` / `pyproject.toml` / `Cargo.toml` for dependencies and scripts
4. Look at existing tests to understand expected behavior before modifying code

### When Making Changes

- **Minimal changes**: Only modify what is needed for the task at hand
- **No speculative improvements**: Do not refactor, add comments, or improve code outside the scope of the task
- **No new files unless necessary**: Prefer editing existing files
- **Security**: Never introduce command injection, SQL injection, XSS, or other OWASP Top 10 vulnerabilities
- **No secrets in code**: Never commit API keys, passwords, or tokens

### When Committing

- Stage only files relevant to the task
- Never commit `.env` files or files containing secrets
- Use descriptive commit messages (see Git Workflow above)

### Branching Rules

- Develop on the branch specified in your task instructions
- Branch names starting with `claude/` must end with the matching session ID
- Never push to `main`/`master` directly without explicit permission

---

## Updating This File

Keep CLAUDE.md current as the project evolves:

- Add the tech stack once chosen
- Document the actual directory structure
- Add build, test, and lint commands
- Document any non-obvious architectural decisions
- Note environment variables and how to configure them (never include actual values)
