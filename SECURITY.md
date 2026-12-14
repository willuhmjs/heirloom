# Security policy

## Reporting a vulnerability

Please report security problems privately through GitHub: **Security tab -> "Report a vulnerability"**. Do not open
a public issue. There is no bounty or formal SLA, but valid reports are investigated promptly and fixed before
disclosure.

## Supported versions

Only the latest release is supported. The API is `heirloom.io/v1`.

## Security model

Full details are in [`docs/REFERENCE.md`](docs/REFERENCE.md#security). Summary:

- **Storage boundary and optional encryption.** By default, restic repositories are passwordless
  (`--insecure-no-password`) and the NFS/SMB share ACL is the security boundary. Setting `spec.encryption` on a
  `BackupStore` enables restic encryption with a per-policy password (`HMAC-SHA256` derived from a master password in
  the operator's namespace), so each namespace holds only its own repository key.
- **Namespace isolation.** Anyone permitted to create `BackupPolicy` or `Restore` objects in a namespace is trusted
  as an admin of that namespace and cannot access other namespaces. Each mover pod mounts only its own
  `<namespace>/<policy>` `subPath`, and user-supplied paths are symlink-checked to prevent escaping the mounted volume.
- **Least-privilege execution.** Mover pods run as root only to preserve file ownership, with `AllowPrivilegeEscalation:
  false`, all capabilities dropped except the required file/process capabilities (`CHOWN`, `DAC_OVERRIDE`, `FOWNER`,
  `FSETID`, `KILL`, `SETUID`, `SETGID`), `RuntimeDefault` seccomp, and no ServiceAccount token (except `command`
  backups, which use a namespace-scoped `heirloom-executor` ServiceAccount limited to `pods` `get`/`list` and
  `pods/exec` `create`).
- **Controller hardening.** The manager runs non-root (`uid 65532`) with a read-only root filesystem, no capabilities,
  and authenticated/authorized TLS metrics (`TokenReview` + `SubjectAccessReview`).
- **Supply chain.** Releases are built by CI from tags on `main` using pinned GitHub Actions, with SBOM and build
  provenance attached and container images signed keylessly with `cosign`:
  ```sh
  cosign verify ghcr.io/willuhmjs/heirloom:<version> \
    --certificate-identity-regexp 'https://github.com/willuhmjs/heirloom/' \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
  ```

## Threat model limits

- **Malicious writers to the NAS share.** Anyone with write access to the export can tamper with repository contents
  or plant malicious payloads (including SQL dumps or setuid binaries) that a restore would execute or write. Lock
  down export/share permissions to cluster nodes only.
- **Unencrypted stores.** Without `spec.encryption`, anyone who can read the share can read backed-up data and secrets.
