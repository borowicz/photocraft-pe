# Supply-chain controls

This page records the dependency and software-inventory controls run by this repository. It distinguishes checks performed in this repository from controls delegated to the shared release workflow.

## CI controls

The `Supply Chain` workflow runs on pull requests targeting `main` or `dev`, pushes to `main`, `dev` or `security/**` branches, on a weekly schedule, and by manual dispatch.

### RustSec advisory audit

CI installs `cargo-audit 0.23.0` and audits the committed `Cargo.lock` against the RustSec Advisory Database. The command operates on the lockfile rather than resolving a new dependency set.

This detects published Rust crate advisories represented in the lockfile. It does not scan shipped binaries, operating-system packages, system libraries loaded dynamically at runtime, or vulnerabilities that have not yet been published to the advisory database.

#### Remediated advisories (2026-12-15)

The initial scan reported five vulnerability records in three package names. The lockfile and the PDF test dependency were then refreshed:

| Package | Previous version | Updated version | Advisory |
|---|---:|---:|---|
| `lopdf` | 0.38.0 | 0.48.0 | [RUSTSEC-2026-0187](https://rustsec.org/advisories/RUSTSEC-2026-0187) |
| `serde_json` | 1.0.154 | 1.0.157 | [RUSTSEC-2026-0650](https://rustsec.org/advisories/RUSTSEC-2026-0650), [RUSTSEC-2026-0649](https://rustsec.org/advisories/RUSTSEC-2026-0649), [RUSTSEC-2026-0659](https://rustsec.org/advisories/RUSTSEC-2026-0659) |
| `url` | 2.5.8 | 2.5.9 | [RUSTSEC-2026-0592](https://rustsec.org/advisories/RUSTSEC-2026-0592) |

`lopdf` is used only as a development dependency by the PDF export tests in `photocraft-io`; it is not in the native application's runtime dependency path. Version 0.42.0 first supplied the required nesting-depth limit, but the newer `0.48.0` release was selected after CI exposed a compatibility bug in `0.42.0`: it preferred a font's `/Encoding` dictionary over an available `/ToUnicode` CMap, causing the PDF text-extraction tests to return empty strings. Version 0.48.0 prioritizes `/ToUnicode` and also retains the bounded parser/extraction protections. The other upgrades are in the resolved application dependency graph.

The same lock refresh moved `serde`, `serde_core` and `serde_derive` from 1.0.229 to 1.0.230, and removed the now-unused `rand 0.9`, `rand_chacha 0.9`, `rand_core 0.9`, `ppv-lite86`, `nom_locate` and `bytecount` packages. It did not suppress or allow-list the five vulnerability records.

The initial scan also reported maintenance and yanked-version warnings. Those are tracked separately from vulnerability findings: the lock refresh removes the yanked Serde 1.0.229 packages, but packages reported as unmaintained without a fixed release (including `chrono`, `proc-macro-error`, `ttf-parser` and the zbus name/variant family) still need a dependency-owner review. A warning is not evidence that an exploitable vulnerability exists.

The post-refresh `cargo-audit` run on the final PR head is the required confirmation that the five vulnerability records are gone; do not treat the lockfile diff alone as a passing scan.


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

### CI egress monitoring and telemetry

The current `dev` branch contains 19 StepSecurity Harden Runner invocations across five workflows:

| Workflow | Harden Runner invocations |
|---|---:|
| `.github/workflows/ci.yml` | 13 |
| `.github/workflows/packaging-lint.yml` | 3 |
| `.github/workflows/cache-prune.yml` | 1 |
| `.github/workflows/nightly-macos.yml` | 1 |
| `.github/workflows/perf-nightly.yml` | 1 |
| **Existing total** | **19** |

This PR adds three more invocations in `.github/workflows/supply-chain.yml`. If merged, the inventory becomes 22 invocations across six workflows. All inspected invocations use `egress-policy: audit`.

Audit mode observes outbound network activity; it does not enforce an outbound allowlist. Harden Runner's process monitor exposes network events correlated with workflow steps and file-write events. Its documented process view also exposes process names and arguments, and file-write paths. This makes the runner activity visible to StepSecurity and sends CI security telemetry to that third party. The events relate to CI jobs, checked-out source and build activity; they are not PhotoCraft end-user analytics or runtime telemetry.

The pinned action's `disable-telemetry` input defaults to `false` and is documented as available only with `egress-policy: block`. It therefore cannot be used to disable StepSecurity telemetry while retaining the current `audit` mode. Moving to `block` would require a tested outbound-domain allowlist for each job; removing the action would remove this external monitoring flow but also its egress visibility. This is a security-versus-telemetry trade-off, not a telemetry-free configuration.

References: [Harden Runner README and event visibility](https://github.com/step-security/harden-runner/blob/1d88384fd173af6ecb012dfd0264a306b711241a/README.md), [pinned action inputs](https://github.com/step-security/harden-runner/blob/1d88384fd173af6ecb012dfd0264a306b711241a/action.yml).

### SonarCloud analysis

The repository also sends CI analysis data to SonarCloud through `.github/workflows/sonarcloud.yml`. The called reusable workflow builds and tests the project, produces Rust coverage data (and the configured Python coverage for `packaging`), then runs the SonarCloud scanner against `https://sonarcloud.io`. This is a separate third-party CI data flow from Harden Runner.

The caller now pins the reusable workflow to the reviewed commit `90e9b78ba5b05268e50f170dd73b4a8c5e6da555` instead of the moving `@main` reference. It also passes only `SONAR_CLOUD_PAT` and `SONAR_TOKEN`, rather than using `secrets: inherit` to expose every caller secret to the called workflow. GitHub documents that `secrets: inherit` passes all calling-workflow secrets; explicit mappings provide a narrower boundary.

**Remaining limitation:** the pinned reusable workflow itself references some nested Craft actions through mutable `@main` refs. Pinning the reusable workflow does not pin those nested dependencies. They should be reviewed and pinned in the shared `craft-common-actions` repository as a separate coordinated change.

References: [GitHub reusable workflow secret passing](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#jobsjob_idsecrets), [GitHub workflow dependency pinning](https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles).

### License inventory

CycloneDX output includes license metadata supplied by Cargo package metadata and upstream package manifests. This repository does not yet enforce a strict `cargo-deny` license allowlist. That gate should be added only after the actual inventory has been reviewed and exceptions documented; otherwise a guessed allowlist could either block legitimate dependencies or silently permit incompatible terms.

An SBOM license field is an inventory hint, not a legal determination. Bundled assets, vendored code, dynamically linked system libraries and downstream packaging changes may need separate review.

#### First generated baseline (2026-12-15)

The first successful CI artifact on head `a52b81f81bb5b3475a8b046caa12839869d98649` contained:

| Inventory | Components | Components without a declared license | Distinct license expressions | Repeated package names |
|---|---:|---:|---:|---:|
| Desktop | 955 | 0 | 39 | 85 |
| CLI | 827 | 0 | 37 | 52 |

The inventory includes expressions that need explicit review before release-policy decisions. Examples include:

- `self_cell 1.3.0`: `Apache-2.0 OR GPL-2.0-only`.
- `r-efi 5.3.0` and `6.0.0`: `MIT OR Apache-2.0 OR LGPL-2.1-or-later`.
- `option-ext 0.2.0`: `MPL-2.0`.
- `epaint_default_fonts 0.37.0`: `(MIT OR Apache-2.0) AND OFL-1.1 AND Ubuntu-font-1.0`.
- `webpki-root-certs 1.0.12` and `webpki-roots 1.0.12`: `CDLA-Permissive-2.0`.
- `jpeg-encoder 0.7.1`: `(MIT OR Apache-2.0) AND IJG`.

These expressions are not automatically licensing violations: `OR` indicates alternatives, while `AND` records cumulative terms. The SBOM does not establish which license choice is exercised or whether all required notices/assets are packaged correctly. The repeated-name counts also include target-specific and source-distinct dependencies; they are inventory signals, not proof of runtime duplication.

This baseline is sufficient to explain why no guessed global license allowlist or duplicate-version deny rule was enabled. Review the identified package expressions and the exact shipping target set before tightening those gates.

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
