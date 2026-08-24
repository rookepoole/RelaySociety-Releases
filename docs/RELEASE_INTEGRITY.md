# Release integrity

## Canonical artifacts

The canonical public artifacts are attached to the corresponding immutable GitHub release tag. For v0.4.1, use the [release page](https://github.com/rookepoole/RelaySociety-Releases/releases/tag/v0.4.1).

The exact Windows archive is 12206870 bytes; the exact Linux archive is 12986111 bytes.

Do not trust a filename by itself. Verify the complete byte length and SHA-256 value against the release page, `SHA256SUMS.txt`, and [`releases/current.json`](../releases/current.json).

## Windows verification

```powershell
Get-FileHash .\Relay-Society-v0.4.1-windows-x64.zip -Algorithm SHA256
```

Expected digest:

```text
c26e2e637b558fe40a980d4413b55a7968a84c7f68e9cfecb0605d08824bfe3b
```

Expected byte length: `12206870`.

## Linux verification

```sh
sha256sum Relay-Society-v0.4.1-linux-x64.tar.gz
```

Expected digest:

```text
16114517af1b540772e81e8cb20f307dfb5a197f65f803801df0ac1f85e5b3a2
```

Expected byte length: `12986111`.

## What a matching checksum proves

A matching digest proves that the downloaded file is byte-for-byte identical to the file whose digest is published by this repository. It detects truncation, transfer errors, and changed bytes.

## What it does not prove

The v0.4.1 archives are not OS code-signed and record `sourceRevision=uncommitted-worktree`. A published checksum—even when its expected value arrived through authenticated TUF metadata—does not provide:

- operating-system code-signing identity;
- notarization;
- an independently attested source-to-binary chain;
- a reproducible-build seal;
- proof that the publisher account or release page was never compromised.

These are explicitly open release-engineering gaps. TUF separately authenticates the publisher's update metadata, verifies archive length and SHA-256, rotates trust roots, enforces role expiry, and persists rollback state. The same exact updater mechanism rejects metadata signed by the production timestamp key when that role is expired. v0.4.1 is published through online role version 9. Exact v0.3.95 packages can perform the authenticated schema-48 to schema-49 update through v0.3.96 and the accepted guided recovery path.

## Machine-readable records

- [`releases/current.json`](../releases/current.json) is the mutable repository catalog pointing to the current accepted release.
- `relay.update-manifest-v0.4.1.json` on the tagged release is the immutable version-specific update target. [`releases/v0.4.1-update-manifest.json`](../releases/v0.4.1-update-manifest.json) is its byte-identical repository copy.
- The public TUF repository publishes [dual-signed root v2](https://relay-society-beta.rookepoole.chatgpt.site/updates/tuf/metadata/2.root.json) under the fixed `/updates/tuf/metadata/` base and rotates from embedded root v1. Targets expire after 90 days, snapshot after 30 days, and timestamp after 7 days.
- `SHA256SUMS.txt` on the tagged release contains the package digests.
- `automaticExecution` is false. No manifest in this beta authorizes unattended replacement or execution.
