# Security Policy

## Reporting a vulnerability

Do not publish secrets, API keys, private images, or exploitable details in public issues.

Please contact the repository owner privately through a verified GitHub security advisory or another private channel listed in the repository profile.

## User data and credentials

The current repository is documentation and prompt files only; it does not upload or store images and does not require API keys.

Future integrations should:
- Keep credentials out of source control.
- Use environment variables or a secrets manager.
- Minimize image retention.
- Document providers' data handling.
- Provide deletion and access controls where applicable.
