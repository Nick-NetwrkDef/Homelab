# Proxmox package maintenance validation

Phase 3H established a rolling maintenance process for the three Proxmox VE hosts and a separate procedure for Proxmox Backup Server (PBS). The [Ansible maintenance workflow](../ansible/README.md#package-maintenance) describes how the audit, planning and installation stages fit together.

## Hypervisor maintenance

The hosts were initially updated and rebooted to establish a consistent software baseline. Debian stable and security repositories and the Proxmox no-subscription repository were used; enterprise and test repositories remained disabled.

| Validation | Result |
| --- | --- |
| Full cluster audit | Passed after resolving an NFS protocol mismatch |
| APT index refresh and upgrade simulation | Passed on all three nodes; no removals proposed |
| Installation syntax and scope checks | Passed |
| Multi-node execution and check-mode rejection | Passed |
| Incorrect approval rejection | Passed |
| Authorized installation and reboot | Completed on all three hosts, operator-confirmed |
| Post-reboot audit and firewall verification | Run on all three hosts, operator-confirmed |

The initial audit failure exposed a real storage configuration inconsistency rather than a package problem. The [storage validation record](proxmox-storage-validation.md#phase-3h-nfs-protocol-change) explains the protocol mismatch and remediation.

The original maintenance playbooks were tested in the homelab. The public versions replace deployment-specific storage dependencies with inventory variables; their sanitized configuration needs local validation before execution. The planning results establish the proposed transactions, not their final installed package lists. Final software versions and detailed post-maintenance guest states were not retained in the supplied results. Repository and storage reports still require operator review, and maintenance must stop if cluster or service health cannot be established.

## PBS maintenance

PBS runs inside a VM and is updated independently of the Corosync cluster. A maintenance window must account for scheduled backup and datastore tasks, and the operator must have recovery access and an independent configuration backup.

Before installation, review configured repositories, disk capacity, package integrity, held packages and active tasks. Refresh APT metadata with `apt-get -o APT::Update::Error-Mode=any update` and review `apt-get -s dist-upgrade`. If the transaction is acceptable, install using `apt-get --no-remove dist-upgrade` and review configuration prompts. Check package integrity before a controlled PBS reboot.

After reboot, verify the installed and running PBS versions, kernel, failed services, backup and proxy services, the local cache mount, datastore registration and remote management connectivity. From the PVE nodes, confirm the PBS storage is active and review subsequent backup results.

The PBS upgrade and reboot were completed. The installed and running PBS versions matched, the updated kernel booted, no failed systemd units were reported, required services were active, and the cache and datastore remained available. PVE backup storage access was confirmed from a hypervisor. A new workload backup or restore after this update was not established by the retained evidence.

See the [backup and recovery procedure](proxmox-backup-recovery.md) for independent PBS recovery and workload restoration.
