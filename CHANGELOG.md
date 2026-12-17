# Changelog

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**, and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

- Restore approved self-hosted main-push CI with explicit trust guards, bounded
  jobs, nonpersistent checkout credentials and regression contracts (Task #28).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.27] - 2026-12-13

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-13). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.26] - 2026-12-06

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-12-06). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.25] - 2026-11-22

- Refresh supported npm dependency and security tooling baselines; preserve runtime API contracts (weekly maintenance, 2026-11-22).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.24] - 2026-10-25

- Update the pinned Undici override to 7.30.1 to resolve audited advisories.
- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-25). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.23] - 2026-10-18

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-18). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.22] - 2026-10-11

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-11). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.21] - 2026-10-04

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-10-04).

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.20] - 2026-09-28

- Refresh npm dependency lockfile to current supported stable versions (weekly maintenance, 2026-09-28). Refresh published Plasius package baselines after upstream releases.

- **Added**
  - (placeholder)

- **Changed**
  - Bound npm publication to the exact prepared `main` commit after successful push-triggered CI.
  - (placeholder)

- **Fixed**
  - Moved reviewed CI to explicit GitHub-hosted runners with package-manager caching disabled and added exact-branch manual validation.
  - (placeholder)

- **Security**
  - Removed the npm write-token path, added a fail-closed npm 11.5.1-or-newer OIDC guard, and denied fork PR code access to self-hosted CI.
  - Pinned patched transitive npm dependencies to clear the current audit baseline.
  - Added fail-closed source and npm-package admission for the administrative contributor registry and pinned the CI/CD runtime to Node.js 24.18.0 LTS.
  - (placeholder)

## [0.1.19] - 2026-07-13

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)
  - Consume the RFC-remediated `@plasius/translations` release (task #25).

- **Fixed**
  - (placeholder)

- **Security**
  - Raised the `fast-uri` override to the patched 3.1.x line to clear the four high-severity host-confusion and SSRF advisories.
  - (placeholder)

## [0.1.18] - 2026-06-28

- **Added**
  - (placeholder)

- **Changed**
  - Refreshed development dependency baselines to `@types/node@26.0.1`, `@typescript-eslint/*@8.62.0`, and `eslint@10.6.0`.

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.17] - 2026-06-22

- **Added**
  - (placeholder)

- **Changed**
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

## [0.1.16] - 2026-06-22

- **Added**
  - Added package CI workflow (`.github/workflows/ci.yml`) to validate pull requests and main-branch pushes before release.
  - Added component-level tests for `AIVideoGenerationScreen` and `AIVideoGenerationStudioDemo`.
  - Added AI video generation design-system modules under `src/ai-video-generation/` with typed stage, token, and model definitions.
  - Added `AIVideoGenerationScreen` and `AIVideoGenerationStudioDemo` React components to provide a demo-ready staged UI scaffold.
  - Added visual-style token exports (`aiVideoGenerationTokens`) and stage-flow metadata (`aiVideoStageFlow`) for host app integration.
  - Added `en-GB` AI video generation translation dictionaries and exported translation helpers for `@plasius/translations`.
  - Added tests for design token values, stage ordering, and core style hooks in `tests/ai-video-generation-design.test.ts`.
  - Added ADR documentation scaffold under `docs/ADRS/` with an index and governance baseline decision.

- **Changed**
  - Migrated linting to ESLint flat config (`eslint.config.js`) for ESLint v10 compatibility.
  - Updated `lint`, `audit:eslint`, and `audit:npm` scripts to enforce stricter gates for CI.
  - Updated Vitest environment to `jsdom`, disabled `passWithNoTests`, and added coverage thresholds.
  - Added package-level GitHub CD publish workflow at `.github/workflows/cd.yml` for npm publication with provenance.
  - Hardened publish sequence to run install/test/build before version tagging and npm publish.
  - Replaced `audit:deps` from `depcheck` to `npm ls --all --omit=optional --omit=peer > /dev/null 2>&1 || true` to avoid deprecated dependency-chain risk.
  - Updated CD test stage to execute `npm run test:coverage` and upload coverage to Codecov using OIDC in the release pipeline.
  - Updated Vitest coverage reporters to include `lcov` output for Codecov ingestion.
  - Made SBOM generation non-blocking in CD and only attest when `sbom.cdx.json` is present.
  - Made SBOM release-asset upload non-blocking to avoid failing publish after successful npm release.
  - Updated README badges to include Codecov coverage and point workflow status to `cd.yml`.
  - Normalized README section headings/formatting for consistent markdown rendering.
  - Expanded README/demo examples to include the AI video generation screen scaffold and exported style primitives.
  - Routed AI video generation demo content, stage metadata, screen controls, and accessibility labels through `@plasius/translations` with packaged fallback defaults.

- **Fixed**
  - Removed the deprecated direct `@types/uuid` dev dependency because `uuid` now ships its own type definitions.
  - Fixed publish-package verification regex escaping in `scripts/verify-public-package.cjs`.
  - Updated `videoPackageInfo.version` to match the current package line.

- **Security**
  - Removed `depcheck` (and its `multimatch`/`minimatch` chain) from devDependencies to resolve reported high-severity audit findings.

## [0.1.1] - 2026-02-21

- **Added**
  - Root-level standalone npm package scaffold in `/video` with package-local governance and legal docs.
  - Demo runner script (`npm run demo:run`) with an executable sanity check at `demo/example.mjs`.

- **Changed**
  - Updated package metadata to point to the standalone `Plasius-LTD/video` repository.
  - Updated TypeScript configuration to be package-local (removed monorepo-relative `extends`).
  - Aligned toolchain dependency minimums with current `plasius-ltd-site` resolved requirements.

- **Fixed**
  - Corrected demo package labeling from `@plasius/ai` to `@plasius/video`.
  - Corrected README links to reference package-local files.

- **Security**
  - Added package-local release/governance docs to support independent npm publishing workflows.

## [0.1.0] - 2026-02-21

- **Added**
  - Initial standards-aligned package scaffold for `@plasius/video`.
  - Added package-level `.nvmrc`, `.npmrc`, `legal/`, README, and changelog.

- **Changed**
  - Refreshed dependencies to the latest stable published versions.
  - (placeholder)

- **Fixed**
  - (placeholder)

- **Security**
  - (placeholder)

---

## Release process (maintainers)

1. Update `CHANGELOG.md` under **Unreleased** with user-visible changes.
2. Bump version in `package.json` following SemVer (major/minor/patch).
3. Move entries from **Unreleased** to a new version section with the current date.
4. Tag the release in Git (`vX.Y.Z`) and push tags.
5. Publish to npm via GitHub CD pipeline.

[Unreleased]: https://github.com/Plasius-LTD/video/compare/v0.1.27...HEAD
[0.1.1]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.1
[0.1.0]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.0
[0.1.11]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.11
[0.1.16]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.16
[0.1.17]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.17
[0.1.18]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.18
[0.1.19]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.19
[0.1.20]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.20
[0.1.21]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.21
[0.1.22]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.22
[0.1.23]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.23
[0.1.24]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.24
[0.1.25]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.25
[0.1.26]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.26
[0.1.27]: https://github.com/Plasius-LTD/video/releases/tag/v0.1.27
