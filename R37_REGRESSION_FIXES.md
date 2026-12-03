# TagAI AppBuilder v1.27.0 r37 — end-to-end regression fixes

## Result

The latest GitHub Actions run completed successfully on **Ubuntu and Windows**. Both jobs completed exact-lockfile dependency installation with registry fallback and `npm run verify:full` (dependency-tree verification, TypeScript semantic typecheck, ESLint, full test suite, and production Vite build).

CI run: https://github.com/FritzGilo69/Repo/actions/runs/47039293649

Each platform reported 347 tests passed and 0 failed, plus 38 script tests passed and 0 failed. ESLint exited successfully; it still reports non-blocking warnings (principally existing `any` and unused-variable warnings).

## Fixes applied

1. Corrected abort fallbacks to return the expected empty inventory / `null` values.
2. Added an explicit lockfile fixture type for release metadata tests.
3. Added `fork` to the `ChatItem.projectOrigin` type union.
4. Suppressed the targeted `no-control-regex` lint warning for the Windows-invalid filename guard, and changed an immutable counter from `let` to `const`.
5. Made preview module resolution reject Windows drive-letter absolute paths consistently on all hosts.
6. Fixed Windows 8.3 path alias handling in the write-root guard: lexical and canonical roots are both tracked, and symlink escape checks compare membership across the alias set.
7. Made Windows path tests compare canonical filesystem paths rather than assuming the short 8.3 spelling is preserved.
8. Made the offline-cache end-to-end test invoke `npm.cmd` correctly on Windows, and made its optional native-package fixture target the OS opposite the current runner.

## Additional local regression evidence

- Core regression suite: 363 passed, 0 failed.
- Dependency installer / dependency checks: 10 passed, 0 failed.
- Offline cache tests: 17 passed, 0 failed.
- Path and filesystem guard tests: 14 passed, 0 failed.
- ZIP integrity: passed.

All automated CI gates in the r37 verification workflow are green on both supported CI operating systems. ESLint warnings remain non-blocking. This report records automated verification; it is not a substitute for a separate human severity/security review of every possible defect.
