# Supply-chain controls

This page records the dependency and software-inventory controls run by this repository. It distinguishes checks performed in this repository from controls delegated to the shared release workflow.

## CI controls

The `Supply Chain` workflow runs on pull requests targeting `main` or `dev`, pushes to `main`, `dev` or `security/**` branches, on a weekly schedule, and by manual dispatch.

### RustSec advisory audit

CI installs `cargo-audit 0.23.0` and audits the committed `Cargo.lock` against the RustSec Advisory Database. The command operates on the lockfile rather than resolving a new dependency set.

This detects published Rust crate advisories represented in the lockfile. It does not scan shipped binaries, operating-system packages, system libraries loaded dynamically at runtime, or vulnerabilities that have not yet been published to the advisory database.

### Dependency source policy

CI installs `cargo-deny 0.22.3` and runs `cargo-deny check bans sources` using the root `deny.toml`.

- Registry dependencies are restricted to the default crates.io registry; unknown registries are denied.
- Git dependencies must declare an immutable `rev`.
- Git source repositories are restricted to the five reviewed `storytold` repositories listed in `deny.toml`.
- Duplicate crate versions and wildcard requirements are warnings during the initial baseline period, not hard failures.

The allowlist is intentionally based on the repositories currently present in `Cargo.lock`. A new Git source requires an explicit review and policy update. Pinning a Git dependency to a commit identifies the requested revision; it does not independently audit that repository's code.

### CycloneDX SBOM

CI generates CycloneDX 1.7 JSON inventories for both native application entry points:

- `photocraft` desktop application, including the official `heif` feature.
- `photocraft-cli`, including the official `heif` feature.

The generator includes target-specific dependencies across the configured target set. The resulting `photocraft-sbom` artifact contains:

- `photocraft.cdx.json`
- `photocraft-cli.cdx.json`

Artifacts are retained by GitHub Actions for 30 days. On pushes to `main`, a separate job downloads the generated files and creates GitHub Artifact Attestations for each SBOM.

**Attestation scope:** the current workflow attests the SBOM files, not the final PhotoCraft binaries or installers. The repository's release workflow delegates builds and packaging to `storytold/craft-common-actions`; binary provenance requires a coordinated change to that reusable workflow and is not claimed here.

### License inventory

CycloneDX output includes license metadata supplied by Cargo package metadata and upstream package manifests. This repository does not yet enforce a strict `cargo-deny` license allowlist. That gate should be added only after the actual inventory has been reviewed and exceptions documented; otherwise a guessed allowlist could either block legitimate dependencies or silently permit incompatible terms.

An SBOM license field is an inventory hint, not a legal determination. Bundled assets, vendored code, dynamically linked system libraries and downstream packaging changes may need separate review.

## Local commands

Run from the repository root with the pinned Rust toolchain:

```sh
cargo audit
cargo deny check bans sources

cargo cyclonedx --manifest-path apps/photocraft/Cargo.toml \
  --features heif --format json --describe crate --spec-version 1.7 --target all

cargo cyclonedx --manifest-path apps/photocraft-cli/Cargo.toml \
  --features heif --format json --describe crate --spec-version 1.7 --target all
```

The CycloneDX commands write a `<package>.cdx.json` file next to each `Cargo.toml` in the workspace. CI copies the `photocraft.cdx.json` and `photocraft-cli.cdx.json` files from their respective application directories into its artifact directory.

## Current limitations

1. Advisory coverage is limited to Rust dependencies and the state of the RustSec database at scan time.
2. License metadata is not yet a policy gate; review the generated inventory before establishing an allowlist.
3. Duplicate versions and wildcard dependency requirements are reported as warnings until the baseline is reviewed.
4. SBOMs describe Cargo's resolved dependency graph, not every system package or library included by an OS image or installer.
5. Current attestations cover SBOM files only. Final binary/installer provenance is a separate release-pipeline task.
