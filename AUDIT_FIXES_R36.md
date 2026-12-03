# TagAI AppBuilder v1.27.0 — r36 Additional LAN Security Remediation

**Baseline:** r35 LAN-security-and-logic-remediation  
**Package revision:** r36 (package revision only; application version remains 1.27.0)

## Additional defects found and fixed

### SEC-15 — Project persistence and checkpoint APIs bypassed the remote host-control boundary (High)

The central LAN denylist blocked `/api/fs/*` and `/api/agent/tool`, but did not block `/api/projects/*`. These routes expose host project inventory and paths, save generated project files, create checkpoints, restore prior snapshots (including deleting later-added source files), and fork project trees. A remote LAN session could therefore perform host-disk operations through a different API namespace despite the filesystem/agent restrictions.

**Fix:** Deny the complete `/api/projects` namespace to remote clients before route handlers. These project persistence and recovery operations must be performed on the TagAI host. Loopback clients retain existing functionality.

### SEC-16 — Legacy GPU telemetry endpoint bypassed the remote hardware-information restriction (Medium)

The `/api/hw/*` namespace was blocked remotely, but the separate legacy `/api/gpu/telemetry` endpoint remained reachable and could disclose host hardware telemetry.

**Fix:** Deny the complete `/api/gpu` namespace to remote clients, consistently with `/api/hw/*`.

### SEC-17 — Unauthenticated health route ran before global Host validation (Low)

The launcher health probe was registered before `requireAllowedHost`, so it was the one route that did not follow the application's stated global Host-header policy. It disclosed only a minimal status to remote callers, but inconsistent middleware ordering made the policy incomplete.

**Fix:** Move the unauthenticated health route after the global Host guard and before API-token middleware. The launcher can still poll health without a token, while disallowed Host headers are rejected consistently.

## Regression coverage

- Added remote-denial tests for project save, project listing, checkpoint creation and restore, and GPU telemetry.
- Added case-insensitive, trailing-slash, and encoded-separator variants to ensure normalization cannot bypass the new namespace rules.
- Added source-contract assertions for both protected namespaces.

## Verification

- Dependency-independent core regression suite: **356 passed, 0 failed**.
- The runner explicitly excludes `server/local-generation-http.test.ts` and `server/preview-smoke.test.ts`, which require installed Express/Vite dependencies; this is not a full `npm test` run.
- Semantic TypeScript typecheck, ESLint, Vite production build, real Express HTTP tests, browser tests, Windows tests, and live provider/GPU tests remain unverified because the required dependencies/platforms are not available in this environment.

## Behavior impact

Remote LAN clients can no longer list, save, fork, checkpoint, or restore host projects through these endpoints, and cannot query the legacy GPU telemetry endpoint. Use the TagAI host computer for those operations. This is a deliberate least-privilege boundary consistent with the existing remote restrictions on filesystem access, process execution, hardware management, and sensitive settings.
