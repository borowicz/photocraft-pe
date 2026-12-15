# Privacy and telemetry

This page records a source-based review of PhotoCraft's privacy-relevant data flows. It complements the [threat model](threat-model.md) and [security overview](overview.md); it does not replace a review of a particular release artifact or deployment.

## Scope and confidence

Reviewed against the PhotoCraft `dev` snapshot `a7b65b292798226ec59f973d15d0267ac90482d4` (14 December 2026), including its pinned `storytold/craft-libs` revision `a7dccb62a08887643d84b1e85b37834d6ffc2de0`. The review covered the application logger and crash hook, Nightly session marker, update-check integration and HTTP client, Cargo lockfile, macOS entitlements, and the documented automation transports.

This is a static source review. It did not execute a release build, inspect a shipped binary, run a dependency-advisory database audit, or capture runtime network traffic. Statements such as “no analytics SDK found” are limited to the inspected source and lockfile; they are not proof that every downstream package or distributor build is telemetry-free.

## Findings at a glance

| Area | Finding |
|---|---|
| Product analytics / telemetry | No analytics SDK, event collector, or telemetry endpoint was identified in the inspected application source or `Cargo.lock`. |
| Crash reporting | No automatic crash-report upload was identified. The panic hook writes diagnostics to the local logger and invokes Rust's default hook. |
| Update checks | Outbound requests are made for update discovery and downloads. Automatic checks are enabled by default and can be disabled in Preferences. |
| Identifiers | The update HTTP client documents its User-Agent as the application name and version only; no device, account, or user identifier is added by that client. |
| Local diagnostics | Rotating log files are stored locally. Records can include local paths and panic details. This branch restricts Unix log files to owner-only permissions. |
| Nightly health marker | A small local record tracks channel, version and commit to detect an unclean prior exit. The code explicitly treats it as local session state, not telemetry. |
| macOS sandbox | Hardened Runtime is configured, but App Sandbox is not enabled. The packaging comment says this is intentional because the app opens files by path, command line and drag-and-drop. |
| Automation | TCP control is loopback-only and authenticated with a 256-bit token, but authentication is not a per-client/per-tool authorization model. Do not expose the unencrypted control protocol over a network. |
| Supply chain | A lockfile and checksum/signing paths exist. No `cargo-audit` / `cargo-deny` CI job or release SBOM generation was confirmed in the inspected tree. |

## Network activity

### Update discovery and downloads

The desktop UI creates an updater through `crates/ui-egui/src/updates_ui.rs`. At startup it calls `check_at_start()` when `prefs.general.automatically_check_updates` is enabled. The setting's default in `crates/engine-core/src/prefs.rs` is `true`; it can be turned off in Preferences. The application also exposes an explicit “Check for Updates” action.

The pinned updater implementation in `storytold/craft-libs` reads the signed release catalogue from:

- `https://getartcraft.com/launcher-catalog.toml`
- `https://getartcraft.com/launcher-catalog.toml.sig`

It can fall back to GitHub release metadata and uses GitHub release asset URLs for downloads. The catalogue is verified against a compiled Ed25519 public key. In normal builds, the HTTP client uses the operating-system / environment proxy configuration and enforces HTTPS for remote endpoints; a redirect to plain HTTP for a remote download is rejected. The shared updater has a developer-only `local-mirror` feature that relaxes HTTPS for testing mirrors and must not be enabled in distributed builds. Loopback HTTP is reserved for an explicitly configured local mirror.

The update HTTP client documents its User-Agent as `PhotoCraft/<version>`, without a user-specific value. No device ID, account ID, document name, document path, or editing event is attached by the inspected update client. Nevertheless, contacting a remote service necessarily reveals ordinary connection metadata such as the source IP address, request time, requested endpoint and User-Agent to that service. The application's source cannot establish the remote provider's retention policy.

An update check is network activity, but it is not evidence of product analytics. No separate analytics/event pipeline was found in the reviewed application source or lockfile.

### Font store and native font UI

The native dependency graph contains `craft-font-store` and `ureq`, transitively through `craft-font-manager`. This matters when reading `Cargo.lock`: the presence of an HTTP client in the lockfile does not by itself prove that PhotoCraft makes font requests.

At the pinned Craft revision, the font store defaults to `Network::Off`. Its documentation says it makes no requests at startup; network access is limited to explicit index fetches and font/language-pack installs after the user enables downloads. An agent-side store cannot enable network access on its own. If activated, its built-in font index and files can be fetched from jsDelivr and raw GitHub; user-added sources and an optional preview service can introduce other user-selected HTTPS hosts.

In PhotoCraft's native UI, the inspected code uses the font picker and scans locally installed fonts. The source review did not find construction of `SuiteStore::for_user`, calls to `allow_downloads` or `fetch_indexes`, or use of the framework's `FontsPanel`. Therefore the dependency is present, but a native font-download request path was **not confirmed** in the application source. Runtime instrumentation would be required to rule out all indirect calls conclusively.

### Browser build: host-served fonts

The browser build has a separate, explicit font-loading path in `apps/photocraft-web/src/web.rs`. It reads `fonts/manifest.txt` from the web host and fetches font files only when needed: script fallback fonts may be requested for the browser's language, while other families are fetched when text layout or the font picker asks for them.

The fetcher uses relative paths and `RequestMode::SameOrigin`; the manifest parser rejects absolute URLs and path traversal. When the manifest supplies a valid SHA-256, it is passed as Subresource Integrity. These requests go to the PhotoCraft web page's own origin, not to an independently configured third-party font API. The web host will still see ordinary browser request metadata and the requested font paths.

### Other network paths

The TCP control service binds to loopback; MCP normally uses stdio and can optionally bridge to that local control listener. These are local automation transports, not a cloud service. The reviewed implementation does not require an account or a PhotoCraft-hosted backend for document editing. A user-configured proxy or local mirror can change the network route for update operations.

## Local diagnostics and crash behavior

The desktop logger writes to standard error and to the local settings directory:

`<settings dir>/logs/photocraft.log`

It keeps two rotated logs and caps each log at 16 MiB. The default filter records PhotoCraft informational messages and warnings from other crates. The `RUST_LOG` environment variable can make logging more verbose.

The logger records timestamps, severity, thread, logging target and message. Application messages include startup details such as settings-directory path and GPU initialization status. The crash hook records panic information and location. Consequently, logs can contain local paths and diagnostic context. They are useful for support, but should be treated as potentially sensitive and reviewed/redacted before sharing.

No automatic log upload or crash-dump submission was identified in the inspected code. A user can still choose to attach logs to a support request; that is a user-initiated disclosure.

**Hardening in this branch:** newly created Unix log files are created with mode `0600`; managed legacy log files are tightened to `0600` before rotation. The legacy-file path is opened without following a final-component symlink. Non-Unix permission behavior is unchanged and remains governed by the platform's ACL / file-permission model.

## Nightly session state

`apps/photocraft/src/nightly_session.rs` stores a small `nightly-session.json` record in the Nightly profile. It contains a schema version, channel marker, application version and optional source commit. A lock identifies the process owning the record. A controlled exit removes the record; an interrupted run leaves it for the next launch to detect.

The implementation comments explicitly describe this as local session health state, not telemetry or a Launcher protocol. It does not record document names, paths, or diagnostic payloads, and this code path does not send the record over the network.

## macOS confinement

`packaging/macos/entitlements.plist` is deliberately empty. The packaging comment says that the app is not sandboxed because it opens files by path, from the command line and through drag-and-drop. Hardened Runtime and App Sandbox are separate controls: hardened-runtime signing does not mean that App Sandbox file-system confinement is active.

This is a material security boundary, not a cosmetic setting. Enabling App Sandbox requires a separate design for user-selected file access, security-scoped bookmarks, command-line behavior, drag-and-drop, helper processes, updates and automation. It should not be “fixed” by adding an entitlement without verifying all of those flows.

## Automation boundary

The documented control server binds to `127.0.0.1` and requires a 256-bit bearer token before method dispatch. Request, reply, connection and batch limits are enforced. Remote filesystem methods use separate read and write directory capabilities.

The current design still lacks general per-client or per-tool capabilities, client identity, a structured security audit stream, aggregate document/session-memory limits and command-duration/cancellation budgets. A valid token therefore grants access to the exposed control surface, subject to the existing command and filesystem policies. Keep AI agents on stdio where possible, grant the narrowest read/write roots, keep the listener on loopback, and do not tunnel or proxy the unencrypted loopback protocol to another host.

See [Automation security](automation-security.md) for the detailed controls and limitations.

## Supply-chain posture

The workspace commits `Cargo.lock`, pins its shared Craft framework dependencies to one Git revision, and has normal build, test and clippy CI. Release documentation describes SHA-256 checksums and conditional platform signing/notarization. The current tree did not show a `cargo-audit` or `cargo-deny` CI job/configuration, and no SBOM generation was confirmed.

These are coverage gaps, not evidence that a known vulnerable dependency is present. A follow-up should introduce advisory and license-policy checks, then generate a machine-readable SBOM and provenance for each release. CI policy changes should be handled separately from this focused privacy/log-permission change.

## Recommended follow-up priorities

1. Keep the update-check preference visible and documented; explain clearly that disabling automatic checks does not disable a manual check or user-initiated update download.
2. Consider a separate App Sandbox feasibility/design project, with explicit tests for Open With, drag-and-drop, CLI, automation and update installation before changing entitlements.
3. Add dependency advisory and license-policy checks, and generate release SBOMs/provenance in a dedicated CI/release change.
4. Design capability-scoped automation sessions, explicit request/session budgets and redacted audit events before expanding the control surface.
5. Periodically review log fields to avoid adding secrets, document content, or unnecessary personal data. Keep logs local and owner-readable only where the platform supports it.
