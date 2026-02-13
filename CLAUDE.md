# CLAUDE.md

This file provides guidance for AI assistants (such as Claude) working with this repository.

## Repository Overview

**Project:** claude-test
**Status:** New / bootstrapping phase
**Repository URL:** https://github.com/canberkglr/claude-test

This is a newly initialized repository. As the project evolves, this document should be updated to reflect the current state of the codebase.

## Project Structure

```
claude-test/
├── CLAUDE.md          # AI assistant guidance (this file)
├── README.md          # Project overview and setup instructions
└── .gitignore         # Git ignore rules
```

> **Note:** Update this tree as new directories and files are added.

## Development Setup

### Prerequisites

_To be defined as the project takes shape. Document required runtimes, tools, and versions here._

### Getting Started

```bash
git clone https://github.com/canberkglr/claude-test.git
cd claude-test
```

_Add dependency installation and build steps here as they are established._

## Common Commands

| Command | Description |
|---------|-------------|
| _TBD_   | Build the project |
| _TBD_   | Run tests |
| _TBD_   | Lint / format code |
| _TBD_   | Start development server |

> **Action item:** Fill in this table once tooling is configured.

## Architecture & Key Conventions

### Code Style

- _Define preferred language(s) and style guides here._
- _Define naming conventions (files, variables, functions, classes)._
- _Specify formatter and linter configurations once added._

### Project Patterns

- _Document architectural patterns as they emerge (e.g., MVC, service layers, event-driven)._
- _Note any dependency injection, state management, or data-flow conventions._

### Testing

- _Specify test framework and conventions._
- _Note where tests live (e.g., `__tests__/`, `*.test.ts`, `tests/`)._
- _Document minimum coverage expectations if applicable._

## Git Workflow

### Branching

- **Main branch:** `main`
- Feature branches: `feature/<description>` or `claude/<description>`
- Bug-fix branches: `fix/<description>`

### Commit Messages

Follow conventional commit style:

```
<type>: <short summary>

<optional body with more details>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

### Pull Requests

- Keep PRs focused on a single concern.
- Include a summary describing _what_ changed and _why_.
- Ensure all CI checks pass before merging.

## CI/CD

_No CI/CD pipeline is configured yet. Document workflows here once added (e.g., GitHub Actions, GitLab CI)._

## Guidelines for AI Assistants

1. **Read before writing.** Always read existing files before proposing changes.
2. **Stay minimal.** Only make changes that are directly requested or clearly necessary. Avoid over-engineering.
3. **Respect existing patterns.** Match the style and conventions already present in the codebase.
4. **Run validation.** Execute tests and linters before considering a task complete.
5. **Update this file.** When adding significant tooling, dependencies, or architectural decisions, update CLAUDE.md to keep it current.
6. **No secrets.** Never commit `.env` files, API keys, credentials, or other sensitive data.
7. **Explain trade-offs.** When making non-obvious decisions, leave a brief explanation in the PR description or commit message.

## Updating This Document

This CLAUDE.md should be treated as a living document. Update it when:

- New tooling or frameworks are added
- Build/test/lint commands change
- Architectural patterns are established or modified
- New conventions are agreed upon
- CI/CD pipelines are created or updated
