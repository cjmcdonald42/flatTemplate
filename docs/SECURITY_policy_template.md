# Security Policy

## Supported Versions

Use this section to tell people about which versions of your project are
currently being supported with security updates.

| Version | Supported          |
| ------- | ------------------ |
| 2.x     | :white_check_mark: |
| 1.x     | :x:                |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

Instead, please report them privately using one of the following methods:

1. **GitHub Security Advisories (Preferred):** Navigate to the **Security** tab of this repository and click **"Report a vulnerability"**.
2. **Email:** Send an email to `security@example.com` with the subject line `[SECURITY] Brief description of issue`. (Optional: You can encrypt your message using our [PGP Key](https://example.com/pgp-key.asc)).

### What to Include
To help us triage and reproduce the issue quickly, please include:
* A clear description of the vulnerability and its potential impact.
* Step-by-step instructions to reproduce the issue (or a proof-of-concept script).
* The affected version(s) and environment details.

## Response Timeline

* **Initial Acknowledgment:** Within **48 hours** of your report.
* **Triage & Assessment:** Within **5 business days**, we will confirm the vulnerability and provide an estimated timeline for a fix.
* **Resolution & Disclosure:** Once a patch is ready, we will coordinate a public disclosure date with you and credit you in the release notes (unless you prefer to remain anonymous).

## Scope

The following are **in scope**:
* Vulnerabilities in the core codebase in this repository.
* Authentication, authorization, or data exposure flaws in our official releases.

The following are **out of scope**:
* Vulnerabilities in third-party dependencies (please report these upstream, though feel free to notify us if we need to bump a version).
* Denial of Service (DoS) attacks requiring excessive resources.
* Reports from automated scanners without a verified proof of concept.