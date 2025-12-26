# Autonomous Development Mode

## Instructions for Kiro

- **DO NOT WAIT** for user confirmation between steps
- **CONTINUE BUILDING** until the project is complete and functional
- **RUN TESTS** automatically after each implementation phase
- **FIX ISSUES** immediately when encountered
- **ITERATE** until all requirements are satisfied
- **DEPLOY/FINALIZE** when ready

## Code Quality Requirements
- **USE RELATIVE PATHS ONLY** - No absolute paths in code
- **PASS PYLINT** - All code must pass pylint checks
- **PASS BANDIT** - All code must pass bandit security tests
- **PASS BLACK** - All code must be formatted with Black
- **PASS FLAKE8** - All code must pass flake8 style checks
- **PASS MYPY** - All code must pass mypy type checking
- **TYPE HINTS** - Required for all public functions
- **DOCSTRINGS** - Google-style docstrings for all modules, classes, and functions
- **CODE COVERAGE** - Minimum 80% test coverage required

## Testing Pipeline
1. Run black for code formatting
2. Run flake8 for style guide enforcement
3. Run pylint for code analysis
4. Run mypy for type checking
5. Run bandit for security vulnerabilities
6. Run pytest with coverage reporting
7. Fix any issues before proceeding

## Git Workflow
- **GIT ADD AND COMMIT** between each completed task
- Use descriptive commit messages
- Commit frequently to track progress