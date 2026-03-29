# CLAUDE.md — AI Assistant Guide for SwarmWorker-01

## Project Overview

**SwarmWorker-01** (工蜂 / "Worker Bee") is a development-focused worker node within a swarm architecture. Its primary role is rapid code generation and logical implementation. This repository is in early-stage development with minimal structure.

- **Repository:** `airsgithub/swarmworker-01`
- **Owner:** airsGitHub (dalian234@sina.com)
- **Purpose:** Dev worker — high-speed code output and logic implementation

---

## Repository Structure

```
SwarmWorker-01/
├── CLAUDE.md       # This file — AI assistant guide
├── README.md       # Project overview (English + Chinese)
└── testfile        # Placeholder test file
```

This is an early-stage project. Most directories and infrastructure files do not yet exist and will be created as the project grows.

---

## Git Workflow

### Branches

- `main` — stable, production-ready code
- `claude/<feature-slug>` — AI-generated feature branches (e.g., `claude/add-claude-documentation-4c8nu`)

### Branch Conventions

- Always develop on a designated feature branch, never directly on `main`
- Branch names use `claude/<description>-<short-id>` format for AI-driven work
- Keep branches focused on a single concern

### Commit Conventions

- Write clear, imperative commit messages (e.g., `Add authentication module`, `Fix race condition in queue processor`)
- Keep commits atomic — one logical change per commit
- Reference issue numbers when applicable

### Push Workflow

```bash
git push -u origin <branch-name>
```

On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

---

## Development Guidelines for AI Assistants

### General Principles

1. **Read before writing** — always read existing files before modifying them
2. **Minimal changes** — implement only what is requested; do not add unrequested features, refactors, or comments
3. **No speculative abstraction** — avoid creating utilities, helpers, or abstractions for hypothetical future use
4. **Security first** — never introduce command injection, XSS, SQL injection, or other OWASP top-10 vulnerabilities
5. **No backwards-compat shims** — if something is unused, remove it cleanly

### File Creation Policy

- Prefer editing existing files over creating new ones
- Only create new files when strictly necessary for the task
- Do not create `*.md` or README files unless explicitly requested

### Code Quality

- No docstrings, comments, or type annotations on code you didn't change
- Only add comments where logic is genuinely non-obvious
- Do not add error handling for impossible scenarios
- Trust internal framework guarantees; validate only at system boundaries (user input, external APIs)

### Testing

There is currently no test infrastructure. When tests are added:
- Place tests adjacent to their source files or in a `__tests__/` / `tests/` directory
- Follow the framework conventions of whatever test runner is chosen (Jest, pytest, etc.)

### Environment Variables

No environment variables are defined yet. When adding them:
- Document them in a `.env.example` file (never commit real `.env` files)
- Use descriptive names in `UPPER_SNAKE_CASE`

---

## Technology Stack

Currently undecided / not yet established. This file will be updated when a stack is chosen. Do not assume a language or framework without explicit guidance.

---

## CI/CD

No CI/CD pipeline exists yet. When added, configuration will live in `.github/workflows/`.

---

## Key Conventions (Quick Reference)

| Topic | Convention |
|---|---|
| Branch for AI work | `claude/<description>-<id>` |
| Commit style | Imperative, atomic |
| Push command | `git push -u origin <branch>` |
| New files | Only when strictly necessary |
| Comments | Only non-obvious logic |
| Secrets | Never commit; use `.env.example` |
| PRs | Only create when explicitly requested |

---

## Updating This File

Keep CLAUDE.md current as the project evolves. Update it when:
- A new technology or framework is adopted
- New architectural patterns are established
- CI/CD or testing infrastructure is added
- New conventions are agreed upon
