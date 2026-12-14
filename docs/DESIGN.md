# Design

## Goals

1. Backups are deduplicated restic repositories on storage you own (NFS or SMB), using restic's local backend
   with no backup server or object storage dependency.
2. Recovery is independent of this operator and the cluster: each policy's backups live in a standard restic
   repository recoverable with any `restic` binary.
3. Small blast radius by construction: a mover mounts only its own `<namespace>/<policy>` folder of the export,
   and the controller never mounts the store.
4. Restores are verified automatically rather than assumed.
5. Passwordless by default so there is no key to lose when the export ACL is already the boundary, with optional
   per-policy encryption (`spec.encryption`) when cluster-side encryption is required.

## Decisions

**The controller schedules runs itself and creates Jobs instead of CronJobs.** This keeps scheduling state
(`status.lastScheduleTime`, `nextSyncTime`, `Ready` and `Healthy` conditions) in one place and coordinates
with restores: backups do not start while a `Restore` is active, and manual triggers wait for active runs.

The tradeoff is that backups pause while the manager is down. When the manager returns, missed slots catch up
once rather than bursting, and `Healthy=False/Stale` flags overdue policies.

**Movers mount the store directly; the manager does not.** Each mover mounts only `<namespace>/<policy>` via
`subPath`, plus the source PVC and `/scratch`. A mover running a user-chosen Postgres image cannot see or modify
another namespace's backups, and the manager stays non-root with a read-only root filesystem. Run results return
via `/dev/termination-log` (`internal/jobcfg.Result`).

**Every mover mounts `/scratch`.** Restic stores its chunk cache there, SQLite and Postgres restores stage
payloads through it, and Postgres verification runs a temporary server on it. Set `pod.scratchStorageClassName`
to back `/scratch` with a volume rather than node-disk `emptyDir`.

**The runner binary is injected by an init container.** An init container copies `/heirloom` and `restic` into an
emptyDir so Postgres mover pods can run in the user's own `postgres:N` image with a matching `pg_dump` version.

**Backups are restic repositories.** One repository per policy at `<store>/<namespace>/<policy>/restic/`. Files
are backed up from the volume root; SQLite copies, `pg_dump` dumps, and `command` outputs are staged under
`.staging` and committed. Restic commits snapshots atomically at the end of a run; any leftover `.staging`
directory is swept on the next run and unreferenced packs are reclaimed by `forget --prune`.

**Deduplication over browsable folders.** Chunk-level deduplication makes frequent retention affordable for large
changing files and repeated database dumps, at the cost of requiring `restic` (`ls`, `dump`, `restore`) rather
than browsing raw files on the NAS.

**Passwordless by default, optional per-policy encryption.** By default repositories use `--insecure-no-password`
and rely on the NAS share ACL. When `spec.encryption` is set on a `BackupStore`, the operator reads a master
password Secret from its own namespace and writes a derived per-policy password
(`HMAC-SHA256(master, "heirloom/v1/<namespace>/<policy>")`) into a Secret in the policy's namespace, keeping
tenant keys isolated.

**Snapshot identity is restic's hex ID.** `status.lastSnapshot.name` records the 8-character short ID, and
`Restore.spec.from` accepts `latest` or a 8–64 character hex ID. `restore.delete` passes `restic restore --delete`
together with the policy's `exclude` patterns (`delete` + `paths` is rejected because restic cannot combine
include and exclude filters).

**GFS retention counts.** `keepHourly`/`keepDaily`/`keepWeekly`/`keepMonthly` map directly to
`restic forget --keep-* --prune`, always keeping the newest snapshot.

**Empty-source guard.** `minSourcePercent` compares the snapshot's file count against the previous snapshot's and
forgets any rejected snapshot immediately so `latest` stays valid.

**First-class verification.** `verify` runs `restic check`, a rotating `restic check --read-data-subset=N/10`
(completing a full pack read every 10 weeks), sample-file checksum comparisons for `files`/`command`,
`PRAGMA integrity_check` for SQLite, and scratch-cluster `verify.sql` assertions for Postgres.

**Cluster-scoped BackupStore.** Storage infrastructure is shared cluster-wide while isolation is enforced via
per-policy `subPath` mounts and per-policy derived keys.

## Rejected alternatives

**rest-server or an object-storage backend.** Requires running a separate service or S3 credentials rather than
writing directly to an existing NAS export.

**Plain hardlinked snapshot folders (v0.1.0).** Browsable directly on the NAS, but database dumps re-copied full
bytes every run and pruning metadata-heavy trees was slow.

**Btrfs/reflink snapshots on the NAS.** Ties the design to a specific NAS filesystem and vendor API, and reflinks
do not cross NFS reliably.

**rsync daemon on the NAS.** Requires running another daemon and managing rsync credentials rather than relying on
standard NFS/SMB mounts.

**CSI volume snapshots.** Not available across all storage drivers (e.g., k3s `local-path`) and cannot provide
application-consistent SQLite/Postgres dumps on their own.

**Operator-side store mount.** Would force the manager Deployment to run as root with storage mounts and create a
single data-plane bottleneck.
