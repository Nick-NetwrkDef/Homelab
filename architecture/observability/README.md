# Troubleshooting the lab

Start with the affected system and the time of the event. Compare timestamps across hosts after checking their clocks. The [health playbook](../../ansible/playbooks/verify_health.yml) gives a point-in-time view of the hypervisors. Use the sources below to see what happened before a failure.

| Symptom | Where to look first | How to narrow it down |
| --- | --- | --- |
| Missing member or read-only cluster settings | `pvecm status` and `corosync-cfgtool -s` on each reachable node | Compare votes and peers, then check `journalctl -u corosync -b` and the transport VLAN. |
| Slow guest or failed disk writes | PVE graphs, task log, `df -h /` and `lvs` | Separate root capacity from thin-pool data and metadata. Check kernel logs and SMART for physical disk errors. |
| Failed backup or verification | PVE backup task, then PBS task history | Match the snapshot and time. Inspect the cache mount, free space, permissions and remote storage errors. |
| Missing shared media | `pvesm status` and `findmnt` on the affected node | Check the export, QuFirewall, QuLog, RAID and pool state. Check HBS history separately for configuration copies. |
| A client loses access | UniFi client history, VLAN, switch port and firewall events | Confirm the actual address and route, then inspect host filtering and service authentication. |
| Missing alert | PVE or PBS notification settings | Check the event, matcher, target and delivery in order. Each system has its own routing. |

For a failure just before a reboot, use `journalctl --list-boots` and `journalctl -b -1 -p warning`. Use `-b` for this boot. PVE and PBS keep [bounded journals](../../ansible/files/90-homelab-retention.conf) on their own disks. Space limits can shorten history. The journal policy leaves task records, metrics, guest logs, QuLog and UniFi history under their respective systems.

[Check the cluster](../../ansible/README.md#check-the-running-cluster) · [Configure journals and alerts](../../docs/operations.md#configure-local-journals) · [Recover a guest](../../docs/proxmox-backup-recovery.md#restore-a-guest)
