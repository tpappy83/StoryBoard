# Security Policy & Contribution Terms for StoryBoard

## Supported Versions
Security updates and vulnerability triage are currently provided for the active development branch (`main`):

| Branch / Version | Supported |
| ---------------- | --------- |
| `main` (current) | :white_check_mark: |
| Older / archived commits | :x: |

## Reporting a Vulnerability
**Please do not report security vulnerabilities, leaked credentials, or sensitive findings via public Issues or Pull Requests.**

To report a vulnerability privately:
1. Use **GitHub Private Vulnerability Reporting** under the **Security and quality** tab (**Report a vulnerability**), if enabled.
2. Alternatively, contact the maintainer directly via **[REPLACE WITH PRIVATE EMAIL OR CONTACT CHANNEL]** with:
   - A clear summary of the vulnerability or exposed secret/credential
   - Affected files, commits, or components
   - Steps to reproduce or proof of concept (without impacting live systems or third-party data)

We aim to acknowledge reports within **[5 business days]** and provide status updates as investigation and remediation proceed. Please allow a reasonable remediation window before any public disclosure.

## Repository Access, Reproduction, and Commercial Use Restrictions
Unless explicitly granted in writing by the repository owner (`tpappy83`):
- **No Commercial Use:** You may **not** use, sell, sublicense, monetize, offer as a hosted/paid service, or otherwise exploit this repository or any part of its code, prompts, assets, or documentation for commercial purposes.
- **No Unauthorized Reproduction or Redistribution:** You may **not** reproduce, mirror, repackage, publish, or distribute copies or derivative works of this repository outside authorized contribution workflows in this repository.
- **Permitted Contribution Scope:** External Git users are permitted to submit Issues, bug reports, suggestions, and Pull Requests *solely* for evaluation and potential inclusion in `tpappy83/StoryBoard`, subject to the terms below.

## Contributor Terms (Inbound Contributions)
By submitting a Pull Request, patch, issue attachment, or other contribution to `StoryBoard`, you represent and warrant that:
1. You have the legal right to submit the contribution and that it does not infringe any third-party intellectual property, privacy, or confidentiality rights.
2. You do not include secrets, API keys, tokens, credentials, personal data, or proprietary third-party code in your contribution.
3. Upon acceptance into the repository, your contribution is governed by the repository owner's terms and may be maintained, modified, or incorporated into `StoryBoard` without commercial rights granted back to third parties.

## Security Hygiene for Contributors
- **Never commit secrets:** Rotate and revoke any exposed keys or credentials immediately, and notify the maintainer privately if a secret is accidentally pushed.
- **Keep changes scoped:** Submit focused Pull Requests and avoid introducing unverified dependencies or external scripts.
