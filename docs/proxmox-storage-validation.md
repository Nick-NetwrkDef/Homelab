# Proxmox shared storage validation

Phase 3F registered the existing NAS export as cluster-wide storage for installation media. Actual deployment addresses, export paths and raw operational output remain outside the public repository.

## Preflight and registration

Before registration, all three hosts reported active local storage and access to the existing PBS storage. The NFS library was not yet registered. A TCP 2049 connectivity check succeeded from each host after the host firewall rollout.

The [NFS registration playbook](../ansible/playbooks/configure_nfs_storage.yml) checks the expected cluster and intended route, validates the storage content policy and requires NFS service connectivity. It registers the storage definition once through the seed. The operator confirmed that syntax, host targeting and task ordering checks passed. The registration recap and negative scope test were not included in the retained results.

The resulting storage configuration reported a shared NFS backend and the expected content types, ISO images and LXC templates. All three nodes reported the same active storage and matching capacity figures. This represents one shared filesystem rather than three independent copies of its capacity.

## Mount and file access

Detailed mount output from two nodes confirmed NFS over TCP, read/write hard mounts, AUTH_SYS authentication and the expected Management client addresses. A transient SSH timeout prevented collecting the third node's detailed mount output during that check. Access recovered, and subsequent file operations succeeded on all three nodes. The cause of the timeout was not established.

A unique temporary directory was created on the shared library. Before writing, each node verified the expected NFS mount source and the presence of the directory. Each node wrote its hostname to a separate file, then read all three files.

| Check | Result |
| --- | --- |
| Correct export source before each write | 3 of 3 nodes |
| Writes | 3 of 3 |
| Reads | 9 of 9 |
| File and directory ownership | Consistent with the restricted storage identity configured for root squash |
| Test artifact cleanup | Directory absent on all three nodes after removal |

The ownership check confirms the observed identity mapping, not the entire NAS permission policy. The independent listing of the ISO and template directories was not included in the retained results, and ISO upload and template download were not established by this test.

## Scope and follow-up

The library is active across the cluster and the shared file access and cleanup checks passed. The tests do not establish every export permission boundary, behavior during a NAS or network outage, or backup recovery. Unauthorized-client denial was tested during initial infrastructure preparation and was not repeated during registration.

The library contains replaceable installation media and templates. Guest disks and container root filesystems remain on local SSDs, and workload backups remain separate in PBS. The [storage architecture](../architecture/storage/README.md) explains the NAS design, and the [Ansible procedure](../ansible/README.md#shared-nfs-library-registration) describes registration and verification. Phase 3G subsequently implemented backup management and independent configuration exports; see the [backup validation record](proxmox-backup-validation.md).

## Phase 3H: NFS protocol change

A NAS protocol configuration change left the Proxmox mounts requesting an unsupported version. The package audit detected filesystem capacity errors on two hosts, and storage inspection confirmed an existing mount that was no longer usable.

The remediation was to disable the shared storage temporarily, reconcile its protocol options with the NAS, clear the old mounts and re-enable it. Check for active library operations and attached installation media before unmounting. Do not force an unmount or recreate the storage definition.

The subsequent package audit passed on all three nodes. The example inventory requires a server-supported version to be supplied locally, and the registration prerequisite validates its format. Fresh detailed mount output and a repeated cross-node write test were not retained for this change; the original read/write results above refer to the initial deployment.
