# Release integrity

## Canonical artifacts

The canonical public artifacts are attached to the corresponding immutable GitHub release tag. For v0.3.84, use the [release page](https://github.com/rookepoole/RelaySociety-Releases/releases/tag/v0.3.84).

Do not trust a filename by itself. Verify the complete byte length and SHA-256 value against the release page, `SHA256SUMS.txt`, and [`releases/current.json`](../releases/current.json).

## Windows verification

```powershell
Get-FileHash .\Relay-Society-v0.3.84-windows-x64.zip -Algorithm SHA256
```

Expected digest:

```text
76e8cd79767a3bddead1bb22c446bbbe8a3d4387fc6c7c077c315a24750ea4b2
```

Expected byte length: `11614184`.

## Linux verification

```sh
sha256sum Relay-Society-v0.3.84-linux-x64.tar.gz
```

Expected digest:

```text
5b0f89ad3998e6fe7cd9a8d595a4aa2accbc87a685ed4da4fc9b941349578c5c
```

Expected byte length: `11853266`.

## What a matching checksum proves

A matching digest proves that the downloaded file is byte-for-byte identical to the file whose digest is published by this repository. It detects truncation, transfer errors, and changed bytes.

## What it does not prove

The v0.3.84 packages are unsigned and record `sourceRevision=uncommitted-worktree`. A published checksum does not provide:

- operating-system code-signing identity;
- notarization;
- an independently attested source-to-binary chain;
- a reproducible-build seal;
- proof that the publisher account or release page was never compromised.

These are explicitly open release-engineering gaps. The packages should be used only by beta users who understand and accept that boundary.

## Machine-readable records

- [`releases/current.json`](../releases/current.json) is the mutable repository catalog pointing to the current accepted release.
- `relay.update-manifest-v0.3.84.json` on the tagged release is the immutable version-specific update manifest. [`releases/v0.3.84-update-manifest.json`](../releases/v0.3.84-update-manifest.json) is the byte-identical repository copy available through a commit-pinned, redirect-free raw URL.
- `SHA256SUMS.txt` on the tagged release contains the package digests.
- `automaticExecution` is false. No manifest in this beta authorizes unattended replacement or execution.
