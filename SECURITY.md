# Security Policy

## Supported versions

Security fixes are assessed against the latest maintained repository version. The current documented application release is listed in the root README and CHANGELOG; historical releases may not receive fixes.

## Reporting a vulnerability

**Do not publish exploit details, credentials, private data, or an unpatched vulnerability in a public issue.**

If GitHub private vulnerability reporting is enabled, use the repository's Security → Report a vulnerability flow. If it is not enabled, first open a minimal issue asking the maintainer to establish a private reporting channel; do not include exploit code or sensitive details in that public issue.

Please include, when safe: affected release/commit/component, realistic impact and prerequisites, minimal reproduction steps that do not expose third-party data, and a suggested mitigation.

No response-time SLA is currently promised.

## Security-sensitive areas

- Express API origin and host validation.
- Python subprocess invocation and request validation.
- Resource caps, queue limits, and timeouts for scientific calculations.
- Firebase rules and optional cloud integration.
- Dependency, build, and Hugging Face synchronization workflows.
- Secrets such as HF_TOKEN and deployment credentials.

Never commit secrets. Rotate any credential that may have been exposed.
