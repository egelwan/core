# CLAUDE.md - AI Assistant Guidelines

This file provides context and guidelines for AI assistants (like Claude) working with this codebase.

## Repository Overview

**Repository**: `egelwan/core`
**Status**: New project (initialization phase)
**Last Updated**: 2026-01-31

This repository is in its initial setup phase. As the project develops, this document should be updated to reflect the current state of the codebase.

---

## Project Structure

```
/home/user/core/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── .git/              # Git version control
```

> **Note**: Update this section as the project structure evolves. Include key directories, their purposes, and important files.

---

## Development Environment

### Prerequisites

<!-- Update with actual requirements as project develops -->
- [ ] List required software/runtimes (e.g., Node.js, Python, etc.)
- [ ] List required tools and their versions
- [ ] List environment variables needed

### Setup Commands

```bash
# Clone the repository
git clone <repository-url>
cd core

# TODO: Add setup commands as project develops
# Example:
# npm install
# pip install -r requirements.txt
# make setup
```

---

## Common Commands

<!-- Update this section with actual commands as the project develops -->

| Command | Description |
|---------|-------------|
| `git status` | Check repository status |
| `git log --oneline -10` | View recent commits |

### Build Commands

```bash
# TODO: Add build commands
```

### Test Commands

```bash
# TODO: Add test commands
```

### Lint/Format Commands

```bash
# TODO: Add linting and formatting commands
```

---

## Code Style & Conventions

### General Guidelines

1. **Commit Messages**: Use clear, descriptive commit messages
   - Format: `<type>: <description>`
   - Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
   - Example: `feat: add user authentication module`

2. **Branch Naming**:
   - Feature branches: `feature/<description>`
   - Bug fixes: `fix/<description>`
   - Claude AI branches: `claude/<description>-<session-id>`

3. **Code Quality**:
   - Write self-documenting code with meaningful variable/function names
   - Keep functions small and focused on a single responsibility
   - Add comments only where the logic isn't self-evident

### Language-Specific Conventions

<!-- Update with project-specific conventions -->

---

## Architecture Notes

<!-- Document key architectural decisions and patterns -->

### Key Components

> Add descriptions of major system components as the project develops.

### Data Flow

> Document how data flows through the system.

### External Dependencies

> List and describe external services, APIs, or dependencies.

---

## Testing Guidelines

### Test Structure

<!-- Update with actual test structure -->
```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
└── e2e/            # End-to-end tests
```

### Running Tests

```bash
# TODO: Add test commands
# npm test
# pytest
# make test
```

### Writing Tests

- Test file naming: `<module>.test.<ext>` or `test_<module>.<ext>`
- Each public function should have corresponding tests
- Use descriptive test names that explain the expected behavior

---

## Git Workflow

### Branch Strategy

1. **Main Branch**: Production-ready code
2. **Development Branch**: Integration branch for features
3. **Feature Branches**: Individual feature development

### Commit Guidelines

- Make atomic commits (one logical change per commit)
- Write meaningful commit messages
- Reference issue numbers when applicable: `fix: resolve login bug (#123)`

### Pull Request Process

1. Create a feature branch from the appropriate base
2. Make changes and commit
3. Push to remote: `git push -u origin <branch-name>`
4. Create PR with clear description
5. Address review feedback
6. Merge after approval

---

## AI Assistant Instructions

### When Working on This Codebase

1. **Read Before Modifying**: Always read files before proposing changes
2. **Understand Context**: Explore related code to understand the full picture
3. **Minimal Changes**: Only make changes that are directly requested
4. **Security First**: Never introduce security vulnerabilities (OWASP Top 10)
5. **Test Coverage**: Ensure changes are testable and tests pass

### Code Modification Checklist

- [ ] Read and understood the existing code
- [ ] Changes are minimal and focused
- [ ] No security vulnerabilities introduced
- [ ] Code follows project conventions
- [ ] Tests pass (if applicable)
- [ ] Commit message is descriptive

### Common Tasks

#### Adding a New Feature
1. Explore existing code structure
2. Identify where changes should be made
3. Implement with minimal footprint
4. Add tests if testing framework exists
5. Commit with clear message

#### Fixing a Bug
1. Reproduce and understand the issue
2. Identify root cause
3. Implement minimal fix
4. Verify fix doesn't break other functionality
5. Commit referencing the issue

#### Refactoring
1. Understand current implementation fully
2. Only refactor if explicitly requested
3. Maintain existing functionality
4. Update tests if needed

---

## Troubleshooting

### Common Issues

<!-- Add common issues and solutions as they arise -->

| Issue | Solution |
|-------|----------|
| TBD | TBD |

### Getting Help

- Check existing documentation
- Review related code and tests
- Consult project maintainers

---

## Configuration Files

<!-- Document important configuration files as they are added -->

| File | Purpose |
|------|---------|
| `.gitignore` | Git ignore patterns |
| `CLAUDE.md` | AI assistant guidelines |

---

## Security Considerations

- Never commit secrets, API keys, or credentials
- Use environment variables for sensitive configuration
- Review code for security vulnerabilities before committing
- Follow the principle of least privilege

---

## Updating This Document

This CLAUDE.md file should be updated when:

1. New dependencies or tools are added
2. Project structure changes significantly
3. New conventions or patterns are established
4. Important architectural decisions are made
5. Development workflows change

Keep this document accurate and current to ensure AI assistants can work effectively with the codebase.

---

*This document was initialized on 2026-01-31. Update regularly as the project evolves.*
