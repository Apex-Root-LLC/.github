# Security Policy

**Apex Root LLC** treats the security of our infrastructure, edge workers, client ecosystems, and open-source tooling as a top priority.

## Reporting a Vulnerability

If you discover a security vulnerability in any repository under the `Apex-Root-LLC` organization, please **do not** disclose it via a public GitHub Issue or Pull Request.

Instead, report it privately via email to:

- **Security Contact:** [ds@apex-root.com](mailto:ds@apex-root.com)
- **Subject Line:** `[SECURITY] <Repository Name> — <Brief Summary>`

Please include:
1. A clear description of the vulnerability and potential impact.
2. Step-by-step reproduction instructions or a minimal proof of concept.
3. Any affected endpoints, versions, or configurations.

## Response SLA

- **Acknowledgement:** Within **48 hours** of receipt.
- **Triage & Assessment:** Within **5 business days**, including severity evaluation.
- **Remediation & Disclosure:** Coordinated resolution before any public disclosure.

## Scope & Hygiene Standards

- Never commit API keys, service account private keys, `.env` files, or customer records to any repository.
- All dependencies are monitored via GitHub Dependency Graph and Dependabot security alerts.
