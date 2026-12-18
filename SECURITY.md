# Security Policy

> **Historical record — Hermes retired December 18, 2026.** This document is preserved for engineering provenance; future Windows workstation lifecycle changes belong to [DARKSTAR-LT-01](https://github.com/scott-renny/darkstar-lt-01/blob/main/docs/hermes-transition.md). No ongoing independent-project support or new Hermes release is promised. Continue to report sensitive findings privately; the successor's owning repository handles fixes to accepted current tooling.

**Document Control**

| Field | Value |
|---|---|
| Document | Security Policy |
| Project | Project Hermes |
| Version | 1.1.0 |
| Status | Retired project; private disclosure guidance retained |
| Last Updated | August 9, 2026 |

---

# 1. Purpose

This document defines the security expectations for Project Hermes and establishes how sensitive information, vulnerabilities, and security-related changes are handled.

---

# 2. Scope

This policy applies to:

- Repository contents
- Scripts
- Configuration files
- Documentation
- Build artifacts
- Future automation

---

# 3. Security Principles

Project Hermes follows these principles:

- Least privilege
- Secure by default
- Defense in depth
- Reproducibility
- Documented changes
- No secrets committed to source control

---

# 4. Supported Versions

| Version | Supported |
|---|:---:|
| 0.x.x | ❌ |
| 1.x.x | ❌ (historical stable releases; retired) |

---

# 5. Responsible Disclosure

If a security issue is discovered:

1. Use GitHub's private vulnerability-reporting feature from the repository Security tab when available.
2. Do not include credentials, exploit details, or private infrastructure data in a public issue.
3. If private reporting is unavailable, open a minimal public issue requesting a private contact channel without disclosing sensitive details.
4. Assess impact and affected files privately.
5. If applicable to active successor tooling, coordinate implementation and validation in DARKSTAR-LT-01.
6. Record the resolution in the owning repository without exposing sensitive data.

---

# 6. Secret Management

Never commit:

- Passwords
- API keys
- Tokens
- SSH private keys
- Recovery codes
- Private certificates
- Environment files containing secrets

Use placeholders, environment variables, or local files excluded by `.gitignore`.

---

# 7. Secure Development Requirements

Before committing:

- Review scripts for unsafe commands.
- Validate file permissions where applicable.
- Remove debugging artifacts.
- Check for hard-coded paths or credentials.
- Verify no sensitive data is included.

---

# 8. Dependency Management

When adding software:

- Prefer actively maintained projects.
- Verify download sources.
- Record version numbers.
- Document installation and configuration.

---

# 9. Incident Response

For confirmed security issues:

- Contain the issue.
- Assess impact.
- Restore secure operation.
- Document root cause.
- Implement preventive actions.
- Update documentation.

---

# 10. Security Review Checklist

- No secrets committed
- Documentation updated
- Validation completed
- Build Journal updated
- Changelog updated (if applicable)
- README synchronized (if applicable)

---

# 11. Related Documents

- README.md
- PROJECT_CHARTER.md
- ENGINEERING_STANDARD.md
- CONTRIBUTING.md
- BUILD_JOURNAL.md
- CHANGELOG.md

---

# 12. Revision History

| Version | Date | Description |
|---|---|---|
| 1.0.0 | July 19, 2026 | Initial security policy. |
| 1.1.0 | August 9, 2026 | Updated supported versions and private vulnerability-reporting guidance for v1.0.0. |
