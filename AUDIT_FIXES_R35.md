# TagAI AppBuilder — r35 security and logic remediation

**Application version:** 1.27.0  
**Package revision:** r35 (remediation package only; not a product-version increment)  
**Baseline:** r34 LAN-security-remediation

## Additional defects found and fixed

### SEC-13 — Host validation applied only to API requests (High)

The HTML application injects the per-process API token into `index.html`. Before this change, the Host header was validated inside `/api` middleware, but the SPA/Vite/static HTML was served outside that middleware. With a non-loopback bind or LAN mode, a DNS-rebinding Host could request the HTML and obtain the API token even though subsequent API calls would be rejected.

**Fix:** Added `requireAllowedHost` as an application-wide middleware immediately after the low-information health route and before `/api`, Vite middleware, or production static-file handling. Loopback hosts and explicitly permitted LAN/private-IP hosts continue to work. Arbitrary DNS hostnames are rejected before the SPA is served.

**Regression tests:** Host-guard unit tests reject an attacker-controlled DNS hostname and accept an allowed private LAN IP. A source-contract test verifies the guard is mounted before API, Vite, and static SPA handling.

### SEC-14 — Remote host-control denylist could be bypassed by URL spelling (High)

Express route matching is case-insensitive by default and accepts trailing slashes. The middleware previously checked the raw URL with case-sensitive string comparisons. Variants such as `/API/FS/list/`, `/api/agent/tool/`, or encoded separators could therefore evade the central remote host-control denylist even though they could reach the same route handler.

**Fix:** Added `normalizeApiPath`, which strips the query, safely percent-decodes the path, normalizes slash/backslash separators, collapses repeated slashes, lowercases the path, and removes trailing slashes before security policy checks. Malformed percent-encoding fails closed with HTTP 400. Sensitive namespace checks now use segment-boundary matching for Ollama Cloud key routes.

**Regression tests:** Added direct normalization cases and remote-denial cases for uppercase paths, trailing slashes, repeated separators, and encoded separators.

## Verification performed

- Dependency-independent regression suite: **356 passed, 0 failed**.
- TypeScript/TSX syntax transpilation using globally installed TypeScript 5.8.3: **131 files, 0 syntax diagnostics**. This is syntax validation only, not semantic typechecking.
- `npm run typecheck`: blocked (`vite/client` type declarations are not installed).
- `npm run lint`: blocked (`eslint` is not installed).
- `npm run build`: blocked (`vite` is not installed).
- `npm test`: blocked (`tsx` is not installed).
- Dependency verifier: 26 packages missing from local `node_modules`; npm registry access was unavailable in the prior verification environment.

## Still unverified — do not interpret as passed

- Full semantic TypeScript typecheck, ESLint, Vite production build, and the complete `npm test` suite.
- Real Express HTTP integration tests, including Host header / DNS-rebinding tests through the actual server and route matching.
- Browser tests in development and production modes.
- Windows filesystem, UAC, firewall, launcher, and second-device LAN tests.
- Live provider APIs, ComfyUI, InvokeAI, SD.Next, preview process lifecycle, and RTX 5070 / 3B-model tests.

## Release assessment

r35 closes two additional security defects discovered by reviewing the r34 implementation: SPA token exposure through unvalidated Host headers and URL-spelling bypasses of remote host-control policy. The source-level regression suite and syntax scan pass. The application is **not certified fully production-ready** until the dependency-backed and live platform tests above can be run.
