# TagAI AppBuilder v1.27.0 — Remaining Issues and Release Gates

**Status: AUDIT PHASE OPEN — NOT A FULLY VERIFIED RELEASE**

This file is intentionally included at the project root so the outstanding work remains visible when the ZIP is extracted. The checks below were not completed in the environment used for this v1.27.0 implementation pass. The current source version is v1.27.0 (upgraded from v1.26.0). Passing the available tests does not mean the outstanding items passed.

## 0. Latest focused defect fixes (r31)

The seven filesystem-browser findings recorded in `AUDIT_FINDINGS_R30.md` have been addressed in the r31 working source: hardcoded fake drives and directory trees were removed; HTTP listing failures now clear stale results and surface errors; folder creation now writes to disk through a validated server endpoint; drive-root navigation preserves the root separator; initial drive selection follows the requested path; and the dead virtual-directory fallback was removed. Direct filesystem helper tests and the dependency-independent core suite pass (**328 passed, 0 failed**); TypeScript/TSX syntax scan reports **130 files, 0 syntax diagnostics**. See `AUDIT_FINDINGS_R31.md` for details. These fixes are not yet verified through a live Express route or on Windows.

## 0A. Latest focused defect fixes (r32)

The six LAN security findings and three functional/product gaps from the r32 audit have been addressed in the r32 working source. Remote API access now requires a server-issued HttpOnly LAN session after PIN verification; the PIN is not disclosed to remote status requests; PINs use cryptographic randomness and have per-IP lockout; LAN administration is strictly loopback-only; and failed LAN auth checks fail closed. The unsupported file-access preference was removed from the API/settings surface, LAN sync wording was corrected, and drive-discovery errors are now visible. Additional origin validation, session revocation, and startup synchronization of the saved PIN requirement were added. Dependency-independent regression suite: **342 passed, 0 failed**; TypeScript/TSX syntax scan: **132 files, 0 parse diagnostics**. See `AUDIT_FINDINGS_R32.md`. These results are not a substitute for live Express/browser, Windows, or full dependency-backed checks.

## 1. Dependency-backed checks (not completed)

**Updated recovery route (r37):** `.github/workflows/ci.yml` now runs on Ubuntu and Windows, installs the exact lockfile dependencies using `scripts/ci-install-with-fallback.mjs` (npmjs, npmmirror, Huawei, Tencent), and runs `npm run verify:full`. It uploads the dependency recovery log even on failure. The workflow has not yet executed on GitHub because this extracted project has no configured Git remote. The existing `.github/workflows/tagai-offline-dependencies.yml` remains available to build and upload a portable Windows npm cache. See `DEPENDENCY_RECOVERY_R37.md`.

- [ ] Obtain a successful dependency installation on a connected runner.
- [ ] Run the full semantic TypeScript typecheck and resolve all errors.
- [ ] Run the full ESLint/lint command and resolve all errors and actionable warnings.
- [ ] Run the full test suite, including Express HTTP integration and preview smoke tests.
- [ ] Run the Vite production build and verify the generated output.


- [ ] Restore network/package-registry access and run `npm ci` from a clean checkout. Confirm the lockfile install completes without warnings that indicate missing or incompatible packages.
- [ ] Run the project's full semantic TypeScript typecheck and resolve all errors.
- [ ] Run the full ESLint/lint command and resolve all errors and actionable warnings.
- [ ] Run the full test suite, including the Express HTTP integration tests and preview smoke tests. Do not substitute the dependency-independent subset for the full suite.
- [ ] Run the Vite production build and verify the generated output is complete.

## 2. Windows x64 release checks (not completed)

These require a real Windows x64 machine; Linux packaging simulations are not equivalent.

- [ ] Run the canonical Windows build batch file from a clean checkout and verify its exit code and every expected output artifact.
- [ ] Launch the packaged app on Windows x64 and verify the bundled Node.js executable and native modules load successfully.
- [ ] Verify startup, health polling, browser launch, and shutdown in both normal-browser and Edge app modes.
- [ ] Verify the launcher does not terminate another TagAI instance, including two instances started on different ports.
- [ ] Verify cleanup after startup failure, unexpected server exit, browser exit, and Ctrl+C/console close. Check for orphaned child processes and stale lock/port state.
- [ ] Open a generated project's preview from the portable package and verify Vite config/plugin resolution, asset loading, refresh, and a production preview.
- [ ] Test paths containing spaces and non-ASCII characters, a non-default working directory, missing prerequisites, occupied ports, and interrupted/partial builds.
- [ ] Rebuild twice without manually cleaning between runs; confirm no stale files or dependencies leak into the second package.

## 3. Local AI and media integration checks (not completed)

These require the corresponding engines, models, and (for GPU performance) the target hardware.

- [ ] Test Ollama model discovery, chat, streaming, cancellation, unavailable server, malformed responses, and recovery after restart.
- [ ] Test ComfyUI queueing, progress, image/video output retrieval, cancellation, timeouts, server restart, and malformed/missing output metadata.
- [ ] Test InvokeAI and SD.Next generation, output retrieval, cancellation, authentication/configuration errors, and server restart.
- [ ] Verify real model downloads, disk-space exhaustion behavior, model compatibility, and error reporting.
- [ ] Run image/video generation on the intended RTX GPU and record model, settings, VRAM use, completion, and failure behavior. Do not infer hardware compatibility from static code checks.

## 4. Evidence and release decision

For every item above, record the exact command or manual scenario, host OS/architecture, dependency/runtime versions, result, and relevant log excerpt. Fix failures and rerun the affected test plus regression coverage. Keep failed, blocked, and not-run checks distinct.

**Do not close the audit phase until all applicable release gates above have passed on their required environments, or are explicitly accepted as out-of-scope by the project owner.**

## 5. Checks completed for v1.26.0 (scope reminder)

The v1.26.0 audit report records 160 dependency-independent tests passing, syntax transpilation of 85 TypeScript/TSX files with zero syntax diagnostics, JavaScript syntax checks, and a simulated Windows package-copy test covering 45 dependency entries plus a missing-Vite negative case. These are useful checks, but they do not satisfy the outstanding gates in sections 1–3.

## 6. v1.27.0 implementation progress (not yet complete)

The current implementation is documented in [docs/IMPLEMENTATION_PROGRESS_1.27.0.md](docs/IMPLEMENTATION_PROGRESS_1.27.0.md). It includes canonical project-target checks for writes, script execution, and preview reads; symlink filtering in preview staging; rollback-capable multi-file project saves; disk-backed hashed checkpoints with restore and physical fork; honest audit/cloud-sync reporting; local-only migration for stale sync inventory; shared Ollama memory preflight; and an opt-in live 3B Ollama benchmark.

The Agent page now has a bounded 3B model-to-tool loop in Auto mode. The server exposes only project-scoped list/read/search/write tools and fixed typecheck/lint/test/build entrypoints. Auto execution requires a disk-backed checkpoint bound to the exact project path, allows at most eight model/tool turns, requires successful verification after the latest write, and attempts rollback on failure or stop. Ask mode is limited to explicit one-click tools; Plan mode is read-only. Arbitrary shell execution and package installation are not exposed to the model.

Latest dependency-independent verification before expanded streaming: **186 tests passed, 0 failed**. Current expanded streaming regression subset: **201 passed, 0 failed**. Focused agent/checkpoint/contract tests remain covered. Focused TypeScript semantic checks for the new agent/checkpoint/path/transaction modules passed; AgentPage and server transpilation checks passed. Release metadata issues found during regression were fixed: the blank-secret `.env.example`, README version banner, and matching v1.27.0 source/runtime setup guides are now present. The latest unfiltered native Node test run executed 220 tests: 205 passed and 15 failed/blocked because Express and Vite are not installed and native type stripping does not resolve several extensionless/directory imports the same way as the project's `tsx` runner. The dependency-independent subset is clean, but full `npm run verify` remains blocked by missing dependencies. The live 3B benchmark could not connect to Ollama; no real 3B model result is claimed.

Still open: full dependency-backed app typecheck/lint/test/build and HTTP/browser integration; true live 3B task execution and interrupted-run rollback on the target machine; live HTTP/browser verification of provider SSE streaming and cancellation; Pollinations remains buffered, and project generation/repair plus image/video workspaces remain buffered by design; hardware-setting integration across all providers; real Benchmark/Compare pages; compiler/build verification and strict no-stub preview checks; Windows x64 packaging/launch; and actual Legion GPU inference tests. **Do not ship or label v1.27.0 complete until these applicable gates are addressed or explicitly accepted as out-of-scope.**


## Newly addressed in continued phase
- Compare page no longer displays hardcoded candidate answers, fake speed/TTFT figures, or a fixed judge winner. It now invokes selected models and an actual judge model through `/api/chat`.

## Remaining validation gates
- Benchmark page now performs real model requests; repeated trials, cold-load isolation, code-execution scoring, tool-call evaluation, and VRAM attribution remain outstanding.
- Compare page live provider calls and judge behavior require browser integration testing with installed dependencies and real provider endpoints.
- Full `npm run verify` and Windows/RTX 5070 hardware validation remain blocked until dependencies and target runtime are available.

- Benchmark page now performs real single-prompt requests, but it is not yet a full performance benchmark: repeated trials, true TTFT streaming instrumentation, model cold-load isolation, code execution scoring, tool-call evaluation, and per-process VRAM attribution remain outstanding.


### Main-chat cancellation update (2026-12-02)
- Browser stop now aborts all tracked main-chat requests, with per-request controller cleanup instead of a single overwrite-prone controller.
- `/api/chat` aborts upstream fetches when its response closes before completion and combines disconnect cancellation with existing provider timeouts. Provider fallback handling stops after disconnect.
- Focused suite: 33 passed, 0 failed; server syntax and AppContext TSX transpilation passed.
- Not complete: no live Express disconnect or browser test was run. SSE streaming and incremental rendering are implemented for ordinary Chat across Ollama, Ollama Cloud, Gemini, OpenCode Zen, Cloudflare Workers AI, GitHub Models, Cohere, Cerebras, OVHcloud AI, Kilo Gateway, Vireonix, Groq, OpenRouter, and the three configured FreeLLM gateways. Pollinations and project/image/video workflows remain buffered. Live provider, Express/browser, disconnect, and partial-stream failure scenarios remain release gates.


### Main-chat SSE streaming update (2026-12-02)
- Ordinary Chat requests routed to Ollama now stream text deltas over SSE and update a temporary assistant message incrementally; a final event carries normalized response metadata.
- Project-mode generation/repair and non-Ollama providers remain buffered JSON.
- Focused suite: 34 passed, 0 failed; server syntax and AppContext TSX transpilation passed.
- Live Ollama, Express HTTP, browser, and disconnect tests remain unrun.

## Continued streaming work — 2026-12-02
- [x] Extract reusable OpenAI-compatible SSE frame reader and unit-test fragmented frames, CRLF, provider errors, malformed data, and empty completion.
- [x] Enable streamed responses for Groq and OpenRouter in ordinary Chat; normalize deltas and completion events with the Ollama browser protocol.
- [x] Extend provider-specific adapters for Gemini, Cloudflare, Cerebras, Cohere, OpenCode, Ollama Cloud, and configured FreeLLM gateways (protocol contract and parser tests only; live endpoint certification remains open).
- [ ] Add mocked Express HTTP tests covering first delta, terminal done/error, timeout, and browser disconnect for each enabled provider.
- [ ] Run live provider streaming and cancellation tests with real credentials/endpoints; record provider/model/latency and logs.
- [ ] Run full `npm ci`, `npm run verify`, and Windows x64 package/launch gates.


## Expanded provider streaming — 2026-12-02
- [x] Added provider-specific streaming readers for Cloudflare JSON SSE, Cohere text-generation SSE, and Ollama Cloud NDJSON.
- [x] Enabled OpenAI-compatible SSE for OpenCode Zen, GitHub Models, Cerebras, OVHcloud AI, Kilo Gateway, and Vireonix.
- [x] Enabled Gemini ordinary-Chat streaming through the cancellable REST SSE endpoint; subsequent hardening migrated buffered Gemini calls to the REST `:generateContent` endpoint too.
- [x] FreeLLM gateway responses now normalize upstream SSE into TagAI delta/done/error events instead of buffering the complete answer in the client helper.
- [x] Restricted the server streaming flag to the ordinary `chat` workspace; project/image/video requests cannot accidentally enter the text-stream path.
- [x] Added provider matrix and protocol-specific parser tests.
- [ ] Live test each provider with real keys/endpoints and record protocol compatibility, first-token latency, total latency, and cancellation behavior.
- [ ] Express/browser integration tests for each provider family, including abort during the first chunk, mid-stream, and immediately before completion.
- [ ] Pollinations streaming is not enabled because its currently used text endpoint is treated as a complete-response API.
- [ ] Full dependency-backed `npm run verify` and Windows x64/Legion tests remain blocked until dependencies and target hardware are available.
- Dependency installation retry: `npm ci --ignore-scripts --no-audit --no-fund --fetch-retries=1 --fetch-timeout=30000` exceeded the 120-second execution limit. The partial `node_modules` directory was removed; no dependency-backed build or full `npm run verify` result is claimed.


### Latest streaming hardening — 2026-12-02
- [x] Prevent local-model fallback from appending a second model's answer after partial text has already streamed; a mid-stream failure now terminates with an error event.
- [x] Move Gemini ordinary-Chat streaming to cancellable REST SSE using `upstreamFetch` and `x-goog-api-key`; buffered Gemini remains SDK-based.
- [x] Cancel provider upstream readers on malformed/error parsing in OpenAI-compatible SSE, JSON SSE, Ollama NDJSON, and FreeLLM normalization.
- [x] Add regression coverage for the fallback boundary, Gemini REST route wiring, and parser-triggered upstream cancellation.
- Latest dependency-independent regression subset: **212 passed, 0 failed**. Focused streaming/cancellation subset: **29 passed, 0 failed**. Targeted TypeScript semantic checks and server syntax checks passed.
- [ ] Still required: clean dependency-backed `npm ci` and full `npm run verify`; Express HTTP tests; browser progressive-render/Stop tests; live provider stream/cancellation tests; Windows x64 package/launch; and target Legion/Ollama verification.
- Dependency install retry on 2026-12-02 failed with registry DNS `EAI_AGAIN` and an npm exit-handler error. Partial `node_modules` was removed. Do not claim full build or live integration certification.
- [x] Gemini buffered and streamed requests now both use the route-level disconnect-aware fetch wrapper; API keys are sent in `x-goog-api-key` headers rather than URL query strings.


### FreeLLM connection-test stream parser hardening — 2026-12-02
- [x] Replaced permissive FreeLLM connection-test SSE parsing with strict OpenAI-compatible frame parsing. Malformed JSON and provider error events now fail the connection test instead of being silently ignored.
- [x] Added support for CRLF separators, multiple data lines, UTF-8 decoder flush, and final unterminated frames.
- [x] Cancel the upstream reader on parser/provider errors and added regression tests for cancellation.
- Focused streaming suite after this change: **30 passed, 0 failed**. Targeted TypeScript semantic check for `src/utils/freeLlm.ts` passed.
- [ ] Still requires dependency-backed full suite, live FreeLLM gateways, and browser/HTTP cancellation verification.

### Browser SSE terminal protocol hardening — 2026-12-02
- [x] Enforce one terminal event in the browser parser. Deltas or duplicate `done` frames after completion now fail explicitly.
- [x] Cancel the response body on a terminal-protocol violation so fetch cancellation can propagate upstream.
- [x] Regression tests cover late deltas, duplicate completion, and cancellation after protocol violation.
- Latest focused provider/browser streaming suite: **32 passed, 0 failed**. Latest dependency-independent regression subset: **217 passed, 0 failed**.
- `npm ci --ignore-scripts --no-audit --no-fund` again exceeded the 120-second limit; partial dependencies were removed. Full `npm run verify`, Express/browser integration, live provider checks, and Windows/Legion checks remain unverified.

### HTTP SSE transport integration update — 2026-12-02
- [x] Extracted the shared SSE response writer used by `/api/chat` into `server/chatStreamTransport.ts`.
- [x] Added actual loopback HTTP tests for progressive deltas, terminal `done`, terminal `error`, abort-before-start, and client-disconnect cancellation; the writer refuses subsequent writes after the request signal is aborted.
- [x] Extracted the disconnect-aware fetch wrapper used by `/api/chat`; two-server loopback tests confirm both a browser disconnect and a provider-specific timeout abort an in-flight fetch and close the upstream HTTP response; the timeout test verifies the browser signal remains independent.
- [x] Updated route contract tests for the extracted helper.
- Latest expanded dependency-independent suite: **223 passed, 0 failed**.
- Important boundary: the loopback tests exercise the same transport helper called by Express, but do not start the complete Express app, invoke provider routing, or verify browser rendering. These are not full `/api/chat` end-to-end tests.
- [ ] Still open: Express route integration with mocked upstream providers/timeouts, browser progressive-render/Stop, live provider streaming and cancellation, full dependency-backed typecheck/lint/test/build, Windows x64 package/launch, and target Legion/3B model verification.
- Latest dependency installation retry (`npm ci --ignore-scripts --no-audit --no-fund --fetch-retries=0 --fetch-timeout=20000`) exceeded the 30-second execution limit on 2026-12-02. Partial `node_modules` was removed; full `npm run verify` cannot be honestly reported as passed.


### SSE writer protocol hardening — 2026-12-02
- [x] Server writer now restricts event names to `delta`, `done`, and `error`; rejects writes after a terminal event, after request abort, and after response end.
- [x] Payload serialization occurs before SSE headers are committed, so circular or undefined payloads cannot leave an empty 200 stream open.
- [x] Added regression tests for terminal state, payload validation, ended responses, and synchronous socket-write failure.
- Expanded dependency-independent regression suite: **227 passed, 0 failed**.
- [ ] Full Express route/provider integration, real browser progressive rendering/Stop, live provider tests, dependency-backed typecheck/lint/build, Windows packaging, and Legion hardware/model tests remain release gates.

### Local Ollama parser consistency — 2026-12-02
- [x] Local Ollama now uses the same strict, cancellation-aware NDJSON parser as Ollama Cloud instead of silently skipping malformed records.
- [x] Regression contract requires the local route to use the shared reader; full dependency-independent suite remains **227 passed, 0 failed**.
- [ ] Live Ollama daemon/model streaming, actual browser progressive rendering/Stop, full Express/provider integration, and Legion hardware verification are not available in this environment.


### SSE header-failure and exact-text consistency — 2026-12-02
- [x] SSE writer now treats exceptions during status/header/flush setup as terminal, preventing a second event attempt against a partially committed response. Added a regression test.
- [x] OpenAI-compatible SSE, generic JSON SSE, and Ollama NDJSON readers now preserve exact accumulated model text after validating that it is not empty. Previously `output.trim()` could make the terminal response differ from the exact deltas already sent to the browser.
- [x] Added whitespace-preservation regression tests for all three provider stream families.
- [ ] Expanded dependency-independent regression suite after these changes: **231 passed, 0 failed**. Server syntax checks passed. Full Express route, browser UI, live provider, dependency-backed build, Windows, and Legion verification remain outstanding.

### Concurrent Chat operation-state regression — 2026-12-02
- [x] Fixed a UI race where completion/abort of one `sendMessage` operation could set the shared streaming indicator to false while another concurrent operation remained active.
- [x] Added `createActiveOperationTracker()` with idempotent per-operation finish callbacks and wired one Promise `.finally()` cleanup in `AppContext`, covering normal completion, abort returns, and unexpected thrown errors.
- [x] Added unit tests for overlapping operations and duplicate finish calls, plus an integration contract test ensuring both AppContext completion paths release exactly one operation.
- Expanded dependency-independent regression suite after this fix: **234 passed, 0 failed**.
- A broad attempt to run every test file directly with Node's built-in TypeScript stripping ran **249 tests: 234 passed, 15 failed**. Failures include missing installed packages (`express`, `vite`) in HTTP/preview tests and Node's native ESM resolver rejecting extensionless/directory imports used by four other test modules (`aiReasoning`, `canvas`, `memory`, `quickActions`). This direct Node invocation is not the repository's prescribed `tsx` runner and does not establish that those tests fail under the supported runner. `npm ci` was retried with a 15-second fetch timeout and again exceeded the 30-second execution window; partial `node_modules` was removed.
- [ ] Still open: dependency-backed `npm run verify`, prescribed `tsx` test runner, complete Express route/browser E2E, live provider tests, Windows x64 launch/package, and target Legion/3B model tests.
- Additional isolated test: `canvas.test.ts` was run with the globally available `ts-node` ESM loader and passed **3/3**. The remaining extensionless-import test modules did not resolve under the fallback Node/ts-node runners; they still need the project's intended `tsx` runner.
- Offline dependency recovery was also attempted: `npm ci --offline` immediately failed because `yocto-queue@0.1.0` was not present in the npm cache. No partial dependencies were retained.

### Release regression follow-up — environment template and expanded test discovery — 2026-12-02
- [x] Fixed a real packaging defect: `.env.example` was referenced by README and required by release/local-engine regression tests but was missing from the distributable. Added a secret-free template covering session token, local Ollama, optional hosted providers, and ComfyUI/InvokeAI/SD.Next endpoints and credentials. `.gitignore` already explicitly allows `.env.example` while ignoring private `.env*` files.
- [x] Re-ran `server/local-ai-routes.test.ts` and `server/release-metadata.test.ts`: **29 passed, 0 failed**; this includes the formerly failing template checks and release metadata/Windows packager contracts.
- [x] Re-ran the broad dependency-independent subset (excluding tests that require installed packages or TS-aware module resolution): **234 passed, 0 failed**.
- [x] Ran TypeScript compiler `transpileModule` syntax diagnostics over **114 `.ts`/`.tsx` source files** (excluding declaration files): **0 syntax errors**. This checks syntax only, not semantic types.
- [ ] Full `npm run verify` remains blocked: `node_modules` is absent; `tsc --noEmit` cannot resolve `vite/client`; Express/Vite-backed HTTP/preview tests cannot load; npm registry/cache is unavailable in this environment. The repository's prescribed `tsx --test` runner was not available, so direct Node failures for extensionless TS imports are not treated as source regressions.
- [ ] Still open: complete Express route tests, browser E2E, live provider APIs, Windows x64 package/launch, and actual Legion/Ollama 3B hardware tests.
- [x] Additional concurrency defect found: `sendMessage` used millisecond-only IDs for user, streaming, and assistant messages. Rapid concurrent sends could collide and cause delta updates/removal to target multiple messages. Added `createMessageId()` using `crypto.randomUUID()` with a timestamp + monotonic fallback, and applied it to all three message roles.
- [x] Added a 5,000-ID uniqueness regression and AppContext source-contract checks. Focused release/concurrency/ID tests: **35 passed, 0 failed**. Expanded dependency-independent suite after this fix: **237 passed, 0 failed**.
- Final broad raw-Node discovery after the message-ID fix: **252 tests discovered, 237 passed, 15 could not run**. The 15 blockers are 1 Express-backed local-generation HTTP file (`express` absent), 10 Vite-backed preview smoke cases (`vite` absent), and 4 modules whose extensionless TypeScript imports are unsupported by Node's built-in strip-types/available ts-node loader (`aiReasoning`, `memory`, `quickActions`; `canvas` passed separately under ts-node). This is not the prescribed `tsx --test` run; those 15 are unverified, not asserted to be product failures.
- [x] Extended collision-resistant ID generation to newly created chats/projects as well as messages. `sendMessage`, `createNewChat`, and project creation now avoid millisecond-only chat IDs; AppContext integration contracts cover all three paths.
- Latest dependency recovery retry on 2026-12-02 (`npm ci --ignore-scripts --no-audit --no-fund --fetch-retries=0 --fetch-timeout=8000`) timed out after 20 seconds. Partial `node_modules` was removed. Full prescribed test/typecheck/lint/build gates remain blocked by registry access and incomplete npm cache.

## Regression follow-up — cancellation and project-save ordering (2026-12-02)

- [x] Stop no longer forces the streaming indicator idle before aborted operations finish; active-operation tracking owns the state and each request removes its own AbortController.
- [x] `sendMessage` now registers its controller before asynchronous preflight and passes its signal to all internal network requests. The final commit path suppresses success output after an abort.
- [x] Project checkpoint creation accepts the chat operation's abort signal.
- [x] Fixed a genuine scaffold/model save race in both project-creation flows: model generation is gated on a successful local scaffold save response. A failed save is surfaced; no model follow-up starts and no delayed scaffold write can overwrite the later model-generated project.
- [x] Local project registration/index updates now occur only after a successful disk save; creation copy no longer claims cloud upload.
- [x] Extracted cancellable diagnostic child-process execution with bounded timeout/output. Actual child-process regression confirms disconnect abort stops the process promptly.
- [x] Replaced several type-only imports with explicit `import type` to support native TS test execution without runtime import errors.
- Latest available regression: **275 passed, 0 failed**. Full discovery: **286 tests; 275 passed; 11 blocked** by missing dependencies: 1 Express-backed HTTP test file and 10 Vite-backed preview tests. The other test files ran under Node's native TS stripping with a temporary extension/directory resolver; the official `tsx --test` runner is still not installed.
- Syntax-only transpilation scan: **122 TypeScript/TSX files, zero syntax diagnostics**. This is not semantic typechecking.
- [ ] Full `npm ci` remains blocked by registry DNS `EAI_AGAIN` / npm exit-handler failure; partial `node_modules` was removed. `tsc --noEmit` cannot resolve `vite/client`. Full semantic typecheck, lint, production build, Express/Vite tests, live providers, browser E2E, Windows x64 packaging/launch, and actual Legion/Ollama 3B verification remain open release gates.

## Interrupted project-mutation recovery — 2026-12-02

- [x] Project update operations now retain the disk checkpoint ID and mark when cleanup, save, or source writes may have changed disk.
- [x] Stop/unexpected errors after a possible mutation attempt a checkpoint restore through a request independent of the aborted generation signal.
- [x] Provider failure after cleanup/write also attempts restoration; restore failure is surfaced as a critical warning rather than reported as success.
- [x] Restore confirmation now requires `{ success: true }` and reports the actual `filesRemoved` response field.
- [x] Added unit tests for restore request identity and success/failure response handling.
- Latest available regression: **279 passed, 0 failed**. Full discovery: **290 tests; 279 passed; 11 blocked** by missing Express/Vite packages. The available test files were run with Node's native TypeScript stripping and a temporary resolver; the prescribed `tsx --test` command remains unavailable.
- Latest syntax scan: **124 TypeScript/TSX files, zero syntax diagnostics**. This does not replace semantic typechecking.
- [ ] Full Express route tests, Vite preview tests, semantic typecheck, lint, production build, live provider tests, browser E2E, Windows x64 package/launch, and actual Legion/3B model testing remain outstanding because dependencies, network registry access, browser automation, and target hardware are not available in this environment.

## Rollback/UI-state consistency — 2026-12-02

- [x] After disk checkpoint restoration, the active project tree is re-inspected from disk and its project cache is refreshed. If the user has switched projects, the old project's cache is updated without overwriting the newly active tree.
- [x] Recovery messages distinguish disk rollback success from any UI refresh failure.
- Latest available regression: **280 passed, 0 failed**; full discovery **291 tests, 280 passed, 11 blocked** by missing Express/Vite dependencies. Syntax scan: **124 TypeScript/TSX files, zero syntax diagnostics**.

## Project-scoped deferred prompt routing — 2026-12-02

- [x] Deferred model and input prompts are now bound to the project chat that initiated them; a delayed save cannot send a build prompt into a different active chat/workspace.
- [x] Pending prompts are cleared if their target project chat is deleted.
- [x] Focused routing contract tests pass. Latest broad available regression: **281 passed, 0 failed**; full discovery **292 tests; 281 passed; 11 blocked** by missing Express/Vite dependencies. Latest TypeScript/TSX syntax scan: **124 files, zero syntax diagnostics**.
- [x] Targeted semantic TypeScript check passed for the new diagnostic-process, project-save gate, and project-rollback modules/tests using available global Node type declarations. Full-project semantic typechecking remains blocked by the missing app dependency/type packages.

## Dependency installation / full regression gate — 2026-12-02

- Express and Vite are already declared in package.json and package-lock.json; lockfile contains 371 package entries. Other core verification dependencies (`tsx`, TypeScript, ESLint, React types, Node types) are also declared and locked.
- Added a Windows dependency bootstrap script and `verify:full` command.
- Still blocked in this environment: npm registry DNS requests fail with `EAI_AGAIN`, so `npm ci` cannot populate node_modules. No partial node_modules is included. Full dependency-backed test/typecheck/lint/build must be run on a machine with npm registry access.
- Latest dependency bootstrap validation: lockfile consistency passes; 255/255 dependency-independent tests pass. Raw Node all-test discovery: 258/272 pass, 14 blocked by missing Express/Vite and Node-native extensionless TypeScript resolution. `tsx` runner is not installed. Registry DNS is unavailable (`EAI_AGAIN` / host resolution failure), so full install, Express/Vite tests, typecheck, lint, and build remain blocked until run on a network-connected machine.

## Dependency bootstrap hardening — 2026-12-02 (follow-up)

- [x] Confirmed the package manifest and v3 lockfile are consistent for all direct dependencies and development dependencies. The lock contains 370 resolved package entries plus its root metadata entry (371 total `packages` records).
- [x] Added `scripts/check-dependencies.mjs`, a dependency-free installation auditor that verifies every direct dependency is present and its installed version exactly matches the lockfile; it also checks manifest/lockfile range drift and required verification tools.
- [x] Added four fixture tests for correct installs, missing packages, version mismatches, and manifest/lockfile drift. Focused result: **4 passed, 0 failed**.
- [x] Strengthened the Windows bootstrap to check npm registry reachability before installation, run `npm ci --include=dev`, audit exact installed versions, and delete partial `node_modules` after install or verification failure.
- [x] Added `npm run verify:deps`; `npm run verify:full` now runs dependency verification before typecheck, lint, the complete project test command (including bootstrap tests), and production build.
- [x] Re-ran the available project test files with Node 22 native TS stripping plus a temporary extension/directory resolver: **281 passed, 0 failed**. This is a fallback runner, not the prescribed `tsx` test command.
- [x] Registry reachability was rechecked on 2026-12-02: `npm ping` fails with `EAI_AGAIN` for `registry.npmjs.org`; the npm cache contains **0** package entries. Therefore no genuine package tarballs can be installed or embedded from this environment.
- [ ] **Still blocked:** 1 Express-backed HTTP test file and 10 Vite-backed preview tests (11 tests total) cannot execute without installed Express/Vite. Full `tsx` test runner, full semantic typecheck, ESLint, Vite production build, and Windows-native installation remain unverified until registry access is available.
- [ ] Live provider API behavior, real browser E2E, Windows packaging/launch, and target Legion/3B model tests remain separate release gates.

## Regression continuation — recovered archive audit — 2026-12-02

- [x] Recovered the latest dependency-audit-hardening-r2 archive from the user's Library and resumed from that exact source snapshot.
- [x] Found that `.env.example` was still absent despite earlier progress notes claiming it had been restored. This caused two real regression failures: the local-AI route contract and release-metadata environment-template tests. Added the documented, secret-free template with all required local image/video engine keys and blank credential fields.
- [x] Re-ran the dependency-independent project suite: **255 passed, 0 failed** (Node 22 native TS stripping; excludes the Express/Vite-dependent test files and several extensionless-import suites that native Node cannot load without the project's `tsx` runner).
- [x] Re-ran bootstrap tests: **4 passed, 0 failed**.
- [x] Full raw Node discovery: **276 tests discovered, 262 passed, 14 blocked**. The blocked groups are: one Express-backed HTTP test file (cannot import `express`), ten Vite preview tests (cannot import `vite`), and three extensionless TypeScript import suites that native Node cannot resolve without `tsx` (`aiReasoning`, `memory`, `quickActions`).
- [x] `npm ls --package-lock-only --all --depth=0` confirms all 26 direct runtime/development dependencies resolve to the versions pinned in the lockfile. Lockfile has 370 package entries plus root metadata.
- [x] TypeScript/TSX syntax transpilation scan: **125 files, zero syntax errors**. Server, SSE transport, dependency-checker and benchmark syntax checks passed.
- [x] Confirmed source imports do not reveal a missing direct runtime dependency; apparent `@mui/material`, `better-sqlite3`, `@capacitor/cli`, and fake package imports are test fixtures or generated sample-code strings, not imports used by TagAI runtime.
- [ ] Actual `npm ci` remains blocked: `npm ping` to `registry.npmjs.org` returns `EAI_AGAIN`; npm cache is empty. Express/Vite cannot be safely vendored without package tarballs. Full `tsx` suite, semantic typecheck, ESLint, Vite production build, and real Express/Vite integration remain blocked.
- [ ] Live provider, browser E2E, Windows x64, and target Legion/3B model verification remain separate release gates.

## Dependency installation resilience — 2026-12-02 (continued)

- [x] Recovered the r3 archive and continued from its extracted source tree; did not fabricate or substitute Express/Vite packages.
- [x] Improved the Windows installer with configurable npm registry (`-Registry` or `TAGAI_NPM_REGISTRY`), retry/timeout controls, and explicit offline-cache mode. It now validates the full npm dependency tree with `npm ls --all --omit=optional` after checking direct package versions.
- [x] Added `setup:deps:offline`; `setup:deps` now prefers cached tarballs before network retrieval. `verify:deps` checks direct versions and the complete npm tree before `verify:full` proceeds.
- [x] Strengthened lockfile metadata checks for top-level resolved package entries. Adjusted fixtures to use manifest ranges separately from resolved versions so range drift is genuinely tested.
- [x] Dependency checker tests: **4 passed, 0 failed**. Broad available regression: **259 passed, 0 failed** (includes the four bootstrap tests).
- [x] All 26 direct dependencies match the lockfile root; lockfile has 370 package entries excluding root.
- [ ] Actual install remains blocked: `npm ping` fails with `EAI_AGAIN` for both `registry.npmjs.org` and `registry.npmmirror.com`; local npm cache has zero entries. No real Express/Vite package files can be bundled until registry access or a complete cache is available.
- [ ] Full `npm ci`, Express/Vite integration tests, semantic typecheck, lint, production build, live provider tests, browser E2E, Windows/Legion validation remain open.


## Offline dependency transfer path — 2026-12-02

- [x] Added a dedicated cache-export workflow so dependencies can be fetched on a separate internet-connected Windows machine without transferring `node_modules`: `npm run prepare:deps:offline-bundle`. It downloads exactly from `package-lock.json`, verifies direct versions and the full npm tree, verifies the npm cache, then emits `TagAI-npm-offline-cache.zip`.
- [x] Added `-CacheDirectory` to the Windows installer to consume an extracted cache with `-Offline`.
- [ ] Hard blocker remains environmental: registry DNS returns `EAI_AGAIN`; local npm cache is empty; PowerShell is unavailable in this Linux runtime. Cannot create authentic npm tarballs or execute PowerShell scripts here. The user must run the cache-export script once on a machine with registry access and return the generated cache ZIP (or run full regression on that machine and provide logs).


## 5. Dependency-cache handoff (partially implemented; external action required)

- [x] Added a Windows PowerShell cache-export script that runs a clean lockfile install, validates direct dependencies and the complete npm tree, verifies npm cache integrity, and only then creates the cache archive.
- [x] Cache export now includes `TAGAI-OFFLINE-CACHE.json` with the source lockfile SHA-256, project/version, Node/npm versions, and registry. The offline installer rejects a tagged cache if its lockfile hash does not match the extracted project.
- [ ] Run the export script on an internet-connected Windows machine, return the resulting cache ZIP, and execute the offline install plus `npm run verify:full`. This environment cannot perform that external network action: DNS for `registry.npmjs.org` fails with `EAI_AGAIN`, and no usable npm package cache exists.
- [ ] After dependencies are installed, resolve any actual typecheck, lint, Express integration, preview smoke, and Vite build failures; do not mark this release gate complete until all are rerun successfully.


## Offline cache identity and export hardening — 2026-12-02

- [x] Added a Node-based offline-cache manifest verifier with exact project name/version and package-lock SHA-256 checks; the Windows installer now fails closed when an explicitly supplied cache directory has no valid matching manifest.
- [x] Added regression tests for a valid cache, lockfile mismatch, project/version metadata mismatch, invalid runtime metadata, and missing manifest.
- [x] Changed cache export to build a temporary ZIP, inspect its contents for both the manifest and npm `_cacache` entries, and replace any prior output only after validation. A failed export preserves the previous valid ZIP and does not remove `node_modules`.
- [x] Documented the end-to-end connected-Windows cache preparation and offline installation steps.
- [ ] PowerShell execution remains unverified here because neither `pwsh` nor Windows PowerShell is installed in this Linux runtime. The generated cache still must come from a successful `npm ci` on an internet-connected computer; this environment has no npm cache tarballs and registry DNS continues to fail.
- Latest broad dependency-independent regression after cache hardening: **263 passed, 0 failed**. TypeScript/TSX syntax transpilation with the available global TypeScript 5.8.3: **122 files, 0 syntax diagnostics** (the `.d.ts` declaration file is excluded from transpileModule because it is declaration-only). Lockfile-only dependency graph validation lists all 26 direct dependencies at their locked versions. These checks do not substitute for installed-package typecheck/lint/build or Express/Vite runtime tests.

## Atomic project-update follow-up — 2026-12-02

- [x] Replaced sequential, failure-swallowing generated-file writes with a single `/api/fs/write-files` transaction backed by the existing rollback-capable writer. The UI only updates its in-memory project tree after the server confirms a complete transaction and exact file count.
- [x] Empty/malformed HTTP-200 source-validation responses can no longer pass as successful validation or repair; explicit `ok: true` is required.
- [x] Regression: 264 dependency-independent tests passed; TypeScript/TSX syntax scan 123 files / 0 diagnostics; lockfile-only dependency graph validation passed.
- [ ] Express route runtime integration and browser interruption/rollback behavior remain unverified until dependencies are installed and the app is exercised end-to-end.

## Preview verification false-green correction — 2026-12-02

- [x] Preview diagnostics after a successful file write now require a valid response shape and explicitly report HTTP, protocol, or network failures as “preview verification incomplete”; malformed/empty success payloads can no longer silently imply a healthy preview.
- [x] Diagnostic cancellation propagates instead of being swallowed. A reported failed health check with no detailed error becomes an explicit blocking issue.
- [x] Latest available regression: **265 passed, 0 failed**; syntax transpilation **123 files / 0 errors**; lockfile dependency graph check passed.
- [ ] Browser and Express runtime verification is still required to validate the full transaction → diagnostic → preview experience.

## Transactional preview staging — follow-up

- [x] Fixed the batch-write/live-preview gap: successful multi-file transactions now refresh matching active preview staging copies using guarded paths and atomic temporary-file replacement.
- [x] Added separate `previewWarnings` to the API response and surfaced them in Chat so stale previews are not silently presented as refreshed.
- [x] Regression: **266 passed, 0 failed** across the available dependency-independent suite.
- [ ] Full Express/Vite runtime and browser hot-reload test still required after dependencies become available.


## GitHub dependency workflow efficiency correction — 2026-12-02

- [x] Found that the initial GitHub Actions workflow performed two online dependency installs: one direct `npm ci`, then another inside the cache-export script. Removed the duplicate network download.
- [x] Workflow now runs automatically on `push` (and retains `workflow_dispatch`), uses the single online cache-preparation install, runs a second install explicitly in `--offline` mode from the generated cache, then executes `npm run verify:full`.
- [x] Cache artifact uploads even when offline install or project verification fails (if cache preparation succeeded); a final step still fails the workflow so artifact creation cannot be mistaken for a green build.
- [x] Updated README and structural regression tests to enforce push triggering, offline install, artifact retention, and no duplicate direct online install.
- [x] Available regression: **268 passed, 0 failed**; lockfile-only dependency graph check passed for all 26 direct dependencies; workflow YAML parsed.
- [ ] Current execution environment still cannot resolve `registry.npmjs.org` (`EAI_AGAIN`), has no npm package cache, and has no GitHub repository/runner credentials. The GitHub workflow must execute on the user's repository before real npm tarballs can be acquired here. Full dependency-backed verification remains open.


## Registry connectivity / dependency acquisition — latest audit 2026-12-02

- [x] Added sequential registry fallback to the Windows dependency-cache exporter: npmjs, npmmirror, Huawei Cloud npm mirror, Tencent npm mirror.
- [x] Lockfile tarball URLs are redirected with npm `--replace-registry-host=always`; lockfile itself is not rewritten, and npm verifies downloads against pinned integrity hashes.
- [x] Each failed attempt removes partial `node_modules` but retains npm cache data so a later registry can complete the cache.
- [x] Static regression coverage: 11 bootstrap tests passed; broad dependency-independent suite 269 passed, 0 failed.
- [ ] All four registry hosts fail DNS resolution from this execution container. This is an environment-level network/DNS restriction; code changes cannot manufacture the missing package bytes. Need an actual reachable network runner (GitHub Actions or connected machine) to obtain and validate packages.
- [ ] PowerShell execution, real offline `npm ci`, full `npm run verify:full`, and remaining Windows/browser/live-provider/hardware release checks remain unverified.

### Dependency cache replay registry identity (r14)
- Fixed the mismatch where cache creation could use a fallback mirror but offline replay used the default npm registry URL. The offline installer and GitHub workflow now read the validated manifest and replay against the same registry identity with `replace-registry-host=always`.
- Still requires execution on a reachable Windows/GitHub runner to prove npm cache replay end-to-end.


### Dependency cache replay registry identity (r14)
- Fixed the mismatch where cache creation could use a fallback mirror but offline replay used the default npm registry URL. The offline installer and GitHub workflow now read the validated manifest and replay against the same registry identity with `replace-registry-host=always`.
- Still requires execution on a reachable Windows/GitHub runner to prove npm cache replay end-to-end.

## r15 follow-up — offline installer/cache hardening (2026-12-02)

- [x] Fixed a real argument-order defect in `Install-Dependencies.ps1`: the npm registry argument is now appended only after the cache manifest has overridden the default registry. Previously, PowerShell had already expanded the default registry into the argument array, so changing the variable did not change the actual npm argument.
- [x] Cache verification now rejects an empty `_cacache` and rejects registry URLs containing credentials, query strings, or fragments.
- [x] Regression result: **272 passed, 0 failed** across the available dependency-independent suite (Node 22 native TypeScript stripping plus the `.mjs` tests); **14/14** focused dependency-bootstrap/cache tests passed.
- [ ] The PowerShell script itself is still not executed in this Linux runtime. This source-order regression test does not replace a real Windows run. The cache workflow still needs to run on an internet-connected Windows/GitHub runner, and the full `npm run verify:full` release gate remains outstanding.


## r16 verification gate
- Hardened `Prepare-Offline-Dependencies.ps1` against destructive cache paths, symlink/junction traversal, registry URL credential leakage, and accidental overwrite of protected project metadata.
- Added source-level regression tests. These do not substitute for executing the PowerShell script on Windows.

## r17 release-content correction — 2026-12-02

- [x] Restored `.env.example`, which was absent from the r16 archive despite README references and two release tests requiring it.
- [x] The template contains blank credential values for session/local engines and optional hosted providers; it does not contain live secrets.
- [x] Confirmed the prior two regression failures are now fixed: **275 passed, 0 failed** across the available dependency-independent suite.
- [ ] Dependency-backed verification remains unexecuted until real packages are installed; do not interpret the 275 tests as a full build.

## r18 source-archive packaging correction — 2026-12-02

- [x] Fixed the missing hidden environment template in source ZIPs by adding a dedicated Windows packager that explicitly includes `.env.example` and excludes real `.env*` credentials, dependency/cache/build folders, and reparse-point files.
- [x] Added `npm run package:source` and regression coverage for the packager's inclusion/exclusion rules.
- [x] Latest available suite: **276 passed, 0 failed**; TypeScript/TSX syntax transpilation **124 files, 0 errors**; lockfile-only dependency resolution passed.
- [ ] The packager is source-reviewed and statically tested but not executed in Windows PowerShell in this container. Full dependency-backed checks remain blocked by unavailable package installation.

## r20 — Offline cache completeness gate

- [x] Cache verification no longer accepts an arbitrary non-empty `_cacache` directory as sufficient. It checks that every lockfile package with a resolved tarball URL and integrity hash has the corresponding npm content-addressed blob present.
- [x] The cache-preparation script runs this verification after manifest creation and before archive generation. A partial cache now fails early instead of generating a misleading portable bundle.
- [x] Focused script tests: 20/20 passed; broad available dependency-independent regression: 278/278 passed; syntax transpilation: 122 files / 0 diagnostics; all 26 direct dependencies resolve in the lockfile-only graph.
- [ ] This proves cache-content presence only; it does not replace npm's own integrity validation, a real offline `npm ci`, or `npm run verify:full` on Windows. No actual npm tarballs are available in this network-restricted environment.

## r21 — Cache blob authenticity hardening

- [x] Offline cache validation now hashes each cached tarball's actual bytes and compares them with the lockfile SRI digest; merely placing arbitrary bytes at the expected cacache path no longer passes.
- [x] Rejects malformed/unsupported integrity metadata and resolved lockfile entries with no integrity hash; correctly exempts npm lockfile v3 `inBundle` nested packages.
- [x] Added corruption/malformed-integrity regression cases. Current available broad suite: **281 passed, 0 failed**; focused script suite: **23 passed, 0 failed**.
- [ ] This is still not a real offline install. The 364 registry tarballs are not present in this environment; actual Windows cache generation and `npm ci --offline` must still be run in a network-enabled environment before the dependency blocker can be called fixed.


## r22 — npm offline request-index verification

- [x] Cache verifier now checks both lockfile-integrity-matching tarball bytes and npm's corresponding `_cacache/index-v5` request-cache entry. It validates cacache's index record checksum and confirms the entry integrity matches the strongest lockfile SRI algorithm.
- [x] Regression cases reject missing request-index entries and mismatched index digests. Verified the index layout/record semantics using npm's bundled `cacache.put` against a real temporary cache fixture.
- [x] Latest available broad dependency-independent suite: **283/283 passed**; focused scripts suite: **25/25 passed**; 124 TypeScript/TSX files syntax-checked with zero syntax diagnostics; lockfile-only dependency graph check passed.
- [ ] This still does not create the missing package tarballs or constitute a real offline `npm ci`. Windows PowerShell, full `npm run verify:full`, Express/Vite runtime integration, browser E2E, live providers, and hardware checks remain release gates.

## r23 — Platform-aware offline cache correction

- [x] Fixed the r22 cache verifier so a Windows x64 cache is not incorrectly required to contain Linux, macOS, Android, and other incompatible optional native packages. The cache manifest records OS/CPU, verification filters incompatible lockfile entries, and cross-platform cache replay is explicitly rejected.
- [x] Missing non-bundled/non-link package resolution metadata is now a hard verification error rather than silently skipped.
- [x] Regression tests cover platform filtering, cache platform mismatch, npm-style negated constraints, and missing resolved URLs. Broad available suite: 287/287 passed; script tests: 29/29 passed.
- [ ] Actual Windows cache generation and `npm ci --offline` have not yet run. Full dependency-backed typecheck/lint/build and Express/Vite integration tests remain open until authentic packages are installed.

## r24 — Actual npm offline replay regression added — 2026-12-02

- [x] Added a true npm integration test using a temporary local registry and an actual packed tarball. It runs npm online install to populate a real `_cacache`, validates the real cache with TagAI's verifier, stops the registry, then successfully executes `npm ci --offline --replace-registry-host=always` and verifies the dependency was restored. This closes the previous gap where offline replay had only been source-inspected and fixture-tested.
- [x] Available regression: **288 passed, 0 failed**; focused script tests **30/30 passed**; TypeScript syntax transpilation **124 files / 0 errors**; lockfile-only dependency graph check passed.
- [ ] This is an end-to-end test of the cache/replay mechanism with a synthetic local package, not an installation of TagAI's real 370-package graph. The current runtime still cannot reach public npm registries, so authentic project package tarballs are not available. Windows PowerShell execution, actual TagAI `npm ci`, semantic `tsc --noEmit`, ESLint, full test suite with installed dependencies, Vite production build, Express/Vite integration, browser E2E, provider live tests, and Windows/Legion checks remain unverified.

## r25 — expanded dependency-independent regression coverage — 2026-12-02

- [x] Fixed three test modules that imported sibling TypeScript files without `.ts` extensions. Node 22's native TypeScript runner could not resolve those extensionless imports; the imports now use explicit `.ts` extensions, which are supported by the project's `allowImportingTsExtensions` configuration and the existing `tsx` test runner.
- [x] Added `npm run test:core` (`scripts/run-core-tests.mjs`) so a clean source checkout can execute every dependency-independent TypeScript suite and all Node script suites using Node 22's built-in TypeScript stripping. The runner explicitly identifies the two suites it excludes because they require installed Express/Vite; it does not mislabel this as full verification.
- [x] `npm run test:core`: **314 passed, 0 failed**. This includes the real temporary-registry npm offline replay test.
- [x] `npm ls --package-lock-only --all --depth=0`: passed; all 26 direct dependencies are represented in the lockfile. Package manifest and lockfile root dependency sections match; 370 locked package entries.
- [x] TypeScript parser syntax check: **125 files, 0 parse errors**.
- [ ] Tried full `npm ci --include=dev --no-audit --no-fund`; it timed out while fetching a real locked tarball and npm logged `EAI_AGAIN` for `registry.npmjs.org`. The partial `node_modules` directory was removed. Consequently Express/Vite/tsx are still not installed, and semantic `tsc --noEmit`, ESLint, `npm test`, Vite build, HTTP integration, and preview smoke tests cannot yet pass in this runtime. The actual Windows PowerShell workflow is also not executed here.
- [x] Found and corrected a workflow coverage gap: the Windows GitHub Actions job previously invoked raw `npm ci --offline`, which bypassed `scripts/Install-Dependencies.ps1`. It now executes the exact Windows installer users are instructed to run, then invokes `npm run verify:full`; it captures and uploads a PowerShell transcript so failures are actionable rather than opaque.
- [x] Updated workflow regression tests to require the actual installer invocation, full verification command, and diagnostic transcript upload. Workflow YAML parses successfully and the complete core suite remains **314/314 passed**.
- [ ] The workflow is configured to execute on push or manual dispatch, but it has not been triggered because this workspace has no authenticated access to the user's GitHub repository. Actual Windows results must come from that runner; no claim is made that the PowerShell installer has already passed.

## r27 — Fallback registry replay coverage — 2026-12-02

- [x] Extended the actual npm local-registry E2E to exercise the real fallback-mirror scenario: cache populated using a mirror URL, lockfile points to `registry.npmjs.org`, mirror is stopped, and offline `npm ci --replace-registry-host=always` restores the package. Passed on Node 22.16.0 / npm 10.9.2.
- [x] `npm run test:core`: **314 passed, 0 failed**; TypeScript compiler-API syntax parse: **124 files, 0 parse diagnostics**.
- [ ] Full dependency-backed verification remains blocked in this runtime. Confirmed `npm run typecheck` fails because `vite/client` is not installed; DNS resolution for `registry.npmjs.org` fails and npm cache is empty. Full `npm ci`, semantic typecheck, ESLint, `tsx` full test suite, Vite production build, Windows PowerShell execution, Express/Vite integration, browser E2E, provider live tests, and Legion/3B checks have not passed and remain release gates.


## r28 — Windows dependency recovery diagnostics — 2026-12-02

- [x] Fixed a CI observability gap: if dependency/cache preparation failed, the Windows job previously stopped before creating `verification.log`; the transcript upload then had no useful preparation log.
- [x] Preparation now has its own step outcome and transcript. The offline installer/full verification stage runs only after successful cache preparation. The final gate fails if either stage fails, while artifact upload still runs and preserves the diagnostic transcript.
- [x] Added regression coverage for preparation transcript creation, append behavior, stage gating, unconditional artifact preservation, and final failure conditions.
- [x] `node scripts/run-core-tests.mjs`: **315 passed, 0 failed**, including a second run from the extracted release ZIP. Focused GitHub workflow tests: **5 passed, 0 failed**.
- [x] Extracted ZIP integrity passed; `.env.example` is present, real `.env*` secrets are absent, and no `node_modules` entries are packaged. TypeScript/TSX syntax scan: **124 files, 0 diagnostics**. Workflow YAML parsed successfully.
- [ ] This is a workflow/source-level fix only. It has not yet executed on GitHub Actions or Windows. Full dependency-backed tests/typecheck/lint/build and Windows, browser, live-provider, and Legion hardware checks remain open.

## Project repair routing and validator-output integrity — 2026-12-02
- [x] Corrected FreeLLM project-repair retries to use the configured FreeLLM gateway adapter, including normalized SSE response parsing.
- [x] Repair prompt now carries bounded existing-project source context; standard server repair calls carry project-mode metadata.
- [x] Validator-approved `repairedFiles` are now the exact code set used for writes. Incomplete, duplicate, malformed, or extra returned paths fail closed; original unguarded code is not silently substituted.
- [x] Abort during repair propagates to the outer cancellation/rollback handling.
- [x] Focused repair contract and helper tests added. Available core regression: **319 passed, 0 failed**.
- [ ] Live FreeLLM gateway repair, provider throttling/failure, Express HTTP, browser flow, and full dependency-backed checks still require configured gateways and installed project dependencies.

## r30 — Source-validation batch integrity — 2026-12-02
- [x] Fixed an application-level gap in `/api/fs/validate-source`: malformed entries were previously skipped inside the validation loop, allowing the route to produce a partial result set. The endpoint now validates the entire batch before inspecting any file and refuses empty or oversized batches, malformed entries, absolute paths, traversal segments, ambiguous path segments, and case-insensitive duplicate paths.
- [x] Extracted the batch validator into a dependency-independent utility so the real path normalization and rejection behavior can be exercised directly, rather than relying only on source-text assertions.
- [x] Added tests for valid multi-file batches, empty/oversized batches, malformed records, POSIX/Windows absolute paths, traversal, duplicate paths, and the server's complete-result-count gate.
- [x] `node scripts/run-core-tests.mjs`: **325 passed, 0 failed**. TypeScript compiler-API syntax parse: **128 files, 0 parse diagnostics**.
- [ ] Full dependency-backed typecheck/lint/build, Express HTTP integration, browser E2E, live provider repair, and Windows/Legion verification remain unexecuted. This closes the batch-integrity defect only; it does not close the broader release blockers.


## Dependency recovery automation — r37 (2026-12-03)

- [x] Added automatic npm registry fallback across four registries while preserving lockfile integrity, allowing five minutes per full install attempt, and removing incomplete installs.
- [x] Main GitHub CI now checks Ubuntu and Windows and runs the full `verify:full` gate on push, pull request, or manual dispatch.
- [x] Added regression coverage for fallback, timeouts, invalid registry URLs, and cleanup.
- [x] Latest dependency-independent regression: **363 passed, 0 failed**; TypeScript/TSX syntax transpilation: **129 files, zero syntax diagnostics**.
- [ ] Full semantic typecheck/lint/test/build remains unverified because npm registry requests timed out locally and this extracted source has no configured Git remote to launch GitHub Actions. No partial `node_modules` was retained.
