# CLAUDE.md - AI Assistant Guide for ai-agent

This document provides comprehensive guidance for AI assistants working on the ai-agent codebase.

## Project Overview

**Project Name:** ai-agent
**Purpose:** AI agent playground and development environment
**Status:** Early development stage
**Repository:** http://127.0.0.1:34476/git/wille-li/ai-agent

### Project Description

This repository serves as an AI agent development and experimentation platform. The project is in its initial stages and the architecture will evolve as development progresses.

---

## Codebase Structure

### Current Structure

```
ai-agent/
├── .git/                   # Git repository metadata
├── README.md              # Project overview
└── CLAUDE.md              # This file - AI assistant guide
```

### Planned/Expected Structure

As the project develops, the following structure is recommended:

```
ai-agent/
├── src/                   # Source code
│   ├── agents/           # Agent implementations
│   ├── core/             # Core functionality
│   ├── utils/            # Utility functions
│   └── config/           # Configuration management
├── tests/                # Test suite
│   ├── unit/            # Unit tests
│   └── integration/     # Integration tests
├── docs/                 # Documentation
├── examples/             # Example usage and demos
├── scripts/              # Build and utility scripts
├── .github/              # GitHub workflows (if applicable)
├── requirements.txt      # Python dependencies (if Python)
├── package.json          # Node dependencies (if JavaScript/TypeScript)
├── .gitignore           # Git ignore patterns
├── README.md            # Project overview
└── CLAUDE.md            # This file
```

---

## Development Workflow

### Git Workflow

**Branch Naming Convention:**
- Feature branches: `claude/claude-md-<session-id>`
- Feature development: `feature/<feature-name>`
- Bug fixes: `fix/<bug-description>`
- Documentation: `docs/<doc-name>`

**Current Working Branch:** `claude/claude-md-miil12hhixc90bgm-01NJWXVY32Ud7Zcb5PAtHDFQ`

**Commit Guidelines:**
- Use clear, descriptive commit messages
- Follow conventional commits format when possible:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `test:` for test additions/changes
  - `refactor:` for code refactoring
  - `chore:` for maintenance tasks

**Push Protocol:**
- Always use: `git push -u origin <branch-name>`
- Branch names must start with 'claude/' and end with matching session ID
- Retry network failures up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Development Environment Setup

_(To be defined as project stack is determined)_

**Prerequisites:**
- Git
- [Additional tools TBD based on chosen stack]

**Setup Steps:**
1. Clone the repository
2. [Install dependencies - TBD]
3. [Configure environment - TBD]
4. [Run initial setup scripts - TBD]

---

## Key Conventions for AI Assistants

### Code Analysis Protocol

When working with this codebase:

1. **Always Read Before Modifying**
   - Never propose changes to code you haven't read
   - Use `Read` tool before making any file modifications
   - Understand context before suggesting changes

2. **Exploration Strategy**
   - For broad questions about codebase structure, use `Task` tool with `subagent_type=Explore`
   - For specific file/function searches, use `Glob` or `Grep` directly
   - Explore thoroughly before implementing features

3. **Tool Usage**
   - Use parallel tool calls when operations are independent
   - Prefer specialized tools over bash commands for file operations
   - Use `TodoWrite` for planning and tracking multi-step tasks

### Code Quality Standards

**Security:**
- Always check for OWASP Top 10 vulnerabilities
- Prevent: SQL injection, XSS, command injection, insecure dependencies
- Validate input at system boundaries
- Never commit secrets or credentials

**Code Style:**
- Avoid over-engineering
- Keep solutions simple and focused
- Don't add features beyond what's requested
- Only add error handling for realistic scenarios
- Delete unused code completely (no backwards-compatibility hacks)

**Documentation:**
- Add comments only where logic isn't self-evident
- Don't add docstrings to code you didn't change
- Update relevant documentation when adding features
- Keep README.md up to date

### Testing Requirements

**Test Coverage:**
- Write tests for new features
- Update tests when modifying existing code
- Run full test suite before committing major changes

**Test Naming:**
- Use descriptive test names that explain what's being tested
- Follow pattern: `test_<functionality>_<scenario>_<expected_result>`

**Test Organization:**
- Unit tests: Test individual functions/classes in isolation
- Integration tests: Test component interactions
- Keep tests focused and independent

---

## Implementation Guidelines

### Adding New Features

1. **Planning Phase:**
   - Use `TodoWrite` to create task list
   - Break down feature into manageable steps
   - Identify dependencies and integration points

2. **Research Phase:**
   - Explore existing codebase for similar patterns
   - Check for reusable components
   - Understand current architecture

3. **Implementation Phase:**
   - Follow existing code patterns
   - Write clean, readable code
   - Add tests alongside implementation
   - Update documentation

4. **Review Phase:**
   - Test thoroughly
   - Check for security vulnerabilities
   - Verify no unintended side effects
   - Ensure code quality standards met

### Refactoring Guidelines

- Only refactor when explicitly requested or clearly necessary
- Maintain backward compatibility unless instructed otherwise
- Keep refactoring separate from feature additions
- Test thoroughly after refactoring

### Error Handling

- Validate at system boundaries (user input, external APIs)
- Trust internal code and framework guarantees
- Provide meaningful error messages
- Log errors appropriately for debugging

---

## Common Tasks

### Creating a New Module/Component

1. Determine appropriate location in `src/` directory
2. Create file with clear, descriptive name
3. Implement functionality following project patterns
4. Add corresponding tests
5. Update relevant documentation
6. Export/import as needed

### Running Tests

_(To be updated based on chosen testing framework)_

```bash
# Placeholder for test commands
# Example: npm test or pytest
```

### Building the Project

_(To be updated based on chosen build system)_

```bash
# Placeholder for build commands
# Example: npm run build or python setup.py build
```

### Starting Development Server

_(To be updated based on project type)_

```bash
# Placeholder for dev server commands
# Example: npm run dev or python main.py
```

---

## Dependencies Management

### Adding Dependencies

When adding new dependencies:
1. Evaluate necessity and security
2. Check license compatibility
3. Add to appropriate dependency file
4. Document why dependency is needed
5. Update setup instructions if needed

### Updating Dependencies

- Keep dependencies up to date for security
- Test thoroughly after updates
- Document breaking changes

---

## Troubleshooting

### Common Issues

_(To be populated as common issues are discovered)_

**Issue:** [Description]
**Solution:** [Resolution steps]

---

## Project-Specific Conventions

### Naming Conventions

_(To be defined as project develops)_

- **Files:** [TBD]
- **Functions:** [TBD]
- **Classes:** [TBD]
- **Variables:** [TBD]
- **Constants:** [TBD]

### Code Organization

- Keep related functionality together
- Separate concerns appropriately
- Use clear directory structure
- Avoid deep nesting

### Configuration Management

_(To be defined as configuration needs emerge)_

- Environment variables
- Configuration files
- Secrets management

---

## AI Agent-Specific Considerations

### Agent Development Guidelines

Since this is an AI agent project, special considerations:

1. **Agent Architecture:**
   - Design modular, reusable agent components
   - Separate agent logic from infrastructure
   - Enable easy testing and debugging

2. **State Management:**
   - Handle agent state carefully
   - Consider concurrency and thread safety
   - Plan for state persistence if needed

3. **External Integrations:**
   - Abstract API calls properly
   - Handle rate limiting
   - Implement proper error handling for external services

4. **Performance:**
   - Monitor agent response times
   - Optimize for latency where critical
   - Consider async/parallel execution

---

## Resources and References

### Documentation

- [README.md](README.md) - Project overview
- [This file] - AI assistant guide

### External Resources

_(To be added as project develops)_

- API documentation
- Framework documentation
- Related projects
- Useful libraries

---

## Changelog and Updates

### CLAUDE.md Version History

**v1.0.0 - 2025-11-28**
- Initial CLAUDE.md creation
- Established structure and conventions
- Set up guidelines for AI assistants
- Created framework for future development

---

## Notes for AI Assistants

### Priority Principles

1. **Security First:** Always check for vulnerabilities
2. **Simplicity:** Avoid over-engineering
3. **Read First:** Never modify code you haven't read
4. **Test Thoroughly:** Ensure changes don't break existing functionality
5. **Document Changes:** Keep documentation synchronized with code

### When in Doubt

- Ask clarifying questions
- Research existing patterns in codebase
- Prefer conservative, safe approaches
- Test thoroughly before committing

### Communication

- Be clear and concise
- Explain reasoning for decisions
- Highlight potential issues or concerns
- Provide context for changes

---

**Last Updated:** 2025-11-28
**Maintained By:** AI Assistants working on ai-agent
**Contact:** Wille (lizhenzhi5@163.com)
