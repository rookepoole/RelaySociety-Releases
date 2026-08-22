# Updates, rollback, and the release channel

## Update policy

Relay Society beta activation remains manual and user-confirmed. v0.3.82 retains the read-only `check-update` command and verified, non-executing `stage-update --confirm-unsigned-beta` transaction for the exact native GitHub Release asset. It does not silently extract, execute, activate, stop Relay, open data, change links, or delete a rollback package.

GitHub Releases is the canonical binary store. The mutable [`releases/current.json`](../releases/current.json) catalog helps humans and repository checks find the current tag. Every tag also carries an immutable version-specific update manifest. The exact v0.3.82 manifest is also committed at [`releases/v0.3.82-update-manifest.json`](../releases/v0.3.82-update-manifest.json), allowing v0.3.81's redirect-refusing checker to use a commit-pinned GitHub raw URL.

## Before upgrading

1. Run `relay-society backup` using the currently installed binary.
2. Run `relay-society verify-backup --from PATH`.
3. Create and separately retain a matching portable vault recovery package.
4. Stop Relay cleanly.
5. Preserve the current application folder and verified backup.

The normal backup does not contain the Windows Credential Manager or Linux Secret Service master-key item. Portable recovery material is required when moving to a different machine or OS identity.

## Check and stage

Run the package's **Check for Relay Society Update** helper, or run `relay-society check-update`. The helper requires typing the exact target version before staging. The transaction restricts metadata and asset identities to the Relay Society GitHub repository, native target, immutable tag/filename, declared byte length, and SHA-256. It writes into a new no-overwrite version directory and retains a receipt.

The exact public v0.3.81 Windows and Linux executables have completed the first real packaged-updater-to-newer-release transaction against v0.3.82: read-only check, native archive download, byte-length and SHA-256 verification, receipt publication, byte-stable replay, collision refusal, and an unchanged prior package. Metadata and packages remain unsigned; successful staging is not publisher-authenticated installation or activation.

## Activate the new version manually

1. Open the new version's GitHub release page.
2. Read its release notes and boundaries.
3. Stage or download the package into a new folder.
4. Verify the complete byte length and SHA-256 digest.
5. Extract or install manually without overwriting the prior versioned application folder.
6. Launch the new version against the existing data location.
7. Run `relay-society doctor`.
8. Verify at least one existing signed receipt.
9. Exercise a non-consequential governed task before relying on consequential workflows.

SQLite migrations are numbered and transactional. A binary older than the current data schema refuses to open it.

The exact v0.3.71/schema-40 to v0.3.72/schema-41 adjacent migration and v0.3.72-to-v0.3.73 same-schema upgrade remain qualified. The exact v0.3.73/schema-41 to v0.3.75/schema-43 migration and v0.3.75/schema-43 to v0.3.76/schema-44 migration install the cultural schemas transactionally. The v0.3.76-to-v0.3.77 same-schema upgrade, v0.3.77/schema-44 to v0.3.78/schema-45 migration, v0.3.78/schema-45 to v0.3.79/schema-46 migration, v0.3.79/schema-46 to v0.3.80/schema-47 migration, v0.3.80-to-v0.3.81 same-schema upgrade, and v0.3.81-to-v0.3.82 same-schema upgrade are qualified on Windows Credential Manager and Linux Secret Service. These paths preserve canonical task, event, artifact, receipt, settlement, culture, specialization, provider, schedule, and credential-custody state, verify the prior receipt, and pass authenticated backup/restore plus post-restore diagnostics. This evidence does not replace the user's own backup.

## Rollback

If the new version has not upgraded the data schema, stop it and relaunch the preserved prior application folder.

If the data schema changed, do not force an older binary to open newer data. Restore the verified pre-upgrade backup using the matching older binary and retain the newer data copy for investigation.

## Manifest behavior

The current beta channel uses:

- channel: `beta`;
- confirmation mode: manual/user-confirmed;
- automatic execution: false;
- canonical asset URLs: immutable GitHub release assets;
- package verification: exact SHA-256 and byte length.

Future update work must add publisher-authenticated expiring/rollback-resistant metadata, user-confirmed extraction/activation, and automatic data rollback orchestration while preserving version/schema compatibility checks and fail-closed verification before any replacement runs.
