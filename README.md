# AssetHelix Releases

Official public distribution portal for prebuilt **AssetHelix** CLI binaries, SHA-256 checksums, and release notes.

**Local-first provenance, intrinsic fingerprinting, and forensic verification for 3D meshes (GLB / glTF 2.0), 2D images (PNG, JPEG, WebP), and audio (WAV, FLAC, MP3, OGG).** Your source assets never leave your machine.

- **Landing Page & Measured Benchmarks**: https://mtdewwolf.github.io/assethelix-releases/
- **Downloads**: https://github.com/mtdewwolf/assethelix-releases/releases
- **Early Access & Pilots**: [Join Founding Waitlist](https://github.com/mtdewwolf/assethelix-releases/issues/new?template=founding-waitlist.yml) · [Apply for Studio Pilot](https://github.com/mtdewwolf/assethelix-releases/issues/new?template=studio-pilot.yml) · [Contact Sales](https://github.com/mtdewwolf/assethelix-releases/issues/new?template=contact.yml)

> **Forensic Integrity Notice:** All watermark algorithms are explicitly labeled **Experimental** with measured, documented durability boundaries (37/39 cases passed, 0 false positives across 8 negative controls; 2 documented 3D limits: `vertex_noise_0.25pct` and `partial_geometry_65pct`). Watermark recovery and intrinsic fingerprint similarity are kept strictly separate as distinct evidence classes. Verification (`verify`, `compare`, and vault audit reads) is free forever.

## Quickstart (3 Commands)

```bash
# 1. Initialize a local encrypted SQLite vault
assethelix init --vault ./studio-vault --org "My Studio" --creator "Lead Artist"

# 2. Generate a procedural 3D fixture, register it, and create a non-destructive protected copy
assethelix generate-fixture --kind torus --output ./torus.glb
assethelix register ./torus.glb --name "Hero Torus" --vault ./studio-vault
assethelix protect <AHLX-ID> --output ./torus_protected.glb --profile standard --vault ./studio-vault

# 3. Verify and run the reproducible adversarial benchmark locally
assethelix verify ./torus_protected.glb --vault ./studio-vault
assethelix adversarial ./torus.glb --profile standard --vault ./studio-vault
```

## Verifying Downloads

Every release archive ships with a matching `.sha256` checksum file:

```bash
# Linux
sha256sum -c assethelix-x86_64-unknown-linux-gnu.tar.gz.sha256

# macOS (Apple Silicon)
shasum -a 256 -c assethelix-aarch64-apple-darwin.tar.gz.sha256
```

*(Pre-rename `v0.1.x` and `v2.0.0` archives use the legacy `assetdna-*` naming and are kept for historical reference.)*

## Security Reporting

To report a vulnerability privately, use [GitHub Security Advisories](https://github.com/mtdewwolf/assethelix-releases/security/advisories/new) on this release portal.

## License

Proprietary — All Rights Reserved. See [LICENSE](LICENSE).
