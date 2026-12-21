# NXNative — Reproducibility Reference

## Supported Lab Projects

- Pokemon BDSP
- Super Mario Galaxy
- Super Mario Galaxy 2
- Mario Kart 8 Deluxe

## Recorded Development Environment

Environment snapshot: December 21, 2026.

| Component | Version |
|---|---|
| Hardware | MacBook Pro — Apple M4 |
| Architecture | ARM64 |
| Memory | 16 GB |
| macOS | 27.3 |
| Xcode | 27.3 |
| Xcode build | 27C47 |
| Apple Clang | 21.0.0 |
| CMake | 4.5.2 |
| Ninja | 1.13.2 |
| Python virtual environment | 3.12.16 |
| Apple Metal compiler | 32023.928 |
| Metal frontend | metalfe-32023.928.1 |

## Upstream Source Identification

Original author: seedds and upstream contributors.

Local NXNative version:
gui-v1.0.202612211203

Recorded Git commit:
79fd89b299e83098834606b361e6414daddcc110

License: MIT.

The recorded commit identifies the current local
source repository, not necessarily the exact revision
used during every original build.

## Metal Toolchain

The local development environment uses custom
xcrun and metal wrapper scripts.

The standard Xcode command did not locate the
Metal compiler without the customized environment.

The compiler was successfully detected through
the local toolchain configuration.

This configuration is machine-specific and its
portability remains unverified.

## Reproducibility Status

- [x] Hardware identification
- [x] Development tools identified
- [x] Local upstream Git revision recorded
- [x] Metal compiler version identified
- [x] Python virtual environment identified
- [ ] Original build revisions independently confirmed
- [ ] Portable environment configuration validated
- [ ] Independent clean-environment reproduction

## Distribution Policy

No proprietary game files, encryption keys,
firmware, assets or compiled game binaries
are distributed through this laboratory.
