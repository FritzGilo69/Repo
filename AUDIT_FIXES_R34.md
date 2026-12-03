# TagAI AppBuilder r34 — additional security and logic remediation

Source: r33 LAN-security-remediation archive. Application version remains 1.27.0; r34 is the remediation package revision, not a product-version bump.

## Additional findings fixed

1. **Remote agent-tool execution/read/write surface** — LAN clients could call `/api/agent/tool`, whose tool registry includes project file reads, writes, and execution of project verification tools. Remote requests are now rejected centrally.
2. **Remote host hardware management** — LAN clients could invoke `/api/hw/*`, including Ollama configuration/unload/warmup, memory cleanup, and model quantization. The entire hardware-control namespace is now loopback-only by policy.
3. **Remote host restart operations** — app rebuild/restart and Ollama restart were reachable from authenticated LAN clients. Both are now rejected centrally.
4. **Remote chat diagnostics execution** — chat options could set `allowDiagnostics`, causing project scripts to be run by the server. Remote chat now rejects diagnostics requests.
5. **Remote chat endpoint override** — chat options could select an arbitrary Ollama endpoint. Remote chat now rejects `ollamaEndpoint` and `directEndpoint` overrides.
6. **Endpoint-query SSRF/network probing** — authenticated LAN requests could supply an arbitrary `endpoint` query parameter to Ollama/model-health routes. The API middleware now rejects endpoint overrides from remote clients.

## Regression coverage

- Expanded remote host-control route matrix.
- Added remote endpoint-query override test.
- Added source contract checks for agent/hardware/restart blocks and remote chat option checks.
- Dependency-independent core suite: **351 passed, 0 failed**.
- TypeScript/TSX transpile syntax scan: **131 files, 0 syntax diagnostics**.
- ZIP integrity and exclusions checked when packaging.

## Verification limitations (not passed / not run)

- `npm ci` could not be completed because npm registry DNS/network access is unavailable in this environment.
- Dependency verifier reports 26 missing packages (including Express, Vite, TypeScript, ESLint, and tsx).
- Full semantic TypeScript typecheck, ESLint, Vite production build, and the complete npm test suite remain blocked by missing dependencies.
- Express integration tests, browser UI tests, Windows filesystem/UAC/firewall tests, actual LAN second-device tests, provider API tests, and GPU/ComfyUI/InvokeAI/SD.Next live tests were not run.
- The 351 passing tests are the dependency-independent core suite only; they do not prove full application readiness.

## Operational behavior change

LAN clients retain the shared app/chat and supported media-generation surface, but host filesystem APIs, agent tools, host hardware controls, app/Ollama restart actions, and host endpoint overrides must be performed on the TagAI computer.
