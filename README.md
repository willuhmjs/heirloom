<p align="center">
  <img src="docs/assets/hero.svg" alt="heirloom: Kubernetes-native, deduplicated backups that land on your NAS" width="100%">
</p>

<p align="center">
  <a href="https://github.com/willuhmjs/heirloom/actions/workflows/ci.yaml"><img alt="CI" src="https://github.com/willuhmjs/heirloom/actions/workflows/ci.yaml/badge.svg"></a>
  <a href="LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-blue.svg"></a>
  <a href="https://github.com/willuhmjs/heirloom/releases"><img alt="Release" src="https://img.shields.io/github/v/release/willuhmjs/heirloom?include_prereleases&sort=semver"></a>
  <img alt="Kubernetes 1.29+" src="https://img.shields.io/badge/kubernetes-1.29%2B-326ce5">
</p>

<p align="center">
  <b><a href="#quickstart">Quickstart</a></b> ·
  <a href="docs/REFERENCE.md">Reference</a> ·
  <a href="docs/RESTORE-RUNBOOKS.md">Restore runbooks</a> ·
  <a href="docs/DESIGN.md">Design</a> ·
  <a href="https://willuhmjs.github.io/heirloom/">Website</a>
</p>

---

**heirloom** is a Kubernetes operator that backs up volumes and databases to an NFS export or SMB share as
**restic repositories**. No backup server, no object store, nothing listening on a port — just one local restic
repository per policy on your share. Because every run is deduplicated, a changed 10 GiB file costs only its
changed chunks, and SQLite copies and Postgres dumps deduplicate across runs as well.

```text
nas:/k8s-backup/gitea/gitea-data/restic/
nas:/k8s-backup/gitea/gitea-db/restic/
```

By default, repositories are passwordless (`restic --insecure-no-password`) so the share's ACL is the security
boundary and there is no key to lose. For encrypted repositories, set `spec.encryption` on the `BackupStore`
([reference](docs/REFERENCE.md#encryption)): each policy receives a derived password (`HMAC-SHA256`) while the
master password stays in the operator's namespace.

## Features

- **Deduplicated history.** Each run stores only changed chunks, and policy status reports the bytes added after
  deduplication.
- **Application-consistent databases.** `pg_dump` runs inside your own Postgres image so client and server major
  versions match. SQLite uses the online backup API plus `PRAGMA integrity_check`. Other databases (`mysqldump`,
  `mongodump`, `redis-cli`) are supported through the `command` source with `preCommand`/`postCommand` quiesce hooks.
- **Automated restore verification.** Configure `verify.schedule` to run `restic check`, a rotating pack read
  (`--read-data-subset`), and source-level checks — checksum comparisons for files, `integrity_check` for SQLite,
  or loading Postgres dumps into a scratch instance and running `verify.sql` assertions.
- **Simple deployment.** One small controller with built-in GFS retention (`hourly`, `daily`, `weekly`, `monthly`)
  and no external backup services.
- **Safety guards.** Empty or shrunken volumes are rejected and forgotten so `latest` remains the last complete
  snapshot. Restores validate inputs before stopping workloads, wait for active backups/verifies to finish, pause
  targeting HPAs, and roll back workload scaling if deleted mid-flight.

## Quickstart

Requirements: Kubernetes 1.29+, an NFS export writable by nodes as root (`no_root_squash` to preserve ownership)
or an SMB share via `csi-driver-smb`, and an NFS client on nodes.

```sh
helm repo add heirloom https://willuhmjs.github.io/heirloom
helm repo update
helm install heirloom heirloom/heirloom -n heirloom-system --create-namespace \
  --set store.create=true \
  --set store.nfs.server=192.168.1.5 \
  --set store.nfs.path=/volume1/k8s-backup
```

Create a `BackupPolicy` in each application namespace:

```yaml
apiVersion: heirloom.io/v1
kind: BackupPolicy
metadata: {name: gitea-db, namespace: gitea}
spec:
  storeRef: default
  schedule: "0 * * * *"
  source:
    type: postgres
    postgres:
      image: postgres:16
      host: postgres.gitea.svc
      passwordSecretRef: {name: postgres, key: password}
  verify:
    schedule: "0 4 * * 0"
    database: gitea
    sql: ["select count(*) > 100 from repository"]
---
apiVersion: heirloom.io/v1
kind: BackupPolicy
metadata: {name: gitea-data, namespace: gitea}
spec:
  storeRef: default
  schedule: "0 3 * * *"
  source:
    type: files
    files: {pvc: gitea-data, exclude: ["*.tmp", "cache/"]}
```

```console
$ kubectl get backuppolicies -A
NAMESPACE   NAME         TYPE       SCHEDULE    LAST   SNAPSHOTS   VERIFIED   HEALTHY
gitea       gitea-db     postgres   0 * * * *   4m     26          true       True
gitea       gitea-data   files      0 3 * * *   9h     14          true       True
```

Trigger an on-demand backup by changing `spec.trigger.manual` (for example `"now-1"`). Additional manifests are in
[`examples/`](examples).

Supported sources:
- **files**: `restic backup` from the volume root (supports `subPath` and `exclude`).
- **sqlite**: online backup API plus `integrity_check`.
- **postgres**: `pg_dump` per database plus `pg_dumpall` globals.
- **command**: `exec` a dump command inside the application pod and store gzipped stdout with optional quiesce hooks.

## Restore

```yaml
apiVersion: heirloom.io/v1
kind: Restore
metadata: {name: gitea-db-oops, namespace: gitea}
spec:
  policyRef: gitea-db
  from: latest                           # or a restic snapshot hex id, e.g. 4a1c9f2e
  databases: [gitea]
  scaleDown: [{kind: Deployment, name: gitea}]
```

```console
$ kubectl get restores -n gitea
NAME             POLICY     FROM       PHASE       MESSAGE
gitea-db-oops    gitea-db   4a1c9f2e   Succeeded
```

Before scaling anything down, the controller validates `from`, `paths`, `databases`, and target PVCs. Restores for
the same policy queue sequentially, pause Flux reconciliation on `scaleDown` workloads, quiesce targeting HPAs, and
restore workloads if the `Restore` is deleted mid-flight. File restores support `paths`, `targetPVC`, and `delete`
(carrying the policy's `exclude` patterns; `delete` + `paths` is rejected).

**Manual recovery.** Snapshots are stored in restic's pack format rather than browsable timestamp folders. You can
recover directly using any `restic` binary (one is bundled in the heirloom image):

```sh
restic -r /mnt/nas/gitea/gitea-data/restic --insecure-no-password restore latest --target ./recovered
# also: snapshots, ls, dump
```

For encrypted stores, set `RESTIC_PASSWORD` to the policy's derived key instead of passing `--insecure-no-password`.
Step-by-step recovery procedures are in [`docs/RESTORE-RUNBOOKS.md`](docs/RESTORE-RUNBOOKS.md).

## Architecture

```mermaid
flowchart LR
  subgraph k8s[Kubernetes]
    direction LR
    P[BackupPolicy<br/>one per app] --> C((heirloom<br/>controller))
    R[Restore] --> C
    C -- "one Job per due run" --> J["mover pod<br/>restic · pg_dump · sqlite3"]
    V[(PVC)] --> J
    D[(Postgres)] --> J
  end
  J -- "restic repo, NFS/SMB" --> N[("NAS<br/><namespace>/<policy>/restic/")]
```

- **Controller scheduling:** The manager creates one Job per due slot (supporting `timeZone` and per-policy `jitter`),
  prevents overlapping backup/verify/restore runs on the same repository, and prunes finished Jobs.
- **Tenant isolation:** Each mover pod mounts only its `<namespace>/<policy>` directory (`subPath`), its source PVC,
  and `/scratch` for restic's cache and staging. The manager never mounts the store.
- **Status and observability:** Results travel via `/dev/termination-log`. The controller exposes `Ready` and `Healthy`
  conditions (including `Stale` for overdue backups), Kubernetes Events, and authenticated TLS Prometheus metrics
  (`:8443/metrics`).
- **Bundled restic:** The container image builds `restic` 0.20.0 statically (`CGO_ENABLED=0`) and probes it during the
  image build so the same binary runs inside both the heirloom image and user-chosen Postgres mover images. For
  large SQLite or Postgres restores/verifies, configure `pod.scratchStorageClassName`.

Full operational details are in [`docs/REFERENCE.md`](docs/REFERENCE.md).

## Comparison

| | heirloom | VolSync | k8up | Velero |
|---|---|---|---|---|
| Backup format | restic repository on NFS/SMB (local backend) | restic or rclone repository | restic repository | Kopia/restic repository |
| Required backend | NFS export or SMB share | restic/S3 or similar | S3 or similar | S3-compatible object store |
| Database-consistent dumps | built in (Postgres, SQLite) + `command` `exec` | bring your own hook | pre-backup command | hooks |
| Automated restore testing | built in (`verify`) | no | no | no |
| Backs up Kubernetes objects | no (use GitOps) | no | no | yes |
| Encryption | optional (`spec.encryption`) | yes | yes | yes |

Velero fits full-cluster and namespace object migration. VolSync and k8up fit encrypted offsite replication to object
storage. heirloom is built for self-hosted NFS/SMB storage with deduplicated history and automated restore checks.

## Status

The API is `heirloom.io/v1` and follows semver. Test coverage includes:
- Unit tests for retention, runner operations, and controller state machines (`go test ./...`).
- End-to-end tests in [`scripts/e2e.sh`](scripts/e2e.sh) against a real `kind` cluster and NFS server covering
  backups, deduplication, retention, verify, restores, safety guards, and authenticated metrics.

Known limits are documented in [`docs/REFERENCE.md`](docs/REFERENCE.md#limitations) and the security model in
[`SECURITY.md`](SECURITY.md).

## FAQ

**Why NFS or SMB?** NFS is supported by nearly every NAS and works directly with restic's local backend while
preserving ownership and symlinks. SMB via `csi-driver-smb` works as well since restic repositories do not depend on
POSIX ownership or symlinks on the share itself.

**Why are repositories unencrypted by default?** Losing the encryption key makes backups unrecoverable, and many
homelab NAS setups already rely on export ACLs and disk-level NAS encryption. When cluster-side encryption is needed,
enable `spec.encryption` on the `BackupStore`.

**What happens if the operator is down?** In-flight Jobs complete, scheduled runs pause until the manager returns (a
missed slot runs once), and `Healthy` transitions to `False/Stale` if overdue. Existing snapshots remain intact and
restorable with `restic`.

**Does it back up Deployments, Secrets, and CRDs?** No. Manage manifests in Git (Flux, Argo CD) and use heirloom for
persistent data.

**What about MySQL, MongoDB, or Redis?** Use the `command` source to `exec` your database's dump tool inside its
running pod (`mysqldump`, `mongodump`, `redis-cli`) with optional pre/post quiesce commands.

## Development

```sh
make build test lint          # build, unit tests, vet
make manifests                # regenerate CRDs after changing api/
scripts/e2e.sh                # full end-to-end test (Docker, kind, kubectl, Helm)
```

Contributions are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache-2.0, see [LICENSE](LICENSE).
