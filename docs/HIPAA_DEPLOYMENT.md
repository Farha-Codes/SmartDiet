# HIPAA-aware deployment checklist

SmartDiet includes privacy and security controls, but application software alone cannot make a deployment HIPAA-compliant.
A covered entity or business associate must complete a legal, operational and infrastructure review before handling protected
health information (PHI).

## Required infrastructure

- Run FastAPI and PostgreSQL only in a business-associate-agreement-enabled cloud environment.
- Enforce HTTPS/TLS 1.2 or newer at every public endpoint.
- Use a managed PostgreSQL service with encryption at rest, automated encrypted backups and private networking.
- Store uploaded blood reports in managed encrypted object storage, with private buckets and signed download URLs.
- Store secrets in a managed secret manager; never put production passwords or API keys in source control.
- Rotate database, JWT signing and third-party API credentials regularly.
- Restrict administrator access through MFA, least privilege and separate production accounts.

## Required application controls

- Set `ENVIRONMENT=production`, a 32+ character `SECRET_KEY`, `COOKIE_SECURE=true`, and exact production `CORS_ORIGINS`.
- Keep row-level isolation for every user-owned table and audit cross-user access.
- Retain audit logs for authentication, exports, reports, deletion and administrative actions.
- Encrypt database backups and restrict restore access.
- Add retention, deletion, breach-response and incident-response policies for user and uploaded health data.
- Execute a business associate agreement with every cloud and API provider that receives PHI.
- The TheMealDB integration sends only search text, not user profile or health data.

## Not included

This project does not itself perform a legal HIPAA determination, breach risk assessment, penetration test or BAA negotiation.
The deficiency model is research-stage screening support and must not be represented as a diagnostic or treatment system.
