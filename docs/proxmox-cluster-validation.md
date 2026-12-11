# Proxmox cluster validation

Phase 2 established the three-node Proxmox cluster using Ansible. The following results describe the completed deployment and controlled failure testing. Deployment addresses, credentials, workload identifiers and raw operational output are kept separate from this repository.

## Formation

The standalone preflight validated inventory topology, software consistency, host identity, required services, network connectivity and the absence of an existing cluster. Time synchronization, system health, backup availability and recovery access were reviewed before creation.

The [creation playbook](../ansible/playbooks/create_cluster.yml) initialized the original host. Its shared status verifier retried read-only status checks while the cluster converged, then confirmed the single-member cluster. The [joining playbook](../ansible/playbooks/join_cluster.yml) added the two empty hosts sequentially and verified membership, online state and quorum before and after each join. Both playbooks completed without failed or unreachable hosts. The existing guest and storage configuration was preserved.

Controller access and the intended SSH settings were verified after formation. MFA enrollment and validation belong to the subsequent security phase. Cluster formation can modify the SSH daemon configuration, so the effective SSH settings and fresh connections need to be checked rather than assuming the pre-formation configuration was retained.

## Post-formation validation

| Check | Result |
| --- | --- |
| Cluster membership | All three hosts reported the same configuration revision and membership. |
| Voting | Three expected and total votes, one per member, with two required for quorum. |
| Corosync transport | KNET over UDP on Link 0; all six directed peer connections enabled and connected. |
| Distributed configuration | pmxcfs active and mounted on all three hosts; shared configuration hashes matched and guest configurations were visible across the cluster. |
| SSH | Controller access and all six directed peer SSH connections verified. |
| Workloads | Existing guests remained on their original host in the expected states. |
| Storage and backups | Local storage active, intended backup access available and the existing backup job preserved. |

The status, transport and configuration checks were performed separately from the formation playbooks. Backup inventory access does not establish a new restore test or independent recovery of the backup server.

## Controlled failure testing

The two joining hosts contained no guests, the HA resource inventory was empty, and the original host remained powered on. The tests used graceful shutdowns followed by normal startup rather than stopping cluster services or changing vote configuration.

| Scenario | Available votes | Required votes | Quorum |
| --- | --- | --- | --- |
| All members online | 3 | 2 | Yes |
| One member shut down | 2 | 2 | Yes |
| Member restored | 3 | 2 | Yes |
| Two members shut down | 1 | 2 | No |
| One member restored | 2 | 2 | Yes |
| All members restored | 3 | 2 | Yes |

Corosync formed new membership views as nodes left and returned, while the configured membership and expected votes remained unchanged. The last remaining member reported that quorum-dependent activity was blocked.

The permissions reported by `stat -c '%A %a %n' /etc/pve/local` changed from `755` to `555` during quorum loss. The Corosync configuration remained readable. No configuration write was attempted. When enough members returned, quorum and the writable permission state recovered. Once all three hosts were back online, connectivity and guest states were verified again.

VM process IDs and the original host's boot time were unchanged at the observation points, and container states were preserved. This demonstrates the distinction between cluster management availability and the runtime state of existing non-HA workloads. It does not establish uninterrupted application-level service availability.

## Scope and follow-up

The tests verified graceful node unavailability, quorum enforcement and normal membership recovery. Abrupt hardware failure, switch failure, network partitions, failure of the workload host itself, HA fencing, guest relocation and storage failover were not tested. The hosts still depend on the same switching infrastructure and local guest disks. Offline verifier fixtures were deferred, although the positive-path runtime checks passed during formation.

The [Ansible formation procedure](../ansible/README.md#cluster-formation) is retained for reference. It is not a routine health check or recovery procedure for the formed cluster. Future disruptive tests need separate authorization and a review of current workloads, backup activity, HA configuration and recovery access.

Phase 3 is underway. The [security validation record](proxmox-security-validation.md) covers identity management, API access and host firewall enforcement. The shared NFS library was subsequently registered and validated during Phase 3F; see the [storage validation record](proxmox-storage-validation.md). Phase 3G subsequently configured backup management and independent configuration exports; see the [backup validation record](proxmox-backup-validation.md). Full VM and replacement PBS recovery testing, independent local workload backups, shared guest disk storage, HA, infrastructure provisioning and Kubernetes remain separate work.
