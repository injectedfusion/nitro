# Nitro Chainguard Build - Quick Start Guide

This guide documents how to reproduce a CVE-free Arbitrum Nitro node image using Chainguard's secure build toolchain.

## Verification

### Option 1: Verify with Trivy (Recommended)

The primary goal is a CVE-free image. After building, scan your image:

```bash
trivy image --severity HIGH,CRITICAL ghcr.io/injectedfusion/nitro:chainguard-aarch64
```

Expected: **0 vulnerabilities**

### Option 2: Reproduce Identical Digest

To reproduce the exact same image digest, you need the **same signing key** used in the original build. APK packages embed signatures, so different keys produce different digests.

Reference digest (built with included `melange.rsa`):
```
sha256:28826d97e132cef7c13ab08a506d9025237a132b420c4fd233c0318def8665e2
```

Check your build:
```bash
docker images --digests ghcr.io/injectedfusion/nitro
```

## Results Summary

| Metric | Official Image | Chainguard Image |
|--------|---------------|------------------|
| **Image** | `offchainlabs/nitro-node:v3.7.6-c0fe95e` | `nitro-chainguard:latest-arm64` |
| **Size** | 2.12 GB | 695 MB (**67% reduction**) |
| **HIGH/CRITICAL CVEs** | 99 HIGH, 2 CRITICAL | **0** |
| **Packages** | 370 | 8 |
| **Base OS** | Debian 12 | Wolfi |

## Prerequisites

```bash
# Install Trivy for vulnerability scanning
# macOS
brew install trivy

# Linux (Debian/Ubuntu)
sudo apt-get install trivy

# Or via Docker
docker pull aquasec/trivy:latest

# Install Chainguard tools (Docker required)
docker pull cgr.dev/chainguard/melange:latest
docker pull cgr.dev/chainguard/apko:latest

# Clone nitro with submodules
git clone --recurse-submodules https://github.com/OffchainLabs/nitro.git
cd nitro
```

## Build Steps

### 1. Generate signing key (one-time)

```bash
docker run --rm -v "${PWD}":/work cgr.dev/chainguard/melange keygen
```

### 2. Build package with Melange

Melange compiles the Go and Rust components into an APK package:

```bash
docker run --rm --privileged \
  -v "${PWD}":/work \
  cgr.dev/chainguard/melange build melange.yaml \
  --arch aarch64 \
  --signing-key melange.rsa
```

This creates `packages/aarch64/nitro-node-*.apk`.

### 3. Build OCI image with apko

apko assembles the final container image from Wolfi base packages + our custom package:

```bash
docker run --rm \
  -v "${PWD}":/work \
  cgr.dev/chainguard/apko build apko.yaml \
  ghcr.io/injectedfusion/nitro:chainguard-aarch64 \
  nitro-chainguard.tar \
  --keyring-append melange.rsa.pub
```

### 4. Load and verify

```bash
# Load into Docker
docker load < nitro-chainguard.tar

# Scan for vulnerabilities
trivy image --severity HIGH,CRITICAL ghcr.io/injectedfusion/nitro:chainguard-aarch64
```

Expected output:
```
┌──────────────────────────────────────────────────────────────────┬───────┬─────────────────┐
│                              Target                              │ Type  │ Vulnerabilities │
├──────────────────────────────────────────────────────────────────┼───────┼─────────────────┤
│ ghcr.io/injectedfusion/nitro:chainguard-aarch64 (wolfi 20230201) │ wolfi │        0        │
└──────────────────────────────────────────────────────────────────┴───────┴─────────────────┘
```

## Functional Verification

The Chainguard image has been tested and verified to work identically to the official image:

```bash
# Create test config
cat > test-config.json << 'EOF'
{
  "parent-chain": {
    "connection": { "url": "https://eth.llamarpc.com" },
    "blob-client": { "beacon-url": "https://ethereum-beacon-api.publicnode.com" }
  },
  "chain": { "id": 42161 },
  "init": { "empty": true }
}
EOF

# Test Chainguard image
docker run --rm -v $(pwd)/test-config.json:/config.json \
  nitro-chainguard:latest-arm64 --conf.file /config.json
```

**Verified behaviors:**
- Connects to L1 Ethereum RPC
- Creates genesis block
- Starts P2P networking
- HTTP server starts on port 8547
- Identical startup sequence to official image

## Key Files

| File | Purpose |
|------|---------|
| `melange.yaml` | Package build recipe (Go/Rust/WASM compilation pipeline) |
| `apko.yaml` | OCI image definition (minimal Wolfi base) |
| `melange.rsa` / `melange.rsa.pub` | Package signing keys |
| `trivy-chainguard.json` | CVE scan results for Chainguard image |
| `trivy-official.json` | CVE scan results for official image (for comparison) |

## Why Chainguard/Wolfi?

1. **Minimal attack surface** - Only runtime dependencies, no shell/package manager in final image
2. **Rolling CVE patches** - Wolfi packages rebuilt daily with security fixes
3. **SBOM included** - Software Bill of Materials generated automatically (`sbom-*.spdx.json`)
4. **Deterministic builds** - Declarative YAML configs, no Dockerfile drift

## Building for Multiple Architectures

Edit `apko.yaml` to enable additional architectures:

```yaml
archs:
  - aarch64
  - x86_64
```

Then rebuild with Melange for each target:

```bash
# Build for x86_64
docker run --rm --privileged \
  -v "${PWD}":/work \
  cgr.dev/chainguard/melange build melange.yaml \
  --arch x86_64 \
  --signing-key melange.rsa
```

## Troubleshooting

### Build fails with permission errors
Ensure you're running Melange with `--privileged` flag (required for package building).

### Image won't load
Verify the tarball was created successfully:
```bash
tar -tvf nitro-chainguard.tar
```

### CVEs detected after build
Wolfi packages may need updates. Pull latest Chainguard tools and rebuild:
```bash
docker pull cgr.dev/chainguard/melange:latest
docker pull cgr.dev/chainguard/apko:latest
```

## Understanding Reproducibility

Chainguard/apko builds are **deterministic** - the same inputs produce the same outputs. However, APK packages embed cryptographic signatures from the signing key, which affects the final image digest.

### Why We Include the Private Key

The `melange.rsa` private key is intentionally included to enable **fully reproducible builds**. This allows anyone to build the exact same image with an identical digest and verify the build process produces consistent results.

This key was generated specifically for this demo and doesn't protect any secrets - it only signs packages for verification.
