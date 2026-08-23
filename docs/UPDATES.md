# Updates, rollback, and the release channel

## Update policy

Relay Society beta activation is manual and user-confirmed. v0.3.94 uses an embedded TUF root for read-only `check-update` and verified, non-executing `stage-update`, then requires a separate exact `ACTIVATE vX` confirmation before it installs or selects a package. There is no unsigned-metadata bypass.

GitHub Releases is the canonical binary store. The mutable [`releases/current.json`](../releases/current.json) catalog helps humans and repository checks find the current tag. The exact v0.3.94 update target is committed at [`releases/v0.3.94-update-manifest.json`](../releases/v0.3.94-update-manifest.json) and is served through the fixed public TUF metadata/targets repository.

## Before upgrading

1. Run `relay-society backup` using the currently installed binary.
2. Run `relay-society verify-backup --from PATH`.
3. Create and separately retain a matching portable vault recovery package.
4. Stop Relay cleanly.
5. Preserve the current application folder and verified backup.

The normal backup does not contain the Windows Credential Manager or Linux Secret Service master-key item. Portable recovery material is required when moving to a different machine or OS identity.

## Check and stage

Run the package's **Check for Relay Society Update** helper, or run `relay-society check-update`. The checker rotates from embedded root v1 to the current dual-signed root v2, verifies targets/snapshot/timestamp roles, enforces expiry, and persists trusted versions to reject rollback. The transaction restricts asset identities to the Relay Society GitHub repository, native target, immutable tag/filename, declared byte length, and SHA-256. It writes into a new no-overwrite version directory and retains an authenticated receipt.

The exact public v0.3.92 Windows and Linux executables completed the real same-schema transaction against v0.3.93 through online role version 5. v0.3.94 is signed by role version 6. Because the already-published v0.3.93 updater intentionally refuses cross-schema activation, v0.3.93 users must create and verify a backup, retain portable vault recovery, stop Relay, and install v0.3.94 directly once. The exact packages qualify transactional schema-47 → schema-48 migration, canonical evidence preservation, OS credential custody, authenticated backup/restore, and post-restore diagnostics on both platforms.

## Activate the new version

1. Stop Relay and open the new version's GitHub release notes.
2. Run **Check for Relay Society Update** and require TUF authentication to pass.
3. Review the staged target, then type the exact `ACTIVATE vX` phrase.
4. Relay re-verifies the archive and every package file, retains immutable current and target directories, and creates a fresh verified backup when data is initialized.
5. Relay atomically replaces the small `active.json` selection record and runs the exact selected binary's bounded `doctor --json` against the real data directory while update locks remain held.
6. A healthy target is retained. If the schema is unchanged, a failed, malformed, wrong-version, noisy, or timed-out probe reselects the previous package without changing data. For a newly attempted schema change, v0.3.94 restores the authenticated pre-activation backup, verifies the prior package against the restored data, and only then reselects it. Both paths return `health-rolled-back`; helpers treat that as target failure.
6. Run `relay-society doctor`, verify at least one existing receipt, and exercise a non-consequential governed task before relying on consequential workflows.

SQLite migrations are numbered and transactional. A binary older than the current data schema refuses to open it.

The exact v0.3.71/schema-40 to v0.3.72/schema-41 adjacent migration and v0.3.72-to-v0.3.73 same-schema upgrade remain qualified. The exact v0.3.73/schema-41 to v0.3.75/schema-43 migration and v0.3.75/schema-43 to v0.3.76/schema-44 migration install the cultural schemas transactionally. The v0.3.76-to-v0.3.77 same-schema upgrade, v0.3.77/schema-44 to v0.3.78/schema-45 migration, v0.3.78/schema-45 to v0.3.79/schema-46 migration, v0.3.79/schema-46 to v0.3.80/schema-47 migration, v0.3.80-to-v0.3.81 same-schema upgrade, v0.3.81-to-v0.3.82 same-schema upgrade, v0.3.92-to-v0.3.93 same-schema correction, and v0.3.93/schema-47 to v0.3.94/schema-48 migration are qualified on Windows Credential Manager and Linux Secret Service. These paths preserve canonical task, event, artifact, receipt, settlement, culture, specialization, provider, schedule, profession, and credential-custody state, verify prior evidence, and pass authenticated backup/restore plus post-restore diagnostics. This evidence does not replace the user's own backup.

## Rollback

If the retained previous package uses the same data schema, stop Relay, run **Rollback Relay Society Update**, and type the exact displayed `ROLLBACK vX` phrase. Relay verifies both package directories and atomically changes the selection record. It does not silently restore or change Relay data.

Manual rollback after normal use remains same-schema only. If the data schema changed, do not force an older binary to open newer data. Restore the verified pre-upgrade backup using the matching older binary and retain the newer data copy for investigation. The automatic schema-changing restore path is limited to a newly attempted activation whose exact target health probe fails before normal use resumes.

## Manifest behavior

The current beta channel uses:

- channel: `beta`;
- confirmation mode: manual/user-confirmed;
- automatic execution: false;
- canonical asset URLs: immutable GitHub release assets;
- publisher authentication: TUF root v1 embedded, dual-signed rotation to root v2;
- metadata lifetimes: root 366 days, targets 90 days, snapshot 30 days, timestamp 7 days;
- rollback protection: persistent trusted metadata plus a per-datastore lock;
- package verification: signed-target SHA-256 and byte length plus an offline exact-role proof in every activation receipt;
- activation health: exact target binary, 30-second non-network diagnostic, bounded output, exact version/data-directory identity;
- automatic rollback: same-schema package reselection without data changes; on a newly attempted schema change, authenticated pre-activation backup restore followed by prior-package health verification and reselection;
- manual rollback: package reselection only when schemas match; no arbitrary post-use data rollback.

Future update work must add OS package signatures, provenance attestations, reproducible/transparent builds, operator-facing post-use cross-schema recovery orchestration, and independent-machine qualification while preserving version/schema compatibility checks and fail-closed verification before any selected package runs. TUF does not replace Authenticode/distribution signing or source provenance.
