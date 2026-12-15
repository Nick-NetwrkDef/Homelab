# Homelab storage architecture

The storage layer of the homelab consists of local disks on the Proxmox hosts, a dedicated QNAP NAS and Proxmox Backup Server (PBS). Each has a different role. The hosts provide storage for running virtual machines and containers, the NAS provides shared file storage, and PBS handles workload backups and recovery.

I configured the NAS before creating the Proxmox cluster so that the storage service could be tested independently of the cluster. The NAS is operational, NFS access has been tested from all three Proxmox hosts, and a restore from its off-site backup has been completed. The NAS library is now registered as shared Proxmox storage. Kubernetes storage is still planned.

The [network architecture](../network/README.md) describes the VLANs and firewall boundaries, and the [Proxmox architecture](../proxmox/README.md) describes the host storage and workload backup design. This document focuses on the NAS and its relationship to those systems. Live deployment values and configuration exports are kept outside this repository.

## Physical infrastructure

The NAS is a QNAP TS-264 running QTS 5.2. It has an Intel Celeron N5095 processor, 8 GB of RAM and two 1 TB SATA hard drives. The drives are configured as a RAID 1 mirror. The NAS has two 2.5 GbE interfaces, but currently uses one interface at 1 Gbps through the managed switch.

| Component | Configuration | Purpose |
| --- | --- | --- |
| Processor and memory | Intel Celeron N5095, 8 GB RAM | Run the NAS operating system, file services and backup applications. |
| Disk storage | Two 1 TB HDDs, RAID 1 | Keep data available if one disk fails. |
| Network | Single active Ethernet interface | Provide access from authorized systems on the homelab network. |
| M.2 slots | Unused | Available for future expansion if there is a storage requirement. |

The NAS is intended to provide storage rather than another general-purpose compute environment. Running guest disks, databases and latency-sensitive workloads on the Proxmox hosts' local SSDs avoids making those workloads dependent on the NAS and its network connection. The NAS can provide shared installation media, templates and other files that need to be accessible from more than one host.

## How storage is organized

Both disks belong to one RAID 1 group, which provides approximately 1 TB of raw mirrored capacity before system and filesystem overhead. The storage pool created on that group provides space for the main data volume, a separate logging volume and snapshots.

### Diagram 1: logical storage layout

```mermaid
flowchart TB
    disk1["1 TB HDD"] --- raid["RAID 1 group"]
    disk2["1 TB HDD"] --- raid
    raid --> pool["Storage pool"]
    pool --> data["Encrypted thick volume<br/>System and shared folders"]
    pool --> logs["Thin volume<br/>QuLog Center"]
    pool --> snapshots["Reserved snapshot space"]
    data --> library["Proxmox library share"]
    data --> config["NAS configuration backup files"]
    data -.-> future["Future infrastructure and application shares"]
    snapshots -.->|"Point-in-time recovery"| data
```

The main data volume is thick-provisioned. Its capacity is reserved from the pool even when the volume contains very little data. The logging volume is thin-provisioned, so it consumes pool capacity as logs are written. Keeping logs on their own volume limits their impact on the main volume's free filesystem space and avoids including the frequently changing log database in its snapshot policy. The volumes still share the same physical disks, so this is logical separation rather than independent storage.

RAID 1 writes data to both drives. If one drive fails, the remaining drive can continue providing access to the data while the failed drive is replaced. The RAID bitmap tracks changed regions of the mirror and can reduce resynchronization work when an existing member reconnects after a temporary interruption. It does not eliminate the need to rebuild a new replacement disk.

The main volume is encrypted and configured to unlock automatically after a restart. This allows the NAS to resume serving storage without manual intervention, but provides less protection against theft of the entire appliance than requiring a separate unlock operation. Encryption recovery information is stored independently of the NAS.

## Storage access and security

The NAS belongs to the Storage network rather than the Management network. UniFi provides the network boundary and routes approved connections between VLANs. QuFirewall provides a separate host-level firewall on the NAS. This distinction is important because traffic between two devices on the Storage network does not normally pass through the UniFi gateway.

The NAS is administered locally through HTTPS using a separate administrator account and MFA. The built-in administrator account is disabled during normal operation. Unused network services are disabled, and no NAS administration services are intentionally exposed to the internet. The NAS does not require a myQNAPcloud account for its current operation.

### Diagram 2: storage access boundaries

```mermaid
flowchart TB
    admins["Approved administrative clients"] -->|"HTTPS"| gateway["UniFi firewall"]
    hosts["Authorized Proxmox hosts"] -->|"NFSv4.0 over TCP"| gateway
    gateway --> firewall["QuFirewall"]
    local["Clients on Storage VLAN"] --> firewall
    firewall --> admin["QTS administration<br/>Account permissions and MFA"]
    firewall --> nfs["NFS export<br/>Host permissions and root squash"]
    nfs --> library["Proxmox library share"]
```

The library initially used NFSv4.1. It was changed to NFSv4.0 during Phase 3H, with the Proxmox mount options updated to match the NAS. The export is restricted to the three Proxmox hosts, and the corresponding network and host firewall policies restrict access to the NFS service. This allows the hosts to access the same files without creating a separate copy on each local disk.

NFS uses AUTH_SYS for this export, which means the server relies on Unix user and group identities supplied by the client. Root squashing maps requests from a remote root user to a restricted local identity rather than preserving root privileges on the export. Root squashing does not provide cryptographic client authentication or encrypt the network traffic. The authorized hosts must still be trusted, and the export's file permissions remain part of its access control.

All three standalone Proxmox hosts previously mounted the same export using NFSv4.1 and verified cross-host read and write access. The root identity mapping was verified through file ownership, and an unauthorized client could not connect to the NFS port. The temporary mounts were removed after testing.

### Permanent Proxmox storage registration

After cluster formation and the host firewall rollout, the [Ansible registration playbook](../../ansible/playbooks/configure_nfs_storage.yml) registered the existing export once in the cluster-wide storage configuration. Proxmox manages the permanent mount on each node.

| Setting | Design |
| --- | --- |
| Backend | Shared NFS storage |
| Protocol | NFSv4.0 over TCP |
| Mount behavior | Read/write, hard mount |
| Content | ISO images (`iso`) and LXC templates (`vztmpl`) |
| Availability | Shared across all three cluster members |

The library uses the standard Proxmox content directories, `template/iso` and `template/cache`. It is not enabled for VM disks, container root filesystems, backups or snippets. An outage of the NAS can interrupt library operations, but normal guest disk access remains local to the hypervisors.

During the initial NFSv4.1 deployment, each host successfully wrote a test file and read the files from the other hosts. The files were owned by the restricted storage identity rather than root, consistent with the configured root squash mapping. The temporary files and directory were removed and their absence verified. The [storage validation record](../../docs/proxmox-storage-validation.md) describes the checks and their limitations.

## Data protection and recovery

There are separate recovery mechanisms for disk failure, changes to files and loss of the NAS itself.

| Mechanism | What it protects | Limitation |
| --- | --- | --- |
| RAID 1 | Availability during a single member disk failure. | Deletion and corruption can affect both copies. |
| QTS snapshots | Earlier versions of files and the main data volume. | Snapshots depend on the same storage pool and NAS. |
| QTS configuration backups | System settings, users and shared folder configuration supported by QTS. | They are not a full appliance image or a backup of shared folder contents. |
| HBS 3 and Wasabi | Off-site copies of selected NAS files. | Recovery depends on the backup data, encryption credentials and restore tooling being available. |
| PBS | Virtual machine and container backups. | PBS has its own recovery requirements, separate from the NAS. |

QTS creates scheduled daily snapshots of the main data volume when data changes. Snapshot retention keeps more recent recovery points at finer granularity and older recovery points at weekly and monthly granularity, subject to available space. A portion of the pool is reserved for snapshots. The logging volume is excluded from this snapshot schedule. Snapshots track changes at the storage block level, which allows previous data to be recovered without maintaining a full independent copy of the volume for each recovery point.

### Diagram 3: backup and recovery paths

```mermaid
flowchart LR
    qts["QTS configuration"] --> exports["Configuration backup share<br/>NAS data volume"]
    archive["Encrypted PBS configuration archive<br/>and checksum"] --> exports
    exports --> hbs["Hybrid Backup Sync 3"]
    hbs -->|"Encrypted backup over HTTPS"| nasbucket["Dedicated Wasabi bucket<br/>Versioning and Object Lock"]
    nasbucket -->|"Test restore"| restored["Alternate local folder"]
    guests["Proxmox VMs and LXCs"] --> pbs["Proxmox Backup Server"]
    pbs --> pbsbucket["Separate Wasabi storage"]
```

HBS 3 runs a scheduled encrypted backup to Wasabi. The job selects the configuration backup share. Phase 3G added an encrypted PBS configuration archive and checksum to a subdirectory of that share, with another copy on the administrative workstation. Decryption and transfer integrity were confirmed. The HBS source selection covers the parent share, and the operator confirmed successful execution of the job during H5 after the PBS export was added. The specific files still need to be retrieved from object storage and checked for checksum integrity and decryptability. Confirm exclusion filters as part of that recovery check. The Proxmox library is excluded because its installation media and templates are generally replaceable. Other NAS data will be added based on its recovery requirements. The Wasabi destination is separate from the PBS datastore and is intended to use Object Lock to protect retained object versions from premature deletion. Bucket support for Object Lock does not establish that every uploaded object has a retention policy, so object-level retention and lifecycle settings need their own verification.

A restore from Wasabi into an alternate local location was successful. This verifies recovery of the files in the initial HBS job. It does not establish recovery of the entire NAS after hardware loss, and it does not test restoring the QTS settings onto a replacement appliance. Recovery credentials and exported configuration files belong outside version control.

PBS workload backups remain independent of NAS file storage. Proxmox sends VM and container backups to the S3-backed datastore. HBS does not copy the active PBS datastore or its cache; the encrypted configuration archive is a separate recovery aid. See the [configuration backup procedure](../../docs/proxmox-backup-recovery.md#independent-configuration-backup).

## Monitoring and maintenance

QuLog Center records local event logs and supported access logs on a separate logging volume. Notification Center sends email alerts for infrastructure warnings, failures and selected authentication events. Disk health monitoring uses scheduled SMART tests, while storage alerts track volume and pool capacity. Security Center, Malware Remover, antivirus scans and QuFirewall provide additional local security monitoring.

The logs and notifications are useful for maintaining the NAS independently of the rest of the homelab. They are not a replacement for centralized monitoring. When NetworkWatch and the homelab monitoring services are deployed, the NAS can be integrated as a source of system and security events. Remote log forwarding and metrics collection will be configured when their destinations and access policies are defined.

A controlled reboot was completed after configuration. The volume unlocked automatically, the RAID group and volumes were healthy, the network address and firewall profile persisted, and HTTPS, MFA, NFS and local logging continued to work. HBS retained its backup job and schedule. This verifies normal restart behavior, not failover to a second NAS.

## Relationship to Proxmox and Kubernetes

The immediate use of the NAS is shared ISO and LXC template storage for Proxmox. VM disks and container root filesystems remain on local SSDs. The Corosync cluster is operational. The NFS library has been registered through the cluster-wide Proxmox storage configuration. The NAS does not provide Corosync quorum, replicate local guest disks or make the Proxmox cluster highly available.

K3s will have a different storage requirement. Kubernetes workloads that need persistent shared files may use a dedicated NFS export through a CSI driver, while databases and other workloads with latency or consistency requirements need a separate storage decision. The Kubernetes export, client permissions and network access will be defined during that implementation rather than reusing the Proxmox library.

The main constraint is that the NAS is a single appliance with mechanical disks and one active network connection. RAID 1 improves disk-level availability, but an appliance, switch or network failure can still interrupt access. Off-site backups provide a separate recovery path for the data they cover. A second independent local backup copy and additional storage capacity can be introduced as the amount of important data grows.

## References

- [Homelab network architecture](../network/README.md)
- [Proxmox architecture](../proxmox/README.md)
- [Configuration conventions](../../docs/configuration.md)
- [QNAP QTS documentation](https://docs.qnap.com/)
- [Proxmox VE administration guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
