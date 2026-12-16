# Infrastructure observability

The observability layer uses the monitoring and notification functions built into Proxmox VE, Proxmox Backup Server (PBS), QNAP and UniFi. These functions help identify infrastructure degradation, retain diagnostic evidence and support repeatable operational checks.

## Current architecture

| Source | Existing visibility | Collection and retention |
| --- | --- | --- |
| Proxmox VE | Cluster and guest status, resource metrics, service and kernel logs, local SMART health, task history | Persistent systemd journal on each hypervisor; native Proxmox metrics and tasks |
| PBS | Backup, verification and maintenance task history, service logs, datastore and filesystem health | Persistent systemd journal and PBS task records |
| QNAP NAS | QuLog, storage and disk health, RAID status, HBS job history | NAS-managed logging |
| UniFi | Network device and client health, traffic and security events, native alerts | Controller-managed visibility and history |

Native metrics and task histories are separate from the system journal. Persistent system journals preserve host logs across reboots, but they do not capture every guest log or replace application-specific backup and network records.

Proxmox VE and PBS use an explicit journal retention policy. The [reusable drop-in](../../ansible/files/90-homelab-retention.conf) defines a bounded persistent journal. A retention ceiling limits the age and disk usage of retained records; it does not guarantee a complete history if the size or free-space limit is reached sooner. Journals are retained on the respective hosts.

The Ansible controller can query the three PVE nodes independently of their virtualization workloads. The [read-only health check](../../ansible/playbooks/verify_health.yml) verifies cluster membership and quorum, Corosync connectivity, time synchronization, required services and storage, root filesystem capacity, thin-pool utilization and NVMe health. PBS uses separate manual checks. These checks provide a point-in-time assessment rather than an ongoing guarantee of health.

Native notifications provide alerting independently of a manual health check. PVE and PBS maintain their own notification targets and matchers. The physical-host SMART daemon is configured to notify the local root user; Proxmox can route local system mail using its notification system. The [observability validation record](../../docs/observability-validation.md) distinguishes established delivery tests from the remaining checks. Actual notification destinations and operational output are kept private.

## Related documentation

- [Proxmox architecture](../proxmox/README.md)
- [Network architecture](../network/README.md)
- [Storage architecture](../storage/README.md)
- [Ansible logging and health verification](../../ansible/README.md#logging-and-health-verification)
- [Observability validation](../../docs/observability-validation.md)
