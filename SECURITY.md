# Security Policy

## Scope

Security issues may affect the symbolic controller's authorization boundary, filesystem access, subprocess execution, MCP integration, neural isolation, memory separation, secrets handling, provenance or recovery behavior.

## Reporting

Please do not publish exploit details, credentials, personal data or a weaponizable proof of concept in a public issue.

Use GitHub's private **Security Advisories** reporting flow for this repository where it is enabled. If private reporting is unavailable, contact the repository owner privately through a verified channel before disclosing details publicly. Do not include secrets in a report.

## Response

This repository is currently in the planning stage. A formal support window or response-time guarantee has not been established. Reports should include affected commit/version, environment, impact, reproduction conditions and any safe mitigation.

## Security principles

- Host code and OS controls enforce permissions; prompts are not security boundaries.
- Neural output, repository content, documents and tool responses are untrusted until validated.
- LFM3 has no independent execution, file, MCP or memory-administration authority.
- Unauthorized operations must be rejected and recorded.
