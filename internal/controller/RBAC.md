# RBAC used by the controller

Cluster-scoped (`ClusterRole`):

| apiGroup | resources | verbs |
|---|---|---|
| heirloom.io | backupstores | get, list, watch |
| heirloom.io | backuppolicies, restores | get, list, watch |
| heirloom.io | backuppolicies/status, restores/status, backupstores/status | get, update |
| heirloom.io | restores | update (the `heirloom.io/restore` finalizer) |
| heirloom.io | backuppolicies/finalizers, restores/finalizers | update (blockOwnerDeletion on owned objects) |
| (core) | persistentvolumeclaims | get, create, patch (restore claim check + per-namespace store claim) |
| (core) | persistentvolumes | get, list, create, delete (static PVs for NFS `mountOptions` and SMB stores) |
| (core) | serviceaccounts | get, create, patch (`heirloom-executor` for `command` policies) |
| (core) | pods | get, list, watch (mover pods + scaled-down workload pods) |
| (core) | pods/exec | create (required by RBAC escalation checks to grant `pods/exec` to `heirloom-executor`) |
| (core) | secrets | create (per-policy derived encryption keys; never get/list/update cluster-wide) |
| (core), events.k8s.io | events | create, patch (health transitions and restore phases) |
| rbac.authorization.k8s.io | roles, rolebindings | get, create, patch (`heirloom-executor` Role/RoleBinding) |
| autoscaling | horizontalpodautoscalers | get, list, update, patch (quiesce HPAs during restores) |
| authentication.k8s.io | tokenreviews | create (authenticated metrics) |
| authorization.k8s.io | subjectaccessreviews | create (authorized metrics) |
| batch | jobs | get, list, watch, create, delete (mover Jobs and history pruning) |
| apps | deployments, statefulsets | get, patch (restore scale-down/scale-up) |

Namespaced (`Role` in the manager's own namespace):

- `coordination.k8s.io` `leases`: `get, list, watch, create, update, patch, delete` (leader election)
- `(core), events.k8s.io` `events`: `create, patch`
- `(core)` `secrets`: `get` (read the master encryption password Secret in the operator's namespace only)

Mover pods:

- Non-`command` movers run with no ServiceAccount token (`automountServiceAccountToken: false`).
- `command` backup movers run as the namespace-local `heirloom-executor` ServiceAccount, whose `Role` grants only
  `pods` (`get`, `list`) and `pods/exec` (`create`) in that namespace.
