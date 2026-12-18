# StoryBoard public repository audit

Reviewed public GitHub repository and community/security pages on 2026-12-18. This is a surface-level governance and architecture-risk assessment, not a complete source audit or successful build.

## Confirmed observations
- StoryBoard describes itself as an AI-powered narrative operating system with characters, plot threads, and living story worlds.
- Root contains `src/`, `server.ts`, `firestore.rules`, Firebase configuration files, `package.json`, `package-lock.json`, `bun.lock`, `AGENTS.md`, and `.github/workflows/`.
- Many root-level `fix_*.cjs` and `patch_*.cjs` scripts are present.
- No root `README.md` appears in the public listing; GitHub community standards also marks README, contributing, license, code of conduct, issue and PR templates, and security policy as absent.
- GitHub security page reports no `SECURITY.md`.

## Prioritized audit recommendations (not verified defects)
**P0: User data and AI integrity**
- Audit `firestore.rules` and backend authorization for cross-user access and tenant isolation.
- Inspect secrets handling, model prompts, and server endpoints for injection, leakage, and cost controls.
- Test whether AI suggestions can overwrite canonical story facts without explicit approval.

**P1: Build and repository hygiene**
- Confirm canonical package manager because both Bun and npm lockfiles are present.
- Review numerous root-level patch/fix scripts; archive or remove obsolete ones only after confirming their purpose.
- Run build, typecheck, lint, tests, dependency review, and CI checks; none were executed in this review.
- Validate manuscript export, autosave, rollback, and recovery using synthetic stories.

**P1: Community governance**
- Add README, CONTRIBUTING, LICENSE, issue and PR templates, SECURITY.md, and code of conduct.
- Confirm copyright ownership and third-party license obligations before publishing the proposed rights-reserved LICENSE.

**P2: Documentation**
- Document architecture, AI providers, data retention/deletion, Firestore permissions, deployment, and supported export formats.

## Verification status
Public listing/community/security reviewed: yes. Full source inspection: no. Build/tests/security scan: not run. GitHub files changed remotely: no.

## Sources
- https://github.com/tpappy83/StoryBoard
- https://github.com/tpappy83/StoryBoard/community
- https://github.com/tpappy83/StoryBoard/security
