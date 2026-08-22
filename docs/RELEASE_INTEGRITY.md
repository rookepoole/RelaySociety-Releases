# Release integrity

## Canonical artifacts

The canonical public artifacts are attached to the corresponding immutable GitHub release tag. For v0.3.82, use the [release page](https://github.com/rookepoole/RelaySociety-Releases/releases/tag/v0.3.82).

Do not trust a filename by itself. Verify the complete byte length and SHA-256 value against the release page, `SHA256SUMS.txt`, and [`releases/current.json`](../releases/current.json).

## Windows verification

```powershell
Get-FileHash .\Relay-Society-v0.3.82-windows-x64.zip -Algorithm SHA256
```

Expected digest:

```text
c43a6d07e341c2fbf1475960fc9bd6182b7f8242b9d7b0546f60e95c6be20336
```

Expected byte length: `11407908`.

## Linux verification

```sh
sha256sum Relay-Society-v0.3.82-linux-x64.tar.gz
```

Expected digest:

```text
116c144be145a7f782714743d3ad2d17fe4333ec1f1e9f3b28b336c7fc7a3ee8
```

Expected byte length: `11664909`.

## What a matching checksum proves

A matching digest proves that the downloaded file is byte-for-byte identical to the file whose digest is published by this repository. It detects truncation, transfer errors, and changed bytes.

## What it does not prove

The v0.3.82 packages are unsigned and record `sourceRevision=uncommitted-worktree`. A published checksum does not provide:

- operating-system code-signing identity;
- notarization;
- an independently attested source-to-binary chain;
- a reproducible-build seal;
- proof that the publisher account or release page was never compromised.

These are explicitly open release-engineering gaps. The packages should be used only by beta users who understand and accept that boundary.

## Machine-readable records

- [`releases/current.json`](../releases/current.json) is the mutable repository catalog pointing to the current accepted release.
- `relay.update-manifest-v0.3.82.json` on the tagged release is the immutable version-specific update manifest. [`releases/v0.3.82-update-manifest.json`](../releases/v0.3.82-update-manifest.json) is the byte-identical repository copy used through a commit-pinned, redirect-free raw URL by the v0.3.81 packaged updater qualification.
- `SHA256SUMS.txt` on the tagged release contains the package digests.
- `automaticExecution` is false. No manifest in this beta authorizes unattended replacement or execution.
