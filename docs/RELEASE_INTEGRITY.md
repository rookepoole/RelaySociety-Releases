# Release integrity

## Canonical artifacts

The canonical public artifacts are attached to the corresponding immutable GitHub release tag. For v0.3.95, use the [release page](https://github.com/rookepoole/RelaySociety-Releases/releases/tag/v0.3.95).

The exact Windows archive is 12422664 bytes; the exact Linux archive is 12841239 bytes.

Do not trust a filename by itself. Verify the complete byte length and SHA-256 value against the release page, `SHA256SUMS.txt`, and [`releases/current.json`](../releases/current.json).

## Windows verification

```powershell
Get-FileHash .\Relay-Society-v0.3.95-windows-x64.zip -Algorithm SHA256
```

Expected digest:

```text
826fb1505f9b9ca135bab60b7ef1029035699d3f4f2bcd8fbcc72251b0f3686a
```

Expected byte length: `12371018`.

## Linux verification

```sh
sha256sum Relay-Society-v0.3.95-linux-x64.tar.gz
```

Expected digest:

```text
75b807c63eaaf6015baf1d085f868c5ba25bbfba9dde4f2a5769040a348db8f9
```

Expected byte length: `12852944`.

## What a matching checksum proves

A matching digest proves that the downloaded file is byte-for-byte identical to the file whose digest is published by this repository. It detects truncation, transfer errors, and changed bytes.

## What it does not prove

The v0.3.95 archives are not OS code-signed and record `sourceRevision=uncommitted-worktree`. A published checksum—even when its expected value arrived through authenticated TUF metadata—does not provide:

- operating-system code-signing identity;
- notarization;
- an independently attested source-to-binary chain;
- a reproducible-build seal;
- proof that the publisher account or release page was never compromised.

These are explicitly open release-engineering gaps. TUF separately authenticates the publisher's update metadata, verifies archive length and SHA-256, rotates trust roots, enforces role expiry, and persists rollback state. The same exact updater mechanism rejects metadata signed by the production timestamp key when that role is expired. v0.3.95 is published through online role version 7. Existing v0.3.94 users can use the authenticated updater; v0.3.93 users still need one verified v0.3.94 direct installation before doing so.

## Machine-readable records

- [`releases/current.json`](../releases/current.json) is the mutable repository catalog pointing to the current accepted release.
- `relay.update-manifest-v0.3.95.json` on the tagged release is the immutable version-specific update target. [`releases/v0.3.95-update-manifest.json`](../releases/v0.3.95-update-manifest.json) is its byte-identical repository copy.
- The public TUF repository publishes [dual-signed root v2](https://relay-society-beta.rookepoole.chatgpt.site/updates/tuf/metadata/2.root.json) under the fixed `/updates/tuf/metadata/` base and rotates from embedded root v1. Targets expire after 90 days, snapshot after 30 days, and timestamp after 7 days.
- `SHA256SUMS.txt` on the tagged release contains the package digests.
- `automaticExecution` is false. No manifest in this beta authorizes unattended replacement or execution.
