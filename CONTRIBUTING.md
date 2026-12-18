# Contributing to StoryBoard

StoryBoard is an AI-powered narrative operating system for writers, characters, plot threads, and persistent story worlds.

## Before contributing
- Search issues and pull requests; propose significant features in an issue before implementation.
- Never publish unpublished manuscripts, private story material, API keys, user records, or credentials in public reports.
- Respect copyright in creative submissions and third-party materials. Submit only material you are authorized to contribute.
- Public source visibility does not imply an open-source license.

## Setup
1. Review `package.json`, `AGENTS.md`, `.env.example`, `vite.config.ts`, `server.ts`, and `firestore.rules`.
2. Install the runtime/package manager compatible with the project's documented scripts. The repository includes both `bun.lock` and `package-lock.json`; confirm the canonical manager before changing dependencies.
3. Configure local environment variables without committing secrets.
4. Run available build, typecheck, lint, and tests according to `package.json`; document commands and results in your PR.

## Contribution workflow
1. Open or link an issue.
2. Create a focused branch from `main`.
3. Add tests for story-state persistence, character relationships, continuity, and AI output behavior where applicable.
4. Preserve user ownership of story content, data isolation, and export/import compatibility.
5. Update documentation for user-visible changes, migrations, and permissions.
6. Submit the PR template with verification evidence and limitations.

## Engineering expectations
- **Narrative integrity:** distinguish canonical facts from AI suggestions; test continuity, chronology, and character consistency.
- **AI safety:** label generated material; handle hallucinations, model failures, and prompt-injection attempts without silently overwriting canon.
- **Data privacy:** verify authentication, authorization, Firestore rules, and isolation between user workspaces.
- **Reliability:** test autosave, conflict handling, export formats, failed requests, and data restoration.
- **Accessibility:** support keyboard use, readable contrast, and accessible controls.
- **Maintainability:** prefer clear source changes over ad hoc patch scripts; explain migrations and avoid committing temporary debug artifacts.

## Reporting
Use issue templates for bugs and features. Do not report exploitable vulnerabilities publicly. Use the repository's private security advisory reporting route where available.

## Review and licensing
Maintainers decide acceptance. Contributors must have rights to their submissions; no copyright assignment or open-source permission is implied by this document. Confirm licensing terms before accepting external code.
