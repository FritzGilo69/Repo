# r37 regression fixes

The bootstrap workflow applies four TypeScript corrections to the extracted r37 archive before running the full verification:

- Return an empty project inventory from the validation-context fallback on abort.
- Return `null` from the target-script extraction fallback.
- Give the lockfile fixture an explicit package-map type in the release metadata test.
- Include `fork` in the ChatItem project-origin union, matching the existing fork creation flow.

The workflow then runs dependency verification, TypeScript semantic checking, ESLint, all tests, and the production build on Linux and Windows.
