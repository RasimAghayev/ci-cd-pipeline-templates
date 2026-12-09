# ci-cd-pipeline-templates

A comprehensive collection of CI/CD pipeline templates for GitHub Actions, GitLab CI, Jenkins, and more.

## Features

- Ready-to-use pipeline templates for popular CI/CD platforms
- Language-specific workflows (Node.js, Python, Go, Java, .NET, Rust)
- Docker build and push workflows
- Kubernetes deployment pipelines
- Security scanning integration (SAST, DAST, SCA, container)
- Release automation
- Matrix builds for multi-platform testing
- Self-hosted runner support

## Structure

```
.
├── github-actions/          # GitHub Actions workflows
│   ├── ci.yml              # Generic CI pipeline
│   ├── cd.yml              # Continuous deployment
│   ├── release.yml         # Automated releases
│   ├── security.yml        # Security scanning
│   ├── docker.yml          # Docker build/push
│   ├── kubernetes.yml      # K8s deployment
│   ├── matrix.yml          # Matrix builds
│   └── reusable/           # Reusable workflows
├── gitlab-ci/              # GitLab CI pipelines
│   ├── .gitlab-ci.yml      # Main pipeline
│   ├── templates/          # Template includes
│   └── jobs/               # Job definitions
├── jenkins/                # Jenkins pipelines
│   ├── Jenkinsfile         # Declarative pipeline
│   ├── shared-libraries/   # Shared pipeline libraries
│   └── scripts/            # Groovy scripts
├── azure-devops/           # Azure DevOps pipelines
│   ├── azure-pipelines.yml
│   └── templates/
├── circleci/               # CircleCI configs
│   └── config.yml
├── bitbucket/              # Bitbucket Pipelines
│   └── bitbucket-pipelines.yml
├── common/                 # Shared configurations
│   ├── docker/             # Dockerfiles
│   ├── scripts/            # Helper scripts
│   └── env/                # Environment files
└── examples/               # Complete examples
```

## Quick Start

### GitHub Actions

```bash
# Copy workflow to your repo
cp github-actions/ci.yml .github/workflows/ci.yml
cp github-actions/cd.yml .github/workflows/cd.yml

# Customize for your project
# Edit the workflow files
```

### GitLab CI

```bash
# Copy pipeline to your repo
cp gitlab-ci/.gitlab-ci.yml .gitlab-ci.yml

# Include templates
# Add to your .gitlab-ci.yml:
# include:
#   - project: 'RasimAghayev/ci-cd-pipeline-templates'
#     file: '/gitlab-ci/templates/security.yml'
```

### Jenkins

```bash
# Use Jenkinsfile
cp jenkins/Jenkinsfile Jenkinsfile

# Or use shared library
# @Library('ci-cd-shared-lib') _
```

## Pipeline Templates

### CI Pipelines

| Template | Description | Platforms |
|----------|-------------|-----------|
| `ci.yml` | Generic CI (lint, test, build) | All |
| `ci-node.yml` | Node.js CI | Node.js |
| `ci-python.yml` | Python CI | Python |
| `ci-go.yml` | Go CI | Go |
| `ci-java.yml` | Java/Maven/Gradle CI | Java |
| `ci-dotnet.yml` | .NET CI | .NET |
| `ci-rust.yml` | Rust CI | Rust |

### CD Pipelines

| Template | Description |
|----------|-------------|
| `cd.yml` | Generic CD |
| `docker.yml` | Docker build & push |
| `kubernetes.yml` | K8s deployment (ArgoCD/Flux) |
| `helm.yml` | Helm release |
| `terraform.yml` | Terraform apply |

### Security Pipelines

| Template | Description |
|----------|-------------|
| `security.yml` | SAST, DAST, SCA, container scan |
| `sast.yml` | Static analysis (CodeQL, SonarQube) |
| `dast.yml` | Dynamic analysis (OWASP ZAP) |
| `dependency.yml` | Dependency scanning (Dependabot, Snyk) |
| `container.yml` | Container scanning (Trivy, Syft) |

## Best Practices Implemented

- ✅ Caching for faster builds
- ✅ Matrix builds for multi-version testing
- ✅ Artifact retention policies
- ✅ Secret management
- ✅ Environment protection rules
- ✅ Required status checks
- ✅ Reusable workflows
- ✅ Self-hosted runner support

## Development

### Prerequisites

- GitHub Actions / GitLab CI / Jenkins access
- Docker (for local testing)
- act (for GitHub Actions local testing)

### Testing

```bash
# Test GitHub Actions locally
act -j test

# Validate GitLab CI
gitlab-ci-local

# Validate Jenkinsfile
jenkins-lint Jenkinsfile
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.