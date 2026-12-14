# PhotoCraft security, privacy and telemetry audit

**Audit date:** 2026-12-14  
**Audited ref:** `dev`  
**Audited commit:** `a7b65b292798226ec59f973d15d0267ac90482d4`  
**Scope:** source-level review of the desktop application, automation and MCP boundary, filesystem authority, plugin runtime, macOS packaging, logging, dependencies and CI configuration.

This is a source review, not a penetration test or a packet-capture exercise. Findings below distinguish implemented controls from claims that still require dynamic verification.

## Executive summary

PhotoCraft has several meaningful security controls: hostile-format parsing limits, a pure-Rust WebAssembly plugin runtime without host imports, a token-authenticated loopback control transport, rooted filesystem capabilities for remote automation, a lockfile, release checksums and platform signing paths.

The most important remaining risks are in the automation authority model and resource accounting. Authentication currently identifies possession of a bearer token, not the client or the specific operations it is allowed to perform. The project documentation also explicitly records missing JSON-depth, aggregate session-memory, command-duration, audit and general method-capability controls.

The macOS package is hardened-runtime signed with an intentionally empty entitlement set, but the application is explicitly **not App Sandbox**. This is a material distinction: hardened runtime is not filesystem sandboxing.

No evidence of a first-party analytics SDK (such as Sentry, PostHog, Amplitude, Segment or Plausible) was found in the source-level searches performed for this audit. This does **not** prove the absence of all telemetry or outbound data flows. Dependency behavior and runtime network activity require further verification.

## Findings

### F-01 — Automation authorization is coarse-grained
**Severity: High**  
**Status: Confirmed by repository security documentation**

The TCP control transport requires a 256-bit bearer token before method dispatch. The token is generated using the OS CSPRNG, stored with restrictive Unix permissions, and compared without an early exit on mismatching bytes.

However, the security policy states that authentication does not provide per-client or per-tool capabilities. An authenticated client receives the exposed control surface. The threat model also identifies malicious or over-privileged MCP clients and automation agents as threats.

**Impact:** a stolen or over-exposed token grants broad authority within the control methods made available by the application.

**Recommended remediation:**
- Add explicit capability scopes, independently granted for read, write, export, UI control, and other sensitive methods.
- Default new automation clients to read-only.
- Require explicit user opt-in for write/export and other high-impact scopes.
- Bind grants to a client identity where feasible; make revocation and token rotation visible.
- Add negative tests proving disallowed methods cannot be invoked with a valid but insufficiently scoped token.

### F-02 — Resource exhaustion controls are incomplete
**Severity: High**  
**Status: Confirmed by repository security documentation**

The current security overview records request-line, reply, connection, batch and preview limits. It also explicitly lists JSON-depth, aggregate session-memory, command-duration and cancellation controls as missing.

**Impact:** authenticated or local callers may still trigger excessive parsing, retained state or long-running commands within the limits that currently exist.

**Recommended remediation:**
- Apply a bounded JSON nesting/depth policy before dispatch.
- Account memory and work across the whole session, not only individual requests.
- Enforce command deadlines and cancellation through the engine and transport.
- Add adversarial tests for deeply nested JSON, repeated expensive commands and multi-request accumulation.
- Align screenshot admission budgets with the smaller reply budget.

### F-03 — macOS app is not App Sandbox
**Severity: Medium**  
**Status: Confirmed by packaging configuration**

`packaging/macos/entitlements.plist` is intentionally empty and comments that PhotoCraft is not sandboxed because it opens files by path, from the command line and drag-and-drop.

**Impact:** the app runs with the filesystem authority of the user account. Hardened Runtime and code signing do not isolate file access.

**Recommended remediation:**
- Keep the non-sandboxed status explicit in product privacy/security documentation.
- Evaluate App Sandbox compatibility separately; do not enable it without migrating file access to security-scoped bookmarks and validating CLI, drag-and-drop, external-editor and automation workflows.
- Do not claim that the current build is sandboxed.

### F-04 — Filesystem bundle race and hardlink limitations
**Severity: Medium**  
**Status: Confirmed by repository security documentation**

Remote automation uses separate read/write directory capabilities and rejects traversal and link escapes. The documented limitations include directory `.pcraft` bundle link-replacement/TOCTOU analysis and hardlinks already present inside a granted root.

**Impact:** path-based assumptions may not hold across multi-file operations or adversarial changes to directory entries.

**Recommended remediation:**
- Keep bundle operations handle-relative and avoid check-then-open sequences.
- Validate every entry at the point of use; define symlink and hardlink policy.
- Add race-oriented tests on supported operating systems.
- Document that a root grant authorizes the whole configured workspace, not a single document.

### F-05 — Local logs and crash diagnostics can disclose private context
**Severity: Medium**  
**Status: Confirmed local diagnostics; exact sensitive-field coverage requires call-site review**

The desktop logger writes to a persistent local log directory and retains previous logs. Crash diagnostics record panic information. Startup dialogs can include the log path, renderer, version and error text. The security policy itself instructs users to remove credentials, personal paths and private document content from logs before reporting.

No automatic log upload was confirmed in the reviewed source.

**Impact:** logs attached to bug reports may disclose usernames, filesystem layout, document names, metadata or other contextual information.

**Recommended remediation:**
- Establish a logging policy: never log image/document content, credentials, bearer tokens or full automation payloads.
- Redact home-directory prefixes and sensitive path components in support bundles.
- Make diagnostic export an explicit user action with a preview.
- Keep diagnostic upload disabled unless a future opt-in flow is explicitly designed.
- Add regression tests for redaction of tokens and private paths.

### F-06 — No dependency advisory/license gate or SBOM evidence
**Severity: Medium**  
**Status: Confirmed by repository security overview**

The security overview reports no `cargo-audit` or `cargo-deny` job/configuration confirmed in the current tree and no release SBOM generation confirmed.

**Impact:** known vulnerable crates, license-policy drift and transitive supply-chain exposure may be harder to identify at release time.

**Recommended remediation:**
- Add a scheduled and PR-triggered advisory scan using a pinned tool version.
- Introduce an explicit license policy after reviewing current dependency inventory.
- Generate a CycloneDX or SPDX SBOM for each release artifact and publish it alongside checksums.
- Avoid making a CI gate depend on an unpinned action or mutable third-party script.

### F-07 — Telemetry status is not yet verified end-to-end
**Severity: Informational / verification gap**  
**Status: No first-party analytics SDK found in targeted source searches**

Targeted searches did not find direct references to common analytics providers or obvious crash-reporting upload integrations. The application has background release checks and external integrations that must be treated as distinct outbound network flows.

**Required verification:**
- Inventory all network-capable dependencies and their call sites.
- Capture outbound DNS/TLS traffic from a clean release build on first launch, idle, update check, import/export, plugin install and automation start.
- Classify each endpoint by purpose and data sent.
- Verify that no document bytes, thumbnails, EXIF/IPTC/XMP metadata, filenames, local paths, stable machine identifiers or usage events are transmitted unexpectedly.
- Verify update checks do not silently become analytics.

Do not publish a categorical "zero network traffic" or "no telemetry of any kind" claim until this is completed.

## Positive controls observed

- WebAssembly plugins run in a pure-Rust interpreter with no host imports: no WASI, filesystem, network, clock or randomness. Fuel, memory and recursion limits are enforced.
- Automation uses a 256-bit OS-CSPRNG bearer token and restrictive token-file permissions on Unix.
- Remote automation filesystem access uses separate read and write directory capabilities and fails closed for engine operations not migrated to capability-based I/O.
- The security policy treats user files, metadata, paths, JSON, MCP requests and command parameters as untrusted.
- Parser and decompression limits, regression tests and fuzz targets exist for multiple complex formats.
- The workspace forbids unsafe Rust code.
- Release checksums and platform signing/notarization paths are present when signing secrets are configured.

## Prioritized remediation plan

### P0 — Before broad automation use
1. Capability-scoped MCP/control sessions, read-only by default.
2. JSON-depth and aggregate resource budgets.
3. Command deadlines/cancellation.
4. Tests for token leakage and authorization boundaries.

### P1 — Before public privacy/security claims
1. Dynamic outbound network capture on release builds.
2. Review all log call sites and implement secret/path redaction.
3. Publish a precise macOS sandbox statement.
4. Audit update-check and external-service payloads.

### P2 — Supply chain and filesystem hardening
1. Directory-bundle TOCTOU and link-race tests.
2. Dependency advisory/license checks.
3. Release SBOM generation and artifact association.

## Verification record

| Check | Result |
|---|---|
| Repository access | Read/write/admin permissions reported by GitHub connector |
| Audited branch | `dev` |
| Audited commit | `a7b65b292798226ec59f973d15d0267ac90482d4` |
| First-party analytics SDK search | No direct matches in targeted searches |
| Local logging | Confirmed |
| Automatic crash upload | Not confirmed |
| macOS App Sandbox | Not enabled |
| Wasm plugin host isolation | Confirmed from source documentation |
| Automation token authentication | Confirmed from source documentation and implementation |
| Dynamic network capture | Not performed |
| Local builds/tests | Not performed in this review environment |
| Full dependency advisory scan | Not performed |

## Scope and limitations

This review used repository source and documentation on `dev`. It did not execute the application, run a local build, perform dynamic instrumentation, fuzz the current release artifact, inspect every call site in the entire workspace, or independently audit every transitive dependency. Findings are therefore source-backed observations and prioritized follow-up work, not a formal certification.
