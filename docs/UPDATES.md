# Updates, rollback, and the release channel

## Update policy

Relay Society beta activation is manual and user-confirmed. v0.3.84 retains the read-only `check-update` command and verified, non-executing `stage-update --confirm-unsigned-beta` transaction, then requires a separate exact `ACTIVATE vX` confirmation before it installs or selects a package.

GitHub Releases is the canonical binary store. The mutable [`releases/current.json`](../releases/current.json) catalog helps humans and repository checks find the current tag. Every tag also carries an immutable version-specific update manifest. The exact v0.3.84 manifest is committed at [`releases/v0.3.84-update-manifest.json`](../releases/v0.3.84-update-manifest.json), allowing a checker to use a commit-pinned, redirect-free GitHub raw URL.

## Before upgrading

1. Run `relay-society backup` using the currently installed binary.
2. Run `relay-society verify-backup --from PATH`.
3. Create and separately retain a matching portable vault recovery package.
4. Stop Relay cleanly.
5. Preserve the current application folder and verified backup.

The normal backup does not contain the Windows Credential Manager or Linux Secret Service master-key item. Portable recovery material is required when moving to a different machine or OS identity.

## Check and stage

Run the package's **Check for Relay Society Update** helper, or run `relay-society check-update`. The helper requires typing the exact target version before staging. The transaction restricts metadata and asset identities to the Relay Society GitHub repository, native target, immutable tag/filename, declared byte length, and SHA-256. It writes into a new no-overwrite version directory and retains a receipt.

The exact public v0.3.83 Windows and Linux executables have completed the real transaction against v0.3.84: read-only check, native archive download, byte-length and SHA-256 verification, receipt publication, safe private extraction, complete package inventory verification, fresh backup, immutable installation, atomic active-record replacement, old-launcher dispatch, byte-stable replay, explicit same-schema rollback, no rollback mutation of the post-activation data state, and unchanged prior-package bytes. Metadata and packages remain unsigned and are not publisher-authenticated.

## Activate the new version

1. Stop Relay and open the new version's GitHub release notes.
2. Run **Check for Relay Society Update** and confirm unsigned staging.
3. Review the staged target, then type the exact `ACTIVATE vX` phrase.
4. Relay re-verifies the archive and every package file, retains immutable current and target directories, and creates a fresh verified backup when data is initialized.
5. Relay atomically replaces the small `active.json` selection record; normal launchers then verify and dispatch to that package.
6. Run `relay-society doctor`, verify at least one existing receipt, and exercise a non-consequential governed task before relying on consequential workflows.

SQLite migrations are numbered and transactional. A binary older than the current data schema refuses to open it.

The exact v0.3.71/schema-40 to v0.3.72/schema-41 adjacent migration and v0.3.72-to-v0.3.73 same-schema upgrade remain qualified. The exact v0.3.73/schema-41 to v0.3.75/schema-43 migration and v0.3.75/schema-43 to v0.3.76/schema-44 migration install the cultural schemas transactionally. The v0.3.76-to-v0.3.77 same-schema upgrade, v0.3.77/schema-44 to v0.3.78/schema-45 migration, v0.3.78/schema-45 to v0.3.79/schema-46 migration, v0.3.79/schema-46 to v0.3.80/schema-47 migration, v0.3.80-to-v0.3.81 same-schema upgrade, and v0.3.81-to-v0.3.82 same-schema upgrade are qualified on Windows Credential Manager and Linux Secret Service. These paths preserve canonical task, event, artifact, receipt, settlement, culture, specialization, provider, schedule, and credential-custody state, verify the prior receipt, and pass authenticated backup/restore plus post-restore diagnostics. This evidence does not replace the user's own backup.

## Rollback

If the retained previous package uses the same data schema, stop Relay, run **Rollback Relay Society Update**, and type the exact displayed `ROLLBACK vX` phrase. Relay verifies both package directories and atomically changes the selection record. It does not silently restore or change Relay data.

If the data schema changed, do not force an older binary to open newer data. Restore the verified pre-upgrade backup using the matching older binary and retain the newer data copy for investigation.

## Manifest behavior

The current beta channel uses:

- channel: `beta`;
- confirmation mode: manual/user-confirmed;
- automatic execution: false;
- canonical asset URLs: immutable GitHub release assets;
- package verification: exact SHA-256 and byte length.

Future update work must add publisher-authenticated expiring/rollback-resistant metadata, health-based automatic package rollback, and explicit data rollback orchestration while preserving version/schema compatibility checks and fail-closed verification before any selected package runs.
