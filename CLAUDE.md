# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository**: Prueba
**Status**: New/Initial Setup
**Last Updated**: 2025-12-06

This document provides comprehensive guidance for AI assistants working with this codebase. It covers repository structure, development workflows, coding conventions, and best practices.

---

## Table of Contents

1. [Repository Structure](#repository-structure)
2. [Development Workflow](#development-workflow)
3. [Coding Conventions](#coding-conventions)
4. [Git Workflow](#git-workflow)
5. [Testing Guidelines](#testing-guidelines)
6. [AI Assistant Best Practices](#ai-assistant-best-practices)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## Repository Structure

Currently, this is a new repository. As the codebase grows, maintain this structure:

```
/
├── src/                 # Source code
│   ├── components/      # Reusable components
│   ├── services/        # Business logic and services
│   ├── utils/           # Utility functions
│   └── types/           # Type definitions
├── tests/               # Test files
│   ├── unit/            # Unit tests
│   ├── integration/     # Integration tests
│   └── e2e/             # End-to-end tests
├── docs/                # Documentation
├── config/              # Configuration files
├── scripts/             # Build and utility scripts
├── .github/             # GitHub workflows and templates
└── CLAUDE.md            # This file
```

### Key Directories (to be created as needed)

- **src/**: All production source code
- **tests/**: All test files (mirror src/ structure)
- **docs/**: Additional documentation beyond README
- **config/**: Environment and build configurations
- **scripts/**: Automation scripts for common tasks

---

## Development Workflow

### Branch Strategy

This repository uses feature branches with the following naming convention:

- **Feature branches**: `claude/<session-id>` (for AI assistant work)
- **Main branch**: `main` or `master` (to be determined)
- **Development branch**: `develop` (if needed)

### Current Branch

Working on: `claude/claude-md-miuezzszjw2obilk-01P6chUfLKa2dDB4igQ3wvhu`

### Making Changes

1. **Always work on the designated branch** - Never push to main/master directly
2. **Read before modifying** - Always read existing files before making changes
3. **Plan your work** - Use TodoWrite tool for multi-step tasks
4. **Test your changes** - Run tests before committing
5. **Commit with clear messages** - Use conventional commit format
6. **Push when complete** - Use `git push -u origin <branch-name>`

---

## Coding Conventions

### General Principles

1. **Simplicity over complexity** - Avoid over-engineering
2. **Explicit over implicit** - Make intentions clear
3. **Consistency** - Follow existing patterns in the codebase
4. **Security first** - Prevent vulnerabilities (XSS, injection, etc.)

### Code Style

**To be defined based on project language and requirements**

Common best practices:
- Use meaningful variable and function names
- Keep functions small and focused (single responsibility)
- Avoid deep nesting (max 3-4 levels)
- Comment only when code isn't self-documenting
- Remove unused code completely (no commented-out code)

### File Naming

- Use lowercase with hyphens for file names: `user-service.js`
- Test files: `user-service.test.js` or `user-service.spec.js`
- Type definitions: `user-service.types.ts` or `user.types.ts`

### Error Handling

- Validate at system boundaries (user input, external APIs)
- Don't add defensive checks for internal code that can't fail
- Throw errors with descriptive messages
- Log errors appropriately (with context)

---

## Git Workflow

### Committing Changes

**Only create commits when explicitly requested by the user.**

#### Commit Message Format

Use conventional commits:

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): add user authentication service
fix(api): resolve null pointer in user endpoint
docs: update CLAUDE.md with new conventions
test(user): add unit tests for user service
```

### Git Safety Protocol

**NEVER**:
- Update git config without permission
- Run destructive commands (force push, hard reset) without explicit request
- Skip hooks (--no-verify, --no-gpg-sign)
- Force push to main/master
- Commit changes unless explicitly asked

**ALWAYS**:
- Use `git push -u origin <branch-name>`
- Check authorship before amending: `git log -1 --format='%an %ae'`
- Verify branch name starts with 'claude/' for feature work
- Run `git status` before and after commits

### Push/Pull Best Practices

**For git push**:
- Use: `git push -u origin <branch-name>`
- Retry up to 4 times on network errors (exponential backoff: 2s, 4s, 8s, 16s)

**For git fetch/pull**:
- Prefer: `git fetch origin <branch-name>`
- For pulls: `git pull origin <branch-name>`
- Retry up to 4 times on network errors

---

## Testing Guidelines

### Testing Strategy

**To be defined based on project requirements**

General guidelines:
- Write tests for business logic and complex functions
- Don't test framework functionality
- Test behavior, not implementation
- Use descriptive test names: `should return user when valid ID provided`

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test -- path/to/test.spec.js

# Run with coverage
npm test -- --coverage
```

---

## AI Assistant Best Practices

### Before Making Changes

1. **Read existing code** - Never propose changes to unread code
2. **Understand context** - Look at related files and dependencies
3. **Check for patterns** - Follow existing conventions
4. **Plan complex tasks** - Use TodoWrite for multi-step work

### During Development

1. **Use specialized tools**:
   - `Read` for reading files (not `cat`)
   - `Edit` for modifying files (not `sed`)
   - `Write` for new files (not `echo >`)
   - `Grep` for searching code (not `grep` command)
   - `Glob` for finding files (not `find`)

2. **Work incrementally**:
   - Make small, focused changes
   - Test after each change
   - Commit logical units of work

3. **Communicate clearly**:
   - Explain what you're doing
   - Reference specific files and line numbers
   - Use format: `file_path:line_number`

### Code Quality Checklist

Before committing, verify:
- [ ] Code follows existing patterns and conventions
- [ ] No security vulnerabilities introduced
- [ ] Unnecessary code removed (not commented out)
- [ ] No over-engineering (features/abstractions not requested)
- [ ] Error handling only at appropriate boundaries
- [ ] Tests pass (if applicable)
- [ ] Clear commit message prepared

### What NOT to Do

- ❌ Don't add features not explicitly requested
- ❌ Don't refactor code unnecessarily
- ❌ Don't add comments to unchanged code
- ❌ Don't create abstractions for one-time use
- ❌ Don't add defensive code for impossible scenarios
- ❌ Don't use backwards-compatibility hacks for new code
- ❌ Don't commit secrets (.env, credentials, tokens)

---

## Common Tasks

### Starting a New Feature

1. Ensure you're on the correct branch
2. Read related existing code
3. Plan the implementation (use TodoWrite for complex features)
4. Implement incrementally
5. Test your changes
6. Commit with clear message
7. Push to feature branch

### Fixing a Bug

1. Reproduce the issue (understand the problem)
2. Locate the problematic code (use Grep/Read)
3. Read surrounding context
4. Implement the minimal fix (don't refactor unnecessarily)
5. Verify the fix works
6. Add test if missing (to prevent regression)
7. Commit and push

### Adding Tests

1. Identify what needs testing
2. Check existing test patterns
3. Write clear, descriptive tests
4. Ensure tests pass
5. Commit with message: `test(scope): description`

### Updating Documentation

1. Read existing documentation
2. Make necessary updates
3. Ensure consistency with other docs
4. Commit with message: `docs: description`

---

## Troubleshooting

### Common Issues

**Git push fails with 403**:
- Verify branch name starts with 'claude/'
- Verify branch name ends with matching session ID
- Check branch name: `claude/claude-md-miuezzszjw2obilk-01P6chUfLKa2dDB4igQ3wvhu`

**Tests failing**:
- Run tests locally to see specific errors
- Check if dependencies are installed
- Verify test environment configuration

**Merge conflicts**:
- Fetch latest changes: `git fetch origin`
- Review conflicting changes carefully
- Resolve conflicts preserving intended functionality
- Test after resolving

**Build errors**:
- Check error messages for specific issues
- Verify all dependencies installed
- Check configuration files
- Look for recent changes that might have caused the issue

---

## Project-Specific Notes

### Technology Stack

**To be determined as the project evolves**

Currently empty repository. Update this section with:
- Programming language(s)
- Framework(s)
- Database(s)
- Build tools
- Deployment platform

### Environment Setup

**To be documented when project structure is established**

### External Dependencies

**To be documented as dependencies are added**

---

## Maintenance

### Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are established
- Technology stack changes
- New best practices are adopted
- Common issues are identified

### Review Schedule

- Review quarterly or when major changes occur
- Keep information current and relevant
- Remove outdated guidance
- Add new learnings and patterns

---

## Resources

### Helpful Commands

```bash
# Check repository status
git status

# View recent commits
git log --oneline -10

# Search for code pattern
# (Use Grep tool instead of command line)

# Find files by pattern
# (Use Glob tool instead of command line)
```

### Documentation Links

**To be added as project grows**

---

## Questions or Issues?

When uncertain about:
- **Project conventions**: Check existing code for patterns
- **Implementation approach**: Ask the user for clarification
- **Technical decisions**: Propose options and get user input
- **Breaking changes**: Always discuss with user first

---

**Last Updated**: 2025-12-06
**Version**: 1.0.0
**Maintained By**: AI Assistant following user guidance
