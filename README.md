# HybridCipher Desktop

> **Beta** — Currently available for macOS. Windows and Linux builds are coming soon.

Post-quantum secure file encryption for teams. Protect your files against both current and future quantum computing threats using hybrid X25519 + ML-KEM-768 encryption — all encryption and decryption happens on your device.

## Download

| Platform | Download |
|----------|----------|
| **macOS** (Apple Silicon) | [Download .pkg](https://github.com/hybridcipher/desktop-releases/releases/latest) |
| **Windows** (64-bit) | Coming soon |
| **Linux** (64-bit) | Coming soon |

Go to the [latest release](https://github.com/hybridcipher/desktop-releases/releases/latest) and download the installer for your Mac.

## System Requirements

| Platform | Minimum Version |
|----------|----------------|
| macOS | 12.0 (Monterey) or later |

See [all release notes](https://github.com/hybridcipher/desktop-releases/releases) for full details across versions.

## Automatic Updates

HybridCipher checks for updates automatically when you launch the app. When a new version is available you'll see a notification with the option to install immediately or defer. Updates are cryptographically signed and verified before installation.

## Verifying Binary Signatures

Every release binary is signed with an Ed25519 key. The `.sig` file alongside each installer contains the signature.

1. Download the installer and the corresponding `.sig` file from the [releases page](https://github.com/hybridcipher/desktop-releases/releases).
2. The app verifies signatures automatically during updates. Manual verification can be done using the Tauri CLI signer tools.

## Source Code

The desktop client source is published at [github.com/hcipherdev/hybridcipher-public](https://github.com/hcipherdev/hybridcipher-public). It includes the full Tauri app, all workspace crates the desktop depends on, build scripts, and open-source verification tooling.

## Getting Help

- **Bug reports**: [Open an issue](https://github.com/hybridcipher/desktop-releases/issues)
- **Documentation**: [hybridcipher.com](https://hybridcipher.com)
- **Security issues**: Report privately to security@hybridcipher.com — please do not open public issues for vulnerabilities.

## About

HybridCipher uses hybrid X25519 + ML-KEM-768 encryption to provide quantum-resistant security for group file sharing. The server never sees your files in plaintext.

[Learn more at hybridcipher.com](https://hybridcipher.com)
