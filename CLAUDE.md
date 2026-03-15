# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**Repository:** `imranyounis/mypage`
**Status:** New, empty repository — no source code committed yet.

This is a personal page project. The tech stack, structure, and conventions below should be updated as the project evolves.

---

## Repository Structure

> To be documented once the project is initialized.

---

## Development Workflow

### Branching Strategy

- Development branches follow the pattern: `claude/<description>-<session-id>`
- Never push directly to `main` or `master` without explicit permission
- Always create feature branches for new work

### Git Commit Conventions

- Use clear, descriptive commit messages in the imperative mood (e.g., "Add homepage layout", not "Added homepage layout")
- Keep commits focused and atomic — one logical change per commit
- Include context in the commit body when the change is non-obvious

### Getting Started

Since this repo is empty, the first steps will typically be:
1. Initialize the project (e.g., `npm init`, `npx create-next-app`, etc.)
2. Commit the initial scaffold
3. Push to the feature branch

---

## AI Assistant Instructions

### General Principles

- **Read before editing.** Always read a file fully before modifying it.
- **Minimal changes.** Only change what is directly requested or clearly necessary. Do not refactor surrounding code, add extra comments, or introduce new abstractions unless asked.
- **No speculative features.** Do not add error handling, logging, or validation for scenarios that cannot occur.
- **Security first.** Avoid introducing OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.).

### Committing and Pushing

- Commit messages must be descriptive and end with the session URL:
  ```
  <short summary>

  https://claude.ai/code/session_<id>
  ```
- Push only to the designated `claude/` branch for the current session.
- Never force-push, skip hooks (`--no-verify`), or use destructive git commands unless explicitly instructed.

### Asking vs Acting

- For irreversible or high-blast-radius actions (deleting files, dropping data, pushing to shared branches), confirm with the user first.
- For local, reversible actions (editing files, running tests), proceed without asking.

---

## Commands

> To be filled in once the project has a defined stack. Common examples:

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Run tests
npm test

# Lint
npm run lint

# Build for production
npm run build
```

---

## Environment Variables

> Document required environment variables here as they are added.

| Variable | Description | Required |
|----------|-------------|----------|
| _(none yet)_ | | |

---

## Key Conventions

> To be filled in as the project grows. Examples of things to document:

- Preferred formatting style (Prettier, ESLint rules, etc.)
- Naming conventions for files, components, functions
- Folder structure expectations
- Testing approach (unit, integration, e2e)
- CSS methodology (Tailwind, CSS Modules, styled-components, etc.)

---

*Last updated: 2026-03-15*
