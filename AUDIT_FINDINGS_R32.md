# TagAI AppBuilder v1.27.0 — LAN Security and Remaining Defect Fixes (r32)

**Source baseline:** v1.27.0 r31 filesystem-browser fixes  
**Scope:** Follow-up to the r32 audit; fix the six LAN security findings and three functional/product gaps.  
**Status:** Source-level fixes implemented; dependency-backed and real-device validation remain open.

## Findings fixed

| Finding | Defect | r32 implementation | Verification |
|---|---|---|---|
| SEC-01 Critical | `/api/lan/status` disclosed the six-digit PIN to remote clients. | The PIN is returned only to a loopback client. Pre-auth remote status responses also omit host interface addresses, host URL, and other local-only details. | New source-contract regression tests; status route inspection. |
| SEC-02 Critical | The PIN gate existed only in React; possession of the HTML-injected API token was sufficient to call APIs. | Remote API middleware now requires both the request token and a server-issued, random, eight-hour, HttpOnly, SameSite=Strict LAN session cookie after successful PIN verification. The status and PIN-verification endpoints are the only unauthenticated LAN bootstrap routes. | New middleware tests cover denied remote calls and accepted issued sessions. Live Express/browser route test remains blocked by missing dependencies. |
| SEC-03 High | LAN UI failed open when status checks failed or returned no usable data. | The UI now fails closed on non-OK responses, malformed status, and network errors. It no longer persists the PIN in localStorage; the browser keeps only the HttpOnly session cookie. | New source-contract regression test. |
| SEC-04 High | PINs were generated with `Math.random()`. | PIN generation now uses Node's cryptographic `randomInt(100000, 1000000)`. | New source-contract regression test. |
| SEC-05 High | PIN attempts had no throttling. | Five failed attempts from one source IP trigger a 15-minute lockout; successful verification clears the counter. Expired entries are pruned and the in-memory map is bounded. | New unit tests verify the fifth-attempt lockout and reset. |
| SEC-06 Medium | An empty configured PIN could be accepted. | Verification requires exactly six digits, a configured six-digit PIN, equal-length buffers, and a timing-safe comparison. An empty PIN cannot authenticate. | New source-contract regression test. |
| GAP-01 Medium | `tagai_lan_allow_file_access` was reported as a setting but had no server enforcement. | Removed the unsupported value from LAN status and delete the stale preference when settings are next saved. No false security boundary is advertised. | New source-contract regression test. |
| GAP-02 Medium | LAN page claimed real-time multi-device/cloud-style sync. | Reworded it as a shared host workspace and explicitly clarified that this is not cloud storage or background/offline device sync. | New source-contract regression test. |
| GAP-03 Low | Drive discovery failures appeared as an empty drive list. | The drive browser now validates the response and displays a visible error message for HTTP, malformed-response, and network failures. | New source-contract regression test. |

## Additional hardening discovered while fixing the findings

- `rejectNonLoopback` is now a strict socket-loopback check even while LAN access is enabled. This also protects the existing update-status and rebuild/restart administrative endpoints.
- LAN start, stop, PIN regeneration, and Windows firewall elevation are explicitly loopback-only.
- Regenerating the PIN, stopping LAN access, or changing the PIN requirement clears issued LAN sessions.
- Origin validation now requires the request origin host to match the TagAI host (with loopback aliases permitted); enabling LAN access no longer makes arbitrary foreign origins acceptable.
- PIN verification rate-limit state is bounded and based on the socket peer address, not a caller-supplied forwarding header.
- LAN PIN enforcement is synchronized from saved settings on startup and when the host changes the setting while LAN mode is active, including `TAGAI_ALLOW_REMOTE` deployments.

## Verification performed

- Dependency-independent core regression suite: **342 passed, 0 failed**.
- Dedicated security tests: **14 passed, 0 failed** (included in the core suite).
- New LAN/security source-contract tests: **8 passed, 0 failed** (included in the core suite).
- TypeScript/TSX syntax scan: **132 files, 0 parse diagnostics** using the globally installed TypeScript parser. This is syntax validation only, not semantic typechecking.
- `npm run typecheck`: blocked because `vite/client` declarations are not installed.
- `npm run lint`: blocked because `eslint` is not installed.
- `npm run build`: blocked because `vite` is not installed.
- `npm test`: blocked because `tsx` is not installed.
- No live Express route/browser test is claimed. No Windows host, LAN phone/tablet, firewall/UAC, or production browser E2E test is claimed.

## Remaining release gates

1. Restore npm registry access or use the project's verified offline dependency-cache workflow; run a clean `npm ci`.
2. Run semantic TypeScript typecheck, ESLint, full `npm test` (including Express HTTP tests), and Vite production build.
3. Run LAN PIN/bootstrap/API tests against the real Express server from a second device: no PIN leakage, wrong PIN denial, fifth-attempt lockout, successful cookie-backed access, cookie expiry, stop/restart revocation, and no access to loopback-only admin routes.
4. Verify Windows x64 startup, LAN binding, firewall/UAC behavior, and file browser on an actual Windows host.
5. Complete the existing live provider, ComfyUI/InvokeAI/SD.Next, browser preview, and RTX 5070/3B-model validation listed in `REMAINING_ISSUES.md`.

**Release decision:** The nine r32 audit findings have source-level fixes and regression coverage. This archive is not certified as fully production-ready until the dependency-backed, live Express/browser, Windows, and provider/GPU gates above are executed.
