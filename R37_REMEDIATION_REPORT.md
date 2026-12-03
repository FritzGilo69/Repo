# TagAI AppBuilder v1.27.0 — r37 remediation and verification record

Date: 2026-12-02
Source archive: TagAI_AppBuilder_v1.27.0_dependency-recovery-r37(3).zip

## Scope

This record distinguishes checks completed in the available environment from checks blocked by dependency/network access or missing remote repository contents. It does not declare r37 release-ready.

## Results from this verification session

| Check | Result | Evidence / limitation |
|---|---|---|
| ZIP integrity | PASS | Python ZIP test completed with no corrupt member; 270 entries |
| Core regression suite | PASS | `npm run test:core`: 363 passed, 0 failed |
| Clean dependency installation | BLOCKED | `npm ci --include=dev --no-audit --no-fund` exceeded the 300-second execution window |
| Dependency integrity | BLOCKED | `npm run verify:deps` found 26 declared top-level dependencies missing from the incomplete installation |
| Full verification | BLOCKED | `npm run verify:full` stopped at `verify:deps`; typecheck, lint, full tests, and build were therefore not reached |
| TypeScript semantic typecheck | UNVERIFIED | `tsc` unavailable because dependencies were not installed |
| ESLint | UNVERIFIED | `eslint` unavailable because dependencies were not installed |
| Complete test suite | UNVERIFIED | Dependency-backed suites require Express/Vite/tsx installation |
| Production build | UNVERIFIED | Vite unavailable because dependencies were not installed |
| Windows end-to-end | UNVERIFIED | No Windows runner was available in this session |
| Linux end-to-end | UNVERIFIED | Local Linux environment could not complete dependency installation |
| GitHub Actions | BLOCKED | Connected repository `FritzGilo69/Repo` currently has only `README.md` on `main`; Actions API returned zero workflow runs |

## Cleanup

The interrupted installation left an incomplete `node_modules` directory. It was removed after verification so the project is not left in a partially installed state.

## Findings

1. The archive itself is readable and passes ZIP integrity validation.
2. The dependency-independent core suite is green: 363/363.
3. The package lockfile contains 370 package entries, but a successful clean installation could not be established in this environment.
4. The repository's current `main` branch does not contain this application source archive's project files or the CI workflow. The workflow cannot run against this project until the source tree is committed.
5. No application source-code defect was established by the checks that could run. No speculative source edits were made.

## Required actions to complete release verification

1. Upload/commit the full extracted project tree (including `package.json`, `package-lock.json`, `scripts/`, `src/`, `server/`, and `.github/workflows/`) to `FritzGilo69/Repo`.
2. Run the `CI - semantic verification` workflow on the resulting commit.
3. Confirm both Ubuntu and Windows jobs complete successfully.
4. Confirm the dependency verifier, semantic typecheck, ESLint, complete test suite, and Vite production build all pass.
5. If installation fails, inspect `.tagai-ci-install.log`, fix the underlying registry/network or lockfile issue, and rerun the workflow.
6. Keep r37 marked NOT FULLY VERIFIED until all release acceptance criteria are satisfied.

## Reproduction commands

```bash
npm ci --include=dev --no-audit --no-fund
npm run verify:full
```

Or use the recovery installer:

```bash
npm run ci:install
npm run verify:full
```
