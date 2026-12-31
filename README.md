# Homelab

I built this lab to run applications and learn how to rebuild them when a machine fails. Three Proxmox VE hosts share configuration and cluster membership. Each guest runs from one host's SSD. That choice keeps the NAS out of the path for normal disk I/O, but recovering a guest after losing its host takes a restore.

**Phase 3 is complete.** The cluster has named administrators, MFA, host firewalls, a shared media library, scheduled backups, local logging and a rolling update procedure. **Phase 4B is in progress.** The [provisioning design](architecture/provisioning/README.md) and [OpenTofu sandbox foundation](opentofu/README.md) establish the standards and initial project structure for new guests. Remote state integration and write-enabled provisioning are still pending.

```mermaid
flowchart TB
    admin["Ansible controller"] -->|SSH| pve["Three Proxmox VE hosts"]
    net["UniFi routing and VLANs"] --- pve
    pve -->|Guest disks| ssd["Local SSDs"]
    pve -->|ISOs and templates| nas["QNAP NAS"]
    pve -->|Guest backups| pbs["Proxmox Backup Server VM"]
    nas -->|HBS| config["Off-site configuration copies"]
    pbs -->|S3| backups["Off-site guest snapshots"]
```

## Build the lab

Start with the [configuration conventions](docs/configuration.md). All addresses, names and inventory examples are illustrative. Use your own ignored inventory for any connection to real hosts.

| Step | What to do | Why it comes here |
| --- | --- | --- |
| 1 | [Set up the network](architecture/network/README.md) | Give management, cluster traffic, storage and guests separate paths before connecting workloads. |
| 2 | [Prepare the hosts](architecture/proxmox/README.md) and [NAS](architecture/storage/README.md) | Pick the host that keeps its guests and configure the shared export. |
| 3 | [Set up Ansible](ansible/README.md) | Verify each host's identity and access from outside the cluster. |
| 4 | [Set up backups and practice recovery](docs/proxmox-backup-recovery.md) | Protect any existing guests before changing membership. |
| 5 | [Build and secure the cluster](docs/proxmox-setup.md) | Join empty hosts, set permissions, enable filtering in stages and register the library once. |
| 6 | [Operate the lab](docs/operations.md) | Set journal limits, route alerts and update one host at a time. |

**Already clustered?** Start with [read-only checks](ansible/README.md#check-the-running-cluster) or [troubleshoot a symptom](architecture/observability/README.md). Skip the formation plays.

## Roadmap

| Phase | Status | What changes |
| --- | --- | --- |
| 1. Infrastructure | Complete | Configure UniFi, standalone hosts, NAS and recovery paths. |
| 2. Cluster | Complete | Form a three-member Corosync cluster with Ansible. |
| 3. Security and management | Complete | Control access and establish repeatable maintenance, backup and health checks. |
| 4. [Provisioning](architecture/provisioning/README.md) | In progress | OpenTofu creates guests, cloud-init initializes them, Ansible configures services and a controlled pipeline manages changes. |
| 5. Kubernetes | Planned | Run three K3s control-plane VMs with embedded etcd and Cilium networking. |
| 6. Workload security | Planned | Apply Cilium policies, inspect flows with Hubble and evaluate Tetragon. |
| 7. Applications | Planned | Place NetworkWatch, n8n, agents and supporting services in Kubernetes or standalone guests according to their requirements. |
