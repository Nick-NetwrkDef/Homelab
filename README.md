# Homelab

I am building this homelab to run my own applications and develop a better understanding of infrastructure, distributed systems, cybersecurity and automation. The goal is to have an environment where I can provision isolated workloads, deploy software and test security tools without having to configure the underlying infrastructure for every new project.

The repository documents the architecture, the reasoning behind design decisions and the infrastructure code as it is introduced. Network addresses and other deployment-specific examples in this repository are illustrative. Actual inventories, credentials and infrastructure state are kept out of this public repository.

## Architecture overview

The physical environment consists of a desktop, two Lenovo ThinkCentres, UniFi networking equipment and a QNAP NAS. Proxmox VE runs on the three compute hosts, with a combined 18 CPU cores, 36 threads and 64 GB of RAM.

The intended architecture separates physical infrastructure, virtualization and application orchestration. UniFi manages the physical network and VLAN boundaries, Proxmox manages virtual infrastructure, and K3s will manage containerized applications. Ansible, OpenTofu and cloud-init will automate different parts of the infrastructure.

```mermaid
flowchart TB
    network["UniFi<br/>Routing, VLANs and firewall"]
    proxmox["Proxmox VE<br/>Three hosts, Corosync cluster planned"]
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
    proxmox -->|"NFS library access (tested)"| nas
    nas -->|"Separate NAS backups"| wasabi
```

The diagram shows the intended design. The physical network, standalone hypervisors, NAS and workload backups are in use. NFS access has been tested, but the NAS is not yet registered as permanent Proxmox storage. The Ansible control environment and read-only cluster preflight are operational. Cluster creation and joining playbooks have been implemented and passed static checks, but the cluster has not yet been created. Infrastructure provisioning and Kubernetes remain planned.

## Implementation roadmap

| Phase | Status | Implementation and purpose |
| --- | --- | --- |
| 1. Infrastructure preparation | Complete | Manually configure UniFi, install and standardize Proxmox, establish network segmentation, configure the NAS, and verify workload backups, NFS access and NAS backup recovery. This provides a known baseline before introducing clustering. |
| 2. Proxmox cluster creation and validation | **In progress** | Establish an Ansible control environment and inventory, validate the existing hosts, create the Corosync cluster over the dedicated transport VLAN and join the nodes individually. Verify membership, quorum and existing workloads. |
| 3. Cluster security and management | Planned | Configure centralized users, MFA, RBAC, firewall policies, API access and backup management. Address infrastructure recovery and backup retention before expanding the environment. |
| 4. Infrastructure provisioning | Planned | Use OpenTofu to provision VMs and containers through the Proxmox API, cloud-init to initialize supported guests, and Ansible to configure operating systems and services. Keep credentials and infrastructure state separate from the repository. |
| 5. Kubernetes deployment | Planned | Provision K3s node VMs and automate their configuration with Ansible. Work toward a three-node control plane using embedded etcd, with Cilium introduced as the cluster's CNI. |
| 6. Kubernetes networking and security | Planned | Configure Cilium network policies and Hubble observability to control and understand workload communication. Evaluate Tetragon for runtime security and establish the monitoring needed to operate the cluster. |
| 7. Application and service deployment | Planned | Deploy NetworkWatch, n8n, AI agents and supporting services such as DNS. Use Kubernetes or standalone guests according to the workload's requirements, with repeatable deployments and appropriate access controls and backups. |

## Current state

Phase 1 is complete. All three Proxmox hosts have been standardized, the Management and Cluster Transport networks have been tested, and application backups to PBS and Wasabi have been verified. A container restore onto a second physical host was also tested.

The NAS has been configured with RAID 1, snapshots, restricted NFS access and encrypted off-site configuration backups. Shared NFS access was tested across the three hosts, a Wasabi restore was successful, and the NAS services were verified after a controlled reboot.

Phase 2 is in progress. Ansible runs from a Linux control environment outside the hypervisors. The project uses uv to manage Python and Ansible dependencies. The inventory, SSH authentication and remote execution have been tested across all three Proxmox hosts.

The [read-only preflight playbook](ansible/playbooks/preflight.yml) validates the inventory, host identity, software consistency, required services, network connectivity and standalone cluster state. It requires the joining nodes to contain no guests and reports the existing guest IDs for comparison after clustering. Normal execution and representative negative tests passed in the homelab.

The [cluster creation](ansible/playbooks/create_cluster.yml) and [node-joining](ansible/playbooks/join_cluster.yml) playbooks initialize the seed and add the remaining hosts individually. A shared status check validates membership and quorum before and after each join. Syntax, targeting, task order, standalone preflight and rejection of check mode have been tested. Runtime authentication, cluster formation and status assertions have not yet been exercised.

The next step is controlled cluster formation. Review the [formation procedure](ansible/README.md#cluster-formation) and verify the manual prerequisites before live execution. Existing network settings, storage configuration and seed workloads are to be preserved.

Permanent Proxmox NFS storage registration, shared guest disks, automated Proxmox HA, further infrastructure recovery testing and desktop GPU passthrough remain outside the completed scope.

## Documentation

| Document | Scope |
| --- | --- |
| [Network architecture](architecture/network/README.md) | VLANs, routing, firewall boundaries and remote access. |
| [Proxmox architecture](architecture/proxmox/README.md) | Physical hosts, virtualization, storage, backup and recovery, and the planned Corosync cluster. |
| [Storage architecture](architecture/storage/README.md) | NAS storage, NFS access, snapshots, off-site backups and planned infrastructure integrations. |
| [Ansible](ansible/README.md) | Control environment, dependency setup, example inventory, preflight and cluster formation. |
| [Configuration conventions](docs/configuration.md) | Example inventories, private deployment configuration and credential handling. |

Implementation code and architecture documentation will be added as each stage is tested. Public contributions contain reusable automation and illustrative configuration; live deployment values remain separate.
