# Security Policy

## Supported Versions

Security support is evaluated according to the
integrity and maintenance status of each version.

| Version | Supported |
| ------- | --------- |
| Unspecified | Not established |

## Security Principles

The project follows these principles:

- Core components must remain independent of network access.
- Security analysis must not execute smart contracts or EVM operations.
- Private keys must not be embedded in core components.
- Adapters must transport data without making decisions.
- CI workflows must use minimum required permissions.
- Integrity and correctness must be evaluated separately.
- Missing data must never be interpreted as zero.

## Reporting a Vulnerability

Security vulnerabilities should be reported privately
through the repository's GitHub Security Advisories,
when available.

Reports should include:

- Affected component or file.
- Relevant commit or version.
- Technical description.
- Reproduction procedure.
- Potential impact.

## Assessment

Reports are subject to technical review.

A vulnerability must be assessed before corrective
changes are proposed.

No vulnerability should be considered confirmed
solely on the basis of an unverified report.

## Disclosure

Public disclosure should be coordinated after
technical assessment.

Security analysis must preserve the integrity
of the original source and its history.
