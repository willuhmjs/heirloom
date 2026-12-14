# Contributing

Contributions are welcome. Keep changes focused and well tested.

## Ground rules

- **Recovery stays independent of the operator.** Snapshots are standard restic repositories so users can always
  recover directly with the `restic` binary, even without heirloom running.
- **Safety beats features.** The controller deletes old snapshots and scales workloads. Prefer explicit validation
  and clear error messages over guessing, and include tests for safety guards.
- **Document what you tested.** If a change touches NFS/SMB behavior, a specific NAS, or a database version, note
  what environment you tested against.

## Setup

```sh
go version        # see go.mod for the minimum
make build test lint
```

`make manifests` regenerates the CRDs from `api/v1` and syncs them into `charts/heirloom/crds/` and
`internal/crds/manifests/`. CI fails if generated files are out of date.

## Tests

- `go test ./...` runs unit and integration tests. The runner tests invoke `restic` and `sqlite3` when installed and
  skip if missing; ownership tests require root and skip otherwise.
- `scripts/e2e.sh` provisions a `kind` cluster and NFS server to test the full workflow (requires Docker, `kind`,
  `kubectl`, and `helm`). Pass `KEEP=1` to leave the cluster running for inspection.

## Pull requests

- Keep one logical change per PR, and include a regression test for bug fixes.
- Update [`docs/REFERENCE.md`](docs/REFERENCE.md) and [`README.md`](README.md) when behavior changes, and
  [`CHANGELOG.md`](CHANGELOG.md) for user-visible changes.
- Keep `heirloom.io/v1` API changes additive and document upgrade notes in [`docs/UPGRADING.md`](docs/UPGRADING.md).

## Reporting security issues

Please report vulnerabilities privately; see [SECURITY.md](SECURITY.md).
