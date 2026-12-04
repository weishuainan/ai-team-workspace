# Changelog

All notable changes to this project are documented here.

## 2.2.0 - 2026-12-04

### Added

- Configurable `local`, `oidc`, and `mixed` authentication modes.
- Generic OpenID Connect SSO with discovery, PKCE, domain allowlists, automatic provisioning, and optional email linking.
- Dockerfiles, Docker Compose deployment, PostgreSQL persistence, and reverse proxy configuration.
- GitHub Actions CI, Dependabot, contribution guide, code of conduct, and security policy.

### Changed

- CORS now uses an explicit allowlist.
- Production startup validates session and model-encryption secrets.
- Frontend dependencies were updated to resolve known high-severity advisories.

## 2.1.0

- Initial public release with self-hosted accounts, configurable model providers, multi-Agent workflows, and MIT licensing.
