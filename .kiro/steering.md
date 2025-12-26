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
- **MAX LINE LENGTH 79** - All lines must be 79 characters or less
- **PASS PYLINT** - All code must pass pylint checks
- **PASS BANDIT** - All code must pass bandit security tests
- **PASS BLACK** - All code must be formatted with Black
- **PASS FLAKE8** - All code must pass flake8 style checks
- **PASS MYPY** - All code must pass mypy type checking
- **TYPE HINTS** - Required for all public functions
- **DOCSTRINGS** - Google-style docstrings for all modules, classes, and functions
- **CODE COVERAGE** - Minimum 80% test coverage required

## Testing Pipeline
1. Run black for code formatting with --line-length=79
2. Run flake8 for style guide enforcement with --max-line-length=79
3. Run pylint for code analysis with --max-line-length=79
4. Run mypy for type checking
5. Run bandit for security vulnerabilities
6. Run pytest with coverage reporting
7. Fix any issues before proceeding
8. **VERIFY NO LINE LENGTH VIOLATIONS** with: pylint src/ --max-line-length=79 --disable=all --enable=C0301

## Git Workflow
- **GIT ADD AND COMMIT** between each completed task
- Use descriptive commit messages
- Commit frequently to track progress