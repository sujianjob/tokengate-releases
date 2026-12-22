# TokenGate Releases

Public distribution repository for **TokenGate** (macOS Apple Silicon / `arm64`) release packages and Ed25519-signed update manifests.

> This repository hosts **only** verified release artifacts, release notes, SHA-256 checksums, Ed25519 signatures, and open-source license notices. Source code and build workflows live in the private repository.

## Download & First-Time Install (macOS Apple Silicon)

1. Download the latest `TokenGate-<version>-macos-arm64.zip` from [Releases](https://github.com/sujianjob/tokengate-releases/releases).
2. Unzip and drag `TokenGate.app` into `/Applications`.
3. **Apple Developer ID / Notarization Status**: Current builds are ad-hoc signed (`codesign --sign -`) and not yet notarized with an Apple Developer ID. On first launch, macOS Gatekeeper may ask for confirmation — approve it in **System Settings → Privacy & Security** or run once in Terminal:
   ```sh
   xattr -cr /Applications/TokenGate.app
   ```
4. Once installed, future stable updates can be checked, verified (Ed25519 + SHA-256), and installed directly inside **TokenGate → Settings → About**.

## Release Verification

Every stable release includes:
- `TokenGate-<version>-macos-arm64.zip`
- `TokenGate-<version>-macos-arm64.zip.sha256`
- `SHA256SUMS` and `SHA256SUMS.sig` (Ed25519 signature)
- `latest.json` (signed update manifest)

Built-in TokenGate Ed25519 public key (base64):
```text
fa14BH37OqkbBAT5jpoL9Ay3CNSaoMnt13sV7m6mcZo=
```

## Open-Source Attribution

TokenGate is licensed under the [MIT License](LICENSE) and is based on [yetone/magpie](https://github.com/yetone/magpie).
