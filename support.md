# Support

[Installation](https://polymath-cmd.github.io/installation.html) · [Privacy](https://polymath-cmd.github.io/privacy.html) · [Support](https://polymath-cmd.github.io/support.html) · [EULA](https://polymath-cmd.github.io/eula.html)

## Contact

For installation, licensing, or product support, email **polymathlabs.support@gmail.com**.

We aim to respond to critical Marketplace support requests within **two business days** and other requests within **five business days**. A response target is not a guarantee that the issue will be resolved within that period.

A critical issue prevents installation, licensing, or the product's core comparison workflow from functioning and has no reasonable workaround.

## Before contacting support

Please check the installation guide and confirm:

* Your JetBrains IDE version is compatible.
* Node.js 20 or later is installed and accessible.
* Compatible Java 17 or 21 is installed and accessible.
* Your rules and suite paths are valid.
* Preflight has been run after any configuration correction.

## What to include

To help us reproduce the problem, include:

1. Your operating system and version.
2. Your JetBrains IDE and version.
3. The Firestore Rules Workbench version.
4. What you expected to happen and what happened instead.
5. Relevant redacted error messages or diagnostics.
6. A minimal synthetic reproduction, if possible.

## Do not send sensitive material

Do not send production credentials, access tokens, private keys, customer data, production documents, private rules, or other secrets.

Instead, create invented identities, synthetic document fixtures, and simplified rules that demonstrate the same behaviour without exposing your project or users. Redact usernames, local paths, and proprietary details where they are not necessary to investigate the issue.

## Support scope

We can help with:

* Installation and prerequisite checks.
* Plugin and bundled-runner behaviour.
* Licence entitlement and upgrade problems.
* Suite configuration and supported scenario syntax.
* Understanding reported outcomes and failure categories.
* Reproducible defects and compatibility issues.

Support does not include a complete security audit, validation of every possible access path, or a guarantee that deploying a rules version is safe. Results cover only the scenarios and fixtures you supply.

## Common result categories

* **ALLOW / DENY:** the observed authorization result for the tested operation.
* **RULES\_COMPILE\_ERROR:** review the selected rules version and its syntax or compilation diagnostics.
* **INFRASTRUCTURE\_ERROR:** check prerequisites, local processes, ports, paths, and the supplied diagnostics.

A client-observed DENY cannot reliably distinguish every rules-evaluation failure from an ordinary denial. Investigate unexpected results before deployment.

## Security reports

Use the support address with the subject **“Security report”**. Provide a safe description and reproduction without including working credentials or sensitive customer information. Do not publicly disclose a vulnerability before we have had a reasonable opportunity to investigate and respond.

