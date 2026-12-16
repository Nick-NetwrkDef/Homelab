# Homelab

I am building this homelab to run my own applications and develop a better understanding of infrastructure, distributed systems, cybersecurity and automation. The goal is to have an environment where I can provision isolated workloads, deploy software and test security tools without having to configure the underlying infrastructure for every new project.

The repository documents the architecture, the reasoning behind design decisions and the infrastructure code as it is introduced. Network addresses and other deployment-specific examples in this repository are illustrative. Actual inventories, credentials and infrastructure state are kept out of this public repository.

## Architecture overview

The physical environment consists of a desktop, two Lenovo ThinkCentres, UniFi networking equipment and a QNAP NAS. Proxmox VE runs on the three compute hosts, with a combined 18 CPU cores, 36 threads and 64 GB of RAM.

The intended architecture separates physical infrastructure, virtualization and application orchestration. UniFi manages the physical network and VLAN boundaries, Proxmox manages virtual infrastructure, and K3s will manage containerized applications. Ansible, OpenTofu and cloud-init will automate different parts of the infrastructure.

```mermaid
flowchart TB
    network["UniFi<br/>Routing, VLANs and firewall"]
    proxmox["Proxmox VE<br/>Three-node Corosync cluster"]
    guests["Virtual machines and LXCs"]
    k3s["K3s and etcd<br/>Planned Kubernetes cluster"]
    apps["Applications and services"]
    security["Cilium and Hubble<br/>Planned workload networking and visibility"]
    automation["Ansible control environment<br/>OpenTofu and cloud-init planned"]
    pbs["Proxmox Backup Server"]
    nas["QNAP NAS<br/>Shared file storage and HBS 3"]
    wasabi["Wasabi object storage"]

    network --> proxmox
    proxmox --> guests
    guests --> k3s
    guests -->|"Standalone workloads"| apps
    k3s --> apps
    k3s --- security
    automation -.-> proxmox
    automation -.-> guests
    guests -->|"Workload backups"| pbs
    pbs --> wasabi
    proxmox -->|"Shared NFS library"| nas
    nas -->|"Separate NAS backups"| wasabi
```

The physical network, three-node Proxmox cluster, NAS and workload backups are in use. The NAS is registered as permanent shared NFS library storage on all three Proxmox nodes. Cluster formation was automated with Ansible and validated through controlled node shutdowns. Infrastructure provisioning and Kubernetes remain planned.

## Implementation roadmap

| Phase | Status | Implementation and purpose |
| --- | --- | --- |
| 1. Infrastructure preparation | Complete | Manually configure UniFi, install and standardize Proxmox, establish network segmentation, configure the NAS, and verify workload backups, NFS access and NAS backup recovery. This provides a known baseline before introducing clustering. |
| 2. Proxmox cluster creation and validation | Complete | Establish an Ansible control environment and inventory, validate the existing hosts, create the Corosync cluster over the dedicated transport VLAN and join the nodes individually. Verify membership, quorum and existing workloads. |
| 3. Cluster security and management | Core scope implemented; follow-up tests deferred | Establish centralized identities, MFA, RBAC, scoped API authentication and host firewall policies. Register shared library storage, improve backup management, establish rolling package maintenance and a local logging and health verification baseline. |
| 4. Infrastructure provisioning | Planned | Use OpenTofu to provision VMs and containers through the Proxmox API, cloud-init to initialize supported guests, and Ansible to configure operating systems and services. Keep credentials and infrastructure state separate from the repository. |
| 5. Kubernetes deployment | Planned | Provision K3s node VMs and automate their configuration with Ansible. Work toward a three-node control plane using embedded etcd, with Cilium introduced as the cluster's CNI. |
| 6. Kubernetes networking and security | Planned | Configure Cilium network policies and Hubble observability to control and understand workload communication. Evaluate Tetragon for runtime security and establish the monitoring needed to operate the cluster. |
| 7. Application and service deployment | Planned | Deploy NetworkWatch, n8n, AI agents and supporting services such as DNS. Use Kubernetes or standalone guests according to the workload's requirements, with repeatable deployments and appropriate access controls and backups. |

## Current state

Phase 1 is complete. All three Proxmox hosts have been standardized, the Management and Cluster Transport networks have been tested, and application backups to PBS and Wasabi have been verified. A container restore onto a second physical host was also tested.

The NAS has been configured with RAID 1, snapshots, restricted NFS access and encrypted off-site configuration backups. Shared NFS access was tested across the three hosts, a Wasabi restore was successful, and the NAS services were verified after a controlled reboot.

Phase 2 is complete. Ansible runs from a Linux control environment outside the hypervisors. The project uses uv to manage Python and Ansible dependencies. The inventory, SSH authentication and remote execution have been tested across all three Proxmox hosts.

The [read-only preflight playbook](ansible/playbooks/preflight.yml) validates the inventory, host identity, software consistency, required services, network connectivity and standalone cluster state. It requires the joining nodes to contain no guests and reports the existing guest IDs for comparison after clustering. Normal execution and representative negative tests passed in the homelab.

The [cluster creation](ansible/playbooks/create_cluster.yml) and [node-joining](ansible/playbooks/join_cluster.yml) playbooks successfully initialized the cluster and joined the remaining hosts individually. The shared status checks passed before and after joining. Corosync uses the dedicated transport network, with one vote per member and two required for quorum. Existing guests, storage and backup configuration were preserved. SSH access and the intended SSH settings were verified after formation.

Controlled node shutdowns demonstrated that two members retain quorum, a single member loses quorum, and configuration access recovers when the other members return. Existing non-HA guest processes and states were preserved at the observation points. The [cluster validation record](docs/proxmox-cluster-validation.md) describes the results and limitations. Phase 3 then established the operational security and management baseline.

The first part of Phase 3 established the security baseline, centralized administrative identities, MFA, group-based permissions and a separate read-only API identity for future infrastructure provisioning. The Proxmox nftables host firewall is active on all three nodes. The rollout was performed one host at a time and validated through management connectivity, cluster health and workload access checks. The reusable [firewall staging](ansible/playbooks/configure_firewall.yml), [single-node activation](ansible/playbooks/activate_firewall.yml) and [verification](ansible/playbooks/verify_firewall.yml) playbooks are included with illustrative inventory variables. The [security validation record](docs/proxmox-security-validation.md) explains the results and the limits of the tests.

Phase 3F registered the NAS library as shared NFS storage through the [Ansible registration playbook](ansible/playbooks/configure_nfs_storage.yml). Its content types are limited to ISO images and LXC templates. All three nodes reported active storage, and cross-node file access, root-squashed ownership and test-file cleanup were verified. The [storage validation record](docs/proxmox-storage-validation.md) explains the results and remaining checks.

Phase 3G secured PBS administration with MFA, moved backup retention to PBS, reduced the backup token to DatastoreBackup, and configured twice-weekly backups and scheduled maintenance. SMTP target delivery was tested from all three hypervisors and PBS. An encrypted PBS configuration export was validated and copied to the administrative workstation and NAS. The existing NAS backup job selects the configuration share, although recovery of the new archive from object storage has not been tested. See the [backup and recovery procedure](docs/proxmox-backup-recovery.md) and [backup validation record](docs/proxmox-backup-validation.md).

Phase 3H established an operator-controlled package maintenance process. The [audit](ansible/playbooks/audit_packages.yml), [planning](ansible/playbooks/plan_updates.yml) and [installation](ansible/playbooks/apply_updates.yml) playbooks were tested during rolling hypervisor maintenance, with PBS maintained separately. See the [maintenance validation record](docs/proxmox-maintenance-validation.md) for the results and remaining manual checks.

H7 standardized persistent system journals on the hypervisors and PBS. The read-only [health verification playbook](ansible/playbooks/verify_health.yml) passed across all three hypervisors, with PBS verified separately. Native notification configuration was reviewed; additional native delivery tests and NAS/UniFi logging and alert checks remain unconfirmed. See the [observability architecture](architecture/observability/README.md) and [validation record](docs/observability-validation.md).

Full VM restoration, replacement PBS recovery, an independent local workload backup, shared guest disks, automated Proxmox HA and desktop GPU passthrough remain outside the completed scope.

## Documentation

| Document | Scope |
| --- | --- |
| [Network architecture](architecture/network/README.md) | VLANs, routing, firewall boundaries and remote access. |
| [Proxmox architecture](architecture/proxmox/README.md) | Physical hosts, virtualization, storage, backup and recovery, and the operational Corosync cluster. |
| [Storage architecture](architecture/storage/README.md) | NAS storage, NFS access, snapshots, off-site backups and planned infrastructure integrations. |
| [Observability architecture](architecture/observability/README.md) | Existing local metrics, logging, health verification and native alerting. |
| [Ansible](ansible/README.md) | Control environment, example inventory, cluster formation, firewall, storage, maintenance, logging and health verification playbooks. |
| [Cluster validation](docs/proxmox-cluster-validation.md) | Formation, membership, quorum and controlled node recovery results. |
| [Security validation](docs/proxmox-security-validation.md) | Identity, API authentication, firewall rollout and validation results. |
| [Storage validation](docs/proxmox-storage-validation.md) | NFS registration, mount checks, cross-node access and cleanup. |
| [Backup and recovery procedure](docs/proxmox-backup-recovery.md) | Backup policy, maintenance, notifications, encrypted configuration exports and disaster recovery. |
| [Backup validation](docs/proxmox-backup-validation.md) | Backup management results and outstanding recovery tests. |
| [Package maintenance validation](docs/proxmox-maintenance-validation.md) | Rolling host updates, PBS maintenance and validation results. |
| [Observability validation](docs/observability-validation.md) | Journal retention, infrastructure health and outstanding delivery checks. |
| [Configuration conventions](docs/configuration.md) | Example inventories, private deployment configuration and credential handling. |

Implementation code and architecture documentation will be added as each stage is tested. Public contributions contain reusable automation and illustrative configuration; live deployment values remain separate.
