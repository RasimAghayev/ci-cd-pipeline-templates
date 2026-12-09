# Contributing to ci-cd-pipeline-templates

Thank you for your interest in contributing to ci-cd-pipeline-templates! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/ci-cd-pipeline-templates.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/ci-cd-pipeline-templates.git
cd ci-cd-pipeline-templates

# For GitHub Actions local testing
# Install act: https://github.com/nektos/act
```

## Code Standards

### Pipeline Style Guide

- Use descriptive job/step names
- Cache dependencies appropriately
- Use matrix builds for multi-version testing
- Pin action versions (e.g., `actions/checkout@v4`)
- Use reusable workflows for common patterns
- Set appropriate permissions
- Use environments for deployments
- Document required secrets

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New pipeline template
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add GitHub Actions reusable workflow for Docker`

### Testing

- Test GitHub Actions with `act`
- Validate GitLab CI with `gitlab-ci-local`
- Lint Jenkinsfile with `jenkins-lint`
- Test in actual CI environment

### Documentation

- Document all required inputs/secrets
- Include usage examples
- Update README.md for new templates
- Add comments to complex workflows

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Test templates in CI environment
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include CI platform and version
- Include pipeline output (sanitized)
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.