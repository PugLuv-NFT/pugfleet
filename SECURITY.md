# Security Policy

## Reporting Vulnerabilities

If you discover a security vulnerability in Pug Fleet, please report it responsibly.

**Email:** pugluv.nft@gmail.com

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact

We will acknowledge receipt within 48 hours and provide updates on remediation.

## Scope

The following are in scope for security reports:

- **pugfleet.com** — the main game application
- **Smart contract interactions** — token escrow, NFT operations
- **Server-side logic** — match integrity, payout validation

## Out of Scope

- Social engineering attacks
- Denial of service attacks
- Issues in third-party dependencies (report to the upstream project)

## Security Practices

- All match logic is server-authoritative
- Token transactions use escrow with server-side validation
- Private keys are stored in Google Cloud Secret Manager (never in code)
- RPC endpoints are proxied through the backend to protect API keys
- Rate limiting is applied to all sensitive endpoints
