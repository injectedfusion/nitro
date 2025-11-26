# Nitro Container Security Gap Analysis

**Date**: November 26, 2025
**Analyst**: InjectedFusion
**Target**: `offchainlabs/nitro-node:v3.7.6-c0fe95e` (Debian 12.12 base)

## Executive Summary

The current Nitro Docker image contains **99 HIGH and 2 CRITICAL vulnerabilities** across 370 packages. This analysis documents the migration to Chainguard/Wolfi-based images which eliminates all CVEs.

**Result**: Migration complete. See `trivy-chainguard.json` for verification (0 CVEs).

## Current State

### Base Images Used (Dockerfile)

| Image | Purpose | Security Concern |
|-------|---------|------------------|
| `debian:bookworm-slim` | Runtime base | Inherits Debian CVEs |
| `debian:bookworm-20231218` | WASM build | Pinned to OLD date, accumulating CVEs |
| `node:24.4.1-bookworm-slim` | Contracts build | Inherits Debian CVEs |
| `rust:1.88.0-slim-bookworm` | Prover build | Inherits Debian CVEs |
| `golang:1.25-bookworm` | Node build | Inherits Debian CVEs |

**Final image `offchainlabs/nitro-node:v3.7.6-c0fe95e`**: 101 CVEs total (99 HIGH, 2 CRITICAL)

### Trivy Scan Results

**Scan Date**: November 26, 2025
**Image**: `offchainlabs/nitro-node:v3.7.6-c0fe95e`
**Full Report**: See `trivy-official.json` and `trivy-official.github.json`

#### CRITICAL Vulnerabilities (2)

| CVE | Package | Description |
|-----|---------|-------------|
| CVE-2025-7458 | libsqlite3-0 | SQLite integer overflow |
| CVE-2023-45853 | zlib1g | Heap-based buffer overflow in zipOpenNewFileInZip4_6 |

#### HIGH Vulnerabilities (27 OS + 6 per Go binary)

**OS Layer (Debian 12.12):**

| CVE | Package(s) | Description |
|-----|------------|-------------|
| CVE-2025-40778 | bind9-dnsutils, bind9-host, bind9-libs, dnsutils | Cache poisoning attacks with unsolicited RRs |
| CVE-2025-40780 | bind9-dnsutils, bind9-host, bind9-libs, dnsutils | Cache poisoning due to weak PRNG |
| CVE-2025-8677 | bind9-dnsutils, bind9-host, bind9-libs, dnsutils | Resource exhaustion via malformed DNSKEY |
| CVE-2025-6020 | libpam-modules, libpam-modules-bin, libpam-runtime, libpam0g | Linux-PAM directory traversal |
| CVE-2025-8194 | libpython3.11-*, python3.11-* | CPython infinite loop when parsing tarfile |
| CVE-2025-23166 | libnode108, nodejs, nodejs-doc | Node.js remote crash via SignTraits::DeriveBits() |
| CVE-2023-2953 | libldap-2.5-0, libldap-common | OpenLDAP null pointer dereference |
| CVE-2022-25883 | node-semver | Regular expression denial of service |
| CVE-2023-33204 | sysstat | check_overflow() function incorrect operation |

**Go Binaries (6 CVEs × 12 binaries):**

| CVE | Library | Description |
|-----|---------|-------------|
| GHSA-fj2x-735w-74vq | gnark-crypto v0.16.0 | Unchecked memory allocation during vector deserialization |
| CVE-2025-47907 | Go stdlib v1.24.5 | database/sql Postgres Scan Race Condition |
| CVE-2025-58183 | Go stdlib v1.24.5 | archive/tar unbounded allocation parsing GNU sparse map |
| CVE-2025-58186 | Go stdlib v1.24.5 | HTTP headers memory exhaustion |
| CVE-2025-58187 | Go stdlib v1.24.5 | crypto/x509 name constraint checking algorithm |
| CVE-2025-58188 | Go stdlib v1.24.5 | DSA public key validation causes crash |

#### Additional Findings

- **12 Go binaries affected**: nitro, relay, nitro-val, daserver, daprovider, datool, dbconv, genesis-generator, seq-coordinator-manager, autonomous-auctioneer, bidder-client, el-proxy
- **node_modules**: 1000+ packages scanned, potential supply chain risk

## Risk Assessment

### Why This Matters for Arbitrum

1. **Financial Impact**: Nitro nodes handle billions in secured value
2. **Attack Surface**: Each CVE is a potential entry point
3. **Supply Chain**: Debian's package ecosystem is a trust dependency
4. **Compliance**: SOC2/security audits flag known CVEs

### Specific Risks

| CVE | Risk | Exploitability |
|-----|------|----------------|
| CVE-2025-7458 (SQLite) | Memory corruption, potential RCE | Medium |
| CVE-2023-45853 (zlib) | Heap overflow, potential RCE | Medium |
| CVE-2025-6020 (PAM) | Directory traversal, privilege escalation | High |
| CVE-2025-23166 (Node.js) | Remote crash, DoS | High |

## Proposed Solution: Chainguard/Wolfi Migration

### What is Chainguard/Wolfi?

- **Wolfi**: A minimal Linux distribution designed for containers
- **Zero CVE policy**: Images are rebuilt daily, CVEs patched within 24-48 hours
- **Minimal attack surface**: Only essential packages included
- **Built-in SBOM**: Software Bill of Materials generated automatically

### Migration Strategy

Replace Debian base images with Wolfi equivalents:

| Current | Chainguard Equivalent |
|---------|----------------------|
| `debian:bookworm-slim` | `cgr.dev/chainguard/wolfi-base` |
| `golang:1.25-bookworm` | `cgr.dev/chainguard/go:latest` |
| `rust:1.88.0-slim-bookworm` | `cgr.dev/chainguard/rust:latest` |
| `node:24.4.1-bookworm-slim` | `cgr.dev/chainguard/node:latest` |

### Achieved Outcomes

| Metric | Official Image | Chainguard Image |
|--------|----------------|------------------|
| CRITICAL CVEs | 2 | **0** |
| HIGH CVEs | 99 | **0** |
| Total Packages | 370 | 8 |
| Image size | 2.12 GB | 695 MB (**67% reduction**) |
| SBOM generation | Manual | Automatic |
| Base OS | Debian 12 | Wolfi |

## Implementation Complete

### What Was Done

1. **Created `melange.yaml`** - Package build recipe for Go binaries
2. **Created `apko.yaml`** - Minimal OCI image definition using Wolfi base
3. **Built aarch64 image** - `ghcr.io/injectedfusion/nitro:chainguard-aarch64`
4. **Generated SBOMs** - `sbom-aarch64.spdx.json`, `sbom-index.spdx.json`
5. **Verified 0 CVEs** - See `trivy-chainguard.json`

### CI/CD Integration
- Added `.github/workflows/chainguard-build.yaml` for automated builds
- Trivy scanning integrated into pipeline
- Reports exported in JSON and GitHub formats

## Appendix

### Trivy Commands Used

```bash
# Scan official image
trivy image --severity HIGH,CRITICAL --format json -o trivy-official.json docker.io/offchainlabs/nitro-node:v3.7.6-c0fe95e
trivy image --severity HIGH,CRITICAL --format github -o trivy-official.github.json docker.io/offchainlabs/nitro-node:v3.7.6-c0fe95e

# Scan chainguard image
trivy image --severity HIGH,CRITICAL --format json -o trivy-chainguard.json ghcr.io/injectedfusion/nitro:chainguard-aarch64
trivy image --severity HIGH,CRITICAL --format github -o trivy-chainguard.github.json ghcr.io/injectedfusion/nitro:chainguard-aarch64
```

### Report Files

| File | Description |
|------|-------------|
| `trivy-official.json` | Full vulnerability report for official image |
| `trivy-official.github.json` | GitHub-format report for official image |
| `trivy-chainguard.json` | Full vulnerability report for Chainguard image |
| `trivy-chainguard.github.json` | GitHub-format report for Chainguard image |

### References

- [Chainguard Images](https://images.chainguard.dev/)
- [Wolfi OS](https://github.com/wolfi-dev)
- [CVE-2023-45853 (zlib)](https://nvd.nist.gov/vuln/detail/CVE-2023-45853)
- [CVE-2025-7458 (SQLite)](https://nvd.nist.gov/vuln/detail/CVE-2025-7458)
- [CHAINGUARD_BUILD.md](./CHAINGUARD_BUILD.md) - Build reproduction guide
