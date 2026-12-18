[Download StoryBoard README.md](https://github.com/user-attachments/files/36571483/Download.StoryBoard.README.md)
# StoryBoard
An AI-powered Narrative Operating System that remembers characters, tracks stories, manages plot threads, and helps writers build living story worlds.
# StoryBoard

**An AI-powered narrative operating system for writers and story-world creators.**

StoryBoard is designed to help writers organize characters, plot threads, relationships, and continuity while developing interconnected stories. The repository describes it as a system that remembers characters, tracks stories, manages plot threads, and helps build living story worlds.

> **Project status:** Active development. Features, integrations, and setup requirements may change. This README distinguishes repository-observed components from features that still require runtime verification.

## Technology overview

The public repository contains:

- TypeScript and TSX source code (`src/`, `server.ts`)
- Vite configuration (`vite.config.ts`)
- Node.js package manifests (`package.json`, `package-lock.json`)
- Bun lockfile (`bun.lock`)
- Firebase configuration and Firestore rules (`firebase-applet-config.json`, `firestore.rules`)
- Environment variable example (`.env.example`)
- GitHub Actions workflows (`.github/workflows/`)
- Scripts for repairs, migrations, and local tests

The exact supported runtime versions, Firebase services in use, and AI provider requirements should be confirmed against the current source and package scripts before deployment.

## Getting started

### Prerequisites

- Git
- Node.js and npm compatible with the versions specified by the repository's package configuration
- Any Firebase project and AI provider credentials required by the current application configuration

### Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/tpappy83/StoryBoard.git
   cd StoryBoard
   ```

2. Install dependencies using the npm lockfile:

   ```bash
   npm ci
   ```

   The repository also includes `bun.lock`. Use **one** package manager per development workflow and avoid rewriting both lockfiles unintentionally.

3. Inspect `.env.example` and create a local `.env` file with only the variables needed by the current code. Never commit secrets.

4. Check available commands:

   ```bash
   npm run
   ```

5. If the package defines a `dev` script, start the development environment with:

   ```bash
   npm run dev
   ```

   If no `dev` script exists, follow the actual scripts listed by `npm run`. The backend (`server.ts`) may need a separate startup command; check `package.json` before running it.

## Core areas

- **Story and character management:** organize narrative entities and evolving story information.
- **Plot and continuity:** support tracking narrative threads and identifying inconsistencies.
- **AI-assisted workflows:** repository scripts reference AI/model and prompt integration; behavior and provider configuration require verification.
- **Persistence:** repository includes Firebase and Firestore configuration; validate rules and access controls before using real user data.
- **Export workflows:** repository scripts reference document and PDF exports; verify supported formats in the running application.

These are project areas, not a guarantee that every workflow is production-ready.

## Repository orientation

| Path | Purpose |
| --- | --- |
| `src/` | Application source |
| `server.ts` | Server-side entrypoint or service implementation |
| `vite.config.ts` | Frontend build/dev configuration |
| `firestore.rules` | Firestore authorization rules |
| `.env.example` | Example local configuration |
| `.github/workflows/` | Automated workflows |
| `AGENTS.md` | Repository-specific agent guidance |
| `fix_*.cjs`, `patch_*.cjs` | Maintenance scripts; inspect before execution |

## Quality and security expectations

Before submitting changes:

1. Run the build, typecheck, lint, and test scripts that are **actually defined** in `package.json`.
2. Validate affected UI states, API error handling, and narrative continuity behavior.
3. Check Firebase authorization and user isolation when changing persistence or authentication.
4. Keep AI provider credentials on the appropriate trusted side of the application; do not expose secrets in client bundles.
5. Use synthetic story data in issue reports, screenshots, logs, and test fixtures.
6. Document migrations, rollback procedures, and changes to environment configuration.

**Do not run the repository's numerous patch/fix scripts blindly.** Review each script's effect and create a clean commit or backup before executing it.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. Use the repository's GitHub issue templates for bugs and feature requests, and the pull request template for code changes.

For security-sensitive reports, avoid public disclosure of credentials, private content, or exploitable details. Contact the repository maintainer privately through an approved channel once one is documented.

## License and ownership

**Copyright © 2026 Travis Papenbrock. All rights reserved.**

This repository is **not automatically open source** merely because it is publicly accessible. Refer to [LICENSE](LICENSE) for the controlling terms when that file is published. No permission to redistribute, modify, or commercially reuse the project is implied by this README.

Third-party dependencies remain subject to their respective licenses.

## Project links

- [GitHub repository](https://github.com/tpappy83/StoryBoard)
- [Issues](https://github.com/tpappy83/StoryBoard/issues)
- [Pull requests](https://github.com/tpappy83/StoryBoard/pulls)

---

*Documentation note: This README was prepared from the publicly visible repository listing and prior project context. Package scripts, build success, environment variable names, and runtime feature behavior were not independently executed or verified.*
