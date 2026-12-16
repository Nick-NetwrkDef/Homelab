# Proxmox architecture

Proxmox VE is the virtualization layer of the homelab. It runs directly on three physical machines and provides a common environment for virtual machines and Linux containers. Applications run inside these guests so that the physical hosts can remain focused on virtualization, networking and storage.

The reason for using Proxmox is to separate the lifecycle of an application from the machine it runs on. A development environment can be rebuilt, a container can be restored onto another host, and a Kubernetes node can be provisioned without reinstalling the physical server or interfering with unrelated workloads.

The three hosts have been installed and standardized. The original desktop runs the existing workloads, while the two ThinkCentres are available for expansion. All three hosts are members of an operational Proxmox cluster. Corosync uses the dedicated Cluster Transport network.

The [network architecture](../network/README.md) explains the UniFi VLANs and firewall boundaries in more detail. This document focuses on how Proxmox uses that infrastructure. The addresses in the tables and diagrams are illustrative and do not represent the live host inventory.

## Physical infrastructure

The homelab consists of an existing desktop and two Lenovo ThinkCentre M75q Gen 2 mini PCs. The desktop has more memory, a larger SSD and an NVIDIA GPU, which makes it better suited to development and future GPU-dependent workloads. The ThinkCentres provide additional compute capacity and allow workloads to be distributed across separate physical machines.

| Host | Processor | Cores / threads | RAM | NVMe SSD |
| --- | --- | --- | --- | --- |
| `server` | Intel Core i5-11400F | 6 / 12 | 32 GB | 500 GB |
| `pve-01` | AMD Ryzen 5 PRO 5650GE | 6 / 12 | 16 GB | 256 GB |
| `pve-02` | AMD Ryzen 5 PRO 5650GE | 6 / 12 | 16 GB | 256 GB |
| Total | Mixed Intel and AMD | 18 / 36 | 64 GB | Approximately 1 TB |

These are combined hardware capacities. Memory, CPU and local disk space still belong to the individual machines. A VM cannot use the unused memory of another host simply because the two hosts belong to the same cluster.

There is also a consequence to using different processor vendors. Intel and AMD hosts can participate in the same Proxmox cluster, but live VM migration between the two vendors is not a supported configuration. Workload placement and future failover decisions need to account for that difference.

## How virtualization is organized

Proxmox VE uses Debian as its operating system and provides two ways to run guests.

| Guest type | How it works | Role in the homelab |
| --- | --- | --- |
| QEMU/KVM virtual machine | Runs a separate guest kernel and operating system using hardware virtualization. | Development environments, backup infrastructure and future Kubernetes nodes. |
| LXC container | Uses Linux namespaces and cgroups while sharing the Proxmox host's kernel. | Lightweight Linux workloads such as Hermes and the LLM container. |

VMs are useful when a workload needs its own kernel, a different operating system or a more isolated execution environment. LXC containers generally use fewer resources, but sharing the host kernel introduces a different security boundary. Unprivileged containers are preferred where the application supports them.

Docker and K3s belong inside guests rather than directly on the hypervisor. This keeps application packages, dependencies and container networking separate from the system responsible for running the VMs.

### Diagram 1: physical hosts and workloads

```mermaid
flowchart TB
    switch["UniFi managed switch"]
    switch --- desktop
    switch --- mini1
    switch --- mini2

    subgraph desktop["server | Desktop"]
        pve0["Proxmox VE"]
        pve0 --> dev["VM: dev-workstation"]
        pve0 --> pbs["VM: Proxmox Backup Server"]
        pve0 --> hermes["LXC: hermes-2"]
        pve0 --> llm["LXC: llm"]
    end

    subgraph mini1["pve-01 | ThinkCentre"]
        pve1["Proxmox VE"]
        pve1 --> empty1["Available for new guests"]
    end

    subgraph mini2["pve-02 | ThinkCentre"]
        pve2["Proxmox VE"]
        pve2 --> empty2["Available for new guests"]
    end
```

This is the current workload placement, not the final distribution. The LLM container is currently stopped. The ThinkCentres have no permanent guests, and no workloads have been migrated as part of the host standardization.

## Host configuration

Before introducing clustering, all three hosts were brought to the same software baseline. At the time of validation, each was running Proxmox VE 9 on Debian 13. All hosts were standardized on the same Proxmox and kernel baseline.

| Configuration | Design |
| --- | --- |
| Package repositories | Debian stable and security repositories, plus the Proxmox no-subscription repository. Enterprise repositories are disabled because these hosts do not have subscriptions. |
| Software updates | Packages and kernels are maintained per host. Ansible audits and plans updates across the cluster, with operator-approved installation on one node at a time. |
| Time synchronization | Chrony keeps the host clocks synchronized. |
| Name resolution | The UniFi gateway provides DNS. Local host entries map all three node names to their Management addresses. |
| Hardware health | NVMe SMART data, LVM-thin utilization and CPU microcode were checked on each host. |

The correct Intel or AMD microcode package is installed on each machine, and all three SSDs passed their SMART health assessments. SSD wear and NVMe error counters are part of the hardware health checks.

Firmware maintenance and IOMMU validation are separate from the initial cluster deployment. GPU passthrough will require its own hardware and virtualization checks.

Proxmox cluster configuration is managed differently from host configuration. Package repositories, network interfaces, Linux accounts and the SSH daemon remain local to each host. Proxmox users, roles, MFA and storage definitions are managed through the cluster filesystem. Cluster-wide access management was configured after formation. This separates local host administration from shared cluster configuration.

### Package maintenance

Proxmox updates can restart services or install a kernel that requires a reboot. Maintenance is performed one host at a time so the remaining two members can retain quorum. Ansible collects host health information, simulates package changes and requires explicit approval before installation. The operator controls guest shutdowns, migrations and reboots.

PBS is maintained separately inside its VM. Maintenance on its underlying hypervisor can temporarily interrupt backup access, so backup availability is checked before and after the planned outage. The cluster, storage, firewall and intended guest states are reviewed after each maintenance window. See the [maintenance workflow](../../ansible/README.md#package-maintenance) and [validation record](../../docs/proxmox-maintenance-validation.md).

### Ansible control environment

Ansible runs from a Linux environment outside the Proxmox hosts and connects to them over SSH on the Management network. The controller can still be used if a hypervisor is unavailable. Python and Ansible dependencies are installed in a project environment managed by uv, rather than installing Ansible on each hypervisor.

The initial automation uses a dedicated, passphrase-protected SSH key with host identity verification and noninteractive authentication. Cluster administration requires root-level privileges. The example inventory uses root public-key authentication; the design disables password authentication on the hosts and agent forwarding on the controller. Access to the Management network and the private key must be restricted to authorized operators. Proxmox manages root authorized keys as part of its configuration, so existing keys and managed files should be preserved and access verified again after a node joins.

The inventory separates the initial cluster member from the joining hosts and records the intended Corosync address independently of the SSH connection address. Inventory parsing, controller SSH and all six directed peer SSH connections have been verified. The intended SSH baseline was verified again after formation. Centralized administrative identities and MFA were configured during Phase 3. See the [Ansible documentation](../../ansible/README.md) for the reusable setup and example inventory.

The [cluster preflight](../../ansible/playbooks/preflight.yml) validates inventory topology on the controller before inspecting each host over SSH. It compares Proxmox manager builds and running kernels across the hosts rather than requiring specific versions. It also checks the required Proxmox services, interface addresses, routing, peer reachability and the absence of existing Corosync configuration. The joining nodes must contain no guests, and the seed's existing guest IDs are reported so they can be compared after cluster formation.

The automated checks passed during homelab testing. Time synchronization, system health and backup readiness remain manual prerequisites. The preflight does not create a cluster or repair failed checks.

## Identity and API access

The Proxmox authentication realm provides an identity that can be used across cluster members without requiring a corresponding Linux account on every host. Linux PAM authentication, local privileges and SSH remain separate from Proxmox role-based access control.

| Identity type | Intended use |
| --- | --- |
| Named administrator | Everyday web administration through a group-based Administrator assignment and MFA |
| Built-in privileged administrator | Host administration and recovery, with Proxmox MFA and separate public-key SSH authentication |
| Dedicated API identity | Infrastructure automation through a scoped, privilege-separated token |

Human administration and automation use different credentials. TOTP and recovery keys protect the active human Proxmox accounts. Ansible continues to use its dedicated SSH key rather than the personal administrator's credentials. The future OpenTofu provider has a separate API identity with audit-only privileges at this stage.

A privilege-separated Proxmox API token can only exercise permissions granted to both its parent user and the token. This makes it possible to grant the automation the permissions it needs without giving it unrestricted administrative access. Provisioning privileges will be defined once the OpenTofu resources are introduced.

The controller verifies HTTPS using the public cluster CA and the node certificate's identity. During validation, a certificate identity mismatch required correction before the API test could succeed. The resolution preserved the cluster CA and did not disable certificate verification. Authenticated, read-only API requests succeeded on all three nodes. The test used curl; OpenTofu provider installation and resource provisioning remain part of the next phase.

## Storage architecture

Each host currently uses its own NVMe SSD. Proxmox divides that disk into operating system storage and a separate LVM-thin pool for guest disks.

| Storage ID | Backend | What it holds |
| --- | --- | --- |
| `local` | Directory storage on the host root filesystem | ISO images, container templates and other supported files, including local backup archives when used. |
| `local-lvm` | LVM-thin block storage | VM virtual disks and LXC root filesystems. |
| Shared NFS library | NFS storage on the QNAP NAS | ISO images and LXC templates only. |
| `pbs-backup` (example ID) | Proxmox Backup Server storage | Backup snapshots written to the Wasabi-backed datastore. |

The desktop has approximately 338 GiB of LVM-thin capacity, and each ThinkCentre has approximately 141 GiB. Thin provisioning allocates physical storage as guest data is written, rather than immediately consuming the entire virtual disk size. Both data and metadata utilization need to be monitored because exhausting either can affect guests using that pool.

The local storage IDs are consistent across the hosts, but the underlying disks are independent. Local storage and backup access were confirmed after clustering. A cluster does not turn three LVM-thin pools into shared storage. Moving a guest to another host requires transferring its disks or restoring a backup unless another storage mechanism has been configured.

The QNAP NAS provides a separate NFS export registered as shared Proxmox storage. The mount options must match the protocol supported by the NAS. The [registration playbook](../../ansible/playbooks/configure_nfs_storage.yml) checks all three hosts and runs the storage registration command once through the seed. The storage definition is shared through pmxcfs, and Proxmox manages the mount on each node. During the initial registration, all three hosts reported active storage and successfully read and wrote shared files through the permanent mounts. The allowed content types are ISO images and LXC templates; guest disks remain on local SSDs and PBS remains separate. See the [storage architecture](../storage/README.md) and [storage validation record](../../docs/proxmox-storage-validation.md) for the access controls and deployment results.

Local backup archives previously occupied approximately 60 GiB of the desktop's root filesystem. They were removed after current application backups were verified and a restore was tested. Routine application backups now go to PBS rather than accumulating on the same disk as the hypervisor.

## How Proxmox uses the network

Each host has a static address on Management VLAN 10. The physical Ethernet interface, `nic0`, is attached to a VLAN-aware Linux bridge called `vmbr0`. The UniFi switch port treats Management as its native, untagged network. Proxmox can assign VLAN tags to the network interfaces of individual guests without moving the host itself off Management.

A second host interface, `vmbr0.110`, carries tagged traffic on Cluster Transport VLAN 110. It has a static address and no default gateway because the intended Corosync peers are on the same subnet. The Management interface retains the default gateway for routed traffic.

| Host | Management address | Cluster Transport address |
| --- | --- | --- |
| `server` | `10.200.10.13/24` | `10.200.110.13/24` |
| `pve-01` | `10.200.10.14/24` | `10.200.110.14/24` |
| `pve-02` | `10.200.10.15/24` | `10.200.110.15/24` |

### Diagram 2: logical networks on the desktop

```mermaid
flowchart TB
    sw["UniFi switch port<br/>Native Management 10, tagged guest and transport VLANs"]
    sw --- nic["nic0"]
    nic --- bridge["vmbr0<br/>VLAN-aware Linux bridge"]
    bridge -->|"Untagged"| management["Host management<br/>10.200.10.13"]
    bridge -->|"VLAN 110"| transport["vmbr0.110<br/>10.200.110.13"]
    bridge -->|"VLAN 60"| services["Services<br/>dev-workstation and Hermes"]
    bridge -->|"VLAN 70"| storage["Storage<br/>PBS"]
```

The same host-side bridge and transport interface design is in place on the ThinkCentres. Their physical network connections must allow the VLANs used by whichever guests are placed on them.

The separate transport VLAN provides a distinct network for cluster coordination. It does not provide a separate cable, switch or guaranteed bandwidth. All three hosts still depend on the same switching infrastructure, and heavy traffic on a shared NIC could affect cluster communication.

The UniFi firewall controls routed connections between VLANs. A specific policy allows the Proxmox hosts to reach PBS over TCP 8007 and permits the associated return traffic. The rest of the firewall boundaries are described in the network architecture document. Same-VLAN traffic does not normally cross the gateway. All three hypervisors now use the native Proxmox nftables host firewall, with default-deny inbound and default-allow outbound policies. The host firewall complements UniFi by filtering traffic that reaches the hypervisor itself. Shared policy and host-specific exceptions are described in the [network architecture](../network/README.md#proxmox-host-firewall).

## Backup and recovery

Proxmox Backup Server (PBS) runs as a VM on the desktop and uses Wasabi S3 object storage as the backend for its datastore. PBS has a 32 GiB operating system disk and a 64 GiB local cache disk for the S3 datastore. Both virtual disks are on the desktop, but backup data is stored through the S3 backend.

### Diagram 3: backup and recovery paths

```mermaid
flowchart LR
    source["Application VMs and LXCs<br/>server"] -->|"Backup, TCP 8007"| pbs["PBS VM<br/>Storage VLAN 70"]
    pbs <-->|"Local cache"| cache["64 GiB cache disk"]
    pbs <-->|"S3 API"| wasabi["Wasabi object storage"]
    pbs -->|"Test restore"| target["Another hypervisor<br/>Isolated temporary LXC"]
    pbs -->|"Manual encrypted configuration export"| recovery["Administrative workstation"]
    recovery -->|"Archive and checksum"| nas["NAS configuration share"]
    nas -->|"HBS 3 configured coverage"| configbucket["Separate object storage destination"]
```

PBS handles backup snapshots, deduplication and integrity verification. The cache disk is not the capacity of the Wasabi bucket. The backup system also gives us a recovery path that does not require the original application guest to remain available.

Application VMs and LXCs use scheduled snapshot-mode backups with Zstandard compression. The present workloads are backed up twice a week. Retention is managed in PBS rather than by the PVE backup job or storage defaults, which are set to keep-all=1. The policy retains two recent snapshots, two weekly snapshots and one monthly snapshot per backup group. Protected snapshots are retained separately.

| Operation | Frequency and purpose |
| --- | --- |
| Guest backups | Twice weekly; create recovery points for selected guests. |
| PBS pruning | Weekly; apply the datastore retention policy. |
| Garbage collection | Weekly, after pruning; reclaim eligible unreferenced chunks. |
| Verification | Weekly; check new or outdated verification results, with a 30-day reverification interval. |

PBS administration uses a separate named administrator and the built-in recovery identity. Both have TOTP enrolled and operator-confirmed recovery keys. The backup API token retains its identity and has been reduced from DatastoreAdmin to DatastoreBackup at the datastore. All three PVE nodes retained datastore access after the change. A controlled container backup succeeded under the narrower token during H5, with the resulting snapshot present in the inventory. The final backup policy was read back through the PVE API, and scheduled PBS verification completed successfully.

PVE and PBS use native authenticated SMTP notification targets. Warning, error and unknown severities are selected. Test messages were received from all three hypervisors and PBS. H5 confirmed the PVE matcher and its destination through the API, and the operator confirmed both notification systems were working. These checks do not establish the routing of actual failed jobs or detection of complete host outages.

All three current application workloads were backed up and verified before clustering. A backup of Hermes was restored onto `pve-01` as a temporary container. Its network interface and TUN device were removed before it was started to prevent duplicate addresses, remote-access identities or automated agent activity. The restored operating system booted, and the user account, application files and service definition were present. The temporary container was removed after the test.

The restore test established that a guest can be recovered onto another physical host through the existing PBS installation. During H5, retired backup groups were removed, and the operator confirmed verification of the remaining snapshots and another controlled guest restore. The details of the later restore were not independently recorded. Neither test establishes full VM recovery, recovery of the application's live integrations or recovery after loss of PBS itself.

The backup VM is excluded from the workload backup job. To avoid depending on that VM for its own recovery, I created an encrypted configuration export with a checksum and transferred copies to the administrative workstation and NAS. The existing HBS job selects the parent configuration share. Successful execution of that job was operator-confirmed during H5. Independent retrieval and decryption of the off-site archive remain untested. The [backup and recovery procedure](../../docs/proxmox-backup-recovery.md) describes the export and replacement PBS procedure; the [backup validation record](../../docs/proxmox-backup-validation.md) distinguishes the tests that passed from the remaining checks. Full VM restoration remains deferred, and the live replacement PBS recovery exercise was explicitly deferred during H5. The local S3 cache is not an independent workload backup.

## Proxmox cluster design

The cluster formation playbooks successfully initialized the seed and joined the other two hosts. Proxmox uses Corosync for reliable messaging, membership and quorum. Its distributed configuration filesystem (pmxcfs) uses cluster communication to keep Proxmox configuration available across members.

The cluster was created on the desktop because it already contained the guest definitions and storage configuration. The two ThinkCentres joined as empty hosts and inherited the shared configuration. The desktop was the initial member, not a permanent master.

The [creation playbook](../../ansible/playbooks/create_cluster.yml) imports standalone preflight and initializes the seed with an explicit Corosync Link 0 address. The [joining playbook](../../ansible/playbooks/join_cluster.yml) uses the Proxmox HTTPS API to add the two empty hosts in sequence. The API credential is entered at a hidden prompt, and the seed certificate fingerprint is obtained through the trusted controller SSH connection. The SSH and API authentication relationships are separate.

A [shared verification task](../../ansible/playbooks/tasks/verify_cluster.yml) checks the cluster identity, expected membership, node availability and quorum. The joining play verifies the seed and the new member after each join, resetting the connection to the joining host before its status check. If verification fails, the play stops instead of proceeding to the next join. The [formation procedure](../../ansible/README.md#cluster-formation) describes the manual checks, authentication requirements and failure handling. The runtime checks passed during formation.

### Diagram 4: cluster communication

```mermaid
flowchart TB
    subgraph cluster["Three-node Proxmox cluster"]
        a["server<br/>1 vote"]
        b["pve-01<br/>1 vote"]
        c["pve-02<br/>1 vote"]
        a <-->|"Corosync / KNET"| b
        b <-->|"Corosync / KNET"| c
        c <-->|"Corosync / KNET"| a
    end
    transport["Cluster Transport VLAN 110<br/>Single logical link per host"]
    config["pmxcfs<br/>Replicated Proxmox configuration"]
    a --- transport
    b --- transport
    c --- transport
    cluster --> config
```

Corosync uses Link 0 over the dedicated Cluster Transport VLAN, while administrative access uses Management. Post-formation checks confirmed KNET over UDP and connectivity in both directions between every pair of hosts. All three members independently reported three total votes, quorum of two and the same cluster configuration revision.

Each member has one vote, so the three-node cluster requires two votes for quorum. Controlled shutdowns confirmed that the remaining two members retain quorum and that a single remaining member loses it. During quorum loss, pmxcfs reported read-only permissions while existing configuration remained readable. The VM process IDs and observed guest states were unchanged. Restoring the offline nodes returned the cluster to quorum without changing expected votes. The [cluster validation record](../../docs/proxmox-cluster-validation.md) describes the tests and their limits.

A cluster provides centralized management and a way to coordinate decisions across the hosts. It does not automatically replicate guest disks or restart failed workloads. Proxmox HA and shared or replicated guest disks are outside the initial cluster implementation. The single physical network path on each host also limits how much network failure the cluster can tolerate.

## Logging and health verification

The hypervisors use persistent system journals and native resource metrics. An explicit, bounded retention policy is managed by Ansible, with the equivalent policy applied manually to PBS. A separate read-only health playbook verifies membership, quorum, time synchronization, required services and storage, thin-pool capacity and physical NVMe health. The PBS operating system and datastore are inspected independently. Native notification and SMART configuration remain in use.

See the [observability architecture](../observability/README.md) for the current logging and monitoring relationships and the [Ansible procedure](../../ansible/README.md#logging-and-health-verification) for repeatable operational checks.

## Relationship to Kubernetes

K3s is planned to run in VMs provisioned on Proxmox, with its node interfaces on Kubernetes VLAN 50. Proxmox will be responsible for the VM lifecycle and the physical compute resources, while Kubernetes will manage containerized applications inside those VMs.

Corosync coordinates the hypervisor cluster. A future highly available K3s control plane will have its own distributed datastore and quorum through embedded etcd. Cilium is planned for pod networking and network policy, and Hubble for observing workload traffic. These components operate at different layers and do not replace Corosync.

The three-node virtualization cluster is operational, with centralized management, host firewall enforcement and a shared NFS library. Phase 3G implemented backup management and independent configuration exports. H5 validated the deployed backup policy, verification and guest recovery within the current lab scope. H6 established rolling package maintenance and H7 standardized persistent journal retention and validated infrastructure health. The [observability validation record](../../docs/observability-validation.md) distinguishes successful health checks from pending alert delivery verification. Full disaster recovery testing remains separate from those results. Kubernetes, automated provisioning and HA remain separate work.

## References

- [Homelab network architecture](../network/README.md)
- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Proxmox Backup Server documentation](https://pbs.proxmox.com/docs/)
