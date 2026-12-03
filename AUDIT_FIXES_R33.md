# TagAI AppBuilder v1.27.0 — r33 LAN security remediation

## Source changes

- Prevented remote `/api/settings` writes from changing `tagai_lan_access_code_enabled`; LAN security policy changes are host-local only.
- Made `/api/lan/qr` loopback-only so a remote session cannot retrieve the reusable PIN.
- Made both domain mutation routes loopback-only, including the Windows hosts-file/UAC operation.
- Removed the LAN-mode `isAllowedHost()` allow-all behavior. Remote mode now accepts loopback, explicitly registered aliases, or valid literal private/local IP addresses only; arbitrary DNS hostnames are rejected.
- Added a central remote capability boundary in `requireSession`: remote clients cannot access `/api/fs/*`, native file explorer, terminal/system routes, settings/key management, or Ollama Cloud key management. These operations must be performed on the host computer. This intentionally makes LAN access a web-workspace capability, not host administration.
- Reduced unauthenticated remote `/api/health` responses to `{ status: 'ok' }`; detailed process/runtime information remains loopback-only.
- Added regression tests for host allowlisting, remote host-control denial, sensitive settings/key route denial, QR/domain route guards, remote PIN policy changes, and health response minimization.

## Verification performed

- Dependency-independent core suite: **349 passed, 0 failed**.
- TypeScript/TSX syntax transpilation: **131 files, 0 syntax diagnostics** using globally installed TypeScript 5.8.3. Syntax-only; not semantic typechecking.
- Dependency verifier: **blocked**, 26 dependencies absent from `node_modules` (including Express, Vite, ESLint, and tsx).
- No full `npm ci`, semantic typecheck, ESLint, Vite build, live Express/browser test, Windows test, or second-device LAN test is claimed.

## Important behavior change

Remote LAN clients no longer have filesystem browsing/editing, project script execution, preview process management, native Explorer access, general settings/key administration, or host domain administration. This is a deliberate least-privilege boundary. Those actions require the host computer. The host-local app retains access.

## Remaining release gates

1. Install exact lockfile dependencies and run `npm run typecheck`, `npm run lint`, `npm test`, and `npm run build`.
2. Exercise the real Express middleware/routes from a second device, including valid/invalid PIN, lockout, session expiry/revocation, hostile Host headers, and cross-origin requests.
3. Verify Windows hosts-file/UAC, LAN binding/firewall, and app startup on Windows 11.
4. Continue the previously documented live provider, preview, ComfyUI/InvokeAI/SD.Next, and RTX 5070/3B-model tests.

**Release status: NOT CERTIFIED.** The r33 source-level findings are remediated and regression-covered, but dynamic/platform validation remains outstanding.
