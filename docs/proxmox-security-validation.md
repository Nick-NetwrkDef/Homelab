# Proxmox security validation

Phase 3 builds on the operational cluster by separating administrative and automation identities, establishing verified API access and adding host-level filtering. The record below describes the implementation and the validation performed in the homelab. Actual deployment values, identities and operational logs remain outside the public repository.

## Baseline and identity management

Before changing the cluster, the security baseline reviewed authentication realms, accounts, role assignments, API token configuration, SSH settings, listening services, firewall state, certificates, local logs and backup administration. Reviewing the existing state provided a way to distinguish controls that were already in place from changes needed during this phase.

The new named administrator uses the Proxmox realm and receives permissions through a group. Administrative MFA enrollment was verified for the active human accounts. An obsolete Proxmox identity was disabled and its direct permission assignment removed. The local Linux account and SSH configuration were reviewed separately, since Proxmox account permissions do not control Linux host access.

Controller SSH and Ansible execution succeeded on all three nodes after the authentication changes. Effective group-based administrative permissions were checked through the Proxmox CLI.

## API authentication and certificate trust

A dedicated privilege-separated API token was created for future infrastructure provisioning. The initial user and token permissions grant audit access only. The public cluster CA was obtained through a trusted SSH connection and used to verify HTTPS from the control environment.

The TLS checks identified an outdated node certificate identity. After correcting the node certificate, all three Management endpoints passed certificate verification. Requests without credentials returned HTTP 401, and authenticated read-only requests returned HTTP 200. OpenTofu resources have not been provisioned yet.

## Firewall deployment

The native Proxmox nftables firewall was selected for host-level filtering. Shared rules and node exceptions were staged through Ansible while enforcement was disabled. The datacenter switch and host settings were then enabled in a controlled sequence.

The first two hosts were empty. The remaining host's running guests were shut down before the backend transition and the intended running workloads were restarted afterward. This separated the network change from guest lifecycle changes and reduced the risk of affecting the entire cluster at once.

| Validation | Observed result |
| --- | --- |
| Backend and configuration | All three hosts reported nftables enabled and host enforcement active. |
| Effective policy | Generated shared and applicable node-specific rules matched the expected allow rules and default inbound DROP verdict. |
| Cluster health | All three members retained quorum and both Corosync peer connections. |
| Management access | Fresh SSH connections and verified HTTPS requests succeeded. |
| Restricted traffic | Same-subnet connections to a restricted service timed out; at least one target's listening socket was confirmed. |
| Remote access and workloads | The operator confirmed emergency SSH, development workload access and the backup service interface. |
| Backup storage | Backup storage was active after the restart; this is a connectivity check, not a new backup integrity or restore test. |

The generated rules include built-in management, cluster and connection-tracking allowances. The [network architecture](../architecture/network/README.md#proxmox-host-firewall) describes how host filtering fits with the routed network boundaries.

## Ansible validation

The one-time policy staging operation completed with no failed or unreachable hosts. The initial backend migration and enforcement were performed manually, one node at a time.

The read-only verification play completed with 35 successful tasks and no changes or failures. A subsequent no-change activation run on an already-configured host also passed. The activation playbook was later extended with checks that reject unexpected or missing staged allow rules before changing the node's configuration. The recorded live results precede that guard, and the automated mutating activation path was not exercised. The working firewall was left in place.

The [Ansible documentation](../ansible/README.md#proxmox-firewall-automation) describes the staging, activation, verification and recovery procedure and links to the reusable playbooks and illustrative inputs. The actual deployment inventory and its variables remain separate.

## Scope and follow-up

The firewall tests establish representative management access, host filtering, cluster health and connectivity for the running workloads. They do not establish every possible allowed or denied network path, all guest-level policies, uninterrupted application availability or independent backup recovery. Further testing requires separate authorization and consideration of running workloads.

Phase 3F subsequently registered and validated the shared NFS library; see the [storage validation record](proxmox-storage-validation.md). Phase 3G subsequently configured PBS administrative MFA, restricted backup-token permissions, centralized retention, maintenance jobs, authenticated SMTP and an independent encrypted configuration export. See the [backup validation record](proxmox-backup-validation.md) for the evidence and remaining recovery checks. Final security validation remains before infrastructure provisioning begins.
