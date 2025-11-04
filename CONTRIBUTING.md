# Contributing to Install Docker Compose Action

Thank you for considering contributing to this project! Here are some guidelines to help you get started.

## Development Setup

1. Fork and clone the repository
2. Make your changes to `action.yml`
3. Test your changes using the workflow in `.github/workflows/test-action.yml`

## Testing

Before submitting a PR, ensure:

1. The action works with multiple Docker Compose versions
2. Error handling works correctly
3. The action is idempotent (can be run multiple times safely)
4. Documentation is updated if you change inputs/outputs

## Running Tests

Push your changes to a branch and GitHub Actions will automatically run the test suite.

## Code Style

- Use clear, descriptive variable names
- Add comments for complex logic
- Follow existing patterns in the codebase
- Use proper shell scripting practices (quote variables, check exit codes)

## Pull Request Process

1. Update the README.md with details of changes if applicable
2. Update the version number in relevant files
3. Ensure all tests pass
4. Request review from maintainers

## Reporting Issues

When reporting issues, please include:

- Runner OS and version
- Docker Compose version requested
- Full error logs from the action
- Steps to reproduce

## Feature Requests

Feature requests are welcome! Please open an issue describing:

- The use case
- Expected behavior
- Why this would be useful

Thank you for contributing! 🎉
