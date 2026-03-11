# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

---

## Repository Overview

**Status**: Newly initialized repository — no source code has been committed yet.

When project files are added, update this document to reflect the actual stack, structure, and conventions.

---

## Git Workflow

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Chores/maintenance: `chore/<short-description>`
- AI-assisted branches: `claude/<task-slug>-<session-id>` (e.g. `claude/claude-md-mmlnf8za2nt2djrg-exB7M`)

AI branches must follow the `claude/` prefix convention. Pushes to branches outside this pattern may be rejected by the remote with HTTP 403.

### Commit Messages
Follow [Conventional Commits](https://www.conventionalcommits.org/):
```
<type>(optional scope): <short summary>

[optional body]

[optional footer]
```
Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
```
feat(auth): add JWT login endpoint
fix(api): handle null response from upstream service
docs: update CLAUDE.md with project structure
```

### Push Protocol
```bash
git push -u origin <branch-name>
```

- Never force-push to `main` or `master`.
- Always create a pull request for review before merging into the default branch.
- Keep commits atomic — one logical change per commit.

---

## Development Setup

> Update this section once the project stack is established.

### Prerequisites
Document required tools and versions here, e.g.:
- Node.js >= 20, Python >= 3.11, Go >= 1.22, etc.
- Package manager: npm / yarn / pnpm / pip / cargo / etc.

### Installation
```bash
# Clone the repository
git clone <repo-url>
cd testing

# Install dependencies (update command for your stack)
# npm install
# pip install -r requirements.txt
# cargo build
```

### Environment Variables
```bash
# Copy and populate the example env file if one exists
cp .env.example .env
```

Document required environment variables in `.env.example`. Never commit real secrets.

### Running Locally
```bash
# Add the start command for your project here
# npm run dev
# python main.py
# cargo run
```

---

## Project Structure

**Current state (2026-03-11):** Only `CLAUDE.md` is committed. No application source code exists yet.

```
/
└── CLAUDE.md           # This file — AI assistant guidance
```

Once source files are added, expand this section to reflect the actual layout:

```
/
├── CLAUDE.md           # This file
├── README.md           # User-facing documentation
├── .gitignore          # Files excluded from version control
├── src/                # Source code (update as appropriate)
├── tests/              # Test files
└── docs/               # Additional documentation
```

---

## Testing

> Update with the actual test framework and commands once established.

### Running Tests
```bash
# Example commands — replace with actual:
# npm test
# pytest
# cargo test
# go test ./...
```

### Writing Tests
- Place tests alongside source files or in a dedicated `tests/` directory.
- Aim for meaningful coverage of business logic and edge cases.
- Tests should be deterministic and independent of each other.
- Mock external services and I/O in unit tests.

---

## Code Style & Conventions

> Add linting/formatting tools and rules once the stack is chosen.

### General Principles
- Prefer clarity over cleverness.
- Keep functions small and focused on a single responsibility.
- Avoid premature abstraction — don't generalize until a pattern repeats.
- Delete dead code rather than commenting it out.
- Write self-documenting code; add comments only where intent is non-obvious.

### Naming
- Use descriptive names for variables, functions, and files.
- Be consistent with casing conventions for the chosen language (e.g., `camelCase` for JS/TS, `snake_case` for Python/Rust).

### Error Handling
- Handle errors explicitly; avoid silent failures.
- Only validate input at system boundaries (user input, external APIs).
- Do not add fallbacks or guards for scenarios that cannot occur.

---

## Security Guidelines

- Never commit secrets, credentials, API keys, or `.env` files.
- Sanitize all external input to prevent injection attacks.
- Keep dependencies up to date and audit for known vulnerabilities.
- Follow the principle of least privilege for service accounts and API tokens.

---

## AI Assistant Instructions

When working in this repository, AI assistants should:

1. **Read before modifying** — always read a file before editing it.
2. **Stay focused** — only make changes directly requested or clearly necessary.
3. **Keep it minimal** — prefer editing existing files over creating new ones.
4. **No over-engineering** — avoid adding features, abstractions, or error handling beyond what is needed.
5. **No unnecessary comments** — don't add docstrings or comments to code that wasn't changed.
6. **Confirm destructive actions** — ask before deleting files, force-pushing, or making irreversible changes.
7. **Follow branch rules** — develop on the designated `claude/<task-slug>-<session-id>` branch; never push directly to `master` or `main`.
8. **Push correctly** — always use `git push -u origin <branch-name>`; the branch name must start with `claude/` or pushes will fail with 403.
9. **Update this file** — when the project structure or conventions change, update CLAUDE.md to reflect the current state.

---

## Contributing

1. Create a branch from `main` (or the default branch).
2. Make focused, well-tested changes.
3. Ensure all tests pass before opening a pull request.
4. Write a clear PR description explaining *what* changed and *why*.
5. Request a review; do not self-merge without approval.

---

*Last updated: 2026-03-11 — Repository is newly initialized; only CLAUDE.md is committed. Default branch is `master`. AI work branches follow the `claude/<task-slug>-<session-id>` convention. Update this file as the project evolves.*
