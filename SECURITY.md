# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in any of our pipeline templates, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected template(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated templates
5. We publicly disclose after users have time to upgrade

## Security Best Practices for CI/CD

- Pin action/tool versions to SHA
- Use minimal permissions (principle of least privilege)
- Store secrets in vault/secret manager
- Use OIDC for cloud authentication
- Enable branch protection rules
- Require signed commits
- Scan for secrets in pipelines
- Regular security audits
- Use trusted base images

## Scope

This security policy applies to all pipeline templates, workflows, and configurations in this repository.